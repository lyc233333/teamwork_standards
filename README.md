# Python `/teamwork` Standards Pack

Composable, file-based Python engineering standards for Antigravity `/teamwork` runs.

## Structure

```text
teamwork_standards/
├── PYTHON_STANDARDS.md   # Base (always load) — minimal, tool- & version-agnostic core
├── GIT_WORKFLOW.md       # Language-agnostic local-first Git workflow (G1–G3, optional)
├── addons/               # Optional capability add-ons (load only what the project needs)
│   ├── UV.md             # uv env, uv.lock, PEP 735 groups, workspaces & setup-uv CI (U1–U3)
│   ├── PACKAGING.md      # Build backends, PEP 639, twine check, PyPI OIDC (P1–P4)
│   ├── TESTING.md        # pytest, pytest-cov, markers, DAMP, Ruff PT rules (T1–T3)
│   ├── SECURITY.md       # Ruff S rules, pip-audit, secret scan, SHA pinning, zizmor (S1–S4)
│   ├── PERFORMANCE.md    # Profiling-first, benchmarks, memory/complexity discipline (PF1–PF3)
│   ├── SERVICES.md       # Twelve-Factor runtime, timeouts, retries, shutdown, JSON logs (SV1–SV4)
│   └── CODE_REVIEW.md    # Google review rubric, ADRs, deprecation policy (CR1–CR3)
└── overlays/             # (Future) Domain-specific overlays, e.g., robotics, pytorch, cv
```

## Precedence Rule

When multiple files are loaded in a `/teamwork` run:

1. **`PYTHON_STANDARDS.md`** sets the minimal universal baseline (layout, modularity, root-cause & fail-fast principles, style, typing, docstrings, error handling, logging, `ruff`, type checking, reuse gate).
2. **`addons/*.md`** add optional Python capabilities only when selected.
3. **`GIT_WORKFLOW.md`** (optional, language-agnostic) adds local-first Git hygiene and safety guardrails (`G1`–`G3`).
4. **`overlays/*.md`** (optional, added later) layer domain rules or explicitly override named clauses with a one-line rationale.
5. **Project-local overrides** live in the repo's `pyproject.toml` (inline comment explaining *why*) or `STANDARDS_OVERRIDES.md`.

## Example `/teamwork` Prompt Snippets

**CV / PyTorch / research / legacy script (base only, or + performance):**
> Follow `/home/lyc/teamwork_standards/PYTHON_STANDARDS.md` (+ `addons/PERFORMANCE.md` if tuning speed/memory). Keep the project's existing Python version and environment manager.

**Backend API / service:**
> Follow `PYTHON_STANDARDS.md` + `addons/UV.md` + `addons/SERVICES.md` + `addons/TESTING.md` + `addons/SECURITY.md` from `/home/lyc/teamwork_standards/`.

**Public distributable library (full stack):**
> Follow `PYTHON_STANDARDS.md` + `GIT_WORKFLOW.md` + `addons/UV.md` + `addons/PACKAGING.md` + `addons/TESTING.md` + `addons/SECURITY.md` + `addons/CODE_REVIEW.md` (+ `overlays/<domain>.md`). Require Critic/Auditor verification for all base gates and enabled gates (`G1`–`G3`, `U1`–`U3`, `P1`–`P4`, `T1`–`T3`, `S1`–`S4`, `CR1`–`CR3`).
