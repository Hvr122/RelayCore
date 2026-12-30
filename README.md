# RelayCore

RelayCore is a proposed routing engine for large files and the jobs that depend on them. It will group incoming files, decide when a batch is ready, select approved destinations, verify delivery and track processing through to the result.

**Current stage — design and planning.** The first experiment uses synthetic inputs in one process. The performance figures in the plan are targets for future experiments.

## The problem

A studio loses its connection at the end of a 100 GB upload. The encoder may have accepted the file before the reply disappeared. How can we tell whether to resume, retry, start encoding or ask for review?

The same question comes up when a hospital sends hundreds of images or a factory collects several camera views of a part. Each workflow has its own definition of readiness. We want to discover how much of the delivery, recovery and scheduling logic they can share.

## Engineering roadmap

The [18-milestone roadmap](docs/RELAYCORE_ROADMAP.md) pairs each implementation step with backend engineering, high-level design, low-level design and a reproducible demonstration.

| Milestones | What we plan to demonstrate |
| --- | --- |
| 01–04 | A single-process workflow, duplicate detection and timing experiments |
| 05–08 | Persistent claims, authorized routing, verified transfers and traceable results |
| 09–12 | Durable work, failure recovery, scheduling and capacity measurements |
| 13–16 | A media workflow, a shared engine, a public API and a manufacturing integration |
| 17–18 | Recovery during upgrades and a repeatable three-industry demonstration |

## First experiment

Send synthetic files A, B and C to a simulated destination. Confirm all three, start one job and return one result. Repeat with receipts A, B and B. The second run must identify C as missing and hold processing.

ScanRelay provides the [first use case and workload model](docs/SCANRELAY.md). The [CT event trace](docs/CT_TRACE.md) explores what happens when a new file arrives exactly as the readiness timer expires. All healthcare examples use synthetic data for non-clinical engineering exercises.

## Shareable documents

- [Project pitch](docs/RelayCore-Project-Pitch.pdf)
- [Five-phase overview and suggested technology stack](docs/RelayCore-Complete-Engineering-Roadmap.pdf)
- [Detailed implementation and learning roadmap](docs/RelayCore-Roadmap.pdf)
