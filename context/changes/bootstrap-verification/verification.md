---
bootstrapped_at: 2026-12-22T20:03:37Z
starter_id: 10x-astro-starter
starter_name: "10x Astro Starter (Astro + Supabase + Cloudflare)"
project_name: homequest
language_family: js
package_manager: npm
cwd_strategy: git-clone
bootstrapper_confidence: first-class
phase_3_status: ok
audit_command: npm audit --json
---

## Hand-off

```yaml
starter_id: 10x-astro-starter
package_manager: npm
project_name: homequest
hints:
  language_family: js
  team_size: solo
  deployment_target: cloudflare-pages
  ci_provider: github-actions
  ci_default_flow: auto-deploy-on-merge
  bootstrapper_confidence: first-class
  path_taken: standard
  quality_override: false
  self_check_answers: null
  has_auth: true
  has_payments: false
  has_realtime: false
  has_ai: false
  has_background_jobs: true
```

### Why this stack

A solo developer building a small family task web app (up to 10 users, headroom for 100) in three after-hours weeks needs a stack that ships quickly and that coding agents handle well. The 10x Astro Starter is the recommended default for a JavaScript web app and clears all four agent-friendly gates: TypeScript throughout, convention-based layout, wide training-data coverage and current documentation. Per-person access links need a database for tokens and roles, which Supabase provides; the starter's login flow is not required and access keys replace it. The weekly list renewal is a light scheduled job that fits the edge runtime, so no external worker is needed for the MVP. Cloudflare Pages is the starter default, and CI runs on GitHub Actions with auto-deploy on merge. Scaffolding confidence is first-class, so occasional manual steps are possible.

## Pre-scaffold verification

| Signal      | Value                                                     | Severity | Notes                                                        |
| ----------- | --------------------------------------------------------- | -------- | ------------------------------------------------------------ |
| npm package | not run                                                   | -        | cmd_template starts with `git clone`                         |
| GitHub repo | przeprogramowani/10x-astro-starter last pushed 2026-10-29 | fresh    | `gh` not installed; read from api.github.com with curl       |

## Scaffold log

**Resolved invocation**: `git clone https://github.com/przeprogramowani/10x-astro-starter .bootstrap-scaffold && cd .bootstrap-scaffold && npm install`
**Strategy**: git-clone
**Exit code**: 0
**Starter commit**: d85617c (2026-10-29, "chore: bump Node to 26 and lint-staged to 17 (#15)")
**Files moved**: 50 files and 1 symlink (`AGENTS.md -> CLAUDE.md`), plus `node_modules/`
**Conflicts (.scaffold siblings)**: none
**.gitignore handling**: moved silently
**.bootstrap-scaffold cleanup**: deleted

Earlier attempts: the first one did not spawn (aborted, nothing written). The second ran inside the agent sandbox, which does not allow creating `.git/` in the workspace, and `git clone` exited 1. The leftover directory was removed and the command was rerun outside the sandbox.

Install warnings: `ERESOLVE` peer override (eslint 10 vs eslint-plugin-react 7.37.5); `EBADENGINE` for `astro-eslint-parser@3.1.0` and `eslint-plugin-astro@3.2.1` (require node `^22.22.3 || ^24.16.0 || >=26.3.0`, local is v24.4.0). `.nvmrc` pins 26.13.0.

## Post-scaffold audit

**Tool**: npm audit --json
**Summary**: 2 CRITICAL, 4 HIGH, 14 MODERATE, 0 LOW
**Direct vs transitive**: 0/1/3/0 direct of total 2/4/14/0

npm reports a fix as available for every entry. Nothing was patched.

#### CRITICAL findings

- `vite` 8.3.0 - 8.3.6 (transitive): network-exposed development server permits remote code execution. GHSA-p4f5-76q4-ffq7. Fixed in 8.3.7.
- `cross-spawn` 7.0.0 - 7.1.0 (transitive): command and argument injection on Windows. GHSA-ghv9-86vm-4v8m (critical), GHSA-m6qr-m48x-3xhh and GHSA-w3gc-668g-rf8f (high). Fixed in 7.1.1.

#### HIGH findings

- `wrangler` 3.108.0 - 4.170.0 (direct): via `miniflare`.
- `miniflare` 3.20250204.0 - 5.20261129.0-beta (transitive): via `ws`.
- `@cloudflare/vite-plugin` (transitive): via `miniflare`, `wrangler`, `ws`.
- `ws` 8.0.0 - 8.22.2 (transitive): memory exhaustion DoS via unbounded automatic pong responses. GHSA-37g9-w4hg-h9qr. Fixed in 8.23.0.

#### MODERATE findings

- `astro` (direct): GHSA-r3h5-4585-7x3w (`@astrojs/node` image endpoint file read), GHSA-mh32-jxcr-mh9f (low, XSS in dynamic tag names), and via `svgo`.
- `eslint` (direct): via `minimatch`.
- `typescript-eslint` (direct): via `@typescript-eslint/*`.
- `minimatch` (transitive): GHSA-g3hv-75wg-m249, GHSA-c859-jr93-m5j4.
- `semver` (transitive): ReDoS, GHSA-rfgr-cjwv-66j6.
- `css-what` (transitive): GHSA-4x64-245j-54h4, GHSA-2xp8-p559-r942, GHSA-9j36-46c5-8qff.
- `css-select`, `svgo` (transitive): via `css-what`.
- `@eslint/config-array`, `@typescript-eslint/eslint-plugin`, `@typescript-eslint/parser`, `@typescript-eslint/type-utils`, `@typescript-eslint/typescript-estree`, `@typescript-eslint/utils` (transitive): via `minimatch`.

#### LOW / INFO findings

None.

## Hints recorded but not acted on

| Hint                    | Value                |
| ----------------------- | -------------------- |
| bootstrapper_confidence | first-class          |
| quality_override        | false                |
| path_taken              | standard             |
| self_check_answers      | null                 |
| team_size               | solo                 |
| deployment_target       | cloudflare-pages     |
| ci_provider             | github-actions       |
| ci_default_flow         | auto-deploy-on-merge |
| has_auth                | true                 |
| has_payments            | false                |
| has_realtime            | false                |
| has_ai                  | false                |
| has_background_jobs     | true                 |

## Next steps

Next: a future skill will set up agent context (CLAUDE.md, AGENTS.md). For now, your project is scaffolded and verified — happy hacking.

Differences between the hand-off and what the starter ships:

- The starter is configured for Cloudflare Workers (`wrangler.jsonc`, README), not Cloudflare Pages. No cron trigger is configured yet.
- `.github/workflows/ci.yml` runs lint, `astro check`, build and a smoke test on `master`. It has no deploy step.

Useful manual steps:

- `git init -b master` to match the CI branch filter (or edit the workflow), then `npx husky` to activate the pre-commit hook (`package.json` has no `prepare` script).
- Switch to the Node version in `.nvmrc` (26.13.0).
- Copy `.env.example` to `.env` and set `SUPABASE_URL` and `SUPABASE_KEY`.
- Rename `10x-astro-starter` to `homequest` in `package.json` and `wrangler.jsonc`.
- Address audit findings per your project's risk tolerance.
