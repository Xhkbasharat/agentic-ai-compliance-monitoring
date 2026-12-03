# CS-01: Insider Trading — Pre-Announcement Accumulation

## 1. Scenario
A portfolio manager accumulates significant positions in Company X shares over three weeks. Internal emails reveal that the portfolio manager attended a private dinner with Company X's CFO four weeks earlier. Company X announces an acquisition two days after the final purchase, causing its share price to increase by 35%.

**Primary agents:** Transaction Monitor (TM) and Communication Scanner (CS).

**Expected outcome:** CRITICAL ALERT — suspected insider trading requiring human review for potential SAR filing and regulatory notification within 24 hours.

**Applicable regulations:** SEC Rule 10b-5, FINRA Rule 2010, Insider Trading Sanctions Act.

## 2. Initial Detection

**Detecting agent: TM**

TM identifies unusual accumulation of Company X shares over a three-week period.

Detection indicators:
- Sustained increase in the portfolio manager's position.
- Trading activity before a material corporate announcement.
- Timing and size of purchases requiring investigation.

TM creates alert `CS01-ALERT-001` and requests relevant communication context from CS.

## 3. Communication Analysis

**Supporting agent: CS**

CS searches authorised internal email records for relevant communications and identifies evidence of a private dinner involving the portfolio manager and Company X's CFO.

CS returns:
- Relevant email references.
- Event date and participants, where documented.
- Evidence timestamps and source identifiers.
- Confidence assessment and privacy classification.

The dinner is a risk indicator, not proof of information sharing or insider trading.

## 4. Inter-Agent Messages

### Message 1: TM → CS

```json
{
  "message_id": "CS01-MSG-001",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-03T09:00:00Z",
  "sender_agent_id": "TM-001",
  "recipient_agent_id": "CS-002",
  "message_type": "QUERY",
  "priority": 5,
  "trace_id": "11111111-1111-4111-8111-111111111111",
  "payload_schema": "communication-search-request",
  "payload": {
    "alert_id": "CS01-ALERT-001",
    "subject": "Company X",
    "person": "Portfolio Manager",

{
  "message_id": "CS01-MSG-002",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-03T09:02:00Z",
  "sender_agent_id": "CS-002",
  "recipient_agent_id": "TM-001",
  "message_type": "RESPONSE",
  "priority": 5,
  "trace_id": "11111111-1111-4111-8111-111111111111",
  "correlation_id": "CS01-MSG-001",
  "payload_schema": "communication-search-result",
  "payload": {
    "alert_id": "CS01-ALERT-001",
    "finding": "Relevant internal emails indicate a private dinner involving the portfolio manager and Company X CFO",
    "evidence_reference": "EMAIL-REF-CS01-001",
    "interpretation": "Potential information-access risk; not proof of information sharing"
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "CONFIDENTIAL",
  "sender_signature": "illustrative-signature",
  "nonce": "cs01-nonce-002"
}
    "purpose": "Investigate potential material non-public information indicators"
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "CONFIDENTIAL",
  "sender_signature": "illustrative-signature",
  "nonce": "cs01-nonce-001"
}
