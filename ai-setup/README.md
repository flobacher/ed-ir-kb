# Unified AI setup — `ir-service` + `ir-ui`

> **Partly superseded (2026-11-20).** `shared/` and `sync.sh` are gone: the agents and skills now ship as the
> `ai-delivery` plugins in [`flobacher/ed-copilot-plugin`](https://github.com/flobacher/ed-copilot-plugin) (DECISIONS.md 20–22). Read "run `sync.sh`" below as
> "install the plugins and delete the repo's old copies" ([its README](https://github.com/flobacher/ed-copilot-plugin#readme)).

**Status:** draft for team review · 2026-11-17

## Why

The two repos grew separate Copilot setups for the same job:

- **ir-service** plans the work, fact-checks the plan, then runs it unattended, with subagents.
- **ir-ui** runs a five-stage pipeline, with a human approval gate and a handoff file between stages.

Both use the same ideas: look up docs through an index, never invent an `[OPEN]` value, shipped code
beats stale wave text, at most 2 review loops. They implement them twice and differ in the details.
Problems this causes today:

- The ir-service skills call `implementer`, `code-reviewer`, `rubber-duck` and `oc-debugger`, which are
  not in the repo. So `plan-runner` only works on one person's machine.
- Absolute personal paths: `/Users/SD68A/…` in ir-service, `C:\Users\SDGAB\…` in ir-ui.
- **Two API contracts.** ir-ui generates its client from its own `openapi.yaml` (32 paths, 0 `FROZEN`).
  The real contract is `ir-service/documentation/openapi.yaml` (33 paths, 38 `FROZEN` markers).
- Neither side has a clear winner on integration. ir-service says "ir-ui `src` wins", but ir-ui has only
  shipped W1, while the backend has built W2–W6.
- ir-ui points to backend docs at a path that doesn't exist (`documentation/migration_docs/backend/`).
- The ir-ui wave status board says W1 is TODO, but the code says it shipped. Only the PR stage writes the
  board, and that stage was skipped.

## The design in one paragraph

The **same agents and skills are copied, byte for byte, into both repos**. Their single source is this
folder, and `sync.sh` copies them over. Whatever differs between the repos (commands, paths, memory file,
commit format) sits in **one table, `AGENTS.md` §0 Profile**, which the shared files read. Everything
specific to one stack stays local: architecture rules, version pins, path-scoped instructions, Figma,
changelog, Confluence. The workflow is the backend's (planner → checker → runner), because it fact-checks
plans before any code is written. ir-ui keeps its gates through **gated mode** and keeps its pattern
library as **Memory out**.

## Layout

```
ai-setup/                              ← single source (this folder)
├── README.md                          ← this file
├── sync.sh                            ← copy into both repos; --check = drift gate
├── profiles/ir-service.md             ← paste into ir-service/AGENTS.md as §0, §1, §9
├── profiles/ir-ui.md                  ← paste into ir-ui/AGENTS.md as §0, §1, §6
└── shared/.github/
    ├── agents/
    │   ├── implementer.agent.md       ← new (was missing from the repo)
    │   ├── code-reviewer.agent.md     ← new (was missing from the repo)
    │   ├── plan-checker.agent.md      ← from ir-service, made repo-neutral
    │   └── migration-checker.agent.md ← from ir-service, made repo-neutral + checks the counterpart repo
    └── skills/
        ├── feature-planner/           ← from ir-service; plan-checker replaces rubber-duck
        ├── plan-runner/               ← from ir-service; + gated mode, memory out, wave status, PR body
        └── docs-lookup/               ← merges ir-ui skill-citations + skill-token-efficiency
```

## The workflow (same in both repos)

```text
"plan wave 3"          feature-planner ── explore agents (one per Profile research source)
                              │            → PROGRESS.md · open-questions.md · child plans
                              └─ plan-checker (check → fix)        → PLAN-CHECK.md: READY?
   answer blocking Q-n
"run plan <folder>"    plan-runner  per plan:  implementer → verify → commit
       [gated]                                 code-reviewer (fresh, sees only BASE + plan)
                                               implementer fixes ≤ 2 rounds → verify (full) → commit
                                    folder done: memory out → wave status → PR body
   you push + open the PR
"migration check X"    migration-checker → migration-check-N.md (legacy vs this repo vs counterpart)
```

## What changes per repo

### ir-service

| Today | Unified |
|---|---|
| `.github/skills/{feature-planner,plan-runner}` | replaced by the shared versions (`sync.sh`) |
| `.github/agents/{plan-checker,migration-checker}` | replaced by the shared versions |
| `implementer`, `code-reviewer` (only on one person's machine) | committed, shared |
| `rubber-duck` review in feature-planner | `plan-checker` (stronger: checks every claim, has a fix mode) |
| `oc-debugger` mention in AGENTS.md §8 | remove, or commit the agent (Q-4) |
| `/Users/SD68A/IdeaProjects/…` | relative `../<repo>` |
| macOS sound/notification inline in agents | optional Profile **Notify** |
| `changelog-maintainer`, `confluence-updater` | unchanged, repo-local |
| AGENTS.md §1, §2, §9 | replaced by `profiles/ir-service.md` |

### ir-ui

| Today | Unified |
|---|---|
| `skill-wave-coder/reviewer/tester/docs/pr` + `skill-wave-handoff` | **delete** → `plan-runner` (+ `gated`), `implementer`, `code-reviewer` |
| `.github/prompts/wave.prompt.md`, `wave-execution-pipeline.md` | **delete** / mark superseded → "plan wave N", then "run plan … gated" |
| Wave §4 tests (Tester stage) | assigned to child plans §5 by feature-planner; checked by plan-checker |
| Wave §5 docs + pattern harvest (Docs stage) | plan §6 + plan-runner "memory out" |
| Status board (PR stage) | plan-runner folder completion |
| `.wave/wN/stageK-*.md` handoffs (git-ignored) | `PROGRESS.md` + plan §9 post-execution records (committed) |
| `skill-citations`, `skill-token-efficiency` | `docs-lookup` (shared); key table stays in `frontend-implementation-waves.md` §6.1 |
| `skill-figma`, `skill-legacy-lookup` | move to `.github/skills/{figma,legacy-lookup}/SKILL.md`; fix the legacy path to `../interactivereporting` |
| `skill-citations` backend pointer `../ir-service/documentation/migration_docs/backend/` | Profile **Citation keys** → `../ir-service/documentation/DOCS-INDEX.md` |
| own `openapi.yaml` | unchanged for now; becomes a read-only copy synced from ir-service in a later wave (Q-3) |
| path-scoped `fsd-slices`, `data-fetching`, `testing`, `ui-gds`, `migration-docs` | unchanged (`code-reviewer` applies them to the diff) |
| AGENTS.md §1, §6, §7 stage isolation | replaced by `profiles/ir-ui.md` |

## Decisions (defaults in this draft)

| Id | Decision | Why |
|---|---|---|
| D1 | **Copilot CLI** runs the skills and agents in both repos. IDE chat still gets `AGENTS.md` and the path-scoped instructions for interactive work. | Subagents and `tools:` restrictions in agent files work the same everywhere, including Windows. The tool names in agent frontmatter are CLI names. |
| D2 | Backend workflow everywhere. ir-ui's gates become `gated` mode. | Plans are fact-checked before code. Each review runs in a fresh context. Durable plan records replace scratch handoffs. |
| D3 | One contract, owned by ir-service. ir-ui keeps a synced copy, so CI does not need the sibling checkout. **Deferred** to after the switch-over (Q-3); until then ir-service's `FROZEN` paths still win in ir-ui. | Two contracts have already drifted (see Why). |
| D4 | Precedence: shipped code > `FROZEN` contract > counterpart shipped code on non-frozen paths > legacy (behaviour) > memory > plan/wave > analysis. | Fixes the circular rule about who wins on integration. A frozen contract binds both repos. |
| D5 | One commit format: `<JIRA-KEY>: <text>` + Copilot co-author trailer. | It is the existing ir-service history style. |
| D6 | Repos are siblings in one folder (`<root>/{ir-service,ir-ui,interactivereporting,datahub,…}`). | Lets every path be relative. ir-ui today expects `../../interactivereporting`. |
| D7 | Keep both docs-index generators (Java, Node). Only their output format is the same (it already is). | Each repo keeps its own toolchain. Merging them gains nothing. |
| D8 | Single source in `knowledge-base/ai-setup`, plus `sync.sh --check` in CI. | No submodule or package for 8 Markdown files. |

## Open questions

| Id | Question | Default |
|---|---|---|
| Q-1 | ~~Do the ir-ui devs (Windows/JetBrains) have Copilot CLI?~~ **Answered:** they have a GitHub Copilot license, which includes Copilot CLI. Still to check: the org admin has the Copilot CLI policy enabled, and each dev can run `copilot` in PowerShell 6+. | D1 |
| Q-2 | ~~Which commit format wins?~~ **Answered:** `<JIRA-KEY>: <text>` in both repos (D5). | D5 |
| Q-3 | ~~Should ir-ui adopt the frozen contract now?~~ **Answered:** later, after the switch-over. `sync.sh` no longer copies the contract. | — |
| Q-4 | ~~`oc-debugger`: commit it or drop the reference?~~ **Answered:** drop the reference from ir-service AGENTS.md §8. | drop |
| Q-5 | ~~Where does `ai-setup/` live long-term?~~ **Answered:** `knowledge-base` becomes a git repo. **Revised** (DECISIONS.md 12–13): knowledge-base becomes ir's per-app knowledge repo with submodules, and `ai-setup/` moves to its own plugin repo. | make `knowledge-base` a repo |
| Q-6 | ~~Bring the ir-ui status board up to date?~~ **Answered:** check W1/W1.1 against the code, propose the board update, confirm by hand. | — |

## Rollout

1. Review this draft; answer Q-1…Q-6.
2. ir-service: paste `profiles/ir-service.md` into AGENTS.md, run `./sync.sh`, delete the old copies,
   do a dry run of "plan" on a small feature and compare against the old `feature-planner` output.
3. ir-ui: correct the status board (Q-6), paste `profiles/ir-ui.md`, run `./sync.sh`,
   delete the stage skills, prompt and handoff skill, move `figma` and `legacy-lookup` into skills.
   Run the next wave as "plan wave N", then "run plan … gated".
4. Add `ai-setup/sync.sh --check` to both Jenkinsfiles (or a pre-commit hook) once Q-5 is settled.
