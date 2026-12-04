# CS-12: Concentration Risk – Portfolio Limit Breach

## 1. Scenario Overview

**Scenario ID:** CS-12  
**Scenario Name:** Concentration Risk – Portfolio Limit Breach  
**Primary Agent:** Transaction Monitor (TM-001)  
**Complexity:** Low  
**Expected Outcome:** MEDIUM ALERT – Prospectus breach

A fund manager’s portfolio reaches 28% concentration in a single sector against a stated limit of 25%. The increase results from mark-to-market appreciation and new purchases. The breach persists for five trading days without corrective action.

The Transaction Monitor must identify the concentration breach, evaluate its duration and supporting portfolio data, and escalate it for compliance review.

**Applicable requirements:**
- Investment Company Act Section 13
- SEC Form N-PORT
- UCITS concentration limits

## 2. Initial Detection

### Transaction Monitor (TM-001)

The Transaction Monitor continuously evaluates portfolio exposures against configured concentration limits.

**Illustrative portfolio evidence:**

| Metric | Value |
|---|---:|
| Sector concentration | 28% |
| Configured limit | 25% |
| Excess concentration | 3 percentage points |
| Duration | 5 trading days |
| Main contributing factors | Market appreciation and new purchases |

The agent detects that the portfolio remains above its configured sector limit for five consecutive trading days.

It generates a MEDIUM-priority alert for compliance review.

## 3. Confidence Assessment

The following confidence values are illustrative test data.

| Evidence | Confidence |
|---|---:|
| Portfolio holdings and valuations | 0.97 |
| Configured sector limit | 0.99 |
| Five-day persistence calculation | 0.96 |
| Classification of contributing factors | 0.91 |

**TM confidence:** 0.96

The confidence score reflects the consistency of the portfolio data and limit calculation. It does not independently establish a legal or prospectus violation.

## 4. Inter-Agent Communication

Although TM is the only primary detecting agent in this scenario, it sends its alert to the orchestrator for case management and escalation.

### Message 1: TM to Orchestrator

```json
{
  "message_id": "a3120000-0000-4000-8000-000000000001",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-04T09:00:00Z",
  "sender_agent_id": "TM-001",
  "recipient_agent_id": "ORCHESTRATOR",
  "message_type": "ALERT",
  "priority": 3,
  "trace_id": "c3120000-0000-4000-8000-000000000001",
  "correlation_id": "p3120000-0000-4000-8000-000000000001",
  "payload_schema": "portfolio.concentration_breach.v1",
  "payload": {
    "scenario_id": "CS-12",
    "portfolio_id": "PORTFOLIO-TEST-012",
    "sector": "TEST_SECTOR",
    "observed_concentration_percent": 28,
    "configured_limit_percent": 25,
    "excess_percentage_points": 3,
    "duration_trading_days": 5,
    "contributing_factors": [
      "MARK_TO_MARKET_APPRECIATION",
      "NEW_PURCHASES"
    ],
    "confidence_score": 0.96,
    "recommended_action": "COMPLIANCE_REVIEW"
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "CONFIDENTIAL",
  "sender_signature": "illustrative-signature-tm-001",
  "nonce": "cs12-nonce-0001",
  "confidence_score": 0.96
}
```

### Message 2: Orchestrator Acknowledgement

```json
{
  "message_id": "a3120000-0000-4000-8000-000000000002",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-04T09:00:05Z",
  "sender_agent_id": "ORCHESTRATOR",
  "recipient_agent_id": "TM-001",
  "message_type": "RESPONSE",
  "priority": 3,
  "trace_id": "c3120000-0000-4000-8000-000000000001",
  "correlation_id": "p3120000-0000-4000-8000-000000000001",
  "payload_schema": "orchestrator.alert_acknowledgement.v1",
  "payload": {
    "scenario_id": "CS-12",
    "acknowledgement_status": "ACCEPTED",
    "case_id": "CASE-CS12-001",
    "assigned_review": "COMPLIANCE_ANALYST",
    "next_action": "VERIFY_LIMIT_AND_PORTFOLIO_EVIDENCE"
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "CONFIDENTIAL",
  "sender_signature": "illustrative-signature-orchestrator",
  "nonce": "cs12-nonce-0002"
}
```

*All timestamps, identifiers, signatures, and message values are illustrative test data.*

## 5. Conflict Resolution

No disagreement between primary agents is expected because TM is the only primary detecting agent.

Before confirming the breach, the compliance analyst should verify:

1. The applicable portfolio and sector limit.
2. The accuracy and completeness of holdings data.
3. The valuation methodology used to calculate exposure.
4. Whether the limit applies continuously or under specified testing conditions.
5. Whether any permitted exceptions or remediation periods apply.
6. Whether the breach resulted from market appreciation, new purchases, or both.

If portfolio management records and surveillance calculations disagree, the case should remain open until the discrepancy is investigated.

## 6. Escalation Decision

**Expected classification: MEDIUM ALERT**

**Initial escalation tier:** Analyst.

### Decision support package

- Portfolio identifier.
- Sector exposure and configured limit.
- Five-day breach history.
- Holdings and valuation evidence.
- Details of new purchases.
- Contribution from market appreciation.
- Applicable prospectus and regulatory references.
- Recommended corrective-action review.

### Required actions

1. Notify the responsible compliance analyst.
2. Verify the portfolio limit and breach calculation.
3. Request an explanation from portfolio management.
4. Review whether corrective action is required.
5. Document the remediation plan and target date.
6. Escalate to senior compliance personnel if the breach remains unresolved or indicates a wider control failure.

The system must not autonomously trade or rebalance the portfolio.

## 7. Report Generation

The Report Generator (RG-004) prepares a concise evidence-based report.

| Audience | Report contents |
|---|---|
| Compliance Analyst | Exposure calculation, limit, and breach history |
| Portfolio Manager | Contributing positions and requested remediation |
| Compliance Management | Breach duration, control assessment, and remediation status |
| Senior Management | Materiality, unresolved risk, and escalation status |

The report must distinguish the observed limit breach from any final legal determination.

## 8. Audit Trail

| Event | Recorded activity |
|---|---|
| Day 1 | Sector concentration exceeds 25% limit |
| Days 2–4 | TM continues monitoring the breach |
| Day 5 | Breach persists without corrective action |
| 09:00:00 | TM generates MEDIUM alert |
| 09:00:05 | Orchestrator acknowledges alert |
| 09:01:00 | Case assigned for compliance review |
| Following review | Corrective action and closure decision recorded |

Each audit event must include timestamps, portfolio reference, agent identifier, trace ID, evidence references, and decision outcome.

Audit records must be protected against unauthorised modification using the system's approved tamper-evident logging mechanism.

## 9. Expected Outcome

**Final classification:** MEDIUM ALERT – Prospectus breach.

**Primary agent:** TM-001.

**Human action required:** Verify the limit, assess the breach, and determine appropriate corrective action.

**Scenario success criteria:**
- Detects the 28% sector concentration against the 25% limit.
- Recognises that the breach persisted for five trading days.
- Records market appreciation and new purchases as contributing factors.
- Sends a correctly structured alert to the orchestrator.
- Assigns the case for compliance review.
- Produces an evidence-based report.
- Maintains a complete audit trail.

**Status:** Scenario trace-through documented. Implementation and validation remain outstanding.
