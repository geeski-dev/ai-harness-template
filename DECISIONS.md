# Decisions

Only contested or easily-overturned decisions go here. Accepted entries are not edited; supersede them with a new entry.
Format: decision / why / cost / rejected alternative / revisit when.
Agents: read this before any architectural change. An agent may draft an entry; the human approves it before it is committed. Append, never rewrite.
This is the template's own decision log. It is never copied into projects; they start from a blank
`starter/DECISIONS.md` (D6).

## D1 — Commit `.scratch/` (specs and tickets) and `evals/RESULTS.md`
- **Date / status:** 2026-11-05 / accepted
- **Decision:** `.scratch/<feature>/` (spec.md and issues/NN-*.md from the vendored local-markdown tracker) is committed, not gitignored. `evals/RESULTS.md` is committed once it exists. `traces/` stays ignored.
- **Why:** Claude Code's search tools are ripgrep-based and skip gitignored files by default, so skills that search for a spec or ticket (e.g. `code-review` looking under `.scratch/` for the branch's spec) could miss it if the folder were ignored. Committed specs also sit next to the code they produced, for anyone reading the repo. `evals/RESULTS.md` is the before/after evidence for prompt changes; `traces/` holds raw prompts and model output and is summarized instead.
- **Cost:** History gets noisy: every ticket `Status:` change and disposable ticket file lands in commits.
- **Rejected alternative:** Ignore all of `.scratch/` (clean history; tickets are disposable) — rejected for v1 because of the search risk above, unverified. Commit specs but ignore `issues/` — a reasonable middle ground, deferred until the search behaviour is checked.
- **Revisit when:** After v1. Check whether Claude Code's Grep/Glob find files under an ignored `.scratch/`; if they do, prefer ignoring `issues/` (or all of `.scratch/`) to keep history clean.

## D2 — `DECISIONS.md` is the decision log, not Pocock's `docs/adr/`
- **Date / status:** 2026-11-05 / accepted (v1)
- **Decision:** Contested decisions are recorded in this single file, in the decision / why / cost / rejected alternative / revisit-when format. `CLAUDE.md` tells agents to read it before architectural changes. No `docs/adr/` folder for now.
- **Why:** The research makes the rejected alternative mandatory, because a stateless agent will silently overturn a choice it doesn't know was deliberate; Pocock's ADR template makes it optional. One file is also faster to read whole than a folder.
- **Cost:** The vendored skills (`to-spec`, `to-tickets`, `tdd`, via `docs/agents/domain.md`) look for `docs/adr/` and `GLOSSARY.md` and skip silently when absent, so they never read this file on their own. The only pointer is the `CLAUDE.md` line; if an agent skips it, decisions go unread.
- **Rejected alternative:** Adopt Pocock's `docs/adr/NNNN-slug.md` layout (the skills would read decisions automatically) — deferred, not rejected outright, because it means either loosening our required fields or adding them to his template.
- **Revisit when:** After v1. Options: switch to `docs/adr/` with our fields as the template; or point `docs/agents/domain.md` at `DECISIONS.md` (that edits a vendored file, which `VENDORED.md` forbids, so it would need its own entry).

## D3 — TS-first template; Python support deferred
- **Date / status:** 2026-11-05 / accepted (v1)
- **Decision:** The template targets TypeScript/Node projects. Everything downstream (CLAUDE.md commands, permission rules, git hooks) calls `package.json` script names (`test`, `lint`, `typecheck`, `dev`, `setup`), never tool names, so swapping tools inside the JS ecosystem changes only the stack line in CLAUDE.md and the project's `package.json`.
- **Why:** Most planned projects use this stack. The skills, `.scratch/`, `DECISIONS.md`, git guardrails and commit convention are already language-neutral; only commands, permission rules and the pre-commit hook are tied to the package manager.
- **Cost:** A Python project would need those three places rewritten by hand.
- **Rejected alternative:** A `make`/`just` task-runner contract (one template for any language; extra layer to learn and debug, allow rules written against `make` instead of real tools). Separate per-language templates (simpler files, but two copies that drift). Both deferred, not rejected.
- **Revisit when:** The first non-Node project starts.

## D4 — pnpm is the package manager
- **Date / status:** 2026-11-05 / accepted. Supersedes the `setup` script name in D3 (now `install-hooks`).
- **Decision:** Projects from this template use pnpm (12.x at time of writing). Commands are `pnpm install --frozen-lockfile`, `pnpm test`, `pnpm lint`, `pnpm typecheck`, `pnpm dev`, `pnpm run install-hooks`.
- **Why:** Three defaults that matter with an agent installing code: dependency install scripts are blocked until approved (checked on 12.18: adding `esbuild` stops with `ERR_PNPM_IGNORED_BUILDS`), so a hallucinated or typosquatted package cannot run code on install; versions published less than a day ago are not resolved (default since pnpm 11), a defence against freshly published malicious releases; strict `node_modules`, so code can only import declared dependencies. Also faster installs and less disk.
- **Cost:** pnpm must be installed on each machine (`npm i -g pnpm`). The first install of a Vite project stops at `esbuild`'s build script until `pnpm approve-builds` is run. `npx` becomes `pnpm dlx`/`pnpm exec`; some docs and tools assume npm. `pnpm setup` is a built-in pnpm command, so the hook-installer script is named `install-hooks` and must be called with `pnpm run`.
- **Rejected alternative:** npm (the default everyone knows; none of the three protections without extra configuration). Bun/Yarn not evaluated.
- **Revisit when:** A project needs a tool that does not work under pnpm's strict `node_modules`, or the defaults above change.

## D5 — v1 shape: Pocock's pipeline plus our enforcement layer
- **Date / status:** 2026-11-06 / accepted (v1)
- **Decision:** The workflow skills are vendored unchanged from mattpocock/skills @ `4ae2317` (grill-me, grilling, to-spec, to-tickets, implement, tdd, code-review, codebase-design). Our layer is enforcement only: `CLAUDE.md`, permission rules (`.claude/settings.json`), the PreToolUse guard (`.claude/hooks/guard-bash.sh`), and the pre-commit hook (`scripts/hooks/pre-commit`).
- **Why:** Produces a working, defensible harness for v1. His skills are field-tested; our research's strongest findings (reward hacking via skipped hooks, hallucinated packages) are about enforcement, which his skills don't cover.
- **Cost:** Cold review is his `code-review` (fresh sub-agents, but findings aren't required to be verified by running code). His `implement` would commit without pausing after review, so a `CLAUDE.md` line overrides it. His interview asks in rounds, where the drafts asked one question at a time.
- **Rejected alternative:** Finish the drafted harness (`/spec`, `/slice`, `/cold-review`, `/red-team`, reviewer agent, Stop hook, evals, traced client) — roughly twice the work, and not needed to start building.
- **Revisit when:** After the first project's retro. Candidates: `/red-team` (bare version ~15 min), fork vs delegation for cold review, the Stop hook, the sandbox, CI/branch protection.

## D6 — Harness decisions never leave the template repo
- **Date / status:** 2026-12-15 / accepted
- **Decision:** This file is the template's own log and stays in this repo. Projects start with a blank
  `DECISIONS.md` copied from `starter/DECISIONS.md`; the setup step excludes this file and `starter/` from
  the copy. Files that are copied into projects (`CLAUDE.md`, hooks) state their rules in plain words and
  never cite an entry number.
- **Why:** chess-coach started with five entries about the template, so its first project decision had to
  be D6, and its `CLAUDE.md` cited "D2", an entry about the template, not the project.
- **Cost:** A project agent can't see why a harness rule exists without opening the template repo. Setup
  gains one step (copying the starter).
- **Rejected alternative:** Rename this log to `HARNESS-DECISIONS.md` and keep a blank `DECISIONS.md` at the
  template root (shorter setup, but the template's own `DECISIONS.md` would be empty). One shared file with
  project entries starting at D6 (every project inherits unrelated history).
- **Revisit when:** A project agent makes a wrong call because a rule's text in `CLAUDE.md` wasn't enough
  without its reasoning.

## D7 — chess-coach retro rules go in CLAUDE.md
- **Date / status:** 2026-12-15 / accepted
- **Decision:** Nine rules from the chess-coach retro are added to `CLAUDE.md`: placeholder guard, human runs
  the dev server, no working around denied tools, stage new files before review, no memory saves, red means
  an assertion failure, fixtures from real sources, every commit works, commit messages state verified facts.
- **Why:** Each one closes a gap that happened in the first real project (see the retro notes).
- **Cost:** `CLAUDE.md` grows from 52 to 63 lines; every line is read on every turn. These are rules,
  not enforcement, so the agent can still skip them.
- **Rejected alternative:** Enforce all of them with hooks (only some can be; the dev-server rule gets a guard
  check next). Leave them in the runbook only (the agent never reads the runbook).
- **Revisit when:** A rule is broken twice despite being in `CLAUDE.md`; then it needs a hook, not more words.

## D8 — The template owns the process layer; each project owns its stack layer
- **Date / status:** 2026-12-15 / accepted
- **Decision:** The template supplies the process layer, the same for every project: the `CLAUDE.md` rules
  (workflow, verification, commits, dependencies), the vendored skills, the Bash guard, the pre-commit hook
  script and the decision-log format. Each project owns its stack layer: the stack line and commands in
  `CLAUDE.md`, the tools behind the `test`, `lint`, `typecheck` and `dev` scripts, permission rules for its
  own tools (database, Docker, test runners), and extra checks for its own invariants. Stack-layer changes
  are recorded in the project's `DECISIONS.md`. Process-layer changes happen only in the template, with an
  entry here. A project may add permission rules and hooks; it never removes or loosens a template one.
- **Why:** The next projects differ in shape (a Vite app with a small Node API and SQLite; a pnpm/Turborepo
  monorepo with Postgres), while the process stays the same. Without the split, every project-specific
  permission or check would be a template change, or projects would edit harness rules ad hoc.
- **Cost:** Some files hold both layers (`.claude/settings.json`, `CLAUDE.md`), so a project must add to them
  without loosening what the template put there. A stack-layer improvement in one project doesn't reach
  others until it's folded back into the template.
- **Rejected alternative:** One template per stack (copies drift; D3 already deferred this). Letting projects
  change anything (template rules could be loosened without anyone noticing).
- **Revisit when:** Two projects need the same stack-layer change (fold it into the template), or a project
  needs to change a process-layer rule.

## D9 — The guard blocks starting a dev server
- **Date / status:** 2026-12-15 / accepted
- **Decision:** `guard-bash.sh` refuses commands that start a dev or preview server: package-manager scripts
  named `dev`, `preview`, `start` or `serve` (including `dev:*` and `dev-*`), and `vite` run as a server (not
  `vite build` or `vitest`). It matches only where the package manager or `vite` starts a command, so commit
  messages and searches that mention them pass. 25 new test cases (14 blocked, 11 allowed).
- **Why:** The `CLAUDE.md` rule alone wasn't enough. In chess-coach the agent started `pnpm dev` in the
  background and left a server on a second port running old code, so the human tested the wrong one. A rule
  that has to hold every time belongs in a hook.
- **Cost:** The agent can't start the app even when asked; the human runs it. A determined workaround
  (calling Vite's file directly with `node`) isn't caught. A project script named `start` or `serve` that
  isn't a server gets blocked too; rename it or run it yourself.
- **Rejected alternative:** Let the agent run servers and shut them down afterwards (relies on the same
  obedience that failed). Give the agent its own port (still leaves stale servers and puts `.env` in the
  agent's shell).
- **Revisit when:** A project needs the agent to check a running app; then use tests that start and stop the
  server themselves (e.g. Playwright's `webServer`).

## D10 — Edits to check configs, package settings and harness files ask the human
- **Date / status:** 2026-12-15 / accepted
- **Decision:** `.claude/settings.json` adds ask rules for editing lint, format, TypeScript and test configs;
  `package.json`, `pnpm-workspace.yaml` and `.npmrc`; and the harness files (`CLAUDE.md`, `DECISIONS.md`,
  `.claude/**`, `scripts/hooks/**`, `scripts/install-hooks.sh`, `.github/workflows/**`). Bare names match at
  any depth, so monorepo packages are covered.
- **Why:** The cheapest way for an agent to get green is to loosen the check instead of fixing the code
  (reward hacking, in the research). Those files are also where the pnpm protections and the harness rules
  live. An ask prompt makes every such change visible without forbidding legitimate ones.
- **Cost:** More prompts, mostly during setup and when adding dependencies. Only Claude's file tools are
  covered: a Bash command like `sed -i` or `>` on these files isn't caught (the guard doesn't cover that yet),
  and review still has to. The prompt looks like any other edit prompt, so it relies on the human reading the
  file name.
- **Rejected alternative:** Deny instead of ask (blocks legitimate changes, such as adding a test config).
  Only a `CLAUDE.md` rule (chess-coach showed rules get skipped). A PreToolUse hook that labels the prompt
  `⚠ PROTECTED FILE: <path>`: built and tested, but on Claude Code v2.1.348 neither the VS Code panel nor the
  terminal showed the hook's reason or `systemMessage`, so it added code with no visible effect.
- **Revisit when:** The prompts become noise during normal ticket work; an agent edits one of these files
  through Bash; or Claude Code starts showing a PreToolUse hook's reason in the permission prompt (then bring
  back the labelled prompt).

## D11 — The pre-commit hook scans staged changes for secrets
- **Date / status:** 2026-12-16 / accepted
- **Decision:** `scripts/hooks/pre-commit` runs `gitleaks git --pre-commit --staged --redact
  --ignore-gitleaks-allow` before lint, typecheck and tests, in every repo (with or without `package.json`).
  No gitleaks on PATH = commit refused. Edits to `.gitleaksignore` and `.gitleaks.toml` ask the human.
- **Why:** An API key in git history is exposed for good once pushed, even after it's deleted; the fix is
  rotation and a history rewrite. Projects here use API keys (Anthropic) and some handle personal data.
  Catching it at commit time is the cheapest point. The ignore files are the easiest way to silence a
  finding, so changing them needs the human (the same reasoning as D10).
- **Cost:** gitleaks must be installed on each machine (`brew install gitleaks`). Regex-based: it misses
  secrets with no known pattern and sometimes flags test strings. Inline `gitleaks:allow` comments are
  ignored, so a genuine false positive needs a `.gitleaksignore` entry, which asks the human. A Bash write to
  the ignore files isn't caught by the ask rules. The gitleaks project says it is feature complete and will
  only get security fixes.
- **Rejected alternative:** GitHub push protection only (runs after the commit exists locally, and only on
  push). The pre-commit framework (another dependency for one check). Nothing (relies on `.gitignore` and care).
- **Revisit when:** CI is added (run the same scan there, since a local hook can be skipped), or gitleaks
  stops getting security fixes.

## D12 — Replies lead with the answer and stay short
- **Date / status:** 2026-12-16 / accepted
- **Decision:** `CLAUDE.md` gets a Communication section: answer or outcome first, then key points; plain
  words and bullets; leave out what the reader doesn't need to act or decide; an optional "Details" section
  only when depth genuinely helps. It covers answers and summaries, not PR descriptions.
- **Why:** Long replies are slow to read and bury the point. Putting the answer first keeps even a longer
  reply usable. "Doesn't need to act or decide" gives the agent a test for what to cut.
- **Cost:** A direction, not a limit, so it relies on the agent's judgement; replies may still run long.
- **Rejected alternative:** A hard cap ("at most five key points"): forces the agent to drop something
  important or cram points together when there are more. Doing nothing.
- **Revisit when:** Replies still come back as walls of text, or short replies start leaving out what the
  human needs.

## D13 — PR descriptions use the vendored `pr` skill
- **Date / status:** 2026-12-16 / accepted
- **Decision:** Vendor Pocock's `pr` skill (`SKILL.md` and `CREDITS.md`, upstream `0cf239c`) into
  `.claude/skills/pr/`. PR bodies follow its template: Summary (the smallest visual that makes the point:
  pseudocode, call tree, file tree, diff sketch or diagram), Evidence (before and after), Merge Danger
  (one-way or two-way door, blast radius). D12's Communication rules cover answers and summaries, not PRs.
- **Why:** A PR is read to decide whether to merge. A fixed shape puts what changed, proof it works and the
  risk of merging where the reviewer expects them, and a visual is faster to read than prose. One set of
  rules for PRs avoids D12 and the template pulling in different directions.
- **Cost:** `pr` is on a newer upstream commit than the other vendored skills until the full refresh. Its line
  about `GLOSSARY.md` does nothing until a project has one. The agent picks it up from its description
  ("Use when writing a PR body") without being asked; `/pr` also works.
- **Rejected alternative:** Covering PRs with D12's general rules (no fixed shape, no evidence or risk
  section). Writing our own template (Pocock's already covers it and is maintained).
- **Revisit when:** PR bodies come back long or skip the evidence, or the full vendored-skills refresh lands.

## D14 — Fork mode off, so sub-agents start fresh and Claude waits for them
- **Date / status:** 2026-12-16 / accepted (tested on Claude Code v2.1.348, VS Code panel)
- **Decision:** `.claude/settings.json` sets `"env": {"CLAUDE_CODE_FORK_SUBAGENT": "0"}`. Every sub-agent Claude
  spawns starts with a fresh context (its brief, plus `CLAUDE.md` unless it's Plan or Explore), and Claude can
  wait for it instead of running it in the background.
- **Why:** Fork mode is on by default from v2.1.302. While it's on, Claude can start a fork on its own (a
  sub-agent with the whole conversation so far), and in interactive sessions it can't wait for a sub-agent.
  Cold review depends on the reviewer not seeing the author's conversation: author framing alone can make an
  LLM reviewer miss bugs it would otherwise catch. `code-review`'s two reviewers and `/red-team` both rely on
  this. Whether earlier `code-review` runs used forks is unknown; this removes the question.
- **Tested:** A code word was given in the conversation, then a sub-agent and a fork were each asked for it.
  Without the setting (chess-coach), the fresh sub-agent ran in the background (Claude ended its turn and
  resumed on the hand-back) and didn't know the word; a fork could be spawned and knew it. With the setting
  (harness-dryrun), the fresh sub-agent didn't know the word and Claude stayed in its turn until the report
  came back; a fork couldn't be spawned ("Agent type 'fork' not found").
- **Cost:** No automatic forks (they reuse the parent's prompt cache, so they're cheaper for tasks that need
  the same context). `/subtask` still starts a fork by hand. While a sub-agent runs in the foreground the main
  session waits. Relies on Claude Code reading the variable from the settings `env` block.
- **Rejected alternative:** `"Agent(fork)"` in `permissions.deny` (stops forks, but Claude still can't wait for
  a sub-agent). `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` (Claude waits, but background commands are turned off
  too). A "don't fork" line in `CLAUDE.md` or the skills (guidance, not enforcement).
- **Revisit when:** Claude Code lets a skill or agent definition require a fresh sub-agent, or a release stops
  honouring the setting.

## D15 — `/red-team` reviews the spec cold before tickets are cut
- **Date / status:** 2026-12-16 / accepted (passed the slugify acceptance test)
- **Decision:** Add our own skill, `.claude/skills/red-team/SKILL.md`, run between `/to-spec` and
  `/to-tickets`. It spawns one built-in `Plan` sub-agent with a fixed brief (no summary of the spec or the
  interview) and waits for it (D14). The reviewer reads the spec, `CLAUDE.md`, `DECISIONS.md` and the code the
  spec touches, through seven lenses: drift and added components; can't be sliced; claims vs sources;
  contradictions and uncovered inputs; ambiguity; what the tests won't catch; missing decisions. Findings go
  to `.scratch/<feature>/red-team.md` with a Verdict line each; the human marks verdicts and edits the spec.
  This amends D5: our layer was enforcement only; `/red-team` is the first skill of our own.
- **Why:** The slugify dry run let two spec problems through to code: a misquoted `CLAUDE.md` rule copied into
  the spec, and an NFKD decision that broke story 8 (plus ß, ø, æ). `code-review`'s Spec reviewer caught the
  second, after the code was written. Checking claims against their sources and decisions against stories is
  cheapest before tickets exist. A reviewer that never sees the author's framing misses less.
- **Deliberate choices (small, but could compound):**
  - **No S4.** Severity is S1 (blocks the goal), S2 (blocks a ticket), S3 (costs a session). "Minor but real"
    contradicted the rule that a finding must change the spec, and invited nitpicks. Risk: small issues that
    would have added up go unreported.
  - **At most 8 findings, with an overflow line.** Unlike D12's replies, a cap has a defined job here: it forces
    ranking, and past 8 the reviewer keeps the most severe and says how many it dropped. Risk: a large spec
    loses real S3s; a dropped count that's often above zero means specs are too big or the cap is too low.
  - Findings stay out of the spec, so `/to-tickets` and `code-review`'s Spec reviewer never read rejected
    findings as requirements. The reviewer is told not to read `red-team.md`, so a rerun doesn't anchor on
    the last one.
- **Tested:** Run on the original slugify spec (harness-dryrun @ `b5d4934`, before any code) in a copy with D14
  on. It found both known cases at spec stage: NFKD vs story 8 and the undecomposed letters (both S2, outputs
  checked by running the spec's steps in Node), and the miscited dependency rule (S3). It also found issues the
  dry run missed (locale-dependent lowercasing, `--passWithNoTests` hiding a misplaced test file, an
  unrecorded module boundary). 2 S2 + 6 S3 listed, 3 S3 dropped by the cap; Claude waited for the report and
  wrote only the list to `red-team.md`. The reviewer lost four attempts to zsh quoting in `node -e`, and the
  guard (rule 2) blocked `cat scripts/hooks/pre-commit`; it switched to the Read tool.
- **Cost:** One more step and a sub-agent run per spec. `Plan` has no Edit or Write tool but does have Bash
  (needed: native builds have no Glob or Grep), so "change no files" is an instruction backed by the guard and
  permission prompts, not a hard limit. The severity scale is ours, not from a source. No controlled study
  shows spec red-teaming reduces defects; the Verdict tally is the evidence to watch.
- **Rejected alternative:** Findings appended to the spec under `## Risks` (rejected findings read as
  requirements downstream; reruns anchor on them). A fork or a summary passed to the reviewer (author
  framing). A bounded revision loop where findings go back to the agent (the human decides instead). No cap,
  or keeping S4 (see above). A custom `.claude/agents/` reviewer (`Plan` already lacks Edit and Write).
- **Revisit when:** About a dozen specs have been through it (check the Verdict tally: how many findings were
  real, how often items were dropped, and whether later reviews found things red-team should have); it
  misses a known case; or `Plan` can't be spawned from a skill.

## D16 — Trial: Ship mode in Escape Velocity (reopens D8)
- **Date / status:** 2026-12-28 / accepted as a trial (ends at "Revisit when")
- **Decision:** How the harness behaves in a project depends on that project's mode. A project with no mode
  recorded runs the template exactly as it is. This entry defines one mode, Ship, and trials it in one
  project, Escape Velocity. For that project and for the length of the trial it reopens D8's rule that a
  project never loosens a template rule. In Ship mode the checks stay, and the checking moves from the human
  to automation.
  - **Unchanged in every mode:** the Bash guard's other rules, the secret scan, lint + typecheck + tests
    before every commit, no `--no-verify`, no weakening or deleting tests, fresh sub-agents (D14).
  - **Different in Ship mode (Escape Velocity only, for now):**
    1. Stopping after each ticket's commit, and one ticket per session. An orchestrating session may hand each
       ticket to a fresh sub-agent.
    2. Stopping after `code-review` to wait for the human. The builder may act on review findings itself.
    3. The D10 `ask` rules. Each is sorted into allow, block or ask. Every ask is logged and triaged after the
       run. In an unattended run an ask is refused and logged instead of waiting.
    4. The dev-server block (D9) and "the human runs the install". Both are allowed only inside a cloud
       session. pnpm's release-age rule stays on, and every new dependency is listed in the run's digest.
    5. What `/grill-me` asks. The skill's questions depend on the project's mode. In Ship mode it asks product
       and feature questions only; technical questions are the agent's to settle, and it reports each choice
       with a one-line reason in the run's digest. In a project with no mode recorded, `/grill-me` is
       unchanged: the full grill, technical questions included. Later modes set their own level when they are
       defined (a mode for projects the human must defend would ask more of the human, not less).
  - **Added in Escape Velocity:** CI running the pre-commit checks and the secret scan; branch protection on
    `main` requiring those checks; a cloud setup script and a session-start step that installs the pre-commit
    hook; a check that flags any change to tests, check configs or CI files.
  - **Where the mode is recorded:** Escape Velocity's `CLAUDE.md` names its mode in plain words, and its
    `DECISIONS.md` gets one line saying so. How skills and hooks read the mode is part of what the trial works
    out. Notes from the trial go in the Project scratch pad (`harness-modes-scratchpad.md`). Nothing here
    changes the template's own files yet.
- **Why:** On Escape Velocity the strict process produced dozens of approval prompts per slice, which were
  approved without being read, and the human carried reviewer output between agents by hand. An approval
  nobody reads gives no control. Escape Velocity is a tool to finish and use, not a project to defend line by
  line, so one process for every project didn't fit. Prompted by Lex Fridman #507 (Cherny, Lesse). That is
  practitioner opinion, not evidence, which is why this is a trial.
- **Cost:** Rules are relaxed before there is evidence. For the length of the trial one project differs from
  the template, which D8 was written to prevent. The same skill now behaves differently by project, so a
  session in the wrong mode is a new way to go wrong; the mode has to be stated where the agent reads it.
  Unattended runs can spend a lot of plan usage. Repo hooks and permission rules do not load in Claude Code
  Project threads (docs, checked 2026-12-27), so the trial uses plain cloud sessions, and CI is the only check
  that holds everywhere.
- **Rejected alternative:** A second, faster template (two to maintain, and designed from guesses before any
  run). Recording these changes in Escape Velocity's log (D6). Removing the harness from Escape Velocity
  (loses the guard and the secret scan). Keeping the strict process as is (approvals stay unread).
- **Revisit when:** One unattended cloud run finishes cleanly. Then write the real entries (modes, cloud-aware
  guard, ask-log tuning) with what the trial showed, superseding D8. Stop the trial early if a secret reaches
  a pull request, a test is weakened to get green, or anything lands on `main` without passing checks.

## D17 — Ship mode trial: saving work early, where a ticket runs, and hand checks per feature
- **Date / status:** 2026-12-29 / accepted as part of D16's trial (ends with it)
- **Decision:** Three more differences for Ship mode, in Escape Velocity only, for the rest of D16's trial.
  They continue D16's list.
    6. Work-in-progress commits in a cloud session. The builder commits and pushes to the ticket's branch as
       soon as lint, typecheck and tests pass, before `code-review`, and again after it acts on the findings.
       The title ends "(WIP)". The pull request opens only after the review, and is squash-merged so no WIP
       title reaches `main`. Nothing changes on the human's machine.
    7. Every ticket says where it can run. A `Runs:` line sits next to `Status:` and reads `cloud` or
       `local (reason)`. `/to-tickets` sets it from a rubric about the work: real windows or physical screens,
       a window that must be in front, an unlocked screen, git-ignored files, numbers measured on one
       machine, or a check that has to come before anything is built. A hook on `/implement` refuses a
       `Runs: local` ticket in a cloud session and says why. In an unattended run a ticket with no line
       counts as local.
    8. Hand checks are per feature. A ticket closes on its automated checks. Each hand check goes on
       `.scratch/<feature>/hand-checks.md` as steps or a command the human starts, with what they should see
       and the ticket it came from. The feature is done when the human has run the list, and a failed check
       becomes a ticket. One exception: a check that other tickets rest on is a gate, not a hand check. Its
       ticket is `Runs: local`, and the tickets that rest on it are blocked by it.
  - **Added in Escape Velocity alongside:** a "When to stop and ask" list in its `CLAUDE.md`, including one
    re-run, then stop, for a failing test the change didn't touch.
- **Why:** The first two tickets of the trial, 2026-12-28.
  - Ticket 49 went to a cloud session by build order. It needed real screens, a window in front and
    git-ignored scripts, and nothing on the ticket said so. Its limits had been set on the human's Mac; the
    cloud machine's numbers disagreed with the Mac's, and a test change proposed from them would have loosened
    a test that was correct on the Mac.
  - Its work, 15 files, sat uncommitted in a container that is reclaimed when idle, because the rules put the
    full review before any commit. A cloud session's own prompt to commit conflicted with that rule.
  - A session opened a window and waited five minutes for the human's clicks, twice, and timed out both
    times. The same check took a minute once it was a command the human started.
  - Ticket 29 fitted the cloud and reached a pull request in about 30 minutes, but asked the human four times.
- **Cost:** Work-in-progress commits put unreviewed code on GitHub, on a branch of a public repo. The secret
  scan still runs before each one, but CI does not run on a branch with no pull request, so that code has been
  checked in the cloud machine and nowhere else. `Runs:` is one more line the planner can get wrong, and the
  hook covers `/implement` only. Hooks don't load in Claude Code Project threads. Hand checks at the end find
  a problem later, with more built on top of it, and a list nobody runs is worse than a check per ticket.
- **Rejected alternative:** Marking such tickets `ready-for-human` (that says who builds, and ticket 49 is
  built by an agent, on the Mac). Stating the cloud rule only in `CLAUDE.md` (guidance, not a check). Keeping
  review before every commit in the cloud (work stays unsaved for the length of the ticket). Keeping hand
  checks per ticket in Ship mode (the agent waits for the human, which the mode exists to stop).
- **Revisit when:** D16 is revisited. Sooner if a WIP commit reaches `main`, a ticket marked `Runs: cloud`
  turns out to need the Mac a second time, or the first feature ends with its hand-check list unrun.

## D18 — Ship mode trial: hand checks go in the project's bug bash doc; the private folder is for personal notes
- **Date / status:** 2026-12-29 / accepted as part of D16's trial (ends with it)
- **Decision:** Two changes to D17, in Escape Velocity only, for the rest of the trial.
    - Where hand checks go, and when they are run. D17's item 8 put them in a separate file per feature. They
      go instead in the project's bug bash doc (`docs/bug-bash.md`), a tracked file every session can reach,
      still grouped by feature: one table per feature under "Hand checks by feature", one row per check, with
      the steps or one command the human starts, what they should see, and the ticket. The human runs a bug
      bash every one or two features. The rest of item 8 stands: a ticket closes without its hand checks, and
      a check other tickets rest on is a gate.
    - What a project's private, git-ignored folder is for: personal notes only. Scripts, logs and working docs
      that an agent needs live in the repo.
- **Why:** The project already had a bug bash doc with a table of hand checks, in a git-ignored folder that a
  cloud session cannot see; the ticket 49 session could not add to it. A triage of that folder on 2026-12-29
  found five small personal notes and about forty scripts, a build-notes file and the bug bash doc that held
  nothing personal. They moved into the repo the same day (Escape Velocity pull request #40). One doc the human
  already uses, with a section per feature, beats a new file per feature.
- **Cost:** A hand check can now wait two features, so a problem is found later with more built on it. The bug
  bash doc grows and needs pruning. The moved files are public and stay in history.
- **Rejected alternative:** A separate file per feature (a second place to look). A private repo for the folder
  (a cloud session with two repositories loads hooks from neither, by the Claude Code docs, so the guard would
  be lost). A board or shared workbook for hand checks (new infrastructure for one list).
- **Revisit when:** D16 is revisited. Sooner if a bug bash finds a defect that a per-ticket hand check would
  have caught before more tickets were built on it.
