# RelayCore engineering roadmap

Build a system that moves large files to approved destinations, verifies delivery, starts processing and tracks every result. The hardest question comes after a failure. What can we safely do next?

ScanRelay’s requirements and CT event traces are drafted. Review them in milestone 01, then build the first executable demo in 02. Milestones 01–12 follow the ScanRelay plan. Milestones 13–18 are a proposed extension for the generic platform.

## Five phases

- **01–04 — A working prototype** Group files, handle duplicates and explain when a batch is ready.
- **05–08 — Reliable delivery** Claim work safely, authorize routes, verify delivery and return results.
- **09–12 — Recovery under load** Survive crashes, compare schedulers and defend the initial architecture.
- **13–16 — Reusable platform** Add media, extract the engine, expose its API and test a factory plugin.
- **17–18 — Operational readiness** Exercise upgrades and recovery, then demonstrate the system to a peer.

## How we’ll work

For each milestone, write one success case and one failure case. Draw the high-level design (HLD) and a sequence diagram. Sketch the low-level design (LLD), implement the smallest working change, run tests and review the evidence together. Switch designer and reviewer roles regularly.

The roadmap is language-independent. If we choose Java and Spring Boot, we can start with plain domain objects and tests, add transactional storage in 05 and expose the public API in 15. The ScanRelay reference plan describes the existing Python prototype plan.

## 01 — Requirements and event traces

Map a sender, router, destination and result recipient. Draw the successful transfer and a lost reply. Walk through the 400-image pause before writing code.

- **Backend engineering** Define accepted, delivered and processed as separate events. Write a failure case for each promise the service makes.
- **High-level design** Draw the system boundary, identify who owns each record and decide which facts only the synthetic generator can know.
- **Low-level design** Define file, collection, dispatch, job and result identities. Sketch legal state transitions and the rule that a job needs a verified delivery.

**Exit demo** Replay both orders at the 30-second boundary. Explain why a quiet interval cannot prove the final count. Compare your trace with docs/CT_TRACE.md.

## 02 — One complete workflow

Create a reproducible project setup, automated tests and continuous integration. Run a simulated sender, in-memory store, controllable clock and fake worker in one process.

- **Backend engineering** Learn request validation, structured event logs, error handling and the difference between focused unit tests and a full workflow test.
- **High-level design** Draw a modular monolith. Give intake, routing, delivery and processing clear responsibilities. Trace the calls between them.
- **Low-level design** Inject the clock and fake receiver. Use a map for stored files, a fixed list for the batch and sets to compare expected and confirmed IDs.

**Exit demo** Send A, B and C, then signal batch-end. See one transfer, one job and one result at the source. Repeat the signal. Report A, B, B in a separate test and verify zero jobs.

## 03 — Identity, isolation and duplicate intake

Receive synthetic files from two sites that reuse a study label. Group each site’s files by study and series while retaining the order of arrivals.

- **Backend engineering** Validate identifiers and track total arrivals, unique instances and eligible files. Distinguish a safe replay from conflicting content.
- **High-level design** Define the tenant boundary. Decide where the sender’s identity comes from and how to isolate each organization’s data and configuration.
- **Low-level design** Design composite keys for source and collection. Index files by instance ID within the study. Compare a content fingerprint on ID collisions.

**Exit demo** Replay B, A, B at both sites. Each has two unique files and three arrivals. Change the bytes of the repeated B and show a conflict without overwriting the original.

## 04 — Readiness and late arrivals

Replace the temporary batch-end shortcut with configurable timing rules. Record why a collection is waiting. Keep the final count inside the test harness.

- **Backend engineering** Schedule rechecks, ignore obsolete deadlines and distinguish new-file activity from all arrivals. Measure premature starts and waiting time.
- **High-level design** Compare a quiet period with an explicit list of required files. Decide whether late data opens a new version or requires review.
- **Low-level design** Use the Strategy pattern for readiness rules. Pass in a clock, record a revision and return a decision with a reason and next check time.

**Exit demo** Test just before, at and after 30 seconds. Run both event orders and a duplicate that resets only one clock. Hold empty or ineligible batches and those missing required history.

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

Use generated DICOM files between local endpoints. Record the outcome of each file separately for each destination. Simulate a full local buffer.

- **Backend engineering** Practice streaming I/O, timeouts, integrity checks and receipt reconciliation. Accept new work only while the system can retain it.
- **High-level design** Separate transfer instructions from file bytes. Compare direct streaming with temporary storage when the source may go offline.
- **Low-level design** Build an Adapter for the protocol. Represent confirmed, failed and uncertain outcomes explicitly. Track which destinations can verify earlier receipts.

**Exit demo** Interrupt a transfer after 499 of 500 files. Confirm what arrived and resume missing work. Lose an acknowledgement and hold the case for review if safe replay is impossible.

## 08 — Processing jobs and result delivery

Start a job after all expected IDs are confirmed. Track processing and delivery of its output to the originating site as separate operations.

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

**Exit demo** Run the load and outage drills on the last page. Report waits and completions by site and class. Explain any missed targets and demonstrate that normal work keeps moving.

## 12 — First architecture review

Onboard another simulated site with a longer wait, a different provider and a different output format. Predict which modules will change.

- **Backend engineering** Practice configuration validation, compatible output formats, database migrations and restoring accepted work from a backup.
- **High-level design** Use load and recovery evidence to decide which modules should run together. Compare the operating cost of another service with its scaling benefit.
- **Low-level design** Review module dependencies, cohesion and interface size. Identify where a site-specific rule has leaked into shared code.

**Exit demo** Compare predicted and actual changes. Restore a backup, reconcile work and defend one deployment decision in an architecture decision record. This completes the ScanRelay review.

## 13 — Second industry experiment

Model a studio sending a video, soundtrack and subtitles to an encoder. Use generated files and a manifest listing required items and checksums.

- **Backend engineering** Handle partial uploads, resumable offsets where supported, checksum mismatches and bounded memory use during large transfers.
- **High-level design** Compare a few very large files with thousands of small ones. Decide when to stage data locally and how to budget temporary space.
- **Low-level design** Implement a manifest readiness policy and a media connector. Map project IDs to collections. Keep media-specific fields in the adapter.

**Exit demo** Upload out of order, omit subtitles and interrupt the video. Hold encoding until the package verifies. Measure bytes resent and peak memory after resumption.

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

## 16 — Plugin contracts and a third industry

Add a factory inspection workflow that requires front, side and top views of the same part. Document how another developer can add a connector.

- **Backend engineering** Validate plugin configuration, versioned event formats and compatibility with older saved records. Provide a test harness for integrations.
- **High-level design** Decide which changes belong in configuration, which require a new adapter and which warrant a new core capability.
- **Low-level design** Use a registry to select adapters and policies. Define required and optional capabilities and run common tests on every implementation.

**Exit demo** Have a teammate add the factory integration using the guide. Reject mismatched part IDs and duplicate angles. Review core changes and rerun the two earlier workflows.

## 17 — Deployment and resilience

Package a repeatable local deployment. Run multiple workers and introduce a shared store if the chosen deployment requires it.

- **Backend engineering** Practice migrations, graceful shutdown, health checks, metrics, correlated logs and recovery after a restart. Keep secrets outside source control.
- **High-level design** Compare scaling workers with scaling storage. Plan for a rolling upgrade, a failed release and recovery of the accepted-work record.
- **Low-level design** Version message readers and database changes so old and new workers can overlap. Check cancellation and claim renewal at safe boundaries.

**Exit demo** Process mixed traffic during an upgrade. Kill a worker, roll back the release and restore a backup in isolation. Report recovery time and reconcile all accepted work.

## 18 — Capstone and architecture defense

Demonstrate three industries using one engine. Present a reproducible benchmark, failure timeline and design review that another engineer can repeat.

- **Backend engineering** Publish API examples, operating instructions, test results and a trace from submission to result. Separate measured limits from proposed targets.
- **High-level design** Defend the deployment diagram, capacity calculations and failure boundaries. Explain which component you would scale first and why.
- **Low-level design** Walk through one state machine, one concurrency bug and one plugin extension. Show which test protects each design decision.

**Exit demo** Start from a fresh checkout. Have a teammate run a duplicate request, an interrupted transfer and an outage. Show every outcome and identify the next bottleneck from evidence.

## Verification

Use synthetic data throughout. These design targets come from the ScanRelay workload. Establish separate baselines for media and manufacturing using their own file sizes and arrival patterns.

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
