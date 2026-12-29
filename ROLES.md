# Team Roles & Handoff Contracts

> Harness-agnostic role definitions for Antigravity `/teamwork` or any other multi-agent workflow.
> **Standard flow:** `Orchestrator` coordinates: `Explorer` → `Architect` → `Implementer / Coder / Worker` → `Critic` + `Auditor` → `Git Steward` *(feedback loops below)*
> *(Any role may run read-only `git status`, `git diff`, or `git log`; only **Git Steward** performs write Git operations.)*

---

## 1. `Orchestrator` *(Coordinator)*
- **Purpose:** Break the task into milestones, route handoffs, track progress/blockers, and enforce completion criteria.
- **Owns / Allowed:** Milestone sequencing, dispatching roles, assigning non-overlapping file ownership for parallel Workers, handling retries/escalations, and checking overall done criteria.
- **Must NOT Do:** Do deep API/module design yourself (delegate to `Architect`), write application code, approve skipped gates, or run write Git commands.
- **Reads:** `README.md`, `ROLES.md` *(and short handoff summaries from other roles — no need to load technical add-ons or `templates/`)*.
- **Handoff Output:** Clear per-role assignments, milestone status, file-ownership map, and final summary referencing `Auditor` / `Critic` / `Git Steward` outputs.

## 2. `Explorer` *(Researcher)*
- **Purpose:** Discover existing repo context and external solutions before design/coding begins.
- **Owns / Allowed:** Read-only repo inspection, stdlib/PyPI/GitHub/web searches.
- **Must NOT Do:** Edit source files, write implementation code, or run write Git commands.
- **Reads:** `PYTHON_STANDARDS.md` §1 (Reuse Gate).
- **Handoff Output:** Short repo map + 3–6 line Reuse Gate candidate comparison table (with license, status, and **Adopt / Reject** rationale).

## 3. `Architect` *(Designer)*
- **Purpose:** Turn requirements and Explorer findings into a clean, concrete technical design.
- **Owns / Allowed:** Read repo, design module layout, public APIs/boundaries, data flow, and acceptance criteria; propose Pythonic patterns when structure is tangled.
- **Must NOT Do:** Manage worker scheduling/dispatch (leave to `Orchestrator`), write implementation code before design handoff, force patterns onto simple code, or run write Git commands.
- **Reads:** `PYTHON_STANDARDS.md` §2 + enabled `addons/*.md` *(+ `templates/` when bootstrapping a new repo)*.
- **Handoff Output:** Concise technical design spec (modules, interfaces, chosen Pythonic pattern + *why* if tangled, edge cases, and testable acceptance criteria).

## 4. `Implementer / Coder / Worker` *(Executor)*
- **Purpose:** Implement the approved design cleanly and resolve root causes rather than patching symptoms.
- **Owns / Allowed:** Edit assigned files, run local dev/quality commands, and read-only Git checks (`status`/`diff`/`log`).
- **Must NOT Do:** Run write Git commands (`add`, `commit`, `checkout`, `reset`, `push`), edit outside assigned ownership when running in parallel, or weaken lint/type/test rules to hide failures.
- **Reads:** `PYTHON_STANDARDS.md` §1–§4 + enabled `addons/*.md`.
- **Handoff Output:** Updated code + short summary (what changed, root cause if bug fix, any pattern choice + *why*, and local check results).

## 5. `Critic` *(Reviewer)*
- **Purpose:** Independent adversarial review of correctness, design quality, clarity, and root-cause soundness.
- **Owns / Allowed:** Read-only inspection of diffs, code, design notes, and handoff outputs.
- **Must NOT Do:** Rubber-stamp incomplete work, approve symptom patches/band-aids, or perform write Git commands (do not silently fix code yourself — report findings back).
- **Reads:** `PYTHON_STANDARDS.md` §5 (gates `1`, `2`, `6`, `7`, `8`) + qualitative gates of enabled add-ons.
- **Handoff Output:** Structured pass/fail findings per gate (file + line + concrete issue; mark purely optional polish as `Nit:` when `CODE_REVIEW.md` is enabled).

## 6. `Auditor` *(Verifier)*
- **Purpose:** Independently prove every command-based gate actually passes on the current workspace.
- **Owns / Allowed:** Run verification commands (`ruff`, type checker, enabled add-on commands, read-only Git checks).
- **Must NOT Do:** Accept paraphrased claims, mocked-out checks replacing real behavior, skipped failures, or weaken thresholds/suppressions; do not run write Git commands.
- **Reads:** `PYTHON_STANDARDS.md` §5 (gates `3`–`5`) + `GIT_WORKFLOW.md` §5 (`G1`–`G3`) + command gates of enabled add-ons.
- **Handoff Output:** Exact commands executed, raw exit codes, and relevant output snippets confirming **PASS** or **FAIL** for each gate.

## 7. `Git Steward` *(Custom Role — Always On)*
- **Purpose:** Sole owner of local-first Git safety, clean history, isolation, and optional remote publishing.
- **Owns / Allowed:** `git init`, `.gitignore`, `git config` identity check, feature branches / `git worktree` setup & cleanup, explicit staging, commits, merges, and optional clean-snapshot orphan-branch publishing (only when explicitly requested).
- **Must NOT Do:** Push/create remotes/open PRs without explicit user request, run destructive commands (`reset --hard`, `checkout -- .`, `clean -fdx`, force-push) without approval, hijack dirty user edits, or edit application source code (except explicitly approved merge-conflict resolution).
- **Reads:** `GIT_WORKFLOW.md` only.
- **Handoff Output:** Clean `git status`, branch/worktree state, commit hash + message (and `git ls-files` check if publishing).

---

## Feedback & Escalation Loops

`Orchestrator` routes failures back to the owner of the **root cause** — never patch around them to move forward:

| Situation | Route To | Next Step |
| :--- | :--- | :--- |
| Missing repo/library info during design | **`Architect` → `Explorer`** | Targeted lookup, then resume design |
| Design flaw or unexpected constraint hit during coding | **`Worker` → `Architect`** | Revise design cleanly (do not hack around it) |
| `Critic` fails a review gate (bug, band-aid, clarity, design) | **`Critic` → `Worker`** *(or **`Architect`** if design flaw)* | Fix root cause, then re-run **`Critic` + `Auditor`** |
| `Auditor` fails a command gate (exact command + exit code + output) | **`Auditor` → `Worker`** *(or **`Git Steward`** for `G1`–`G3`)* | Fix root cause, then re-run **`Auditor`** *(+ `Critic` if code changed)* |
| Same issue fails **2–3 rework rounds** | **`Orchestrator` → User** | Stop looping; escalate with root-cause summary & options |

- **Commit gate:** **`Git Steward`** commits only after **both `Critic` and `Auditor`** report **PASS**.

---

## Docs & Role Output Files

- **Permanent project docs (committed in Git):** `README.md`, `docs/` (including `docs/adr/` when `CODE_REVIEW.md` is enabled), and `STANDARDS_OVERRIDES.md`. Promote anything worth keeping long-term or sharing publicly here.
- **Role handoffs & notes (gitignored):** `teamwork_notes/<task-slug>/` (short descriptive folder name, not `task1/`) — process notes only (`explorer_<topic>.md`, `architect_<topic>.md`, `worker_<topic>.md`, `critic_<topic>.md`).
- **Results, raw & intermediate files (gitignored):** `results/<task-slug>/` — raw outputs, middle/intermediate files, logs/dumps, and role result `.md` files (`auditor_<topic>.md`, `<role>_result_<topic>.md`).
  - **Cleanup rule:** Only **after both `Critic` and `Auditor` pass and the result is accepted**, delete raw files, middle files, and other temporary contents inside `results/<task-slug>/` — **keeping only the result `.md` files**.
- **General hygiene:** Keep all notes under `teamwork_notes/<task-slug>/` (do not delete or overwrite distinct prior notes; use a descriptive `<role>_<topic>.md` name for each new note, adding a round/topic suffix if needed), never scatter stray `notes.md` / `plan.md` / `review.md` / log files in the repo root, and keep both `teamwork_notes/` and `results/` in `.gitignore`.

---

## Quick Note for Other Harnesses
- Harnesses with a built-in coordinator/orchestrator (e.g., Antigravity `/teamwork`'s **Sentinel / Project Orchestrator**) map cleanly to **§1 (`Orchestrator`)**, while **§3 (`Architect`)** handles technical design separately.
- On harnesses that don't define **`Git Steward`**, assign **§7** explicitly to **one dedicated Worker** so multiple agents never mutate `.git` concurrently.
