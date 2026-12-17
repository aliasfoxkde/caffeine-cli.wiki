# Benchmarks

## Verified measurement

The Rust/Python timing comparison is `pipe --check`, a no-model process-start health check. Eleven interleaved runs from `/var/tmp` produced identical stdout, stderr and exit status:

| Measure | Python reference | Rust release prototype |
|---|---:|---:|
| Median wall time | 124.170 ms | 1.493 ms |
| p95 wall time | 136.927 ms | 1.974 ms |
| Sampled RSS median | 27,920 KiB | 472 KiB |

The Rust smoke path was 83× faster at median startup and used 59× less sampled RSS. RSS was sampled every 5 ms; a short-lived peak can be missed. This does not measure an agent turn, model latency, task quality, terminal startup or end-to-end productivity. The binary is about 407 KiB and dynamically links to system libc/libgcc; it is not a universal static binary.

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
