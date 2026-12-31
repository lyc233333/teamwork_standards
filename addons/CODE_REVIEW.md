# Optional Add-On: Code Review Rubric, ADRs & Deprecation Policy

> **Compose with:** [`PYTHON_STANDARDS.md`](../PYTHON_STANDARDS.md) (required base).
> **Enable when:** Larger repositories, multi-developer teams, long-lived APIs, or `/teamwork` runs that benefit from structured human/agent design reviews and recorded architectural decisions.
> **Skip when:** Solo prototypes or short-lived scripts.

---

## 1. Reviewer Rubric (Adapted from Google Engineering Practices)

Evaluate changes systematically rather than reacting only to surface style:

1. **Design:** Do changes fit the overall architecture cleanly, address the **root cause** rather than patching symptoms, and leave the codebase healthier over time?
2. **Core functionality:** Does the behavior match the requirements with basic fail-fast validation at boundaries? *(Leave exhaustive corner-case, concurrency, and failure-path hardening to optional `QA / Edge-Case Reviewer` when enabled.)*
3. **Complexity & readability:** Can another engineer understand the code without guessing? Flag unnecessary indirection, confusing naming, or missing *why* comments for non-obvious invariants.
4. **Tests / verification:** Are real behaviors verified (via [`TESTING.md`](TESTING.md) if enabled, or the project's documented verification steps)?
5. **Style & docs:** Let automated formatters/linters handle style; focus human/Critic comments on design, correctness, and docstrings/README updates matching behavior changes.
6. **Constructive tone & `Nit:` labels:** Critique the *code*, not the author. Prefix purely optional, non-blocking polish suggestions with `Nit:` so blockers vs. preferences are unmistakable.

> **Approval standard:** Approve when a change demonstrably improves overall code health and passes all enabled gates — do not block indefinitely on unrequested perfection or personal style preferences.

---

## 2. Architecture Decision Records (ADRs)

Record **significant, hard-to-reverse decisions** (e.g., storage engine choice, public API architecture, major dependency adoption, breaking migration) as short numbered Markdown files under `docs/adr/NNNN-short-title.md`:

```markdown
# ADR-0001: <Concise Decision Title>

- **Status:** Proposed | Accepted | Superseded by ADR-XXXX
- **Date:** YYYY-MM-DD

## Context
What problem or constraint forced a decision?

## Decision
What did we choose?

## Alternatives Considered
1. Option A — why rejected
2. Option B — why rejected

## Consequences
Key trade-offs, risks, or follow-up work.
```

Keep ADRs short (typically under 1 page). Do **not** write ADRs for trivial implementation details.

---

## 3. Deprecation & Breaking-Change Policy (For Shared APIs/Libraries)

- **Warn before removing:** Mark deprecated public functions/parameters/options using `warnings.warn(..., DeprecationWarning, stacklevel=2)` with the exact replacement and planned removal version/date.
- **Document in changelog/release notes:** Explicitly list breaking changes, deprecations, and migration steps.
- **Avoid silent behavior changes:** Do not repurpose existing parameter names or return shapes without an explicit deprecation window or major version bump.

---

## 4. Additional Critic & Auditor Gates (When `CODE_REVIEW.md` Is Enabled)

| # | Gate | Objective Check / Command | Pass Criteria |
| :--- | :--- | :--- | :--- |
| CR1 | **Structured review** | Inspect Critic/PR review notes | Covers Design/Root Cause, Functionality, Complexity, Verification, and Docs; optional suggestions labeled `Nit:` |
| CR2 | **ADR coverage** *(if major arch decision made)* | Inspect `docs/adr/` | Significant, hard-to-reverse decisions documented with context, alternatives, and consequences |
| CR3 | **Deprecation hygiene** *(if public API removed/changed)* | Diff review + changelog | Breaking changes documented; deprecations emit `DeprecationWarning` with replacement & removal target |

---

## 5. Reference Links

- Google Engineering Practices (Code Review Guides): https://google.github.io/eng-practices/
- Architecture Decision Records (ADRs): https://adr.github.io/
- Python `warnings` module: https://docs.python.org/3/library/warnings.html
