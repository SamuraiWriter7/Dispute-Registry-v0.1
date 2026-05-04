# Relationship to Signed Impact Attestation

## Overview

This document explains how **Dispute Registry v0.1** relates to **Signed Impact Attestation v0.2**.

These two specifications are designed to work together, but they serve different purposes.

- **Signed Impact Attestation v0.2** defines a responsible, existence-bound signed claim about an impact evaluation.
- **Dispute Registry v0.1** defines how that claim remains governable over time through dispute, supersession, revocation, reaffirmation, dismissal, resolution, and escalation.

In short:

> **Signed Impact Attestation defines the accountable claim.  
> Dispute Registry defines the governable afterlife of that claim.**

---

## Why they are separate

A signed accountability artifact and its later governance history are not the same thing.

If all governance events were embedded directly into the attestation itself, the artifact would become:

- harder to validate,
- harder to reuse,
- harder to preserve as an original signed object,
- and harder to govern across multiple institutions or systems.

For this reason, the two layers are intentionally separated.

### Signed Impact Attestation is about:
- who takes responsibility,
- what is being attested,
- whether the issuer exists,
- whether the issuer was valid,
- whether the claim can be treated as accountable.

### Dispute Registry is about:
- whether the claim is challenged,
- whether it has been replaced,
- whether reliance should be withdrawn,
- whether confidence has been restored,
- whether a governance process has formally resolved the matter.

This separation keeps each layer minimal and clear.

---

## Conceptual relationship

A typical flow looks like this:

1. an **Impact Score Profile** is created,
2. a responsible issuer produces a **Signed Impact Attestation**,
3. the issuer is bound to an **Existence Proof**,
4. downstream systems consume the attestation,
5. later, a governance action is recorded in the **Dispute Registry**.

This means the relationship can be described as:

- **Impact Score Profile**  
  what is being evaluated

- **Signed Impact Attestation**  
  who takes responsibility for that evaluation

- **Dispute Registry**  
  how that responsibility-bearing claim evolves under institutional governance

---

## Layer model

### Layer 1: Evaluation
This is the contribution or impact layer.

Typical artifact:
- `Impact Score Profile`

Question answered:
- How much contribution is being claimed?

### Layer 2: Accountability
This is the responsibility layer.

Typical artifact:
- `Signed Impact Attestation v0.2`

Questions answered:
- Who issued the claim?
- Is the issuer existence-bound?
- Was the issuer valid at issuance time?
- Can this claim be treated as accountable?

### Layer 3: Governance
This is the lifecycle layer.

Typical artifact:
- `Dispute Registry v0.1`

Questions answered:
- Is the claim being challenged?
- Has it been revoked?
- Has it been superseded?
- Has it been reaffirmed?
- Has the dispute been resolved?

---

## What Signed Impact Attestation does

Signed Impact Attestation v0.2 is designed to make an impact evaluation socially usable.

It binds:

- a target evaluation artifact,
- a responsible issuer,
- an existence proof,
- a validity window,
- optional authority scope,
- and a signature.

This makes the claim accountable.

Its core philosophical move is:

> **not universal truth, but existence-backed accountable assertion**

That phrase matters.

An attestation is not supposed to freeze reality forever.  
It is supposed to record that a real and valid issuer stood behind a claim at a given point in time.

That is a strong foundation, but it is still not the end of governance.

---

## What Dispute Registry adds

Dispute Registry v0.1 begins where attestation alone stops.

Once an accountable claim exists, institutions and downstream systems still need a way to handle:

- disagreement,
- correction,
- replacement,
- withdrawal,
- confirmation,
- escalation,
- and formal resolution.

Dispute Registry provides a portable and append-only way to record those lifecycle actions.

It does **not** erase the original attestation.  
It records what happened **after** the attestation entered the world.

This is why Dispute Registry is best understood as:

> **the governance memory of accountability artifacts**

---

## Why Signed Impact Attestation is not enough by itself

Even a valid, existence-bound, well-signed artifact can later become problematic.

For example:

- new evidence may appear,
- a reviewer may have exceeded their authority scope,
- a stronger or corrected attestation may replace the original,
- the issuer may later withdraw support,
- an appeals panel may formally challenge the artifact,
- a governance body may revoke downstream reliance.

Without a dispute or lifecycle layer, systems are forced into one of two bad options:

- pretend the original attestation is eternally sufficient, or
- mutate the original artifact itself.

Dispute Registry avoids both problems.

---

## Why Dispute Registry does not replace Signed Impact Attestation

Dispute Registry is not a substitute for accountability.

It does not tell us:

- who originally took responsibility,
- whether the original issuer was valid,
- whether the original issuer existed,
- whether the original claim was cryptographically bound.

That is why Dispute Registry should not be used as a replacement for Signed Impact Attestation.

Instead:

- **Signed Impact Attestation gives the claim accountable form**
- **Dispute Registry gives the claim governable continuity**

They are complementary, not interchangeable.

---

## Direct linkage model

In practical terms, a Dispute Registry entry will often point to a Signed Impact Attestation through:

- `target.target_type = "signed-impact-attestation"`
- `target.target_id = <attestation_id>`
- optional `target.target_hash`
- optional `target.target_uri`

This means the registry entry does not duplicate the attestation.

It references it.

That is important because:

- the attestation remains stable as a signed object,
- the dispute history remains append-only,
- multiple dispute entries may refer to the same target,
- multiple institutions may create different governance entries over time.

---

## Example relationship

A simple example:

### Step 1
An issuer creates an Impact Score Profile.

### Step 2
The issuer publishes a Signed Impact Attestation v0.2 stating that the impact evaluation is approved.

### Step 3
Downstream systems initially treat the attestation as actionable.

### Step 4
A governance authority later finds that the evidence chain is incomplete.

### Step 5
A Dispute Registry entry is created with:

- `action_type = "dispute"`
- target = the original signed impact attestation
- actor = the reviewing or appeals authority

### Step 6
Downstream systems now treat the attestation as contested.

### Step 7
Later, one of several things may happen:

- the dispute is dismissed,
- the original attestation is reaffirmed,
- the original attestation is revoked,
- the original attestation is superseded by a new one,
- the matter is escalated,
- the dispute is formally resolved.

This is the exact governance space that Dispute Registry is meant to hold.

---

## Relationship in one sentence

The relationship can be summarized like this:

> **Signed Impact Attestation says, “a valid issuer stood behind this claim.”  
> Dispute Registry says, “here is what happened to that claim afterward.”**

---

## Institutional meaning

Together, the two specifications create a stronger accountability model.

### Without Signed Impact Attestation
A dispute system may record challenges, but it lacks a strong accountable object to challenge.

### Without Dispute Registry
An attestation may be strong at issuance time, but it lacks a structured institutional afterlife.

### With both together
The system gains:

- accountable issuance,
- existence-bound responsibility,
- traceable challenge,
- structured correction,
- auditable governance history.

This is much closer to a real institutional model.

---

## Downstream implications

The combination of Signed Impact Attestation and Dispute Registry is especially useful for systems such as:

- **Trust OS**
- **Royalty OS**
- **Gratitude OS**
- **Communication Royalty OS**
- **CTR-ID-linked trace systems**
- **multi-actor AI governance systems**

Why?

Because downstream systems do not only need to know that a claim exists.  
They need to know whether that claim is:

- actionable,
- contested,
- revoked,
- replaced,
- reaffirmed,
- or resolved.

Signed Impact Attestation provides the accountable base state.  
Dispute Registry provides the governance updates.

---

## Governance philosophy

The deeper philosophical relationship is this:

### Signed Impact Attestation
Responsibility must be attached to a claim.

### Dispute Registry
Responsibility must remain open to accountable challenge.

This means the pair together reject two extremes:

- **pure relativism**  
  where no responsible claim is stabilized at all

- **frozen absolutism**  
  where one signed claim becomes untouchable forever

Instead, they support a middle structure:

> **responsible assertion, followed by governable contestability**

That is a much healthier model for AI-civilization infrastructures.

---

## Practical implementation guidance

If you are implementing both specifications together, a good baseline pattern is:

1. issue and validate the Signed Impact Attestation,
2. consume it as an accountable object,
3. watch for dispute registry entries targeting that attestation,
4. derive downstream status from both:
   - attestation validity
   - dispute lifecycle state

In practical governance logic, downstream systems will often need both:

- the latest valid attestation state,
- the latest relevant dispute or governance state.

This means implementation should treat the two repositories as separate specifications, but connected layers.

---

## Recommended interpretation rule

A simple working interpretation rule is:

- **If a valid Signed Impact Attestation exists and no active dispute or revocation entry is present, the artifact may be treated as actionable according to local policy.**
- **If an active dispute entry exists, the artifact should be treated as contested until resolved according to local policy.**
- **If a recognized revoke entry exists, the artifact should generally be treated as non-actionable.**
- **If a recognized supersede entry exists, downstream systems should generally prefer the replacement artifact.**
- **If a reaffirm entry exists after review, downstream systems may restore confidence according to policy.**

This rule is intentionally policy-aware, not universal.

---

## Final summary

Signed Impact Attestation v0.2 and Dispute Registry v0.1 are designed to operate as two distinct but complementary layers.

- **Signed Impact Attestation** creates a responsible, existence-bound claim.
- **Dispute Registry** records the governance history of that claim.
- The first stabilizes responsibility.
- The second preserves contestability.
- Together, they form a more realistic accountability structure for AI-civilization systems.

In short:

> **Signed Impact Attestation is the accountable claim.  
> Dispute Registry is the governed afterlife of that claim.**
