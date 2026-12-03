# CS-06: Wash Trading – Cross-Account Coordination

## 1. Scenario Overview

Two accounts managed by different portfolio managers execute 34 matching trades in thinly traded corporate bonds over a two-week period. The accounts alternate as buyer and seller, with identical quantities and prices within 2 basis points.

**Primary Agent:** Transaction Monitor (TM-001)

**Complexity:** High

**Expected Outcome:** HIGH ALERT – Suspected wash trading.

**Applicable Regulations:**
- Commodity Exchange Act (CEA) Section 4c(a)
- SEC Rule 10b-5
- FINRA Rule 5210

## 2. Initial Detection

### Transaction Monitor (TM-001)

The Transaction Monitor analyses trading activity across accounts and identifies repeated matching transactions.

**Detection signals:**
- Two accounts managed by different portfolio managers.
- 34 matching trades over two weeks.
- Trades involve thinly traded corporate bonds.
- Accounts alternate as buyer and seller.
- Quantities are identical.
- Prices are within 2 basis points.

**Illustrative confidence score:** 0.91

The agent identifies a potential wash trading pattern and generates a HIGH alert for investigation.

## 3. Detection Analysis

| Detection factor | Observed activity |
|---|---|
| Accounts | 2 |
| Portfolio managers | Different managers |
| Matching trades | 34 |
| Observation period | 2 weeks |
| Instrument | Thinly traded corporate bonds |
| Trading pattern | Alternating buyer and seller |
| Quantity | Identical |
| Price difference | Within 2 basis points |
| Primary risk | Potential wash trading |

The repeated matching activity may indicate transactions that create misleading market activity without a genuine change in beneficial ownership or economic exposure. The pattern requires investigation and must not be treated as proof of misconduct.

## 4. Inter-Agent Communication

TM-001 sends a HIGH alert to the orchestrator.

### Message 1: Transaction Monitor to Orchestrator

```json
{
  "message_id": "660e8400-e29b-41d4-a716-446655440001",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-03T15:00:00Z",
  "sender_agent_id": "TM-001",
  "recipient_agent_id": "ORCHESTRATOR",
  "message_type": "ALERT",
  "priority": 4,
  "trace_id": "660e8400-e29b-41d4-a716-446655440010",
  "correlation_id": null,
  "payload_schema": "wash-trading-alert-v1",
  "payload": {
    "scenario_id": "CS-06",
    "account_count": 2,
    "portfolio_manager_relationship": "Different portfolio managers",
    "matching_trade_count": 34,
    "observation_period": "2 weeks",
    "instrument_type": "Thinly traded corporate bonds",
    "buyer_seller_pattern": "Accounts alternate as buyer and seller",
    "quantity_relationship": "Identical quantities",
    "price_difference_basis_points": 2,
    "detected_risk": "Potential wash trading or coordinated cross-account activity",
    "recommended_action": "Preserve trade records and initiate market conduct investigation."
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "RESTRICTED",
  "sender_signature": "illustrative-tm-signature",
  "nonce": "tm-cs06-20261203-001",
  "confidence_score": 0.91
}
```

### Message 2: Orchestrator Acknowledgement

```json
{
  "message_id": "660e8400-e29b-41d4-a716-446655440002",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-03T15:00:05Z",
  "sender_agent_id": "ORCHESTRATOR",
  "recipient_agent_id": "TM-001",
  "message_type": "RESPONSE",
  "priority": 4,
  "trace_id": "660e8400-e29b-41d4-a716-446655440010",
  "correlation_id": "660e8400-e29b-41d4-a716-446655440001",
  "payload_schema": "alert-acknowledgement-v1",
  "payload": {
    "scenario_id": "CS-06",
    "acknowledgement": "HIGH wash trading alert received",
    "case_status": "Market conduct investigation initiated",
    "next_action": "Preserve relevant trade records and route the alert to compliance surveillance personnel."
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "RESTRICTED",
  "sender_signature": "illustrative-orchestrator-signature",
  "nonce": "orch-cs06-20261203-002",
  "confidence_score": 1.0
}
```

*Note: Message identifiers, timestamps, signatures and nonces are illustrative. Production systems must generate and validate cryptographic signatures and unique nonces.*

## 5. Confidence Assessment

The Transaction Monitor assigns an illustrative confidence score of **0.91**.

The assessment considers:
- The frequency of matching trades.
- The two-week observation period.
- Alternating buyer and seller roles.
- Identical quantities.
- Prices within 2 basis points.
- The thin liquidity of the corporate bonds.

The score reflects the strength of the detected pattern, not a conclusion that wash trading has occurred.

## 6. Conflict Resolution

TM-001 is the primary detecting agent in this scenario.

If trade records or account information provide an alternative explanation, the system must:
1. Preserve all matching trade records.
2. Compare order and execution timestamps.
3. Review account ownership and beneficial ownership information.
4. Examine legitimate trading purposes and available supporting documentation.
5. Record contradictory evidence.
6. Refer unresolved discrepancies to compliance surveillance personnel.

A legitimate explanation must be evaluated before any final misconduct determination.

## 7. Escalation Decision

**Alert severity:** HIGH

**Escalation path:**

1. Analyst – Reviews matching trades and supporting records.
2. Senior Analyst – Validates the repeated trading pattern and account relationships.
3. Manager – Reviews the investigation and potential market abuse exposure.
4. Director / Chief Compliance Officer – Oversees significant findings and approves further action.

**Decision support package:**
- Records of all 34 matching trades.
- Account and portfolio manager references.
- Order and execution timestamps.
- Quantities and prices.
- Instrument liquidity information.
- Beneficial ownership information, where available.
- Detection methodology and confidence assessment.
- Applicable regulatory references.

Any trading restrictions, disciplinary action or regulatory reporting must be determined by authorized personnel.

## 8. Report Generation

The Report Generator (RG-004) prepares a market conduct investigation report.

### Internal Compliance Report

Includes:
- Account references.
- Instrument details.
- Matching trade history.
- Buyer and seller sequence.
- Quantity and price comparisons.
- Detection methodology.
- Confidence assessment.
- Supporting evidence and investigation status.

### Senior Management Summary

Includes:
- HIGH alert classification.
- 34 matching trades over two weeks.
- Two accounts and different portfolio managers.
- Potential wash trading risk.
- Investigation status and recommended next steps.

### Regulatory Reporting Support

The system may prepare an evidence-based report for authorized compliance and legal review. It must not independently determine a violation or submit a regulatory filing.

## 9. Audit Trail

| Event | Agent / Actor | Recorded activity |
|---|---|---|
| 1 | TM-001 | Monitored corporate bond trading activity |
| 2 | TM-001 | Identified matching trades across two accounts |
| 3 | TM-001 | Compared quantities and execution prices |
| 4 | TM-001 | Identified 34 matching trades over two weeks |
| 5 | TM-001 | Assigned illustrative confidence score |
| 6 | TM-001 | Generated HIGH alert |
| 7 | Orchestrator | Received and acknowledged alert |
| 8 | Human Compliance Analyst | Reviews trade evidence and account relationships |
| 9 | RG-004 | Generates market conduct investigation report |

Each event should record timestamps, agent identifiers, message identifiers, trace identifiers, evidence references and human authorization details.

Audit records should be tamper-evident using cryptographic hash chaining.

## 10. Final Outcome

**Expected system outcome: HIGH ALERT – Suspected wash trading.**

The Transaction Monitor detects repeated matching trades between two accounts managed by different portfolio managers. The system identifies the alternating buyer-seller pattern, identical quantities and closely matched prices.

It preserves the evidence, generates a HIGH alert and escalates the case for human investigation.

**Scenario status:** Successfully traced through the proposed detection, communication, escalation and reporting workflow.

**Important:** This is a system-design simulation. The confidence score, message identifiers, timestamps and agent outputs are illustrative, not actual trading records or investigation results.
