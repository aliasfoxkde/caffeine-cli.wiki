# Benchmarks

## Verified measurement

The only Rust/Python timing comparison so far is `pipe --check`, a no-model process-start health check. Thirty-one interleaved runs produced identical stdout, stderr and exit status:

| Measure | Python reference | Rust release prototype |
|---|---:|---:|
| Median wall time | 185.422 ms | 1.668 ms |
| p95 wall time | 209.969 ms | 2.616 ms |
| Sampled RSS median | 27,820 KiB | 468 KiB |

RSS was sampled every 5 ms; a short-lived peak can be missed. This does not measure an agent turn, model latency, task quality, terminal startup or end-to-end productivity. The prior binary was about 342 KiB and dynamically linked to system libc/libgcc; it was not a universal static binary.

Source report: [`tests/benchmarks/REPORT.md`](https://github.com/aliasfoxkde/caffeine-cli/blob/main/tests/benchmarks/REPORT.md). Keep future measurements separate if the runtime changes materially.

## Performance goals

Target at least 10x faster local dispatch/routing/serialization where a valid Python comparison exists, lower idle memory and ready time, and no task-success or reliability regression. “Zero latency” is not a measurable claim. Remote inference and network wait must be reported separately from local overhead.

## Required protocol

- Same task, provider/model, prompt, limits, tools and grader.
- Pair and alternate Python/Rust runs; record cold/warm state and machine identity.
- Report p50/p95, ready time, tool round-trip, peak RSS, binary size and dynamic libraries.
- Report tokens, requests, tool calls, task score, error/retry rate and cancellations.
- Use a local HTTP stub first to attribute orchestration cost, then separately test the same live backend.
- Keep single-user latency separate from concurrent throughput.

Do not change prompt wording in the first parity pass. Evaluate prompt compression later, one rule at a time, with task quality and transcript review.
