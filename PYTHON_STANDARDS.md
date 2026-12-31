# Baseline Python Coding Standards

> Minimal, tool-agnostic, Python-version-agnostic core for Antigravity `/teamwork`.
> **No fixed Python version, `uv`, build backend, `pytest`, or security suite required here.** Opt into extras via `addons/` (see [`README.md`](README.md)). Starter configs live in [`templates/`](templates/).

---

## 1. Pre-Implementation Gate: Reuse Before Rebuild *(Explorer)*

Before writing any non-trivial utility, parser, wrapper, config loader, CLI, retry loop, or scaffold:
1. Search **stdlib → repo → PyPI / maintained GitHub repos** first (prefer maintained templates such as `scientific-python/cookie`, `osprey-oss/cookiecutter-uv`, `pawamoy/copier-uv`, or `pypa/sampleproject`; avoid stalled templates like `cjolowicz/cookiecutter-hypermodern-python`).
2. Record a brief comparison table (3–6 lines max) in task notes/handoff:

| Need | Candidate | Status | License | Decision & Rationale |
| :--- | :--- | :--- | :--- | :--- |
| `<cap>` | `<stdlib / pkg>` | `<active/stale>` | `<SPDX>` | **Adopt** / Reject (why) |
| `<cap>` | `Custom` | N/A | Repo | Last resort only; state exact gap |

---

## 2. Layout, Architecture & Engineering Principles

- **Layout:** Prefer PyPA **`src/<package>/`** layout for libraries and installed projects; flat layout is acceptable for small standalone scripts or non-distributed apps (keep reusable logic separate from `if __name__ == "__main__":`). Centralize tool config in `pyproject.toml` (avoid scattered `mypy.ini`, `.flake8`, `.isort.cfg`).
- **Boundaries & API:** Keep core logic separate from CLI/HTTP/UI entrypoints. Expose explicit public APIs via `__all__` (prefix internals with `_`). Prefer composition, `typing.Protocol`, and explicit dependency injection over deep `abc.ABC` trees or global singletons.
- **No minimum Python version:** Respect each project's declared target version (including 3.8 or 3.10) and keep `target-version` (Ruff), `python_version` (type checker), and any CI matrix aligned.
- **Fix root causes, not symptoms:** Resolve the underlying cause cleanly for long-term stability (refactoring flawed structure when warranted). Never layer band-aids, fake defaults, or blind suppressions over broken design.
- **Fail fast & explain *why*:** Validate external inputs at boundaries with actionable errors. Comment *why* (invariants, edge cases, trade-offs), not *what*.
- **Check established patterns when structure gets tangled (do not force them):** For non-trivial design problems, briefly consider the simplest **Pythonic** pattern before inventing ad-hoc `if/elif` logic — and note *why* in your plan/handoff:
  - *Swappable algorithms / backends* → **Strategy** (function/`Callable` or `Protocol`)
  - *Growing type-based creation / plugin lookup* → **Factory / Registry** (mapping dict or function)
  - *Complex lifecycle / transition rules* → **State Machine** (enum + transition table)
  - *Decoupling multiple listeners / side effects* → **Observer / Event hooks** (callback list)
  - *Wrapping an awkward external API* → **Adapter** (thin boundary wrapper)
  - Favor functions, `@dataclass`, decorators, generators, and `Protocol` over class-heavy boilerplate. Never force a pattern onto simple code.

---

## 3. Code Quality Rules (What Tools Can't Catch)

- **Mechanical style is tool-enforced:** Formatting, quotes, import sorting, naming, mutable defaults, comprehensions, and lazy logging (`G004`) are **enforced by `ruff check .` and `ruff format --check .`** (see [`templates/pyproject.baseline.toml`](templates/pyproject.baseline.toml)).
- **I/O & paths:** Always pass `encoding="utf-8"` for text I/O; prefer `pathlib.Path` over `os.path`.
- **Typing:** Annotate all public signatures. Match syntax to the project's Python version:
  - **3.8–3.9:** `from __future__ import annotations` (PEP 563) or `typing.List`/`Dict`/`Optional`/`Union` at runtime; `typing_extensions.TypeGuard` on `<3.10`.
  - **3.10+:** PEP 585 (`list[str]`) and PEP 604 (`X | None`).
  - **3.12+:** PEP 695 generics / `type` aliases preferred.
  - Avoid `Any` outside untyped boundaries. Suppressions must be specific with a reason (`# type: ignore[code]  # why`), never bare `# type: ignore`.
- **Docstrings:** Triple double quotes, **Google style** default (`Args:`, `Returns:`, `Raises:`; NumPy style via overlay). Required on public contracts; do not duplicate PEP 484 types.
- **Error handling:** Define a narrow package base exception (`<Pkg>Error`) decoupled from CLI/HTTP status codes. Chain when re-raising (`raise ... from err`). Never use bare `except:` or swallow exceptions silently.
- **Logging:** `logger = logging.getLogger(__name__)`. Libraries add `NullHandler()` in top-level `__init__.py` and **never** call `logging.basicConfig()` or `print()` for diagnostics. Use lazy `%` formatting (`G004`) and `logger.exception(...)` inside `except` blocks.

---

## 4. Verification Commands

Run with the project's active runner (`<run>`, e.g., empty in activated `.venv`, `conda run -n <env>`, or `uv run` with [`addons/UV.md`](addons/UV.md)). Default type checker is `mypy` (`strict = true`); `ty` (v1.0+) or `basedpyright` are accepted alternatives. For GitHub Actions starter config, see [`templates/ci.yml`](templates/ci.yml).

```bash
<run> ruff check .
<run> ruff format --check .
<run> mypy                       # or `<run> ty check` / `<run> basedpyright`
```

---

## 5. Critic & Auditor Verification Checklist

*(**Critic** reviews diff/design gates `1`, `2`, `6`, `7`, `8`; **Auditor** judges command-output gates `3`–`5` via **`Runner`**'s result note — see [`ROLES.md`](ROLES.md).)*

Back every item with **real command results + exit codes** (via `Runner`'s note for `Auditor` gates) or concrete file inspection (no mocks replacing checks, no hand-waving). Append gates only for enabled files (`G1`–`G3` [`GIT_WORKFLOW.md`](GIT_WORKFLOW.md), `U1`–`U3` [`UV.md`](addons/UV.md), `P1`–`P4` [`PACKAGING.md`](addons/PACKAGING.md), `T1`–`T3` [`TESTING.md`](addons/TESTING.md), `S1`–`S4` [`SECURITY.md`](addons/SECURITY.md), `PF1`–`PF3` [`PERFORMANCE.md`](addons/PERFORMANCE.md), `RP1`–`RP4` [`RESEARCH_PERFORMANCE.md`](addons/RESEARCH_PERFORMANCE.md), `PI1`–`PI4` [`PYTORCH_INFERENCE.md`](addons/PYTORCH_INFERENCE.md), `SV1`–`SV4` [`SERVICES.md`](addons/SERVICES.md), `CR1`–`CR3` [`CODE_REVIEW.md`](addons/CODE_REVIEW.md)).

| # | Gate | Check / Command | Pass Criteria |
| :--- | :--- | :--- | :--- |
| 1 | **Reuse gate** | Inspect Explorer/handoff table | Stdlib/OSS candidates compared before custom utilities |
| 2 | **Layout & config** | Inspect tree & `pyproject.toml` | `src/<pkg>/` (or flat script), `__all__`, centralized config; Python version consistent across Ruff & type checker |
| 3 | **Lint** | `<run> ruff check .` | Exit `0`; zero errors; no unjustified `# noqa`; `G004` active |
| 4 | **Format** | `<run> ruff format --check .` | Exit `0`; zero files to reformat |
| 5 | **Type check** | `<run> mypy` (or `ty`/`basedpyright`) | Exit `0`; strict on `src/`; no bare `# type: ignore` |
| 6 | **Logging & errors** | Diff/grep review of `src/` | No lib `print()`/`basicConfig()`; `NullHandler` for libs; lazy `%`; no bare `except:` / swallowed errors; `from err` chaining |
| 7 | **Root cause & clarity** | Diff review | Root causes fixed cleanly (no band-aids/fake defaults); boundaries fail fast; *why* comments for invariants; pattern noted if used |
| 8 | **Add-ons & overlays** | Compare enabled files vs. repo | All enabled add-on gates pass; only justified overrides differ |

**Failure handling:** Any failed gate blocks approval — report exact command, exit code, and output lines, and fix the root cause rather than weakening rules or adding blind suppressions.
