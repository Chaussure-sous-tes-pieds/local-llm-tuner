---
name: local-llm-tuner
description: Make a local LLM faster on the user's own GPU without losing quality - measure a reliable baseline, find what is slow, try engine settings and kernel changes one at a time, prove each gain with A/B runs and quality gates, and send real fixes upstream instead of forking. Use when the user wants more tokens per second from a local model (Strata, llama.cpp, vLLM, any OpenAI-compatible server), asks why their card is slower than other people's, or wants to tune or profile an inference engine.
---

# Local LLM tuner

Goal: the fastest setup for THIS machine, with the same answers as before, and proof the user can check without
trusting you. Work in small steps; every number comes from a run you can point to.

Read `references/rules.md` first. It is short and it is not optional.

## 0. Before touching anything

1. Write down the hardware (GPU + VRAM, CPU, RAM speed, OS, driver / ROCm / CUDA version) and the model file (exact
   quant, size). Check whether the model fits in VRAM: an MoE that does not fit is limited by the experts that live
   in system RAM, and the levers are different (expert cache hit rate, VRAM headroom).
2. Search what others get on the same card and model: the engine's issues and discussions, its benchmark docs,
   Reddit (r/LocalLLaMA, r/LocalLLM). Note the recommended settings and the reference numbers WITH their links.
   If you end up more than ~20 % below people with the same hardware, assume a mistake on your side first.
3. Use the engine's official build and its recommended settings as the baseline. Never start from a custom build.

## 1. A benchmark you can trust

- `scripts/bench.py` - generation speed, warm server, median of several prompts, temperature 0, fixed seed. It
  prints the server's own timings when the server returns them (more precise than client timing).
- `scripts/bench_long.py` - prompt reading speed at 2K / 8K / 20K tokens. Generation and reading are two different
  problems; measure both.
- Measure the noise before anything else: run the baseline 3 times. If two baseline runs differ by more than the gain
  you are hunting, fix the noise first (wallpaper engines, screen recorders, browsers with video, another model loaded,
  thermal throttling, a game in the background).
- Compare A/B by interleaving (A B A B A B), never "all of A then all of B".
- Keep every raw output: command line, config, server log, the JSON the scripts write. Put them in a `raw/` folder.

## 2. Check the flags really reach the engine

The most common "optimisation does nothing" story is a flag that never arrives. Wrappers and launchers rewrite
arguments. After every change, read the engine's startup log and confirm the feature says it is on (for example a
draft model that logs "0 MiB of draft head" is OFF, whatever the config says). Speculative decoding should show an
acceptance rate in the timings; no acceptance number means no drafting.

## 3. Cheap wins first, one at a time

In this order, each one measured alone against the baseline:

1. Engine options that exist for your GPU family (read the engine's docs for your backend, and its env var list).
2. Speculative decoding (MTP / draft model): depth 2 vs 3, min-p threshold. Check acceptance, not only speed.
3. Memory split: how much VRAM is reserved, expert cache size, what lives on CPU (vision tower, draft head).
4. Prompt-path settings (prefill chunk size, GEMM tuning tables for your exact GPU and model shapes).

Several flags at once: if the bundle wins, keep it only after bisecting it - bundles often hide one flag that is
slower or that changes outputs. Write "did nothing / made it worse" results down too; they save the next person time.

## 4. Quality gates (every candidate, before it is kept)

- Determinism: `scripts/same_output.py` - the same prompts N times at temperature 0. The baseline is usually
  bit-identical run to run; a candidate that is not has changed the math (a reduction order, a race). That is not
  automatically wrong, but it must then pass the other gates and be written down.
- Long-context recall: `scripts/needles.py` - hidden facts in 6K-24K tokens of filler, exact-match score. A kernel
  that reads out of bounds can look FASTER while recall collapses (seen: 24/24 -> 7/24).
- A task score the user cares about (code tests that run, math with exact answers). Same prompts, same settings,
  baseline vs candidate, automatic grading.
- Any kernel change: a bitwise parity test against the reference kernel on random inputs, if the engine has one.

## 5. Profile before writing code

Find where the time goes before changing kernels: `rocprofv3` (AMD), `nsys` / `ncu` (NVIDIA), the engine's own timing
env vars. Typical findings: kernel launch gaps (many tiny kernels -> fusion helps), GEMM kernel picks that are 2-5x off
for your shapes (-> tuning table), CPU waiting on RAM-resident experts (-> VRAM / cache hit rate).

## 6. Code changes

- Work on a branch from the engine's latest main, not an old release.
- Keep every new path opt-in (env var or flag) and the default path byte-identical.
- Build every backend the file touches, or say which ones you could not build.
- Run the parity test and all quality gates. If the engine's code assumes a model shape (head count, group size),
  check that assumption holds for your model before trusting any speed number.

## 7. Report and give it back

- `AUDIT.md`: hardware, baseline, every change with before/after numbers, raw log paths, what failed, what was not
  tested. Self-contained so the user can paste it into another AI and have it checked.
- `verify.sh`: reruns baseline vs final on the user's machine with one command.
- Real fixes and per-GPU tables go upstream as pull requests (see `references/contributing.md`). Do not publish a
  fork with prebuilt binaries as "the faster engine": nobody can audit it and it stops receiving updates the day it
  is made.

See `references/pitfalls.md` for mistakes that cost hours the first time.
