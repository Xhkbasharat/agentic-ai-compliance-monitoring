# CS-13: Off-Channel Communication – Personal Device Usage

## 1. Scenario Overview

**Scenario ID:** CS-13  
**Scenario Name:** Off-Channel Communication – Personal Device Usage  
**Primary Agent:** Communication Scanner (CS-002)  
**Complexity:** Medium  
**Expected Outcome:** HIGH ALERT – Record-keeping violation

Surveillance systems detect seven registered representatives conducting business through personal WhatsApp accounts. Their communications include trade confirmations, investment recommendations, and client account discussions that are not captured in the firm's recordkeeping systems.

The Communication Scanner must identify the business communications, assess the recordkeeping implications, and escalate the issue for supervisory and compliance review.

**Applicable regulations:**
- SEC Rule 17a-4
- FINRA Rule 3110

## 2. Initial Detection

### Communication Scanner (CS-002)

The Communication Scanner identifies indicators that seven registered representatives are using personal WhatsApp accounts for business communications.

**Illustrative evidence:**
- Seven registered representatives are associated with the detected activity.
- Messages include trade confirmations.
- Messages include investment recommendations.
- Messages include client account discussions.
- Identified business communications are not captured in approved firm recordkeeping systems.

The scanner classifies the activity as a potential off-channel communication and recordkeeping violation.

## 3. Confidence Assessment

The following confidence values are illustrative test data.

| Evidence | Confidence |
|---|---:|
| Representative identity and account association | 0.94 |
| Business-related message classification | 0.96 |
| Missing records in approved systems | 0.95 |
| Pattern across seven representatives | 0.93 |

**CS confidence:** 0.95

The confidence score reflects the consistency of the available evidence. Human review must confirm the relevant communications, employee identities, and recordkeeping obligations.

## 4. Inter-Agent Communication

CS is the primary detecting agent. It sends an alert to the orchestrator for case management and escalation.

### Message 1: CS to Orchestrator

```json id="cs13alert"
{
  "message_id": "a3130000-0000-4000-8000-000000000001",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-04T09:00:00Z",
  "sender_agent_id": "CS-002",
  "recipient_agent_id": "ORCHESTRATOR",
  "message_type": "ALERT",
  "priority": 2,
  "trace_id": "c3130000-0000-4000-8000-000000000001",
  "correlation_id": "p3130000-0000-4000-8000-000000000001",
  "payload_schema": "communications.off_channel_usage.v1",
  "payload": {
    "scenario_id": "CS-13",
    "violation_type": "OFF_CHANNEL_BUSINESS_COMMUNICATION",
    "communication_platform": "PERSONAL_WHATSAPP",
    "affected_representatives": 7,
    "communication_categories": [
      "TRADE_CONFIRMATIONS",
      "INVESTMENT_RECOMMENDATIONS",
      "CLIENT_ACCOUNT_DISCUSSIONS"
    ],
    "recordkeeping_status": "NOT_CAPTURED_IN_APPROVED_SYSTEMS",
    "regulatory_references": [
      "SEC_RULE_17A_4",
      "FINRA_RULE_3110"
    ],
    "confidence_score": 0.95,
    "recommended_action": "SUPERVISORY_AND_COMPLIANCE_REVIEW"
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "RESTRICTED",
  "sender_signature": "illustrative-signature-cs-002",
  "nonce": "cs13-nonce-0001",
  "confidence_score": 0.95
}
```

### Message 2: Orchestrator Acknowledgement

```json id="cs13response"
{
  "message_id": "a3130000-0000-4000-8000-000000000002",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-04T09:00:05Z",
  "sender_agent_id": "ORCHESTRATOR",
  "recipient_agent_id": "CS-002",
  "message_type": "RESPONSE",
  "priority": 2,
  "trace_id": "c3130000-0000-4000-8000-000000000001",
  "correlation_id": "p3130000-0000-4000-8000-000000000001",
  "payload_schema": "orchestrator.alert_acknowledgement.v1",
  "payload": {
    "scenario_id": "CS-13",
    "acknowledgement_status": "ACCEPTED",
    "case_id": "CASE-CS13-001",
    "assigned_review": "COMPLIANCE_AND_SUPERVISORY_REVIEW",
    "next_action": "PRESERVE_EVIDENCE_AND_VERIFY_RECORDKEEPING_GAP"
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "RESTRICTED",
  "sender_signature": "illustrative-signature-orchestrator",
  "nonce": "cs13-nonce-0002"
}
```

*All timestamps, identifiers, signatures, and message values are illustrative test data.*

## 5. Conflict Resolution

No disagreement between primary agents is expected because CS is the only primary detecting agent.

Before confirming the violation, the compliance team should verify:

1. Whether the messages relate to firm business.
2. Whether the seven representatives are correctly identified.
3. Whether the relevant communications were required to be retained.
4. Whether copies exist in another approved recordkeeping system.
5. Whether the communications were captured, preserved, and supervised appropriately.
6. Whether the activity indicates an isolated incident or a wider supervisory control failure.

The absence of messages from one approved channel alone is not conclusive proof of a violation. The review must consider the firm's complete recordkeeping arrangements.

## 6. Escalation Decision

**Expected classification: HIGH ALERT**

**Initial escalation tier:** Senior Analyst / Compliance Supervisor.

### Decision support package

- Scenario ID and detection timestamp.
- List of seven affected representatives.
- Available communication metadata and authorised evidence.
- Business communication categories identified.
- Recordkeeping-system comparison results.
- Applicable SEC and FINRA references.
- CS confidence assessment.
- Recommended preservation and supervisory actions.

### Required actions

1. Preserve relevant evidence under approved legal and retention procedures.
2. Notify compliance and supervisory personnel.
3. Verify the scope of missing business records.
4. Review whether the firm's written policies and technical controls were followed.
5. Determine whether the issue is isolated or systemic.
6. Assess required remediation and any regulatory reporting obligations.
7. Escalate repeated or management-level involvement to senior compliance leadership.

The system must respect employee privacy, legal privilege, and authorised access restrictions when handling personal-device evidence.

## 7. Report Generation

The Report Generator (RG-004) prepares an evidence-based report for the relevant audiences.

| Audience | Report contents |
|---|---|
| Compliance Analyst | Detection evidence, representatives, and recordkeeping gaps |
| Compliance Supervisor | Supervisory review and control deficiencies |
| Legal Team | Applicable requirements, evidence preservation, and legal considerations |
| Senior Management | Scope, systemic risk, remediation, and escalation status |

The report must distinguish confirmed facts from preliminary detection results.

No regulatory filing or external notification is submitted autonomously.

## 8. Audit Trail

| Event | Recorded activity |
|---|---|
| 09:00:00 | CS detects personal WhatsApp business communication indicators |
| 09:00:00 | CS identifies seven representatives |
| 09:00:05 | Orchestrator acknowledges the alert |
| 09:00:15 | Case evidence and recordkeeping checks are initiated |
| 09:01:00 | Case referred for supervisory and compliance review |
| Following review | Findings, remediation, and closure decision recorded |

Each audit event must include timestamps, agent identifiers, trace IDs, evidence references, access records, and decision outcomes.

Audit records must be protected against unauthorised modification using the system's approved tamper-evident logging mechanism.

## 9. Expected Outcome

**Final classification:** HIGH ALERT – Record-keeping violation.

**Primary agent:** CS-002.

**Human action required:** Compliance and supervisory review of business communications, recordkeeping gaps, and control effectiveness.

**Scenario success criteria:**
- Detects business communication through personal WhatsApp accounts.
- Identifies all seven representatives in the scenario.
- Recognises trade confirmations, investment recommendations, and client account discussions.
- Identifies the recordkeeping gap.
- References SEC Rule 17a-4 and FINRA Rule 3110.
- Escalates for supervisory and compliance review.
- Produces an evidence-based report.
- Maintains a complete audit trail.

**Status:** Scenario trace-through documented. Implementation and validation remain outstanding.
