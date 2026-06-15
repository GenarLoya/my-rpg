# Delta for rename

## ADDED Requirements

### Requirement: npm package name is `my-rpg`

The repository's `package.json` `name` field SHALL be `"my-rpg"`. The
identifier is the canonical npm/package name used by lockfiles, CI, and
any future publishing step.

#### Scenario: package.json reflects the new name

- GIVEN the repository at HEAD has `package.json` with `"name": "gym-api"`
- WHEN the rename change is applied
- THEN `package.json` `name` is `"my-rpg"`
- AND no other top-level field in `package.json` changes as part of this change

#### Scenario: name is a single token, no quoting hazards

- GIVEN `package.json` after the rename
- WHEN `node -e "console.log(require('./package.json').name)"` is run
- THEN the output is exactly `my-rpg`

## ADDED Requirements

### Requirement: Postgres container is named `my-rpg-postgres` and serves the `my_rpg` database

The `docker-compose.yml` `postgres` service SHALL use
`container_name: my-rpg-postgres`, SHALL set the env var
`POSTGRES_DB: my_rpg`, and the `pg_isready` healthcheck SHALL probe
the database `my_rpg` (not `gym_api`).

#### Scenario: docker compose reads the new identifiers

- GIVEN `docker-compose.yml` after the rename
- WHEN an operator runs `docker compose config`
- THEN the rendered `services.postgres.container_name` is `my-rpg-postgres`
- AND `services.postgres.environment.POSTGRES_DB` is `my_rpg`
- AND the healthcheck `test` contains `-d my_rpg`

#### Scenario: container name and database name are both `my-rpg` / `my_rpg` flavored

- GIVEN the rename change is applied
- WHEN grepping `docker-compose.yml` for the strings `gym-api` and `gym_api`
- THEN there are zero matches

## ADDED Requirements

### Requirement: `.env.example` ships a tracked template aligned with `POSTGRES_DB`

`/.env.example` SHALL exist in the tracked tree and SHALL define
`DATABASE_URL="postgresql://postgres:postgres@localhost:5432/my_rpg?schema=public"`
so that any developer cloning the repo can copy it to `.env` and have
a DATABASE_URL whose database segment exactly matches `POSTGRES_DB`
from `docker-compose.yml`. The real `.env` file is gitignored
(see `.gitignore` line 2) and is intentionally not committed.

#### Scenario: .env.example points at the renamed database

- GIVEN `.env.example` after the rename
- WHEN the URL is parsed
- THEN the path segment is `/my_rpg`
- AND the query string is `?schema=public`
- AND the host, port, user, and password use the docker-compose defaults

#### Scenario: mismatch with POSTGRES_DB is impossible

- GIVEN `docker-compose.yml` and `.env.example` after the rename
- WHEN both are read
- THEN `POSTGRES_DB` (from compose) and the path segment of `DATABASE_URL`
  (from `.env.example`) are exactly equal

#### Scenario: the real `.env` is not committed

- GIVEN the rename change is applied on the feature branch
- WHEN `git ls-files | grep -E '^\.env$'` is run
- THEN the command produces no output (the real `.env` is gitignored)

## ADDED Requirements

### Requirement: README identifies the project as `my-rpg` and makes no domain claims

`/README.md` SHALL exist and SHALL identify the project as `my-rpg`. It
MUST NOT claim any specific domain (no gym management, no RPG
mechanics, no character/quest vocabulary). The content SHALL remain
a minimal, project-agnostic Bun + Hono starter.

#### Scenario: README references the new name

- GIVEN `/README.md` after the rename
- WHEN the file is read
- THEN the project name `my-rpg` appears at least once
- AND the strings `gym-api` and `gym_api` do not appear
- AND no domain-specific terms (e.g. `member`, `workout`, `character`,
  `quest`, `party`) appear

## ADDED Requirements

### Requirement: Git remote origin points at `GenarLoya/my-rpg`

The local git repository's `remote.origin.url` SHALL be
`https://github.com/GenarLoya/my-rpg.git`. This change records the
required remote URL; the actual mutation is performed by the operator
on the local machine via `git remote set-url origin …` because
`.git/config` is per-machine and is not committed.

#### Scenario: operator updates the remote URL

- GIVEN the local repo with `remote.origin.url = https://github.com/GenarLoya/gym-api.git`
- WHEN the operator runs
  `git remote set-url origin https://github.com/GenarLoya/my-rpg.git`
- THEN `git remote get-url origin` returns
  `https://github.com/GenarLoya/my-rpg.git`
- AND `.git/config` is not staged, committed, or pushed by this change

#### Scenario: PR does not modify `.git/config`

- GIVEN the rename change is applied on a feature branch
- WHEN `git diff master -- .git/config` is run
- THEN the diff is empty (because `.git/config` is per-machine and
  not part of the PR's tracked files)

## ADDED Requirements

### Requirement: rename is exhaustive in tracked sources

After the rename change is applied, a repo-wide search for the old
identifiers (`gym-api`, `gym_api`) MUST return zero matches in tracked
files, with the documented exclusions listed below.

#### Scenario: tracked files contain no old identifier

- GIVEN the rename change is applied on the feature branch
- WHEN the operator runs
  `git grep -nE 'gym-api|gym_api' -- ':!package-lock.json' ':!bun.lock' ':!openspec/project.md' ':!openspec/config.yaml' ':!.atl/skill-registry.md' ':!node_modules' ':!.git'`
- THEN the command exits 0 with no output

#### Scenario: exclusions are explicitly documented

- GIVEN the rename change is applied
- THEN the following files are allowed to still mention `gym-api`:
  - `package-lock.json` and `bun.lock` (lockfile metadata; deferred to a later change)
  - `openspec/project.md` and `openspec/config.yaml` (already updated by `sdd-init`; intentionally reference the rename history)
  - `.atl/skill-registry.md` (one historical comment about the directory rename; preserved)
  - `node_modules/` and `.git/` (not tracked or regenerated)
