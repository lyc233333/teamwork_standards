# `/teamwork` Standards Pack

Lightweight, composable engineering standards for Antigravity `/teamwork` and other multi-agent harnesses.

## Layout

```text
teamwork_standards/
├── README.md              # Entry-point router (read first)
├── PROMPT_TEMPLATE.md     # Prompt generator template (humans / prompt-writer chats only)
├── ROLES.md               # Harness-agnostic role definitions, handoffs & feedback loops
├── PYTHON_STANDARDS.md    # Slim Python base (~80 lines, gates 1–8)
├── GIT_WORKFLOW.md        # Language-agnostic local-first Git workflow (always on, G1–G3)
├── REFERENCES.md          # Human-only links (agents skip this)
├── templates/             # Copy only when bootstrapping a new repo/CI
│   ├── pyproject.baseline.toml
│   └── ci.yml
├── addons/                # Optional Python add-ons (enable only what fits)
│   ├── UV.md              # uv env, uv.lock, PEP 735, workspaces (U1–U3)
│   ├── PACKAGING.md       # Build backends, PEP 639, twine, OIDC (P1–P4)
│   ├── TESTING.md         # pytest, pytest-cov, DAMP, Ruff PT (T1–T3)
│   ├── SECURITY.md        # Ruff S, pip-audit, secrets, SHA pinning, zizmor (S1–S4)
│   ├── PERFORMANCE.md     # Profiling-first, benchmarks, native ops, complexity (PF1–PF3)
│   ├── RESEARCH_PERFORMANCE.md  # Data/calc/sweep vectorize, parallel harness, cache (RP1–RP4)
│   ├── PYTORCH_INFERENCE.md     # PyTorch GPU inference mode, batching, sync, VRAM (PI1–PI4)
│   ├── SERVICES.md        # Twelve-Factor runtime, timeouts, shutdown (SV1–SV4)
│   └── CODE_REVIEW.md     # Google review rubric, ADRs, deprecations (CR1–CR3)
└── overlays/              # (Future) Domain overlays, e.g., robotics, pytorch, cv
```

## Role-Routing Table (Read Only What Your Role Needs)

Full role contracts (owns / must-not-do / handoffs / feedback loops): [`ROLES.md`](ROLES.md).

| Role | Read | Skip |
| :--- | :--- | :--- |
| **Orchestrator** *(Coordinator / Dispatcher)* | `README.md`, `ROLES.md` + `Architect`'s build plan (dispatches tasks, file ownership, handoffs, status, approves optional QA/Optimizer items) | `PYTHON_STANDARDS.md`, `GIT_WORKFLOW.md`, `addons/`, `templates/`, `REFERENCES.md` |
| **Explorer** *(Researcher)* | `PYTHON_STANDARDS.md` §1 (Reuse Gate — repo/stdlib/PyPI/web search) | `REFERENCES.md`, `GIT_WORKFLOW.md`, `templates/`, disabled add-ons |
| **Architect** *(Designer & Planner)* | `PYTHON_STANDARDS.md` §2 + enabled `addons/*.md` (+ `templates/` only when bootstrapping) — high-level design, shared parallel harness & coarse build plan (no minor deps, no routine edge cases) | `REFERENCES.md`, `GIT_WORKFLOW.md`, disabled add-ons |
| **Implementer / Coder / Worker** | `PYTHON_STANDARDS.md` §1–§4 + enabled `addons/*.md` | `REFERENCES.md`, `GIT_WORKFLOW.md`, disabled add-ons |
| **Critic** *(Reviewer)* | `PYTHON_STANDARDS.md` §5 (review gates `1`, `2`, `6`, `7`, `8`) + qualitative gates of enabled add-ons | `REFERENCES.md`, `GIT_WORKFLOW.md`, `templates/`, disabled add-ons |
| **Runner** *(Command Runner)* | `Auditor`'s run note only (`teamwork_notes/<task-slug>/auditor_run_<topic>.md`) | `PYTHON_STANDARDS.md`, `GIT_WORKFLOW.md`, `addons/`, `templates/`, `REFERENCES.md` |
| **Auditor** *(Verifier)* | `PYTHON_STANDARDS.md` §5 (command gates `3`–`5`) + `GIT_WORKFLOW.md` §5 (`G1`–`G3`) + command gates of enabled add-ons + run note & `Runner`'s result note | `REFERENCES.md`, `templates/`, disabled add-ons, raw logs/outputs in `results/` |
| **Git Steward** | `GIT_WORKFLOW.md` (owns write Git ops: init, branches/worktrees, commit, merge, optional orphan-branch publish; other roles may still run read-only `git status`/`diff`/`log`) | `PYTHON_STANDARDS.md`, `addons/`, `templates/`, `REFERENCES.md` |
| **QA / Edge-Case Reviewer** *(optional)* | Working code/diffs, `Architect`'s design note, `PYTHON_STANDARDS.md` §2–§3 (+ `TESTING.md` / `SECURITY.md` if enabled) | `REFERENCES.md`, `GIT_WORKFLOW.md`, `templates/`, disabled add-ons, raw logs in `results/` |
| **Optimizer** *(optional)* | Working code/diffs, shared harness named by `Architect`, `Architect`'s design note, `PERFORMANCE.md` (+ `RESEARCH_PERFORMANCE.md` / `PYTORCH_INFERENCE.md` if enabled), extracted `Runner` smoke/profile summaries | `REFERENCES.md`, `GIT_WORKFLOW.md`, `templates/`, disabled add-ons, raw profile dumps in `results/` |
| **Humans** | `REFERENCES.md` (official docs/PEPs), `PROMPT_TEMPLATE.md` (writing `/teamwork` prompts) | — |

## Precedence

`PYTHON_STANDARDS.md` → enabled `addons/*.md` → `GIT_WORKFLOW.md` (always on) → `overlays/*.md` (domain overrides with rationale) → repo-local `pyproject.toml` comments / `STANDARDS_OVERRIDES.md`.

## Minimal `/teamwork` Prompt Snippet

```text
/teamwork <your task>

Standards: read /home/lyc/teamwork_standards/README.md and follow the role-routing table.
Enabled add-ons: UV.md, TESTING.md   # omit if none
```
