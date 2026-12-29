# Optional Companion Standard: Local-First Git Workflow

> Language-agnostic companion for `/teamwork` (often owned by a **Git Steward** role). **Local-only by default** — never add remotes, push, or open PRs unless explicitly requested.

---

## 1. Init & `.gitignore`

**New local repo** *(skip if `git rev-parse --show-toplevel` succeeds; never nest `.git`)*:
1. `git init -b main` *(or the repo's preferred default branch)*.
2. Create `.gitignore` **before** the first `git add` so venvs, caches, secrets, and large artifacts never enter history.
3. Verify `git config user.name` / `user.email`; if unset, use the user's connected GitHub identity (`login`/name and `<id>+<login>@users.noreply.github.com` from `gh api user`) when approved, or ask the user rather than inventing placeholders.
4. Stage explicit files, check `git status`, and make the initial commit (e.g., `chore: initial commit`).

**`.gitignore` baseline:** Exclude venvs/tool state (`.venv/`, `venv/`, `.conda/`, `.uv-cache/`), caches/builds (`__pycache__/`, `*.py[cod]`, `.ruff_cache/`, `.mypy_cache/`, `.pytest_cache/`, `.coverage`, `htmlcov/`, `dist/`, `build/`, `*.egg-info/`), agent notes & results (`teamwork_notes/`, `results/`), secrets (`.env`, `.env.*`, `*.pem`, `*.key`, credentials), large datasets/checkpoints/logs (unless LFS/external), and OS/editor clutter (`.DS_Store`, `.idea/`, local `.vscode/`).

---

## 2. Commit Hygiene

- **Logical milestones:** Commit coherent, working units (feature, root-cause fix, refactor, docs) — no debug prints, scratch scripts, or broken intermediate states.
- **Inspect & stage explicitly:** Run `git status` and `git diff` (`--cached`) first; stage explicit paths (`git add <files>`) rather than blind `git add -A`.
- **Messages:** Concise imperative subject (*what* and *why*). Optional Conventional Commits: `<type>(<scope>): <summary>` (`feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `perf`, `ci`).

---

## 3. Hard Safety Guardrails

- **No destructive commands** (`git reset --hard`, `git checkout -- .`, `git restore .`, `git clean -fdx`, deleting branches/stashes with unmerged work) without explicit user confirmation.
- **Local-only by default:** No remote creation, pushing, or PRs unless explicitly asked.
- **Respect dirty user changes:** Never revert, overwrite, or fold unrelated user edits into an agent commit.

---

## 4. Branching, Parallel Agents & Optional Remote Publishing

- **Isolation:** For risky refactors or parallel `/teamwork` agents in the same repo, use a feature branch or `git worktree` instead of editing one working tree concurrently; clean up merged temporary branches/worktrees afterward.
- **Publishing online** *(only when explicitly requested)* — **default: clean snapshot (orphan branch)** so messy local history or deleted files are never uploaded:
  ```bash
  git checkout --orphan public
  git reset                                # unstage only; keeps working files intact
  git add <only the files/folders to publish>
  git status                               # verify exact files before committing
  git commit -m "chore: initial public release"
  git remote add origin <repo-url>         # skip if origin is already configured
  git push -u origin public:main           # uploads only this clean snapshot
  git checkout main                        # return to local branch for future work
  ```
  - For later updates, reuse `public` (do not re-run `--orphan`) or use a new snapshot branch if agreed. Push full local history only if explicitly requested (audit `git log --stat` first).
  - Before the public commit/push: confirm `user.name`/`user.email` match the intended public identity (see §1 step 3 so personal email stays private), and check `git ls-files` for secrets or unintended large files.
  - Never `git push --force` or rewrite/rebase/amend already-pushed commits without explicit approval.

---

## 5. Critic & Auditor Gates (When Enabled)

| # | Gate | Objective Check / Command | Pass Criteria |
| :--- | :--- | :--- | :--- |
| G1 | **`.gitignore` & tracked files** | `git ls-files` + inspect `.gitignore` | No tracked venvs, caches, `dist/`, `teamwork_notes/`, `results/`, `.env`/secrets, or unintended large binary/log artifacts |
| G2 | **Working tree & diff cleanliness** | `git status` & `git diff` | Only intended changes staged/committed; no debug leftovers or hijacked unrelated user edits |
| G3 | **Commit & safety hygiene** | `git log -n 5 --oneline` | Clear, scoped commit messages; repo kept local unless publishing was requested; no unauthorized destructive resets or force-pushes |
