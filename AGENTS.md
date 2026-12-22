# Agent Rules

## Database Schema Documentation Parity

When making any database schema change in [src/models.ts](src/models.ts), agents must keep documentation in [README.md](README.md) fully in sync in the same change, and must update the DDL in [src/init_db.ts](src/init_db.ts) to match.

Required updates include:
- Data Model Behavior text in [README.md](README.md)
- Entity Relationship Diagram (Mermaid ERD) in [README.md](README.md)
- The `CREATE TABLE` / `CREATE TYPE` statements in [src/init_db.ts](src/init_db.ts) (the equivalent of SQLAlchemy's `db.create_all()`)

Schema changes that require updates include any add, delete, or modification of:
- Tables
- Columns
- Data types
- Constraints
- Indexes
- Relationships

Do not leave schema and documentation out of sync. If code changes schema, update the README Data Model Behavior, the Mermaid ERD, and the init DDL to reflect those exact changes before finishing.

## One-Time Schema Updates

When a schema change requires a one-time database update for an existing development database, agents should use the `db-session` Makefile target to execute the SQL manually instead of inventing an ad hoc command.

Use this for changes such as adding a new column to an already-initialized local database when migration tooling is not present.

## Production / Development Split

The application maintains a strict split between production and development code, mirroring the Flask app:

- `src/` is production code. It must never import from `dev/`.
- `dev/` contains development-only code (auth bypass, role-switching routes, HTTP-compatible security overrides) and is composed into the app exclusively through `createApp()` options in `dev/app_dev.ts` (the port of `dev/app_dev.py`).
- New development-only behavior belongs in `dev/` and is injected via `appOverrides`, `blueprints`, or `contextProcessors`; never via `if (NODE_ENV)` branches in `src/`.

## Error Handling

Never expose raw exception details to the user in flash messages or rendered pages.

- Use `flashError(req, action, exc)` from `src/helpers.ts` in every `catch` block in [src/app.ts](src/app.ts). This helper:
  - Flashes `ValidationError` messages directly (they are intentional, user-facing validation messages).
  - For all other exceptions, logs the full stack via `logger.exception()` and flashes a hardcoded generic message.
- Unhandled exceptions are caught by the Express error handler, which logs the error and renders [src/views/error.liquid](src/views/error.liquid) with a 500 status.
- Do not introduce new `flash(req, "error", \`${exc}\`)` patterns that bypass `flashError`.

## Template Output Escaping

LiquidJS does not auto-escape output. All template context strings are HTML-escaped centrally in `renderPage()` (`src/views.ts`) — the equivalent of Jinja2 autoescaping. When adding context data that is intentionally pre-escaped HTML (like `contacts_html`), add its key to `RAW_CONTEXT_KEYS` in [src/views.ts](src/views.ts) with a comment explaining why it is safe, and build the value only from already-escaped parts.

## Frontend Skill
- **Use for:** Liquid template changes, CSS edits, JavaScript in templates, Illinois Web Toolkit component usage, accessibility fixes.
- **Do not use for:** TypeScript backend logic, route definitions, database changes, Docker configuration, Makefile targets, or `README.md` edits.

## End-to-End Testing Workflow

When creating or modifying end-to-end tests, use the existing Makefile testing infrastructure and do not invent alternate startup commands.

Required workflow:
1. `make e2e-db`
2. `make e2e-server`
3. `make e2e-test` (Pytest-Playwright suite ported from the Flask app) and/or `make e2e-test-ts` (Playwright TypeScript suite)

Guidelines:
- Always run e2e tests against the isolated e2e database/service stack (`avdb-e2e`) and not the normal dev database.
- Keep e2e tests user-facing: exercise routes and forms through the browser instead of direct database writes unless explicitly requested.
- The two suites must stay behaviorally equivalent: when changing one suite, apply the same change to the other.
- If needed after test runs, clean up with `make e2e-db-down`.

## Git & Pull Request Workflow

You MUST follow this workflow for every new feature, bug fix, or update. Never commit directly to `main` or `master`.

### 1. Branch Before Coding
- Before modifying any files, check your current branch (`git branch --show-current`).
- If you are on `main` or `master`, pull the latest changes and create a new branch using a descriptive prefix:
  - `feat/<short-description>` for new features
  - `fix/<short-description>` for bug fixes
  - `chore/<short-description>` for refactors, dependencies, or docs

### 2. Commit & Push
- Keep commits focused and atomic with clear, imperative commit messages (e.g., `Add user authentication middleware`).
- Ensure all tests and linters pass locally before pushing.
- Push your feature branch to the remote repository (`git push -u origin <branch-name>`).

### 3. Open a Pull Request
- Once the changes are pushed, immediately create a Pull Request targeting the default branch (using `gh pr create` if the GitHub CLI is available).
- Include a clear summary of the changes, the motivation behind the update, and how it was tested.
- Stop and wait for review/approval before merging or starting unrelated work.
