# Optional Add-On: Security & Supply-Chain Hygiene

> **Compose with:** [`PYTHON_STANDARDS.md`](../PYTHON_STANDARDS.md) (required base).
> **Enable when:** A project is public/open-source, handles untrusted inputs or credentials, exposes network APIs, deploys to production, or requires hardened CI/supply-chain auditing.
> **Skip when:** Lightweight local experiments, internal prototypes, or offline scripts with no untrusted inputs or release surface.

---

## 1. Security & Supply-Chain Requirements

- **Secret hygiene:** Never commit secrets, tokens, private keys, or `.env` files. Run `gitleaks` or `detect-secrets` via `pre-commit`/`prek` and CI.
- **Static security linting (Ruff `S`):** Enable `flake8-bandit` (`S`) rules to flag unsafe `eval`/`exec`, `pickle` on untrusted data, `subprocess(..., shell=True)`, hardcoded credentials, and unsafe SQL/path construction. Ignore `S101` (`assert`) only under `tests/**`.
- **Dependency vulnerability auditing:** Audit the project's actual environment or lockfile export with `pip-audit` (do **not** run bare `uvx pip-audit`, which audits only its own temp env).
- **Automated dependency updates:** Configure **Dependabot** or **Renovate** (use `package-ecosystem: "uv"` if [`UV.md`](UV.md) is enabled, plus `"github-actions"` when CI workflows exist).
- **GitHub Actions hardening:**
  - Set top-level `permissions: contents: read`. Grant elevated permissions (e.g., `id-token: write`) only on isolated jobs that need them.
  - **Pin all third-party actions to full 40-char commit SHAs** with a version comment (verify the current SHA via GitHub before committing — e.g., `actions/checkout` v7, `astral-sh/setup-uv` v10.4.x).
  - Audit workflow files with **`zizmor`** to catch template injection, unpinned actions, and over-privileged tokens.

---

## 2. `pyproject.toml` Additions

Add Ruff's `S` rule family alongside the base settings in `PYTHON_STANDARDS.md`:

```toml
[tool.ruff.lint]
extend-select = ["S"]            # flake8-bandit security checks

[tool.ruff.lint.per-file-ignores]
"tests/**/*.py" = ["S101", "D100", "D103", "D104"]
```

*(Because TOML replaces arrays rather than merging them, merge `extend-select` and `per-file-ignores` into the project's existing `[tool.ruff.lint]` table rather than duplicating keys.)*

---

## 3. Verification Commands

Use the project's active environment runner (`<run>`):

```bash
# 1. Dependency vulnerability scan (plain venv/pip/conda)
<run> pip-audit

# Or when UV.md is also enabled (stable path against uv.lock):
uv export --format requirements.txt --output-file /tmp/requirements.txt
uvx pip-audit -r /tmp/requirements.txt
rm -f /tmp/requirements.txt
# Preview alternative (uv): uv audit --preview --locked

# 2. Secret scan (if installed)
gitleaks detect --no-git         # or: detect-secrets scan

# 3. GitHub Actions static security audit (if .github/workflows/ exists)
zizmor .github/workflows
```

---

## 4. Additional Critic & Auditor Gates (When `SECURITY.md` Is Enabled)

| # | Gate | Objective Check / Command | Pass Criteria |
| :--- | :--- | :--- | :--- |
| S1 | **Static security lint** | `<run> ruff check .` (with `S` enabled) | Exit `0`; no unsafe patterns or blind `# noqa: S...` suppressions; `S101` ignored only under `tests/**` |
| S2 | **Dependency audit** | `<run> pip-audit` (or exported lockfile / `uv audit --preview --locked`) | Exit `0` or every advisory documented with remediation/expiry |
| S3 | **Secret scan** | `gitleaks` / `detect-secrets` | Zero committed secrets, tokens, keys, or `.env` files |
| S4 | **CI hardening** *(if workflows exist)* | Inspect YAML + `zizmor .github/workflows` | Top-level `permissions: contents: read`; third-party actions pinned to 40-char SHAs; `zizmor` reports zero unresolved findings |

---

## 5. Reference Links

- `pip-audit`: https://github.com/pypa/pip-audit
- `zizmor` (GitHub Actions security linter): https://github.com/zizmorcore/zizmor
- `ruff` `flake8-bandit` (`S`) rules: https://docs.astral.sh/ruff/rules/#flake8-bandit-s
