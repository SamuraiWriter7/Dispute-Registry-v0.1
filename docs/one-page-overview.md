# Dispute Registry v0.1 — One-Page Overview

## One-line definition

> **Dispute Registry v0.1 is a minimal, append-only, portable, and auditable registry format for recording disputes, supersessions, revocations, reaffirmations, and related lifecycle actions against accountability artifacts.**

---

## What problem this spec solves

A signed or validated accountability artifact is not enough by itself.

Even when an artifact is cryptographically valid, real systems still need a way to answer questions such as:

- What if the artifact is disputed?
- What if it is later replaced by a better one?
- What if downstream reliance should be withdrawn?
- What if a challenge is dismissed?
- What if confidence is restored after review?

Dispute Registry v0.1 exists to record those lifecycle events in a structured and auditable way.

It does not replace the original artifact.  
It records what happens **after** that artifact enters the world.

---

## Core idea

Dispute Registry treats accountability artifacts as **governed objects**, not frozen truths.

That means an artifact may become:

- challenged,
- reviewed,
- superseded,
- revoked,
- reaffirmed,
- dismissed,
- resolved,
- or escalated.

Instead of mutating the target artifact itself, this specification records those actions in a **separate append-only governance layer**.

In short:

> **If accountability creates a responsible claim, Dispute Registry keeps that claim governable over time.**

---

## Typical target artifacts

Dispute Registry v0.1 can be used against artifacts such as:

- Signed Impact Attestation
- Impact Score Profile
- Existence Proof
- Verification Summary
- another Dispute Registry entry
- other accountability-related records

This makes the format reusable across multiple governance systems.

---

## Main actions

### `dispute`
Records a challenge to the validity, sufficiency, legitimacy, authority, or downstream use of a target artifact.

### `supersede`
Records that the target artifact is replaced by a newer or more authoritative artifact.

### `revoke`
Records that the target artifact should no longer be relied upon for its intended downstream use.

### `reaffirm`
Records that the target artifact remains supported after review or challenge.

### `dismiss`
Records that a dispute or challenge has been dismissed.

### `resolve`
Records the formal resolution of a dispute, challenge, or review process.

### `escalate`
Records that the matter has been moved to a higher or broader governance layer.

---

## Minimal document model

A Dispute Registry entry typically contains:

- `version`
- `registry_entry_id`
- `recorded_at`
- `target`
- `actor`
- `action`
- `status`
- `signature`
- `integrity`

This keeps the registry entry small, but still sufficient for traceable governance.

---

## Relationship to Signed Impact Attestation

Dispute Registry v0.1 works especially well with **Signed Impact Attestation v0.2**.

Their relationship is simple:

- **Signed Impact Attestation** defines the accountable claim
- **Dispute Registry** defines the governable afterlife of that claim

A normal flow looks like this:

1. an Impact Score Profile is created,
2. a Signed Impact Attestation is issued,
3. downstream systems consume it,
4. later, a governance authority records a dispute or lifecycle action in the Dispute Registry.

So:

- Signed Impact Attestation stabilizes responsibility
- Dispute Registry preserves contestability

That pair is much closer to a real institutional model than either layer alone.

---

## Example scenario

A simple example:

1. an issuer publishes a Signed Impact Attestation approving an impact evaluation,
2. downstream systems initially treat the attestation as actionable,
3. later, a governance authority finds an evidence-linkage problem,
4. a Dispute Registry entry is created with `action_type = "dispute"`,
5. downstream systems now treat the attestation as contested,
6. after review, the target may be:
   - reaffirmed,
   - revoked,
   - superseded,
   - dismissed,
   - or formally resolved.

This is the exact governance space that Dispute Registry is designed to hold.

---

## Why append-only matters

This spec is designed around an **append-only model**.

That matters because it preserves:

- auditability,
- dispute lineage,
- institutional memory,
- governance traceability.

Rather than rewriting the past, the registry adds new entries over time.

This makes it possible to inspect not only the final result, but also the path by which that result was reached.

---

## Downstream meaning

Dispute Registry is especially useful for systems such as:

- Trust OS
- Royalty OS
- Gratitude OS
- Communication Royalty OS
- Existence Proof-linked governance systems
- CTR-ID-linked trace infrastructures

These systems do not only need to know that a claim exists.  
They need to know whether that claim is:

- actionable,
- contested,
- revoked,
- replaced,
- reaffirmed,
- or resolved.

Dispute Registry provides that governance memory.

---

## What this spec is not

Dispute Registry is **not**:

- a universal truth engine,
- a court of law by itself,
- a replacement for cryptographic attestation,
- a replacement for existence proof,
- a substitute for policy or governance interpretation.

It is a portable governance record.

Its role is to make accountability artifacts manageable over time.

---

## Why it matters for AI-civilization infrastructures

In AI-civilization systems, claims increasingly need to be:

- machine-readable,
- auditable,
- responsibility-bearing,
- and governable across multiple actors.

A signed claim alone is not enough.  
A claim must also remain open to structured challenge, correction, and reaffirmation.

That is where Dispute Registry fits.

It gives responsible claims an institutional afterlife.

---

## Final summary

Dispute Registry v0.1 is a small but foundational governance primitive.

It allows accountability artifacts to remain:

- traceable,
- contestable,
- auditable,
- and governable over time.

In one sentence:

> **Signed artifacts make responsibility visible. Dispute Registry makes responsibility governable.**
