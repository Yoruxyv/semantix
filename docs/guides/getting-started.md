# Getting started

This guide covers the **optional backend/dashboard application**. For the primary
embedded Python library, use the [package quick start](../../packages/cache/README.md#run-from-source);
embedded users need neither Docker nor the official server.

Semantix has separate development and hardened deployment paths. The development stack is for one trusted developer on a local machine. The hardened stack is the starting point for shared or public deployment and must sit behind TLS.

## Prerequisites

Install Git, a local Docker Desktop or Docker CLI/Engine 23+ (API 1.42+) with Compose 2.20+, and Python 3.11–3.14 for the recommended development launcher. The launcher uses only Python's standard library; backend dependencies stay in Docker. [uv](https://docs.astral.sh/uv/guides/scripts/) can invoke it without a host backend environment. Direct Compose needs no host Python. The optional password generation examples use Python or you can use a password manager to generate a long URL-safe password. Hosted providers require their own credentials.

## Choose a dashboard storage backend

The embedded Python library and the **optional dashboard/server** have
different setup paths. The server implements five `CACHE_BACKEND` values;
support in the server does **not** mean a development Compose service or
hardened deployment has been certified for every value.

| Backend | Development Compose | `scripts/dev.py up` | Native server | Required action |
| --- | --- | --- | --- | --- |
| `memory` | Yes | Yes | Yes | No database; entries disappear on restart |
| `pgvector` | `--profile pgvector` | Yes, with owned-volume safeguards | Yes | Separate runtime login and explicit migration/setup |
| `redis` | `--profile redis` | Yes, with owned-volume safeguards | Yes | Explicit Redis binding initialization |
| `sqlite` | Not configured | Rejected | Yes, **one process** | Supported linked SQLite, private absolute path and explicit setup |
| `mysql` | Not certified | Rejected | Yes | MySQL Community 8.4.x, verified TLS, distinct credentials and explicit setup |

Valkey uses the `redis` backend and the same RedisStore interface;
Valkey deployment compatibility is not implied for all versions or topologies.
See [full compatibility and lifecycle details](platform-storage.md#deployment-support-matrix).
The existing hardened Compose topology is PostgreSQL-based; it does not
certify arbitrary backend substitutions.

## Choose a launch method

1. **Direct Docker Compose:** use [the memory quick start](#direct-docker-compose),
   or first initialize storage for the matching persistent profile.
2. **Python launcher:** use [the guarded development launcher](#recommended-development-launcher).
   It orchestrates Compose and does not support SQLite/MySQL.
3. **Native backend + frontend:** follow [native SQLite/MySQL setup](#native-server-sqlite-or-mysql)
   and the [local toolchains](#local-toolchains).

## Environment and secret boundaries

| File or setting | Used by | Important rule |
| --- | --- | --- |
| `apps/server/.env` | Development Compose backend; native server settings when run from `apps/server` | Copy the example only if absent; keep passwords and API tokens server-side |
| `.env.production` | Hardened Compose interpolation from `.env.production.example` | Replace placeholders; never commit deployment secrets |
| `apps/web/.env` and `VITE_API_BASE_URL` | Native Vite browser frontend | The API URL is browser-visible; **never** use `VITE_*` for secrets |
| `BACKEND_PORT` / `FRONTEND_PORT` | Development Compose published ports | Backend API origin and `ALLOWED_ORIGINS` must match |

The example files contain placeholders, not credentials. Use
[provider instructions](providers.md) for real inference and
[the storage guide](platform-storage.md) for database initialization.
The development Dockerfiles use source bind mounts, hot reload and
local-only ports. They are **not** production-built or registry-pulled
standalone application images.

## Local development

Clone the repository and create the backend environment file:

```bash
git clone https://github.com/Yoruxyv/semantix.git
cd semantix
test -e apps/server/.env || cp apps/server/.env.example apps/server/.env
```

Windows PowerShell:

```powershell
git clone https://github.com/Yoruxyv/semantix.git
Set-Location semantix
if (-not (Test-Path apps/server/.env)) { Copy-Item apps/server/.env.example apps/server/.env }
```

For a credential-free mock development configuration, set:

```env
EMBEDDING_PROVIDER=mock
GENERATION_PROVIDER=mock
MOCK_EMBEDDING_DIMENSIONS=384
CACHE_BACKEND=memory
EVALUATION_DATASET_STORAGE=session
EVALUATION_RUN_HISTORY_STORAGE=disabled
COORDINATION_BACKEND=memory
AUTH_MODE=disabled
```

For hosted or local inference, choose the embedding and generation providers in
[Providers](providers.md) before starting the stack. Mock responses are example
output, not production answers. The first Docker build can download images and
dependencies; the mock providers make no AI API calls.

**Already have an API key?** The example selects Hugging Face. Edit the existing
fields in `apps/server/.env` before startup. For OpenAI with memory, use just
the first six provider and OpenAI lines in [step 1](#postgresql--openai-direct-compose-walkthrough)
and keep `CACHE_BACKEND=memory` and the other local settings above. For other
services, see [provider configuration](providers.md). Real requests may incur
charges. Rerun the same `up` command after edits to recreate affected containers.

### Recommended: development launcher

From the repository root, after configuring `apps/server/.env`:

```bash
python scripts/dev.py up
```

Or, with uv (no root project or backend dependency installation):

```bash
uv run --no-project scripts/dev.py up
```

Use `uv run --no-project --python 3.14 scripts/dev.py up` to select an
installed supported interpreter explicitly. Both forms work from PowerShell and
Linux/macOS shells; Docker must use a local Engine/Desktop context. Unset
`DOCKER_HOST` overrides and select that context with Docker's usual context tools.

The launcher reads Compose's resolved backend environment, validates settings,
and selects services from the cache **and** independent PostgreSQL feature
settings. Memory-only starts no databases. It builds development images, performs
separate setup only for volumes it creates and verifies in that invocation,
validates existing storage, waits for backend `/ready`, then starts the frontend.
The printed dashboard origin must match `ALLOWED_ORIGINS`. Keep configuration
unchanged during startup.

For PostgreSQL or Redis, complete the configuration below first. Existing volumes
and external URLs receive validation only: the launcher never resets data,
rotates an existing password, adopts an unmarked schema, or creates a missing
binding in existing storage. No fallback or automatic replay of failed setup occurs.

<a id="advanced-direct-docker-compose"></a>

### Direct Docker Compose

For the memory configuration above, Git and Docker are sufficient:

```bash
docker compose -f docker-compose.dev.yml up --build -d --wait --wait-timeout 120 backend frontend
```

Compose 2.20+ can also use `docker compose up --build -d --wait --wait-timeout 120 backend frontend`.
These commands do not derive profiles from `CACHE_BACKEND` or provision storage.
Bundled persistent services require the matching profile and successful
[explicit operator setup](#development-with-persistent-storage) before applications start.

All published development ports bind to `127.0.0.1` by default:

| Service | Address |
|---|---|
| Frontend | <http://localhost:4173> |
| Backend | <http://localhost:8000> |
| API documentation | <http://localhost:8000/docs> |
| Liveness | <http://localhost:8000/health> |
| Readiness | <http://localhost:8000/ready> |

In Monitor, send a new prompt twice in Normal mode in the same namespace.
On an empty cache, check for a miss followed by a hit with generation skipped.
If this fails, check `/ready`, port conflicts, the browser origin in
`ALLOWED_ORIGINS`, provider model access and embedding dimensions. The [product tour](../../README.md#product-tour)
shows the current Cache Inspector, Evaluations, and Observability views. For
requests from a Python application, continue with the [Python SDK](../../packages/client/README.md).

The development frontend image installs Node dependencies and runs the Vite
development server with HMR; it does not compile production frontend assets.
`VITE_API_BASE_URL` is supplied to that development server at runtime. The
hardened frontend image performs the production build described later in this
guide. For reliable bind-mount updates when native notifications are
unavailable, the development stack polls for frontend and backend source
changes once per second. Vite ignores generated coverage output, and Uvicorn
reloads only for changes under `apps/server/app`. The hardened stack is unaffected.

Changes normally appear within about one second. If they do not, confirm that
Docker Desktop can share the repository drive, then recreate the affected
service. Inspect idle usage with `docker stats --no-stream`. Do not expose the
development stack to an untrusted network.

### Docker operations

Run from the repository root. These commands use the memory backend;
for persistent storage add the matching `--profile pgvector` or
`--profile redis` **after completing explicit initialization**.

```bash
docker compose -f docker-compose.dev.yml config --quiet
docker compose -f docker-compose.dev.yml build backend frontend
docker compose -f docker-compose.dev.yml up -d --wait --wait-timeout 120 backend frontend
docker compose -f docker-compose.dev.yml ps
docker compose -f docker-compose.dev.yml logs --tail 80 backend
docker compose -f docker-compose.dev.yml exec backend python --version
docker compose -f docker-compose.dev.yml down
```

For container labels and state without revealing secrets, obtain an ID
with `docker compose -f docker-compose.dev.yml ps -q backend`, then
use `docker inspect --format '{{json .Config.Labels}}' <container-id>`
or `docker inspect --format '{{.State.Status}}' <container-id>`.
In PowerShell, use `Invoke-WebRequest http://localhost:8000/health`
and `Invoke-WebRequest http://localhost:8000/ready` to verify API
liveness and backend readiness (HTTP 200). `/ready` may return 503
when configured storage is unavailable. For a browser, open
`http://localhost:4173`; API documentation is at
`http://localhost:8000/docs`.

**Safe cleanup:** `down` removes development containers and networks,
not named volumes. Do **not** add `--volumes` to routine cleanup; it
deletes PostgreSQL/Redis named-volume data. Development Compose
includes bind-mounted source and is not a production image test.

### Development with persistent storage

The **FastAPI server and its React dashboard** support `memory`, `pgvector`,
`redis`, `sqlite` and `mysql` through the same API. SQLite/MySQL are
supported native-server backends, **not** bundled/certified Compose
deployments.
This section describes **Compose/launcher persistence** (`pgvector`
and `redis`); SQLite and MySQL require the separate native path below.
PostgreSQL is also required by `EVALUATION_DATASET_STORAGE=postgres`,
`EVALUATION_RUN_HISTORY_STORAGE=postgres` or `COORDINATION_BACKEND=postgres`,
even with memory or Redis cache; configure their existing retention/capacity
requirements in `apps/server/.env`.

#### PostgreSQL runtime credentials

Generate your own runtime password; it does **not** come from an AI provider:

```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

Keep that output private. Put it in the untracked `apps/server/.env`, replacing
`replace-runtime-password` below:

```env
CACHE_BACKEND=pgvector
DATABASE_URL=postgresql://semantix_runtime:replace-runtime-password@postgres:5432/semantix
DATABASE_MIGRATION_MODE=external
```

For external PostgreSQL, replace the example
`postgresql://replace-user:replace-password@postgres.example.invalid:5432/replace-database`.
In order, supply the restricted runtime user, password, host reachable from the
backend, port and database name from your database administrator. Provision
pgvector and the schema before startup. Omit the local profile for an external
database. Inside a container, `localhost` refers to that container.

`semantix_runtime` is the restricted application login. For a volume created by
this launcher, it creates that role with the configured password, then runs the
existing migrations using separate bootstrap authority. The normal backend never
receives that migration authority. The local Compose bootstrap account is
`semantix`; do not use it as `DATABASE_URL`'s runtime user.

The generated URL-safe password needs no additional encoding. For an existing
password containing `@`, `:`, `/`, `#`, `%` or other reserved URL characters,
percent-encode the username/password components with
`urllib.parse.quote(value, safe="")`; do not encode the entire URL.
Never commit credentials, paste them into issues, expose them in logs, or put
them in `VITE_*`/frontend configuration. Keep operator URLs and initialization
credentials out of the backend `.env`.

For an existing role, the password must match the database's current password.
Changing `.env` does not rotate it. Missing/placeholder URLs fail configuration
validation; incorrect credentials or incomplete schemas fail storage validation.
Review the actual account and back up existing data rather than deleting a volume
or rerunning privileged setup blindly. The launcher deliberately leaves an
already-created but incompletely provisioned database for explicit recovery.

For advanced direct Compose setup, follow the ordered
[PostgreSQL walkthrough](../../README.md#optional-postgresql-persistence).
It covers separate runtime/migration accounts, explicit setup, preserved legacy
data and starting the applications only after setup succeeds.

#### PostgreSQL + OpenAI: direct Compose walkthrough

This is a **trusted-local development** example using the bundled PostgreSQL
service, not a hardened deployment. Follow these steps in order, from the
repository root; do not run the backend before the restricted login and schema
are initialized. The browser UI works with the selected cache through the
same FastAPI endpoints; it does not require a backend-specific React build.

1. If `apps/server/.env` does not exist, copy `apps/server/.env.example` to
   that path. Do not overwrite an existing environment file. An OpenAI API
   key comes from your own account/project on the **OpenAI API platform**;
   it is **not** a PostgreSQL password or a ChatGPT subscription credential.
   Check that the key can access your chosen embedding and generation models.
   In the **untracked server-side** `apps/server/.env`, set these fields,
   replacing every `replace-*` value with real values:

   ```env
   EMBEDDING_PROVIDER=openai
   GENERATION_PROVIDER=openai
   OPENAI_API_KEY=replace-with-your-openai-api-key
   OPENAI_BASE_URL=https://api.openai.com/v1
   OPENAI_EMBEDDING_MODEL=replace-with-your-embedding-model
   OPENAI_GENERATION_MODEL=replace-with-your-generation-model
   OPENAI_EMBEDDING_DIMENSIONS=replace-with-exact-positive-integer
   CACHE_BACKEND=pgvector
   DATABASE_URL=postgresql://semantix_runtime:replace-with-your-runtime-password@postgres:5432/semantix
   DATABASE_MIGRATION_MODE=external
   EVALUATION_DATASET_STORAGE=session
   EVALUATION_RUN_HISTORY_STORAGE=disabled
   COORDINATION_BACKEND=memory
   AUTH_MODE=disabled
   ```

   Determine the exact embedding dimensions from the model's API contract;
   the example's dimension placeholder is **not** a valid integer. Keep
   `OPENAI_API_KEY` and database secrets out of `VITE_*`, frontend files and
   Git. Actual provider calls may incur charges. See [OpenAI configuration](providers.md#openai).

2. PostgreSQL credentials are **separate from OpenAI**. The bundled **development**
   Compose file creates database `semantix` and a local bootstrap account
   `semantix` (demo password `semantix` in `docker-compose.dev.yml`).
   This bootstrap account is privileged and must **never** be placed in
   `DATABASE_URL`. Generate a different URL-safe runtime password with
   `python -c "import secrets; print(secrets.token_urlsafe(32))"`, enter it in
   `DATABASE_URL` in place of `replace-with-your-runtime-password`, and retain
   it privately for the role setup below. Within Docker, use `postgres:5432`;
   on the host the published development database port is usually `127.0.0.1:5433`.
   Existing volumes may have **different existing credentials**: do not reset
   their passwords or assume the demo account is available.

3. Start **only PostgreSQL**, not the application:

   ```powershell
   docker compose -f docker-compose.dev.yml --profile pgvector up -d --wait --wait-timeout 60 postgres
   docker compose -f docker-compose.dev.yml --profile pgvector exec postgres psql -X --set ON_ERROR_STOP=1 --username semantix --dbname semantix
   ```

   At the `psql` prompt, **only if `semantix_runtime` does not already exist**,
   run the following. At `\password`, type the same secret you placed in
   `DATABASE_URL`; input is hidden. If the role already exists, stop and
   verify its current password/privileges rather than changing it blindly.

   ```sql
   CREATE ROLE semantix_runtime LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE NOREPLICATION NOBYPASSRLS NOINHERIT;
   GRANT CONNECT ON DATABASE semantix TO semantix_runtime;
   \password semantix_runtime
   \q
   ```

4. Run the **separate operator migration** before the backend starts.
   On PowerShell, prepare its one-time connection without putting the
   bootstrap password into a command or shell history:

   ```powershell
   # Use a fresh PowerShell session.
   try {
       $env:DATABASE_RUNTIME_ROLE = 'semantix_runtime'
       $bootstrap = [pscredential]::new('semantix', (Read-Host 'PostgreSQL development bootstrap password' -AsSecureString))
       $env:MIGRATION_DATABASE_URL = 'postgresql://semantix:' + [uri]::EscapeDataString($bootstrap.GetNetworkCredential().Password) + '@postgres:5432/semantix'
       docker compose -f docker-compose.dev.yml --profile pgvector run --rm --no-deps --build -e DATABASE_MIGRATION_MODE=external -e MIGRATION_DATABASE_URL -e DATABASE_RUNTIME_ROLE backend python -m app.infrastructure.migrate
       if ($LASTEXITCODE -ne 0) { throw 'Migration failed' }
   } finally {
       Remove-Item Env:\MIGRATION_DATABASE_URL, Env:\DATABASE_RUNTIME_ROLE -ErrorAction SilentlyContinue
       Remove-Variable bootstrap -ErrorAction SilentlyContinue
   }
   ```

   Use the actual bootstrap credentials for your **own** volume; the
   authority above is local development only. If migration fails or is
   interrupted, inspect storage state before retrying. Do not substitute the
   bootstrap URL for the restricted application `DATABASE_URL`.

5. After successful migration, launch and verify:

   ```powershell
   docker compose -f docker-compose.dev.yml --profile pgvector up --build -d --wait --wait-timeout 120 postgres backend frontend
   docker compose -f docker-compose.dev.yml --profile pgvector ps
   docker compose -f docker-compose.dev.yml --profile pgvector logs --tail 80 backend
   Invoke-WebRequest http://localhost:8000/ready
   ```

   Open `http://localhost:4173` and use Monitor to test the selected providers.
   `/ready` checks storage dependencies, **not** whether your OpenAI key or
   model selection can successfully complete a real API request. Keep
   `AUTH_MODE=disabled` strictly local; use the separate
   [hardened deployment guide](../operations/deployment.md) for shared access.

#### Redis configuration

For the project's local standalone Redis service:

```env
CACHE_BACKEND=redis
REDIS_URL=redis://redis:6379/0
```

The launcher initializes the selected binding only in a newly created owned
Redis volume. Existing bindings are validated without changing their descriptor
or contents. The local profile retains AOF and `noeviction`. Other Redis URLs
require prior explicit setup and their existing ACL/TLS policy; the launcher
does not convert `rediss` to plaintext. See
[Redis operator setup](platform-storage.md#redis-setup-permissions-and-recovery).

For direct Compose with a **fresh local Redis volume**, run each command only
after the previous step succeeds. This unauthenticated URL is specific to the
bundled development service. On restart, skip initialization and repeat the
last command. For external Valkey 9.1.2, use your own URL and the operator
instructions above without the local profile.

```bash
docker compose -f docker-compose.dev.yml --profile redis up -d --wait --wait-timeout 60 redis
docker compose -f docker-compose.dev.yml --profile redis run --rm --no-deps --build -e REDIS_INITIALIZATION_URL=redis://redis:6379/0 backend python -m app.cache.infrastructure.setup
docker compose -f docker-compose.dev.yml --profile redis up --build -d --wait --wait-timeout 120 redis backend frontend
```

#### Shutdown and recovery

```bash
docker compose -f docker-compose.dev.yml --profile pgvector --profile redis down
```

This keeps named volumes. Do not add `--volumes` unless you deliberately intend
to delete your data. Routine startup uses the same launcher command.

Setup and readiness have finite budgets. A failed/interrupted setup can leave
partially initialized storage; stopping a client cannot prove that server-side DDL
stopped or rolled back. Review uncertain outcomes before operator recovery; it is never automatically repaired or retried.
A project-specific Docker lock serializes cooperating launcher invocations.
After a hard interruption, first confirm no launcher or setup job is active.
Inspect only names, state and ownership labels—not full container environments:

```bash
docker ps -a --filter "name=<project>-dev-"
docker inspect --format '{{json .Config.Labels}}' <container-id>
docker inspect --format '{{.State.Running}}' <container-id>
```

Verify the Compose project/checkout labels on setup jobs and the
`com.semantix.dev-startup.project` / `.checkout` labels on the stopped lock.
Their `com.semantix.dev-startup` owner tokens must match. Only then stop/remove
the abandoned setup job and its stopped lock
container by ID. Do not remove volumes. If a job cannot be confirmed stopped,
retain the lock and resolve Docker/resource ownership first. Review partial
database state separately with explicit operator authority; creating a new
project name is not recovery of existing data.

Existing local volumes require either a matching development-service mount or
a prior launcher ownership marker for this checkout. A pre-launcher volume left
after `compose down`, or a moved checkout, may lack that proof. Review it using
its original known development configuration and the advanced setup workflow;
the launcher does not adopt, relabel or reset unknown volumes.

Changing `BACKEND_PORT` also configures Vite's API URL. If changing
`FRONTEND_PORT`, include the corresponding loopback browser origin in
`ALLOWED_ORIGINS`. The launcher checks readiness and configuration; it does
not certify hosted providers, production TLS, or prevent a Docker administrator
from modifying resources concurrently. Hardened deployment remains separate.

### Native server: SQLite or MySQL

This is a **native single-host server** procedure, not a promise of a
SQLite/MySQL development Compose profile or hardened multi-replica
certification. For the backend, install
[uv](https://docs.astral.sh/uv/getting-started/installation/), then
from `apps/server` prepare the locked environment:

```bash
cd apps/server
```

Copy `apps/server/.env.example` to `apps/server/.env` if absent,
set mock providers (or configured real providers), select exactly one
`CACHE_BACKEND` and use **server-side** storage credentials only.
Native process environment variables must match the `.env` file
used for both setup and runtime. After operator prerequisites, use
**one** of the following setups from `apps/server`:

**SQLite**, with a supported linked SQLite library and private
absolute `CACHE_SQLITE_PATH`:

```bash
uv sync --locked
uv run --locked python -m app.cache.infrastructure.sqlite_setup
uv run --locked uvicorn app.main:app --host 127.0.0.1 --port 8000 --workers 1
```

**MySQL**, with verified TLS, pre-provisioned database, and separate
operator setup authority:

```bash
uv sync --locked --extra mysql
uv run --locked --extra mysql python -m app.cache.infrastructure.mysql_setup
```

After successful setup, clear both setup variables from the shell. Start the server without operator credentials.

```bash
uv run --locked --extra mysql uvicorn app.main:app --host 127.0.0.1 --port 8000 --workers 1
```

Run only the setup command for the selected backend. For SQLite,
do **not** use `--reload`, multiple workers, network storage or an
ephemeral file path. MySQL setup requires independent
`CACHE_MYSQL_SETUP_USER` and `CACHE_MYSQL_SETUP_PASSWORD` supplied to
the operator command only; remove them before runtime. Confirm
the [SQLite restrictions](platform-storage.md#sqlite-explicit-local-setup-and-bounded-shutdown)
or [MySQL prerequisites](platform-storage.md#mysql-explicit-setup-and-owned-connections)
before running any command. Other PostgreSQL-backed features may
still require separate migration/setup even with SQLite/MySQL cache.

To use the browser dashboard, start the Vite frontend separately
using the [local toolchain](#local-toolchains); use only the public
API origin (`VITE_API_BASE_URL=http://localhost:8000`) in its environment.
Native setup does not replace production security configuration.

### Local toolchains

Backend for the memory demo only. Use the commands above for SQLite or MySQL.

```bash
cd apps/server
uv sync --locked --extra dev
uv run --locked --extra dev uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) before
using the local backend workflow. The checked-in lock keeps local, CI, and
container dependency resolution aligned.

Frontend in a second terminal from the repository root with Node.js 24 and npm.
Copy `apps/web/.env.example` to `apps/web/.env` if absent. Use this command
to keep Vite on loopback.

```bash
cd apps/web
npm ci
npm exec -- vite --host 127.0.0.1
```

Open <http://127.0.0.1:4173>. Stop both processes with Ctrl+C. To restart,
repeat only the Uvicorn and Vite commands. SQLite files and MySQL data
survive process shutdown, subject to retention and TTL.

## Hardened deployment

The hardened stack uses:

- a compiled frontend served by a non-root Nginx image;
- two backend replicas (`backend-a` and `backend-b`) behind the gateway, with no published backend ports;
- a database on an internal Docker network with no host port;
- token authentication, roles, and namespace scopes;
- proxy-aware rate limiting;
- reverse-proxy and ASGI request-size limits;
- separate migration and runtime database roles;
- unrate-limited liveness and dependency-aware readiness checks.

Create the deployment environment file:

```bash
cp .env.production.example .env.production
```

Generate strong database passwords and access tokens, replace every placeholder, then start:

```bash
docker compose --env-file .env.production -f docker-compose.prod.yml up --build -d
```

The frontend gateway binds to `127.0.0.1:8080` by default. Terminate TLS with a host reverse proxy and forward traffic to that loopback address. Do not publish the backend or database ports.

The hardened stack uses the separate `semantix-prod` Compose project and does not reuse the development PostgreSQL volume.

See [Hardened deployment](../operations/deployment.md) for token hashing, role
configuration, proxy trust, database privileges, readiness behavior, and
validation.

## Health checks

`GET /health` is a cheap process liveness check and is not rate-limited.

`GET /ready` checks active cache statistics, the configured persistent
evaluation dataset catalog, and PostgreSQL threshold coordination when enabled.
It returns `503` for handled storage failures. It does not directly probe the
optional run-history repository or hosted AI providers.

## Shutdown and volumes

Development:

```bash
docker compose -f docker-compose.dev.yml down
```

Hardened deployment:

```bash
docker compose --env-file .env.production -f docker-compose.prod.yml down
```

Named volumes are preserved. Adding `--volumes` permanently removes PostgreSQL and Redis volume data.

## Quality checks

Backend:

```bash
cd apps/server
uv run --locked pytest
uv run --locked ruff check .
uv run --locked ruff format --check .
uv run --locked mypy app tests scripts
```

Frontend:

```bash
cd apps/web
npm ci
npm run lint
npm run imports:check
npm run test
npm run build
```

Container validation:

```bash
docker compose -f docker-compose.dev.yml config --quiet
docker compose --env-file .env.production -f docker-compose.prod.yml config --quiet
docker compose -f docker-compose.dev.yml build
docker compose --env-file .env.production -f docker-compose.prod.yml build
```
