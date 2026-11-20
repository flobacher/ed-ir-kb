<!-- Paste as §0 + §1 at the top of ir-service/AGENTS.md, replacing the old §1, §2 and §9. -->

## 0. Profile

Shared agents and skills (`.github/agents`, `.github/skills`) read every repo-specific value from this
table. They come from the `ai-delivery` plugins (`knowledge-base/ai-setup/marketplace`) — edit them there, not here.

| Key | Value |
|---|---|
| Role | Spring Boot 3 BFF; **owns the API contract** |
| Counterpart | `../ir-ui` (React consumer) |
| Siblings (read-only) | `../ir-ui`, `../interactivereporting` (legacy), `../datahub` (DDS, CONV §1), `../authorization-utilities`, `../eas` |
| Verify | `mvn -B -q test` |
| Verify (full) | `mvn -B -q verify` |
| Test count | sum of `tests` in `target/surefire-reports/*.txt` |
| Docs root | `documentation/` |
| Docs index check / build | `java scripts/BuildDocsIndex.java --check` / `java scripts/BuildDocsIndex.java` |
| Citation keys | local: `BCS`…`BSYN` (table: `implementation_waves/plan-implementation-waves.md` §6.1); `GO` `DL` `DOM` `DDS` `BE` `PTN` → `../ir-ui/migration_docs/DOCS-INDEX.md` |
| Plans | `documentation/plans/` (CONV §4) |
| Waves | `documentation/implementation_waves/wN.md` |
| Wave status | `wN.md` header `Status:` + `plan-implementation-waves.md` board |
| Memory in | `documentation/as-built/` (start with `02-architecture.md`, `08-legacy-parity.md`) |
| Memory out | `documentation/as-built/*` for what shipped + `CHANGELOG.md` (`changelog-maintainer`) |
| Contract | `documentation/openapi.yaml` — **owner**; edits per CONV §5; ir-ui keeps its own copy for now (Q-3) |
| Research sources | consumer `../ir-ui/src` + `src/mocks/` · contract `documentation/openapi.yaml` + `as-built/` · shipped `src/` · legacy `../interactivereporting` · dds `../datahub` (only if DDS is touched) |
| Migration checks | `documentation/migration-checks/` |
| Commit format | `<JIRA-KEY>: <text>` |
| Never commit | `target/`, `logs/`, `temp/`, `.DS_Store`, secrets |
| Notify | `osascript -e 'display notification "Copilot finished" with title "Copilot"'` (optional) |

## 1. Source-of-truth precedence (higher wins; never silently follow the lower)

1. Shipped code: `src/`, `pom.xml`, `application*.yaml`
2. `FROZEN` paths in `documentation/openapi.yaml`
3. Shipped `../ir-ui/src` + MSW fixtures — integration on **non-frozen** paths only
4. Legacy source `../interactivereporting` — behaviour
5. Memory: `documentation/as-built/`
6. The plan / wave file being executed
7. Analysis docs (`BCS`…`BSYN`, `DL`, `DOM`) and non-frozen `openapi.yaml` text

On conflict follow the higher source **and record it** (plan deviation or finding).

## 9. Agents & skills

| Say | Runs |
|---|---|
| "plan <wave/Jira/feature>" | `feature-planner` skill → plan folder, fact-checked by `plan-checker` |
| "check plan <path>" / "fix plan check <path>" | `plan-checker` agent |
| "run plan <path>" (add "gated" to pause per plan) | `plan-runner` skill |
| "implement <plan>" | `implementer` agent |
| "code review <BASE> [plan]" | `code-reviewer` agent |
| "migration check <feature>" | `migration-checker` agent |
| "update changelog" / "cut release" | `changelog-maintainer` skill (repo-local) |
| "sync confluence" | `confluence-updater` agent (repo-local) |
