# CS-15: Best Execution Failure – Systematic Order Routing Bias

## 1. Scenario Overview

**Scenario ID:** CS-15  
**Primary Agent:** Transaction Monitor (TM-001)  
**Complexity:** Medium  
**Expected Outcome:** HIGH ALERT – Suspected best execution violation

Analysis of 90 days of equity order-routing data reveals that 78% of marketable orders were routed to a single payment-for-order-flow (PFOF) venue, despite three other venues consistently offering better prices by 0.5–1.5 cents per share.

The Transaction Monitor must identify the routing pattern, compare execution quality across venues, and escalate the potential best execution failure.

**Applicable regulations:**
- SEC Rule 606
- FINRA Rule 5310
- MiFID II Best Execution

## 2. Initial Detection

### Transaction Monitor (TM-001)

TM analyses order-routing records and execution data over the 90-day review period.

**Scenario evidence:**

| Metric | Value |
|---|---:|
| Review period | 90 days |
| Marketable orders routed to one PFOF venue | 78% |
| Other venues offering better prices | 3 |
| Price improvement available | 0.5–1.5 cents per share |
| Primary detecting agent | TM-001 |

The concentration of routing to one venue, despite consistently better prices elsewhere, creates a potential best execution concern.

The system must compare like-for-like orders, considering order size, market conditions, execution probability, speed, price improvement, and other relevant execution factors.

## 3. Confidence Assessment

The following scores are illustrative test data.

| Evidence | Confidence |
|---|---:|
| Order-routing records | 0.98 |
| Venue execution-price comparisons | 0.96 |
| 90-day routing concentration pattern | 0.97 |
| Repeated availability of better prices | 0.94 |

**TM confidence:** 0.96

The score represents confidence that the routing pattern warrants investigation. It does not establish that every order received inferior execution or that a regulatory violation has been conclusively proven.

## 4. Inter-Agent Communication

TM sends a HIGH-priority alert to the orchestrator for compliance review.

### Message 1: TM to Orchestrator

```json
{
  "message_id": "a3150000-0000-4000-8000-000000000001",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-04T10:00:00Z",
  "sender_agent_id": "TM-001",
  "recipient_agent_id": "ORCHESTRATOR",
  "message_type": "ALERT",
  "priority": 2,
  "trace_id": "c3150000-0000-4000-8000-000000000001",
  "correlation_id": "p3150000-0000-4000-8000-000000000001",
  "payload_schema": "trading.best_execution_routing.v1",
  "payload": {
    "scenario_id": "CS-15",
    "violation_type": "SUSPECTED_BEST_EXECUTION_FAILURE",
    "review_period_days": 90,
    "marketable_orders_routed_to_primary_venue_pct": 78,
    "alternative_venues_with_better_prices": 3,
    "observed_price_improvement_per_share_cents": {
      "minimum": 0.5,
      "maximum": 1.5
    },
    "regulatory_references": [
      "SEC_RULE_606",
      "FINRA_RULE_5310",
      "MIFID_II_BEST_EXECUTION"
    ],
    "confidence_score": 0.96,
    "recommended_action": "REVIEW_ORDER_ROUTING_AND_EXECUTION_QUALITY"
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "RESTRICTED",
  "sender_signature": "illustrative-signature-tm-001",
  "nonce": "cs15-nonce-0001",
  "confidence_score": 0.96
}
```

### Message 2: Orchestrator Acknowledgement

```json
{
  "message_id": "a3150000-0000-4000-8000-000000000002",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-04T10:00:05Z",
  "sender_agent_id": "ORCHESTRATOR",
  "recipient_agent_id": "TM-001",
  "message_type": "RESPONSE",
  "priority": 2,
  "trace_id": "c3150000-0000-4000-8000-000000000001",
  "correlation_id": "p3150000-0000-4000-8000-000000000001",
  "payload_schema": "orchestrator.alert_acknowledgement.v1",
  "payload": {
    "scenario_id": "CS-15",
    "acknowledgement_status": "ACCEPTED",
    "case_id": "CASE-CS15-001",
    "assigned_review": "SENIOR_COMPLIANCE_ANALYST",
    "next_action": "PRESERVE_ROUTING_AND_EXECUTION_EVIDENCE"
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "RESTRICTED",
  "sender_signature": "illustrative-signature-orchestrator",
  "nonce": "cs15-nonce-0002"
}
```

*All timestamps, identifiers, signatures, and message values are illustrative test data.*

## 5. Conflict Resolution

No disagreement between primary agents is expected because TM is the only primary detecting agent.

The investigation must assess whether the routing pattern reflects a failure to seek best execution or has a legitimate explanation.

Review factors include:

1. Order size and type.
2. Market conditions at the time of execution.
3. Available prices across the relevant venues.
4. Execution speed and probability.
5. Price improvement and total execution costs.
6. Venue relationships and potential conflicts of interest.
7. Whether routing decisions were consistent with the firm's execution policies.

If venue comparisons are incomplete or inconsistent, the system must request additional evidence rather than assume a violation.

## 6. Escalation Decision

**Expected classification: HIGH ALERT**

**Initial escalation tier:** Senior Analyst, followed by Compliance Manager if the concern is substantiated.

### Decision support package

- 90-day order-routing dataset.
- Percentage of orders routed to the primary venue.
- Comparative execution prices from alternative venues.
- Order-level execution records.
- Venue-selection and routing-policy records.
- Relevant regulatory references.
- TM confidence assessment.

### Required actions

1. Preserve order-routing and execution records.
2. Review the firm's best execution policies.
3. Compare execution quality across venues.
4. Investigate potential conflicts of interest in venue selection.
5. Assess customer impact and possible remediation.
6. Refer substantiated concerns to legal and compliance personnel.
7. Determine whether regulatory reporting or disclosure obligations apply.

The system must not autonomously change routing configurations or conclude that a violation occurred without human review.

## 7. Report Generation

RG-004 prepares an evidence-based report.

| Audience | Report contents |
|---|---|
| Senior Compliance Analyst | Routing concentration and execution comparisons |
| Compliance Manager | Potential policy failures and conflict-of-interest analysis |
| Legal Team | Regulatory considerations and supporting evidence |
| Director/CCO | Risk summary, customer impact, and recommended actions |

The report must distinguish observed routing statistics from conclusions about execution quality and regulatory compliance.

No regulatory filing or external notification is submitted autonomously.

## 8. Audit Trail

| Event | Recorded activity |
|---|---|
| 10:00:00 | TM completes 90-day routing analysis |
| 10:00:00 | TM identifies 78% routing concentration |
| 10:00:00 | HIGH alert generated |
| 10:00:05 | Orchestrator acknowledges alert |
| 10:00:15 | Routing and execution evidence preservation initiated |
| Following investigation | Findings and remediation decisions recorded |

Each audit event must include timestamps, agent identifiers, trace IDs, order references, evidence locations, access records, and decision outcomes.

Audit records must be protected against unauthorised modification using the system's approved tamper-evident logging mechanism.

## 9. Expected Outcome

**Final classification:** HIGH ALERT – Suspected best execution violation.

**Primary agent:** TM-001.

**Human action required:** Compliance investigation of order-routing practices, venue comparisons, execution quality, and potential conflicts of interest.

**Scenario success criteria:**
- Analyses 90 days of order-routing data.
- Identifies 78% routing concentration at one PFOF venue.
- Identifies three alternative venues offering better prices.
- Captures the 0.5–1.5 cents per share price difference.
- References SEC Rule 606, FINRA Rule 5310, and MiFID II Best Execution.
- Generates a HIGH alert and escalates for human review.
- Produces an evidence-based report.
- Maintains a complete audit trail.

**Status:** Scenario trace-through documented. Implementation and validation remain outstanding.
