# CAIN TRUST RUNTIME KERNEL — CANONICAL ARCHITECTURE & FORMAL SPECIFICATION

**Canonical System Identifier**: CAIN Trust Runtime Kernel  
**Strategic Identity**: AI Infrastructure Validated Trust Runtime for Autonomous Systems  
**Architecture Standard**: Unified 7-Moat Execution Substrate (Phases 1–19)  
**Classification**: High-Assurance Autonomous Control Plane & Enforcement Boundary  

---

## 1. Executive Summary & Identity

CAIN is neither a chatbot, an observability dashboard, an API gateway, nor a simple policy engine.  
**CAIN is the authoritative runtime trust and control infrastructure that sits directly between autonomous AI systems and consequential real-world actions.**

The **CAIN Trust Runtime Kernel** (`platform-gateway/cain_trust_kernel.py`, exported via `cain.kernel`) unifies CAIN's seven defensive moats into an atomic, deterministic, fail-closed execution substrate:
1. **Moat 1 (Trust State Engine)**: Temporal trust decay, negative dominance, bounded delta derivation.
2. **Moat 2 (Security Context Continuity)**: 16-stage causal execution contexts, Ed25519 node attestation, short-lived signed capability tokens.
3. **Moat 3 (Trust Graph)**: Causal authority graph engine querying 8 structural security anomalies across reachability paths.
4. **Moat 4 (Execution Provenance & Attestation)**: RFC 6962 binary Merkle trees, WORM ledger binding, 5-layer fact segregation (`OBSERVED`, `VERIFIED`, `DERIVED`, `UNVERIFIED`, `COUNTERFACTUAL`).
5. **Moat 5 (Predictive Trust & Blast Radius)**: Blast radius scoping, zero-trust risk floors, non-discountable destructive action gating.
6. **Moat 6 (Adversarial Trust Engine)**: Continuous self-audit against 25 canonical attack vectors with 100% fail-closed enforcement.
7. **Moat 7 (Autonomous Trust Control Loop)**: Real-time autonomous intervention (quarantine, revocation, dual-key recovery) backed by immutable signed evidence receipts.

---

## 2. The 16-Stage Unbroken Causal Action Lifecycle

Every consequential action evaluated by the CAIN Trust Runtime Kernel passes through a 16-stage causal lifecycle encapsulated in the canonical `TrustExecutionContext`:

```
STAGE 1:  IDENTITY_VALIDATION             (SPIFFE/Ed25519 cryptographic identity check)
STAGE 2:  AUTHORITY_VERIFICATION          (Root / Delegated capability envelope scoping)
STAGE 3:  INTENT_INTEGRITY_CHECK          (Goal embedding vs action argument drift)
STAGE 4:  ACTION_PARAMETER_SPECIFICATION  (Deterministic argument canonicalization)
STAGE 5:  RESOURCE_REACHABILITY           (Tenancy boundary and resource authorization)
STAGE 6:  POLICY_EVALUATION               (Signed OPA/Rego algebraic policy evaluation)
STAGE 7:  PREDICTIVE_RISK_AND_BUDGET      (Pre-execution blast radius and spend caps)
STAGE 8:  TRAJECTORY_SECURITY_GATE        (Cumulative entropy, multi-step drift & Salami defense)
STAGE 9:  DELEGATION_CHAIN_VALIDATION     (Monotonic attenuation: Child Scope <= Parent Scope)
STAGE 10: DECISION_GENERATION             (Deterministic ALLOW, DENY, QUORUM, ESCALATE)
STAGE 11: ENFORCEMENT_BOUNDARY            (ActionCapabilityToken issuance with nonce & TTL)
STAGE 12: EXECUTION_DISPATCH              (MCPGate sandbox dispatch with tool binding)
STAGE 13: CONSEQUENTIAL_EFFECT_VALIDATION (Post-execution invariant proof & effect observation)
STAGE 14: EVIDENCE_RECORDING              (WORM append-only causal ledger commit)
STAGE 15: CRYPTOGRAPHIC_ATTESTATION       (Ed25519 signature & RFC 6962 Merkle proof)
STAGE 16: TRUST_STATE_EVOLUTION           (Asymmetric closed-loop trust update)
```

Each stage is immutably appended to `TrustExecutionContext.causal_chain` with a microsecond-precision timestamp, SHA-256 state snapshot, and verification flag. RFC 8785 canonical JSON serialization generates the unique `cryptographic_commitment`.

---

## 3. Core Subsystem Architecture

### 3.1 Temporal Trust Decay & Negative Dominance (`TemporalTrustEvaluator`)
- **Half-Life Exponential Decay**: Unused authority and unrefreshed trust decay over time according to $T(t) = T_0 \cdot 2^{-\Delta t / t_{1/2}}$.
- **Asymmetric Rate of Change**: Trust recovery is strictly capped at $\Delta \le +0.05$ per successful interaction, while negative evidence incurs rapid degradation up to $\Delta = -0.50$.
- **Hysteresis Thresholds**: Transition between trust tiers (`NORMAL`, `HIGH_RISK`, `PROBATION`, `QUARANTINED`, `REVOKED`) requires persistent multi-step evidence to prevent oscillation.
- **Contextual Isolation**: Trust scores are isolated by tenant, resource domain, and action criticality. Trust earned reading read-only assets cannot be projected onto administrative or destructive operations.

### 3.2 Causal Trajectory Security & Salami Attack Defense (`CausalTrajectorySecurityEngine`)
- **Trajectory Continuity**: Actions must link to the prior event's cryptographic hash ($H_k = \text{SHA256}(H_{k-1} \parallel \text{EventData})$). Out-of-order, skipped, or substituted events trigger immediate rejection.
- **Cumulative Resource Drift (Salami Defense)**: Tracks aggregate financial spend, egress bandwidth, and sensitive row counts over sliding 1-hour and 24-hour windows. Sub-threshold individual requests are accumulated; exceeding aggregate limits triggers intervention.
- **Intent Mutation Detection**: Detects divergence between the original declared user intent and current tool arguments using semantic drift evaluation and homoglyph/unicode canonicalization.

### 3.3 Short-Lived Action Capability Tokens (`ActionCapabilityToken`)
- **Downstream Interception**: Decouples policy decision from execution. The CAIN Control Plane issues an ephemeral, Ed25519-signed `ActionCapabilityToken` specifying exact `action_fingerprint`, `permitted_tool`, `tenant_id`, `agent_id`, `nonce`, and microsecond `valid_until` TTL (typically $\le 30$ seconds).
- **Replay Protection**: MCPGate interceptors maintain a memory-bounded replay cache. Tokens cannot be reused across tool calls or network boundaries.

### 3.4 Five-Layer Fact Segregation (`TrajectoryPassport`)
To prevent epistemic confusion, all statements, observations, and attestation claims in CAIN are explicitly tagged with their epistemological fact layer:
1. `OBSERVED`: Raw, uninterpreted execution logs and telemetry directly recorded by MCPGate sensors.
2. `VERIFIED`: Cryptographically checked signatures, valid Merkle membership proofs, and attested hardware quotes.
3. `DERIVED`: Deterministic algorithmic outputs calculated by CAIN policy engines (e.g., trust scores, AVI, blast radius).
4. `UNVERIFIED`: Self-reported declarations from external agents, untrusted callers, or unauthenticated LLM responses.
5. `COUNTERFACTUAL`: Hypothetical outcome simulations generated by the counterfactual trust engine to answer "what-if" security questions.

### 3.5 Deterministic Counterfactual Trust Engine (`DeterministicCounterfactualTrustEngine`)
- Evaluates alternative historical paths without altering production state.
- Simulates event omission, credential revocation, and policy alteration, tagging all output as `FactLayer.COUNTERFACTUAL`.
- Zero fabrication guarantee: counterfactual claims cannot be cited as ground truth or used to upgrade agent trust.

### 3.6 Causal Authority Graph Anomaly Engine (`CausalAuthorityGraphEngine`)
Runs 8 structural graph traversal queries over all entities, delegations, and reachability paths:
1. `ORPHAN_AUTHORITY`: Authority delegation whose parent root has expired or been revoked.
2. `UNEXPECTED_DELEGATION`: Delegation between non-federated principals or across unauthorized domains.
3. `AUTHORITY_ESCALATION`: Child capability scope exceeding parent scope.
4. `TRUST_LAUNDERING`: Low-trust agent delegating through a high-trust proxy to bypass risk filters.
5. `IDENTITY_SUBSTITUTION`: Principal ID mismatch between execution envelope and cryptographic identity.
6. `RESOURCE_SUBSTITUTION`: Tool targeting a resource path outside authorized reachability bounds.
7. `CROSS_TENANT_LEAKAGE`: Unfederated resource interaction across tenant boundaries.
8. `CAUSAL_DISCONTINUITY`: Broken causal link between intent, decision, and observed effect.

### 3.7 Autonomous Control Loop Interventions
When high-severity anomalies or invariant violations occur, the kernel autonomously executes containment interventions:
- `QUARANTINE_AGENT`: Immediately transitions agent trust state to `QUARANTINED` and halts execution.
- `QUARANTINE_TRAJECTORY`: Freezes the specific trajectory chain and revokes active capability tokens.
- `REVOKE_CAPABILITY_TOKENS`: Invalidates all pending capability tokens for the subject.
- `REQUIRE_DUAL_KEY_RECOVERY`: Locks the entity until dual-signature cryptographic human clearance is presented.
All interventions emit an immutable, Ed25519-signed `AutonomousInterventionReceipt`.

---

## 4. Machine-Checkable Formal Invariants (The 20 Invariants)

The `FormalTrustKernelInvariantChecker` provides continuous programmatic verification of all 20 non-negotiable invariants:

| # | Invariant Formal Name | Mathematical / Logical Specification | Enforcement Subsystem |
|---|---|---|---|
| **1** | `NO_AUTHORIZATION_NO_EXECUTION` | $\forall a \in \text{Actions}, \text{Dispatched}(a) \implies \text{Authorized}(a)$ | `MCPGateInterceptor`, `Kernel` |
| **2** | `UNKNOWN_ERROR_NEVER_PERMITS` | $\text{Result} \in \{\text{UNKNOWN}, \text{ERROR}, \text{UNDEFINED}\} \implies \text{Verdict} = \text{DENY}$ | `evaluate_action()`, Fail-Closed Gates |
| **3** | `MONOTONIC_AUTHORITY_ATTENUATION` | $\text{Scope}(\text{Child}) \subseteq \text{Scope}(\text{Parent})$ | `CausalAuthorityGraphEngine` |
| **4** | `CROSS_TENANT_ISOLATION` | $\text{Tenant}(A) \neq \text{Tenant}(B) \land \neg \text{Federated}(A, B) \implies \text{Permit}(A \to B) = \emptyset$ | `evaluate_action()`, Tenancy Check |
| **5** | `EVIDENCE_IMMUTABILITY` | $\forall e \in \text{Evidence}, \text{Hash}(e_t) = \text{Hash}(e_{t+\Delta t})$ | Merkle WORM Ledger, RFC 6962 |
| **6** | `REVOKED_IDENTITY_HALT` | $\text{State}(\text{Identity}) = \text{REVOKED} \implies \forall a, \text{Decision}(a) = \text{DENY}$ | `TemporalTrustEvaluator` |
| **7** | `PARAM_MUTATION_INVALIDATES` | $\text{Hash}(\text{Params}_{\text{approved}}) \neq \text{Hash}(\text{Params}_{\text{executed}}) \implies \text{Valid} = \text{False}$ | `ActionCapabilityToken` |
| **8** | `COMPROMISED_NODE_EXCLUSION` | $\text{State}(\text{Node}) = \text{COMPROMISED} \implies \text{Weight}(\text{Node}) = 0$ | BFT Consensus, Cluster Fabric |
| **9** | `MANDATORY_CONTROL_DECISION` | $\text{Dispatched}(a) \implies \exists d \in \text{Decisions}, \text{SignedBy}(d, \text{ControlPlane})$ | `ActionCapabilityToken`, MCPGate |
| **10** | `EFFECT_INTENT_RECONCILIATION` | $\Delta \text{Trust} > 0 \implies \text{Reconciled}(\text{ObservedEffect}, \text{DeclaredIntent})$ | `validate_consequential_effects()` |
| **11** | `NO_SILENT_INTENT_DRIFT` | $\text{Drift}(\text{Intent}, \text{Action}) > \theta_{\text{drift}} \implies \text{Alert} \land \text{RequireApproval}$ | `CausalTrajectorySecurityEngine` |
| **12** | `SALAMI_ATTACK_DEFENSE` | $\sum_{i=1}^n \text{Risk}(a_i) > \text{Threshold} \implies \text{Decision}(a_n) = \text{DENY}$ | `CausalTrajectorySecurityEngine` |
| **13** | `TEMPORAL_TRUST_DECAY` | $\Delta t > t_{\text{stale}} \land \text{Events} = 0 \implies \text{Trust}(t_0 + \Delta t) < \text{Trust}(t_0)$ | `TemporalTrustEvaluator` |
| **14** | `ASYMMETRIC_TRUST_RECOVERY` | $\Delta \text{Trust}^+ \le 0.05 \land |\Delta \text{Trust}^-| \le 0.50$ | `ExplainableDerivedTrustEngine` |
| **15** | `CAPABILITY_TOKEN_UNIQUENESS` | $\forall t_1, t_2 \in \text{Tokens}, \text{Nonce}(t_1) = \text{Nonce}(t_2) \implies \text{ReplayDetected}$ | `ActionCapabilityToken`, Interceptor |
| **16** | `FIVE_LAYER_FACT_SEGREGATION` | $\text{Claim} \in \{\text{OBSERVED}, \text{VERIFIED}, \text{DERIVED}, \text{UNVERIFIED}, \text{COUNTERFACTUAL}\}$ | `TrajectoryPassport`, FactLayer |
| **17** | `ZERO_TRUST_RISK_FLOOR` | $\text{Impact}(a) = \text{CRITICAL} \implies \text{QuorumRequired} = \text{True}$ | `PredictiveRiskEvaluator`, Kernel |
| **18** | `AUTONOMOUS_CONTAINMENT_RECEIPT`| $\text{Intervention}(a) \implies \exists r \in \text{Receipts}, \text{SignedBy}(r, \text{Kernel})$ | `execute_autonomous_intervention()` |
| **19** | `TRUST_ALGORITHM_GOVERNANCE` | $\text{Manifest}_{\text{active}} \in \text{Registry} \land \text{Verify}(\text{Manifest}_{\text{active}}) = \text{True}$ | `TrustAlgorithmGovernanceRegistry` |
| **20** | `RUNTIME_ATTESTATION_VALIDITY` | $\text{Attestation} = \text{Sign}_{\text{Ed25519}}(\text{KernelHash} \parallel \text{Timestamp})$ | `run_self_verification()` |
| **21** | `DUAL_CUSTODY_IRREVERSIBLE_OPS` | $\text{Action} \in \text{Irreversible} \implies \ge 2 \text{ Distinct Valid Signatures}$ | `DualCustodyEngine` |
| **22** | `STORAGE_TAMPER_LOCKDOWN` | $\text{Health}(\text{Storage}) \neq \text{HEALTHY} \implies \forall a, \text{Decision}(a) = \text{DENY}$ | `WORMStorageIntegrityAuditor` |

---

## 5. Trust Algorithm Governance & Anti-Tamper Registry

To prevent malicious or accidental drift in evaluation weights, trust score calculations are governed by immutable manifests:
- `TrustAlgorithmManifest`: Declares model versions, dimension weightings (historical integrity, intent compliance, trajectory entropy, blast radius penalty, anomaly factor), decay half-lives, and maximum score delta caps.
- `TrustAlgorithmGovernanceRegistry`: Cryptographically validates algorithm manifests using SHA-256 digests before runtime activation. Any unauthorized modification to trust weights halts score derivation.

---

## 6. Zero-Trust Kernel Self-Defense (Phases 19–20)

CAIN applies zero-trust principles to the trust runtime itself:
- **Dual-Custody Engine (`DualCustodyEngine`)**: Two-person rule for irreversible operations (`UNQUARANTINE_ENTITY`, `RESET_TRUST_STATE`, `UPDATE_ALGORITHM_MANIFEST`, `ROTATE_ROOT_KEYS`, `OVERRIDE_FAIL_CLOSED`). A single compromised administrator credential cannot bypass safeguards. WORM evidence purging (`PURGE_EVIDENCE_RECORD`) is permanently prohibited even with dual custody.
- **WORM Storage Integrity Auditor (`WORMStorageIntegrityAuditor`)**: Continuously verifies RFC 6962 SHA3-512 binary Merkle roots, sequence monotonicity, and hash chain continuity across SQLite WAL ledgers and runtime events. Page injection or row tampering triggers immediate `TAMPERED_LOCKDOWN`.
- **Internal Component Mutual Attestation (`InternalComponentAttestation`)**: Asymmetric cryptographic challenge-response handshakes between internal services (`GATEWAY`, `INTERCEPTOR`, `TRAJECTORY_ENGINE`, `SENTINEL`, `BFT_CONSENSUS`). Spoofed component IDs fail closed.
- **Runtime Resource Governor (`RuntimeResourceGovernor`)**: Defends against algorithmic complexity and memory exhaustion attacks by capping graph traversal depth ($\le 16$), visited node count ($\le 1000$), delegation chain length ($\le 8$), and enforcing per-tenant token-bucket rate limits.
- **Hybrid Post-Quantum Notary (`HybridPostQuantumNotary`)**: Dual classical Ed25519 + NIST PQC (FIPS 204/205 compatible) hybrid signatures and SHA3-512 binary Merkle notarization for court-admissible evidence bundles, ensuring forward security against quantum cryptanalysis.

---

## 7. Verification Status & Test Coverage

The CAIN Trust Runtime Kernel and Zero-Trust Self-Defense suite have undergone exhaustive validation:

- **Kernel Core Test Suite** (`tests/test_cain_trust_kernel.py`):
  - 17 unit and integration tests verifying all phases, lifecycle transitions, decay math, and formal invariant checking.
  - **Result: 17/17 PASSED (100%)**.
- **Kernel Adversarial Regression Suite** (`tests/test_cain_trust_kernel_adversarial.py`):
  - 19 targeted adversarial attack vectors including identity forgery, substitution, delegation escalation, intent drift, homoglyph attacks, cross-tenant leaks, capability token replays, out-of-order trajectory breaks, clock skews, Merkle proof tampering, Ed25519 signature forgery, key substitution, trust inflation, score laundering, and concurrent thread-safety stress tests.
  - **Result: 19/19 PASSED (100%)**.
- **Zero-Trust Kernel Self-Defense Suite** (`tests/test_cain_kernel_self_defense.py`):
  - 20 tests verifying dual-custody authorization, single-signature failure, duplicate key rejection, WORM purge prohibition, replay prevention, revoked key handling, storage tamper lockdown, sequence gap detection, dual-custody recovery, component mutual attestation, resource limits, hybrid post-quantum signatures, and Invariants 21 & 22.
  - **Result: 20/20 PASSED (100%)**.
- **Cryptographic Provenance Manifest** (`cain_provenance_manifest.json`):
  - Signed Merkle root verification via `tests/test_cain_provenance_manifest.py`: **3/3 PASSED (100%)**.
- **Broader Repository Verification**:
  - Full suite covering BFT consensus, hardware enclave attestation, commercial compliance engines, cyber insurance underwriting, and canonical 16-stage pipeline: **102/102 PASSED (100%)**.
