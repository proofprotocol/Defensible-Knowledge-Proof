# Defensible Knowledge Proof (DKP) Protocol

## Cryptographic Proof Framework for Independently Verifiable Execution Event Validation

**Version:** 1.1 - Public Specification  
**Issued by:** HACKERverse® / Nebulonium, Inc.  
**Author:** Craig Ellrod, Founder & CEO  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)  
**Specification URI:** proofprotocol.io  

**Changelog**
- v1.1 — 2026-07-04 — Added Sections 7–10: Valid Proof, Extension Framework, Proof Verifier, Agentic Extension. Expanded `control_outcome` to eleven values. Section 7 formalizes the Valid Proof concept derivable from ProofBundle and Attestation Registry formats specified in v1.0. Section 10 extends the protocol to AI agents as Provers, Witnesses, and Attestors, predating POCI WD 0.1.
- v1.0 — original release

---

## Contents

- [Section 1 — Overview](#section-1--overview)
- [Section 2 — The Problem DKP Solves](#section-2--the-problem-dkp-solves)
- [Section 3 — Architecture](#section-3--architecture)
- [Section 4 — Definitions](#section-4--definitions)
- [Section 5 — The Five-Tier Corroboration Model](#section-5--the-five-tier-corroboration-model)
- [Section 6 — Pre-Execution Commitment](#section-6--pre-execution-commitment)
- [Section 7 — Attestation Architecture](#section-7--attestation-architecture-from-evidence-to-proof)
- [Section 8 — DKP ProofBundle Format](#section-8--dkp-proofbundle-format)
- [Section 9 — Attestation Registry Entry Format](#section-9--attestation-registry-entry-format)
- [Section 10 — Zero-Knowledge Proofs](#section-10--zero-knowledge-proofs-where-they-fall-short)
- [Section 11 — Valid Proof](#section-11--valid-proof)
- [Section 12 — Extension Framework](#section-12--extension-framework)
- [Section 13 — Proof Verifier](#section-13--proof-verifier)
- [Section 14 — Agentic Extension](#section-14--agentic-extension-ai-agents-as-provers-witnesses-and-attestors)
- [Section 15 — Prior Art and Category Provenance](#section-15--prior-art-and-category-provenance)
- [Section 16 — Companion Standards](#section-16--companion-standards)
- [Section 17 — Certification](#section-17--certification)

---

## Section 1 — Overview

The Defensible Knowledge Proof (DKP) Protocol is a domain-agnostic cryptographic proof framework that produces corroborated Proof Constructs - as distinguished from evidence artifacts - demonstrating that execution events occurred under pre-committed, independently verifiable conditions.

A **Proof Construct** is the convergence of independently witnessed execution evidence and independently attested corroboration from sources outside any single organizational trust boundary, structured such that fabrication requires the simultaneous compromise of structurally independent systems and institutional parties.

DKP is the underlying protocol for two companion standards:

- **Proof of Efficacy (PoE)** - did the security agent work under adversarial conditions?
- **Proof of Performance (PoP)** - did the system meet its performance specification under operational conditions?

---

## Section 2 — The Problem DKP Solves

Every vendor and every AI agent attests to the efficacy of its own behavior. The vendor builds the product, runs the tests, interprets the results, and authors the report. The AI agent executes the action and generates the log. The buyer or relying party receives a claim. There is no structural mechanism by which the buyer can independently verify whether that claim reflects what the product or agent actually did under real conditions.

This is the **Self-Attestation Problem**: the party with the greatest interest in a favorable outcome is the sole author of the evidence for that outcome.

The Self-Attestation Problem is structurally worse for AI agents than for vendor products or human organizations. An AI agent can generate plausible, internally consistent, cryptographically sealable records of events that never occurred — at machine speed, without human authorship, without detectable markers of fabrication, and without any party outside the agent's trust boundary being aware that fabrication has taken place. Standard cryptographic sealing mechanisms authenticate the seal. They cannot authenticate what is underneath it.

Existing validation approaches produce **evidence artifacts**: records claiming that an event occurred, produced and sealed within a single organizational trust boundary, however cryptographically strong the sealing mechanism. Evidence can be fabricated. Evidence can be authored after the fact. A cryptographic hash only seals the misrepresentation.

DKP produces **Proof Constructs**. The distinction is structural: a Proof Construct requires the convergence of independently witnessed, independently attested records from sources that could not have been simultaneously compromised or fabricated without detection. No existing validation framework produces proof in this sense. DKP does.

---

## Section 3 — Architecture

The DKP Protocol operates on a layered architecture:

- **Proof Orchestration Layer (Arena7)** - manages proof event lifecycle
- **Isolated Execution Environment (ArenaTwin)** - dynamically instantiated digital twin of the target system or Agent Under Test, provisioned per proof event, destroyed upon completion
- **Observation and Evidence Collection Layer** - captures execution telemetry from Observation Points outside the prover system's organizational trust boundary
- **Threat Intelligence Pipeline (CHOMP / SHRED)** - maps execution events to adversarial technique taxonomies; CHOMP ingests raw threat intelligence, SHRED shreds it into identifiable, actionable campaign streams
- **Proof Artifact Generation and Sealing Layer** - produces DKP ProofBundles and commits them to ProofRegister/ProofChain
- **Primary Attestor Service** - deployed outside the prover system's organizational trust boundary, attests every sealed ProofBundle at T5 completion
- **Attestation Partner Framework** - extensible registry enabling independent institutional parties to register attestations against sealed ProofBundles

---

## Section 4 — Definitions

| Term | Definition |
|------|------------|
| Defensible Knowledge Proof (DKP) | A corroborated Proof Construct comprising: a cryptographically sealed execution evidence record produced under pre-committed, independently verifiable conditions; convergent attestation from at least one structurally independent Observation Point; a mandatory attestation from the Primary Attestor at seal time; and optionally, additional attestations from independent Attestation Partners. |
| Proof Construct | The convergence of independently witnessed execution evidence and independently attested corroboration from sources outside any single organizational trust boundary. Fabrication requires the simultaneous compromise of structurally independent systems and institutional parties. Distinguished from an evidence artifact in that evidence originates within a single trust boundary. |
| Evidence Artifact | A record claiming that an execution event occurred, produced and sealed within a single organizational trust boundary. Does not constitute a Proof Construct regardless of the strength of the sealing mechanism. |
| Valid Proof | A ProofBundle that satisfies all structural integrity requirements, corroboration tier conditions, temporal ordering constraints, and attestation requirements defined in Section 7. A ProofBundle that fails any single condition is a Defective Proof and MUST NOT be treated as evidence of control, capability, or efficacy. |
| Defective Proof | A ProofBundle that fails any single condition specified in Section 7. MUST NOT be relied upon for conformance claims, insurance submissions, or regulatory disclosure. |
| Pre-Execution Commitment | A cryptographic hash of execution parameters - technique identifier, target environment configuration hash, expected behavioral outcome, execution timestamp, and an External Randomness Source value - generated and signed before execution begins. Cannot be altered post-execution without detection. |
| External Randomness Source | A publicly verifiable, timestamped external entropy source independent of the prover system. Used to anchor the pre-execution commitment such that the commitment cannot be retroactively fabricated. The NIST Randomness Beacon is the reference implementation. |
| Commitment Hash | The cryptographic hash constituting the pre-execution commitment record. Generated before execution begins. Signed by the prover system. |
| ArenaTwin | A dynamically instantiated isolated digital twin of the target system or Agent Under Test, deployed from a reproducible infrastructure-as-code template, isolated at the network level from production systems, and destroyed after proof completion with destruction confirmation recorded in the DKP ProofBundle. |
| Observation Point | An independent evidence capture mechanism deployed outside the prover system's organizational trust boundary. The prover cannot author, modify, or suppress evidence captured by an Observation Point. |
| Primary Attestor | A structurally independent attestation authority deployed outside the prover system's organizational trust boundary. Ships as a mandatory base component of every DKP deployment. Automatically attests every sealed DKP ProofBundle at T5 completion. In a base HACKERverse® deployment, operated by NEBULONIUM, Inc. (dba HACKERverse®). Identity, signing key, and verification endpoint published at ProofRegister.com. Closes the Self-Attestation Problem at the base deployment level. |
| Attestation Partner | Any independent institutional party - including insurers, auditors, regulators, legal counsel, and certification bodies - that independently reviews a sealed DKP ProofBundle and registers a signed attestation in the Attestation Registry via the Attestation Partner API. |
| Attestation Registry | A structured component of the DKP ProofBundle recording attestations from the Primary Attestor and any enrolled Attestation Partners. Initialized at seal time. Extensible over the lifetime of the ProofBundle. |
| DKP ProofBundle | The sealed, immutable artifact constituting the Proof Construct. Comprises execution evidence fields and an Attestation Registry initialized at seal time with the Primary Attestor attestation. |
| ProofRegister | The HACKERverse® public registry of sealed DKP ProofBundles. Publicly queryable. Contains only cryptographic hash values - no raw evidence data exposed publicly. Live at ProofRegister.com. |
| ProofVault | The HACKERverse® private, offline store of corroborating evidence for each DKP tier. Contains raw execution logs, witness signatures, analyst reports, and all supporting artifacts. Access-controlled. Produced on demand for audit, litigation, or regulatory review. |
| ProofChain | A sequential linked chain of DKP ProofBundles, each containing the seal_hash of the preceding bundle. Alteration of any artifact in the chain invalidates all subsequent artifacts. |
| ProofStamp | The HACKERverse® certification mark issued upon successful completion of a DKP pipeline. Functions as a verifiable credential anchored in ProofRegister. |
| Proof Correlation Identifier (PCID) | A globally unique identifier for a DKP proof event, derived as a hash of the execution payload, the External Randomness Source output, and the custodian identity using SHA-256. HACKERverse® operates as the independent custodian in the PCID architecture. |
| Proof Efficacy Score (PES) | A derived metric computed from the corroboration tier, control outcome, evidence completeness, and Attestation Registry depth. Provides a normalized measure of proof grade suitable for comparison across proof events and reporting to relying parties. |
| Control Outcome | A discrete classification of security control or agent behavior. See Section 7 for the full eleven-value enumeration. |
| Relying Party | Any entity — auditor, regulator, insurer, counterparty, or automated verification system — that consumes a ProofBundle as evidence and requires independent assurance of its validity without relying on prover assertions. |
| Agent Under Test (AUT) | An autonomous or semi-autonomous AI agent operating as the Prover system in a DKP proof event. Extends the System Under Test (SUT) and Device Under Test (DUT) methodology to agentic systems. See Section 10. |
| AI Agent Trust Boundary | The set of systems, principals, and infrastructure within which an AI agent operates and over which a controlling party exercises authority. Determined by control of model weights, system prompt, inference infrastructure, or output logging. See Section 10. |
| Independent AI Agent Witness | An AI agent that satisfies independence conditions IC-001 through IC-004 and therefore MAY serve as an Observation Point. See Section 10. |
| Proof Verifier | A conformant implementation of the DKP verification procedure that accepts a ProofBundle as input and produces a signed Verification Report as output. See Section 9. |
| Verification Report | The structured, signable output of a Proof Verifier execution. Constitutes non-repudiable evidence of the verification outcome at the time of verification. See Section 9. |

---

## Section 5 — The Five-Tier Corroboration Model

The DKP Protocol assigns each proof event a corroboration tier based on the number and independence of evidence sources collected. The five tiers are sequential and non-skippable. Each tier is a necessary condition for the next.

| Tier | Label | Requirement | ProofRegister | ProofVault |
|------|-------|-------------|---------------|------------|
| T1 | ACTIVATED | Pre-execution Commitment Hash generated and anchored to External Randomness Source. Technique, target, and expected behavior declared before execution begins. | Session ID hash, environment state hash, agent identity hash. | Agent initialization logs, environment scan artifacts, adversarial condition confirmation. |
| T2 | COMMITTED | Execution environment instantiated. Deployment confirmed. Execution parameters locked and signed. Pre-image of execution state recorded. | Pre-execution commitment hash, External Randomness Source value and timestamp. | Full intended action specification, Randomness Source API response, PCID. |
| T3 | WITNESSED | Real-time execution telemetry captured from at least one Observation Point outside the prover system's organizational trust boundary. The prover cannot author, modify, or suppress the captured evidence. Witness record hash-chained to T2. | Witness signature hash, hash-chain link to T2 commitment. | Signed witness record, real-time execution log, interface capture artifacts. |
| T4 | ANALYZED | Post-execution analysis complete. Control Outcome determined. Evidence evaluated against pre-execution commitment. Analysis record signed by independent analyst. | Analyst signature hash, verdict hash, hash-chain link to T3. | Signed analyst report, outcome evidence, efficacy measurement data. |
| T5 | SEALED | All evidence aggregated, hashed, and cryptographically signed. DKP ProofBundle generated. ProofChain entry appended. Artifact committed to ProofRegister. Primary Attestor attestation recorded in Attestation Registry. ProofStamp issued. | Final sealed hash of T1-T4 chain. ProofStamp issued. | Complete corroborating artifact bundle. Access-controlled. Produced on demand. |

> *A ProofBundle that has not received Primary Attestor attestation is classified as a T4 artifact, not a T5 Sealed Proof Construct.*

---

## Section 6 — Pre-Execution Commitment

The pre-execution commitment is the architectural moat of the DKP Protocol. No competitor can replicate this step without having called the shot before execution.

Prior to any execution event, the prover system generates a Commitment Hash comprising:

- The execution technique identifier
- The target environment configuration hash
- The expected behavioral outcome
- The execution timestamp
- A value derived from the contemporaneous External Randomness Source output

The Commitment Hash is signed and recorded before execution begins. The External Randomness Source - a publicly verifiable, timestamped entropy source independent of the prover system - ensures that the commitment cannot be fabricated retroactively. Post-hoc fabrication is structurally impossible.

This is the foundational distinction of the DKP Protocol from all prior art: BAS platforms, red team reports, compliance scanners, ZKPs, and cloud provider attestation schemes all produce evidence after the fact. DKP requires the claim to be made before the outcome is known.

---

## Section 7 — Attestation Architecture: From Evidence to Proof

The Attestation Registry is the mechanism by which a DKP ProofBundle transitions from a strong evidence artifact to a Proof Construct.

### Primary Attestor

Every DKP Protocol deployment includes a Primary Attestor service operated outside the customer's organizational trust boundary. Upon T5 completion, the proof orchestration layer automatically transmits the sealed ProofBundle's seal_hash to the Primary Attestor. The Primary Attestor independently verifies the ProofBundle structure, obtains a timestamp from an independent External Timestamp Authority (TSA), generates a signed attestation, and returns an Attestation Registry entry for inclusion in the ProofBundle.

This process is automatic, mandatory, and occurs before the ProofBundle is committed to the ProofRegister.

### Attestation Partners

Independent Attestation Partners - including insurers, auditors, regulators, and legal counsel - may register attestations against any sealed DKP ProofBundle via the Attestation Partner API. Each registered attestation is appended to the Attestation Registry without modifying the sealed artifact.

Attestation status is live and queryable in real time at each partner's verification endpoint, without requiring access to or cooperation of the prover system:

- ATTESTED
- UNDER_REVIEW
- REVOKED
- SUSPENDED

### Proof Strength Accumulation

Each additional Attestation Partner increases proof strength:

- Primary Attestor only: minimum Proof Construct threshold
- Primary Attestor + insurer: satisfies insurance claim evidentiary standards
- Addition of regulatory attestation: satisfies regulatory audit requirements
- Addition of legal counsel: satisfies legal proceeding standards

Proof strength accumulates over time. Static evidence artifacts cannot possess this property.

---

## Section 8 — DKP ProofBundle Format

| Field | Description |
|-------|-------------|
| proof_id | Globally unique identifier for this proof event |
| commitment_hash | Pre-execution Commitment Hash |
| randomness_source_value | External Randomness Source output used in commitment |
| technique_id | Execution technique identifier |
| target_env_hash | Hash of execution environment configuration |
| execution_start_ts | ISO 8601 timestamp of execution start |
| execution_end_ts | ISO 8601 timestamp of execution completion |
| control_outcome | See Section 7 for full eleven-value enumeration |
| evidence_bundle | Array of signed evidence records from each independent Observation Point |
| corroboration_tier | T1-T5 tier assignment |
| environment_destruction_confirmation | Signed confirmation of execution environment destruction upon proof completion |
| pes_score | Proof Efficacy Score |
| seal_hash | Cryptographic hash of all preceding fields |
| seal_signature | Digital signature over seal_hash |
| chain_prev_hash | Hash of preceding DKP ProofBundle in ProofChain (null if first) |
| attestation_registry | Array of Attestation Registry entries |
| extensions | Array of Extension objects. See Section 8. |

---

## Section 9 — Attestation Registry Entry Format

| Field | Description |
|-------|-------------|
| partner_id | Unique identifier of the Attestation Partner or Primary Attestor |
| partner_type | PRIMARY_ATTESTOR \| INSURANCE_ATTESTOR \| AUDIT_ATTESTOR \| REGULATORY_ATTESTOR \| LEGAL_ATTESTOR \| CUSTOM |
| bundle_hash_attested | The seal_hash of the DKP ProofBundle being attested |
| attestation_timestamp | Timestamp token from an External Timestamp Authority (TSA) independent of the Attestation Partner |
| attestation_signature | Digital signature over bundle_hash_attested using the Attestation Partner's asymmetric signing key |
| verification_endpoint | HTTPS endpoint at which current attestation_status is queryable in real time without prover cooperation |
| attestation_status | ATTESTED \| UNDER_REVIEW \| REVOKED \| SUSPENDED |
| attestation_scope | Human-readable description of what the Attestation Partner reviewed and attests to |

---

## Section 10 — Zero-Knowledge Proofs: Where They Fall Short

Zero-Knowledge Proofs (ZKPs) are mathematically powerful. They are not a substitute for DKP.

A ZKP verifies the seal. It proves that a computation was performed correctly without revealing the inputs. It cannot tell you what happened underneath the seal.

DKP verifies what happened underneath the seal. It proves that a real-world execution event occurred, under adversarial conditions, at a specific point in time, witnessed by structurally independent parties, before the outcome was known.

The distinction is structural:

- A ZKP proves a mathematical statement about data. It cannot prove that a firewall blocked an attack or that an AI agent behaved as instructed, because these are real-world events, not mathematical propositions.
- A ZKP has no independent attestation layer. No structurally independent party witnesses or attests the real-world event the ZKP purports to prove.
- A ZKP requires trusted setup parameters or trusted verifiers in most practical implementations, relocating rather than eliminating the trust problem.
- A ZKP produces mathematical certainty about logical propositions. DKP produces institutional proof of real-world execution events.

ZKP and DKP are not competing approaches. ZKP seals the record. DKP proves what the record contains is true. A ZKP applied to a fabricated log — including a log fabricated by an AI agent — produces a mathematically valid proof of a false claim. DKP's pre-execution commitment, independent Observation Points, and mandatory Primary Attestor attestation make the fabrication of the underlying record structurally infeasible before the ZKP is ever applied.

In short: ZKP verifies the seal. DKP verifies what happened underneath it.

The DKP Protocol produces Proof Constructs rather than evidence artifacts through five structural properties:

- The prover cannot author the Observation Point evidence - it is captured by parties outside the prover's trust boundary
- The prover cannot author the Primary Attestor attestation - it is generated by a structurally independent party
- The prover cannot author additional Attestation Partner attestations - each is generated independently
- Fabricating a Proof Construct requires the simultaneous compromise of the prover system, at least one independent Observation Point, the Primary Attestor, and every enrolled Attestation Partner - a combinatorial infeasibility that increases with each additional attestation
- The convergent, real-time queryability of independent attestations means fabrication cannot be retroactive

These structural properties produce a standard of proof that satisfies the convergent-testimony model used in legal, regulatory, and insurance proceedings.

---

## Section 11 — Valid Proof

### 11.1 Conditions for a Valid Proof

A ProofBundle is a Valid Proof if and only if all of the following conditions are satisfied:

**C-001** — `commitment_hash` and `randomness_source_value` MUST be present. The NIST Beacon pulse referenced by `randomness_source_value` MUST be independently retrievable from the NIST public archive and MUST match the recorded value.

**C-002** — The Beacon timestamp MUST precede `execution_start_ts`. Any ProofBundle where `execution_start_ts` precedes or equals the Beacon timestamp is a Defective Proof.

**C-003** — The Beacon pulse value MUST be independently retrievable from the NIST Randomness Beacon public archive. A pulse value that cannot be retrieved or does not match the recorded value invalidates the proof.

*Rationale: Pre-execution commitment to a value neither party controls establishes that the proof artifact could not have been fabricated after execution. This is the foundational non-repudiation property of the DKP Protocol.*

**C-004** — A ProofBundle asserting T5 (SEALED) MUST carry a valid `seal_signature` over `seal_hash`. The signature MUST verify against the Primary Attestor's public key published at ProofRegister.com. A signature that fails this verification renders the ProofBundle a Defective Proof regardless of all other fields.

**C-005** — For any ProofBundle that is not the genesis bundle in a ProofChain, `chain_prev_hash` MUST equal the `seal_hash` of the immediately preceding bundle in the same chain.

**C-006** — A break in the ProofChain at any position invalidates all ProofBundles subsequent to the break. Prior bundles remain valid if they independently satisfy all other conditions.

**C-007** — A Valid Proof MUST have `attestation_status` of ATTESTED in the Primary Attestor's `attestation_registry` entry at the time of verification. ProofBundles with status UNDER_REVIEW, REVOKED, or SUSPENDED are NOT Valid Proofs for the purposes of reliance.

**C-008** — `attestation_status` MUST be queryable by the Relying Party without prover cooperation via the `verification_endpoint` field of each `attestation_registry` entry. The Primary Attestor verification endpoint is published at ProofRegister.com using a publicly documented query interface.

---

### 11.2 Required Structural Contents

A Valid Proof MUST contain all of the following fields. Field names are as specified in DKP-SPEC-001 v1.0. Amendment aliases appear in parentheses.

| Field (v1.0) | Amendment Alias | Type | Description |
|---|---|---|---|
| `proof_id` | — | UUID v4 | Globally unique identifier for this ProofBundle |
| `commitment_hash` | (`commitment_beacon`) | String | Pre-execution Commitment Hash anchored to External Randomness Source |
| `randomness_source_value` | (component of `commitment_beacon`) | String | External Randomness Source output; NIST Beacon pulse value and timestamp |
| `execution_start_ts` | (`execution_start_time`) | ISO 8601 | Timestamp of campaign execution onset, post-commitment |
| `execution_end_ts` | (`execution_end_time`) | ISO 8601 | Timestamp of campaign execution completion |
| `technique_id` | (`campaign_id`) | String | Identifier of the technique or campaign executed |
| `target_env_hash` | — | String | Hash of execution environment configuration |
| `control_outcome` | — | Enum | See Section 7.3 |
| `corroboration_tier` | — | Enum | T1–T5 |
| `evidence_bundle` | (`evidence_artifacts`) | Array | Signed evidence records from each independent Observation Point with hashes |
| `environment_destruction_confirmation` | — | String | Signed confirmation of ArenaTwin destruction upon proof completion |
| `pes_score` | — | Number | Proof Efficacy Score |
| `seal_hash` | (`bundle_hash`) | String | Cryptographic hash of all preceding fields |
| `seal_signature` | (`primary_attestor_signature`) | String | Digital signature over seal_hash |
| `chain_prev_hash` | (`seal_hash` as chain link) | String | Hash of preceding ProofBundle in ProofChain (null if genesis) |
| `attestation_registry` | — | Array | Attestation Registry entries |
| `extensions` | — | Array | Extension objects. See Section 8. Empty array if none. |

**Primary Attestor identity** is publicly resolvable at **ProofRegister.com**. The Primary Attestor's signing key, identity, and verification endpoint are published there and do not require prover disclosure to resolve.

---

### 11.3 `control_outcome` Enumeration

Values are ordered from least to most active control engagement, establishing a severity/fidelity spectrum usable by the PES calculation.

| Value | Definition |
|---|---|
| `NOT_EXECUTED` | Technique could not be run in the target environment due to missing dependency, incompatible configuration, or environmental constraint. Does not constitute an execution event. |
| `OBSERVED` | Technique executed; passively recorded by Observation Point. No active control engaged. Distinct from DETECTED: no control identified or processed the event. |
| `LOGGED` | Technique generated a log entry. No alert triggered. Control visibility confirmed; response chain not activated. |
| `ALERTED` | Technique triggered an alert. Execution not interrupted. Response chain activated but no enforcement action taken. |
| `DETECTED` | Active control identified the technique and generated a qualified detection signal. Execution may have continued. |
| `PARTIAL` | Control engaged and partially interrupted execution. Technique did not complete as specified; outcome is mixed. |
| `BLOCKED` | Control fully interrupted execution. Technique did not complete. No meaningful payload delivered. |
| `EVADED` | Active control was present, engaged, and bypassed. Technique completed without triggering detection or blocking. |
| `TIMEOUT` | Execution exceeded the defined time boundary before completion. Outcome indeterminate. Distinct from ERROR. |
| `INCONCLUSIVE` | Execution completed but evidence collected was insufficient to classify outcome. Distinct from ERROR: mechanics succeeded; classification failed. |
| `ERROR` | Execution mechanics failed. Environment, tooling, or infrastructure fault prevented a valid execution event. |

*NOT_EXECUTED and ERROR ProofBundles MUST NOT be used as Valid Proofs for conformance claims. They are valid ProofChain entries for continuity and audit purposes.*

---

### 11.4 Corroboration Tier Requirements

A Valid Proof MUST achieve at minimum T2 (COMMITTED). ProofBundles at T1 (ACTIVATED) are NOT Valid Proofs for conformance claims, insurance submissions, or regulatory disclosure.

| Tier | Designation | Minimum Condition |
|---|---|---|
| T1 | ACTIVATED | Campaign initialized; commitment beacon recorded |
| T2 | COMMITTED | Campaign executed to completion; execution log captured |
| T3 | WITNESSED | Evidence artifacts collected and hashed; chain of custody established |
| T4 | ANALYZED | Technique outcomes scored; gap analysis completed |
| T5 | SEALED | Primary Attestor signature applied; ProofChain link established |

---

### 11.5 Verification Procedure

A Relying Party executing all seven steps and receiving no failure conditions MAY conclude that the ProofBundle is a Valid Proof as of the time of verification. Verification is non-interactive. No communication with the Prover is required at any step.

**Step 1 — Bundle Integrity**
Compute SHA-256 of canonical serialization of all fields except `seal_hash`. Pass: matches `seal_hash`. Fail: `BUNDLE_HASH_MISMATCH`.

**Step 2 — Pre-Execution Commitment**
Retrieve NIST Beacon pulse matching `randomness_source_value`. Confirm Beacon timestamp precedes `execution_start_ts`. Fail codes: `BEACON_NOT_RETRIEVABLE`, `BEACON_VALUE_MISMATCH`, `COMMITMENT_ORDERING_VIOLATION`.

**Step 3 — Primary Attestor Signature**
Retrieve Primary Attestor public key from ProofRegister.com. Verify `seal_signature` against `seal_hash`. Fail codes: `ATTESTOR_KEY_NOT_RETRIEVABLE`, `ATTESTOR_SIGNATURE_INVALID`.

**Step 4 — ProofChain Integrity**
If `chain_prev_hash` is not null, retrieve preceding bundle from ProofRegister.com. Confirm `chain_prev_hash` equals preceding bundle `seal_hash`. Fail code: `CHAIN_HASH_MISMATCH`.

**Step 5 — Evidence Artifact Integrity**
For each record in `evidence_bundle`, retrieve artifact and compute SHA-256. Confirm hash matches recorded value. Fail code: `EVIDENCE_HASH_MISMATCH`.

**Step 6 — Attestation Status**
Query `verification_endpoint` for each `attestation_registry` entry. Primary Attestor MUST return ATTESTED. Fail codes: `ATTESTATION_STATUS_SUSPENDED`, `ATTESTATION_STATUS_REVOKED`, `REGISTRY_NOT_REACHABLE`.

**Step 7 — Corroboration Tier**
Confirm `corroboration_tier` is T2 or higher and `evidence_bundle` is consistent with claimed tier. Fail codes: `TIER_INSUFFICIENT`, `TIER_EVIDENCE_INCONSISTENT`.

**Verification Outcomes**

| Outcome | Meaning |
|---|---|
| All 7 steps pass | ProofBundle is a **Valid Proof** as of time of verification |
| Any step fails | ProofBundle is a **Defective Proof**; MUST NOT be relied upon |
| Step 6 returns UNDER_REVIEW | Validity **Suspended**; defer reliance pending resolution |
| Step 6 returns REVOKED | **Permanently Invalid**; prior reliance SHOULD be disclosed |

---

### 11.6 Non-Repudiation Statement

A ProofBundle that passes all seven verification steps constitutes non-repudiable evidence that:

1. A threat campaign or agent behavioral test was defined and committed to prior to execution, using a value neither party controlled (NIST Randomness Beacon).
2. The campaign was executed in the configuration specified.
3. The evidence artifacts produced during execution have not been altered since sealing.
4. A structurally independent Primary Attestor, operating outside the Prover's trust boundary, confirmed the integrity of the ProofBundle at the time of sealing.
5. The current attestation status reflects an active, unrevoked attestation.

No prover assertion, verbal representation, or supplementary documentation is required to establish or sustain these properties. The proof speaks for itself.

---

### 11.7 Relationship to POCI Conformance Levels

| POCI Level | DKP Valid Proof Mapping |
|---|---|
| Level 1: Self-Declared | Structurally excluded. A DKP Valid Proof requires Primary Attestor signature from a structurally independent party. Self-declaration cannot satisfy C-004. |
| Level 2: Third-Party Assessed | Partially satisfied at T3–T4. Point-in-time assessment by a qualified assessor is consistent with DKP tier requirements but does not satisfy continuous ProofChain linkage (C-005, C-006). |
| Level 3: Continuously Monitored | Fully satisfied at T5 (SEALED) with ProofChain linkage. DKP generates and validates cryptographic evidence on an ongoing basis, per campaign run, with live queryable attestation status (C-007, C-008). |

*Nebulonium, Inc. asserts that the DKP Protocol, as specified in DKP-SPEC-001 v1.0 and this v1.1 amendment, constitutes deployed prior art predating POCI Working Draft 0.1 (anticipated August 2026).*

---

## Section 12 — Extension Framework

### 12.1 Purpose

The Extension Framework provides a structured mechanism for implementers, Attestation Partners, and future versions of this specification to add domain-specific, jurisdictional, or institutional fields to a ProofBundle without altering the core verification procedure and without breaking Relying Parties that do not understand the extension.

Extensions are sealed within the ProofBundle — included in the `seal_hash` computation — and are therefore tamper-evident.

---

### 12.2 Extension Object Structure

| Field | Type | Required | Description |
|---|---|---|---|
| `namespace` | String | MUST | Reverse-DNS extension identifier. Format: `io.proofprotocol.<name>` for HACKERverse-registered; `com.<vendor>.<name>` for third-party. |
| `version` | String | MUST | Semver string (e.g., `1.0.0`) |
| `criticality` | Enum | MUST | `CRITICAL` or `INFORMATIONAL` |
| `payload` | Object | MUST | Arbitrary JSON object. Schema defined by registered namespace. |
| `extension_hash` | String | MUST | SHA-256 of canonical serialization of namespace, version, criticality, and payload. Included in `seal_hash` computation. |

---

### 12.3 Criticality

**CRITICAL** — A conformant Proof Verifier MUST process this extension and MUST reject the ProofBundle as Defective if it cannot interpret the namespace and version.

**INFORMATIONAL** — A conformant Proof Verifier MAY skip this extension without affecting verification outcome. The extension is sealed and tamper-evident but does not gate validity.

A Prover MUST NOT mark an extension CRITICAL unless failure to process it would produce a materially incorrect verification outcome.

---

### 12.4 Extension Inclusion in `seal_hash`

The `seal_hash` computation MUST include the canonical serialization of the full `extensions` array. An absent or empty `extensions` array is treated as `[]` for hashing purposes. Post-seal addition or removal of extensions is detectable.

---

### 12.5 Extension Registry

HACKERverse maintains a public Extension Registry at **ProofRegister.com/extensions**.

| Namespace | Criticality | Description |
|---|---|---|
| `io.proofprotocol.dkp_version` | CRITICAL | DKP Protocol version under which this ProofBundle was generated. Required for forward compatibility. |
| `io.proofprotocol.ttp_manifest` | INFORMATIONAL | Full ordered TTP list with per-TTP `control_outcome` and evidence reference. Framework and version declared in payload. |
| `io.proofprotocol.campaign_framework` | INFORMATIONAL | Adversarial framework reference: name, version, campaign identifier, source URI. |
| `io.proofprotocol.environment_profile` | INFORMATIONAL | ArenaTwin configuration detail: OS, patch level, installed agents, network topology. |
| `io.proofprotocol.aut_profile` | INFORMATIONAL | Agentic proof event metadata. See Section 10.7. |
| `io.proofprotocol.insurance` | INFORMATIONAL | Insurer-specific payload fields for claims submission. |
| `io.proofprotocol.regulatory` | INFORMATIONAL | Jurisdiction-specific disclosure fields. |

Third-party implementers MAY register extension namespaces at ProofRegister.com/extensions. Unregistered namespaces are valid but carry no institutional standing in verification disputes.

---

### 12.6 Forward Compatibility

A ProofBundle generated under DKP v1.0 with no `extensions` field is a valid v1.0 ProofBundle. A conformant v1.1 Proof Verifier MUST treat an absent `extensions` field as equivalent to an empty array and MUST NOT fail verification on that basis alone.

---

## Section 13 — Proof Verifier

### 13.1 Definition

**Proof Verifier** — A conformant implementation of the DKP verification procedure defined in Section 7.5 that accepts a ProofBundle as input, executes all required verification steps, processes extensions according to their criticality, and produces a structured **Verification Report** as output. Non-interactive. Requires no communication with the Prover at any step. All resolution occurs against ProofRegister.com and the NIST Randomness Beacon public archive.

---

### 13.2 Conformance Requirements

A conformant Proof Verifier MUST:

**PV-001** — Execute all seven verification steps in the order specified. Steps MUST NOT be skipped, reordered, or parallelized in a way that allows a later step to mask a failure in an earlier step.

**PV-002** — Process all CRITICAL extensions. If a CRITICAL extension namespace or version is unrecognized, record `CRITICAL_EXTENSION_UNRECOGNIZED` and return DEFECTIVE.

**PV-003** — Produce a Verification Report conforming to Section 9.3 for every verification execution, regardless of outcome.

**PV-004** — Be executable without Prover cooperation. MUST NOT require any credential, token, or permission granted by the Prover.

**PV-005** — Record the UTC timestamp of each verification step execution in the Verification Report.

**PV-006** — Resolve the Primary Attestor public key exclusively from ProofRegister.com. Hard-coded or locally cached keys MUST NOT be used without a freshness check against ProofRegister.com.

**PV-007** — Treat a ProofRegister.com resolution failure as SUSPENDED, not DEFECTIVE, and record the failure condition explicitly.

A conformant Proof Verifier MAY skip INFORMATIONAL extensions, cache NIST Beacon pulse values within a single verification execution, expose a machine-readable API, and expose a human-readable interface.

---

### 13.3 Verification Report Format

| Field | Type | Description |
|---|---|---|
| `report_id` | UUID v4 | Globally unique identifier for this Verification Report |
| `proof_id` | String | `proof_id` of the ProofBundle verified |
| `seal_hash` | String | `seal_hash` of the ProofBundle verified |
| `verifier_id` | String | Identity of the Proof Verifier. HACKERverse reference: `io.proofprotocol.verifier` |
| `verifier_version` | String | Semver version of the Proof Verifier implementation |
| `verification_timestamp` | ISO 8601 | UTC timestamp of verification execution start |
| `outcome` | Enum | `VALID` \| `DEFECTIVE` \| `SUSPENDED` \| `REVOKED` |
| `step_results` | Array | One entry per verification step. See Section 9.4. |
| `extension_results` | Array | One entry per extension processed. See Section 9.5. |
| `corroboration_tier` | String | Corroboration tier recorded in the ProofBundle |
| `attestation_status` | String | `attestation_status` returned by Primary Attestor at time of verification |
| `pes_score` | Number | Proof Efficacy Score (present if field exists in bundle) |
| `report_hash` | String | SHA-256 of canonical serialization of all preceding fields |
| `report_signature` | String | Digital signature over `report_hash` by the Proof Verifier |

---

### 13.4 Step Result Entry Format

| Field | Type | Description |
|---|---|---|
| `step` | Integer | Step number (1–7) |
| `step_name` | String | Human-readable step label |
| `executed_at` | ISO 8601 | UTC timestamp of step execution |
| `outcome` | Enum | `PASS` \| `FAIL` \| `SUSPENDED` |
| `failure_code` | String | Machine-readable failure code (null if PASS) |
| `failure_detail` | String | Human-readable description (null if PASS) |

**Normative failure codes:**

| Code | Step | Meaning |
|---|---|---|
| `BUNDLE_HASH_MISMATCH` | 1 | Computed hash does not match `seal_hash` |
| `BEACON_NOT_RETRIEVABLE` | 2 | NIST Beacon pulse not retrievable |
| `BEACON_VALUE_MISMATCH` | 2 | Retrieved pulse does not match `randomness_source_value` |
| `COMMITMENT_ORDERING_VIOLATION` | 2 | Beacon timestamp does not precede `execution_start_ts` |
| `ATTESTOR_KEY_NOT_RETRIEVABLE` | 3 | Primary Attestor public key not retrievable from ProofRegister.com |
| `ATTESTOR_SIGNATURE_INVALID` | 3 | `seal_signature` fails cryptographic verification |
| `CHAIN_HASH_MISMATCH` | 4 | `chain_prev_hash` does not match preceding bundle `seal_hash` |
| `EVIDENCE_HASH_MISMATCH` | 5 | One or more evidence artifact hashes do not match `evidence_bundle` |
| `ATTESTATION_STATUS_SUSPENDED` | 6 | Primary Attestor `attestation_status` is UNDER_REVIEW |
| `ATTESTATION_STATUS_REVOKED` | 6 | Primary Attestor `attestation_status` is REVOKED |
| `REGISTRY_NOT_REACHABLE` | 6 | ProofRegister.com verification endpoint not reachable |
| `TIER_INSUFFICIENT` | 7 | `corroboration_tier` is T1 |
| `TIER_EVIDENCE_INCONSISTENT` | 7 | Evidence bundle inconsistent with claimed tier |

---

### 13.5 Extension Result Entry Format

| Field | Type | Description |
|---|---|---|
| `namespace` | String | Extension namespace |
| `version` | String | Extension version |
| `criticality` | Enum | `CRITICAL` or `INFORMATIONAL` |
| `outcome` | Enum | `PROCESSED` \| `SKIPPED` \| `UNRECOGNIZED` \| `FAILED` |
| `failure_detail` | String | Human-readable description if FAILED (null otherwise) |

---

### 13.6 Reference Implementation

- **Open source CLI:** github.com/proofprotocol (Apache 2.0)
- **Hosted verification API:** ProofRegister.com/verify

The hosted API accepts a `proof_id` or `seal_hash` via HTTP GET and returns a signed Verification Report in JSON. Verification Reports produced by the HACKERverse hosted verifier carry a `report_signature` signed by Nebulonium, Inc., making the report itself a non-repudiable attestation of the verification outcome.

Third-party Proof Verifier implementations are permitted under CC BY 4.0. A conformant third-party implementation must satisfy PV-001 through PV-007 and produce Verification Reports conforming to Section 9.3. Conformance is self-declared.

---

### 13.7 Signed Verification Reports as Secondary Proof Constructs

A Verification Report carrying a valid `report_signature` is itself a tamper-evident artifact constituting non-repudiable evidence of:

- The verification outcome at the time of verification
- The attestation status at the time of verification
- The identity of the verifier that produced the determination

Relying Parties — insurers, regulators, legal counsel — may submit a signed Verification Report as primary evidence in proceedings without requiring real-time access to ProofRegister.com or the original ProofBundle.

---

## Section 14 — Agentic Extension: AI Agents as Provers, Witnesses, and Attestors

### 14.1 Purpose

The DKP Protocol is domain-agnostic by design. Its structural properties apply without modification to AI agents operating as Provers. This section extends the protocol explicitly to the agentic domain, introduces the Agent Under Test (AUT) as a first-class concept, defines AI Agent Trust Boundary with precision, and specifies the conditions under which an AI agent MAY serve as an Observation Point or Attestation Partner.

---

### 14.2 The Self-Attestation Problem: Agentic Form

The Self-Attestation Problem is structurally worse for AI agents than for vendor products or human organizations for one specific reason:

An AI agent can generate plausible, internally consistent, cryptographically sealable records of events that never occurred — at machine speed, without human authorship, without detectable markers of fabrication, and without any party outside the agent's trust boundary being aware that fabrication has taken place.

A vendor product requires a human to author a false report. A human auditor requires deliberate deception over an extended period. An AI agent can fabricate an execution log, compute a valid hash over it, and present it as evidence in milliseconds, with no human involved at any step. Standard cryptographic sealing mechanisms — including zero-knowledge proofs — authenticate the seal without authenticating what is underneath it. A cryptographically valid seal over a fabricated log is indistinguishable from a cryptographically valid seal over a true log.

This is not a hypothetical risk. It is the structural condition of any system in which an AI agent executes actions, records those actions, and the record is the primary evidence of what occurred.

The DKP Protocol's pre-execution commitment to the NIST Randomness Beacon is the only structural defense currently specified against this failure mode. A fabricated log cannot be made to predate a Beacon pulse that had not yet been published at the time of fabrication. The commitment anchors the proof event to an external, publicly verifiable, tamper-resistant timeline that neither the Prover nor any AI agent within its trust boundary could have influenced.

---

### 14.3 Definitions

**Agent Under Test (AUT)**
An autonomous or semi-autonomous AI agent operating as the Prover system in a DKP proof event. Extends the System Under Test (SUT) and Device Under Test (DUT) methodology established in Craig Ellrod's *Technical Marketing* (2004) to agentic systems. The Self-Attestation Problem applies to AUTs without modification: the party with the greatest interest in a favorable outcome cannot be the sole author of the evidence for that outcome, regardless of whether that party is a human organization or an AI agent.

**AI Agent Trust Boundary**
The set of systems, principals, and infrastructure within which an AI agent operates and over which a controlling party exercises authority. Trust boundary membership is determined by control of any of the following dimensions:

| Dimension | Description |
|---|---|
| Model weights or fine-tuning | The controlling party authored, modified, or selected the model weights or fine-tuning data the agent runs on |
| System prompt or instruction set | The controlling party authored or can modify the agent's operating instructions at inference time |
| Inference infrastructure | The controlling party owns, operates, or can access the compute on which the agent runs |
| Output logging and routing | The controlling party controls where and how the agent's outputs are recorded and transmitted |

An AI agent is inside a party's trust boundary if that party exercises control over any single dimension above. Partial control of any dimension is sufficient.

**Independent AI Agent Witness**
An AI agent that satisfies all four independence conditions specified in Section 10.4 and therefore MAY serve as an Observation Point in a DKP proof event. Distinguished from an AI agent operating within the Prover's trust boundary by structural properties, not by capability, stated intent, or contractual relationship alone.

**Agentic Proof Event**
A DKP proof event in which the Prover is an AI agent (AUT), one or more Observation Points are AI agents, or both. The DKP Protocol applies without structural modification. Trust boundary separation requirements are as specified in Section 10.4.

---

### 14.4 Trust Boundary Separation Requirements

An AI agent serving as an Observation Point MUST satisfy all four independence conditions:

**IC-001 — Operational Independence**
The AI agent must be deployed, configured, and operated by a party with no financial or reputational interest in the proof outcome. An AI agent operated by the vendor whose product is the AUT is not an independent witness regardless of its instructions, capability, or stated neutrality. An AI agent operated by Nebulonium, Inc. (dba HACKERverse) satisfies this condition for proof events in which HACKERverse is not the Prover.

**IC-002 — Infrastructure Independence**
The AI agent must run on compute infrastructure that the Prover cannot access, modify, or terminate. An AI agent running in the same cloud account, VPC, Kubernetes cluster, or orchestration layer as the AUT does not satisfy this condition regardless of network policy configuration. ArenaTwin's network-isolated digital twin architecture is the reference implementation: the isolated environment cannot reach the Observation Point infrastructure, and the Observation Point infrastructure cannot be modified from within the isolated environment.

**IC-003 — Epistemic Independence**
The AI agent must have no knowledge of the Prover's intended execution outcome before the proof event begins. The NIST Randomness Beacon pre-execution commitment enforces this condition structurally: the Beacon value was not known to any party — including the Observation Point agent — before it was published.

**IC-004 — Instructional Independence**
The AI agent must operate under instructions authored before the proof event that the Prover cannot modify during or after execution. Instructions authored by HACKERverse and locked before proof event initialization satisfy this condition.

An AI agent that fails any single independence condition MUST NOT serve as an Observation Point or Attestation Partner for that proof event. Failure of IC-001 or IC-002 is a permanent disqualification for that proof event. Failure of IC-003 or IC-004 is remediable by resetting the proof event with a new pre-execution commitment.

---

### 14.5 Role Separation in Agentic Proof Events

No single AI agent — and no group of AI agents within the same trust boundary — MAY occupy more than one role in the same proof event.

| Role | Description | Trust Boundary |
|---|---|---|
| **Threat Actor** | The AI agent executing adversarial techniques against the AUT. In HACKERverse deployments: CHOMP. | HACKERverse. Outside Prover. |
| **Agent Under Test (AUT)** | The AI agent whose behavior, capability, or control is being proven. | Prover. |
| **Independent AI Agent Witness** | The AI agent capturing real-time execution telemetry as an Observation Point. Must satisfy IC-001 through IC-004. | Outside both Prover and Threat Actor. |
| **Primary Attestor** | The AI agent or automated service attesting the sealed ProofBundle at T5. In HACKERverse deployments: operated by Nebulonium, Inc. | HACKERverse. Outside Prover. |

CHOMP occupies the Threat Actor role. It is inside HACKERverse's trust boundary, not the Prover's. What separates it from the Independent AI Agent Witness role is not its nature but its role in the proof event lifecycle and whose trust boundary it operates within.

---

### 14.6 Why No Existing AI Governance Framework Closes This Gap

Current AI agent governance and safety frameworks — including AARM, POCI, and vendor-published model cards — rely on one or more of the following mechanisms:

- **Vendor self-attestation:** The organization that built and operates the agent attests to its behavior. Structurally identical to the Self-Attestation Problem in its non-agentic form.
- **Red team reports:** Point-in-time human assessments. Do not produce continuously verifiable proof artifacts. Cannot be queried by Relying Parties in real time.
- **Automated benchmarks:** Executed within the agent developer's infrastructure. Observation Point and Prover are inside the same trust boundary.
- **Audit logs:** Generated by the agent or its operator. Subject to the agentic fabrication risk identified in Section 10.2.

None of these mechanisms produces a pre-committed, independently witnessed, independently attested, continuously queryable proof artifact. DKP does. The structural independence argument applies in the agentic context with greater force than in the vendor product context, because the fabrication risk is higher and the opportunity for human detection is lower.

---

### 14.7 `io.proofprotocol.aut_profile` Extension

The following extension carries agentic proof event metadata. Registered at ProofRegister.com/extensions. MUST be marked INFORMATIONAL unless the Relying Party specifies CRITICAL.

| Payload Field | Type | Description |
|---|---|---|
| `aut_id` | String | Unique identifier of the Agent Under Test |
| `aut_model` | String | Model name and version of the AUT |
| `aut_operator` | String | Identity of the party operating the AUT |
| `aut_instruction_hash` | String | SHA-256 hash of the AUT's system prompt or instruction set at proof event initialization |
| `aut_inference_endpoint` | String | Inference endpoint URI at which the AUT was running during the proof event |
| `threat_actor_id` | String | Identifier of the AI agent or system executing adversarial techniques |
| `witness_agent_id` | String | Identifier of the Independent AI Agent Witness, if applicable |
| `ic_conditions_satisfied` | Array | Independence conditions satisfied: IC-001 through IC-004 |

---

## Section 15 — Prior Art and Category Provenance

Craig Ellrod has been proving system and device behavior under defined test conditions since 2004. The System Under Test (SUT) and Device Under Test (DUT) methodology - documented in Craig's book Technical Marketing - is the foundational prior art from which DKP emerges. The Agent Under Test (AUT) extends this methodology to autonomous AI agents.

- **2004:** SUT/DUT test methodology developed and documented in Technical Marketing
- **2004-2025:** Thirty-plus years of adversarial validation practice across Cisco, Armor Defense, JupiterOne, and Cequence Security
- **May 2025:** HACKERverse® formalizes the Proof Economy category and the Continuous Adversarial Evaluation (CAE) category. DKP Protocol named and architected
- **March 24, 2026:** Gartner releases Adversarial Exposure Validation (AEV) category — ten months after Proof Economy and CAE coinage by HACKERverse®
- **July 4, 2026:** DKP-SPEC-001 v1.1 published. Valid Proof, Extension Framework, Proof Verifier, and Agentic Extension added. Predates POCI Working Draft 0.1 (anticipated August 2026).

---

## Section 16 — Companion Standards

- **Proof of Efficacy (PoE) v0.1** - applies DKP to adversarial security agent validation
- **Proof of Performance (PoP) v0.1** - applies DKP to system performance specification verification

Both standards are published by HACKERverse® under CC BY 4.0.

---

## Section 17 — Certification

The DKP Protocol specification is published under Creative Commons Attribution 4.0 International (CC BY 4.0). Any party may implement, reference, or build upon it with attribution.

Certification against DKP - the right to carry the ProofStamp mark - is retained by HACKERverse®. The protocol is open. The stamp is not.

---

## Contact

Craig Ellrod  
Founder and CEO, NEBULONIUM, Inc. (dba HACKERverse® / World Hacker Games™)  
HACKERverse®.ai | ProofRegister.com | proofprotocol.io  

> *This document may be freely shared, referenced, and built upon with attribution. Certification rights are retained by HACKERverse®.*
