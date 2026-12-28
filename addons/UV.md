# Optional Add-On: `uv` Environment & Dependency Management

> **Compose with:** [`PYTHON_STANDARDS.md`](../PYTHON_STANDARDS.md) (required base).
> **Enable when:** A project chooses `uv` for Python/environment management, dependency resolution, locking, scripts, or monorepo workspaces.
> **Precedence:** Adds `uv`-specific requirements and fills in the `<run>` command prefix from the base standard with `uv run`.

---

## 1. Core `uv` Requirements

- **Committed lockfile:** Keep `uv.lock` in version control for reproducible installs across local dev, CI, and agents.
- **Standard metadata:** Declare dependencies in `pyproject.toml` using PEP 621 (`[project].dependencies`) and PEP 735 (`[dependency-groups]`, e.g., `dev`). Do not maintain `requirements*.txt` as a competing source of truth (export only when an external tool requires it).
- **CI vs. Docker lock flags:**
  - **CI & verification (`--locked`):** Always use `uv sync --locked` (fails if `uv.lock` is missing *or* out of sync with `pyproject.toml`).
  - **Staged Docker layers (`--frozen`):** Reserve `--frozen` for layers where `uv.lock` is copied before `pyproject.toml`.
- **Workspaces (multi-package repos):** Declare `[tool.uv.workspace]` (`members = ["packages/*", "app"]`) at the repo root and link sibling packages via `[tool.uv.sources]` (`shared-lib = { workspace = true }`) so everything shares one root `uv.lock`.
- **Do not mandate `uv_build`:** `uv` manages environments and dependencies regardless of build backend. Choose a build backend separately via [`PACKAGING.md`](PACKAGING.md) if distributing the project.

---

## 2. `pyproject.toml` Additions

Add these tables to the project's `pyproject.toml` alongside the base settings in `PYTHON_STANDARDS.md`:

```toml
[dependency-groups]              # PEP 735 (not emitted to wheel metadata)
dev = [
    "mypy",
    "ruff",
    # Add if TESTING.md is enabled:
    # "pytest",                  # "pytest>=9.0" on Python >=3.10; "pytest>=8,<9" on 3.8-3.9
    # "pytest-cov",
]

# Optional: multi-package workspace root
# [tool.uv.workspace]
# members = ["packages/*", "app"]
#
# [tool.uv.sources]
# shared-lib = { workspace = true }
```

Add dependencies with `uv add <pkg>` (runtime) or `uv add --group dev <pkg>` (dev tooling) rather than editing `uv.lock` by hand.

---

## 3. Standard `uv` Command Mapping

Replaces the base `<run>` prefix when this add-on is enabled:

```bash
# 1. Reproducible environment sync
uv sync --locked --all-groups

# 2. Base quality gates (run inside the synced project environment)
uv run ruff check .
uv run ruff format --check .
uv run mypy                      # or `uv run ty check` / `uv run basedpyright`

# 3. If TESTING.md is enabled:
# uv run pytest --cov --cov-report=term-missing

# 4. If SECURITY.md is enabled (do NOT run bare `uvx pip-audit`):
# uv export --format requirements.txt --output-file /tmp/requirements.txt
# uvx pip-audit -r /tmp/requirements.txt
# rm -f /tmp/requirements.txt
# (Preview alternative: uv audit --preview --locked)
```

---

## 4. GitHub Actions CI Additions

When this add-on is active, use `astral-sh/setup-uv` instead of `actions/setup-python` (pin third-party actions to verified 40-char commit SHAs when [`SECURITY.md`](SECURITY.md) is enabled):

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
      - uses: astral-sh/setup-uv@v10   # Pin to full 40-char SHA if SECURITY.md is enabled
        with:
          enable-cache: true
          python-version: ${{ matrix.python-version }}
      - run: uv sync --locked --all-groups
      - run: uv run ruff check .
      - run: uv run ruff format --check .
      - run: uv run mypy
      # If TESTING.md is enabled:
      # - run: uv run pytest --cov --cov-report=term-missing
```

---

## 5. Additional Critic & Auditor Gates (When `UV.md` Is Enabled)

| # | Gate | Objective Check / Command | Pass Criteria |
| :--- | :--- | :--- | :--- |
| U1 | **Lockfile & sync** | `uv sync --locked --all-groups` | Exit `0`; `uv.lock` committed and matches `pyproject.toml` |
| U2 | **No competing dep file** | Inspect repo root | No hand-maintained `requirements*.txt` duplicating `pyproject.toml` (unless documented export) |
| U3 | **CI uses `--locked`** | Inspect `.github/workflows/*.yml` | Uses `uv sync --locked` (not `--frozen`, except documented staged Docker builds) |

---

## 6. Reference Links

- `uv` Documentation & Repo: https://docs.astral.sh/uv/ · https://github.com/astral-sh/uv
- `uv` GitHub Actions Guide: https://docs.astral.sh/uv/guides/integration/github/
- PEP 735 (Dependency Groups in `pyproject.toml`): https://peps.python.org/pep-0735/
- PEP 751 (Lockfile Format `pylock.toml`): https://peps.python.org/pep-0751/
- Maintained `uv` templates: https://github.com/osprey-oss/cookiecutter-uv · https://github.com/pawamoy/copier-uv
