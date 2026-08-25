# How Dogfood Works

The visuals on this page are static SVGs, so they render directly on GitHub on phones and desktop browsers. Each one is generated from a model specific to this skill.

## System architecture

![Detailed system map for Dogfood](../assets/system-map.svg)

### Components

- **1. Target web app:** participates in select critical user journeys.
- **2. User journeys:** participates in exercise the interface as a real user.
- **3. Browser observations:** participates in capture state before and after failures.
- **4. Evidence captures:** participates in reduce each issue to reproducible steps.
- **5. Bug report queue:** participates in grade severity and confidence.

## Actor and data sequence

![Actor and data sequence for Dogfood](../assets/operation-sequence.svg)

### 1. Select critical user journeys

**Primary surface:** `Target web app`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 2. Exercise the interface as a real user

**Primary surface:** `User journeys`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 3. Capture state before and after failures

**Primary surface:** `Browser observations`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 4. Reduce each issue to reproducible steps

**Primary surface:** `Evidence captures`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 5. Grade severity and confidence

**Primary surface:** `Bug report queue`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.
### 6. Deliver an evidence-linked report

**Primary surface:** `Target web app`

Record the concrete input, the operation performed, and the evidence produced at this stage. Continue only when the output is sufficient for the next stage; otherwise preserve the blocker and stop.

## Example output shape

![Illustrative output for Dogfood](../assets/example-output.svg)

The example is a visual contract: a real run may look different, but it should expose comparable state, provenance, and verification information. It is not presented as evidence of a live external action.

## Decision and stop conditions

![Decision guide for Dogfood](../assets/decision-guide.svg)

The workflow stops when the target is ambiguous, the relevant surface is unavailable or unauthorized, or the final artifact cannot be checked. A logged-in session or successful tool call is not by itself proof that the requested outcome is complete.

## Verification checklist

- Confirm every component shown in the system map exists in the target environment.
- Trace the actor sequence using actual tool output or artifact state.
- Compare the result with the example-output information contract.
- Re-read or reopen the final artifact instead of trusting an attempt message.
- Report omitted stages, unsupported capabilities, and remaining human decisions.
