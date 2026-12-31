# Milestone 01 — Requirements and event traces

## Three discovery cases

Start with MediaRelay and use the other two cases to challenge assumptions before designing a shared engine. All identifiers, payloads and results are synthetic.

| Application | Example failure | Question for the customer |
| --- | --- | --- |
| MediaRelay | The studio sends a corrected video after encoding starts. | Which version may each partner publish, and who approves a replacement? |
| ScanRelay | The quiet timer expires just as the next group of CT images arrives. | Should we hold late images for review or create a new processing version? |
| FinRelay | The bank file arrives after midnight for yesterday’s business date. | Which date and time zone govern the deadline, and who can approve a corrected batch? |

For FinRelay, group by tenant, merchant and business date. Check the expected input roles against authorized senders. A second gateway file cannot replace the bank file. Keep missing inputs visible after the deadline. Route only the approved report types to each recipient.

**Workflow C — media distribution**

“Send each ready package to an approved encoder. Start processing once, receive the encoded output and deliver it to our authorized distribution partners. If something goes wrong, tell me what happened.”

Read that sentence as the engineer responsible for a failed transfer. What evidence would you need before telling the customer that the batch was delivered?

## Customer interview

Start with one example. Record the customer's words, ask for a counterexample and turn the answer into an observable acceptance test. Keep assumptions open until the customer confirms them.

| Customer phrase | What to establish | Example to discuss |
| --- | --- | --- |
| “Each batch” | Which identifiers group files and where they are unique | Two senders both use batch 42. |
| “As soon as it is ready” | What the sender can actually tell us and how much delay is acceptable | A source pauses after 400 files and sends another 100. |
| “Start processing once” | What counts as the same job and how to verify a previous attempt | A processor starts work but its reply is lost. |
| “Deliver to our partners” | Which outputs each partner requires and what confirms receipt | The streaming platform confirms delivery while the archive is offline. |

**Worked example from the routing requirement**

Given a source with no approved destination, when its batch becomes ready, the router sends zero files, starts zero jobs and records why it held the batch.

## 1. Define the promises

Use synthetic files A, B and C from BlueFrame Studios (video, audio and subtitles). Start with one encoder and one streaming partner. For the multi-partner case, establish which destinations are required before declaring the project complete. For the first demo, a simulated batch-end event tells us when to evaluate the batch. The [CT experiment](CT_TRACE.md) explores what happens without that signal.

| Promise | Evidence RelayCore needs | Failure case and expected response |
| --- | --- | --- |
| Accepted | The router retained the file and its source identity. The in-memory demo covers one process lifetime. | Storage refuses C. Report the failure and withhold its acceptance acknowledgement. |
| Ready | At least one eligible file and the configured release conditions hold for the current collection revision. | The batch-end event arrives for an empty collection. Record a hold. |
| Authorized | The source is permitted to send this task to this destination. | No route qualifies. Record the reason and send zero files. |
| Delivered | The destination confirms the exact expected file IDs for this dispatch. | Receipts A, B, B leave C unconfirmed. Keep processing on hold. |
| Processed | The worker reports successful completion for this job and supplies a correlated result. | The worker fails after delivery. Keep delivery confirmed and record the job failure separately. |
| Distributed | Each required partner confirms its assigned outputs. | One partner is offline. Keep its delivery pending and preserve the successful job and other receipts. |

## 2. Draw the boundary (HLD)

The source owns the originals. RelayCore owns its intake record, routing decision, frozen file list and progress log. The destination owns the facts about what it accepted and ran. Each distribution partner confirms its own delivery and handles any further distribution to viewers. Only the synthetic generator knows the future arrivals in the CT experiment.

```mermaid
flowchart LR
    S[BlueFrame Studios] -->|Synthetic files| I
    subgraph RelayCore
        I[Intake] --> R[Readiness and routing]
        R --> D[Dispatch and verification]
        D -->|Verified| J[Job and result tracking]
    end
    D -->|Files| P[Approved processor]
    P -->|Receipts| D
    J -->|Start job| P
    P -->|Result| J
    J -->|Encoded output| T[Authorized partner]
    T -->|Receipt| J
```

## 3. Name the records and rules (LLD)

| Record | Synthetic example | What it identifies |
| --- | --- | --- |
| Collection | BlueFrame Studios / project 42 | A group within one source. Another studio can reuse 42. |
| File | BlueFrame Studios / project 42 / C | One member of that collection. Receiving C again is another arrival. |
| Dispatch | D1 | One frozen revision, task and destination. Its manifest is the exact list A, B, C. |
| Job | J1 | One logical processing request for D1. Replaying the same request keeps its identity. |
| Result | R1 | Output of J1, traceable through D1 to BlueFrame Studios and the original project revision. |

Track each stage separately. Transfer can move from pending to sending to confirmed. An uncertain receipt puts verification on hold. A job can move from pending to running to succeeded or failed. A successful job creates pending deliveries for the assigned partners. Track each receipt by partner and output ID.

**Invariant**

Every job must refer to an authorized dispatch whose confirmed ID set equals its frozen expected ID set. Preserve the individual receipts as well, so duplicate arrivals remain visible.

## 4. Trace the success and the missing reply

An event trace is a list of observations in order. At each step ask what the router can prove and what it may do next.

```mermaid
sequenceDiagram
    participant S as BlueFrame Studios
    participant R as RelayCore
    participant P as Approved encoder
    participant T as Distribution partner
    S->>R: A, B, C and simulated batch-end
    R->>R: Check permission and freeze D1 with A, B, C
    R->>P: Transfer D1
    P-->>R: Confirm A and B
    alt C confirmed
        P-->>R: Confirm C
        R->>P: Start J1 for D1
        P-->>R: J1 succeeded with R1
        R->>T: Deliver R1
        T-->>R: Acknowledge R1
    else Reply for C lost
        Note over P: C was stored
        R->>R: Record C as uncertain and hold J1
    end
```

The lost reply looks identical to a failed delivery from the router’s perspective. Later, a destination that can list accepted IDs could resolve the uncertainty. If verification and safe replay are both unavailable, surface the case for review.

## 5. Replay the timer race on paper

Use the [full CT timeline](CT_TRACE.md). At 10:00:10 the router has 400 unique images. Under a trial 30-second quiet period the deadline is 10:00:40. At exactly that time 50 more arrive. Another 50 arrive at 10:00:45. A claim is the moment a worker reserves a specific revision and freezes the file list.

| Event order | Decision | First frozen list if all other checks pass |
| --- | --- | --- |
| Arrival, then timer | The new arrival moves the deadline to 10:01:10. The last arrival moves it again to 10:01:15. | 500 IDs at 10:01:15 |
| Timer, claim, then arrival | The original deadline holds when the claim commits. Record 100 subsequent images as late. | 400 IDs at 10:00:40 |
| Timer, arrival, then claim | Reject the stale claim after the revision changes. Reevaluate at the current deadline. | 500 IDs at 10:01:15 |

The generator can compare the frozen list with the eventual 500. At 10:00:40 a router observing 400 images cannot distinguish a finished study from a paused sender. Keep the quiet period, which arrivals reset it and how to handle late files open for Milestone 04. Compare premature releases with the wait after the final arrival.

## 6. Check your understanding

Try a fresh trace without looking at the diagram. The processor confirms C, A, B in that order. BlueFrame Studios repeats batch-end. The job succeeds, then the distribution partner goes offline before acknowledging the result. Which IDs should appear in the trace? How many jobs should exist? Which operation is still uncertain?

<details>
<summary>Compare your answer</summary>

The IDs match despite arrival order. In the first in-process demo, replaying batch-end for the same dispatch must leave one input dispatch, one job J1 and one result R1. Partner delivery of R1 is unconfirmed. Preserve the job success and investigate result delivery only.

</details>

**Milestone exit**

Explain both timer orders, distinguish acceptance from delivery and processing, and identify the evidence missing after a lost reply. [Milestone 02](RELAYCORE_ROADMAP.md#02--one-complete-workflow) turns the three-file examples into a Python demo and automated tests.
