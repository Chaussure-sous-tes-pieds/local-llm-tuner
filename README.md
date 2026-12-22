# local-llm-tuner

A skill that lets your coding agent (Claude Code, or any agent that can read a SKILL.md) tune a local LLM for **your**
GPU: measure a baseline it can trust, find what is slow, try one change at a time, keep only what is faster **and**
gives the same answers, then send real fixes upstream.

It is the method, not an engine. Nothing to download and trust: no binaries, a few small Python scripts that only
talk to your own OpenAI-compatible server (Strata, llama.cpp `llama-server`, vLLM, ...).

## Why this exists

I had Claude Code tune Qwen4-35B-A3B on an RX 6750 XT (12 GB) over three nights: 25 tok/s (llama.cpp, stock) ->
94 tok/s (Strata, tuned), prompt reading at 20K tokens 506 -> 1240 tok/s, same quality scores. I first shared the
result as a fork with a prebuilt binary. Fair criticism: a fork nobody maintains is not the way. The engine changes
went upstream as pull requests; the process is here, so you can run it on your own weird setup.

## Install (Claude Code)

```bash
git clone https://github.com/Chaussure-sous-tes-pieds/local-llm-tuner
cp -r local-llm-tuner/local-llm-tuner ~/.claude/skills/
```

Then ask: "make my local model faster on this GPU, keep the quality identical". Other agents: point them at
`local-llm-tuner/SKILL.md`.

## What is inside

| File | What it does |
| --- | --- |
| `SKILL.md` | The method: baseline, reliable A/B, check flags really reach the engine, cheap wins, quality gates, profiling, code changes, report, upstream |
| `references/rules.md` | Honesty rules: recommended settings, equal conditions, raw logs, a bad result is presumed to be the agent's mistake, AUDIT.md + verify.sh |
| `references/pitfalls.md` | Mistakes that cost hours (a flag that was never on, a kernel that was fast because it read out of bounds, ...) |
| `references/contributing.md` | How to give results back instead of forking |
| `scripts/bench.py` | Generation tok/s, median, server timings, draft acceptance |
| `scripts/bench_long.py` | Prompt reading tok/s at several context sizes |
| `scripts/needles.py` | Long-context recall, exact score /24 |
| `scripts/same_output.py` | Are the answers identical to the baseline? |

The scripts use only the Python standard library and deterministic filler text (no dataset to download).

## Limits

The scripts measure speed and catch regressions; they are not a full quality benchmark. For your own use case, add a
task you can grade automatically (tests that run, exact answers). Numbers depend on your machine: re-measure, do not
copy settings.

License: [No Big AI License (NBAI-1.0)](LICENSE).
