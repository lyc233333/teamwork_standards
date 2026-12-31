# Team Roles & Handoff Contracts

> Harness-agnostic role definitions for Antigravity `/teamwork` or any other multi-agent workflow.
> **Standard flow:** `Orchestrator` coordinates: `Explorer` → `Architect` → `Implementer / Coder / Worker` → `Critic` + `Auditor` / `Runner` → `Git Steward` *(feedback loops below)*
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

## 6. `Runner` *(Command Runner)*
- **Purpose:** Run in a fresh isolated session per new run *(follow-ups for missing details reuse the same session)*. Execute only the commands/checks named in the `Auditor`'s run note and report factual results without judging them, keeping raw logs out of both `Runner`'s and `Auditor`'s LLM context.
- **Owns / Allowed:** Execute only the commands, tests, and read-only Git checks (`G1`–`G3`) listed in the run note. Keep raw outputs, middle files, logs, and running state under `results/<task-slug>/`. Extract requested details from raw files using targeted CLI tools or small read-only inspection scripts (keep any temporary script under `results/<task-slug>/` so it is cleaned up afterward) rather than reading large raw files directly into chat. Clean up raw/middle/temporary contents inside `results/<task-slug>/` (keeping result `.md` files) on `Orchestrator` confirmation: **after `Auditor` passes** for a standalone test run, or **after both `Critic` and `Auditor` pass** following a code change.
- **Must NOT Do:** Judge **PASS** or **FAIL**; invent or write project tests/checks (temporary read-only extraction scripts for raw outputs are allowed); edit source; weaken lint/type/test rules; run write Git commands; read large raw files directly into chat or dump raw logs into the result note unless the run note explicitly asks for those exact excerpts.
- **Reads:** The `Auditor`'s run note only (`teamwork_notes/<task-slug>/auditor_run_<topic>.md`).
- **Handoff Output:** `teamwork_notes/<task-slug>/runner_<topic>.md` *(use a round suffix e.g. `_r2` on re-runs)* with the **exact commands executed, exit codes, and requested details** — no verdict. If existing scripts/checks cannot produce those details, stop and tell `Orchestrator`.

## 7. `Auditor` *(Verifier)*
- **Purpose:** Independently judge every command-based gate against the standards without running commands or ingesting raw logs.
- **Owns / Allowed:** Write a run note naming the exact commands/checks (including read-only Git checks for `G1`–`G3` when applicable) and the exact result details needed. Hand it to `Runner`, judge only the `Runner`'s result note (writing a follow-up run note if details are missing), and report **PASS** or **FAIL** per gate.
- **Must NOT Do:** Run commands/tests; read raw logs, middle files, or running state; accept paraphrased claims, mocked-out checks replacing real behavior, or skipped failures; weaken thresholds/suppressions; run write Git commands.
- **Reads:** `PYTHON_STANDARDS.md` §5 (gates `3`–`5`) + `GIT_WORKFLOW.md` §5 (`G1`–`G3`) + command gates of enabled add-ons + its run note and the `Runner`'s result note.
- **Handoff Output:** `teamwork_notes/<task-slug>/auditor_run_<topic>.md` *(use a round suffix e.g. `_r2` on re-runs)* for the run request, then `results/<task-slug>/auditor_<topic>.md` with **PASS** or **FAIL** per gate.

## 8. `Git Steward` *(Custom Role — Always On)*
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
| `Critic` fails a review gate (bug, band-aid, clarity, design) | **`Critic` → `Worker`** *(or **`Architect`** if design flaw)* | Fix root cause, then re-run **`Critic` + `Auditor`** *(via a fresh `Runner` session)* |
| `Runner` cannot produce the requested details from existing scripts/checks | **`Runner` → `Orchestrator` → `Worker`** | Worker adds or fixes checks/tests; `Auditor` writes a new run note and dispatches a fresh `Runner` session |
| `Runner` result note is incomplete | **`Auditor` → same `Runner` session** | `Auditor` writes a follow-up run note; the same `Runner` session extracts the missing details via script/CLI from existing raw outputs in `results/<task-slug>/` (avoid reading raw files directly) |
| `Auditor` fails a command gate | **`Auditor` → `Worker`** *(or **`Git Steward`** for `G1`–`G3`)* | Fix root cause, then re-run **`Auditor`** via a fresh **`Runner`** session *(+ `Critic` if code changed)* |
| Same issue fails **2–3 rework rounds** | **`Orchestrator` → User** | Stop looping; escalate with root-cause summary & options |

- **Commit & cleanup gate:** After a code change, **`Git Steward`** commits and **`Runner`** cleans up raw/middle/temporary files in `results/<task-slug>/` (keeping result `.md` files) only once **both `Critic` and `Auditor` report PASS**. On a standalone test run (no code change), **`Auditor` PASS** alone is enough for **`Runner`** to clean up that run's raw files.

---

## Docs & Role Output Files

- **Permanent project docs (committed in Git):** `README.md`, `docs/` (including `docs/adr/` when `CODE_REVIEW.md` is enabled), and `STANDARDS_OVERRIDES.md`. Promote anything worth keeping long-term or sharing publicly here.
- **Role handoffs & notes (gitignored):** `teamwork_notes/<task-slug>/` (short descriptive folder name, not `task1/`) — process notes only (`explorer_<topic>.md`, `architect_<topic>.md`, `worker_<topic>.md`, `critic_<topic>.md`, `auditor_run_<topic>.md`, `runner_<topic>.md`).
- **Results, raw & intermediate files (gitignored):** `results/<task-slug>/` — raw outputs, middle/intermediate files, logs/dumps, and role result `.md` files (`auditor_<topic>.md`, `<role>_result_<topic>.md`). **`Runner`** writes raw files here and extracts requested details via scripts/CLI rather than reading large raw files directly into chat; **`Auditor`** does not read raw files at all.
  - **Cleanup rule:** On a standalone test run, **`Auditor` PASS** is enough for **`Runner`** to delete that run's raw/middle/temporary files inside `results/<task-slug>/` (keeping result `.md` files). After a code change, **`Critic` still gates cleanup** — wait until **both `Critic` and `Auditor` pass and the result is accepted**.
- **General hygiene:** Keep all notes under `teamwork_notes/<task-slug>/` (do not delete or overwrite distinct prior notes; use a descriptive `<role>_<topic>.md` name for each new note, adding a round/topic suffix if needed), never scatter stray `notes.md` / `plan.md` / `review.md` / log files in the repo root, and keep both `teamwork_notes/` and `results/` in `.gitignore`.

---

## Quick Note for Other Harnesses
- Harnesses with a built-in coordinator/orchestrator (e.g., Antigravity `/teamwork`'s **Sentinel / Project Orchestrator**) map cleanly to **§1 (`Orchestrator`)**, while **§3 (`Architect`)** handles technical design separately.
- On harnesses that don't define **`Git Steward`**, assign **§8** explicitly to **one dedicated Worker** so multiple agents never mutate `.git` concurrently.
