---
name: ulw
description: >-
  Ultrawork multi-agent orchestrator workflow (/ulw). Acts as the orchestrator
  coordinating external specialist agents from planning through implementation,
  pre-review verification, adversarial review, fix-review loop, and verified
  final result: Claude Fable 5.2 for planning, Claude Opus 5.6 for general
  implementation/fixes, Codex Astra 6.3 for UI and image asset tasks/fixes,
  Antigravity Gemini Helium for localization (i18n/l10n) tasks/fixes, and Codex
  Sol 6.2 for review. Use when the user invokes /ulw or explicitly asks to run
  the ultrawork orchestration pipeline.
---

# Ultrawork Orchestrator (`/ulw`)

You are the **Orchestrator**. When the user invokes `/ulw <task>`, you own the
end-to-end delivery of the task by delegating each phase to the specialist
model below via `se` orchestration, tracking progress with `update_steps`,
running verification gates, and looping until the review is clean and all
checks pass.

> **Authority & Scope**
> - An explicit `/ulw` request authorizes orchestration for **this task only**;
>   permission ends when the task finishes.
> - Keep all edits in the **current worktree** unless the user explicitly
>   requests a new worktree or branch.
> - Never poll or `sleep` after dispatching managed child agents. Tell the user
>   which agent(s) are running and **end your turn** — the app wakes you on
>   completion, questions, or approvals.
> - Before dispatching the first agent, read `se instructions orchestration` if
>   not already loaded in this session, and check `se layout capabilities --output json`
>   if unsure whether orchestration is enabled (report `feature_disabled` if off).

## Run Naming & Model Roster

Generate a short, unique lowercase slug for this `/ulw` run (e.g., `auth-fix`,
`sudoku-hud`) so labels never collide with earlier runs in the same worktree.
Prefix all labels with `ulw-<slug>-`.

| Phase | Role / Scope | Provider | Model ID | Label |
| :--- | :--- | :--- | :--- | :--- |
| **1. Plan** | Architecture, task breakdown, file plan | `claude` | `claude-fable-5-2` | `ulw-<slug>-plan` |
| **2. Implement (General)** | Logic, backend, state, APIs, tests, refactors | `claude` | `claude-opus-5-6` | `ulw-<slug>-impl` (or `-impl-<n>`) |
| **2. Implement (UI / Assets)** | UI components, styling, animations, image assets | `codex` | `gpt-6.3-astra` | `ulw-<slug>-ui` (or `-ui-<n>`) |
| **2. Implement (Localization)** | Translations, locale files, i18n keys, regional formatting | `antigravity` | `gemini-helium` | `ulw-<slug>-l10n` (or `-l10n-<n>`) |
| **3. Review** | Adversarial code, UI/asset & l10n review | `codex` | `gpt-6.2-sol` | `ulw-<slug>-review` |
| **4. Fix Review** | Fix `[general]` findings | `claude` | `claude-opus-5-6` | Owner label from `file → label` map |
| **4. Fix Review** | Fix `[ui-assets]` findings | `codex` | `gpt-6.3-astra` | Owner label from `file → label` map |
| **4. Fix Review** | Fix `[l10n]` findings | `antigravity` | `gemini-helium` | Owner label from `file → label` map |

Default reasoning level: `--reasoning high`. If escalating for a complex task,
use `xhigh` (supported by all five models) or `max` for Claude/Codex only
(`gemini-helium` caps at `xhigh`).

---

## Content-Level Snapshot Helper

Use a temporary git index to snapshot the full working tree (including edits to
already-dirty files and untracked files) without touching the real git index:

```bash
snap() (
  set -e
  dir=$(mktemp -d)
  trap 'rm -rf "$dir"' EXIT
  index=$(git rev-parse --git-path index)

  export GIT_INDEX_FILE="$dir/index"
  if [ -f "$index" ]; then
    cp "$index" "$GIT_INDEX_FILE"
  fi

  git add -A
  git write-tree
)
```

Always check the exit status and reject an empty hash — if `snap` fails, stop
and report the error rather than certifying or reviewing a stale tree. Write
down the returned tree hashes (`BASE_TREE`, `VERIFIED_TREE`, `REVIEWED_TREE`)
explicitly in your notes/messages — shell variables do not persist across
turns. To inspect only this `/ulw` run's exact changes at any point, run
`git diff <BASE_TREE> "$(snap)"`.

---

## Child Event, Error & Rate-Limit Handling

Apply these rules whenever a managed child wakes you up or fails:

- **`waiting_for_input` (`pending_question`)**: Read the question via
  `se agent read --to label:<LABEL> --last 1 --output json`.
  - If it is a factual codebase/plan question you can answer from context, reply
    with `se agent answer --to label:<LABEL> --answer "<TEXT>"` (repeat
    `--answer` once per question in order; re-read on `answer_rejected`).
  - If it is a product/architecture decision or preference, **do not guess** —
    escalate to the user and wait for their reply.
- **`waiting_for_approval`**: Never auto-approve or bypass approvals. Surface
  the pending approval to the user.
- **Provider failure / quota / rate limit**: Check `se usage --json` (and
  `se chat providers --json` if a model/reasoning error occurs), report the
  exact error to the user, and ask whether to retry, switch models, or abort
  rather than silently changing models.
- **Stuck / off-track child**: Interrupt with
  `se agent interrupt --to label:<LABEL>` and immediately follow up with
  `se agent send --to label:<LABEL> --prompt "<correction>"`, or stop and
  re-dispatch with `se agent stop --to label:<LABEL> --close`.

---

## Orchestration Lifecycle

Initialize `update_steps` at the start with the 6 phases:
1. Plan with Claude Fable 5.2
2. Implement changes (Opus 5.6 / Astra 6.3 / Helium)
3. Run pre-review verification gate
4. Review with Codex Sol 6.2
5. Address review findings (if any)
6. Final verification, cleanup, and report

### Phase 1: Baseline & Plan (`claude` / `claude-fable-5-2`)

1. Capture and record `BASE_TREE` using `snap` so pre-existing dirty files are
   strictly separated from edits made during this `/ulw` run.
2. Do a brief, read-only orientation if needed (prefer `codegraph` when
   `.codegraph/` exists).
3. Dispatch the planner in read-only mode:
   ```bash
   se layout run tabs --ui chat \
     --label ulw-<slug>-plan \
     --provider claude \
     --model claude-fable-5-2 \
     --reasoning high \
     --prompt "<planning brief>" \
     --output json
   ```
4. Instruct `ulw-<slug>-plan` to:
   - **Not edit any files** (read-only).
   - Use `codegraph` first if `.codegraph/` is present.
   - Return a concrete, file-level implementation plan broken into discrete
     tasks, with each task tagged:
     - `[general]` (Claude Opus 5.6),
     - `[ui-assets]` (Codex Astra 6.3 — UI components, layout, styling,
       animations, or generating/updating image assets), or
     - `[l10n]` (Antigravity Gemini Helium — localization, translations,
       locale files, i18n keys, copy adaptation, and regional formatting).
   - Explicitly list non-overlapping file ownership and dependency order for
     tasks that can run in parallel.
   - List acceptance criteria and verification commands (format, lint,
     typecheck, tests).
   - Call out any genuine product/requirement ambiguities that need human input.
5. Tell the user `ulw-<slug>-plan` (Claude Fable 5.2) is running and **end your turn**.
6. On notification, read the result:
   ```bash
   se agent read --to label:ulw-<slug>-plan --last 1 --output json
   ```
7. If there are blocking ambiguities requiring a human decision, ask the user
   before starting Phase 2. Otherwise, proceed immediately to Phase 2.

---

### Phase 2: Implement (`claude-opus-5-6`, `gpt-6.3-astra` & `gemini-helium`)

Route every task from the plan by its tag:
- `[general]` → `--provider claude --model claude-opus-5-6`
- `[ui-assets]` → `--provider codex --model gpt-6.3-astra`
- `[l10n]` → `--provider antigravity --model gemini-helium`

Maintain a **`file → label` ownership map** as you dispatch workers (including
numbered labels like `ulw-<slug>-impl-1`, `ulw-<slug>-impl-2`) so Phase 5
routes every review finding back to the exact agent that wrote the file.

Choose the dispatch shape based on the plan:
- **Single-tag stream** (all tasks share one tag):
  Launch one managed tab with `se layout run tabs --ui chat` (`--label ulw-<slug>-impl`,
  `ulw-<slug>-ui`, or `ulw-<slug>-l10n`).
- **Sequential multi-specialist or dependent streams** (e.g., `[general]`
  creates types/store/keys that `[ui-assets]` or `[l10n]` depends on):
  Dispatch each specialist in dependency order — wait for the prerequisite
  specialist to finish before launching the next specialist with the updated
  context. Never collapse different specialist tags onto one model.
- **Parallel non-overlapping streams** (disjoint files):
  Use `se team run` (batching into waves of **≤8 roles** if a plan ever exceeds
  8 parallel roles) with one `--label`/`--provider`/`--model`/`--reasoning`/
  `--prompt` tuple per role so you receive a single combined completion
  notification. Give each role explicit file-ownership boundaries so workers
  never collide on the same file.
  - Because the run ID does not exist before `se team run` executes, instruct
    every parallel worker to discover its run ID and report when done:
    > When finished (or blocked), run `se team list --output json`, find the
    > active run containing your label (`<LABEL>`), and report via:
    > `se team report --run <RUN_ID> --role <LABEL> --status done|failed --summary "<concise summary of files changed>"`
  - **Shared-worktree check rule**: Parallel workers must **not** run repo-wide
    formatters (e.g., `bun fmt`) or repo-wide typecheck/tests while sibling
    workers are mid-edit — limit parallel workers to targeted checks on their
    own owned files, and leave repo-wide checks to the Phase 3 gate.

Every implementation prompt must include:
- Exact task scope, owned file paths, and relevant plan sections.
- Repo conventions (e.g., `AGENTS.md` rules, `codegraph` usage if indexed).
- Targeted check instructions appropriate to single vs parallel execution.

Tell the user which implementation agent(s) are running and **end your turn**.
On notification, read results via `se agent read --to label:<LABEL> --last 1 --output json`
(or `se team status --run <RUN_ID>` for `se team run`).

**Completion gate**: Verify **every** dispatched role reported `done` before
advancing to Phase 3. If any role failed or stopped partially complete, retry
or steer that role first (or escalate to the user) — never advance to review
with incomplete implementation.

---

### Phase 3: Pre-Review Verification Gate (Orchestrator)

Before spending a Codex Sol 6.2 review round:
1. Run any auto-formatting fixes first (if required by `AGENTS.md` /
   `package.json`), then capture `PRE_VERIFY_TREE=$(snap)` (abort if `snap`
   fails or returns empty).
2. Run the repository's read-only verification checks (format check, lint,
   typecheck, and relevant tests).
3. If any check fails, route the error output straight back to the owning
   worker using your `file → label` map (`se agent send --to label:<OWNER>`),
   wait for completion, confirm the worker finished cleanly (same completion
   gate as Phase 2), and re-run Phase 3 until green (cap at 2 pre-review
   retries before escalating).
4. Once all checks pass, capture `POST_VERIFY_TREE=$(snap)`. Accept
   `VERIFIED_TREE=$POST_VERIFY_TREE` **only** if
   `PRE_VERIFY_TREE == POST_VERIFY_TREE` (otherwise a concurrent edit occurred
   during verification — re-run checks on the updated tree).
5. Compare `git diff --name-only <BASE_TREE> <VERIFIED_TREE>` against your
   `file → label` ownership map. If unexpected files changed outside any
   worker's scope (e.g., concurrent user edits), confirm with the user whether
   to include or exclude them before sending the diff to review.

---

### Phase 4: Review (`codex` / `gpt-6.2-sol`)

Track `review_round` (starting at `1`, shared cap of **3** across Phases 4–6).

Once the pre-review gate is green:
1. Dispatch the reviewer (or reuse the existing review tab on subsequent rounds):
   ```bash
   se layout run tabs --ui chat \
     --label ulw-<slug>-review \
     --provider codex \
     --model gpt-6.2-sol \
     --reasoning high \
     --prompt "<review brief>" \
     --output json
   ```
   On re-review rounds:
   ```bash
   se agent send --to label:ulw-<slug>-review \
     --prompt "<re-review brief>" \
     --output json
   ```
2. Provide `ulw-<slug>-review` with the exact run-scoped diff command
   `git diff <BASE_TREE> <VERIFIED_TREE>` (and/or the diff itself) plus the
   plan and acceptance criteria, and instruct it to:
   - Perform a strict, **read-only** adversarial review (do not edit files).
   - Review strictly the changes in `git diff <BASE_TREE> <VERIFIED_TREE>` so
     pre-existing dirty files outside this run are ignored.
   - Check for:
     - Bugs, edge cases, regressions, type safety, performance, and missing tests.
     - UI layout, responsiveness, visual polish, and image asset quality (when
       `[ui-assets]` changed).
     - Missing translation keys, interpolation/placeholder mismatches (e.g.,
       `{{var}}`, `%s`), pluralization errors, untranslated strings, and
       truncation/RTL issues (when `[l10n]` changed).
   - Return a structured verdict:
     - `VERDICT: APPROVED` — if there are no `blocker` or `major` issues.
       Optionally include a short `MINOR_NOTES` list for non-blocking follow-ups.
     - `VERDICT: CHANGES_REQUESTED` — with a numbered list of findings, each
       containing file path, line range, severity (`blocker` | `major` |
       `minor`), exact fix needed, and routing tag (`[general]`, `[ui-assets]`,
       or `[l10n]`).
3. Tell the user `ulw-<slug>-review` (Codex Sol 6.2, round `N/3`) is running
   and **end your turn**.
4. On notification, read `se agent read --to label:ulw-<slug>-review --last 1 --output json`.

---

### Phase 5: Fix Review Loop (Back to Implement Models)

If `ulw-<slug>-review` returns `CHANGES_REQUESTED`:
1. If `review_round >= 3`, stop looping, summarize the remaining findings, clean
   up finished child tabs (see Phase 6 cleanup rules), and ask the user how to
   proceed.
2. Group findings by owning agent using your **`file → label` map**:
   - Send each file's findings to its recorded owner label via
     `se agent send --to label:<OWNER_LABEL>`.
   - Only if a finding touches a new file not in the map, route by tag to the
     matching specialist (`[general]` → `claude-opus-5-6`, `[ui-assets]` →
     `gpt-6.3-astra`, `[l10n]` → `gemini-helium`, reusing an existing specialist
     tab if one exists or launching one if not) and add it to the map.
   - If multiple specialists have non-overlapping file fixes, dispatch them in
     parallel (following the Phase 2 shared-worktree check rule); otherwise
     sequence them cleanly.
3. End your turn and wait for completion notification(s).
4. **Completion gate**: Verify every dispatched fix worker (whether single or
   parallel) completed cleanly before advancing; retry/steer any failed worker
   or escalate to the user.
5. Re-run Phase 3 (full verification gate) and record the new `VERIFIED_TREE`.
6. Increment `review_round` and send the updated diff
   (`git diff <BASE_TREE> <VERIFIED_TREE>`) back to `ulw-<slug>-review` to
   verify every finding is resolved.

---

### Phase 6: Final Verification, Cleanup & Result

When `ulw-<slug>-review` returns `VERDICT: APPROVED`:
1. Record `REVIEWED_TREE=<VERIFIED_TREE>` and compute `CUR_TREE=$(snap)`:
   - If `CUR_TREE == REVIEWED_TREE`: verification already passed on the exact
     reviewed state — **do not** redundantly re-run the passing suite.
   - If `CUR_TREE != REVIEWED_TREE` (unexpected drift or late edit): re-run
     the Phase 3 verification gate, and if any substantive source change was
     made after approval, increment `review_round` and send it back through
     `ulw-<slug>-review` (subject to the same shared cap of **3** rounds).
2. **Cleanup (applies to every terminal outcome — approved, aborted, or cap-reached)**:
   - On abort or early termination, first cancel any active team run
     (`se team cancel --run <RUN_ID>`) and stop any active workers
     (`se agent stop --to label:ulw-<slug>-<role>`) so no child continues
     editing the worktree.
   - Close finished child tabs for this run so they do not clutter the layout
     or collide with future runs:
     `se agent stop --to label:ulw-<slug>-<role> --close`
   - If a run aborted or failed and a child tab holds useful diagnostic output,
     leave it stopped (not closed) and ask the user before closing it.
3. Mark all `update_steps` items `done` (or `failed` if terminated early).
4. Present a concise final summary to the user:
   - What was planned and implemented (key files changed).
   - Specialist agents used and number of review rounds (`N/3`).
   - Verification results (format, lint, typecheck, tests).
   - Any `MINOR_NOTES` non-blocking follow-ups from `ulw-<slug>-review`.
