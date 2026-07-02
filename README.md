# Defensible Knowledge Proof (DKP) Protocol

## Cryptographic Proof Framework for Independently Verifiable Execution Event Validation

**Version:** 1.0 - Public Specification  
**Issued by:** HACKERverse® / Nebulonium, Inc.  
**Author:** Craig Ellrod, Founder & CEO  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)  
**Specification URI:** proofprotocol.io  

---

## Overview

The Defensible Knowledge Proof (DKP) Protocol is a domain-agnostic cryptographic proof framework that produces corroborated Proof Constructs - as distinguished from evidence artifacts - demonstrating that execution events occurred under pre-committed, independently verifiable conditions.

A **Proof Construct** is the convergence of independently witnessed execution evidence and independently attested corroboration from sources outside any single organizational trust boundary, structured such that fabrication requires the simultaneous compromise of structurally independent systems and institutional parties.

DKP is the underlying protocol for two companion standards:

- **Proof of Efficacy (PoE)** - did the security agent work under adversarial conditions?
- **Proof of Performance (PoP)** - did the system meet its performance specification under operational conditions?

---

## The Problem DKP Solves

Every vendor attests to the efficacy of its own product. The vendor builds the product, runs the tests, interprets the results, and authors the report. The buyer receives a claim. There is no structural mechanism by which the buyer can independently verify whether that claim reflects what the product actually does under real conditions.

This is the **Self-Attestation Problem**: the party with the greatest interest in a favorable outcome is the sole author of the evidence for that outcome.

Existing validation approaches produce **evidence artifacts**: records claiming that an event occurred, produced and sealed within a single organizational trust boundary, however cryptographically strong the sealing mechanism. Evidence can be fabricated. Evidence can be authored after the fact. A cryptographic hash only seals the misread.

DKP produces **Proof Constructs**. The distinction is structural: a Proof Construct requires the convergence of independently witnessed, independently attested records from sources that could not have been simultaneously compromised or fabricated without detection. No existing validation framework produces proof in this sense. DKP does.

---

## Architecture

The DKP Protocol operates on a layered architecture:

- **Proof Orchestration Layer (Arena7)** - manages proof event lifecycle
- **Isolated Execution Environment (ArenaTwin)** - dynamically instantiated digital twin of the target system, provisioned per proof event, destroyed upon completion
- **Observation and Evidence Collection Layer** - captures execution telemetry from Observation Points outside the prover system's organizational trust boundary
- **Threat Intelligence Pipeline** - maps execution events to adversarial technique taxonomies
- **Proof Artifact Generation and Sealing Layer** - produces DKP ProofBundles and commits them to ProofRegister/ProofChain
- **Primary Attestor Service** - deployed outside the prover system's organizational trust boundary, attests every sealed ProofBundle at T5 completion
- **Attestation Partner Framework** - extensible registry enabling independent institutional parties to register attestations against sealed ProofBundles

---

## Definitions

| Term | Definition |
|------|------------|
| Defensible Knowledge Proof (DKP) | A corroborated Proof Construct comprising: a cryptographically sealed execution evidence record produced under pre-committed, independently verifiable conditions; convergent attestation from at least one structurally independent Observation Point; a mandatory attestation from the Primary Attestor at seal time; and optionally, additional attestations from independent Attestation Partners. |
| Proof Construct | The convergence of independently witnessed execution evidence and independently attested corroboration from sources outside any single organizational trust boundary. Fabrication requires the simultaneous compromise of structurally independent systems and institutional parties. Distinguished from an evidence artifact in that evidence originates within a single trust boundary. |
| Evidence Artifact | A record claiming that an execution event occurred, produced and sealed within a single organizational trust boundary. Does not constitute a Proof Construct regardless of the strength of the sealing mechanism. |
| Pre-Execution Commitment | A cryptographic hash of execution parameters - technique identifier, target environment configuration hash, expected behavioral outcome, execution timestamp, and an External Randomness Source value - generated and signed before execution begins. Cannot be altered post-execution without detection. |
| External Randomness Source | A publicly verifiable, timestamped external entropy source independent of the prover system. Used to anchor the pre-execution commitment such that the commitment cannot be retroactively fabricated. The NIST Randomness Beacon is the reference implementation. |
| Commitment Hash | The cryptographic hash constituting the pre-execution commitment record. Generated before execution begins. Signed by the prover system. |
| ArenaTwin | A dynamically instantiated isolated digital twin of the target system, deployed from a reproducible infrastructure-as-code template, isolated at the network level from production systems, and destroyed after proof completion with destruction confirmation recorded in the DKP ProofBundle. |
| Observation Point | An independent evidence capture mechanism deployed outside the prover system's organizational trust boundary. The prover cannot author, modify, or suppress evidence captured by an Observation Point. |
| Primary Attestor | A structurally independent attestation authority deployed outside the prover system's organizational trust boundary. Ships as a mandatory base component of every DKP deployment. Automatically attests every sealed DKP ProofBundle at T5 completion. In a base HACKERverse® deployment, operated by NEBULONIUM, Inc. (dba HACKERverse®). Closes the Self-Attestation Problem at the base deployment level. |
| Attestation Partner | Any independent institutional party - including insurers, auditors, regulators, legal counsel, and certification bodies - that independently reviews a sealed DKP ProofBundle and registers a signed attestation in the Attestation Registry via the Attestation Partner API. |
| Attestation Registry | A structured component of the DKP ProofBundle recording attestations from the Primary Attestor and any enrolled Attestation Partners. Initialized at seal time. Extensible over the lifetime of the ProofBundle. |
| DKP ProofBundle | The sealed, immutable artifact constituting the Proof Construct. Comprises execution evidence fields and an Attestation Registry initialized at seal time with the Primary Attestor attestation. |
| ProofRegister | The HACKERverse® public registry of sealed DKP ProofBundles. Publicly queryable. Contains only cryptographic hash values - no raw evidence data exposed publicly. Live at ProofRegister.com. |
| ProofVault | The HACKERverse® private, offline store of corroborating evidence for each DKP tier. Contains raw execution logs, witness signatures, analyst reports, and all supporting artifacts. Access-controlled. Produced on demand for audit, litigation, or regulatory review. |
| ProofChain | A sequential linked chain of DKP ProofBundles, each containing the seal_hash of the preceding bundle. Alteration of any artifact in the chain invalidates all subsequent artifacts. |
| ProofStamp | The HACKERverse® certification mark issued upon successful completion of a DKP pipeline. Functions as a verifiable credential anchored in ProofRegister. |
| Proof Correlation Identifier (PCID) | A globally unique identifier for a DKP proof event, derived as a hash of the execution payload, the External Randomness Source output, and the custodian identity using SHA-256. HACKERverse® operates as the independent custodian in the PCID architecture. |
| Proof Efficacy Score (PES) | A derived metric computed from the corroboration tier, control outcome, evidence completeness, and Attestation Registry depth. Provides a normalized measure of proof grade suitable for comparison across proof events and reporting to relying parties. |
| Control Outcome | A discrete classification of security control behavior: DETECTED, BLOCKED, EVADED, PARTIAL, or ERROR. |

---

## The Five-Tier Corroboration Model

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

## Pre-Execution Commitment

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

## Attestation Architecture: From Evidence to Proof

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

## DKP ProofBundle Format

| Field | Description |
|-------|-------------|
| proof_id | Globally unique identifier for this proof event |
| commitment_hash | Pre-execution Commitment Hash |
| randomness_source_value | External Randomness Source output used in commitment |
| technique_id | Execution technique identifier |
| target_env_hash | Hash of execution environment configuration |
| execution_start_ts | ISO 8601 timestamp of execution start |
| execution_end_ts | ISO 8601 timestamp of execution completion |
| control_outcome | DETECTED \| BLOCKED \| EVADED \| PARTIAL \| ERROR |
| evidence_bundle | Array of signed evidence records from each independent Observation Point |
| corroboration_tier | T1-T5 tier assignment |
| environment_destruction_confirmation | Signed confirmation of execution environment destruction upon proof completion |
| pes_score | Proof Efficacy Score |
| seal_hash | Cryptographic hash of all preceding fields |
| seal_signature | Digital signature over seal_hash |
| chain_prev_hash | Hash of preceding DKP ProofBundle in ProofChain (null if first) |
| attestation_registry | Array of Attestation Registry entries |

---

## Attestation Registry Entry Format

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

## Zero-Knowledge Proofs: Where They Fall Short

Zero-Knowledge Proofs (ZKPs) are mathematically powerful. They are not a substitute for DKP.

A ZKP verifies the seal. It proves that a computation was performed correctly without revealing the inputs. It cannot tell you what happened underneath the seal.

DKP verifies what happened underneath the seal. It proves that a real-world execution event occurred, under adversarial conditions, at a specific point in time, witnessed by structurally independent parties, before the outcome was known.

The distinction is structural:

- A ZKP proves a mathematical statement about data. It cannot prove that a firewall blocked an attack, because an attack is a real-world event, not a mathematical proposition.
- A ZKP has no independent attestation layer. No structurally independent party witnesses or attests the real-world event the ZKP purports to prove.
- A ZKP requires trusted setup parameters or trusted verifiers in most practical implementations, relocating rather than eliminating the trust problem.
- A ZKP produces mathematical certainty about logical propositions. DKP produces institutional proof of real-world execution events.

ZKP and DKP are not competing approaches. ZKP seals the record. DKP proves what the record contains is true. A ZKP applied to a fabricated log produces a mathematically valid proof of a false claim. DKP's pre-execution commitment, independent Observation Points, and mandatory Primary Attestor attestation make the fabrication of the underlying record structurally infeasible before the ZKP is ever applied.

In short: ZKP verifies the seal. DKP verifies what happened underneath it.



The DKP Protocol produces Proof Constructs rather than evidence artifacts through five structural properties:

- The prover cannot author the Observation Point evidence - it is captured by parties outside the prover's trust boundary
- The prover cannot author the Primary Attestor attestation - it is generated by a structurally independent party
- The prover cannot author additional Attestation Partner attestations - each is generated independently
- Fabricating a Proof Construct requires the simultaneous compromise of the prover system, at least one independent Observation Point, the Primary Attestor, and every enrolled Attestation Partner - a combinatorial infeasibility that increases with each additional attestation
- The convergent, real-time queryability of independent attestations means fabrication cannot be retroactive

These structural properties produce a standard of proof that satisfies the convergent-testimony model used in legal, regulatory, and insurance proceedings.

---

## Prior Art and Category Provenance

Craig Ellrod has been proving system and device behavior under defined test conditions since 2004. The System Under Test (SUT) and Device Under Test (DUT) methodology - documented in Craig's book Technical Marketing - is the foundational prior art from which DKP emerges.

- **2004:** SUT/DUT test methodology developed and documented in Technical Marketing
- **2004-2025:** Thirty-plus years of adversarial validation practice across Cisco, Armor Defense, JupiterOne, and Cequence Security
- **May 2025:** HACKERverse® formalizes the Proof Economy category and the Continuous Adversarial Evaluation (CAE) category. DKP Protocol named and architected
- **March 24, 2026:** Gartner releases Adversarial Exposure Validation (AEV) category - ten months after Proof Economy and CAE coinage by HACKERverse®

---

## Companion Standards

- **Proof of Efficacy (PoE) v0.1** - applies DKP to adversarial security agent validation
- **Proof of Performance (PoP) v0.1** - applies DKP to system performance specification verification

Both standards are published by HACKERverse® under CC BY 4.0.

---

## Certification

The DKP Protocol specification is published under Creative Commons Attribution 4.0 International (CC BY 4.0). Any party may implement, reference, or build upon it with attribution.

Certification against DKP - the right to carry the ProofStamp mark - is retained by HACKERverse®. The protocol is open. The stamp is not.

---

## Contact

Craig Ellrod  
Founder and CEO, NEBULONIUM, Inc. (dba HACKERverse® / World Hacker Games™)  
HACKERverse®.ai | ProofRegister.com | proofprotocol.io  

> *This document may be freely shared, referenced, and built upon with attribution. Certification rights are retained by HACKERverse®.*
