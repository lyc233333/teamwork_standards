# Optional Add-On: PyTorch GPU Inference Performance

> **Compose with:** [`PYTHON_STANDARDS.md`](../PYTHON_STANDARDS.md) + [`PERFORMANCE.md`](PERFORMANCE.md) *(and [`RESEARCH_PERFORMANCE.md`](RESEARCH_PERFORMANCE.md) when inference feeds data-processing, calculation, or sweep tests)*.
> **Enable when:** Running PyTorch model inference on GPU (standalone or before downstream data tests).
> **Skip when:** Pure CPU/data-only tests, non-PyTorch stacks, or glue scripts. *(Do not add training rules here.)*

---

## 1. Core PyTorch GPU Inference Standards

- **Inference mode & no graph retention:** Always call `model.eval()` *(only deviate — and flag it explicitly — if a repo documents intentional MC Dropout / stochastic test-time inference)* and wrap forward passes in `torch.inference_mode()` *(fall back to `torch.no_grad()` on older PyTorch versions that lack `inference_mode`)*. Never accumulate live GPU tensors or computation graphs across iterations — detach and store only needed summaries/outputs.
- **Batching, `DataLoader` & safe opt-ins:** Batch inputs instead of sample-by-sample loops when throughput matters, and tune `DataLoader` (`num_workers`, `pin_memory=True`, `non_blocking=True` for **H2D `CPU → GPU` only**) when host loading starves the GPU. **Match the repo's exact compute precision** (`FP32` / `TF32` / `bf16` / `fp16` `autocast`) — never silently flip precision or toggle unset `TF32` defaults; treat switching precision *(watch `fp16` overflow/underflow and `bf16`/`TF32` mantissa rounding)* or enabling `torch.compile()` as **opt-in** changes requiring explicit request + `PI4` parity checks *(skip `torch.compile()` blindly on short runs, older PyTorch, or dynamic shapes)*.
- **Sync, transfer & VRAM hygiene:** Never use `non_blocking=True` for **D2H (`GPU → CPU`)** without explicit CUDA event/`torch.cuda.synchronize()` (otherwise the CPU may read stale/garbage memory). Keep chained tensor ops on GPU; avoid `.item()` or `.cpu().numpy()` inside inner loops (they trigger implicit CUDA synchronization). Do not spam `torch.cuda.empty_cache()` in tight loops. Always warm up and call `torch.cuda.synchronize()` around wall-clock GPU timings.
- **Decouple inference from downstream data tests:** When inference feeds later data-processing/check scripts, persist inference outputs once outside Git (e.g., under `results/<task-slug>/`, keyed by model/checkpoint/config/seed) so iterating on downstream analysis never re-runs expensive GPU inference *(composes with `RP3` in [`RESEARCH_PERFORMANCE.md`](RESEARCH_PERFORMANCE.md))*.
- **Smoke-slice GPU timing, VRAM & parity:** Before launching a full inference job (and after changing `batch_size`, `num_workers`, precision, or `torch.compile()`), run a tiny representative slice via `Runner` to check peak VRAM, projected total runtime, and numerical parity against the unmodified baseline script *(specifically watching padded/masked `batch_size > 1` ops, `B == 1`/`squeeze()` assumptions, and unseeded RNG inside `Dataset.__getitem__`)*.

---

## 2. Additional Critic & Auditor Gates (When `PYTORCH_INFERENCE.md` Is Enabled)

| # | Gate | Objective Check / Command | Pass Criteria |
| :--- | :--- | :--- | :--- |
| PI1 | **Inference mode & no graph leaks** | Diff review of inference loop | `model.eval()` *(unless documented MC Dropout)* + `torch.inference_mode()` *(or `no_grad()` on legacy PyTorch)*; no retained GPU tensors/graphs across steps |
| PI2 | **Batching, precision & safe opt-ins** | Diff review + parity note | Reasonable batching/`DataLoader` feeding (`non_blocking=True` H2D only); matches repo's precision (`FP32`/`TF32`/`bf16`/`fp16`); any precision change or `torch.compile()` is explicitly requested and parity-checked |
| PI3 | **Sync, transfer & VRAM hygiene** | Diff review of inner loop & timing | No unsynced D2H `non_blocking=True`, no `.item()`/`.cpu().numpy()` sync churn or `empty_cache()` spam inside tight loops; warm-up + `torch.cuda.synchronize()` used for GPU timing |
| PI4 | **Smoke-slice VRAM, timing & parity** | `Runner` smoke/timing note | Small slice timed before full run with peak VRAM + projected runtime + parity vs. unmodified baseline *(checking batch padding/RNG if changed)*; outputs cached outside Git if feeding downstream data tests |

*(Pair with `ROLES.md` §10 **`Optimizer`** when you want a dedicated read-only pass across `PI1`–`PI4` + `PF1`–`PF3` before launching an expensive GPU run.)*
