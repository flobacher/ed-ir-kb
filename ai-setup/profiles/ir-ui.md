<!-- Paste as §0 + §1 at the top of ir-ui/AGENTS.md, replacing the old §1, §6 and the
     "Stage isolation" paragraph of §7. -->

## 0. Profile

Shared agents and skills (`.github/agents`, `.github/skills`) read every repo-specific value from this
table. They come from the `ai-delivery` plugins (`knowledge-base/ai-setup/marketplace`) — edit them there, not here.

| Key | Value |
|---|---|
| Role | React SPA; **consumes** the `ir-service` contract |
| Counterpart | `../ir-service` (BFF) |
| Siblings (read-only) | `../ir-service`, `../interactivereporting` (legacy) |
| Verify | `npm run lint && npm run typecheck && npm test` |
| Verify (full) | Verify + `npm run generate-api:check && npm run test:e2e:edge` |
| Test count | Vitest summary line (`Tests  N passed`) |
| Docs root | `migration_docs/` (+ `docs/documentation.md` as-built) |
| Docs index check / build | `npm run docs:index:check` / `npm run docs:index` |
| Citation keys | local: `GO` `DL` `DOM` `DDS` `BE` `DEP` `EN` `FEAT` `LAY` `TEST` `AUTH` `PTN` `D1–D13` `§9.x` (table: `frontend/frontend-implementation-waves.md` §6.1); `BCS`…`BSYN` → `../ir-service/documentation/DOCS-INDEX.md` |
| Plans | `migration_docs/frontend/plans/` |
| Waves | `migration_docs/frontend/implementation_waves/wN.md` |
| Wave status | `wN.md` header `Status:` + `frontend-implementation-waves.md` §4 board |
| Memory in | `migration_docs/frontend/pattern-library.md` (§3 index + §5 anti-patterns, then matching `PTN-nn`) |
| Memory out | `pattern-library.md` (rules: `migration-docs` instructions) + `docs/documentation.md` |
| Contract | `openapi.yaml` — ir-ui's own copy, generates the client (`npm run generate-api`). Not yet synced from `../ir-service/documentation/openapi.yaml` (Q-3, deferred); `migration-checker` reports drift between the two |
| Research sources | provider `../ir-service/src` + `documentation/as-built/01-endpoints/` · contract `openapi.yaml` + `src/shared/api/generated/schema.ts` · shipped `src/` + `src/mocks/` · legacy `../interactivereporting/src/main/webapp/WEB-INF/app/` · design: Figma via `figma` skill (node ids only) |
| Migration checks | `migration_docs/frontend/migration-checks/` |
| Commit format | `<JIRA-KEY>: <text>` |
| Never commit | `.wave/`, `.npmrc`, `coverage/`, `playwright-report/`, `test-results/`, `.DS_Store`, secrets |
| Notify | — |

## 1. Source-of-truth precedence (higher wins; never silently follow the lower)

1. Shipped code: `src/`, `eslint.config.js`, `vite.config.ts`, `package.json`
2. `FROZEN` paths in `../ir-service/documentation/openapi.yaml` (the backend owns the contract; ir-ui's copy has no `FROZEN` markers)
3. Shipped `../ir-service/src` — integration on **non-frozen** paths only
4. Legacy source `../interactivereporting` — behaviour (`legacy-lookup` skill)
5. Memory: `pattern-library.md` (`PTN-nn`)
6. The plan / wave file being executed
7. Analysis docs (`EN`/`FEAT`/`LAY`/`BE`/`DEP`/`TEST`/`DOM`/`DL`) and the master plan

On conflict follow the higher source **and record it** (plan deviation or finding). Waves `w2`–`w7`
predate Wave 1 — expect conflicts.

## 6. Agents & skills

| Say | Runs |
|---|---|
| "plan wave <N>" / "plan <Jira/feature>" | `feature-planner` skill → plan folder, fact-checked by `plan-checker` |
| "check plan <path>" / "fix plan check <path>" | `plan-checker` agent |
| "run plan <path>" (add "gated" to pause per plan) | `plan-runner` skill |
| "implement <plan>" | `implementer` agent |
| "code review <BASE> [plan]" | `code-reviewer` agent |
| "migration check <feature>" | `migration-checker` agent |
| any visual work | `figma` skill (repo-local) — **ask for the node id, never speculate** |
| legacy AngularJS behaviour | `legacy-lookup` skill (repo-local) |

Path-scoped rules still apply automatically: `fsd-slices`, `data-fetching`, `testing`, `ui-gds`,
`migration-docs` (`.github/instructions/`).
