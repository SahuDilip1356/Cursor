# AGENTS.md

Guidance for AI coding agents working in this repository.

## Repository status

This repository is currently a **placeholder scaffold** with no application source code. As of the initial commit, the only tracked file is `README.md` (title: "Cursor"). There are no package manifests, Docker configs, CI workflows, or service definitions.

## Cursor Cloud specific instructions

### What exists today

| Item | Status |
|------|--------|
| Application code | None |
| Package manager / lockfile | None |
| Dev server | None |
| Tests / lint | None |
| External services (DB, Redis, Docker) | None |

### Environment setup

No dependency installation is required until application code and a package manifest (for example `package.json`, `pyproject.toml`, or `go.mod`) are added to the repository.

The VM update script is a no-op (`true`) because there are no dependencies to refresh on startup.

### Running the application

There is **no application to run** yet. Once code is added:

1. Follow install instructions in `README.md` or the relevant manifest.
2. Start the dev server using the documented command (for example `npm run dev`, `pnpm dev`, or `python manage.py runserver`).
3. Do **not** add dev-server startup to the VM update script; start services manually per session.

### Lint / test / build

No lint, test, or build commands exist until tooling is added. Check `README.md`, `package.json` scripts, `Makefile`, or CI config after code lands.

### Git

- Default branch: `main`
- Remote: `origin` on GitHub (`SahuDilip1356/Cursor`)
- No pre-commit hooks configured (only default `.git/hooks/*.sample` files)

### First task after adding code

When application files are committed, update this section with:

- Required services and how to start them
- Install command for the update script
- Dev server command and port
- Lint and test commands
