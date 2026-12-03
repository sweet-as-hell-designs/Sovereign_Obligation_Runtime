# Sovereign Obligation Runtime 

# By Adam James Whitney / Sweet As Hell Designs

**Hardware-Rooted Identity, Bilateral Obligation Contracts, and Non-Destructive Causal State Execution**

## Overview

The **Sovereign Obligation Runtime** is a systems architecture designed to replace outsourced cloud identity brokers, asymmetric Zero Trust proxy tunnels, statically compiled environment bindings, and destructive in-place binary mutation with an end-to-end, owner-controlled runtime.

By anchoring cryptographic authority directly on the **owner's physical hardware** (TPM 2.0 / HSM), every network interaction is governed by symmetric, runtime-verified obligation contracts and recorded as immutable, causally ordered state transitions.

---

## Core System Design

### 1. Owner-Anchored Sovereign Identity
* **Hardware Root of Trust:** Master cryptographic keys are generated and sealed inside the owner's physical TPM/HSM—never held by external identity providers or DNS registrars.
* **Legal & Physical Location Binding:** Root keys are bound to government-backed Verifiable Credentials (e.g., eIDAS 2.0 / ISO 18013-5 mDL) and cryptographic proximity/location attestations.
* **Ephemeral Client Viewports:** Connecting user devices operate as untrusted, zero-install terminals rendering just-in-time (JIT) DOM interfaces from signed state payloads without retaining custody of root keys.

### 2. Bilateral Obligation Contracts
* **Symmetric Verification:** Connections reject one-sided bearer tokens and third-party proxy tunnels in favor of mutual cryptographic handshakes (Noise Protocol / DIDComm over key-addressed transports).
* **Linear Logic & Session Types:** Capabilities are modeled as consumable linear resources bound to the current state hash, platform attestation, and spatial constraints.
* **Deterministic Termination:** If either peer deviates from the active obligation contract mid-session, the cryptographic ratchet terminates the connection immediately at the transport layer.

### 3. Compilation-Free JIT Graph Execution
* **Content-Addressed Logic:** Executable logic and UI components are addressed by the cryptographic hash of their Abstract Syntax Tree (AST) rather than static filesystem paths or hardcoded tenant/domain configurations.
* **Interaction Net Reduction:** Runtime evaluation proceeds via local, asynchronous graph rewriting rules with runtime capability injection from hardware memory—eliminating static rebuild pipelines and legacy configuration trees.

### 4. Non-Destructive Causal State Accumulation
* **Conservation of State:** Avoiding destructive in-place memory overwrites (aligned with Landauer's principle), state evolves strictly through reversible, append-only transformations.
* **Merkle-DAG Provenance:** Proposed "potential events" are co-signed by obligated peers and appended to a hash-chained Merkle Directed Acyclic Graph, preserving complete causal lineage across disconnected nodes.

---

## Repository Contents

* `sovereign-obligation-runtime-whitepaper.tex` — LaTeX source for the formal architectural white paper.
* `sovereign-obligation-runtime-whitepaper.pdf` — Compiled PDF edition of the white paper.
* `Sovereign-digital-identity-full-system-declaration.pdf` - (Adam James Whitney's) non-logged-in Google Search AI Mode Origin Thread 
* `README.md` — System design specification and contributor obligations.

---

## Contribution Obligations

Contributions to this specification and reference runtime are governed by strict **Bilateral Architectural Obligations** to preserve system sovereignty and mathematical integrity:

1. **Zero Outsourced Control Planes:** Pull requests must not introduce dependencies on centralized identity brokers, external DNS-coupled authentication, or third-party telemetry/proxy middleboxes.
2. **Hardware-Rooted Key Custody:** All cryptographic identity and capability signing primitives must support hardware-backed key isolation (TPM 2.0 / CNG / HSM) on the owner's host.
3. **Symmetric Protocol Accountability:** Any proposed transport or session extension must enforce mutual authentication and bidirectional policy verification; one-sided trust assumptions will be rejected.
4. **Non-Destructive State Transitions:** State mutations must be expressed as verifiable, append-only causal events (Merkle-DAG / CRDT) with deterministic replay and zero silent data erasure.
5. **Identity-Agnostic Artifacts:** Code and templates must remain free of hardcoded tenant identifiers, static environment domains, or legacy configuration hierarchies.
6. **Cryptographic Attribution:** All commits and proposed specification amendments must be cryptographically signed by the contributor's keypair and accompanied by formal invariant or property-based verification tests.
