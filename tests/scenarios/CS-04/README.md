# CS-04: AML – Structuring Deposits

## 1. Scenario Overview

A commercial banking client makes 23 cash deposits over 10 business days. Each deposit is between $8,500 and $9,900. The deposits are made across 7 different branches and total $214,000.

**Primary Agent:** Transaction Monitor (TM-001)

**Complexity:** Medium

**Expected Outcome:** CRITICAL ALERT – Suspected currency structuring requiring SAR filing.

**Applicable Regulations:**
- Bank Secrecy Act (BSA)
- 31 CFR 1020.320
- FinCEN Suspicious Activity Report (SAR) requirements

## 2. Initial Detection

### Transaction Monitor (TM-001)

The Transaction Monitor analyses cash deposit activity across the bank's branches.

**Detection signals:**
- 23 cash deposits within 10 business days.
- Individual deposits range from $8,500 to $9,900.
- Deposits occur at 7 different branches.
- Combined deposit value is $214,000.
- Repeated deposits below $10,000 may indicate possible structuring to evade reporting or monitoring requirements.

**Illustrative confidence score:** 0.93

The system identifies a potential structuring pattern and generates a CRITICAL alert for investigation.

## 3. Detection Analysis

| Detection factor | Observed activity |
|---|---|
| Customer type | Commercial banking client |
| Number of deposits | 23 |
| Observation period | 10 business days |
| Individual deposit range | $8,500–$9,900 |
| Number of branches | 7 |
| Total deposited | $214,000 |
| Primary risk | Potential currency structuring |

The system aggregates transactions across branches rather than analysing each deposit independently.

The pattern is suspicious but does not by itself prove an intent to evade reporting requirements.

## 4. Inter-Agent Communication

TM-001 sends a critical alert to the orchestration system.

### Message 1: Transaction Monitor to Orchestrator

```json
{
  "message_id": "880e8400-e29b-41d4-a716-446655440001",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-03T13:00:00Z",
  "sender_agent_id": "TM-001",
  "recipient_agent_id": "ORCHESTRATOR",
  "message_type": "ALERT",
  "priority": 5,
  "trace_id": "880e8400-e29b-41d4-a716-446655440010",
  "correlation_id": null,
  "payload_schema": "aml-structuring-alert-v1",
  "payload": {
    "scenario_id": "CS-04",
    "customer_type": "Commercial banking client",
    "deposit_count": 23,
    "observation_period": "10 business days",
    "individual_deposit_range_usd": {
      "minimum": 8500,
      "maximum": 9900
    },
    "branch_count": 7,
    "total_deposits_usd": 214000,
    "detected_pattern": "Repeated cash deposits potentially consistent with currency structuring",
    "recommended_action": "Preserve transaction records and initiate urgent AML compliance review."
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "RESTRICTED",
  "sender_signature": "illustrative-tm-signature",
  "nonce": "tm-cs04-20261203-001",
  "confidence_score": 0.93
}
```

### Message 2: Orchestrator Acknowledgement

```json
{
  "message_id": "880e8400-e29b-41d4-a716-446655440002",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-03T13:00:05Z",
  "sender_agent_id": "ORCHESTRATOR",
  "recipient_agent_id": "TM-001",
  "message_type": "RESPONSE",
  "priority": 5,
  "trace_id": "880e8400-e29b-41d4-a716-446655440010",
  "correlation_id": "880e8400-e29b-41d4-a716-446655440001",
  "payload_schema": "alert-acknowledgement-v1",
  "payload": {
    "scenario_id": "CS-04",
    "acknowledgement": "CRITICAL AML alert received",
    "case_status": "Urgent AML investigation initiated",
    "next_action": "Preserve transaction evidence and route to authorized AML compliance personnel."
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "RESTRICTED",
  "sender_signature": "illustrative-orchestrator-signature",
  "nonce": "orch-cs04-20261203-002",
  "confidence_score": 1.0
}
```

*Note: Signatures and nonces are illustrative placeholders. A production system must generate and validate cryptographic signatures and unique nonces.*

## 5. Confidence Assessment

The Transaction Monitor assigns an illustrative confidence score of **0.93**.

The assessment considers:
- Repeated cash deposits over a short period.
- Deposit amounts consistently below $10,000.
- Use of multiple branches.
- Aggregate deposits totalling $214,000.
- The pattern across the complete 10-business-day observation period.

The score represents the strength of the detected pattern, not proof of criminal activity.

## 6. Conflict Resolution

Only TM-001 is specified as the primary detecting agent in this scenario.

No conflicting agent assessment is assumed.

If customer records or legitimate business explanations provide contradictory evidence, the system must:
1. Preserve the original transaction alert.
2. Record the additional evidence.
3. Reassess the risk classification.
4. Route unresolved discrepancies to an AML analyst.
5. Maintain the complete audit history.

## 7. Escalation Decision

**Alert severity:** CRITICAL

**Escalation path:**

1. Analyst – Reviews the deposit records and customer activity.
2. Senior Analyst – Validates the pattern across all 7 branches.
3. Manager – Reviews the investigation findings and potential AML exposure.
4. Director / Chief Compliance Officer – Oversees the case and approves the appropriate compliance response.

**Decision support package:**
- All 23 deposit records.
- Deposit dates and timestamps.
- Branch identifiers.
- Individual and aggregate deposit amounts.
- Customer profile and expected activity.
- Transaction monitoring methodology.
- Applicable regulatory references.
- Evidence preservation status.

The system recommends urgent AML review. Authorized personnel determine whether a SAR must be filed and ensure applicable filing deadlines are met.

## 8. Report Generation

The Report Generator (RG-004) prepares an AML investigation report.

### Internal AML Report

Includes:
- Customer and account references.
- Complete deposit timeline.
- Deposit amounts and branch locations.
- Aggregate transaction value.
- Detected structuring indicators.
- Confidence assessment.
- Investigation and escalation history.

### Senior Management Summary

Includes:
- CRITICAL alert classification.
- Total deposits of $214,000.
- 23 deposits across 7 branches.
- Ten-business-day observation period.
- Current investigation status.
- Required compliance decisions.

### SAR Preparation

The system assembles relevant transaction information and a draft suspicious activity narrative for authorized AML personnel.

The system does not automatically submit a SAR. Filing decisions and submissions require authorized human review.

## 9. Audit Trail

| Event | Agent / Actor | Recorded activity |
|---|---|---|
| 1 | TM-001 | Monitored customer cash deposits |
| 2 | TM-001 | Aggregated deposits across branches |
| 3 | TM-001 | Identified 23 deposits over 10 business days |
| 4 | TM-001 | Calculated total deposits of $214,000 |
| 5 | TM-001 | Assigned illustrative confidence score |
| 6 | TM-001 | Generated CRITICAL AML alert |
| 7 | Orchestrator | Received and acknowledged alert |
| 8 | Human AML Analyst | Reviews transaction evidence |
| 9 | RG-004 | Generates AML investigation report |

Every event should record timestamps, agent identifiers, message identifiers, trace identifiers, evidence references and authorization details.

Audit records should be tamper-evident using cryptographic hash chaining.

## 10. Final Outcome

**Expected system outcome: CRITICAL ALERT – Suspected currency structuring.**

The Transaction Monitor detects repeated cash deposits below $10,000 across multiple branches. It aggregates the activity and identifies a potential structuring pattern involving $214,000.

The system preserves the evidence, generates a CRITICAL alert and escalates the case to authorized AML compliance personnel for investigation and SAR determination.

**Scenario status:** Successfully traced through the proposed monitoring and escalation workflow.

**Important:** This is a system-design simulation. The confidence score, message identifiers, timestamps and agent outputs are illustrative, not actual banking records or investigation results.
