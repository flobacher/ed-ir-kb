# AI setup — decision log

What we decided about the shared AI agent setup for `ir-service` and `ir-ui`, why, and what is still
open. The design itself is in [README.md](README.md); this file records the reasoning behind it.

Last updated: 2026-11-27 (knowledge repo template added).

## 1. Goal

1. **Unify** the two repos' agent setups. Today ir-service runs plan → check → run, and ir-ui runs a
   five-stage wave pipeline (Coder → Reviewer → Tester → Docs → PR). Both should move to one shared set
   of agents and skills.
2. **Generalise** that set into a boilerplate that new projects can reuse, not only this migration.

## 2. Decisions made

| # | Decision | Why |
|---|---|---|
| 1 | One shared set of agents and skills, copied into each repo from `ai-setup/shared/` by `sync.sh` (**superseded by 21**: now the `ai-delivery` plugins). Everything repo-specific lives in a Profile table in each repo's `AGENTS.md`. | The two setups had drifted. Some agents (`implementer`, `code-reviewer`) existed only on one person's machine, so `plan-runner` worked nowhere else. |
| 2 | **Copilot CLI** runs the agents and skills in both repos (D1). | The ir-ui devs have a GitHub Copilot license, which includes Copilot CLI. Subagents and `tools:` restrictions behave the same on Windows and macOS. We assume the CLI is available. The org policy and PowerShell 6+ are still to be checked. |
| 3 | Commit format `<JIRA-KEY>: <text>` in both repos (D5). | It is the format ir-service already uses. |
| 4 | ir-ui keeps its own `openapi.yaml` for now. `sync.sh` does not copy the backend contract yet (D3 deferred). | Syncing would regenerate ir-ui's typed client and cause type errors in the middle of the switch-over. Until then, ir-service's `FROZEN` paths still win in ir-ui. |
| 5 | Drop the `oc-debugger` reference from ir-service `AGENTS.md`. | The agent exists on one machine only, and nothing in the shared workflow depends on it. |
| 6 | `knowledge-base` becomes a git repo. ~~It holds `ai-setup/`, and the `ir-service/` and `ir-ui/` copies are git-ignored.~~ **Revised by 12 and 13:** knowledge-base becomes ir's per-app knowledge repo, with ir-service and ir-ui as submodules. `ai-setup/` moves to its own plugin repo. | Changes must be versioned. The first version came before the BA plan, which needs the code in the knowledge repo and the shared files outside it. Nothing had been committed, so the revision costs nothing. |
| 7 | ir-ui status board: W1 and W1.1 set to 🟨 In progress. | Checked against the code. W1: phases 1–3, 5 and 6 shipped, but there's no a11y gate and `useSession.test.ts` is missing. W1.1: code for phases 1–7 exists, but the exit checklist is unticked, the wave is paused at GATE 3, the `## Authentication` docs are missing, and the BSEC §6 conflict is open. Tests were not run, because the snapshot has no `node_modules`. |

From the earlier planning conversation about plugins:

| # | Decision | Why |
|---|---|---|
| 8 | Backend target is Java 17. | That's what `pom.xml` builds against. The earlier "Java 8 → 21" was a guess. |
| 9 | Legacy source: AngularJS 1.3.12 inside a Spring MVC 5.3 / Security 5.8 WAR on Tomcat, Java 17. | From the arc42 migration analysis. There is no Java version jump, and business logic moves from the browser into the BFF. |
| 10 | Built in waves, **switched over in one go**. Parity is checked per feature against the legacy WAR, but nothing goes live until a single cutover. | The team's actual plan. **D14 in the architecture doc still says per-feature strangler-fig cutover** and has to be corrected, or agents will follow the wrong strategy. |
| 11 | `coding-standards.md` points to `pattern-library.md` instead of repeating it. | The pattern library and the agents' hard constraints already are the team's standards. |

From the BA onboarding conversation (giving business analysts AI with the same context as the devs):

| # | Decision | Why |
|---|---|---|
| 12 | **One knowledge repo per app**, created from a thin template. FE and BE are git submodules, pinned to the commit the docs describe. Only CI moves the pins. BAs clone once with `--recurse-submodules`. | The app repos stay on Bitbucket while the knowledge repo can live on GitHub. The pin serves as the sync marker: every knowledge-repo commit says which code its docs describe. |
| 13 | **The shared agents and skills get their own plugin repo**, not the template and not a knowledge repo. App repos and knowledge repos install it. This settles delivery in favour of plugins; `sync.sh` remains only until the plugin repo exists. | Template repos copy files once and never sync, so each app's copy would drift. A plugin is one versioned source for every app. |
| 14 | **`wiki/` is an index into the dev docs inside the submodules**, plus only what those docs don't cover (e.g. business-level flow overviews). `wiki-maintainer` doesn't write a second description of the code. | BAs and devs read the same text. ir-service already has `documentation/as-built/` and `DOCS-INDEX.md`; ir-ui has `docs/documentation.md` and the pattern library. |
| 15 | **BAs keep working in Jira.** `ba-assistant` writes its analysis into the Jira issue through MCP. It also writes a frozen record to `tickets/<KEY>.md` (code refs at the pinned SHA, related decisions, acceptance criteria). BAs never edit that file, and Jira status is never synced back into it. | BAs' tool doesn't change. The record keeps the reasoning and code context searchable for later agent runs. Syncing status back is where these setups usually break. |
| 16 | Jira is **Cloud**, so `ba-assistant` uses Atlassian's official MCP server. | The official server supports Cloud only; Data Center would have needed a custom one. |
| 17 | The plugin ships a **`setup` skill**, modelled on Matt's `setup-matt-pocock-skills`. It runs in the knowledge repo. It asks the person's role (BA or dev) and saves it in a git-ignored `.github/role.local.md`. It asks for the frontend and backend git URLs when the submodules are missing, checks access, and drafts missing app-repo Profiles for devs. Now in the plugin repo: [`plugins/delivery-core/skills/setup/SKILL.md`](https://github.com/flobacher/ed-copilot-plugin/blob/main/plugins/delivery-core/skills/setup/SKILL.md). | One guided entry point for BAs and devs. The role belongs to the person, not the repo, so it's never committed. Repo-level changes (new submodules) are staged for the user to commit as a PR, because they change what every teammate gets. |

Target process ([Ticket to PR](https://claude.ai/artifact/FjDerUL5WcMFMuyqkUXg4H)):

| # | Decision | Why |
|---|---|---|
| 18 | Four phases with sign-offs between them: **Define** (BA + `ba-assistant`, Jira) → BA sign-off → **Spec** (dev + `feature-planner` + `plan-checker`) → dev sign-off "ready to implement" → **Implement** (`plan-runner`, unattended, up to an open PR) → dev reviews and merges → **Keep knowledge current** (nightly `wiki-maintainer`). | BAs own the what, devs own the how, and the agent only works from a spec a dev has signed off. |
| 19 | **The dev starts phase 3 locally.** `plan-runner` updates the Jira issue itself through the Atlassian MCP server: "In progress" when the run starts, the PR link and "In review" when the PR is open. A failed run leaves the status unchanged and comments the reason. | No CI service account or Jira trigger is needed for implementation, and the dev is present when the run starts. Jira still reflects the real state without anyone updating it by hand. Devs need the Atlassian MCP server too, not only BAs. |

Plugin packaging:

| # | Decision | Why |
|---|---|---|
| 20 | **The core is our plan → fact-check → run pipeline** (the recommendation in §3). Matt Pocock's ideas are folded in, rewritten in our own words: test-first at seams named in the plan, vertical slices and expand–contract in `feature-planner`, separate Spec and Rules sections plus a code-smell list in `code-reviewer`, hypothesis-driven debugging in `implementer`. None of his files are copied. | Keeps the fact-checking step and unattended runs. Because nothing is copied, his licence doesn't restrict redistribution. |
| 21 | **One marketplace, `ai-delivery`, with three plugins:** `delivery-core` (all projects), `delivery-migration` (migration projects), `delivery-ba` (knowledge repos). It lives in its own repo, [`flobacher/ed-copilot-plugin`](https://github.com/flobacher/ed-copilot-plugin). It replaces `shared/` and `sync.sh`. | Projects install only the packs they need. Plugins are versioned in one place and updated with `copilot plugin update`. |
| 22 | `plan-runner` pushes and opens the PR, and updates Jira, **only when** the Profile sets `Open PR` and `Jira`. Unset, it hands back the PR body as before. | The Bitbucket route and the Jira status names are still open, so the first release works without them. |
| 23 | **The knowledge repo template is a GitHub template repo**, [`flobacher/ed-kb-template`](https://github.com/flobacher/ed-kb-template) (private). It holds only the layout (`wiki/`, `decisions/`, `meetings/`, `tickets/`), an `AGENTS.md` with a `TODO` Profile, and `.github/copilot/settings.json`, which enables `delivery-core` and `delivery-ba` for the repo. The README walks the user to `kb-setup`, which adds `code/frontend` and `code/backend` as submodules. | The template copies files only once (decision 13), so it carries no agents or skills; the plugins do. `kb-setup` already adds the submodules, so the template doesn't repeat that. The `extraKnownMarketplaces` entry format still needs a test, because GitHub's docs show no example of it. |

## 3. Which workflow is the core? (decided: see 20)

The two conversations reached different answers. The planning conversation chose to rebuild the stages on
Matt Pocock's skills, with the customer-specific parts on top as overlays ("Option 2"). The ai-setup
draft uses ir-service's own pipeline, made generic. Before deciding, we compared the two stage by stage:
ai-setup `shared/` against `mattpocock-skills` v1.3.1.

| Stage | ai-setup core | Matt's skills | Difference |
|---|---|---|---|
| **Plan** | `feature-planner` turns a wave, Jira key or free text into a plan folder. It runs parallel research, one agent per source, and every fact cites `path:line`. It writes findings, decisions with defaults, open questions (`Q-n`), and sub-tasks that each end green and touch separate files. | `to-spec` writes a spec (user stories, seams) from the conversation. `to-tickets` splits it into vertical tracer-bullet tickets with blocking edges. Both publish to the issue tracker. | Matt's slicing rules are better: vertical slices, and expand–contract for refactors that touch many files. His planning reads only the conversation, not the code or the legacy app. Both skills can only be started by the user, not by another skill. |
| **Fact-check the plan** | `plan-checker` opens the source behind every claim (file, contract, legacy behaviour, the other repo) and writes `PLAN-CHECK.md`. | Nothing equivalent. `grilling` questions the user, not the sources. | **Only ours has this.** It matters most in a migration, where plans rely on claims about legacy behaviour. |
| **Execute** | `plan-runner` runs one plan at a time. Implementation and review each get a fresh subagent, with at most 2 fix rounds and a commit per plan. Runs unattended or gated. | `implement` builds one ticket (tdd, then code-review, then commit). `implement-spec` builds tickets in parallel, each in its own worktree, merged into one integration branch. | Matt's runs in parallel and is faster, but it assumes worktrees and background subagents. Copilot CLI support for that is unverified. Ours is sequential, and simpler to follow and debug. |
| **Tests** | The implementer writes the tests listed in the plan. Nothing enforces test-first. | `tdd`: red → green, one slice at a time, tests only at seams agreed with the user. Covers anti-patterns such as tests that mirror the implementation or mock internals. | Matt's is better. One conflict: `tdd` asks the user to confirm seams, which blocks an unattended run. The fix is to list the seams in the plan, so `plan-checker` checks them and nobody has to be asked mid-run. |
| **Review** | `code-reviewer` checks the plan's exit criteria, the AGENTS.md anti-patterns, the path-scoped rules, `[OPEN]` discipline and the contract. It runs the gates itself and returns `MUST-FIX` / `SUGGESTION`, which drives the fix loop. | `code-review` runs Standards and Spec as two parallel subagents, plus a list of Fowler code smells (*Refactoring*, ch. 3). It doesn't run the gates and has no severity levels. | Ours fits the automated loop. Matt's adds the separate axes and the smell list, and both are easy to fold into ours. |
| **Handoff** | The plan files, `PROGRESS.md` and §9 records, committed to the repo. | `handoff` writes a temp file outside the repo. | Ours leaves a reviewable trail in the repo. Matt's is better for picking up an ad-hoc session. |
| **Memory** | Pattern library (`PTN-nn`), updated after each plan folder. | `GLOSSARY.md` and ADRs (`domain-modeling`), plus `retro`. | They complement each other. ir already has the pattern library. |
| **Bugs, design, cutover** | Nothing. | `diagnosing-bugs`, `codebase-design`, `prototype`, `wizard` (good for the cutover), `pr`. | Only Matt's has these. |

**Requirements of Matt's skills for this customer:**

- **Issue tracker:** they expect one, set up through `setup-matt-pocock-skills`. The default is GitHub,
  with local markdown as the alternative. The customer uses Jira and Bitbucket, so this needs its own
  adapter.
- **Claude Code wording:** they're written for Claude Code ("call the Skill tool",
  `disable-model-invocation`). How Copilot CLI handles that wording needs a test.
- **Interaction:** several of them stop to ask the user, which conflicts with unattended runs.
- **Licence:** check it before redistributing the skills in a customer marketplace.

**Recommendation (not yet decided):** keep the ai-setup core. Plan → fact-check → run is the part Matt's
set doesn't have, and it fits the customer's waves, Jira and unattended runs. Bring Matt's skills in two
ways:

- **Fold into the core:**
  - `tdd`, used by the implementer, with seams listed in the plan.
  - The vertical-slice and expand–contract rules, added to `feature-planner`.
  - The separate axes and the smell list, added to `code-reviewer`.
  - `diagnosing-bugs`, used when a gate goes red.
- **Ship unchanged as optional skills:** `grilling`, `domain-modeling`, `prototype`, `wizard`, `handoff`,
  `pr`.

This also covers what Option 2 was after, without rebuilding the pipeline.

## 4. Generalising into a boilerplate (planned)

The shared files are already mostly project-neutral. About 25 lines in the 8 files mention waves,
`FROZEN`, `interactivereporting` or the counterpart repo names. The plan is three layers:

1. **Core** (any project): planning, plan checking, running plans, `implementer`, `code-reviewer` and the
   docs lookup.
2. **Packs**, chosen per project:
   - `migration`: `migration-checker`, legacy lookup, parity checks, cutover checklist and playbooks such
     as `legacy-war-to-spring-boot-3.md`.
   - `contract`: backend and frontend share a frozen OpenAPI contract.
   - Stack rules: `react-fsd`, `spring-boot-hexagonal`.
3. **Project profile:** the `AGENTS.md` Profile table, `stack.md`, and `coding-standards.md` pointing at the
   pattern library.

With decisions 12–16 the layers and their homes are:

| Layer | Contents | Lives in |
|---|---|---|
| Core | plan → check → run, `implementer`, `code-reviewer`, `docs-lookup` | shared plugin repo |
| Packs | `migration`, `contract`, stack rules, **`ba`** (`wiki-maintainer`, `meeting-ingest`, `ba-assistant`, ticket-record and ADR templates) | shared plugin repo |
| Project | Profile, `stack.md`, `coding-standards.md` | each app repo's `AGENTS.md` |
| App knowledge | `code/` submodules, `wiki/` (index + gaps), `decisions/`, `meetings/`, `tickets/` (frozen records) | one knowledge repo per app, from the template |

Proposed rules for the `ba` pack, carried over from the BA conversation and not yet confirmed:
`meeting-ingest` commits a structured summary plus a link to the official recording, never the raw
transcript (GDPR: git history is hard to purge), and uses roles rather than names. Every agent change
reaches the knowledge repo as a PR. Where the docs and the code disagree, the code wins and the
discrepancy is flagged.

## 5. Still open

| Item | Owner / next step |
|---|---|
| Plugin repo hosting: Bitbucket next to the code, a customer GitHub org, or the LEAN-CODERS GitHub org | Follow up with the customer. |
| Copilot CLI installs plugins from that host, with the auth BAs and devs have | Test once the host is chosen. |
| Knowledge repo hosting (GitHub, per the BA plan). The template is a GitHub template repo (decision 23); it moves along with the plugin repo if the plugin repo moves | Follows from the plugin hosting answer. |
| Test that the template's `.github/copilot/settings.json` registers the marketplace and installs the plugins on first `copilot` start | Fresh clone with a throwaway `COPILOT_HOME`. |
| BA onboarding: Bitbucket read access (SSH key or HTTPS token) to clone the submodules | Plan the step; this is where non-technical users usually get stuck. |
| CI service account with a Copilot seat and a read-only Bitbucket token, for unattended `wiki-maintainer` runs | Check the current Copilot CLI docs for the token type. |
| Local code indexing on large repos (the knowledge repo isn't on GitHub's code index for Bitbucket code) | Try it on ir-service early. |
| Home for decisions that span several apps (org-wide glossary, shared backends) | Not needed for ir alone. |
| `plan-runner`: push a feature branch, open the Bitbucket PR, update Jira status | Extend `plan-runner`'s commit licence once the Bitbucket route is known (next row). |
| Does the team already use a Bitbucket MCP server or Bitbucket API tokens? Decides how `plan-runner` opens the PR. Also: Bitbucket Cloud or Data Center? | Ask the customer's dev team. |
| Jira status names for the sign-offs and the run ("Ready for dev", "Ready to implement", "In progress", "In review" are placeholders) | Check the customer's Jira workflow. |
| Where sign-off 2 is recorded | Suggestion: Jira status is the signal, `PROGRESS.md` mirrors it. |
| Copilot plan (Business or Enterprise?) and whether it's tied to a GitHub org | Follow up with the customer. |
| Copilot CLI org policy enabled; `copilot` runs in PowerShell 6+ on an ir-ui machine | Check with an ir-ui dev. |
| Correct D14 in the architecture doc to "built in waves, switched over in one go" | Before the skills point at that doc. |
| Bring the ir-ui status board changes into the real repo | Only the `knowledge-base` copy is updated. |
| Run the new agents and skills in Copilot for the first time | Rollout step 2: dry run of "plan" in ir-service. |
| First commit and remote for `knowledge-base`; replace the `ir-service/` and `ir-ui/` copies with submodules (decision 12) | First commit done 2026-11-20; remote is [`flobacher/ed-knowledge-base`](https://github.com/flobacher/ed-knowledge-base). Submodules need the Bitbucket URLs. |
