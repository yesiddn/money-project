# OpenCode Instructions: money-project (Root)

This is a meta-repository connecting the backend and frontend systems via Git submodules. There is no source code in the root directory.

## Repository Structure & Submodules
- `backend/`: Python / Django REST Framework API managed with `uv`.
- `frontend/`: Angular 20 SPA managed with `pnpm`.
- **Git workflow:** This project uses Git submodules. When making code changes, ensure you are staging, committing, and pushing from inside the respective `backend/` or `frontend/` directory. The root repository only tracks the submodule commit SHAs.

## Submodule Instructions (CRITICAL)
Both subsystems have specific toolchain quirks, strict initialization requirements, and non-standard architectural conventions (e.g., completely removing the `.component` suffix in Angular, specific fixture generation steps in Django).

**Before planning or executing changes in either subsystem, you MUST read its local instruction file:**
- For backend tasks: Read `backend/AGENTS.md`
- For frontend tasks: Read `frontend/AGENTS.md`

## Quick Reference
- **Backend:** `cd backend`, run `uv sync`. Start the required Postgres DB via `docker-compose up -d`, then execute `uv run python manage.py runserver`.
- **Frontend:** `cd frontend`, run `pnpm install` (**strictly `pnpm`, do not use npm/yarn**). Start the dev server with `pnpm start`.
