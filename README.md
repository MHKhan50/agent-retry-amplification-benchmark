# Agent Retry Amplification Benchmark (ARAM)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24228328.svg)](https://doi.org/10.5281/zenodo.24228328)
[![tests](https://github.com/MHKhan50/agent-retry-amplification-benchmark/actions/workflows/tests.yml/badge.svg)](https://github.com/MHKhan50/agent-retry-amplification-benchmark/actions/workflows/tests.yml)

**Version:** 0.1.1
**Author:** Muzammal Hussain
**Date:** 2 November 2026
**Status:** Complete. Simulator baseline (this repository); real-model follow-up in a separate repository (below)

> **Real-model follow-up.** The same question, after a timeout whose outcome is unknown, is tested with five local
> LLMs (qwen2.5, llama3.1/3.2, mistral) in
> [ambiguous-tool-outcome-recovery](https://github.com/MHKhan50/ambiguous-tool-outcome-recovery). The main result:
> without help, models retry like a blind retry policy. A status tool alone does not stop duplicates, because models
> often do not call it, while an idempotency key does.

## Research question
When a tool call commits a side effect but its response is lost or reports a transient failure, how do retry policies affect task completion, duplicate side effects, request amplification and latency?

## Policies
- `no_retry`: one attempt only.
- `naive_retry`: retries up to five attempts with a fixed one-step delay.
- `bounded_backoff`: at most three attempts with exponential backoff.
- `idempotency_key`: up to five attempts with an idealised server-side idempotency contract that deduplicates repeated effects.

## Run
Requires Python 3.9+; standard library only.

```bash
python3 run_benchmark.py
python3 -m unittest discover -s tests -v
```

Default run: 6,000 synthetic scenarios across five seeds and 24,000 policy evaluations.

## Metrics
Task success rate, mean attempts, mean retry amplification, duplicate-side-effect episode rate, mean duplicate side effects, and mean latency steps.

## Results (simulator, 6,000 scenarios × 5 seeds, 24,000 policy evaluations)

| Policy | Task success | Mean attempts | Episodes with a duplicate side effect | Mean duplicates | Mean latency (steps) |
|---|---|---|---|---|---|
| `no_retry` | 29.1% | 1.00 | 0.0% | 0.00 | 2.0 |
| `naive_retry` | 94.3% | 2.62 | 30.3% | 0.68 | 6.9 |
| `bounded_backoff` | 71.4% | 2.18 | 30.3% | 0.50 | 6.0 |
| `idempotency_key` | 94.3% | 2.62 | 0.0% | 0.00 | 9.3 |

![Task success and duplicate side effects by retry policy](figures/retry_tradeoff.png)

1. Retrying is needed: without it, only 29% of tasks succeed when tool calls fail transiently.
2. Blind retries buy that success with duplicates: 30% of episodes repeat a side effect that had already happened.
3. Backoff alone does not fix this. It cuts attempts and latency but leaves the same 30% of episodes with duplicates, and loses success (71%).
4. An idempotency key keeps the full success rate with no duplicates, at the cost of longer waits in this simulator (9.3 steps).

Full table: `outputs/policy_summary.csv`; every episode: `outputs/episode_results.csv`.

## Articles
- [Agent retry amplification: when a failed tool response repeats a successful side effect](https://masmatixinnovations.co.uk/insights/agent-retry-amplification-benchmark.html) (simulator)
- [LLM agents after an ambiguous timeout](https://masmatixinnovations.co.uk/insights/llm-agents-retry-after-ambiguous-timeout.html) (real-model follow-up)

## Important interpretation boundary
This is a deterministic, stylised simulator. It is not a test of deployed LLM agents, real payment APIs, production retry middleware, distributed databases, or actual external side effects. The idempotency policy assumes an ideal server-side deduplication contract; real systems must define key scope, retention, payload matching, concurrency behaviour and failure recovery. Results are not safety or reliability guarantees.

## Authors

**Muzammal Hussain**

Software engineer, data scientist and AI researcher based in Glasgow, United Kingdom (ORCID: [0009-0001-2570-5686](https://orcid.org/0009-0001-2570-5686)).

## Authors

**Muzammal Hussain** — Software engineer, data scientist and AI researcher based in Glasgow, United Kingdom (ORCID: 0009-0001-2570-5686).
