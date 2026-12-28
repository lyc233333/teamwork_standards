# Optional Add-On: Packaging, Build Backends & Distribution

> **Compose with:** [`PYTHON_STANDARDS.md`](../PYTHON_STANDARDS.md) (required base). May be combined with [`UV.md`](UV.md) or used standalone with any environment manager (`pip`, `conda`, `poetry`, `hatch`, etc.).
> **Enable when:** A project builds wheels/sdists, ships a library or installable CLI, or publishes to PyPI / an internal package index.

---

## 1. Layout & Packaging Metadata Requirements

- **Use `src/` layout** (`src/<package>/__init__.py`) so tests and local checks always import the installed distribution rather than accidentally importing the working directory.
- **PEP 517/518/621/639 `pyproject.toml`:**
  - Declare `[build-system]` explicitly with a maintained backend (do not introduce `setup.py` for greenfield pure-Python packages).
  - Use **PEP 639** SPDX license identifiers (`license = "MIT"`, `license-files = ["LICENSE"]`) instead of legacy `{ text = ... }` / `{ file = ... }` tables or `License ::` Trove classifiers.
  - Ship an empty **`py.typed`** marker file inside `src/<package>/` for typed libraries (PEP 561).
- **Avoid legacy build files:** Do not add `setup.py`, `setup.cfg`, or `MANIFEST.in` unless a specific backend/extension requires them (document why in the repo).

---

## 2. Build Backend Selection Matrix

| Backend | Best For | Trade-Offs |
| :--- | :--- | :--- |
| **`hatchling`** *(default)* | General-purpose and public pure-Python libraries | PyPA-aligned, supports hooks/plugins (e.g., `hatch-vcs`), granular sdist/wheel rules, no Rust toolchain required for downstream source-distro builds |
| **`flit_core`** | Minimal pure-Python packages | Tiny footprint, zero external build burden; intentionally no hooks or extension builds |
| **`uv_build`** | Internal pure-Python apps/monorepos using `uv` | Fastest zero-config backend; pin matching `uv` minor range (shares `uv`'s versioning policy). No extensions/hooks; requires Rust toolchain for source builds |
| **`scikit-build-core`** | Packages compiling C/C++/CUDA extensions | CMake-based modern replacement for `setuptools` extensions (configure via domain overlay) |
| **`setuptools`** | Legacy repos or specialized compatibility needs | Broadest edge-case support, but slower and more verbose; avoid for greenfield pure-Python projects |

---

## 3. Minimal `pyproject.toml` Build & Metadata Additions

```toml
[build-system]
requires = ["hatchling>=1.27.0"]
build-backend = "hatchling.build"

# Alternatives:
# requires = ["flit_core>=3.9,<4"]
# build-backend = "flit_core.buildapi"
#
# requires = ["uv_build>=0.14.0,<0.15"]   # Match installed uv minor series
# build-backend = "uv_build"

[project]
name = "my-package"
version = "0.1.0"
description = "Concise one-line package description."
readme = "README.md"
requires-python = ">=X.Y"        # Set to this project's minimum Python version
license = "MIT"                  # PEP 639 SPDX expression
license-files = ["LICENSE"]
dependencies = []

# Optional CLI entry point:
# [project.scripts]
# my-cli = "my_package.cli:main"
```

---

## 4. Build, Validation & Publishing Standards

```bash
# Build wheel + sdist into dist/ (or `uv build` if UV.md is also enabled)
python -m build

# Validate package metadata and rendered README before release
twine check --strict dist/*
```

- **Workspace check (when using `uv` workspaces):** Verify published packages build cleanly without workspace-only sources (e.g., `uv build --no-sources`).
- **Two-job CI publishing:** Keep `build` and `publish` as separate jobs. Grant `permissions: id-token: write` **only** to the isolated `publish` job backed by a protected GitHub Environment, using **PyPI Trusted Publishing (OIDC)** (`pypa/gh-action-pypi-publish` pinned to a verified SHA/release, or `uv publish`) rather than long-lived API tokens.
- **No unverified wheels:** Always install and test the built artifact (or editable install in `src/` layout) before cutting a release.

---

## 5. Additional Critic & Auditor Gates (When `PACKAGING.md` Is Enabled)

| # | Gate | Objective Check / Command | Pass Criteria |
| :--- | :--- | :--- | :--- |
| P1 | **Build backend & metadata** | Inspect `pyproject.toml` & `src/<pkg>/` | Explicit `[build-system]` (no stray `setup.py`); PEP 621/639 metadata (`license`, `license-files`, `readme`); `py.typed` present for typed libraries |
| P2 | **Wheel & sdist build** | `python -m build` (or `uv build`) | Exit `0`; both `.whl` and `.tar.gz` generated in `dist/` with expected package contents |
| P3 | **Metadata validation** | `twine check --strict dist/*` | Exit `0`; zero metadata/README warnings or errors |
| P4 | **Publish security** *(if release workflow exists)* | Inspect release workflow YAML | Separate `build` -> `publish` jobs; `id-token: write` scoped strictly to `publish` job using OIDC / Trusted Publishing; no hardcoded PyPI tokens |

---

## 6. Reference Links

- PEP 517 (Build System Interface): https://peps.python.org/pep-0517/
- PEP 518 (Minimum Build System Requirements): https://peps.python.org/pep-0518/
- PEP 561 (Distributing and Packaging Type Information): https://peps.python.org/pep-0561/
- PEP 621 (Storing Project Metadata in `pyproject.toml`): https://peps.python.org/pep-0621/
- PEP 639 (Improving License Clarity / SPDX): https://peps.python.org/pep-0639/
- PyPA Packaging User Guide: https://packaging.python.org/
- PyPA `src` Layout vs. Flat Layout: https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/
- PyPA `sampleproject`: https://github.com/pypa/sampleproject
- Scientific Python `cookie`: https://github.com/scientific-python/cookie
