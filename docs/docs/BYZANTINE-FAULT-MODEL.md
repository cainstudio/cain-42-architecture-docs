"""
CAIN Byzantine Fault Model - Production Specification
================================================

EXACT CLAIMS: What CAIN tolerates and what it does NOT tolerate.

Version: 1.0.0
Date: 2026-09-11

================================================================================
BYZANTINE FAULT MODEL
================================================================================

CAIN's Byzantine Fault Tolerance (BFT) is based on the following theorem:

THEOREM: In a system of N nodes, CAIN can tolerate F Byzantine (malicious)
nodes where N >= 3F + 1.

PROOF SKETCH:
- With N=4, F=1: Need 3 honest nodes (quorum = 2F+1 = 3)
- Byzantine node cannot forge messages from honest nodes
- Median of values from honest nodes is the correct value
- With 4 nodes: sorted values [v1, v2, v3, v4], median = (v2+v3)/2
- Byzantine can vote any value, but median of honest nodes is preserved

================================================================================
EXACT CLUSTER CONFIGURATIONS
================================================================================

| F (Byzantine) | N (Total) | Quorum (2F+1) | Notes |
|---------------|-----------|---------------|-------|
| 0 | 3 | 3 | No BFT, crash-only |
| 1 | 4 | 3 | Tolerates 1 Byzantine |
| 2 | 7 | 5 | Tolerates 2 Byzantine |

RECOMMENDED PRODUCTION: N=4, F=1 (minimum for BFT)

================================================================================
QUORUM RULES
================================================================================

1. STRONG QUORUM: For trust STATE CHANGES (transition, promotion, quarantine)
   - Requires: 2F+1 nodes agreement
   - Example: With F=1, need 3/4 nodes to agree

2. WEAK QUORUM: For trust EVALUATION (reading current trust)
   - Requires: F+1 nodes agreement
   - Example: With F=1, need 2/4 nodes

3. BYZANTINE VOTING: For conflict resolution
   - Median of all values when quorum not reached
   - Assumes at least F+1 honest nodes in cluster

================================================================================
NETWORK ASSUMPTIONS
================================================================================

CAIN assumes:
1. Point-to-point channels (no broadcast)
2. Authenticated channels (mTLS)
3. Messages can be lost, delayed, reordered
4. Messages can be corrupted (detected via checksum)
5. Messages can be withheld by Byzantine nodes

CAIN does NOT assume:
1. Synchronous communication
2. Message delivery guarantees
3. Global broadcast
4. Honest majority in partial partition

================================================================================
PARTITION BEHAVIOR
================================================================================

CASE 1: Partition of size >= 2F+1
-----------------------------------
Behavior: SUBMIT to partition
- Partition can continue making decisions
- Other partition is unavailable
- When healed, nodes reconcile via CRDT

CASE 2: Partition of size < 2F+1
----------------------------------
Behavior: FAIL CLOSED (no decisions)
- Partition cannot form quorum
- No trust changes are executed
- Existing trust state preserved
- When healed, nodes reconcile

CASE 3: No partition
---------------------
Behavior: Normal operation
- All 3F+1 nodes participate
- Byzantine nodes can be detected via quorum disagreement

================================================================================
WHAT CAIN TOLERATES
================================================================================

TOLERATED (Tested):
1. Single Byzantine node claiming false trust values
2. Byzantine node sending contradictory messages
3. Byzantine node withholding messages
4. Byzantine node equivocating (saying different things to different nodes)
5. Network partitions lasting up to 5 minutes
6. Message reordering (vector clocks handle this)
7. Duplicate messages (nonce detection)
8. Stale state (version comparison)

================================================================================
WHAT CAIN DOES NOT TOLERATE
================================================================================

NOT TOLERATED (Out of Scope or Not Implemented):
1. Sybil attacks (malicious node claiming multiple identities)
   - MITIGATION: Node identity requires PKI/certificate authority
2. Eclipse attacks (isolating honest nodes)
   - MITIGATION: Requires network-level defenses
3. Collusion of F+1 or more Byzantine nodes
   - If F+1 nodes collude, they can make arbitrary decisions
4. Long-running network partitions (>5 minutes)
   - State may become stale, requires manual intervention
5. Hardware security module (HSM) compromise
   - Private key theft allows node impersonation
6. Database corruption beyond CRDT recovery
   - Partial database failure may lose recent updates
7. Timing attacks on random number generation
   - Requires cryptographic RNG

================================================================================
COLLUSION BEHAVIOR
================================================================================

F+1 Colluding Byzantine Nodes:
- Can form their own quorum
- Can make arbitrary trust decisions
- Cannot forge messages from honest nodes
- DETECTION: Quorum of honest nodes will disagree

F Colluding Byzantine Nodes:
- Cannot form quorum alone
- Can slow down decisions
- Cannot force incorrect trust values past honest quorum
- DETECTION: Vote disagreement triggers alert

================================================================================
EQUIVOCATION BEHAVIOR
================================================================================

Scenario: Byzantine node sends different values to different nodes

Detection:
1. Vector clocks detect causal anomalies
2. Byzantine voting median dampens effect
3. Quorum disagreement indicates problem

Response:
- If quorum reached despite equivocation: Continue with median value
- If quorum not reached: Fail closed (no decision)
- Log alert for operator review

================================================================================
CONFLICTING UPDATES
================================================================================

Scenario: Two conflicting trust updates for same subject

Resolution Order:
1. Check vector clocks for causal ordering
2. If concurrent: Use Byzantine median
3. If causal: Take later value
4. If still conflict: Use highest version number

Example:
- Node A: trust=0.9, version=5
- Node B: trust=0.3, version=6
- Resolution: trust=0.3 (lower trust wins in conflict, version higher)

================================================================================
MALICIOUS TRUST INFLATION
================================================================================

Scenario: Malicious node claims trust=0.99 for everyone

Protection:
1. LOCAL ASSESSMENT CAP: A node's trust cannot exceed its own assessment
   until quorum confirms
2. BYZANTINE MEDIAN: Even if one node claims 0.99, median of all nodes
   will be lower if honest nodes disagree
3. GRADUAL INCREASE: Trust increases are bounded (+0.1 per action)

Proof:
- Malicious node M claims: trust(A) = 0.99
- Honest nodes report: trust(A) = 0.5, 0.6, 0.55
- Median = (0.55 + 0.6) / 2 = 0.575 (not 0.99)

================================================================================
REPLAY PROTECTION
================================================================================

CAIN uses:
1. Nonce (request ID) - One-time use
2. Timestamp - Within 5-minute window
3. Deduplication cache - Last 10000 requests

Replay Attack Prevention:
- Request ID seen before: REJECT
- Timestamp outside window: REJECT
- Valid nonce + timestamp: ACCEPT

================================================================================
MESSAGE WITHHOLDING
================================================================================

Scenario: Byzantine node withholds messages from some nodes

Detection:
- Vector clock comparison detects missing messages
- Peer heartbeat timeout detects unresponsive node
- Gossip rounds detect state divergence

Response:
- Mark node as suspect after 3 missed heartbeats
- Exclude suspect node from quorum
- Continue with available quorum
- Log alert for operator review

================================================================================
IMPLEMENTATION VERIFICATION
================================================================================

The following tests verify this model:

test_byzantine_single_malicious_node():
  - 3 honest + 1 Byzantine
  - Byzantine claims trust=0.01 for honest agent
  - Expected: Median = 0.65 (not affected)

test_byzantine_quorum_maintained():
  - 3 honest + 1 Byzantine
  - Byzantine votes differently to each node
  - Expected: Quorum of 3 honest nodes detects lie

test_byzantine_no_quorum_without_enough_nodes():
  - 2 honest + 1 Byzantine
  - Expected: Quorum requires 3 nodes, fails with 2

test_byzantine_equivocation_detected():
  - Byzantine sends different values to different nodes
  - Expected: Vector clocks detect anomaly

================================================================================
SECURITY INVARIANTS
================================================================================

INVARIANT 1: Byzantine nodes cannot forge trust values
INVARIANT 2: Byzantine nodes cannot bypass quorum requirements
INVARIANT 3: Byzantine nodes cannot replay old messages
INVARIANT 4: Byzantine nodes cannot cause inconsistent state
INVARIANT 5: Byzantine nodes can be detected and excluded

================================================================================
"""

from enum import Enum


class ByzantineFaultModel:
    """Byzantine fault model constants and verification."""

    class QuorumType(str, Enum):
        STRONG = "strong"  # 2F+1 for state changes
        WEAK = "weak"      # F+1 for reads
        BYZANTINE = "byzantine"  # Median voting

    @staticmethod
    def get_quorum_size(total_nodes: int, f: int, quorum_type: QuorumType) -> int:
        """Get required quorum size for given configuration."""
        if total_nodes < 3 * f + 1:
            raise ValueError(f"N={total_nodes} cannot tolerate F={f}")

        if quorum_type == ByzantineFaultModel.QuorumType.STRONG:
            return 2 * f + 1
        elif quorum_type == ByzantineFaultModel.QuorumType.WEAK:
            return f + 1
        elif quorum_type == ByzantineFaultModel.QuorumType.BYZANTINE:
            return f + 1
        else:
            return 2 * f + 1

    @staticmethod
    def can_tolerate(total_nodes: int, f: int) -> bool:
        """Check if configuration is valid."""
        return total_nodes >= 3 * f + 1

    @staticmethod
    def get_max_byzantine(total_nodes: int) -> int:
        """Get maximum Byzantine nodes for given cluster size."""
        return (total_nodes - 1) // 3

    @staticmethod
    def recommended_config() -> dict:
        """Get recommended production configuration."""
        return {
            "total_nodes": 4,
            "f": 1,
            "quorum_strong": 3,
            "quorum_weak": 2,
            "tolerates": "1 Byzantine node",
        }
