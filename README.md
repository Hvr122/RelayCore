# RelayCore

RelayCore is a proposed routing engine for large files and the jobs that depend on them. It will group incoming files, decide when a batch is ready, select approved destinations, verify delivery and track processing through to the result.

**Phase 1, Milestone 01 — requirements and event traces.** Start with the [guided walkthrough](docs/MILESTONE_01.md). The first implementation will be a Python 3.12 modular monolith using synthetic inputs. The performance figures in the plan are targets for future experiments.

One process keeps the first workflow easy to trace and test. Each module will own its records and expose operations through an explicit interface. At the architecture review, use throughput and failure-recovery measurements to decide whether independent deployment would justify the extra network calls and operational complexity.

## The problem

A hospital sends 400 CT images, pauses for 30 seconds, then sends 100 more. How should the router decide when to start AI processing, handle late images and return the result to the right hospital?

## Three applications, one engine

| Build order | When is the collection ready? | Where does the output go? |
| --- | --- | --- |
| 1. ScanRelay (healthcare) | A hospital sends a study with an unknown final count. A timed policy determines when to release it. | The AI result returns to the originating hospital. |
| 2. MediaRelay (media) | BlueFrame Studios supplies a manifest listing the required video, audio and subtitles. | An encoder returns the output for distribution to approved partners. |
| 3. FinRelay (finance) | Merchant, gateway and bank files for the same merchant and business date pass validation. | A reconciliation service produces reports for authorized accounting, investigation and audit destinations. |

Start with ScanRelay to explore study readiness and reliable delivery in a familiar domain. MediaRelay tests large-file distribution to partners. FinRelay tests whether the engine can combine independent sources.

## Engineering roadmap

The [18-milestone roadmap](docs/RELAYCORE_ROADMAP.md) pairs each implementation step with backend engineering, high-level design, low-level design and a reproducible demonstration.

| Milestones | What we plan to demonstrate |
| --- | --- |
| 01–04 | A ScanRelay prototype, duplicate detection and timed readiness |
| 05–08 | Persistent claims, authorized routing, verified transfers and traceable results |
| 09–12 | Durable work, failure recovery, scheduling and capacity measurements |
| 13–16 | MediaRelay, shared engine extraction, a public API and a FinRelay plugin |
| 17–18 | Recovery during upgrades and a repeatable three-industry demonstration |

## First experiment

**Workflow A — round-trip processing.** Hospital A sends synthetic images A, B and C. A simulated batch-end event triggers routing to an approved AI provider. Verify delivery, start one job and return one traceable result to Hospital A. Repeat with receipts A, B and B. The second run must identify C as missing and hold processing.

ScanRelay provides a [healthcare requirements and workload model](docs/SCANRELAY.md). The [CT event trace](docs/CT_TRACE.md) explores what happens when a new file arrives exactly as the readiness timer expires. All healthcare examples use synthetic data for non-clinical engineering exercises.

## Shareable documents

Use the [current roadmap PDF](docs/RelayCore-Roadmap.pdf) for the three applications and milestone tests. The following earlier proposals predate the choice of finance as the third industry.

- [Project pitch](docs/RelayCore-Project-Pitch.pdf)
- [Five-phase overview and suggested technology stack](docs/RelayCore-Complete-Engineering-Roadmap.pdf)
