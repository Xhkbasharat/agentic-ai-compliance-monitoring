# CS-01: Insider Trading – Pre-Announcement Accumulation

## 1. Scenario Overview

A portfolio manager accumulates significant positions in Company X shares over three weeks. Internal emails reveal that the portfolio manager attended a private dinner with Company X’s CFO four weeks before the purchases.

Company X announces an acquisition two days after the manager's last purchase, causing its share price to increase by 35%.

**Primary Agents:** Transaction Monitor (TM) and Communication Scanner (CS)

**Expected Outcome:** CRITICAL ALERT – Suspected insider trading requiring human compliance review, assessment of suspicious activity reporting obligations, and regulatory notification where required.

**Applicable Regulations:**
- SEC Rule 10b-5
- FINRA Rule 2010
- Insider Trading Sanctions Act

## 2. Initial Detection

### Transaction Monitor (TM-001)

The Transaction Monitor detects unusual purchasing activity in Company X shares.

**Detection signals:**
- Significant accumulation over three weeks.
- Purchases occurred shortly before a major corporate announcement.
- The share price increased by 35% following the announcement.
- Trading activity requires investigation for possible access to material non-public information.

**Illustrative confidence score:** 0.88

### Communication Scanner (CS-002)

The Communication Scanner identifies internal email evidence indicating that the portfolio manager attended a private dinner with Company X’s CFO four weeks before the purchases.

**Detection signals:**
- Communication identifies a private meeting with the CFO.
- The meeting occurred before the unusual accumulation.
- The communication provides a potential connection requiring investigation.

**Illustrative confidence score:** 0.82

These scores are illustrative design values, not measured model performance or proof of misconduct.

## 3. Inter-Agent Communication

### Message 1: Transaction Monitor to Communication Scanner

The Transaction Monitor sends a query requesting relevant communication records.

```json
{
  "message_id": "550e8400-e29b-41d4-a716-446655440001",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-03T10:00:00Z",
  "sender_agent_id": "TM-001",
  "recipient_agent_id": "CS-002",
  "message_type": "QUERY",
  "priority": 5,
  "trace_id": "550e8400-e29b-41d4-a716-446655440010",
  "correlation_id": null,
  "payload_schema": "communication-investigation-request-v1",
  "payload": {
    "scenario_id": "CS-01",
    "subject": "Portfolio Manager",
    "company": "Company X",
    "request": "Identify relevant communications or meetings involving Company X and its CFO before the detected share purchases.",
    "reason": "Unusual accumulation of Company X shares before a significant corporate announcement.",
    "date_range": "Four weeks before the last purchase through the announcement date"
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "CONFIDENTIAL",
  "sender_signature": "illustrative-tm-signature",
  "nonce": "tm-cs-20261203-001",
  "confidence_score": 0.88
}
```

### Message 2: Communication Scanner to Transaction Monitor

The Communication Scanner responds with the relevant communication finding.

```json
{
  "message_id": "550e8400-e29b-41d4-a716-446655440002",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-03T10:00:30Z",
  "sender_agent_id": "CS-002",
  "recipient_agent_id": "TM-001",
  "message_type": "RESPONSE",
  "priority": 5,
  "trace_id": "550e8400-e29b-41d4-a716-446655440010",
  "correlation_id": "550e8400-e29b-41d4-a716-446655440001",
  "payload_schema": "communication-investigation-result-v1",
  "payload": {
    "scenario_id": "CS-01",
    "finding": "Relevant communication identified",
    "evidence_summary": "Internal email records indicate that the portfolio manager attended a private dinner with Company X's CFO four weeks before the detected purchases.",
    "relevance": "The meeting occurred before the unusual trading activity and requires investigation for possible access to material non-public information.",
    "recommended_action": "Preserve relevant communications and refer the finding for human compliance review."
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "CONFIDENTIAL",
  "sender_signature": "illustrative-cs-signature",
  "nonce": "cs-tm-20261203-002",
  "confidence_score": 0.82
}
```

*Note: Signatures and nonces above are illustrative placeholders. A production system must generate and validate cryptographic signatures and unique nonces.*

## 4. Confidence Assessment

The system combines the findings from both agents.

| Evidence | Source | Illustrative confidence |
|---|---|---:|
| Unusual share accumulation | TM-001 | 0.88 |
| Relevant CFO meeting identified | CS-002 | 0.82 |

The combined assessment considers:
- Unusual trading activity.
- Timing of purchases relative to the announcement.
- Communication evidence indicating a prior meeting.
- The significance of the subsequent share-price movement.

**Illustrative combined confidence: 0.90**

This score indicates a strong reason to investigate. It does not establish that insider trading occurred.

## 5. Conflict Resolution

No direct disagreement is identified between the Transaction Monitor and Communication Scanner.

The Transaction Monitor identifies unusual trading activity, while the Communication Scanner identifies potentially relevant communication evidence.

The two findings are complementary.

The system records both findings, preserves their original evidence references, and produces a combined assessment for human review.

## 6. Escalation Decision

**Severity:** CRITICAL

**Escalation path:**

1. Analyst – Initial review of transaction and communication evidence.
2. Senior Analyst – Validation of evidence and investigation findings.
3. Manager – Review of risk assessment and recommended actions.
4. Director / Chief Compliance Officer – Final oversight and determination of regulatory response.

**Decision support package:**
- Transaction history and timestamps.
- Relevant communication records.
- Timeline of purchases, meeting, and announcement.
- Agent confidence assessments.
- Applicable regulatory references.
- Evidence preservation status.
- Recommended investigation actions.

The system must not automatically conclude that misconduct occurred. A qualified human reviewer determines the appropriate action and whether reporting obligations apply.

## 7. Report Generation

The Report Generator (RG-004) prepares an investigation report.

### Internal Compliance Report

Includes:
- Full transaction timeline.
- Relevant communication findings.
- Agent assessments and confidence scores.
- Evidence references.
- Escalation history.
- Outstanding investigation questions.

### Senior Management Summary

Includes:
- Critical risk classification.
- Short description of the suspected activity.
- Key supporting evidence.
- Current investigation status.
- Decisions requiring management attention.

### Regulatory Reporting Preparation

The system prepares supporting information for compliance personnel to assess applicable reporting obligations, including whether a suspicious activity report or regulatory notification is required.

Any filing or external notification requires the appropriate human review and authorization.

## 8. Audit Trail

| Event | Agent / Actor | Recorded activity |
|---|---|---|
| 1 | TM-001 | Detected unusual accumulation of Company X shares |
| 2 | TM-001 | Created investigation query |
| 3 | CS-002 | Received query |
| 4 | CS-002 | Identified relevant CFO meeting communication |
| 5 | CS-002 | Returned investigation response |
| 6 | TM-001 / CS-002 | Findings combined for assessment |
| 7 | System | Assigned illustrative critical risk classification |
| 8 | Human Compliance Analyst | Reviews evidence and investigation package |
| 9 | RG-004 | Generates compliance investigation report |

All events should record timestamps, agent identifiers, message identifiers, trace identifiers, evidence references, and relevant authorization details.

Audit records should be tamper-evident using cryptographic hash chaining.

## 9. Final Outcome

**Expected system outcome: CRITICAL ALERT**

The multi-agent system identifies unusual trading activity and potentially relevant communication evidence before producing a critical investigation alert.

The case is escalated through the human compliance hierarchy. Compliance personnel review the evidence and determine the appropriate investigation and regulatory reporting actions.

**Scenario status:** Successfully traced through the proposed multi-agent workflow.

**Important:** This is a system-design simulation. The confidence values, message signatures, timestamps, and agent outputs are illustrative, not real investigation results.
