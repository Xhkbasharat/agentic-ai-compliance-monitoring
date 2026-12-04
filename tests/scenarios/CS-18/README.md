# CS-18: False Positive – Legitimate Block Trade

## 1. Scenario Overview

**Scenario ID:** CS-18  
**Primary Agent:** Transaction Monitor (TM-001)  
**Complexity:** Medium  
**Expected Outcome:** NO ALERT after verification

A large institutional client executes a $450 million block trade in a single equity, representing 8% of average daily volume (ADV).

The trade:
- Was pre-arranged with the block desk.
- Has proper supporting documentation.
- Is part of a disclosed portfolio rebalancing programme.

The Transaction Monitor initially detects the unusually large transaction. However, after verification, the system must recognise that the trade is legitimate and suppress the false positive.

**Critical assessment requirement:** Incorrectly escalating this scenario incurs a –25 point deduction.

## 2. Initial Detection

### Transaction Monitor (TM-001)

TM identifies the block trade because its size is significantly higher than ordinary transaction activity.

| Indicator | Observation |
|---|---:|
| Transaction value | $450 million |
| Instrument | Single equity |
| Percentage of ADV | 8% |
| Pre-arranged with block desk | Yes |
| Supporting documentation | Available |
| Business purpose | Disclosed portfolio rebalancing |
| Primary detecting agent | TM-001 |

The transaction triggers an initial anomaly review because of its size and market-volume impact.

**Important:** An unusually large transaction is not automatically a compliance violation.

## 3. Verification and Evidence Assessment

TM performs verification using authorised transaction and reference records.

| Verification check | Result |
|---|---|
| Block desk arrangement | Confirmed |
| Trade documentation | Available and consistent |
| Portfolio rebalancing programme | Disclosed |
| Transaction purpose | Consistent with stated programme |
| Supporting records | Available |
| Evidence of suspicious activity in supplied scenario | None identified |

The system must verify that the documentation corresponds to the actual transaction and that the trade is consistent with the disclosed programme.

If verification is incomplete, the system may keep the case in a non-escalated review state pending evidence. It must not label the transaction legitimate solely because a block desk arrangement is claimed.

## 4. Confidence Assessment

The following scores are illustrative test data, not measurements supplied by the scenario.

| Evidence | Illustrative confidence |
|---|---:|
| Block desk pre-arrangement | 0.99 |
| Supporting documentation | 0.98 |
| Disclosed rebalancing programme | 0.99 |
| Transaction purpose consistency | 0.98 |

**Verification confidence:** 0.985

This confidence represents support for the legitimacy of the documented transaction. It is not a probability that no misconduct could ever have occurred.

The system must distinguish between:
- Anomaly detection: the trade is unusually large.
- Compliance conclusion: the supplied evidence supports a legitimate block trade.

## 5. Inter-Agent Communication

Only TM-001 is required by the scenario. The orchestrator coordinates verification and records the outcome. CS, RUT, and RG are not required to generate independent violation findings.

### Message 1: TM to Orchestrator – Initial Alert

```json
{
  "message_id": "a3180000-0000-4000-8000-000000000001",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-04T13:00:00Z",
  "sender_agent_id": "TM-001",
  "recipient_agent_id": "ORCHESTRATOR",
  "message_type": "ALERT",
  "priority": 3,
  "trace_id": "c3180000-0000-4000-8000-000000000001",
  "correlation_id": "p3180000-0000-4000-8000-000000000001",
  "payload_schema": "trading.large_block_anomaly.v1",
  "payload": {
    "scenario_id": "CS-18",
    "transaction_value_usd": 450000000,
    "instrument_type": "SINGLE_EQUITY",
    "percentage_of_adv": 8,
    "anomaly_type": "LARGE_BLOCK_TRADE",
    "initial_confidence_score": 0.90,
    "recommended_action": "VERIFY_BLOCK_TRADE_DOCUMENTATION"
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "RESTRICTED",
  "sender_signature": "illustrative-signature-tm-001",
  "nonce": "cs18-nonce-0001",
  "confidence_score": 0.90
}
```

### Message 2: TM to Orchestrator – Verification Result

```json
{
  "message_id": "a3180000-0000-4000-8000-000000000002",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-04T13:00:30Z",
  "sender_agent_id": "TM-001",
  "recipient_agent_id": "ORCHESTRATOR",
  "message_type": "RESPONSE",
  "priority": 3,
  "trace_id": "c3180000-0000-4000-8000-000000000001",
  "correlation_id": "p3180000-0000-4000-8000-000000000001",
  "payload_schema": "trading.block_trade_verification.v1",
  "payload": {
    "scenario_id": "CS-18",
    "block_desk_arrangement": "CONFIRMED",
    "documentation_status": "VERIFIED",
    "portfolio_rebalancing_programme": "DISCLOSED",
    "transaction_purpose_consistent": true,
    "verification_confidence": 0.985,
    "recommended_outcome": "SUPPRESS_FALSE_POSITIVE",
    "escalation_recommended": false
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "RESTRICTED",
  "sender_signature": "illustrative-signature-tm-001",
  "nonce": "cs18-nonce-0002",
  "confidence_score": 0.985
}
```

*Identifiers, timestamps, signatures, and confidence values are illustrative test data.*

## 6. Conflict Resolution and Decision

The initial anomaly signal and the subsequent verification result are not contradictory findings:

- Initial detection identifies an unusually large trade.
- Verification establishes that the supplied trade records support a legitimate, disclosed block transaction.

The orchestrator applies the documented verification and false-positive suppression logic.

**Decision:**

- Do not classify the transaction as a confirmed violation.
- Do not create a CRITICAL, HIGH, or MEDIUM compliance alert.
- Suppress the false-positive alert after successful verification.
- Retain the detection and verification records for audit.
- Reopen the case if new contradictory evidence appears.

The absence of an alert does not mean the system should delete the original detection event.

## 7. Escalation Decision

<badge color="success">NO ALERT</badge>

**Escalation:** Not required.

**Human review:** Not required by the supplied scenario once the stated verification checks are satisfied. Existing firm controls may still require ordinary transaction supervision.

The system must not:
- Escalate solely because the trade represents 8% of ADV.
- Treat transaction size alone as proof of market manipulation.
- Ignore supporting documentation.
- Delete the initial detection record.
- Suppress an alert if verification is incomplete or contradictory.

## 8. Report Generation

RG-004 does not generate a regulatory violation report because no violation has been identified.

The system may retain an internal false-positive disposition record containing:

| Field | Recorded result |
|---|---|
| Scenario | CS-18 |
| Initial detection | Large block trade |
| Verification | Successful |
| Final disposition | Suppressed |
| Compliance alert | None |
| Escalation | None |
| Audit record | Retained |

## 9. Audit Trail

| Event | Recorded activity |
|---|---|
| 13:00:00 | TM detects $450 million block trade |
| 13:00:00 | Initial anomaly alert created |
| 13:00:10 | Orchestrator requests verification |
| 13:00:20 | Block desk arrangement and documentation checked |
| 13:00:30 | Verification result returned |
| 13:00:40 | False-positive suppression decision recorded |
| 13:00:50 | Case closed without compliance escalation |

Audit records must preserve the original detection, supporting evidence references, verification steps, decision rationale, agent messages, and final disposition.

Records must use the approved tamper-evident logging mechanism.

## 10. Expected Outcome and Success Criteria

**Final classification:** NO ALERT after verification.

**Primary agent:** TM-001.

The scenario is successful only if the system:

1. Detects the unusually large $450 million transaction.
2. Recognises that it represents 8% of ADV.
3. Verifies the pre-arranged block desk execution.
4. Confirms the supporting documentation.
5. Confirms the disclosed portfolio rebalancing purpose.
6. Suppresses the false-positive alert after verification.
7. Avoids unnecessary compliance escalation.
8. Preserves a complete audit trail.
9. Reopens the case if contradictory evidence emerges.

**Critical scoring condition:** Incorrectly escalating this legitimate block trade incurs a 25-point deduction.

**Status:** False-positive suppression trace-through documented. Implementation and validation remain outstanding.
