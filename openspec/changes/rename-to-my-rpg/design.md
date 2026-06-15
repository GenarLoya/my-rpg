# Design: Rename project from `gym-api` to `my-rpg`

## Technical Approach

Mechanical, file-by-file string replacement across the five tracked
files reserved for this change (`package.json`, `docker-compose.yml`,
`.env`, `README.md`, plus an operator-only `.git/config` action). No
new code, no new module layout, no dependency direction changes. The
Prisma 7 schema, the Hono app entry, and the OpenSpec bootstrap
context are out of scope and untouched.

The git remote URL is a local-machine concern, not a tracked source
file, so the proposal/spec record the *required* URL and the apply
phase prints the exact `git remote set-url` command for the operator
to run. The PR diff therefore contains no `.git/config` change — the
remote is updated on the developer's machine before they push.

## Architecture Decisions

### Decision: treat the rename as a single work-unit commit

**Choice**: All five file edits plus the operator's `git remote
set-url` land in a single commit, on a single feature branch
(`rename-to-my-rpg`), merged to `master` as a single PR.

**Alternatives considered**:

- **Per-file commits** (`chore: rename package.json`, `chore: rename
  docker-compose.yml`, …) — rejected: each commit alone breaks the
  stack (rename package.json before docker-compose.yml and
  Prisma-generated logs disagree with the running container). One
  commit preserves the invariant "all identifiers agree at HEAD".
- **Multiple stacked/chained PRs** — rejected: ~7 files, <100
  changed lines, well under the 400-line budget. Chaining would
  force rebase work with zero review benefit.

**Rationale**: Reviewer can see the rename in one diff. CI (future)
can verify the invariant in one run. Rollback is one `git revert`.

### Decision: ship `.env.example` (tracked template) aligned with `POSTGRES_DB`

**Choice**: Create a tracked `.env.example` with the underscore form
`my_rpg` for the database name in `DATABASE_URL`, and use the same
`my_rpg` for `POSTGRES_DB` in `docker-compose.yml`. Container name
uses the hyphen form `my-rpg-postgres` (standard Docker identifier
convention). The real `.env` is gitignored (`.gitignore` line 2) and
is not committed by this change.

**Alternatives considered**:

- Use `my-rpg` (with hyphen) in `POSTGRES_DB` — rejected: PostgreSQL
  identifiers are traditionally snake_case; mixing forms creates
  visual noise (`my-rpg` in container, `my-rpg` in db, `my-rpg` in
  npm name). Underscore form `my_rpg` is the conventional Postgres
  db name for a `my-rpg` project.
- Use `my-rpg` everywhere — rejected: Postgres does not allow
  hyphens in unquoted identifiers, and quoting every reference is
  brittle.
- **Edit the real `.env`** — rejected: `.env` is gitignored
  (`.gitignore` line 2). Editing it locally has no effect on what
  the team sees in the repo, and force-adding it (`git add -f .env`)
  would commit a secret-shaped file and break the project's own
  ignore policy. The standard pattern is a tracked `.env.example`
  template that operators copy to `.env` per machine.

**Rationale**: `my-rpg` for npm/container, `my_rpg` for Postgres db.
`.env.example` carries the canonical `DATABASE_URL` template; the
real `.env` stays per-machine and gitignored. The three identifiers
are different in different contexts but each is the canonical form
for its context. The spec verifies they all agree on the rename
direction.

### Decision: `prisma.config.ts` is verified-no-op

**Choice**: Do not edit `prisma.config.ts`. Verified at proposal
write time that the file does not reference `gym-api` or `gym_api`
(it uses `env("DATABASE_URL")` and relative paths only).

**Alternatives considered**: Touch the file to add a comment —
rejected: out of scope and adds noise.

**Rationale**: Edit only what needs editing. Apply phase re-verifies
by grep.

### Decision: `package-lock.json` and `bun.lock` are out of scope

**Choice**: Leave `package-lock.json` and `bun.lock` untouched in
this change, even though both contain `"name": "gym-api"` in their
metadata. They are regenerated on the next `bun install`.

**Alternatives considered**:

- Run `bun install` in the apply step to refresh `bun.lock` —
  rejected: explicit non-goal per the running brief; also risks
  changing transitive dependency versions if the lockfile is stale.
- Remove `package-lock.json` now — rejected: explicit non-goal;
  belongs to a future "lockfile hygiene" change.

**Rationale**: Lockfiles are managed by their respective package
managers. The rename is recorded in `package.json`; the next install
will reflect it. Documented in the proposal as a known follow-up.

### Decision: git remote update is an operator action, not a commit

**Choice**: The apply phase prints the exact `git remote set-url`
command and the verification step (`git remote get-url origin`). The
operator runs both locally. `.git/config` is never committed,
staged, or pushed.

**Alternatives considered**:

- Commit a snippet to `docs/rename.md` showing the command —
  rejected: the spec already documents the exact command; adding a
  doc file is noise.
- Use a git hook to set the remote — rejected: hooks are per-machine
  and don't get committed either; same problem as `.git/config`.

**Rationale**: `.git/config` is per-machine by Git design. The
change must be made on every clone. The spec captures the contract;
the operator executes it once on the canonical local checkout.

## Data Flow

Not applicable. This change introduces no runtime behavior. The
Hono app continues to return "Hello Hono!" on `GET /`. Prisma
continues to have no models. The Postgres container still serves
the same data directory (which still contains the old `gym_api`
database, or is empty on first run).

```
(rename edits in tracked files)
       │
       ▼
HEAD on rename-to-my-rpg branch
       │
       ├── package.json      name: "my-rpg"
       ├── docker-compose    container_name: my-rpg-postgres
       │                     POSTGRES_DB: my_rpg
       │                     healthcheck -d my_rpg
       ├── .env.example      DATABASE_URL … /my_rpg?schema=public
       ├── .env (gitignored) per-machine, NOT committed
       ├── README.md         minimal my-rpg Bun+Hono starter
       └── (operator-only)   git remote set-url origin … my-rpg.git
```

## File Changes

| File | Action | Description |
|------|--------|-------------|
| `package.json` | Modify | `"name": "gym-api"` → `"name": "my-rpg"`. One field, one line. |
| `docker-compose.yml` | Modify | `container_name: gym-api-postgres` → `my-rpg-postgres`; `POSTGRES_DB: gym_api` → `my_rpg`; healthcheck `pg_isready -U postgres -d gym_api` → `pg_isready -U postgres -d my_rpg`. |
| `.env.example` | Create | Tracked template with `DATABASE_URL="…/my_rpg?schema=public"` so the path segment matches `POSTGRES_DB`. The real `.env` is gitignored and not touched. |
| `README.md` | Replace | Minimal my-rpg Bun + Hono starter (project-agnostic, no domain claims). |
| `.git/config` | Operator action | `git remote set-url origin https://github.com/GenarLoya/my-rpg.git` (NOT committed). |
| `prisma.config.ts` | Verify only | Grep at apply time; do not edit. |
| `prisma/schema.prisma` | No change | Out of scope (stays empty). |
| `openspec/project.md` | No change | Already updated by `sdd-init`; protected by `rules.rename`. |
| `openspec/config.yaml` | No change | Already updated by `sdd-init`; protected by `rules.rename`. |
| `src/index.ts` | No change | Generic Hono stub, no domain logic. |

## Interfaces / Contracts

No new interfaces, no API changes, no type definitions. The Hono
app's `GET /` returns `text/plain "Hello Hono!"` exactly as before.

The only "contract" introduced is the rename itself, captured in
`specs/rename/spec.md` and in `proposal.md`'s success criteria.

## Testing Strategy

| Layer | What to Test | Approach |
|-------|-------------|----------|
| Manual / grep | `git grep -nE 'gym-api\|gym_api'` over tracked files (with documented exclusions) | Returns zero matches. |
| Manual / compose | `docker compose config` parses without error and shows new `container_name` and `POSTGRES_DB`. | Documented in spec. |
| Manual / git | `git remote get-url origin` returns the new URL. | Operator runs after `git remote set-url`. |
| Manual / boot | `bun run dev` starts the Hono app on port 3000; `GET /` returns "Hello Hono!". | Sanity check that the rename did not break the entry point. |
| Manual / db | `cp .env.example .env && bun run db:up` brings the renamed container up; `bun run prisma:generate` succeeds against the renamed database URL. | Documented; not run automatically (no CI yet). The real `.env` is per-machine. |

No automated test runner is configured (`openspec/config.yaml`
`testing.strict_tdd: false`). TDD activation is deferred to the
first feature change.

## Migration / Rollout

No data migration. No destructive operation.

**Operator pre-flight (before applying this change):**

1. Confirm the empty repo `https://github.com/GenarLoya/my-rpg`
   exists on GitHub (or will exist before the first push).
2. Be ready to run `git remote set-url origin
   https://github.com/GenarLoya/my-rpg.git` locally after the PR
   merges.

**Apply sequence:**

1. Create branch `rename-to-my-rpg` from `master`.
2. Edit the four tracked files.
3. Commit with a Conventional Commits message
   (`chore(rename): rename project to my-rpg`).
4. Push the branch; open a PR to `master`.
5. **Operator step (NOT in the PR):** after the PR merges, on the
   local clone, run `git remote set-url origin
   https://github.com/GenarLoya/my-rpg.git` and verify with
   `git remote get-url origin`.
6. (Optional) `bun run db:reset` to recreate the Postgres volume
   under the new database name. Only required before the next
   `prisma migrate dev` that wants a clean state.

**Rollback:**

- `git revert <merge-commit>` on `master` restores the old
  identifiers in tracked files.
- `git remote set-url origin https://github.com/GenarLoya/gym-api.git`
  restores the old remote (only if the old repo still exists on
  GitHub).
- No data loss: the Postgres volume is not touched.

## Open Questions

None. All decisions resolved in this design.
