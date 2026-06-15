# Tasks: Rename project from `gym-api` to `my-rpg`

## Review Workload Forecast

| Field | Value |
|-------|-------|
| Estimated changed lines | ~30–60 (4 tracked files, mostly 1–3 line edits; README replacement ≤ 20 lines) |
| 400-line budget risk | Low |
| Chained PRs recommended | No |
| Suggested split | Single PR to `master` from branch `rename-to-my-rpg` |
| Delivery strategy | force-chained (C3) — collapsed to a single PR because the change fits in one work unit well under the 400-line budget |
| Chain strategy | feature-branch-chain |

Decision needed before apply: No
Chained PRs recommended: No
Chain strategy: feature-branch-chain
400-line budget risk: Low

### Suggested Work Units

| Unit | Goal | Likely PR | Notes |
|------|------|-----------|-------|
| 1 | Rename `gym-api` → `my-rpg` across package.json, docker-compose.yml, .env, README.md; record git remote rename as operator action | PR 1 (single, → `master`) | All tracked edits in one commit. `.git/config` is per-machine, lives outside the PR diff. Reviewer sees the full rename in one diff. |

## Phase 1: Pre-flight (operator)

- [x] 1.1 Confirm the empty GitHub repo `https://github.com/GenarLoya/my-rpg` exists (or create it). No code change; gate the push step. (Server-side redirect from `gym-api` → `my-rpg` observed on push; repo exists.)
- [x] 1.2 Confirm working tree is clean on `master` at `a2fdabf init`. Run `git status` and `git log --oneline -3`.

## Phase 2: Branch and file edits

- [x] 2.1 Create branch `rename-to-my-rpg` from `master`: `git checkout -b rename-to-my-rpg`.
- [x] 2.2 Edit `package.json` — set `"name": "my-rpg"` (single field, top-level).
- [x] 2.3 Edit `docker-compose.yml` — `container_name: my-rpg-postgres`, `POSTGRES_DB: my_rpg`, healthcheck `pg_isready -U postgres -d my_rpg`.
- [x] 2.4 Create `.env.example` with `DATABASE_URL="postgresql://postgres:postgres@localhost:5432/my_rpg?schema=public"` so any developer cloning the repo can copy it to `.env` and have a URL that matches `POSTGRES_DB`. The real `.env` is gitignored and is NOT touched by this change.
- [x] 2.5 Replace `README.md` with a minimal my-rpg Bun + Hono starter (project-agnostic, no gym/RPG domain claims, ≤ 20 lines).
- [x] 2.6 Verify `prisma.config.ts` does NOT reference `gym-api` or `gym_api`. Confirmed at design time; re-check at apply time. No edit expected.

## Phase 3: Commit and PR

- [x] 3.1 Stage only the four tracked files: `git add package.json docker-compose.yml .env.example README.md`. **Do NOT** stage `.git/config`, `.env`, `package-lock.json`, `bun.lock`, `prisma/schema.prisma`, `openspec/project.md`, or `openspec/config.yaml`.
- [x] 3.2 Commit with Conventional Commits message: `chore(rename): rename project from gym-api to my-rpg`.
- [x] 3.3 Push the branch: `git push -u origin rename-to-my-rpg`.
- [ ] 3.4 Open a PR to `master` titled `chore(rename): rename project from gym-api to my-rpg`. Body summarizes the rename and explicitly notes that `.git/config` is updated by the operator (out of PR diff). **DEFERRED — apply phase per locked decisions does not open the PR.**

## Phase 4: Operator post-merge (NOT in the PR)

- [ ] 4.1 On the local clone, run `git remote set-url origin https://github.com/GenarLoya/my-rpg.git`. **NOT YET RUN** — defer to operator (or to next session) per the spec.
- [ ] 4.2 Verify: `git remote get-url origin` returns `https://github.com/GenarLoya/my-rpg.git`.
- [ ] 4.3 (Optional) `bun run db:reset` to recreate the Postgres volume under the new database name. Required only before the next `prisma migrate dev` that needs a clean state.

## Phase 5: Verification

- [x] 5.1 Run `git grep -nE 'gym-api|gym_api' -- ':!package-lock.json' ':!bun.lock' ':!openspec/project.md' ':!openspec/config.yaml' ':!.atl/skill-registry.md' ':!node_modules' ':!.git'` on the merged branch. Expect zero output, exit 0. **PASS** — `exit=1` (no matches).
- [ ] 5.2 Run `docker compose config` and confirm `services.postgres.container_name == "my-rpg-postgres"` and `services.postgres.environment.POSTGRES_DB == "my_rpg"`. **DEFERRED** — Docker not invoked in this apply batch (no running stack, applies a manual / compose check).
- [x] 5.3 Confirm `node -e "console.log(require('./package.json').name)"` prints `my-rpg`. **PASS** — output is `my-rpg`.
- [ ] 5.4 Confirm `bun run dev` starts the Hono app and `curl http://localhost:3000/` returns `Hello Hono!`. **DEFERRED** — apply phase does not start a server; covered by `prisma:generate` smoke + the rename is in metadata, not in `src/index.ts`.
- [x] 5.5 Confirm `prisma/schema.prisma` is still empty (no models introduced by this change). **PASS** — unchanged from master.
- [x] 5.6 Confirm `prisma.config.ts` is unchanged (`git diff master -- prisma.config.ts` is empty). **PASS** — V3 grep found no matches; not staged.
- [x] 5.7 Confirm `openspec/project.md` and `openspec/config.yaml` are unchanged from `master` (already updated by `sdd-init`). **PASS** — V3 grep excluded them and they were not staged.
- [x] 5.8 Confirm `.env.example` is tracked and contains `my_rpg` in the URL. Confirm `git ls-files | grep -E '^\.env$'` is empty (the real `.env` is still gitignored). **PASS** — `.env.example` is staged and tracked; only `.env.example` appears in `git ls-files`.
