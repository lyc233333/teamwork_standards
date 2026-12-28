# Optional Add-On: Testing & Coverage (`pytest`)

> **Compose with:** [`PYTHON_STANDARDS.md`](../PYTHON_STANDARDS.md) (required base).
> **Enable when:** Automated unit/integration testing with `pytest` fits the project (e.g., libraries, CLIs, services, deterministic core logic).
> **Skip or adapt when:** Projects depend heavily on GPUs, large datasets, simulators, or hardware where standard `pytest` runs are impractical—use a project-specific verification script or domain overlay instead.

---

## 1. Testing Standards

- **Test behavior and edge cases** (invalid inputs, empty states, boundary conditions, error paths), not implementation trivia.
- **DAMP over DRY in tests:** Prefer readable, isolated test setup over deep shared helper/fixture chains so a failing test can be understood without jumping through multiple layers.
- **Fixtures & temp files:** Use `tmp_path` (`pathlib.Path`) instead of legacy `tmpdir`; use `yield` fixtures for deterministic teardown; keep fixture scope tight (`function` default).
- **Parameterize:** Use `@pytest.mark.parametrize(..., ids=[...])` for matrixed input/output cases.
- **Mock boundaries, not internals:** Isolate external I/O (HTTP, clocks, subprocesses, third-party APIs) with `monkeypatch` or `unittest.mock` / `pytest-mock`; avoid mocking internal helpers in ways that pass even when real integration is broken.
- **Markers & determinism:** Register every custom marker (`slow`, `integration`) so `--strict-markers` catches typos. Keep default `pytest` runs fast and deterministic (no network access, fixed seeds where randomness appears).
- **Warnings:** Keep `filterwarnings = ["error"]` enabled; suppress third-party deprecations narrowly by warning class and module regex rather than disabling globally.

---

## 2. `pyproject.toml` Additions

Add these tables/rules alongside the base settings in `PYTHON_STANDARDS.md`:

```toml
# Enable Ruff's pytest rules by adding "PT" to [tool.ruff.lint].select:
#   extend-select = ["PT"]

[tool.pytest]                   # pytest 9+ / Python >=3.10 (do NOT mix with ini_options)
minversion = "9.0"
testpaths = ["tests"]
addopts = ["-ra", "-q", "--strict-markers", "--strict-config"]
filterwarnings = ["error"]

[tool.pytest.markers]
slow = "marks tests as slow (deselect with '-m \"not slow\"')"
integration = "marks tests requiring external services"

[tool.coverage.run]
source = ["src"]
branch = true

[tool.coverage.report]
fail_under = 80
show_missing = true
exclude_lines = [
    "pragma: no cover",
    "AssertionError",
    "NotImplementedError",
    "if TYPE_CHECKING:",
    "@(abc\\.)?abstractmethod",
]
```

> **Python 3.8–3.9 note:** `pytest` 9 requires Python `>=3.10`. On Python 3.8–3.9 (or any repo pinned to pytest `<9.0`), pin `pytest>=8,<9` and replace `[tool.pytest]` with `[tool.pytest.ini_options]` using INI-compatible values (`addopts = "-ra -q --strict-markers --strict-config"`, `markers = [...]`). Never define both tables in the same `pyproject.toml`.

If using [`UV.md`](UV.md), add `"pytest"` (or `"pytest>=9.0"` / `"pytest>=8,<9"`) and `"pytest-cov"` to `[dependency-groups].dev`.

---

## 3. Verification Command

Use the project's active environment runner (`<run>`, e.g., `uv run` when [`UV.md`](UV.md) is enabled):

```bash
<run> pytest --cov --cov-report=term-missing
```

In GitHub Actions CI, append the same command after the base lint/format/type checks.

---

## 4. Additional Critic & Auditor Gates (When `TESTING.md` Is Enabled)

| # | Gate | Objective Check / Command | Pass Criteria |
| :--- | :--- | :--- | :--- |
| T1 | **Test suite** | `<run> pytest --cov --cov-report=term-missing` | Exit `0`; tests execute cleanly against the target code (`src/` if packaged) |
| T2 | **Coverage & warnings** | Inspect coverage report & pytest output | Branch coverage `>=` configured `fail_under`; no unapproved warning suppressions |
| T3 | **Test quality** | Diff/inspection + Ruff `PT` check | Assertions test real behavior (internal logic not mocked out); custom markers registered; `tmp_path` used over `tmpdir` |

---

## 5. Reference Links

- `pytest` Configuration Docs: https://docs.pytest.org/en/stable/reference/customize.html
- `pytest` Changelog (pytest 9 native TOML): https://docs.pytest.org/en/stable/changelog.html
