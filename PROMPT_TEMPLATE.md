# `/teamwork` Prompt Template

> **For humans & prompt-writer chats only** — worker roles inside `/teamwork` do **not** need to load this file.
> Usage: Ask a chat *"Write a `/teamwork` prompt for `<project/task>` following `/home/lyc/teamwork_standards/PROMPT_TEMPLATE.md`"*, or copy the skeleton below directly.

---

## Instructions for the Prompt-Writer Chat

1. Inspect the project (or ask the user) before filling placeholders: **target Python version**, **environment runner** (`venv`/pip, `conda`, `uv`), **whether remote Git publishing is wanted** (local Git + Git Steward are always on), and **which model/effort tier to pin for each role** (never invent unavailable model IDs).
2. Enable **only** add-ons that clearly fit the project — do **not** enable `PACKAGING`, `TESTING`, `SECURITY`, or remote Git pushes by default unless requested or clearly appropriate.
3. Match the exact gate IDs in the output prompt to the enabled files.
4. Keep the final `/teamwork` prompt concise — point roles to `README.md` instead of pasting the standards inline, and **omit any `[optional]` line that doesn't apply** (don't write noisy `none` lines).

---

## 1. Quick Add-On Selector

| Question | If Yes → Enable | Gates |
| :--- | :--- | :--- |
| Using `uv` for env / `uv.lock` / workspaces? | `addons/UV.md` | `U1`–`U3` |
| Building wheels/sdists or publishing to PyPI? | `addons/PACKAGING.md` | `P1`–`P4` |
| Running automated `pytest` + coverage? | `addons/TESTING.md` | `T1`–`T3` |
| Public repo, untrusted inputs, secrets, or hardened CI? | `addons/SECURITY.md` | `S1`–`S4` |
| Latency, throughput, memory, or scaling targets? | `addons/PERFORMANCE.md` | `PF1`–`PF3` |
| Research data processing / calculation / sweep scripts (vectorize, shared parallel harness, caching, smoke timing)? | `addons/RESEARCH_PERFORMANCE.md` *(+ `PERFORMANCE.md`)* | `RP1`–`RP4` |
| PyTorch GPU model inference (standalone or feeding data tests)? | `addons/PYTORCH_INFERENCE.md` *(+ `PERFORMANCE.md`)* | `PI1`–`PI4` |
| Long-running API, worker, daemon, or deployed service? | `addons/SERVICES.md` | `SV1`–`SV4` |
| Multi-dev / long-lived repo needing review rubric & ADRs? | `addons/CODE_REVIEW.md` | `CR1`–`CR3` |
| Using Git locally (always on; optional clean-snapshot publish later)? | `GIT_WORKFLOW.md` + **Git Steward** *(always enabled)* | `G1`–`G3` |
| Need a separate corner-case / safety hardening pass after core works? | Enable **`QA / Edge-Case Reviewer`** (`ROLES.md` §9) | *(optional role)* |
| Need a pre-full-run speed / time-cost pass on slow compute/research tests? | Enable **`Optimizer`** (`ROLES.md` §10) | *(optional role)* |
| Domain-specific rules (e.g., robotics, PyTorch, CV)? | `overlays/<domain>.md` *(if present)* | *(overlay)* |

---

## 2. Copy-Paste `/teamwork` Prompt Skeleton

> Lines marked `[optional]` may be **omitted completely** when unused.

```text
/teamwork <clear goal / task description>

Project context:
- Repo / path: <absolute path>
- Target Python: <e.g., 3.8 | 3.10 | 3.12 | keep existing>   [optional — omit if obvious from repo]
- Environment runner: <e.g., conda run -n env | .venv | uv run>   [optional — omit if default]
- Remote Git publish: YES — clean orphan-branch snapshot   [optional — omit for local-only default]

Standards (do NOT paste inline or read everything — each role reads only its assigned file/sections per README.md & ROLES.md):
- Router: /home/lyc/teamwork_standards/README.md
- Enabled add-ons: <comma-separated list from addons/*.md>   [optional — omit if none]
- Domain overlay: <path to overlays/<domain>.md>   [optional — omit if none]
- Repo-specific overrides: <brief list with reason>   [optional — omit if none]

Roles (full contracts in /home/lyc/teamwork_standards/ROLES.md):
- Orchestrator (Coordinator / Dispatcher): read README.md + ROLES.md only; execute/dispatch Architect's build plan, assign non-overlapping file ownership, track status, and route handoffs (do not design or invent task-order plans).
- Explorer (Researcher): search repo/stdlib/PyPI/web per PYTHON_STANDARDS.md §1 (Reuse Gate) and return a brief candidate comparison table.
- Architect (Designer & Planner): produce a high-level design (modules, key interfaces, foundational repos/libs or shared repo execution/parallel harness, patterns when tangled, design-shaping constraints/risks) + coarse build plan (task order/prerequisites, parallel groups, module/area scope, key acceptance criteria per task) using PYTHON_STANDARDS.md §2 + enabled add-ons (+ templates/ if bootstrapping). Skip minor deps, line-level recipes, and routine edge cases.
- Implementer / Coder / Worker: follow PYTHON_STANDARDS.md §1–§4 + enabled add-ons; stay on functional scope + basic boundary fail-fast (plus Tier-1 efficiency & shared parallel harness if performance add-ons enabled); fix root causes (no band-aids); state why if adopting a design pattern.
- Critic (Reviewer): review diff for base gates 1, 2, 6, 7, 8 + qualitative gates of enabled add-ons (core correctness, modularity/design, root cause, clarity; do not block on style nits or deep corner-case hunting).
- Runner (Command Runner): fresh isolated session per new run (follow-ups reuse the same session); run only commands/checks/read-only Git checks in Auditor's run note; keep raw/middle files in results/<task-slug>/; extract requested details via scripts/CLI instead of reading large raw files directly into chat; write exact commands, exit codes, and requested details to runner_<topic>.md (no verdict); clean up raw/middle files on Auditor PASS for a standalone test run, or once both Critic and Auditor pass after a code change.
- Auditor (Verifier): write run note (auditor_run_<topic>.md) for Runner covering gates 3–5 + G1–G3 + <enabled add-on command gate IDs>; judge only Runner's result note (no running commands, no reading raw logs) and write PASS/FAIL to results/<task-slug>/auditor_<topic>.md.
- Git Steward (always): follow GIT_WORKFLOW.md only; own init, branches/worktrees, commits, and merges (keep local-only unless Remote Git publish = YES).
- QA / Edge-Case Reviewer (optional): run only after core works; read-only review for corner cases, safety risks, and missing boundary/negative tests in teamwork_notes/<task-slug>/qa_<topic>.md prioritized as Must fix / Worth doing / Defer.   [optional — omit unless hardening pass wanted]
- Optimizer (optional): run after Critic (ideally with a Runner smoke/profile summary, before an expensive full run); read-only review for high-level bottlenecks + missed Tier-1 wins (skip low-ROI micro-tweaks) in teamwork_notes/<task-slug>/optimizer_<topic>.md prioritized as High ROI / Optional / Skip.   [optional — omit unless slow/compute-heavy run]

Model assignments (pin exact model/effort available in the active harness):
- Orchestrator: <model / effort>                  # e.g., lightweight / low-effort (long-running dispatcher)
- Explorer: <model / effort>                      # e.g., fast / lightweight (search & reading)
- Architect: <model / effort>                     # e.g., strong reasoning (high-level design & build plan)
- Implementer / Coder / Worker: <model / effort>  # e.g., strong coding
- Critic: <model / effort>                        # e.g., strong reasoning (independent review)
- Runner: <model / effort>                        # e.g., fast, strict rule-following (runs commands & reports facts)
- Auditor: <model / effort>                       # e.g., balanced / strong reasoning (judges Runner's note, no raw logs)
- Git Steward: <model / effort>                   # e.g., fast, strict rule-following
- QA / Edge-Case Reviewer: <model / effort>       # e.g., strong reasoning (on demand after core works)   [optional — omit if unused]
- Optimizer: <model / effort>                     # e.g., strong reasoning (on demand before slow full runs)   [optional — omit if unused]

Done criteria:
- <concrete deliverable 1>
- <concrete deliverable 2>   [optional]
- All enabled gates pass with requested details + exit codes reported.
```

---

## 3. Ready-Made Presets

### A. CV / PyTorch / Research / Legacy Repo *(minimal)*
- **Enabled add-ons:** *(none; add `PERFORMANCE.md` + `RESEARCH_PERFORMANCE.md` for slow data/calc/sweep tests, `PYTORCH_INFERENCE.md` for GPU inference, and optional `Optimizer` before expensive full runs)*
- **Companion (always):** `GIT_WORKFLOW.md` + Git Steward *(local-only)*
- **Active gates:** `1`–`8`, `G1`–`G3` *(+ `PF1`–`PF3`, `RP1`–`RP4`, `PI1`–`PI4` if enabled)*
- **Note:** Keep existing Python version and `conda`/env setup; do not force `pytest` or `uv`.

### B. Backend API / Service
- **Enabled add-ons:** `UV.md`, `SERVICES.md`, `TESTING.md`, `SECURITY.md`
- **Companion (always):** `GIT_WORKFLOW.md` + Git Steward
- **Active gates:** `1`–`8`, `G1`–`G3`, `U1`–`U3`, `SV1`–`SV4`, `T1`–`T3`, `S1`–`S4`

### C. Public Distributable Python Library *(full stack)*
- **Enabled add-ons:** `UV.md`, `PACKAGING.md`, `TESTING.md`, `SECURITY.md`, `CODE_REVIEW.md`
- **Companion (always):** `GIT_WORKFLOW.md` + Git Steward *(orphan-branch clean snapshot for first publish)*
- **Active gates:** `1`–`8`, `G1`–`G3`, `U1`–`U3`, `P1`–`P4`, `T1`–`T3`, `S1`–`S4`, `CR1`–`CR3`

---

## 4. Example Default Model Pins (Antigravity & Cursor)

### Antigravity *(Sets A & B)*

> **Both sets below are specifically for Google Antigravity.** Swap based on your plan, quota, and task difficulty (e.g., **Neon** and **Carbon** require paid plans; **Helium** is widely available including free plans). Check **Settings → Models** for the exact models active on your account.

| Role | Set A — Small / Routine Projects *(Antigravity)* | Set B — Large / Hard Projects *(Antigravity)* |
| :--- | :--- | :--- |
| **Orchestrator** | `Gemini Helium (Medium)` | `Gemini Helium (High)` |
| **Explorer** | `Gemini Helium (Low)` | `Gemini Helium (Low)` |
| **Architect** | `Gemini Helium (High)` | `Gemini Neon (XHigh)` |
| **Implementer / Coder / Worker** | `Gemini Helium (High)` | `Gemini Neon (High)` |
| **Critic** | `Gemini Neon (Medium)` | `Gemini Neon (XHigh)` |
| **Runner** | `Gemini Helium (Low)` | `Gemini Helium (Medium)` |
| **Auditor** | `Gemini Helium (Medium)` | `Gemini Helium (High)` |
| **Git Steward** | `Gemini Helium (Low)` | `Gemini Helium (Low)` |
| **QA / Edge-Case Reviewer** *(optional)* | `Gemini Neon (Medium)` | `Gemini Neon (XHigh)` |
| **Optimizer** *(optional)* | `Gemini Neon (Medium)` | `Gemini Neon (High)` |

- **Model tier order (Antigravity Gemini 4):** `Helium` *(fast/light everyday — high-efficiency successor to `Hydrogen`)* → `Neon` *(coding & agent sweet spot)* → `Carbon` *(heaviest deep-reasoning tier for hardest, long-horizon work)*.
- **Official Antigravity default reference:** The built-in **Orchestrator** pairs **`Gemini Neon`** *(planner)* with **`Gemini Hydrogen` / `Gemini Helium`** *(executor)*. For `/teamwork`, **Sentinel / Project Orchestrator** typically defaults to **`Gemini Neon`** (or `Carbon` / `Claude Opus 5.5` where enabled), **Explorers** to fast models (`Helium`), and **Verification gates** to high-reasoning models at **High / Extra**.
- **When to pick which:**
  - **Set A (Small / Routine):** Single-module features, straightforward bug fixes, docs/scripts, lower quota usage. *(With planning moved to `Architect`, `Orchestrator` stays lighter in both sets.)*
  - **Set B (Large / Hard):** Multi-module architecture, tricky root-cause bugs, heavy refactors, public releases, or complex debugging. *(Optionally bump `Architect` / `Critic` / `QA / Edge-Case Reviewer` / `Optimizer` to `Gemini Carbon (High)` or `Neon (XHigh)` for maximum depth or a distinct reviewer model.)*
- **Free-tier / `Helium`-only fallback (Antigravity):** Use `Gemini Helium (High)` for `Architect`/`Worker`/`Critic` *(and optional `QA / Edge-Case Reviewer` / `Optimizer`)* and `Gemini Helium (Medium)` (or `Low`) for `Orchestrator`/`Explorer`/`Runner`/`Auditor`/`Git Steward`. *(Substitute `Gemini Hydrogen` wherever `Helium` isn't listed on your account.)*

### Cursor *(Set C)*

> **Specifically for Cursor.** (Delegates search, implementation, and command runs to collaborating `dsh` sessions.)

| Role | Set C — Cursor Pin |
| :--- | :--- |
| **Coordinator** | `Grok 4.7 Low (fast off, 256k context)` |
| **Explorer** | `dsh` multi-run search task |
| **Architect** | `Grok 4.7 High (fast off, 500k context)` |
| **Implementer / Coder / Worker** | `dsh` coding work chat session |
| **Critic** | `Grok 4.6 High (fast off, 500k context)` |
| **Runner** | `dsh` fresh session per run |
| **Auditor** | `Grok 4.6 High (fast off)` |
| **Git Steward** | `Composer 2.5 (fast off)` |
| **QA / Edge-Case Reviewer** *(optional)* | `Grok 4.6 High (fast off, 500k context)` |
| **Optimizer** *(optional)* | `Grok 4.6 High (fast off, 500k context)` |
