# Baseline Python Coding Standards & Project Requirements

> Minimal, reusable, tool-agnostic, Python-version-agnostic baseline for Antigravity `/teamwork` runs on general-purpose Python projects.
> **Baseline snapshot:** December 2026 (no fixed Python version, environment manager, build backend, test runner, or security audit suite required).

---

## 1. Purpose, Composition & Extensibility

This file defines the **small, universal baseline** that fits almost any Python project—scripts, research code, CLIs, services, or libraries. It intentionally does **not** require `uv`, a build backend, `pytest`, a security audit suite, or a minimum Python version.

### Composable Standards Architecture (Base + Add-Ons + Domain Overlays)
Load this base file plus only the **optional add-ons** a project actually needs (see [`README.md`](README.md)):

- **Base (always loaded):** `PYTHON_STANDARDS.md` — reuse gate, layout, modularity, style, typing, docstrings, error handling, logging, `ruff`, type checking, and basic CI hygiene.
- **Optional capability add-ons (`addons/`):**
  - [`addons/UV.md`](addons/UV.md) — `uv` environment management, `uv.lock`, PEP 735 groups, workspaces, and `setup-uv` CI.
  - [`addons/PACKAGING.md`](addons/PACKAGING.md) — build backends (`hatchling` / `flit_core` / `uv_build`), PEP 517/621/639 metadata, `twine check`, and PyPI Trusted Publishing.
  - [`addons/TESTING.md`](addons/TESTING.md) — `pytest`, `pytest-cov`, branch coverage, markers, mocking rules, and Ruff `PT`.
  - [`addons/SECURITY.md`](addons/SECURITY.md) — Ruff `S`, `pip-audit`, secret scanning, Dependabot/Renovate, SHA-pinned CI actions, and `zizmor`.
  - [`addons/PERFORMANCE.md`](addons/PERFORMANCE.md) — profiling-first workflow, reproducible benchmarks, resource/complexity discipline, and invariants.
  - [`addons/SERVICES.md`](addons/SERVICES.md) — Twelve-Factor service runtime rules (env config, statelessness, timeouts/retries, graceful shutdown, structured stdout/stderr logs).
  - [`addons/CODE_REVIEW.md`](addons/CODE_REVIEW.md) — Google Engineering Practices review rubric, ADRs, and deprecation policy.
- **Optional domain overlays (`overlays/`, future):** Add domain-specific rules (e.g., `overlays/robotics.md`, `overlays/pytorch.md`, `overlays/cv.md`).

### Precedence & Version Rules
- **Precedence:** Base applies everywhere → add-ons add capability rules and fill in placeholders (e.g., `<run>`) → domain overlays add domain rules or **explicitly override** named baseline clauses with a one-line rationale → project-local exceptions live in `pyproject.toml` (inline comment explaining *why*) or `STANDARDS_OVERRIDES.md`.
- **Project-defined Python version:** This baseline imposes **no minimum Python version**. Each project declares its own target version (including older releases such as 3.8 or 3.10 when required) and aligns tool target settings (`target-version`, `python_version`, CI matrix) and dependency constraints to match.

---

## 2. Pre-Implementation Gate: Reuse Before Rebuild

Before implementing any non-trivial utility, parser, protocol wrapper, config loader, CLI framework, retry loop, validation layer, or scaffolding script, the **Explorer** (or implementing agent) **must** pass this gate:

1. **Search first:** Check the stdlib, existing repo modules, PyPI, and actively maintained GitHub repositories / templates before writing custom code.
2. **Evaluate mature options** against concrete criteria: maintenance activity (recent commits/releases, open critical issues), license compatibility, dependency weight, typing support (`py.typed` / PEP 561), and fit for the task.
3. **Record a brief candidate comparison** in the task notes or PR/handoff summary (3–6 lines max):

| Need | Candidate | Source / Status | License | Decision & Rationale |
| :--- | :--- | :--- | :--- | :--- |
| `<capability>` | `<stdlib / pkg A>` | `<active / stale>` | `<SPDX>` | **Adopt** / Reject (why) |
| `<capability>` | `Custom implementation` | N/A | Repo | Only if no candidate fits; state exact gap |

4. **Default bias:**
   - Prefer **stdlib → well-maintained open-source package → minimal thin wrapper → custom implementation** (last resort).
   - For greenfield scaffolding, prefer maintained templates such as `scientific-python/cookie`, `osprey-oss/cookiecutter-uv` (formerly `fpgmaas/cookiecutter-uv`), `pawamoy/copier-uv`, or `pypa/sampleproject`. **Do not** base new repos on stalled/unmaintained templates (e.g., `cjolowicz/cookiecutter-hypermodern-python`).
   - Do **not** add heavy frameworks to replace 10 lines of clean stdlib code; likewise, do **not** hand-roll cryptography, parsers, CLI argument parsing, HTTP clients, lockfiles, linters, or test runners.

---

## 3. Project Layout, Modularity & Reusability

### Recommended Layout
Use the PyPA-recommended **`src/` layout** for libraries, multi-module projects, and anything installed into an environment so imports always resolve against the **installed** package rather than accidentally importing the working directory:

```text
my-project/
├── pyproject.toml          # Central tool config (no build backend required here)
├── LICENSE
├── README.md
├── .pre-commit-config.yaml # Optional hook definitions (run via pre-commit or prek)
├── .github/
│   └── workflows/ci.yml    # Optional CI workflow
├── src/
│   └── my_package/
│       ├── __init__.py     # Explicit public API (__all__)
│       ├── exceptions.py   # Domain exception hierarchy
│       ├── cli.py          # Thin CLI adapter (if applicable; delegates to core)
│       └── <cohesive_module>.py
├── tests/                  # Optional (see addons/TESTING.md when using pytest)
└── scripts/                # Optional one-off/dev scripts (not part of package API)
```

- **Flat layout exception:** Acceptable for small standalone scripts or non-distributed apps; keep reusable logic modular and separate from `if __name__ == "__main__":`.
- **Add-on artifacts** (such as `uv.lock`, `[build-system]`, `py.typed`, `pytest` config, Dependabot/Renovate, secret scanners) are governed by their respective optional add-ons in `addons/`.

### Modularity & Architecture Rules
- **Separate core from edges:** Keep pure domain/library logic independent of CLI parsing, HTTP frameworks, UI, or script glue. Entrypoints (`cli.py`, `main()`) stay thin and delegate to core functions/classes.
- **Explicit public API:** Define `__all__` in public modules and package `__init__.py` so internal helpers (prefixed with `_`) are not accidentally exposed as contract.
- **Cohesive, focused modules:** Group by responsibility; split files only when distinct concerns emerge (avoid both giant monoliths and one-function-per-file sprawl).
- **Prefer composition & `Protocol` over deep inheritance:** Define narrow boundary interfaces with `typing.Protocol` (structural subtyping) and pass dependencies explicitly (dependency injection) rather than building rigid `abc.ABC` trees or module-level singletons.
- **No premature abstraction:** Write simple concrete code first; extract shared helpers only when duplication represents a genuine shared concept, not coincidental similarity.
- **Centralize tool config in `pyproject.toml`:** Avoid scattering legacy dot-files (`mypy.ini`, `.flake8`, `.isort.cfg`) across the root unless an existing tool/repo requires them.

### Engineering Principles (Diff-Checkable)
- **Fix root causes, not symptoms:** When fixing a bug or failure, trace and resolve the underlying cause in a clean, long-term stable way — including refactoring flawed structure when warranted. Never layer band-aids, special-case workarounds, fake defaults, or rule suppressions on top of a broken design.
- **Fail fast & explain *why*:** Validate external inputs at boundaries and raise actionable errors rather than limping along with corrupted or fabricated defaults. Comment *why* (invariants, non-obvious edge cases, algorithmic trade-offs), not *what*.
- **Check established patterns when structure gets tangled (do not force them):** When facing a non-trivial design problem, briefly consider whether a standard pattern (in its simplest **Pythonic form**) fits better than ad-hoc `if/elif` logic — and state *why* in your plan/handoff (so the reviewer can verify it):
  - *Swappable algorithms / backends* → **Strategy** (pass a function/`Callable` or `Protocol`)
  - *Growing type-based creation / plugin lookup* → **Factory / Registry** (mapping dict or function)
  - *Complex lifecycle / transition rules* → **State Machine** (explicit state enum + transition table)
  - *Decoupling multiple listeners / side effects* → **Observer / Event hooks** (callback list)
  - *Wrapping an awkward external API* → **Adapter** (thin module/wrapper at the boundary)
  - Prefer built-in Python constructs (functions, `@dataclass`, decorators, generators, `Protocol`) over class-heavy boilerplate. Never force a pattern onto simple code that reads clearly without one.

---

## 4. Coding Style, Typing, Docstrings, Error Handling & Logging

### Style & Naming (PEP 8 + Google Python Style Guide baseline)
- **Naming:** `snake_case` for packages, modules, functions, methods, variables; `PascalCase` for classes (exception classes end in `Error`); `UPPER_SNAKE_CASE` for module constants; `_leading_underscore` for internal helpers.
- **Imports:** Sorted and grouped (stdlib / third-party / local) via Ruff (`I`). Prefer absolute imports across subpackages. *(Unlike strict Google internal rules, importing specific classes/functions from modules is allowed where idiomatic and readable.)*
- **No mutable defaults:** Never use `[]`, `{}`, or `set()` as default parameter values; default to `None` and initialize inside the function.
- **Comprehensions:** Use for concise transformations/filters; rewrite complex nested or branching comprehensions as explicit loops.
- **Encoding:** Always specify `encoding="utf-8"` for text file I/O (do not rely on platform locale defaults). Use `pathlib.Path` over `os.path` string manipulation.
- **Formatting:** Owned exclusively by `ruff format` (88-char line length, double quotes, spaces). Do not manually fight the formatter or enable conflicting lint rules.

### Static Typing (PEP 484 / 561 / 563 / 585 / 604 / 695)
- Annotate **all public function/method signatures** (parameters and return types) and module-level public APIs.
- Match typing syntax to the project's declared target Python version:
  - **Python 3.8–3.9:** Add `from __future__ import annotations` (PEP 563) if using modern annotation syntax (`list[str]`, `X | None`) inside annotations, or use `typing.List`, `typing.Dict`, `typing.Optional`, and `typing.Union` where annotations are evaluated at runtime (and in `isinstance()` checks). Note: `list[str]` at runtime requires `>=3.9`; `X | Y` at runtime requires `>=3.10`.
  - **Python 3.10+:** Use built-in generics (PEP 585: `list[str]`, `dict[str, int]`) and union operator (PEP 604: `X | None`).
  - **Python 3.12+:** PEP 695 syntax (`def f[T](x: T) -> T:`, `type Json = ...`) is preferred for generics and type aliases.
- Avoid `Any` unless crossing an untyped external boundary; narrow with `isinstance()`, `TypeGuard` (`typing_extensions.TypeGuard` on `<3.10`), or validated models immediately after ingestion.
- Type suppressions must be **rule/code-specific with a brief reason** (e.g., `# type: ignore[import-untyped]  # upstream lacks stubs`), never bare `# type: ignore`.

### Docstrings (PEP 257 + Google Style default)
- Use triple double quotes `"""..."""`: one-line imperative summary, blank line, then details if needed.
- **Required** on public modules/classes/functions/methods that form the external contract. Do **not** duplicate PEP 484 type annotations inside docstrings.
- **Default convention:** **Google style** (`Args:`, `Returns:`, `Raises:`) for general software, CLIs, services, and APIs.
  - *Alternative (via domain overlay):* **NumPy style** (`Parameters\n----------`) if the repo is primarily mathematical/scientific/data-heavy. Match `[tool.ruff.lint.pydocstyle] convention` to whichever style is chosen.

### Error Handling
- Define a narrow package base exception (`class MyPackageError(Exception): pass`) with specific subclasses for caller-actionable failures. Keep domain exceptions decoupled from CLI exit codes or HTTP status codes; translate at the outer adapter layer.
- Always **preserve exception context** when re-raising: `raise ConfigError("invalid config") from err`.
- **Forbidden:** bare `except:`, silently swallowing exceptions (`except Exception: pass`), or catching overly broad exceptions around large blocks. Keep `try:` blocks minimal around the line that can fail.
- Validate untrusted/external inputs at boundaries and fail fast with clear, actionable error messages.

### Logging (stdlib `logging`)
- Create module-level loggers: `logger = logging.getLogger(__name__)`.
- **Libraries:** Attach `logging.getLogger(__name__).addHandler(logging.NullHandler())` in the top-level `__init__.py`. **Never** call `logging.basicConfig()` and **never** use `print()` for runtime diagnostics inside library code (reserve `print`/stdout for explicit CLI output).
- **Applications / entrypoints:** Configure handlers, formatters, and log levels once in the composition root. For production services needing structured JSON logs, layering `structlog` at the app boundary is recommended.
- **Lazy formatting:** Always use `%` placeholders (`logger.info("Loaded %d items from %s", count, path)`), not f-strings (enforced by Ruff `G004`), to avoid wasted string interpolation when a level is disabled.
- Inside `except` blocks when logging failures, use `logger.exception("Failed to process %s", item)` to capture the traceback automatically.

---

## 5. Baseline Quality Toolchain (Minimal & Tool-Agnostic)

This baseline prescribes only **linting, formatting, and static type checking**. Everything else is opt-in via add-ons.

| Concern | Default Baseline | Optional Add-On / Alternatives |
| :--- | :--- | :--- |
| **Lint & format** | **`ruff`** (`ruff check` + `ruff format`) | Replaces flake8, isort, black, pyupgrade, pydocstyle |
| **Type checker** | **`mypy`** (`strict = true`) — mature universal plugin ecosystem | **`ty`** (v1.0 GA Dec 2026; faster incremental Rust checker — tighten rules explicitly); **`basedpyright`** (strong inference, no Node.js; `[tool.basedpyright]` and `[tool.pyright]` cannot coexist) |
| **Git hooks** *(optional)* | `.pre-commit-config.yaml` via **`pre-commit`** or **`prek`** | `prek` is a faster Rust drop-in reading the same config |
| **Env / installer** | *Project's choice* | Enable [`addons/UV.md`](addons/UV.md) for `uv` |
| **Build / publish** | *Optional* | Enable [`addons/PACKAGING.md`](addons/PACKAGING.md) for wheel/sdist/PyPI |
| **Testing / cov** | *Optional* | Enable [`addons/TESTING.md`](addons/TESTING.md) for `pytest` + `pytest-cov` |
| **Security audit** | *Optional* | Enable [`addons/SECURITY.md`](addons/SECURITY.md) for Ruff `S`, `pip-audit`, secret scan, `zizmor` |

### Minimal Tool-Only `pyproject.toml` Baseline

> Merge tables from enabled add-ons (`UV.md`, `PACKAGING.md`, `TESTING.md`, `SECURITY.md`) when needed. Setting Ruff `target-version` accurately ensures `UP` (`pyupgrade`) never rewrites code to syntax newer than the project's minimum Python.

```toml
[tool.ruff]
line-length = 88
target-version = "py3X"          # Replace to match the project's minimum Python (e.g., "py38", "py310", "py312")

[tool.ruff.lint]
select = [
    "E",    # pycodestyle errors
    "F",    # Pyflakes
    "I",    # isort
    "N",    # pep8-naming
    "UP",   # pyupgrade (respects target-version)
    "B",    # flake8-bugbear
    "C4",   # flake8-comprehensions
    "ARG",  # flake8-unused-arguments
    "RET",  # flake8-return
    "SIM",  # flake8-simplify
    "LOG",  # flake8-logging
    "G",    # flake8-logging-format (incl. G004 lazy logging)
    "D",    # pydocstyle
    "RUF",  # Ruff-specific rules
    # Add "PT" via addons/TESTING.md and "S" via addons/SECURITY.md when enabled
]
ignore = [
    "COM812", # Managed by ruff format
    "ISC001", # Managed by ruff format
    "E501",   # Line length managed best-effort by ruff format
    # If switching to select = ["ALL"], also ignore:
    # W191, E111, E114, E117, D206, D300, Q000-Q003, COM819
]

[tool.ruff.lint.pydocstyle]
convention = "google"            # "google" | "numpy" | "pep257"

[tool.ruff.lint.per-file-ignores]
"tests/**/*.py" = ["D100", "D103", "D104"]

[tool.ruff.format]
quote-style = "double"
indent-style = "space"
skip-magic-trailing-comma = false
line-ending = "auto"

[tool.mypy]
files = ["src"]
python_version = "3.X"           # Replace to match the project's minimum Python (e.g., "3.8", "3.10", "3.12")
strict = true
show_error_codes = true
warn_unused_configs = true

[[tool.mypy.overrides]]
module = "tests.*"
disallow_untyped_defs = false
check_untyped_defs = false

# Alternative if standardizing on Astral's `ty` (v1.0+):
# [tool.ty.rules]
# possibly-unresolved-reference = "error"
# [tool.ty.analysis]
# allowed-unresolved-imports = []
```

### Standard Local / Agent Verification Commands

Prefix each command with the project's active environment runner (`<run>`, e.g., empty inside an activated `.venv`, `conda run -n <env>`, or `uv run` when [`addons/UV.md`](addons/UV.md) is enabled):

```bash
# 1. Lint & format check (zero edits allowed during verification)
<run> ruff check .
<run> ruff format --check .

# 2. Static type check (swap for `<run> ty check` or `<run> basedpyright` if configured)
<run> mypy
```

---

## 6. Basic CI & Verification Hygiene

If the project uses GitHub Actions CI, keep workflows minimal, reproducible, and least-privilege (`permissions: contents: read`):

```yaml
permissions:
  contents: read

jobs:
  check:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.X", "3.Y"] # Replace with this project's declared Python versions
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7  # Replace with setup-uv if UV.md is enabled
        with:
          python-version: ${{ matrix.python-version }}
      - run: <install-project-and-dev-deps>
      - run: ruff check .
      - run: ruff format --check .
      - run: mypy
```

- When [`addons/SECURITY.md`](addons/SECURITY.md) is enabled, pin all third-party actions to full 40-char commit SHAs and audit workflows with `zizmor`.
- When [`addons/TESTING.md`](addons/TESTING.md) is enabled, run `pytest --cov --cov-report=term-missing` in the same job.

---

## 7. Critic & Auditor Verification Checklist

Every item must be backed by **actual command output or concrete file inspection** from the current workspace — no mocks replacing real checks, no "assumed passing", no paraphrased summaries without exit codes. Append gates from enabled add-ons only (`U1`–`U3` from [`UV.md`](addons/UV.md), `P1`–`P4` from [`PACKAGING.md`](addons/PACKAGING.md), `T1`–`T3` from [`TESTING.md`](addons/TESTING.md), `S1`–`S4` from [`SECURITY.md`](addons/SECURITY.md), `PF1`–`PF3` from [`PERFORMANCE.md`](addons/PERFORMANCE.md), `SV1`–`SV4` from [`SERVICES.md`](addons/SERVICES.md), `CR1`–`CR3` from [`CODE_REVIEW.md`](addons/CODE_REVIEW.md)).

| # | Gate | Objective Check / Command | Pass Criteria |
| :--- | :--- | :--- | :--- |
| 1 | **Reuse gate** | Inspect Explorer/handoff table for new non-trivial components | Stdlib/OSS candidates compared before custom utilities; license & maintenance noted |
| 2 | **Layout & config** | Inspect tree & `pyproject.toml` | `src/<pkg>/` (or documented flat script), `__all__` on public API, no scattered legacy tool dot-files unless justified; declared Python version agrees across Ruff `target-version` and type checker `python_version` |
| 3 | **Lint** | `<run> ruff check .` | Exit `0`; zero errors; no broad `# noqa` without justification; `G004` active |
| 4 | **Format** | `<run> ruff format --check .` | Exit `0`; zero files would be reformatted |
| 5 | **Type check** | `<run> mypy` (or `<run> ty check` / `<run> basedpyright`) | Exit `0`; strict mode active on `src/`; no bare `# type: ignore` |
| 6 | **Logging & errors** | Diff/grep review of `src/` | Zero `print()` diagnostics or `basicConfig()` in library modules; `NullHandler` present for libraries; lazy `%` logging; no bare `except:` or swallowed exceptions; exception chaining (`from err`) used |
| 7 | **Root cause & clarity** | Diff review of changes | Fixes resolve underlying root causes cleanly for long-term stability (no symptom patches, fake defaults, or workaround hacks); external boundaries fail fast; *why* comments explain non-obvious invariants |
| 8 | **Add-ons & overlays** *(if applicable)* | Compare active add-ons/overlays against repo | All enabled add-on gates pass; only explicitly justified overrides differ from baseline |

**Failure handling:** Any failed gate blocks approval. Report the exact command, exit code, and offending output lines; fix the root cause rather than weakening rules or adding blind suppressions.

---

## 8. Reference Links

### PEPs & Official Python Docs
- PEP 8 (Style Guide): https://peps.python.org/pep-0008/
- PEP 257 (Docstring Conventions): https://peps.python.org/pep-0257/
- PEP 484 (Type Hints): https://peps.python.org/pep-0484/
- PEP 561 (Distributing and Packaging Type Information): https://peps.python.org/pep-0561/
- PEP 563 (Postponed Evaluation of Annotations): https://peps.python.org/pep-0563/
- PEP 585 (Type Hinting Generics in Standard Collections): https://peps.python.org/pep-0585/
- PEP 604 (Union Operator `X | Y`): https://peps.python.org/pep-0604/
- PEP 695 (Type Parameter Syntax): https://peps.python.org/pep-0695/
- Python Versions Lifecycle (`devguide`): https://devguide.python.org/versions
- PyPA `src` Layout vs. Flat Layout: https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/
- Python Logging HOWTO: https://docs.python.org/3/howto/logging.html

### Style Guides & Core Quality Toolchain
- Google Python Style Guide: https://google.github.io/styleguide/pyguide.html
- Software Engineering at Google: https://abseil.io/resources/swe-book
- Scientific Python Development Guide: https://learn.scientific-python.org/development/
- `sp-repo-review` (Scientific Python repo auditor): https://pypi.org/project/sp-repo-review/
- `ruff` docs & repo: https://docs.astral.sh/ruff/ · https://github.com/astral-sh/ruff
- `ty` docs, config & v1.0 announcement: https://docs.astral.sh/ty/ · https://docs.astral.sh/ty/reference/configuration · https://astral.sh/blog/ty-1.0 · https://github.com/astral-sh/ty
- `mypy` configuration file docs: https://mypy.readthedocs.io/en/stable/config_file.html
- `prek` (Rust drop-in for `pre-commit`): https://github.com/j178/prek

### Optional Add-Ons in This Pack
- [`addons/UV.md`](addons/UV.md) — `uv` environment & lockfile standards
- [`addons/PACKAGING.md`](addons/PACKAGING.md) — packaging, build backends & publishing standards
- [`addons/TESTING.md`](addons/TESTING.md) — `pytest` & coverage standards
- [`addons/SECURITY.md`](addons/SECURITY.md) — security, vulnerability audit & CI hardening standards
- [`addons/PERFORMANCE.md`](addons/PERFORMANCE.md) — profiling, benchmarks & algorithmic efficiency standards
- [`addons/SERVICES.md`](addons/SERVICES.md) — backend service & Twelve-Factor runtime standards
- [`addons/CODE_REVIEW.md`](addons/CODE_REVIEW.md) — code review rubric, ADRs & deprecation policy
