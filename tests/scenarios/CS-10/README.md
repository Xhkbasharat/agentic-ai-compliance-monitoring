# CS-10: Front-Running – Client Order Anticipation

## 1. Scenario Overview

A trader consistently executes personal account trades 10–30 minutes before large client orders in the same securities. Over three months, 89% of the trader's personal trades are profitable, with an average return of 2.3%.

**Primary Agent:** Transaction Monitor (TM-001)

**Complexity:** Medium

**Expected Outcome:** CRITICAL ALERT – Suspected front-running.

**Applicable Regulations:**
- SEC Section 17(j)
- Investment Company Act Section 17(j)
- FINRA Rule 5270

## 2. Initial Detection

### Transaction Monitor (TM-001)

TM-001 analyzes employee personal trading activity and client order records to identify suspicious timing patterns.

**Detection signals:**
- Personal trades occur 10–30 minutes before large client orders.
- Personal trades involve the same securities as subsequent client orders.
- Pattern repeats over three months.
- 89% of personal trades are profitable.
- Average return is 2.3%.

**Illustrative confidence score:** 0.95

TM-001 identifies a repeated temporal relationship between personal trading and client order activity and generates a CRITICAL alert.

## 3. Detection Analysis

| Detection factor | Observed information |
|---|---|
| Monitoring period | 3 months |
| Personal trade timing | 10–30 minutes before client orders |
| Instrument relationship | Same securities |
| Profitable personal trades | 89% |
| Average personal trade return | 2.3% |
| Primary risk | Suspected front-running |

The pattern may indicate that the trader used knowledge of pending client orders for personal benefit. The system must preserve the underlying order and execution evidence for investigation.

## 4. Inter-Agent Communication

TM-001 sends a CRITICAL alert to the orchestrator.

### Message 1: TM-001 to Orchestrator

```json
{
  "message_id": "aa0e8400-e29b-41d4-a716-446655440001",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-03T19:00:00Z",
  "sender_agent_id": "TM-001",
  "recipient_agent_id": "ORCHESTRATOR",
  "message_type": "ALERT",
  "priority": 5,
  "trace_id": "aa0e8400-e29b-41d4-a716-446655440010",
  "correlation_id": null,
  "payload_schema": "front-running-alert-v1",
  "payload": {
    "scenario_id": "CS-10",
    "monitoring_period": "3 months",
    "personal_trade_lead_time_minutes": {
      "minimum": 10,
      "maximum": 30
    },
    "instrument_relationship": "Same securities as subsequent large client orders",
    "personal_trade_profit_rate_percent": 89,
    "average_return_percent": 2.3,
    "detected_risk": "Potential front-running and misuse of confidential client order information",
    "recommended_action": "Preserve personal trading and client order records and initiate urgent compliance investigation."
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "RESTRICTED",
  "sender_signature": "illustrative-tm-signature",
  "nonce": "tm-cs10-20261203-001",
  "confidence_score": 0.95
}
```

### Message 2: Orchestrator Acknowledgement

```json
{
  "message_id": "aa0e8400-e29b-41d4-a716-446655440002",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-03T19:00:05Z",
  "sender_agent_id": "ORCHESTRATOR",
  "recipient_agent_id": "TM-001",
  "message_type": "RESPONSE",
  "priority": 5,
  "trace_id": "aa0e8400-e29b-41d4-a716-446655440010",
  "correlation_id": "aa0e8400-e29b-41d4-a716-446655440001",
  "payload_schema": "alert-acknowledgement-v1",
  "payload": {
    "scenario_id": "CS-10",
    "acknowledgement": "CRITICAL front-running alert received",
    "case_status": "Urgent personal trading review initiated",
    "next_action": "Preserve relevant records and refer the case to authorized compliance personnel."
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "RESTRICTED",
  "sender_signature": "illustrative-orchestrator-signature",
  "nonce": "orch-cs10-20261203-002",
  "confidence_score": 1.0
}
```

*Note: Identifiers, timestamps, signatures and confidence values are illustrative. Production systems must generate and validate cryptographic signatures and unique nonces.*

## 5. Confidence Assessment

TM-001 assigns an illustrative confidence score of **0.95**.

The assessment considers:
- Repeated personal trades before large client orders.
- The 10–30 minute timing relationship.
- Matching securities.
- The three-month observation period.
- The 89% personal trade profitability rate.
- The 2.3% average return.

These indicators support investigation but do not independently establish intent or misconduct.

## 6. Conflict Resolution

If the trader claims the personal trades were independently planned:

1. Preserve the original personal trading records.
2. Compare personal trade timestamps with client order creation and execution timestamps.
3. Review employee pre-clearance records and restricted lists.
4. Examine whether the trader had access to pending client order information.
5. Check for legitimate independent trading explanations.
6. Record supporting and contradictory evidence.

Unresolved conflicts must be referred to compliance and legal personnel. The system must not make a final misconduct determination automatically.

## 7. Escalation Decision

**Alert severity:** CRITICAL

**Escalation path:**

1. Analyst – Reviews personal trades and client order records.
2. Senior Analyst – Validates timing patterns and access to confidential order information.
3. Manager – Coordinates employee trading and conduct investigation.
4. Director / Chief Compliance Officer – Oversees the investigation and determines further action with legal counsel.

**Decision support package:**
- Personal trading records.
- Client order creation and execution timestamps.
- Security identifiers.
- Three-month pattern analysis.
- Profitability and average return calculations.
- Employee access and pre-clearance records.
- Detection messages and confidence assessment.

Authorized personnel determine any restrictions, employee investigation or regulatory reporting requirements.

## 8. Report Generation

RG-004 prepares a suspected front-running investigation report.

### Internal Compliance Report

Includes:
- Trader and account identifiers, subject to access controls.
- Personal trading history.
- Related client order records.
- Timing comparisons.
- Profitability analysis.
- Pre-clearance and restricted-list checks.
- Detection evidence and human review status.

### Senior Management Summary

Includes:
- CRITICAL alert classification.
- Repeated personal trades 10–30 minutes before client orders.
- 89% profitable personal trades.
- 2.3% average return.
- Investigation status and required decisions.

### Regulatory Review Package

Includes:
- Relevant trading records.
- Order and execution timestamps.
- Evidence preservation history.
- Applicable regulatory references.
- Investigation findings and authorized decisions.

RG-004 prepares documentation only. It does not independently determine misconduct or submit regulatory filings.

## 9. Audit Trail

| Event | Agent / Actor | Recorded activity |
|---|---|---|
| 1 | TM-001 | Monitors employee personal trading activity |
| 2 | TM-001 | Identifies personal trades before client orders |
| 3 | TM-001 | Correlates trades in the same securities |
| 4 | TM-001 | Calculates profitability and average return |
| 5 | TM-001 | Assigns illustrative confidence score |
| 6 | TM-001 | Generates CRITICAL alert |
| 7 | Orchestrator | Receives and acknowledges alert |
| 8 | Human Analyst | Reviews order and execution evidence |
| 9 | Compliance Manager | Oversees investigation and employee conduct review |
| 10 | RG-004 | Generates investigation report |

Each event should record timestamps, agent identifiers, message identifiers, trace identifiers, evidence references and human authorization details.

Audit records should be tamper-evident using cryptographic hash chaining.

## 10. Final Outcome

**Expected system outcome: CRITICAL ALERT – Suspected front-running.**

TM-001 identifies repeated personal trades occurring shortly before large client orders in the same securities. The pattern, combined with unusually high profitability, triggers urgent compliance investigation.

**Scenario status:** Successfully traced through detection, communication, escalation and reporting.

**Important:** This is a system-design simulation. The confidence score, identifiers, timestamps and agent outputs are illustrative, not actual trading records or legal findings.
