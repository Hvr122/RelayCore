# Milestone 01 CT readiness trace

This reproduces the requirements and event-trace checkpoint using the [README scenario](SCANRELAY.md#the-first-design-problem). The decisions below are hypotheses for the readiness experiments in Milestone 04.

## Scenario and observable facts

One simulated hospital sends a synthetic CT study. The generator knows that it will send 500 unique eligible instances. The router sees the instances already received and the times of their arrivals. It has no reliable expected count or completion signal in this case. For the base trace, advance a controllable clock from 10:00:00 and evaluate a trial quiet period of 30 seconds since the last new eligible instance. Every instance in this fixture is eligible. History introduces an independent gate in a separate case.

| Time | New instances | Unique instances observed | Last new instance | Trial deadline after arrivals |
| --- | ---: | ---: | --- | --- |
| 10:00:00 | 100 | 100 | 10:00:00 | 10:00:30 |
| 10:00:05 | 200 | 300 | 10:00:05 | 10:00:35 |
| 10:00:10 | 100 | 400 | 10:00:10 | 10:00:40 |
| 10:00:30 | 0 | 400 | 10:00:10 | 10:00:40 |
| 10:00:40 | 50 | 450 | 10:00:40 | 10:01:10 |
| 10:00:45 | 50 | 500 | 10:00:45 | 10:01:15 |
| 10:01:15 | 0 | 500 | 10:00:45 | Deadline reached if the other gates pass |

Define elapsed time with a test clock. The candidate boundary rule is `elapsed >= quiet_period`. An earlier timer may fire after a later arrival has changed the deadline. On expiry, recheck current readiness and the revision or deadline the timer was scheduled for. Keep the generator's final count and completion time in the experiment harness.

## Both orders at 10:00:40

| Order | Observations and expected outcome |
| --- | --- |
| Arrival before timer evaluation | The router records the additional 50 and moves the deadline to 10:01:10. The timer scheduled on the 400-instance state sees newer state and releases nothing. The 10:00:45 arrivals move the deadline to 10:01:15. If all gates pass, a claim then freezes 500 IDs. |
| Timer evaluates and a valid claim commits before arrival | At expiry, the router observes 400 images and 30 quiet seconds. If all other gates pass and a claim commits on that revision, the manifest contains 400 IDs. The two later batches add 100 instances to the study record, leave the claimed manifest intact, and require an explicit late-arrival disposition. |
| Timer evaluates, then arrival commits before claim | Readiness was evaluated on the 400-instance revision. The 50 new instances advance the study revision before the separate claim. A claim on the old revision fails and the current deadline governs the next evaluation. |

Use the same timestamp in the two primary orderings and explicitly order the operations within the test. Define the scheduling policy separately if the eventual event loop gives arrivals or timers precedence. Precedence at an identical timestamp still leaves arrivals after the boundary possible.

```mermaid
sequenceDiagram
    participant T as Readiness timer
    participant U as Intake
    participant S as Study and claim state
    alt Arrival is recorded first at 10:00:40
        U->>S: Add 50 IDs and advance revision and deadline
        T->>S: Recheck the deadline scheduled for 400 IDs
        S-->>T: Still waiting
    else Timer evaluates and claim commits first at 10:00:40
        T->>S: Evaluate readiness on 400 IDs
        T->>S: Claim the current revision and freeze 400 IDs
        U->>S: Record 50 more IDs after the claim
        S-->>U: Apply the configured late-arrival disposition
    end
```

## Additional acceptance traces

| Case | Inputs | Observation to verify |
| --- | --- | --- |
| Just before, exactly at and just after the threshold | Isolated checks at 29,999 ms, 30,000 ms and 30,001 ms since the last eligible arrival, with other gates satisfied | Waiting, ready and ready under the inclusive candidate rule. Use independent scenarios for policy checks that may create a claim. |
| Duplicate changes arrival clock | A at 0 s, B at 10 s, duplicate A at 25 s, check at 40 s with a 30 s threshold | All-arrivals clock waits until 55 s. New-instance clock reaches its deadline at 40 s. The unique set is A and B in both cases. |
| Late C after an earlier claim | C at 45 s in the duplicate scenario after a possible claim on A and B | The original manifest remains A and B. Record C explicitly. Compare creating a new dispatch version with holding for review, and preserve result version ordering. |
| No eligible images or required history missing | Let the quiet period elapse while each gate fails independently | Hold with the corresponding reason even if the timing check passes. |
| Instance accepted and acknowledgment lost | Destination accepts C but the sender loses its reply | Track C as uncertain until a reconciliation or safe replay can establish what the destination accepted. |
| Confirmation includes a duplicate | Expected A, B, C. Confirmed A, B, B. | Report C missing and gate AI creation on complete delivery evidence. |

## Experiment design and open decisions

1. Replay identical synthetic arrival traces with several quiet periods, including periods shorter and longer than 30 seconds. Compare all-arrival and unique-arrival timers, and record configurations that also consider eligibility, prior studies or a trusted signal when a site supplies one.
2. For each study, compare the first successfully frozen manifest with the generator's final eligible set. Count starts with missing eligible IDs and report the share of started studies that began early. Record studies that never started and their hold reasons separately. For complete releases, report the elapsed time from the final eligible arrival to the first complete claim. The timer-first example can begin with 400 IDs. The arrival-first example can claim all 500 at 10:01:15, 30 seconds after the final arrival.
3. Decide what resets the quiet period, which reason appears when several gates fail, and whether site and modality use different thresholds. Tune using both early-start and delay measurements.
4. Compare a new dispatch version against a review hold for arrivals after a claim. A new version needs its own stable job identity and result ordering. A hold needs a review path and a surfacing mechanism. Preserve the original transfer manifest in both cases.
5. Reuse this trace for the persistence and worker-claim milestone. Drive a stale-claim case explicitly and verify that a second worker cannot claim the same dispatch attempt while a valid claim is active.
