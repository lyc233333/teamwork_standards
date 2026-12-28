# Optional Companion Standard: Local-First Git Workflow

> **Language-agnostic companion** to [`PYTHON_STANDARDS.md`](PYTHON_STANDARDS.md) — can be used on any project (Python, C++, ROS, docs, mixed repos) during `/teamwork` runs.
> **Default assumption:** Git is **local-only**. Do **not** create remotes, host on GitHub, push, or open PRs unless explicitly requested.

---

## 1. Repository Setup, Init & `.gitignore` Hygiene

### Initializing a New Local Repository *(only when the project is not yet a Git repo)*
1. Confirm you are not already inside a Git repository (`git rev-parse --show-toplevel`); do **not** nest a second `.git` directory inside an existing repo.
2. Initialize with an explicit default branch name: `git init -b main` *(or the repo's preferred branch name)*.
3. Create `.gitignore` **before** the first `git add` so venvs, caches, secrets, and large artifacts never enter history.
4. Check `git config user.name` and `git config user.email` before committing; if unset, use the user's connected GitHub identity (e.g., `login`/name and `<id>+<login>@users.noreply.github.com` from `gh api user`) when approved, or ask the user rather than inventing placeholder identities.
5. Stage intended files explicitly, inspect `git status`, and create the initial commit (e.g., `chore: initial commit`). Do **not** configure remotes or push unless explicitly requested.

### `.gitignore` Baseline
- **Keep generated and sensitive files untracked:** Maintain a `.gitignore` covering:
  - Virtual environments & local tool state (`.venv/`, `venv/`, `.conda/`, `.uv-cache/`)
  - Caches & compiled artifacts (`__pycache__/`, `*.py[cod]`, `.ruff_cache/`, `.mypy_cache/`, `.pytest_cache/`, `.coverage`, `htmlcov/`)
  - Build outputs (`dist/`, `build/`, `*.egg-info/`)
  - Secrets & local config (`.env`, `.env.*`, `*.pem`, `*.key`, credentials)
  - Large datasets, model checkpoints, simulation dumps, and runtime logs (unless managed via Git LFS or an external artifact store)
  - Editor/OS clutter (`.DS_Store`, `.idea/`, local `.vscode/` overrides)

---

## 2. Commit Hygiene

- **Commit logical milestones:** Group changes around coherent, working units (a feature, root-cause fix, refactor, or docs update) rather than dumping unrelated experiments into one giant commit.
- **Review before committing:** Always run `git status` and inspect `git diff` (or `git diff --cached`) before committing. Stage explicit paths (`git add <file1> <file2>`) rather than blind `git add -A` when unrelated edits may be present.
- **Clear commit messages:** Use concise, imperative subjects describing *what* and *why*. Optional Conventional Commits format works well for automated changelogs:
  ```text
  <type>(<optional-scope>): <short imperative summary>
  ```
  Common types: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `perf`, `ci`.

---

## 3. Agent Safety Guardrails (Hard Rules)

- **No destructive commands without explicit user confirmation:** Never run `git reset --hard`, `git checkout -- .`, `git restore .`, `git clean -fdx`, or delete branches/stashes containing unmerged work.
- **Keep everything local by default:** Never add a remote, push, or open a PR unless the user explicitly asks to publish the repo online.
- **Respect dirty user changes:** Never revert, overwrite, or fold unrelated uncommitted user edits into an agent commit.
- **Fix issues cleanly in history:** Don't commit temporary debug prints, scratch scripts, or broken intermediate states as the final state.

---

## 4. Branching, Parallel Agents & Optional Remote Publishing

- **Branch / worktree isolation:** For risky refactors, multi-step features, or **parallel `/teamwork` agents** working in the same repository, isolate work using a **feature branch** or **`git worktree`** rather than having multiple agents edit the same working tree simultaneously. Clean up merged temporary branches/worktrees once integrated.
- **When publishing online (optional — only when explicitly requested):**
  - **Default: publish a clean snapshot (orphan branch)** so messy local history, old experiments, or previously deleted files are never uploaded:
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
    *(For later updates, don't re-run `git checkout --orphan public` — reuse `public` for a new update commit, or use a new snapshot branch if explicitly agreed. Push full local history instead only when the user explicitly requests it — and in that case, audit `git log --stat` first for secrets or unintended large files.)*
  - Before committing the public snapshot, confirm `git config user.name` and `git config user.email` match the intended public identity (e.g., GitHub `login`/name and `<id>+<login>@users.noreply.github.com` so personal email stays private).
  - Before any first push, review `git ls-files` on the branch being pushed to confirm no `.env` files, keys, credentials, or large datasets are included.
  - Do **not** force-push (`git push --force`) or rewrite/rebase/amend commits that have already been pushed or shared without explicit approval.

---

## 5. Critic & Auditor Gates (When `GIT_WORKFLOW.md` Is Enabled)

| # | Gate | Objective Check / Command | Pass Criteria |
| :--- | :--- | :--- | :--- |
| G1 | **`.gitignore` & tracked files** | `git ls-files` + inspect `.gitignore` | No tracked venvs, caches, `dist/`, `.env`/secrets, or unintended large binary/log artifacts |
| G2 | **Working tree & diff cleanliness** | `git status` & `git diff` | Only intended changes staged/committed; no debug leftovers or hijacked unrelated user edits |
| G3 | **Commit & safety hygiene** | `git log -n 5 --oneline` | Clear, scoped commit messages; repo kept local unless publishing was requested; no unauthorized destructive resets or force-pushes |

---

## 6. Reference Links

- Git Documentation: https://git-scm.com/doc
- GitHub `.gitignore` templates: https://github.com/github/gitignore
- Conventional Commits: https://www.conventionalcommits.org/
- `git-worktree`: https://git-scm.com/docs/git-worktree
