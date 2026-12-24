# home-server-dawarich

Dawarich, a location history, in a rootless Podman pod, with an Ansible role
that deploys it. The phone reports its position; Dawarich stores it in
PostGIS and draws it on a map.

| Container | Job | Default memory ceiling |
|---|---|---|
| dawarich-db | PostgreSQL with PostGIS | 512M |
| dawarich-redis | Job queue and cache | 256M |
| dawarich-app | Rails web app and API on the loopback port | 1G |
| dawarich-sidekiq | Background jobs, such as imports and stats | 1G |
| dawarich-photon | Address lookup, only with a database ("Address lookup") | 2G |

## Configuration

The service follows the configuration interface in
`home-server-template/README.md`, "Configuration interface".

| Variable | Default | Controls |
|---|---|---|
| `dawarich_service_db_password` | required | Password of the database user `dawarich`, in hex: `openssl rand -hex 32` |
| `dawarich_service_secret_key_base` | required | Rails secret that signs the sessions and derives the key for stored API keys; keep it after the first start: `openssl rand -hex 64` |
| `dawarich_service_otp_primary_key`, `dawarich_service_otp_deterministic_key`, `dawarich_service_otp_key_derivation_salt` | required | Encryption keys of the two-factor secrets and of stored credentials; keep them after the first start: `openssl rand -hex 32` each |
| `dawarich_service_hostname` | empty | The public hostname; without it the app answers on `127.0.0.1` alone |
| `dawarich_service_config` | `{}` | Dawarich's environment, merged over `dawarich_service_config_defaults` |
| `dawarich_service_memory` | `{}` | Memory ceilings per container |
| `dawarich_service_cpu` | `{}` | CPU quotas per container, such as `{sidekiq: 50%}` |
| `dawarich_service_db_dump_retention_days` | `30` | Dump age before pruning |
| `dawarich_service_*_image` | see `defaults/main.yml` | The images |

The role keeps the database and Redis addresses, the database user and name,
`RAILS_ENV`, `APPLICATION_HOSTS` and `APPLICATION_PROTOCOL`; the config
cannot change them. It must not set `DATABASE_URL`, which the entrypoints read
before all of them. Dawarich's own variables are in its documentation,
"Environment variables". The defaults set one Puma worker and three Sidekiq
threads.

## Specifics

- The app's entrypoint creates the database and runs the migrations on every
  start. Sidekiq starts after the app. A start with an image pull and
  migrations can take up to 15 minutes.
- The app speaks HTTP; TLS ends at the proxy.
- Sidekiq runs the jobs in its own container. Do not set `SIDEKIQ_EMBEDDED`
  in the config: the app would then run a second set of jobs.
- Sign-up is closed by default (`ALLOW_EMAIL_PASSWORD_REGISTRATION=false`). An admin can open it at runtime.
- `/` redirects to the sign-in page. Probe `/api/v1/health`.
- The first start creates the admin `demo@dawarich.app` with the password
  `safepassword`. Change both through an SSH tunnel to the loopback port
  before the hostname and the proxy site put the app on the internet.
- The database takes `dawarich_service_db_password` at its first start only.
- Before each snapshot, `pg_dumpall` writes the database into the service
  subvolume, so the snapshot holds a consistent copy.
- Redis holds Sidekiq's job queue. At 3/4 of its memory ceiling it refuses
  new writes instead of dropping jobs or being killed. It also keeps each
  answer of Photon for a day, about 60 MB per 100,000 points.
- An outside provider for the address lookup receives every position. Its key
  goes on the admin page `/admin/settings`, which stores it encrypted.
- Each user turns on two-factor login at `/settings/two_factor`.
- Mail needs a secret in the config, which carries none, so it stays off. A
  forgotten password needs the Rails console.

## Address lookup

Photon finds the country and the city of each point. It answers on the pod's
loopback address, so no position leaves the host. The container starts only
when `data/photon/photon_data` exists. The unpacked Europe database takes about
50 GB, the planet database about 95 GB
(<https://download1.graphhopper.com/public>). Its version must match the Photon
version in the image. The database lies in a subvolume of its own, which the
snapshots and the backup leave out. After a restore, unpack it again.

1. As the service user, unpack a database beside its target, then move it:

   ```bash
   cd ~/data/photon && mkdir new && set -o pipefail
   curl -fL https://download1.graphhopper.com/public/europe/photon-db-europe-1.0-latest.tar.bz2 |
     tar xj -C new && mv new/photon_data . && rmdir new
   ```

2. Set `PHOTON_API_HOST: 127.0.0.1:2322` in `dawarich_service_config` and
   deploy. The nightly job looks up every point that has no address yet.

To update the database, unpack the new one into `new`. Then stop
`dawarich-photon.service`, replace `photon_data` and start the service. Half of
the memory ceiling is the Java heap.

## Proxy site and phones

The entry in `bunker_service_sites` of `home-server`:

```yaml
dawarich:
  options:
    REVERSE_PROXY_WS: true
    ALLOWED_METHODS: "GET|POST|HEAD|PUT|PATCH|DELETE"
    MAX_CLIENT_SIZE: 1m
    LIMIT_CONN_MAX_HTTP1: 50
    LIMIT_CONN_MAX_HTTP2: 300
    BAD_BEHAVIOR_STATUS_CODES: "400 401 403 405 444"
    BAD_BEHAVIOR_THRESHOLD: 25
    INTERCEPTED_ERROR_CODES: "400 403 404 405 413 429 500 501 502 503 504"
    BLACKLIST_URI: ^/+(rails|setup|api-docs|sidekiq|admin|metrics|auth|shared|api/v1/auth)(/|\.|$)
    CUSTOM_CONF_MODSEC_DAWARICH: SecRuleRemoveById 953100 953120
    CUSTOM_CONF_MODSEC_DAWARICH_SESSION: SecRuleUpdateTargetByTag OWASP_CRS "!REQUEST_COOKIES:_dawarich_session"
  limit_req_urls:
    - {url: ^/assets/, rate: 500r/s}
    - {url: ^/maps/, rate: 100r/s}
    - {url: ^/cable, rate: 10r/s}
    - {url: ^/api/v1/, rate: 30r/s}
```

- `BLACKLIST_URI` answers 403 to the paths that work without a login, such as
  `/rails/active_storage/direct_uploads`, which stores files for anyone. It
  also closes the shared statistics and achievements, the first-admin setup,
  the API docs and the admin pages.
- Shared links (`/s/<id>`) open without a login, until they expire or are
  revoked. Their passphrase page has the status 401, so the proxy must not
  replace that status with its own error page. To close them, add `s` and
  `api/v1/shared` to `BLACKLIST_URI`. `monitoring/alloy-redact.txt` keeps the
  ids out of the logs.
- Imports and file downloads use `/rails/`. Use them through the loopback port
  with an SSH tunnel.
- CRS rules 953100 and 953120 find PHP text in Dawarich's pages and in its map
  file of the countries, and cut them off.
- The session cookie is encrypted, so its text is random. Now and then it looks
  like an SQL injection to the CRS, which then refuses every page. The second
  rule keeps the CRS out of this one cookie.
- A page loads over 300 script files at once, more than BunkerWeb's default of
  100 HTTP/2 streams per address. Each open tab keeps WebSockets, which count
  as HTTP/1 connections.
- CRS answers 403 to the browser's reports to `/csp-reports`, one per page. With
  the default `BAD_BEHAVIOR_THRESHOLD` of 10 they ban a busy user.
- Turn on two-factor login before the site goes live.
- To serve a phone alone, set `BLACKLIST_URI` to
  `^(?!/api/v1/(traccar/points|health)$)`.

A phone posts to `https://<hostname>/api/v1/traccar/points?api_key=<key>`. The
key is on the account page, `/users/edit`, and works like a password.

| App | Body |
|---|---|
| Traccar Client, or any app with a custom URL | Form POST: `lat`, `lon`, `timestamp` (Unix seconds), optional `accuracy`, `altitude`, `speed`, `bearing`, `batt` |

## Role contract

The contract is in `home-server-template/README.md`.

## Use of LLM Coding Tools

This project was developed with the help of LLM coding assistants. The authors
reviewed and take responsibility for all content.

## License

MIT
