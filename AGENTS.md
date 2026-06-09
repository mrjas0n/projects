# AGENTS.md

Guidance for AI agents working in this repository.

## Repository status

This repository (`mrjas0n/projects`) is currently a **placeholder**: it contains only `README.md` with the title "projects". There is no application code, package manifest, Docker setup, or CI configuration yet.

## Cursor Cloud specific instructions

### Services

| Service | Status |
|---------|--------|
| *(none)* | No runnable services are defined in this repo |

### Development workflow

When application code is added to this repository, update this section with:

- How to install dependencies (e.g. `npm install`, `pip install -r requirements.txt`)
- How to run lint, tests, and the dev server
- Required environment variables (`.env.example`)
- Any non-obvious startup caveats

Until then, agents should read the root `README.md` and any new manifests (`package.json`, `pyproject.toml`, `docker-compose.yml`, etc.) that appear after code is added.

### VM environment

The cloud VM provides Node.js (via nvm), Python 3.12, pnpm, npm, yarn, and git. No repo-specific dependency install is required while the repository remains empty.
