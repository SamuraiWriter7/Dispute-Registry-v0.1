# Simulation: From a Signed Impact Attestation Dispute to a Royalty Decision Change

## Overview

This document simulates a full accountability lifecycle:

> **one Signed Impact Attestation is disputed, the dispute is recorded through Dispute Registry, and the final Royalty decision changes as a result.**

The purpose of this simulation is to show, in practical terms, how the following layers work together:

- Impact Score Profile
- Signed Impact Attestation v0.2
- Dispute Registry v0.1
- Royalty OS / Communication Royalty OS

This is not a legal ruling model.  
It is a governance and value-circulation simulation for accountability-aware systems.

---

## Core idea

A Signed Impact Attestation may be valid at issuance time, yet still become contested later.

When that happens, the system should not mutate the original artifact directly.  
Instead, it should:

1. preserve the original accountability artifact,
2. record the dispute through a separate governance layer,
3. update downstream operational status,
4. and adjust Royalty eligibility or allocation accordingly.

In short:

> **responsibility is issued through attestation, but allocation is adjusted through governance-aware downstream interpretation.**

---

## Actors in this simulation

### Creator A
The original contributor whose work is included in the evaluated artifact.

### Review Council
The issuer of the Signed Impact Attestation.

### Appeals Panel
The governance authority that raises and records the dispute.

### Royalty Engine
The downstream system that determines whether an artifact is royalty-eligible and how allocation should proceed.

---

## Initial artifacts

At the beginning of the simulation, the following artifacts already exist.

### 1. Impact Score Profile
An impact evaluation states that Creator A contributed significantly to a target output or value-generating process.

### 2. Signed Impact Attestation v0.2
The Review Council issues a signed attestation stating that the Impact Score Profile is approved.

This includes:

- issuer identity,
- existence proof binding,
- credential validity,
- signature,
- integrity metadata.

### 3. Initial downstream interpretation
Because the attestation is:

- approved,
- existence-bound,
- valid,
- not revoked,

downstream systems initially treat it as:

> **actionable**

At this point, Royalty OS is willing to include the evaluated contribution in an allocation process.

---

## Phase 1: Initial approved state

### Situation

An Impact Score Profile claims that Creator A contributed **0.42** of the recognized impact weight for a particular downstream value event.

A Signed Impact Attestation confirms that this evaluation is approved.

### Operational meaning

At this stage:

- the claim is accountable,
- the issuer is valid,
- no active dispute exists,
- the artifact is royalty-eligible.

### Royalty interpretation

The Royalty Engine reads the attestation and marks the contribution as:

- `royalty_status = eligible`
- `allocation_status = active`
- `confidence_status = normal`

This means the contribution is allowed to participate in allocation.

---

## Phase 2: Evidence problem emerges

### New issue

Later, an Appeals Panel reviews the trace chain and finds a problem.

The problem is not necessarily that Creator A contributed nothing.  
The problem is that the evidence linking the approved contribution score to the trace history appears incomplete.

Specifically, the panel suspects one of the following:

- incomplete evidence linkage,
- authority-scope mismatch in the original review,
- insufficient trace coverage,
- or possible over-attribution of impact.

This does not yet prove that the original attestation is false.

But it is enough to justify formal governance review.

### Important point

At this moment, the system should **not** immediately destroy the original attestation.

Instead, it should record that the attestation has entered a contested state.

---

## Phase 3: Dispute Registry entry is created

The Appeals Panel creates a Dispute Registry entry targeting the original Signed Impact Attestation.

### Example meaning of the registry entry

- `action_type = "dispute"`
- target = original Signed Impact Attestation
- actor = Appeals Panel
- reason = insufficient evidence linkage
- status = `under_review`

### Governance meaning

The target artifact is now not simply "approved" in an operational sense.  
It is now:

> **approved, but contested**

This distinction is crucial.

The original attestation still exists.  
Its issuance record remains intact.  
But downstream systems are now informed that the claim is under dispute.

---

## Phase 4: Downstream status changes

Once the Dispute Registry entry is detected, downstream systems re-interpret the target artifact.

### Before dispute

- attestation validity = valid
- dispute status = none
- effective operational state = actionable
- royalty status = eligible

### After dispute

- attestation validity = still valid as originally issued
- dispute status = active
- effective operational state = contested
- royalty status = provisional or suspended

### Royalty impact

At this point, the Royalty Engine should not necessarily erase the claim.  
But it should stop treating it as normally actionable.

A typical downstream rule is:

> **If a valid Signed Impact Attestation exists but an active dispute entry is present, royalty allocation should be suspended or placed in review until the dispute is resolved.**

So the engine updates:

- `royalty_status = under_review`
- `allocation_status = suspended`
- `confidence_status = contested`

This is the first major change.

---

## Phase 5: Review period

During review, several things may happen.

### Possible actions
The governance body may:

- dismiss the dispute,
- reaffirm the original attestation,
- revoke the original attestation,
- supersede the original attestation with a corrected one,
- or resolve the case with a structured outcome.

This simulation follows the branch in which the original attestation is **not completely destroyed**, but is ultimately replaced by a corrected downstream basis.

That makes the scenario more interesting for Royalty OS.

---

## Phase 6: Resolution finds partial over-attribution

After investigation, the Appeals Panel determines that:

- Creator A did contribute meaningfully,
- but the original approved impact score was too high,
- because part of the evidence chain relied on insufficiently linked trace material.

So the conclusion is not:

> "the claim was fake"

Instead, the conclusion is:

> "the original claim was overstated and must be corrected"

This is exactly the kind of institutional nuance that Dispute Registry is good at preserving.

### Formal outcome

A resolution entry is created.

Typical meaning:

- `action_type = "resolve"`
- `resolution_outcome = "target_superseded"` or `target_modified`
- status = `resolved`

At the same time, a corrected Signed Impact Attestation may be issued.

---

## Phase 7: A new attestation supersedes the old one

A new review process is performed.  
This time, the trace linkage is stronger and the reviewed impact score is lower.

### Original score
- Creator A impact weight = **0.42**

### Corrected score
- Creator A impact weight = **0.27**

A new Signed Impact Attestation is issued for the corrected Impact Score Profile.

Then a Dispute Registry entry is added:

- `action_type = "supersede"`
- target = original Signed Impact Attestation
- replacement = corrected Signed Impact Attestation

### Governance meaning

The original artifact is no longer the preferred basis for downstream reliance.

The new artifact becomes the operative one.

---

## Phase 8: Royalty decision changes

Now the Royalty Engine updates its interpretation again.

### Before dispute
- royalty basis = original attestation
- Creator A allocation weight = 0.42
- status = eligible

### During dispute
- royalty basis = suspended
- Creator A allocation weight = temporarily held
- status = under_review

### After supersession
- royalty basis = corrected attestation
- Creator A allocation weight = 0.27
- status = eligible_again, but on corrected terms

This is the key moment.

The Royalty decision has changed **not because the original attestation vanished**, but because governance history altered which artifact is authoritative for downstream allocation.

In other words:

> **Dispute Registry does not calculate the royalty itself.  
> It changes the governance conditions under which the royalty engine selects and trusts its allocation basis.**

---

## Status transition summary

### Stage A: Initial approval
- SIA status: approved
- Dispute status: none
- Operational state: actionable
- Royalty state: eligible

### Stage B: Active dispute
- SIA status: approved
- Dispute status: under_review
- Operational state: contested
- Royalty state: suspended / under_review

### Stage C: Resolution
- SIA status: original remains historically valid as issuance record
- Dispute status: resolved
- Governance outcome: correction required
- Royalty state: pending replacement basis

### Stage D: Supersession
- Original SIA: superseded for downstream use
- New SIA: preferred basis
- Operational state: actionable on corrected basis
- Royalty state: eligible under revised allocation

---

## Why this matters

This simulation shows why attestation alone is not enough.

Without Dispute Registry, the system would be forced into one of two bad models:

### Bad model 1: Frozen attestation
The original attestation remains the basis forever, even after meaningful challenge.

This leads to governance blindness.

### Bad model 2: Silent mutation
The original artifact is quietly rewritten or replaced without a clear dispute trail.

This destroys institutional memory.

Dispute Registry avoids both failures.

It preserves:

- the original claim,
- the fact of challenge,
- the review process,
- the resolution path,
- and the reason the downstream Royalty decision changed.

That is much closer to a real accountability infrastructure.

---

## Minimal artifact chain in this scenario

The simulation can be summarized as the following chain:

### Step 1
`Impact Score Profile A`
- original contribution score = 0.42

### Step 2
`Signed Impact Attestation A`
- approved
- actionable

### Step 3
`Dispute Registry Entry 1`
- action = dispute
- target = Signed Impact Attestation A
- status = under_review

### Step 4
`Dispute Registry Entry 2`
- action = resolve
- outcome = correction required

### Step 5
`Impact Score Profile B`
- corrected contribution score = 0.27

### Step 6
`Signed Impact Attestation B`
- approved corrected attestation

### Step 7
`Dispute Registry Entry 3`
- action = supersede
- target = Signed Impact Attestation A
- replacement = Signed Impact Attestation B

### Step 8
`Royalty Engine`
- stops using A
- uses B
- updates allocation from 0.42 to 0.27

---

## Example downstream policy rule

A simple Royalty-aware interpretation policy could be written like this:

### Rule 1
If a Signed Impact Attestation is valid and no active dispute entry exists, the artifact may be treated as royalty-eligible.

### Rule 2
If an active dispute entry exists against the attestation, royalty allocation should be suspended or marked as under review.

### Rule 3
If a recognized revoke entry exists, the artifact should be treated as non-eligible.

### Rule 4
If a recognized supersede entry exists, the royalty engine should prefer the replacement attestation.

### Rule 5
If a reaffirm entry exists after review, suspended royalty treatment may be restored according to policy.

This is where governance becomes economically meaningful.

---

## Philosophical meaning

The deeper significance of this simulation is simple.

A Signed Impact Attestation says:

> **someone real and valid stood behind this claim**

A Dispute Registry says:

> **and here is what happened when that claim was challenged**

A Royalty Engine then says:

> **and here is how value circulation changes in response**

So the full chain becomes:

> **claim → responsibility → contestability → revised allocation**

That is much stronger than any one layer alone.

---

## Final summary

This simulation demonstrates a realistic governance-aware accountability flow.

- a contribution claim is issued,
- responsibility is attached through Signed Impact Attestation,
- a challenge is recorded through Dispute Registry,
- the claim becomes contested,
- review produces a structured outcome,
- a corrected attestation supersedes the old one,
- and the Royalty decision changes accordingly.

In one sentence:

> **Dispute Registry gives accountable claims a governable afterlife, and that governed afterlife is what allows Royalty decisions to change without destroying traceability.**
