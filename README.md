# AV Installation Database (AVDB) — TypeScript + Express.js

AVDB is an internal university inventory used to track audiovisual installations, manage equipment lifecycle, and locate responsible contacts quickly. This is the TypeScript + Express.js port of the original Flask application (`../flask-crud-auth-rbac`), preserving its behavior, templates, authorization model, and Docker infrastructure.

## User Flow Coverage

- Record maintenance workflow:
	- Users can create and edit organizations, contacts, sites, and systems.
	- This supports updating equipment metadata, ownership, contact assignments, and warranty information.

## Architecture

- `src/app.ts`: Express app, Illinois Shibboleth OIDC login/logout flow, authorization, routes, error handling (port of `src/app.py`).
- `src/app_factory.ts`: App composition with injected auth backend, dev blueprints (routers), and build overrides (port of `src/app_factory.py`).
- `src/auth.ts`: Session user/role helpers and the `AuthBackend` interface.
- `src/oidc.ts`: Illinois Shibboleth OIDC backend built on `openid-client` (port of the `OIDCAuthBackend` in `src/app.py`).
- `src/models.ts`: Drizzle ORM schema and relationships for the PostgreSQL database (port of `src/models.py`).
- `src/queries.ts`: Data access and template-facing view models.
- `src/views/`: LiquidJS templates for record maintenance workflows (port of the Jinja2 templates; `partials/head` + `partials/footer` replace the Jinja `base.html` layout, `partials/sort_filter_table` replaces the table macro).
- `src/security.ts`: Production security headers and session cookie configuration (port of `configure_security`).
- `src/csrf.ts`: Session-token CSRF protection for state-changing requests (port of Flask-WTF's `CSRFProtect`).
- `src/init_db.ts`: Database initialization without migration tooling (port of the `flask init-db` CLI command).
- `src/bootstrap.ts`: Production entrypoint — HTTPS server on `:443` using `/certs/server.crt` + `/certs/server.key` (replaces the Gunicorn invocation).
- `dev/`: Development-only auth bypass, developer role-switching routes (`/dev/role`, `/dev/mock-session-role`), and HTTP-compatible security overrides (port of the Flask `dev/` package).
- `Dockerfile`: Production image recipe for the Node.js web server.
- `docker-compose.yml`: `web` (Express dev server) + `db` (PostgreSQL) services for local development.

Key ports of Python-specific concepts:

| Flask | Express/TS |
| --- | --- |
| `@app.before_request` (`require_login`) | `requireLogin` middleware (`src/app.ts`), replaceable by `dev/auth_bypass.ts` |
| `@roles_accepted(...)` | `rolesAccepted(...)` route middleware |
| `flask.session` | `express-session` (cookie name `avdb_session`) |
| `flash()` / `get_flashed_messages()` | `flash()` / `takeFlashes()` (`src/helpers.ts`), consumed at render time |
| Jinja2 autoescaping | HTML escaping applied to every render-context string in `src/views.ts` (`contacts_html` is the one pre-escaped "safe" value) |
| `app.logger.exception` | `logger.exception` (`src/logger.ts`) |
| Gunicorn (production server) | `node dist/src/bootstrap.js` (HTTPS via `node:https`) |

## Authentication and Authorization

- All application routes require a logged-in user session.
- Login uses Illinois Shibboleth OpenID Connect at `https://shibboleth.illinois.edu`.
- Required scopes are `openid profile email`.
- The app stores these claims in the session after successful login:
	- `preferred_username` as `netid` for the OIDC callback flow when available
	- Sanitized `uiucedu_is_member_of` values as `roles` for the Authorization flow when available
- Logout clears the session and redirects to the Illinois logout endpoint when one is available from `SHIBBOLETH_LOGOUT_URL`.

Role access:

- **Viewer**: read-only access to systems, sites, organizations, and contacts (list and detail views).
- **Maintainer**: full create, read, update, and delete access to systems, sites, organizations, and contacts; includes all Viewer access.
- **Admin**: Includes all Maintainer access. Provided if necessary for additional features (eg. bulk data uploads, changelog access).

Required environment variables:

- `SHIBBOLETH_CLIENT_ID`
- `SHIBBOLETH_CLIENT_SECRET`
- `AUTHMAN_ROLES`

See [.env.example](.env.example) for an example of required configuration for production deployment. Note that `AUTHMAN_ROLES` must be specified in order of role hierarchy, eg. `admin`, `maintainer`, `viewer`.

## Data Model Behavior

### System records

Each system stores:

- Name
- System type (e.g., Audio-Visual, Lighting, Control)
- Description
- Installation date
- Warranty expiry date
- Installer organization (optional)
- Equipment condition (e.g., New, Good, Fair, Poor)
- Status (Planned, Installed, Maintenance, Retired)
- Site where installed
- Responsible organization (optional)
- System contacts (zero or more)

Key behavior:

- Status indicates the current state of the system.
- Installation date is required.
- Warranty expiry date is optional.
- Installer organization is optional.
- Equipment condition is optional.
- Status defaults to 'Planned' when created.

### Site records

Each site stores:

- Site name
- Address details
- Building code
- Ownership (`Owned`, `Leased`, `P3`, `Other`, `Occupied`)
- Status (`Active`, `Inactive`, `Planned`)
- Description
- Longitude and latitude
- Room number
- Owner organization
- Site contacts (zero or more)

### Organization and Contact records

- Organizations are classified as `Internal` or `External`.
- Contacts belong to a single organization.
- Contacts can be linked to sites and systems.

## Entity Relationship Diagram

```mermaid
erDiagram
		ORGANIZATIONS ||--o{ CONTACTS : has
		ORGANIZATIONS ||--o{ SITES : owns
		ORGANIZATIONS ||--o{ SYSTEMS : responsible_for
ORGANIZATIONS ||--o{ SYSTEMS : installs

		SITES ||--o{ SYSTEMS : hosts

		SITES ||--o{ SITE_CONTACTS : maps
		CONTACTS ||--o{ SITE_CONTACTS : maps

		SYSTEMS ||--o{ SYSTEM_CONTACTS : maps
		CONTACTS ||--o{ SYSTEM_CONTACTS : maps

		ORGANIZATIONS {
			int id PK
			string name
			enum org_type
			text description
		}

		CONTACTS {
			int id PK
			string first_name
			string last_name
			string title
			string email
			string phone
			int organization_id FK
		}

		SITES {
			int id PK
			string site_name
			string address_line1
			string address_line2
			string city
			string state
			string postal_code
			string country
			string building_code
			enum ownership
			enum status
			text description
			numeric longitude
			numeric latitude
			string room_number
			int owner_organization_id FK
		}

		SYSTEMS {
			int id PK
			string name
			string system_type
			text description
			date installation_date
			date warranty_expiry_date
			int installer_organization_id FK
			string equipment_condition
			enum status
			int site_id FK
			int responsible_organization_id FK
			datetime last_updated
		}

		SITE_CONTACTS {
			int site_id PK, FK
			int contact_id PK, FK
		}

		SYSTEM_CONTACTS {
			int system_id PK, FK
			int contact_id PK, FK
		}

```

Note: `systems.last_updated` is a `timestamptz` (the Flask app used a naive `DateTime`); it is rendered as UTC `YYYY-MM-DD HH:MM:SS` to match the original display format. Like the Flask app's SQLAlchemy `db.Enum()` columns, the PostgreSQL enum types store the enum member *names* (e.g. `OWNED`, `INTERNAL`, `PLANNED`) rather than the human-facing values shown in the UI (`Owned`, `Internal`, `Planned`); the app maps between the two at the input/query boundaries, which keeps the `data/` import scripts and Flask-era databases compatible.

## Known Limitations
<!-- TODO: Verify this with applicable Illinois subject matter experts -->
- Judging from [StratCom's Icon library](https://web.brand.illinois.edu/icons.html),
  there is **not** an icon corresponding to a canonical a sort button (like
  [these](https://miro.medium.com/v2/resize:fit:720/format:webp/1*ycvc0RvWjh1GYsCszWoMtw.png))
- Sessions are stored in the default in-process `express-session` `MemoryStore`. Each container runs a single Node process (the Flask app ran 2 Gunicorn workers with client-side signed-cookie sessions), so horizontal scaling or multi-process deployments require a shared session store (eg. Redis) before replicas can be added.

## Development

The local development infrastructure provides several Docker configurations to support human review and agentic coding workflows. Node.js >= 24 and npm are required for local (non-Docker) workflows.

### Dockerized web server with authentication bypass
**Use cases**:
  - Application UX testing (excluding the auth flow)
  - Accessibility evaluation
  - Enabling the user role section endpoint (`/dev/role`) for broader testing coverage

**Steps**:

1. Build and start services. *NOTE: this configuration does NOT require a `.env`.*
    ```
	docker compose up --build
    ```

    or the following if your OS supports GNU Make:

    ```
    make up
    ```

2. Initialize database schema:
    ```
    docker compose exec web node dist/src/init_db.js
    ```

    or

    ```
    make db
    ```

3. Import sites data:
    ```sh
    docker compose exec -T -w / -e PGPASSWORD=avdb \
        db psql \
        -h localhost -p 5432 -U avdb -d avdb \
        -v ON_ERROR_STOP=1 \
        -f /data/import_sites.sql
    ```

    or

    ```
    make import-sites
    ```

4. Import fake organizations, contacts, and systems
    ```sh
    docker compose exec -T -w / -e PGPASSWORD=avdb \
        db psql \
        -h localhost -p 5432 -U avdb -d avdb \
        -v ON_ERROR_STOP=1 \
        -f /data/import_fake_records.sql
    ```

    or

    ```
    make import-fake-records
    ```

5. Open app:

	`http://127.0.0.1/`

6.  Select developer roles as needed by visiting the following page:

	`http://127.0.0.1/dev/role`

### Dockerized web server without authentication bypass
**Use cases**:
  - Authentication/authorization flow and config testing
  - Exclusively testing the production code built and deployed with [Dockerfile](Dockerfile)

*NOTE: This depends on upstream test instance configuration in Shibboleth and AuthMan.*

**Steps**:

1. Set a password for your test Shibboleth account (eg. `mynetid@iamutest.illinois.edu`) via [this site](https://iamuweb.techservices.illinois.edu/adtestpassword/).

2. Follow [AuthMan documentation](https://answers.illinois.edu/93601) for setting up groups and users in its test instance.

3. Create a `.certs` directory populated with valid SSL certs, `server.crt` and `server.key` (eg. requested via [this portal](https://help.uillinois.edu/TDClient/42/UIUC/Requests/Service/166/Digital-Certificates)).

4. Set environment variables for `SHIBBOLETH_CLIENT_ID`, `SHIBBOLETH_CLIENT_SECRET`, and `AUTHMAN_ROLES` (see [.env.example](.env.example)).

5. Add the following line to your `/etc/hosts` file, where `myapp.illinois.edu`
    corresponds to the `SHIBBOLETH_CLIENT_ID` value set in your `.env`:

    ```
    127.0.0.1 myapp.illinois.edu
    ```

6. Follow database creation steps 1-4 from [Dockerized web server with authentication bypass](#dockerized-web-server-with-authentication-bypass) if not previously executed.

   *NOTE: Both Dockerized web server configurations share the same database resource.*

7. Build and start services:
    ```sh
    docker compose -f docker-compose.yml -f docker-compose.auth.yml up --build
    ```

    or

    ```
	make up-auth
    ```

   `docker-compose.auth.yml` uses the `.env`, production `Dockerfile`, and base database configuration from `docker-compose.yml`. It recreates the `web` service in authentication mode while reusing `avdb-postgres`, port `5432`, and the persistent `postgres_data` volume. Stop the web resource with auth bypass before switching.

8. Open app:

	`https://myapp.illinois.edu`

### Local Express server (without Docker)
**Use cases**:
  - Enabling hot reloads during development
  - Server-side debugger client sessions

**Steps**:

1. Install dependencies:

    ```sh
	npm install
    ```

2. Build the TypeScript app:

    ```sh
    npm run build
    ```

3. Initialize schema:
    ```sh
    DATABASE_URL=postgresql://<POSTGRES_USER>:<POSTGRES_PASSWORD>@localhost:<POSTGRES_PORT>/<POSTGRES_DB> \
    node dist/src/init_db.js
    ```

4. Start app:
    ```sh
    DATABASE_URL=postgresql://<POSTGRES_USER>:<POSTGRES_PASSWORD>@localhost:<POSTGRES_PORT>/<POSTGRES_DB> \
    SECRET_KEY=dev-secret-key \
    PORT=5000 \
    node dist/dev/app_dev.js
    ```

   For automatic rebuilds during development, rerun `npm run build` (or run `tsc -p tsconfig.json --watch` in another terminal) and restart the server, or use a process watcher such as `node --watch dist/dev/app_dev.js`.

### End-to-End Testing (Playwright)

Use the following commands or existing Makefile targets to run browser-based end-to-end tests against an isolated test database. Two equivalent suites live in `tests/e2e/`:

- `tests/e2e/*.py` — the Pytest-Playwright suite ported from the Flask app, pointed at the Node.js server. Prerequisite: a Python virtual environment with `requirements-test.txt` installed (`.venv/bin/python -m venv .venv && .venv/bin/pip install -r requirements-test.txt`) and `playwright install chromium`.
- `tests/e2e/*.spec.ts` — the same tests rewritten with Playwright's TypeScript interface.

Required execution order:
1. Start a fresh isolated e2e database (PostgreSQL test container on port `5433`):
   ```sh
   make e2e-db
   ```

   This database is completely isolated from the other Docker database configurations and is intended to be set up and torn down for each testing session.
   In other words, end-to-end tests can be run in parallel with the Dockerized web server configurations.

2. Start the Express e2e app server (served on port `5010`):
   ```sh
   make e2e-server
   ```

3. In a separate terminal, run the Pytest-Playwright tests:
   ```sh
   make e2e-test
   ```

   or the Playwright TypeScript tests:
   ```sh
   make e2e-test-ts
   ```

4. Kill the terminal process running the e2e server as needed (eg. `Ctrl + C`).

5. Tear down the database before the next test session to remove all stale test data.
   ```sh
   make e2e-db-down
   ```

Notes:
- The `e2e-test`/`e2e-test-ts` targets expect the e2e server to already be listening.
- The `e2e-server` target enables authentication bypass and role selection automatically so Playwright can exercise viewer, maintainer, and admin UI flows without a live Shibboleth login.
- Viewer/maintainer/admin role assertions in e2e use the `/dev/mock-session-role` endpoint with the seeded `avdb-e2e` user.
- `make e2e-db` uses a separate compose project (`avdb-e2e`) and no persistent volume for the test DB, so test data does not pollute local dev data.
- The TypeScript specs run sequentially (`workers: 1`) to mirror the Pytest suite.

### One-time schema updates for existing local databases

This project does not include formal migration tooling. If you need to apply a one-time schema update to an existing local database, open a SQL session with `make db-session` and execute the required `ALTER TABLE` statement manually.

If this application is deployed to production and requires subsequent schema changes, implement a formal migration system such as [Drizzle Kit](https://orm.drizzle.team/docs/kit-overview) instead of relying on manual SQL updates.
