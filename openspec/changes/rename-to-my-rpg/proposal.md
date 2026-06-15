# Proposal: Rename project from `gym-api` to `my-rpg`

## Intent

The repository was bootstrapped as a gym-management API (`gym-api`), but the
project owner is rebranding it as a generic role-playing game (RPG) backend
(`my-rpg`). The local working copy already carries the new name in its
directory and OpenSpec context, but the **stack itself still says `gym-api`**
in four places: the npm package name, the Postgres container + database, the
Docker healthcheck database argument, and the Git remote. A future GitHub
push or `bun install` would otherwise publish the old name in CI logs, lock
metadata, and the remote URL.

This change finishes the surface-level rename so the stack, the container
runtime, and the git remote all consistently say `my-rpg`. It is a
**pure rename** — no feature work, no Prisma models, no test/lint/format
adoption, no CI. Those belong to subsequent changes.

## Scope

### In Scope

- `package.json` — set `"name": "my-rpg"`.
- `docker-compose.yml` — rename `container_name` to `my-rpg-postgres`,
  `POSTGRES_DB` env to `my_rpg`, and the `pg_isready` healthcheck
  `-d` argument to `my_rpg`.
- `.env.example` — create a tracked template with
  `DATABASE_URL="postgresql://postgres:postgres@localhost:5432/my_rpg?schema=public"`
  so that any developer cloning the repo can copy it to `.env` and
  have a DATABASE_URL that matches `POSTGRES_DB` exactly.
- `README.md` — replace generic Bun/Hono text with a minimal, project-agnostic
  "my-rpg" README (no gym or RPG domain claims).
- Git remote URL — record the rename in this proposal and in `design.md`,
  then run `git remote set-url origin https://github.com/GenarLoya/my-rpg.git`
  as a **local operator action** (not committed; `.git/config` is per-machine).
- `prisma.config.ts` — verify and only edit if it references `gym-api` /
  `gym_api`. (Verified at proposal time: it does not — no edit needed.)

### Out of Scope

- `prisma/schema.prisma` — stays empty. The first model is the next change
  (`bootstrap-rpg-domain`).
- `package-lock.json` and `bun.lock` — both contain `"name": "gym-api"`
  in their metadata. Lockfile contents are regenerated on the next
  `bun install` / `npm install` and are explicitly deferred to a later
  change per the running brief.
- Test runner, linter, formatter, type-check script, CI — none adopted.
  These belong to the first feature change.
- Any code in `src/` — `src/index.ts` is a "Hello Hono!" stub with no
  domain logic and no `gym-api` references.
- Pushing the new repo to GitHub — that is an operator step, not a code
  change. (Documented in design.md.)
- `openspec/project.md` and `openspec/config.yaml` — already updated by
  `sdd-init`. This change MUST NOT modify them.

### Discovered State (as of proposal write)

The orchestrator's preflight described `.env` as `…/gym_api?schema=public`,
but the file on disk already reads `…/my-rpg?schema=public` (this was done
during the `sdd-init` directory refresh). More importantly, `.env` is
listed in `.gitignore` (line 2) and is intentionally **not tracked**, so
editing `.env` would have no effect on what the team sees in the repo.

The change therefore ships a tracked `.env.example` template so that
any developer cloning the repo can copy it to `.env` and have a
DATABASE_URL that matches the Postgres container's `POSTGRES_DB`
(which moves to `my_rpg` per `docker-compose.yml`):

- New `.env.example` value: `postgresql://postgres:postgres@localhost:5432/my_rpg?schema=public`.

The real `.env` file stays gitignored and per-machine. The apply phase
**must not** `git add -f .env`. This keeps `.env.example` ↔
`docker-compose.yml` consistent — they must always agree on the
database name, otherwise `prisma migrate dev` and `pg_isready` will
look at different databases.

## Capabilities

### New Capabilities
- `rename`: project-wide identifier rename from `gym-api` to `my-rpg`
  across the npm package, the Docker stack, the `.env` database segment,
  the README, and the git remote URL.

### Modified Capabilities
- None. No existing specs exist yet (`openspec/specs/` is empty per
  `sdd-init`); this change only establishes the rename contract.

## Approach

Edit each reserved file in place. No new code, no new modules. Group
edits so they can ship as a single work-unit commit. The git remote
change is documented in `design.md` and in this proposal, then executed
by the operator on the local machine with `git remote set-url`. The
apply phase will not commit `.git/config` — it will only print the
exact command and ask the operator to run it.

Verification consists of `grep`-ing the working tree (excluding
`node_modules`, `.git`, `package-lock.json`, `bun.lock`,
`openspec/project.md`, `openspec/config.yaml`) for `gym-api` /
`gym_api` and confirming zero matches, plus a `bun install` to
refresh `bun.lock`'s name field if desired (optional).

## Affected Areas

| Area | Impact | Description |
|------|--------|-------------|
| `package.json` | Modified | `name` field: `gym-api` → `my-rpg` |
| `docker-compose.yml` | Modified | container name, `POSTGRES_DB`, healthcheck `-d` arg |
| `.env.example` | Created | tracked template, `DATABASE_URL` db segment `my_rpg` (to match `POSTGRES_DB`) |
| `README.md` | Replaced | minimal my-rpg README (project-agnostic) |
| `.git/config` | Operator action | `git remote set-url origin https://github.com/GenarLoya/my-rpg.git` (NOT committed) |
| `prisma.config.ts` | Verified-no-op | Confirmed at proposal time; no references to old name |
| `openspec/project.md` | Untouched | already updated by `sdd-init`; protected by `rules.rename` |
| `openspec/config.yaml` | Untouched | already updated by `sdd-init`; protected by `rules.rename` |
| `prisma/schema.prisma` | Untouched | intentionally empty; protected by `prisma_policy` |
| `src/index.ts` | Untouched | generic Hono stub, no domain claims |

## Risks

| Risk | Likelihood | Mitigation |
|------|------------|------------|
| Local Postgres volume retains old `gym_api` database | Med | `bun run db:reset` (which is `docker compose down -v && docker compose up -d`) is the documented way to reinitialize; the change does not require running it during apply, but the operator SHOULD run it before the first `prisma migrate` in the next change. Document in design.md and apply verification. |
| `.git/config` accidentally committed (machine-specific) | Low | Apply phase prints the `git remote set-url` command and verifies it is NOT staged. `.git/config` is in the per-machine `.git/` tree and should never be tracked. |
| `package-lock.json` and `bun.lock` still contain `gym-api` in their `name` field | High (known) | Explicitly out of scope per the running brief. A follow-up change will remove `package-lock.json` (Bun is the primary) and run `bun install` to regenerate `bun.lock`. Document as a follow-up. |
| New GitHub repo (`GenarLoya/my-rpg`) does not exist yet | Med | Operator action: create the empty repo on GitHub before `git push`. Apply phase does not push; it only documents the steps. |
| Inconsistency between `POSTGRES_DB` and `DATABASE_URL` db segment | Low | This proposal explicitly aligns them to `my_rpg` in both files. Spec verifies alignment. |

## Rollback Plan

This change touches only string literals and one operator command.
Rollback is per-file `git checkout` from the previous commit on
`master`:

```sh
git checkout HEAD~1 -- package.json docker-compose.yml .env.example README.md
git remote set-url origin https://github.com/GenarLoya/gym-api.git
```

There is no migration, no schema change, and no persisted state to
migrate. The Postgres volume is not touched by this change (it stays
in the old state until the operator runs `db:reset` for the next
feature change).

## Dependencies

- Operator must create the empty `https://github.com/GenarLoya/my-rpg`
  GitHub repository before any `git push` (out of scope for the PR;
  documented in design.md).
- No code dependency, no package dependency, no Prisma migration.

## Success Criteria

- [ ] `package.json` `name` is `"my-rpg"`.
- [ ] `docker-compose.yml` uses `container_name: my-rpg-postgres`,
      `POSTGRES_DB: my_rpg`, and `pg_isready -d my_rpg`.
- [ ] `.env.example` exists and its `DATABASE_URL` db segment is
      `my_rpg`, matching `POSTGRES_DB` exactly. The real `.env` is
      gitignored and is NOT committed by this change.
- [ ] `README.md` exists, identifies the project as `my-rpg`, and
      contains no gym/RPG domain claims.
- [ ] `git remote get-url origin` returns
      `https://github.com/GenarLoya/my-rpg.git` (operator-verified).
- [ ] `prisma.config.ts` is unchanged (verified at apply time).
- [ ] `prisma/schema.prisma` is empty (no models added by this change).
- [ ] Repo-wide grep for `gym-api` and `gym_api` returns zero matches
      outside the documented exclusions (`node_modules`, `.git`,
      `package-lock.json`, `bun.lock`, `openspec/project.md`,
      `openspec/config.yaml`, `.atl/skill-registry.md` historical
      comment).
