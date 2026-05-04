# Legal Status

## Overview

This document clarifies the legal and institutional status of **Dispute Registry v0.1**.

Dispute Registry v0.1 is a **portable governance record format** for accountability artifacts.  
It is designed to record disputes, supersessions, revocations, reaffirmations, dismissals, resolutions, and escalations in a structured and auditable way.

It is **not** a court of law, not a statutory adjudication system by itself, and not a universal truth engine.

Its role is narrower and more practical:

> **to provide a machine-readable and institution-readable record of lifecycle governance actions against accountability artifacts**

---

## What this specification is

Dispute Registry v0.1 is:

- a technical specification,
- a governance record format,
- an accountability lifecycle registry model,
- a portable institutional memory layer,
- a reusable building block for trace-aware systems.

It is intended to support systems such as:

- Signed Impact Attestation,
- Trust OS,
- Royalty OS,
- Gratitude OS,
- Existence Proof-linked systems,
- CTR-ID-linked trace infrastructures,
- and other governance-aware accountability environments.

---

## What this specification is not

Dispute Registry v0.1 is **not**:

- a court judgment,
- a legally binding ruling by itself,
- a substitute for statutory due process,
- a substitute for contractual interpretation,
- a substitute for legal counsel,
- a universal or final source of truth,
- or a guarantee that downstream systems will interpret entries identically.

A registry entry may record that a dispute exists.  
That does **not automatically mean** the target artifact is legally invalid in every jurisdiction or institutional setting.

Likewise, a resolution entry may record that a governance process has concluded.  
That does **not automatically make** the result legally binding outside the governance system that recognizes it.

---

## Intended legal position

The intended legal position of this specification is:

> **Dispute Registry v0.1 is a structured record of governance events, not a sovereign legal authority.**

This distinction matters.

The specification is designed to help systems preserve:

- who asserted an action,
- what action was asserted,
- what artifact was targeted,
- what evidence or policy basis was cited,
- and what status the entry currently has.

This creates a usable record for accountability, review, and downstream operational interpretation.

But the specification itself does not create legal force out of nothing.

Legal force, where applicable, comes from the surrounding framework, such as:

- contracts,
- platform policies,
- organizational governance rules,
- DAO constitutions,
- arbitration clauses,
- institutional procedures,
- or applicable law.

---

## Relationship to law

Dispute Registry v0.1 is designed to be **law-compatible**, but not law-identical.

That means it may be used within systems that later connect to:

- internal organizational governance,
- commercial agreements,
- licensing arrangements,
- arbitration systems,
- platform policy enforcement,
- compliance workflows,
- or jurisdiction-specific legal processes.

However, the registry itself does not determine:

- whether a party has legal standing,
- whether a claim is enforceable in court,
- whether evidence is admissible under local rules,
- whether a revocation is legally effective,
- whether an allocation change is legally mandatory,
- or whether a dispute outcome is enforceable against a non-participating party.

Those questions remain external to the specification.

---

## Relationship to contracts and platform rules

A Dispute Registry entry may become operationally meaningful when a contract, policy, or governance rule says that it should be treated as meaningful.

For example:

- a platform policy may say that an active dispute entry suspends reward distribution,
- a governance charter may say that a revoke entry disables further reliance,
- a royalty agreement may say that a supersede entry changes allocation basis,
- an appeals framework may say that a resolve entry closes review.

In such cases, the registry is not acting as law by itself.  
It is acting as a **structured evidentiary and procedural layer** inside a larger rule environment.

This is an important distinction.

---

## Relationship to Signed Impact Attestation

Dispute Registry v0.1 is especially relevant when used with **Signed Impact Attestation v0.2**.

In that pairing:

- Signed Impact Attestation defines the accountable claim,
- Dispute Registry records the governable afterlife of that claim.

From a legal-status perspective, this means:

- the attestation does not become untouchable merely because it is signed,
- the dispute entry does not erase the historical attestation merely because it challenges it,
- and downstream systems must interpret both together according to policy or agreement.

This preserves both:

- accountability at issuance,
- and contestability over time.

---

## No automatic legal invalidation

One of the most important principles is this:

> **A registry entry records a governance event. It does not automatically invalidate the target artifact in every possible legal or institutional context.**

Examples:

### A `dispute` entry
This usually means the artifact is contested.  
It does **not** automatically mean the artifact is legally void everywhere.

### A `revoke` entry
This may mean the artifact should no longer be relied upon within a recognized governance system.  
It does **not** automatically mean the artifact has no historical existence or no relevance in every external context.

### A `supersede` entry
This may mean a newer artifact should be used as the preferred operational basis.  
It does **not** necessarily erase the old artifact from audit history.

### A `resolve` entry
This may mean the dispute process has formally concluded under a particular framework.  
It does **not** automatically mean universal legal finality.

This distinction is crucial for responsible use.

---

## Evidentiary status

Dispute Registry entries may serve as:

- governance evidence,
- operational evidence,
- audit evidence,
- trace evidence,
- process evidence,
- or institutional memory.

Depending on how a larger system is designed, they may be useful in:

- internal audits,
- dispute review workflows,
- royalty or allocation recalculation,
- appeals review,
- governance reporting,
- transparency logs,
- and formal documentation of lifecycle events.

But whether such entries count as legally probative evidence in a court, arbitration forum, or regulatory process depends on the surrounding legal and procedural context.

The specification does not guarantee admissibility.

---

## Jurisdictional neutrality

Dispute Registry v0.1 is intentionally written to remain **jurisdiction-neutral**.

It does not assume:

- one specific country’s civil procedure,
- one specific arbitration doctrine,
- one specific evidentiary standard,
- one specific contract system,
- or one specific regulatory framework.

This neutrality is deliberate.

The goal is to make the specification reusable across many systems without falsely claiming universal legal authority.

As a result:

- local adopters may layer jurisdiction-specific rules on top,
- organizations may adopt narrower internal interpretations,
- and different downstream environments may treat the same entry differently.

That is acceptable and expected.

---

## Policy dependence

The operational effect of a registry entry is **policy-dependent**.

A dispute entry may lead one system to:

- suspend allocation,
- freeze trust propagation,
- mark a target as under review,
- or do nothing except record the contest.

A revoke entry may lead one system to:

- disable reliance entirely,
- require human review,
- or merely lower confidence.

A resolve entry may lead one system to:

- restore actionability,
- swap in a replacement artifact,
- or trigger recalculation.

Therefore:

> **Dispute Registry standardizes the record format, not the universal policy outcome.**

That boundary should remain clear.

---

## Human review and due process

This specification may support due-process-like governance workflows, but it does not itself guarantee fair process.

Fairness-related questions such as:

- who may dispute,
- who may revoke,
- what notice is required,
- what response time is allowed,
- what counts as sufficient evidence,
- what appeal routes exist,
- or what final authority decides a matter,

must be defined by the adopting governance framework.

In other words, the registry can record due process, but it does not automatically create due process.

---

## Privacy and confidentiality

A governance system may use Dispute Registry while protecting sensitive material.

For example:

- evidence may be referenced by hash instead of full disclosure,
- actors may use organizational or pseudonymous identifiers where appropriate,
- confidential review materials may remain off-chain or off-public-registry,
- only summary status may be exposed to downstream systems.

Still, the system must preserve enough information to support accountable interpretation.

The specification therefore supports governance traceability, but does not require full public disclosure of all evidence.

---

## Liability boundary

This specification is intended as a technical and governance framework.

It does not, by itself:

- assume liability for downstream decisions,
- guarantee correctness of any actor’s claims,
- guarantee fairness of any institutional process,
- guarantee that a recorded action is truthful,
- or guarantee that any particular policy interpretation is justified.

Responsibility for concrete operational outcomes remains with the implementing parties, institutions, platforms, or governance systems that choose to adopt and interpret the registry.

---

## Implementation guidance

If you adopt Dispute Registry v0.1 in a live system, a good practice is to define separate layers clearly:

### Layer 1: Record format
What fields exist and how entries are structured.

### Layer 2: Governance rules
Who may assert what action, under what conditions.

### Layer 3: Operational interpretation
How downstream systems react to dispute, revoke, supersede, reaffirm, or resolve.

### Layer 4: Legal and contractual context
Which agreements, policies, or laws give those actions force or consequence.

Keeping these layers separate reduces confusion and makes the system easier to audit.

---

## Practical summary

A concise practical interpretation is:

- Dispute Registry v0.1 records governance events.
- It does not itself function as a sovereign court.
- It may become operationally powerful when recognized by contracts, policies, or institutions.
- It preserves contestability without destroying audit history.
- It supports accountability, but does not replace law.

---

## Final statement

The intended legal status of Dispute Registry v0.1 is therefore:

> **a portable, auditable, policy-dependent governance record format for accountability artifact lifecycle events**

It is strong enough to structure institutional memory.  
It is not presumptuous enough to pretend it is law by itself.

That balance is intentional.

---

## Disclaimer

This document is a general specification-status note, not legal advice.  
Anyone adopting this specification in production, commercial, contractual, or jurisdiction-specific environments should assess applicable legal, regulatory, policy, and governance requirements separately.
