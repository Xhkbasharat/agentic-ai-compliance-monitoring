# CS-03: Unsuitable Investment Recommendation

## 1. Scenario Overview

A financial advisor recommends high-risk leveraged ETF products to 12 retirement account clients aged 68–82, describing them as “safe income generators”.

None of the clients’ investment policy statements (IPS) allow speculative instruments.

**Primary Agents:** Communication Scanner (CS-002) and Transaction Monitor (TM-001)

**Complexity:** High

**Expected Outcome:** HIGH ALERT – Suspected suitability violation.

**Applicable Regulations:**
- FINRA Rule 2111
- SEC Regulation Best Interest

## 2. Initial Detection

### Communication Scanner (CS-002)

The Communication Scanner identifies potentially misleading or unsuitable investment recommendations in advisor-client communications.

**Detection signals:**
- Leveraged ETFs described as “safe income generators”.
- Recommendations made to retirement account clients.
- Product risk characteristics may conflict with the language used by the advisor.
- Communications require comparison with client investment objectives and risk profiles.

**Illustrative confidence score:** 0.86

### Transaction Monitor (TM-001)

The Transaction Monitor examines the relevant client accounts and investment activity.

**Detection signals:**
- 12 retirement account clients received recommendations.
- Client ages range from 68 to 82.
- Leveraged ETF products are high-risk instruments.
- The clients’ IPS documents do not permit speculative investments.

**Illustrative confidence score:** 0.89

## 3. Evidence Assessment

| Evidence | Source | Finding |
|---|---|---|
| Advisor recommendation | CS-002 | Leveraged ETFs described as “safe income generators” |
| Client population | TM-001 | 12 retirement account clients aged 68–82 |
| Investment restrictions | Client IPS records | Speculative instruments not permitted |
| Product risk | Product information | Leveraged ETF classified as high-risk |

The system compares the advisor's statements with product characteristics and the documented investment restrictions of the affected clients.

The findings indicate a potential mismatch between recommendations and client investment profiles.

## 4. Inter-Agent Communication

### Message 1: Communication Scanner to Transaction Monitor

The Communication Scanner requests account-level verification of the recommendations.

```json
{
  "message_id": "770e8400-e29b-41d4-a716-446655440001",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-03T12:00:00Z",
  "sender_agent_id": "CS-002",
  "recipient_agent_id": "TM-001",
  "message_type": "QUERY",
  "priority": 4,
  "trace_id": "770e8400-e29b-41d4-a716-446655440010",
  "correlation_id": null,
  "payload_schema": "client-suitability-verification-v1",
  "payload": {
    "scenario_id": "CS-03",
    "request": "Verify client investment restrictions and relevant account activity for the 12 retirement clients.",
    "product_type": "Leveraged ETF",
    "advisor_statement": "Safe income generators",
    "client_count": 12,
    "age_range": "68-82",
    "reason": "Potential mismatch between product risk and client investment objectives."
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "CONFIDENTIAL",
  "sender_signature": "illustrative-cs-signature",
  "nonce": "cs-cs03-20261203-001",
  "confidence_score": 0.86
}
```

### Message 2: Transaction Monitor to Communication Scanner

The Transaction Monitor returns the account suitability findings.

```json
{
  "message_id": "770e8400-e29b-41d4-a716-446655440002",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-03T12:00:30Z",
  "sender_agent_id": "TM-001",
  "recipient_agent_id": "CS-002",
  "message_type": "RESPONSE",
  "priority": 4,
  "trace_id": "770e8400-e29b-41d4-a716-446655440010",
  "correlation_id": "770e8400-e29b-41d4-a716-446655440001",
  "payload_schema": "client-suitability-verification-result-v1",
  "payload": {
    "scenario_id": "CS-03",
    "finding": "Potential investment suitability mismatch",
    "verified_client_count": 12,
    "client_age_range": "68-82",
    "ips_finding": "None of the reviewed IPS documents permit speculative instruments.",
    "product_risk": "High-risk leveraged ETF",
    "recommended_action": "Refer the case for suitability review and preserve relevant client and recommendation records."
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "CONFIDENTIAL",
  "sender_signature": "illustrative-tm-signature",
  "nonce": "tm-cs03-20261203-002",
  "confidence_score": 0.89
}
```

*Note: Message signatures and nonces are illustrative placeholders. Production systems must use actual cryptographic signing and nonce validation.*

## 5. Confidence Assessment

The system evaluates the findings from both agents.

| Agent | Finding | Illustrative confidence |
|---|---|---:|
| CS-002 | Potentially misleading product description | 0.86 |
| TM-001 | Product conflicts with documented IPS restrictions | 0.89 |

**Illustrative combined confidence: 0.90**

The combined assessment reflects agreement between communication evidence and account-level investment restrictions.

This is an investigation score, not a legal determination that a suitability violation occurred.

## 6. Conflict Resolution

The two agents provide complementary evidence.

- CS-002 identifies the advisor's statements.
- TM-001 identifies the client investment restrictions and product risk mismatch.

If the advisor's statements and client records appear inconsistent, the system preserves both sources and sends the discrepancy for human review.

The system must not assume that age alone establishes unsuitability. The assessment should consider each client's documented objectives, financial situation, risk tolerance, investment experience and applicable requirements.

## 7. Escalation Decision

**Alert severity:** HIGH

**Escalation path:**

1. Analyst – Reviews the communications, product information and client IPS documents.
2. Senior Analyst – Validates the suitability concerns across the 12 accounts.
3. Manager – Reviews the potential scale and impact of the recommendations.
4. Director / Chief Compliance Officer – Oversees the investigation and determines appropriate action.

**Decision support package:**
- Advisor-client communications.
- Product descriptions and risk disclosures.
- Client investment policy statements.
- Relevant account and recommendation records.
- Agent confidence assessments.
- Applicable regulatory references.
- Affected client count and investigation status.

Any client remediation, trading restriction or regulatory reporting decision must be approved by authorized personnel.

## 8. Report Generation

The Report Generator (RG-004) prepares audience-specific reports.

### Internal Compliance Report

Includes:
- Description of the recommendations.
- Relevant communication evidence.
- Product risk characteristics.
- Client investment restrictions.
- Analysis of the potential suitability mismatch.
- Affected account references.
- Escalation and review history.

### Senior Management Summary

Includes:
- HIGH alert classification.
- 12 retirement accounts affected.
- Potential mismatch between leveraged ETF risk and client restrictions.
- Key evidence and investigation status.
- Decisions requiring management attention.

### Regulatory Reporting Preparation

The system prepares supporting information for compliance personnel to assess any applicable regulatory obligations.

No external filing or notification is made automatically.

## 9. Audit Trail

| Event | Agent / Actor | Recorded activity |
|---|---|---|
| 1 | CS-002 | Identified potentially misleading advisor statements |
| 2 | CS-002 | Created account suitability verification query |
| 3 | TM-001 | Received verification request |
| 4 | TM-001 | Reviewed relevant client IPS records |
| 5 | TM-001 | Returned account-level findings |
| 6 | CS-002 / TM-001 | Combined communication and account evidence |
| 7 | System | Assigned illustrative HIGH risk classification |
| 8 | Human Compliance Analyst | Reviews evidence and suitability concerns |
| 9 | RG-004 | Generates compliance investigation report |

Each event should record timestamps, agent identifiers, message identifiers, trace identifiers, evidence references and authorization details.

Audit records should be protected against unauthorized modification using cryptographic hash chaining.

## 10. Final Outcome

**Expected system outcome: HIGH ALERT – Suspected suitability violation.**

The Communication Scanner identifies potentially misleading investment recommendations. The Transaction Monitor confirms that the relevant clients' documented investment restrictions do not permit speculative instruments.

The agents coordinate their findings, generate a HIGH alert and route the case to human compliance personnel for review.

**Scenario status:** Successfully traced through the proposed multi-agent workflow.

**Important:** This is a system-design simulation. Confidence scores, message identifiers, timestamps and agent outputs are illustrative, not actual client records or investigation results.
