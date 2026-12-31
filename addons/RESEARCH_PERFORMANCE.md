# Optional Add-On: Research & Compute-Heavy Performance

> **Compose with:** [`PYTHON_STANDARDS.md`](../PYTHON_STANDARDS.md) + [`PERFORMANCE.md`](PERFORMANCE.md) *(do not duplicate general profiling tools or `PF1`–`PF3` here)*.
> **Focus:** Data processing, numerical calculation, checks, and parameter-sweep tests *(pair with [`PYTORCH_INFERENCE.md`](PYTORCH_INFERENCE.md) when a task also runs PyTorch GPU model inference)*.
> **Enable when:** Research, simulation, data-analysis, or parameter-sweep scripts where a single full run takes minutes to hours and shares common harness code across experiments.
> **Skip when:** Ordinary apps, glue scripts, or fast I/O-light tools. *(Other framework/domain-specific rules such as training pipelines or ROS/robotics belong in `overlays/`.)*

---

## 1. Core Research Performance Standards

- **Vectorize, batch & hoist invariants:** Use library-native, vectorized, or batched operations (e.g., NumPy/SciPy/tensor bulk ops) instead of nested Python loops over large arrays/collections. Hoist constant setup, shape conversions, repeated disk reads, and host↔device transfers out of hot loops.
- **Reuse the shared parallel harness & avoid IPC traps:** Plug new test scripts into the repository's existing execution / multi-process harness (named by `Architect`) from the start rather than writing a serial script to rewrite later. Avoid unnecessary pickling/serialization copies, tiny task granularity dominated by IPC overhead, and worker thread oversubscription (e.g., unpinned `OMP_NUM_THREADS` / BLAS threads inside multi-process workers).
- **Deduplicate & cache across runs/sweeps:** Avoid recomputing shared setup, preprocessed data, or baseline outputs on every parameter combination. Cache expensive intermediates safely (keyed by config, seed, and input fingerprint) in gitignored/external storage (e.g., `results/` or a configured cache directory — never committed).
- **CPU by default — move a data/calc step to GPU only when *all 5* hold:**
  1. **Proven bottleneck:** Smoke timing or profiling (`PF1` / `RP4`) shows this step dominates total runtime *(not guesswork)*.
  2. **GPU-friendly shape & transfer:** Large, dense, uniform parallel math *(or data already resident on GPU)* with minimal H2D/D2H round-trips — skip small arrays, disk I/O, branchy logic, or irregular/variable-size ops.
  3. **Low-effort drop-in:** Uses an existing, installed GPU-native API — **no** custom CUDA kernels or heavy rewrites of CPU-only single-sample libraries *(e.g., standard OpenCV/Open3D)*.
  4. **Single batched GPU process:** Runs in one batched GPU process *(never spawn separate CUDA contexts across many CPU multiprocessing workers)*.
  5. **Cheap parity check:** Any `FP64 → FP32` or library behavior drift is quickly verified against the CPU baseline on a smoke slice (`RP4`).
  *(If any condition fails, keep the step on CPU + the shared multi-process harness with inner threads capped.)*
- **Smoke-slice timing & result parity:** Before launching an expensive full run (and after any optimization edit), run a tiny representative slice via `Runner` to project full runtime and verify numerical/output parity (including fixed seeds/tolerances) against the unoptimized baseline.

---

## 2. Three-Tier Optimization Split

- **Tier 1 — Obvious idiomatic efficiency (`Worker`, from the start):** Vectorized/batch ops over nested Python loops, `set`/`dict` lookups, hoisted invariants/I/O, and reusing the shared parallel harness. No profiling required.
- **Tier 2 — High-ROI optimization pass (optional `ROLES.md` §10 `Optimizer`):** Runs read-only after working code + `Critic` *(ideally with a `Runner` smoke/profile summary)* to catch high-level bottlenecks **and** any missed Tier-1 traps before paying for a long full run.
- **Tier 3 — Low-ROI micro-tweaks (skip):** Unreadable bit-twiddling, manual loop unrolling, or speculative `<5–10%` tweaks without profile evidence.

---

## 3. Additional Critic & Auditor Gates (When `RESEARCH_PERFORMANCE.md` Is Enabled)

| # | Gate | Objective Check / Command | Pass Criteria |
| :--- | :--- | :--- | :--- |
| RP1 | **Vectorize / batch / hoist** | Diff review of hot paths | Library-native/vectorized/batch ops used over nested Python loops; no repeated invariant work, disk reads, or device transfers in hot loops |
| RP2 | **Shared harness, GPU gate & IPC hygiene** | Design note + diff review | Reuses existing repo execution/parallel harness (if present); no obvious pickling bloat, tiny-task IPC thrashing, or worker thread oversubscription; any CPU→GPU port satisfies all 5 GPU-gate conditions |
| RP3 | **Sweep dedup & safe caching** | Diff review *(if sweeps/shared stages exist)* | Shared expensive stages not needlessly recomputed; caches keyed by config/seed/input and stored outside Git |
| RP4 | **Smoke-slice timing & parity** | `Runner` smoke/timing note | Representative tiny slice timed before full run; optimized version matches baseline outputs within stated tolerance (or exact seed parity) |

*(Enable `ROLES.md` §10 **`Optimizer`** when you want a dedicated read-only check of `RP1`–`RP4` + `PF1`–`PF3` before launching an expensive full test run.)*
