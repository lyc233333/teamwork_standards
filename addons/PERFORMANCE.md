# Optional Add-On: Performance, Profiling & Algorithmic Efficiency

> **Compose with:** [`PYTHON_STANDARDS.md`](../PYTHON_STANDARDS.md) (required base).
> **Enable when:** A project has latency, throughput, memory, or scaling constraints (e.g., data pipelines, numerical/compute-heavy code, high-traffic services).
> **Skip when:** Standard scripts, glue code, or I/O-light tools where clarity dominates and performance is already well within budget.

---

## 1. Core Performance Standards

- **Data structures, native ops & asymptotics first:** Choose appropriate data structures (e.g., `set`/`dict` for membership lookups instead of repeated `list` scans, `collections.deque` for queues), prefer vectorized/batch/library-native operations over nested Python loops where the project already uses them, hoist invariant work and repeated I/O out of hot loops, and avoid obvious accidental `O(n²)` loops on unbounded inputs. *(No profiling required for these obvious Tier-1 wins.)*
- **Measure before micro-optimizing:** Never add caching, manual unrolling, concurrency, or low-level tricks based on guesswork. Establish a reproducible baseline and profile the actual bottleneck first (*Knuth: optimize the critical ~3% backed by data*).
- **Keep optimizations isolated & justified:** Keep performance-critical paths localized with a short inline comment explaining *why* the faster form is used, the invariant it relies on, and the measured gain (e.g., tool + input size + before/after).
- **Explicit resource & memory budgets:** For batch or streaming workloads, prefer generators/iterators or bounded chunks over loading unbounded datasets into memory; document expected memory/latency budgets where callers depend on them.
- **Reproducible benchmarks:** Record Python version, hardware/environment notes, input size, warm-up steps, and variance when comparing before/after performance.

---

## 2. Standard Profiling & Benchmarking Tools

Prefer maintained tools over hand-rolled timing loops:

```bash
# Quick CPU profile (stdlib)
<run> python -m cProfile -s tottime script.py

# Low-overhead sampling profiler (third-party; great for live/multi-threaded code)
<run> py-spy top --pid <pid>     # or: py-spy record -o profile.svg -- python script.py

# Microbenchmarks (avoid naked single-shot time.time() checks)
<run> python -m timeit -s "..." "..."
# Or with pytest (if TESTING.md is enabled): pytest-benchmark

# Memory profiling (third-party)
<run> memray run script.py && <run> memray summary output.bin
```

---

## 3. Additional Critic & Auditor Gates (When `PERFORMANCE.md` Is Enabled)

| # | Gate | Objective Check / Command | Pass Criteria |
| :--- | :--- | :--- | :--- |
| PF1 | **Baseline & profile evidence** | Inspect task notes / PR / handoff | Any non-trivial optimization cites a reproducible profile or benchmark (before/after, input size, env) |
| PF2 | **No obvious scaling traps** | Diff review of hot paths & loops | Appropriate data structures used; vectorized/batch/library-native ops used where applicable; no accidental `O(n²)` scans, repeated invariant work/I/O in hot loops, or unbounded in-memory materialization on large/streaming inputs |
| PF3 | **Invariants & correctness** | Code review + smoke/test run | Optimized path preserves behavior and documents non-obvious algorithmic invariants/trade-offs (*why*, not *what*) |

---

## 4. Reference Links

- Python Profilers (`cProfile` / `profile`): https://docs.python.org/3/library/profile.html
- Python `timeit`: https://docs.python.org/3/library/timeit.html
- `py-spy` (sampling profiler): https://github.com/benfred/py-spy
- `memray` (memory profiler): https://github.com/bloomberg/memray
- `pytest-benchmark`: https://github.com/ionelmc/pytest-benchmark
