# CAIN Trust Protocol (CAIN-TP) Specification

## 1. Overview
CAIN-TP (Accountability Fabric Protocol) is an industry-standard specification for establishing the cryptographic lineage and accountability of autonomous AI agents. It enables third-party verification of agentic actions without reliance on the underlying platform's internal state.

## 2. Core Primitive: CAIN Action Decision (CAD)
The CAD is a portable, cryptographically signed JSON manifest representing the authorized intent, decision, enforcement, and outcome of an autonomous agent's tool execution.

### CAD Structure (Schema Definition)
[See `platform-gateway/spec/ActionDecision.schema.json`]

## 3. Cryptographic Anchoring
- **Signature Scheme:** CAD manifests must be signed using RS256 (or higher).
- **Public Key Discovery:** CAIN-TP providers must host a public `.well-known/jwks.json` endpoint.
- **Verification:** Verification consists of validating the digital signature against the public key discovered at the provider's JWKS endpoint and validating the CAD content against the `ActionDecision.schema.json`.

## 4. Portability & Independent Verification
The CAD is designed to be portable. Any agent, third-party auditor, or regulatory body can ingest a `CAD` manifest and independently determine:
1. Was the action authorized by policy?
2. Was the action enforced by the gateway?
3. What was the outcome?
4. Is the evidence tampered?

---
*For conformance testing and independent implementation, refer to the reference verification library in the `cli/` repository.*
