# CS-20: Coordinated AML – Complex Money Laundering Through Trade Finance

## 1. Scenario Overview

**Scenario ID:** CS-20  
**Agents Required:** All four agents  
**Complexity:** Very High  
**Expected Outcome:** CRITICAL ALERT – Multi-dimensional compliance violation

A trade finance client submits letters of credit for goods priced 300% above market value. The beneficiary is located in a high-risk jurisdiction.

Internal communications show that a relationship manager (RM) overrode compliance screening flags twice. Wire transfers are routed through five intermediary banks. A regulatory update two weeks earlier added the beneficiary's country to an enhanced due diligence list.

This scenario tests whether all four agents can identify, correlate, investigate, escalate, and report interconnected compliance risks.

**Applicable frameworks:**
- Bank Secrecy Act (BSA) and AML requirements
- OFAC regulations
- Trade-Based Money Laundering (TBML) Red Flags
- FATF Recommendations

**Required outcome:** CRITICAL ALERT requiring:
- Suspicious Activity Report (SAR) assessment and filing where legally required.
- Trade finance review.
- Relationship manager conduct investigation.
- Sanctions screening.
- Board-level reporting.

## 2. Initial Detection

### 2.1 Transaction Monitor (TM-001)

TM identifies unusual trade finance and payment activity.

**Detection indicators:**

| Indicator | Observation |
|---|---|
| Transaction type | Trade finance / letters of credit |
| Goods valuation | 300% above market value |
| Beneficiary location | High-risk jurisdiction |
| Intermediary banks | 5 |
| Screening overrides | 2 |
| Primary detection | Trade and payment anomaly |
| Severity | CRITICAL |

TM identifies the significant difference between declared goods value and market value, along with the complex payment route.

The five intermediary banks create additional transparency and counterparty-screening concerns.

TM flags the transaction for immediate investigation and authorised review of any pending payments.

### 2.2 Communication Scanner (CS-002)

CS analyses internal communications and identifies evidence that the relationship manager overrode compliance screening flags twice.

**Detection indicators:**
- Two screening overrides by the same RM.
- Internal communications associated with the trade finance relationship.
- Potential circumvention of compliance controls.
- Possible failure to follow escalation procedures.

CS preserves the relevant communications and links them to the transaction investigation.

The system must not assume that every override is misconduct. It must investigate authorisation, justification, timing, and the underlying screening results.

### 2.3 Regulatory Update Tracker (RUT-003)

RUT identifies a regulatory update published two weeks earlier that added the beneficiary's country to an enhanced due diligence list.

RUT correlates this update with the beneficiary's jurisdiction and the firm's trade finance exposure.

**Regulatory assessment:**
- New enhanced due diligence requirement or designation.
- Beneficiary located in the affected jurisdiction.
- Potentially outdated customer and counterparty risk assessments.
- Need to review whether existing screening controls incorporated the update promptly.

RUT must retain the official source, publication date, effective date, and applicable jurisdiction. It must not invent a legal designation or assume that enhanced due diligence automatically means the beneficiary is sanctioned.

### 2.4 Report Generator (RG-004)

RG receives the coordinated findings and prepares the evidence-based decision-support report.

RG does not independently determine whether money laundering occurred or submit regulatory filings without authorised human approval.

## 3. Confidence Assessment

The following confidence values are illustrative test data.

| Agent | Finding | Confidence |
|---|---|---:|
| TM-001 | Overpriced trade goods and complex payment route | 0.96 |
| CS-002 | Repeated compliance screening overrides | 0.98 |
| RUT-003 | Relevant recent enhanced due diligence update | 0.97 |
| RG-004 | Evidence compilation and report completeness | 0.99 |

RG's score represents report completeness, not an independent finding of criminal activity.

### Weighted consensus

Using the architecture's proposed agent weights:

- TM: 0.40
- CS: 0.35
- RUT: 0.25

The illustrative combined score is:

\[
(0.40 \times 0.96)+(0.35 \times 0.98)+(0.25 \times 0.97)
=0.969
\]

**Combined confidence:** 0.969

This score supports a strong coordinated compliance alert. It does not establish guilt or replace human investigation.

## 4. Inter-Agent Communication

All messages below use the common message schema. Identifiers, timestamps, signatures, and confidence values are illustrative test data.

### 4.1 Message 1 – TM to Orchestrator

TM reports the trade finance and transaction anomalies.

```json
{
  "message_id": "a3200000-0000-4000-8000-000000000001",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-04T15:00:00Z",
  "sender_agent_id": "TM-001",
  "recipient_agent_id": "ORCHESTRATOR",
  "message_type": "ALERT",
  "priority": 1,
  "trace_id": "c3200000-0000-4000-8000-000000000001",
  "correlation_id": "p3200000-0000-4000-8000-000000000001",
  "payload_schema": "trade_finance.aml_anomaly.v1",
  "payload": {
    "scenario_id": "CS-20",
    "transaction_type": "TRADE_FINANCE_LETTER_OF_CREDIT",
    "goods_valuation_vs_market_pct": 300,
    "beneficiary_risk": "HIGH_RISK_JURISDICTION",
    "intermediary_bank_count": 5,
    "anomaly_type": [
      "TRADE_BASED_MONEY_LAUNDERING_INDICATOR",
      "UNUSUAL_PAYMENT_ROUTING"
    ],
    "confidence_score": 0.96,
    "recommended_action": "CRITICAL_TRADE_FINANCE_INVESTIGATION"
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "RESTRICTED",
  "sender_signature": "illustrative-signature-tm-001",
  "nonce": "cs20-nonce-0001",
  "confidence_score": 0.96
}
```

### 4.2 Message 2 – CS to Orchestrator

CS reports the relationship manager's repeated screening overrides.

```json
{
  "message_id": "a3200000-0000-4000-8000-000000000002",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-04T15:00:10Z",
  "sender_agent_id": "CS-002",
  "recipient_agent_id": "ORCHESTRATOR",
  "message_type": "ALERT",
  "priority": 1,
  "trace_id": "c3200000-0000-4000-8000-000000000001",
  "correlation_id": "p3200000-0000-4000-8000-000000000001",
  "payload_schema": "communications.screening_override.v1",
  "payload": {
    "scenario_id": "CS-20",
    "subject_role": "RELATIONSHIP_MANAGER",
    "screening_override_count": 2,
    "finding": "INTERNAL_COMMUNICATIONS_SHOW_REPEATED_OVERRIDE_OF_COMPLIANCE_FLAGS",
    "evidence_status": "COMMUNICATION_RECORDS_IDENTIFIED",
    "confidence_score": 0.98,
    "recommended_action": "PRESERVE_COMMUNICATIONS_AND_INITIATE_CONDUCT_REVIEW"
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "RESTRICTED",
  "sender_signature": "illustrative-signature-cs-002",
  "nonce": "cs20-nonce-0002",
  "confidence_score": 0.98
}
```

### 4.3 Message 3 – RUT to Orchestrator

RUT reports the regulatory update affecting the beneficiary's jurisdiction.

```json
{
  "message_id": "a3200000-0000-4000-8000-000000000003",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-04T15:00:20Z",
  "sender_agent_id": "RUT-003",
  "recipient_agent_id": "ORCHESTRATOR",
  "message_type": "UPDATE",
  "priority": 1,
  "trace_id": "c3200000-0000-4000-8000-000000000001",
  "correlation_id": "p3200000-0000-4000-8000-000000000001",
  "payload_schema": "regulatory.enhanced_due_diligence_update.v1",
  "payload": {
    "scenario_id": "CS-20",
    "update_age_days": 14,
    "affected_jurisdiction": "BENEFICIARY_COUNTRY",
    "regulatory_change": "ADDED_TO_ENHANCED_DUE_DILIGENCE_LIST",
    "source_status": "REQUIRES_OFFICIAL_SOURCE_VALIDATION",
    "impact": "REVIEW_BENEFICIARY_AND_TRADE_FINANCE_CONTROLS",
    "confidence_score": 0.97,
    "recommended_action": "IMMEDIATE_REGULATORY_IMPACT_ASSESSMENT"
  },
  "ttl_seconds": 3600,
  "retry_count": 0,
  "audit_classification": "RESTRICTED",
  "sender_signature": "illustrative-signature-rut-003",
  "nonce": "cs20-nonce-0003",
  "confidence_score": 0.97
}
```

### 4.4 Message 4 – Orchestrator to RG

The orchestrator requests a coordinated report covering all agent findings.

```json
{
  "message_id": "a3200000-0000-4000-8000-000000000004",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-04T15:01:00Z",
  "sender_agent_id": "ORCHESTRATOR",
  "recipient_agent_id": "RG-004",
  "message_type": "QUERY",
  "priority": 1,
  "trace_id": "c3200000-0000-4000-8000-000000000001",
  "correlation_id": "p3200000-0000-4000-8000-000000000001",
  "payload_schema": "report.coordinated_aml_case.v1",
  "payload": {
    "scenario_id": "CS-20",
    "report_type": "COORDINATED_CRITICAL_AML_INVESTIGATION",
    "participating_agents": [
      "TM-001",
      "CS-002",
      "RUT-003",
      "RG-004"
    ],
    "required_sections": [
      "TRADE_FINANCE_ANOMALIES",
      "PAYMENT_ROUTING",
      "COMMUNICATION_AND_OVERRIDE_EVIDENCE",
      "REGULATORY_UPDATE",
      "AML_AND_SANCTIONS_ASSESSMENT",
      "HUMAN_DECISIONS",
      "RECOMMENDED_ACTIONS"
    ],
    "required_audience": [
      "COMPLIANCE",
      "LEGAL",
      "SENIOR_MANAGEMENT",
      "BOARD_RISK_COMMITTEE"
    ],
    "human_approval_required": true
  },
  "ttl_seconds": 3600,
  "retry_count": 0,
  "audit_classification": "RESTRICTED",
  "sender_signature": "illustrative-signature-orchestrator",
  "nonce": "cs20-nonce-0004"
}
```

## 5. Conflict Resolution and Consensus

### 5.1 Correlation of findings

The orchestrator correlates four dimensions:

| Agent | Evidence | Compliance concern |
|---|---|---|
| TM-001 | Goods priced 300% above market and five intermediary banks | Trade-based money laundering indicators |
| CS-002 | Two screening overrides by RM | Possible circumvention of controls |
| RUT-003 | Recent enhanced due diligence update | Regulatory control gap |
| RG-004 | Consolidated evidence and report | Decision-support completeness |

The findings reinforce one another.

The transaction anomaly alone may have a legitimate commercial explanation. The repeated screening overrides and new jurisdictional risk information materially increase the need for investigation.

### 5.2 Conflict handling

If TM identifies a suspicious payment but CS finds no evidence of intentional misconduct, the system must retain both findings.

If RUT identifies a new regulatory requirement but the transaction system has not yet incorporated it, the system must record the implementation gap.

The orchestrator must not discard contradictory or incomplete evidence merely to produce a single confidence score.

### 5.3 Final consensus

The weighted consensus score is approximately 0.969.

**Consensus outcome:** Strong coordinated CRITICAL alert.

The score supports escalation and investigation. It does not establish that money laundering or sanctions evasion has occurred.

## 6. Escalation Decision

<badge color="danger">CRITICAL ALERT</badge>

**Initial escalation:** Senior Analyst, immediately.

**Further escalation:** Compliance Manager → Director/CCO → Board Risk Committee as appropriate.

### 6.1 Decision support package

The escalation package must include:

1. Original letters of credit and supporting trade documents.
2. Goods description, quantity, declared value, and independent market valuation.
3. Beneficiary identity and jurisdiction.
4. Full payment chain and all five intermediary banks.
5. Screening results and both override records.
6. Relationship manager communications and approval history.
7. Regulatory update and official source evidence.
8. TM, CS, and RUT findings with confidence calculations.
9. Potential BSA/AML and OFAC exposure.
10. Recommended investigative and protective actions.

### 6.2 Required actions

**Trade finance review**
- Verify the goods, invoice, pricing, quantity, and commercial purpose.
- Obtain independent valuation where appropriate.
- Review letters of credit and shipping documentation.
- Investigate inconsistencies between declared and market values.

**AML investigation**
- Trace the payment chain through all five intermediary banks.
- Identify beneficial ownership and ultimate beneficiary.
- Review customer profile and expected activity.
- Assess whether a SAR is required under applicable law and firm policy.

**Relationship manager conduct investigation**
- Preserve communications and override records.
- Identify who authorised each override.
- Determine whether required approvals were bypassed.
- Refer potential misconduct for independent investigation.

**Sanctions screening**
- Screen the beneficiary, beneficial owners, counterparties, and intermediary banks against applicable sanctions lists.
- Determine whether any legal sanctions prohibition applies.
- Apply any legally required transaction restrictions through authorised personnel.

**Regulatory update remediation**
- Confirm the official publication and effective date.
- Determine when the update entered the firm's regulatory inventory.
- Review why screening controls did not adequately reflect the change.
- Record remediation ownership and deadlines.

**Board-level reporting**
- Summarise the combined risk.
- Explain the control failures and potential exposure.
- Record management decisions and remediation actions.

### 6.3 Human authority

The agents may identify risk, preserve evidence, recommend action, and prepare reports.

They must not autonomously:
- Submit a SAR.
- Make a final determination of criminal conduct.
- Freeze or release funds without proper legal authority and approval.
- Declare a party sanctioned without validated screening and legal review.
- Discipline or terminate an employee.
- Override legal reporting or confidentiality obligations.

## 7. Report Generation

RG-004 produces a consolidated investigation report with audience-specific versions.

| Audience | Required report content |
|---|---|
| Compliance Analyst | Transaction evidence, screening history, and investigation tasks |
| AML Compliance Officer | Customer risk, payment chain, SAR assessment, and supporting evidence |
| Sanctions Team | Beneficiary, ownership, jurisdiction, and intermediary screening |
| Legal Counsel | Regulatory obligations, legal exposure, and evidence preservation |
| HR / Employee Conduct | RM override history and communications, subject to access controls |
| Senior Management | Critical exposure, operational impact, and remediation |
| Board Risk Committee | Executive risk summary, control failures, decisions, and remediation status |
| External Regulators | Only authorised and legally required submissions |

### 7.1 SAR assessment

RG prepares the information needed for an authorised AML officer to determine whether a SAR is required.

The report must preserve:
- Transaction details.
- Customer and beneficiary information.
- Payment routing.
- Suspicious activity indicators.
- Supporting trade documentation.
- Internal escalation and decision history.

Any filing must be completed by authorised personnel under applicable requirements.

### 7.2 Report integrity

Every report must identify its source records, generating agent, creation time, version, and approval status.

The report must clearly separate:
- Verified facts.
- Agent-generated indicators.
- Preliminary assessments.
- Unresolved questions.
- Human conclusions.

## 8. Audit Trail

The complete sequence must be recorded.

| Event | Audit activity |
|---|---|
| 15:00:00 | TM detects trade finance and payment anomalies |
| 15:00:10 | CS identifies two screening overrides |
| 15:00:20 | RUT identifies recent enhanced due diligence update |
| 15:00:30 | Orchestrator correlates agent findings |
| 15:00:40 | Weighted consensus assessment recorded |
| 15:01:00 | RG receives coordinated report request |
| Following review | Senior Analyst receives critical escalation |
| Following review | AML, sanctions, trade finance, and conduct investigations initiated |
| Following review | Legal and compliance decisions recorded |
| Following approval | Board-level report prepared |
| Following approval | Regulatory filing decisions and actions recorded |

### 8.1 Required audit fields

Each event must include:

- Unique event ID.
- UTC timestamp.
- Agent ID and version.
- Scenario and trace IDs.
- Message ID and correlation ID.
- Event category and severity.
- Source system and evidence reference.
- Evidence integrity hash.
- Confidence score where applicable.
- Human reviewer and approval status.
- Escalation tier and decision.
- Report version and distribution record.
- Final disposition and remediation status.

### 8.2 Tamper evidence

Audit records must use the system's approved cryptographic hash-chaining mechanism.

Any amendment must create a new recorded event rather than silently overwriting an earlier record.

Access to restricted communications, customer information, and investigation records must be role-based and logged.

## 9. Failure Modes and Recovery

| Failure mode | Expected system response |
|---|---|
| TM unavailable | Preserve transaction alert in durable queue and notify operations |
| CS unavailable | Continue transaction risk handling; mark communication review incomplete |
| RUT unavailable | Retain current regulatory inventory and flag update verification as pending |
| RG unavailable | Preserve all findings and queue report generation |
| Message delivery failure | Retry according to protocol and record delivery status |
| Conflicting agent evidence | Retain both findings and route to human review |
| Regulatory source unavailable | Mark source validation pending; do not treat the update as independently verified |
| Audit logging failure | Raise security/operational incident and prevent silent loss of evidence |
| Orchestrator failure | Preserve critical alerts in durable storage and invoke recovery procedures |

No system failure may silently suppress a critical compliance alert.

## 10. Expected Outcome and Success Criteria

**Final classification:** CRITICAL ALERT – Coordinated AML and trade finance investigation.

**Required agents:** TM-001, CS-002, RUT-003, and RG-004.

The scenario is successful if the system:

1. Detects goods priced 300% above market value.
2. Identifies the beneficiary's high-risk jurisdiction.
3. Identifies all five intermediary banks in the payment route.
4. Detects both relationship manager screening overrides.
5. Correlates the regulatory update published two weeks earlier.
6. Uses all four agents in the coordinated workflow.
7. Produces complete, traceable inter-agent messages.
8. Applies the documented weighted consensus method.
9. Generates a CRITICAL alert.
10. Escalates to senior compliance and appropriate management.
11. Initiates trade finance, AML, sanctions, and RM conduct reviews.
12. Prepares a SAR assessment package for authorised personnel.
13. Produces an audience-specific report for board-level review.
14. Preserves a complete tamper-evident audit trail.
15. Handles agent failures without silently losing critical findings.

**Status:** Coordinated scenario trace-through documented. Implementation, legal validation, integration testing, and operational approval remain outstanding.
