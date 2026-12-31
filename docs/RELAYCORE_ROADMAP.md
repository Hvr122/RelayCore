# RelayCore engineering roadmap

Build a system that moves large files to approved destinations, verifies delivery, starts processing and tracks every result. The hardest question comes after a failure. What can we safely do next?

Phase 1, Milestone 01 is in progress. Gather requirements for all three applications. Build MediaRelay first in a Python modular monolith, then use ScanRelay and FinRelay to test whether the design is reusable.

## Why this order?

- **MediaRelay first** Generate a manifest and three tiny files locally. A simulated encoder lets us test missing files, retries and partner delivery without codecs, cloud storage or a GPU. Later vary file size and concurrent transfers separately.
- **ScanRelay second** Generate small image records before testing local DICOM endpoints. An unknown final count introduces timing, late arrivals and a result that must return to its source.
- **FinRelay third** Synthetic CSV files are cheap to generate. The challenge is aligning independent senders, business dates, corrections and audit records. Use these rules to test plugin boundaries.

## Five phases

- **01–04 — MediaRelay prototype** Group files, handle duplicates and check the studio manifest.
- **05–08 — Reliable delivery** Claim work safely, verify transfers and track each partner’s outputs.
- **09–12 — Recovery under load** Survive crashes, compare schedulers and review MediaRelay.
- **13–16 — Reusable platform** Add ScanRelay, extract RelayCore, expose its API and plug in FinRelay.
- **17–18 — Operational readiness** Exercise upgrades and recovery, then demonstrate the system to a peer.

## How we’ll work

For each milestone, write one success case and one failure case. Draw the high-level design (HLD) and a sequence diagram. Sketch the low-level design (LLD), implement the smallest working change, run tests and review the evidence.

The first implementation will use Python 3.12, a project-local virtual environment and pytest 8.4.2. Start with the standard library and in-memory storage. Keep the acceptance scenarios language-independent so another implementation can reproduce the same behavior.

## 01 — Requirements and event traces

Use the [Milestone 01 walkthrough](MILESTONE_01.md) to trace a studio package, a CT study and a reconciliation batch. Identify who supplies the inputs, authorizes recipients and confirms delivery.

- **Backend engineering** Define accepted, delivered and processed as separate events. Write a failure case for each promise the service makes.
- **High-level design** Draw the system boundary, identify who owns each record and decide which facts only the synthetic generator can know.
- **Low-level design** Define file, collection, dispatch, job and result identities. Sketch legal state transitions and the rule that a job needs a verified delivery.

**Exit demo** Explain a lost studio receipt, both CT timer orders at 30 seconds and a late bank file. Identify the evidence needed to release each collection.

## 02 — One complete workflow

Create a reproducible project setup, automated tests and continuous integration. Simulate BlueFrame Studios, an encoder and one partner in memory. A, B and C represent video, audio and subtitles.

- **Backend engineering** Learn request validation, structured event logs, error handling and the difference between focused unit tests and a full workflow test.
- **High-level design** Draw a modular monolith. Give intake, routing, delivery and processing clear responsibilities. Trace the calls between them.
- **Low-level design** Inject the clock and fake receiver. Use a map for stored files, a fixed list for the batch and sets to compare expected and confirmed IDs.

**Exit demo** Send A, B and C, then signal batch-end. See one input dispatch, one encoding job and one output delivered to an approved partner. Repeat the signal. Report A, B, B in a separate test and verify zero jobs.

## 03 — Identity, isolation and duplicate intake

Receive synthetic files from two studios that reuse a project label. Group each studio’s files by project while retaining the order of arrivals.

- **Backend engineering** Validate identifiers and track total arrivals, unique instances and eligible files. Distinguish a safe replay from conflicting content.
- **High-level design** Define the tenant boundary. Decide where the sender’s identity comes from and how to isolate each organization’s data and configuration.
- **Low-level design** Design composite keys for source and collection. Index files by file ID within the project. Compare a content fingerprint on ID collisions.

**Exit demo** Replay B, A, B at both sites. Each has two unique files and three arrivals. Change the bytes of the repeated B and show a conflict without overwriting the original.

## 04 — Readiness and late arrivals

Replace batch-end with a studio manifest of required files and checksums. A deadline triggers an alert for a missing file. Only verified inputs satisfy the manifest.

- **Backend engineering** Validate content against expected IDs and checksums. Handle a manifest that arrives after the files and report missing inputs.
- **High-level design** Compare a quiet period with an explicit list of required files. Decide whether late data opens a new version or requires review.
- **Low-level design** Use the Strategy pattern for readiness rules. Pass in a clock, record a revision and return a decision with a reason and next check time.

**Exit demo** Omit subtitles, replay audio and advance past the deadline. Verify a hold and alert. Supply valid subtitles and release once. Preserve the frozen revision if a corrected video arrives.

## 05 — Persistence and worker ownership

Replace volatile state with a local relational store. Persist accepted work, input references and claims. Run two workers against one dispatch.

- **Backend engineering** Practice schemas, indexes, unique constraints, transactions and conditional updates. Keep network calls outside database transactions.
- **High-level design** Identify what must survive a restart. Compare local storage with a shared database and define when an abandoned claim can be recovered.
- **Low-level design** Use a repository contract. Check the current revision when claiming, freeze the file list and issue a claim token that expires. Reject stale writes.

**Exit demo** Race two workers and observe one winner. Kill it, reclaim the work and reject its late update. Insert a new arrival between evaluation and claim to invalidate an old decision.

## 06 — Policy-based routing

Select destinations using source permissions, data type and task. Support one route, multiple routes and a hold with an explicit reason.

- **Backend engineering** Validate configuration, enforce authorization before sending and record the policy version used for each routing decision.
- **High-level design** Plan fan-out to independent destinations. Estimate added outbound traffic and isolate a failed route from successful deliveries.
- **Low-level design** Model a route as a decision with reasons. Give each source, batch version, task and destination combination a stable dispatch identity.

**Exit demo** Add a provider through configuration. Exercise allowed, rejected and multiple routes. Prove a rejected route sends zero bytes and a repeated decision creates no extra dispatch.

## 07 — Transfer and reconciliation

Use generated media files between local endpoints. Record the outcome of each file separately for each destination. Simulate a full local buffer.

- **Backend engineering** Practice streaming I/O, timeouts, integrity checks and receipt reconciliation. Accept new work only while the system can retain it.
- **High-level design** Separate transfer instructions from file bytes. Compare direct streaming with temporary storage when the source may go offline.
- **Low-level design** Build an Adapter for the protocol. Represent confirmed, failed and uncertain outcomes explicitly. Track which destinations can verify earlier receipts.

**Exit demo** Interrupt a 100 MiB synthetic file at 95 MiB. Resume from the receiver’s verified offset where supported and verify the final checksum. Hold an uncertain transfer if safe replay is impossible.

## 08 — Processing jobs and result delivery

Start a job after all expected IDs are confirmed. Track processing and delivery of its output to each authorized distribution partner as separate operations.

- **Backend engineering** Handle duplicate callbacks, out-of-order events and idempotent retries. Associate every result with the original job and tenant.
- **High-level design** Define the boundary between local job records and external execution. Document the evidence each provider offers for detecting a replay.
- **Low-level design** Use independent state machines for transfer, job and result. Check result versions and reject a transition that would overwrite a newer result.

**Exit demo** Fail processing after delivery. Retry it without resending files. Then fail result delivery and retry only that step. Replay an old callback and verify the newer result wins.

## 09 — Durable messaging

Save dispatch intent and a pending event together. Add a publisher and a message broker when workers need to run independently.

- **Backend engineering** Implement the transactional outbox, acknowledgements and consumers that can safely receive an event more than once.
- **High-level design** Draw the database, publisher, broker and worker failure boundaries. Track where pending work lives before and after each handoff.
- **Low-level design** Give each event a stable ID and schema version. Keep per-attempt metadata separate from the logical job key. Record completed work durably.

**Exit demo** Crash before publishing, after publishing and before acknowledgement. Recover every accepted dispatch and count one logical job per key despite repeated deliveries.

## 10 — Recovery and operations

Build bounded retries, a queue for exhausted work, controlled operator replay and an alert for stalled transfers. Write a recovery runbook.

- **Backend engineering** Classify transient, permanent and uncertain failures. Add exponential backoff with jitter, attempt limits and an audit trail.
- **High-level design** Isolate unhealthy providers. Pause repeated calls, probe recovery and apply backpressure when queued bytes approach the storage budget.
- **Low-level design** Define a retry policy with a next-attempt time. Model failure reasons and a replay command that records the operator, reason and original job.

**Exit demo** Keep one destination offline while another continues. Exhaust retries, restore service and replay once. Reconcile each accepted record to a delivered, pending or failed state.

## 11 — Capacity and fair scheduling

Build a repeatable load generator. Compare two four-worker scheduling policies under identical traffic, bursts and a slow destination.

- **Backend engineering** Measure bytes per second, queue age, wait percentiles, resource use and errors. Distinguish metadata-only simulations from real file transfers.
- **High-level design** Estimate service capacity, required storage and time to drain a backlog. Identify the bottleneck before increasing worker count.
- **Low-level design** Implement interchangeable schedulers. Compare three priority workers plus one normal worker with two priority and two shared workers.

**Exit demo** Run the MediaRelay load ramp and pause one partner. Report waits, throughput and completions by studio and class. Explain any missed targets and show that normal work keeps moving.

## 12 — First architecture review

Onboard another studio with a different manifest, provider and output format. Predict which modules will change.

- **Backend engineering** Practice configuration validation, compatible output formats, database migrations and restoring accepted work from a backup.
- **High-level design** Use load and recovery evidence to decide which modules should run together. Compare the operating cost of another service with its scaling benefit.
- **Low-level design** Review module dependencies, cohesion and interface size. Identify where a site-specific rule has leaked into shared code.

**Exit demo** Compare predicted and actual changes. Restore a backup, reconcile work and defend one deployment decision in an architecture decision record. This completes the MediaRelay review.

## 13 — ScanRelay and uncertain readiness

Model a hospital sending a synthetic CT study to an approved AI processor. Return the result to the originating hospital. Compare unknown arrival counts with an explicit studio file list.

- **Backend engineering** Group by source, study and series. Deduplicate by instance ID within a study. Track unique arrivals separately from repeated receipts.
- **High-level design** Compare a few very large files with thousands of small ones. Decide when to stage data locally and how to budget temporary space.
- **Low-level design** Map study identifiers to collections and isolate DICOM details in a healthcare adapter. Compare a quiet-period policy with the studio manifest policy.

**Exit demo** Replay both CT timer orders and interrupt a synthetic DICOM transfer after 499 of 500 files. Verify missing IDs and return the result only to the originating hospital. Rerun MediaRelay.

## 14 — Extract the reusable RelayCore engine

Compare the medical and studio workflows. Move only behavior demonstrated in both into the shared engine. Keep their end-to-end tests running.

- **Backend engineering** Define connector capabilities for verification, resumption and safe replay. Fail configuration early when a required guarantee is unavailable.
- **High-level design** Draw input adapters, the routing core, storage and destination adapters. Identify which team or module owns each contract.
- **Low-level design** Apply ports and adapters, dependency inversion and interface segregation. Keep protocol types outside core decisions and inject policies.

**Exit demo** Run one shared contract suite against both integrations. Demonstrate that the core can schedule, recover and track results without branching on the industry name.

## 15 — Public API and tenant access

Expose submission, status and authorized replay through a small versioned API. Use references for large payloads and return a stable transfer ID.

- **Backend engineering** Practice authentication, tenant authorization, input validation, pagination, rate limits and idempotency keys scoped to each caller.
- **High-level design** Separate the public API from background workers. Define where quotas apply, how requests are audited and what a client can safely retry.
- **Low-level design** Separate request objects from domain models. Map errors to stable responses. Bind each request key to its original content fingerprint.

**Exit demo** Repeat identical submissions concurrently and return one transfer ID. Reject a reused key with different content. Verify another tenant cannot read or replay that transfer.

## 16 — FinRelay and plugin contracts

Collect synthetic merchant transactions, gateway payments and bank settlements. A simulated reconciliation service matches transaction IDs and integer amounts in a single currency. Route summaries to accounting and discrepancies to investigation.

- **Backend engineering** Validate sender permissions, schemas, record counts and totals. Distinguish duplicates from corrections and retain an audit trail of inputs and reports.
- **High-level design** Combine independent sources, wait for all mandatory roles and distribute reports by permission. Keep transaction matching in the processor.
- **Low-level design** Group by tenant, merchant and business date. Track revisions and required roles. Register adapters and policies through a documented plugin contract.

**Exit demo** Hold a missing settlement file. Accept it after midnight for the original date. Flag a missing transaction. Replay a duplicate, then process an approved correction as a new version. Preserve both reports.

## 17 — Deployment and resilience

Package a repeatable local deployment. Run multiple workers and introduce a shared store if the chosen deployment requires it.

- **Backend engineering** Practice migrations, graceful shutdown, health checks, metrics, correlated logs and recovery after a restart. Keep secrets outside source control.
- **High-level design** Compare scaling workers with scaling storage. Plan for a rolling upgrade, a failed release and recovery of the accepted-work record.
- **Low-level design** Version message readers and database changes so old and new workers can overlap. Check cancellation and claim renewal at safe boundaries.

**Exit demo** Process mixed traffic during an upgrade. Kill a worker, roll back the release and restore a backup in isolation. Report recovery time and reconcile all accepted work.

## 18 — Capstone and architecture defense

Run MediaRelay, ScanRelay and FinRelay through one engine. Choose connectors, grouping, readiness and delivery policies through configuration. Present a reproducible benchmark and failure timeline.

- **Backend engineering** Publish API examples, operating instructions, test results and a trace from submission to result. Separate measured limits from proposed targets.
- **High-level design** Defend the deployment diagram, capacity calculations and failure boundaries. Explain which component you would scale first and why.
- **Low-level design** Walk through one state machine, one concurrency bug and one plugin extension. Show which test protects each design decision.

**Exit demo** From a fresh checkout, run the same duplicate, interruption and recovery tests across all three applications. Change a supported destination by configuration alone. Document any core changes needed for new plugins.

## Verification

Use generated inputs only. Treat these as proposed experiments. Record measured results separately.

- **MediaRelay** Start with three tiny payloads. Stream 1, 10 and 100 MiB files with one worker, then hold size fixed and try 1, 2 and 4 workers. Record throughput, peak memory, retry bytes and backlog drain time after a partner outage.
- **ScanRelay** Replay 400 images, a 30-second pause and 100 more. Compare early releases and delay after the last image. Track files per second and study isolation.
- **FinRelay** Generate 100, 1,000 and 10,000 rows per source. Measure rows per second, memory and discrepancy accuracy against known missing and duplicate IDs.

### ScanRelay reference targets

The following figures apply to the synthetic healthcare model. Use the same integrity checks and fairness questions across all three applications.

- **Correctness** Reconcile every accepted item to delivered, pending or explicitly failed. Target zero silent losses and zero duplicate logical jobs in replay tests.
- **Worker recovery** Stop a worker mid-transfer. Aim to resume work within 60 seconds. Check that the old worker cannot commit after losing ownership.
- **Routing latency** Target a 95th percentile below 200 ms from readiness to the recorded route. Measure upload, waiting, transfer and processing separately.
- **Load ramp** Try 1, 5, 20, 50 and 100 simulated sites. Run 3,000 studies per hour for one hour, then a separate burst at 6,000 per hour for 10 minutes.
- **Outage drill** Pause outbound traffic for 15 minutes at 270 GB/hour. The backlog reaches 67.5 GB. To clear it in 30 minutes while arrivals continue, plan for 270 + 67.5 / 0.5 = 405 GB/hour outbound before overhead.
- **Fairness** Compare the oldest wait, median, 95th percentile and completion count per site and priority class. Check for normal work that never runs.
- **Availability** Treat 99.95% as a design objective. Define a successful check and an observation window before reporting uptime.

Record hardware, software versions, workload mix, file sizes, concurrency, test duration and raw results. Compare models with real payload runs. If hardware limits the experiment, publish the achieved rate and the bottleneck.

For a design review, bring a system diagram, a state or sequence diagram, an API example, an automated failure test and a short decision record. Explain the alternative you considered and the measurement that would make you reconsider.

[ScanRelay requirements and capacity model](SCANRELAY.md)
