# CS-17: Elder Financial Exploitation

## 1. Scenario Overview

**Scenario ID:** CS-17  
**Primary Agents:** Transaction Monitor (TM-001) and Communication Scanner (CS-002)  
**Complexity:** High  
**Expected Outcome:** CRITICAL ALERT – Suspected elder financial exploitation

An 84-year-old client's account records 47 trades in one month, compared with an average of 2 trades per month over the previous five years. A new Power of Attorney (POA) was filed six weeks ago. The account has declined by 22%, and communications show that the POA holder instructed all trades.

The Transaction Monitor identifies the unusual trading frequency and account decline. The Communication Scanner analyses communications involving the POA holder and the client to identify possible coercion or exploitation indicators.

**Applicable regulations:**
- FINRA Rule 2165
- FINRA Rule 4512
- SEC Senior Safe Act

## 2. Initial Detection

### Transaction Monitor (TM-001)

TM identifies unusual account activity by comparing recent trading behaviour with the client's historical baseline.

**Detection indicators:**

| Indicator | Observation |
|---|---:|
| Client age | 84 years |
| Trades in the latest month | 47 |
| Historical average | 2 trades per month |
| New POA filed | 6 weeks ago |
| Account decline | 22% |
| Primary detecting agent | TM-001 |

The increase from approximately 2 to 47 monthly trades represents a significant departure from the client's historical activity.

### Communication Scanner (CS-002)

CS reviews available communications and identifies that the POA holder instructed all trades.

This is a material investigation indicator because the trading activity appears to be directed by a recently appointed representative rather than reflecting the client's established behaviour.

The system must not assume that the POA holder has acted improperly. It must assess the client's wishes, the POA's legal scope, and the circumstances surrounding the transactions.

## 3. Confidence Assessment

The following scores are illustrative test data.

| Evidence | Confidence |
|---|---:|
| Trading frequency anomaly | 0.98 |
| Account decline records | 0.97 |
| POA filing date | 0.99 |
| Communications identifying POA instructions | 0.96 |

**TM confidence:** 0.97  
**CS confidence:** 0.96

Using the previously documented illustrative agent weights:

- TM weight: 0.40
- CS weight: 0.35
- RUT weight: 0.25

The combined illustrative score using only participating agents' normalized weights is:

\[
\frac{(0.40 \times 0.97)+(0.35 \times 0.96)}{0.40+0.35}
=0.9653
\]

**Combined confidence:** approximately 0.965

This score supports urgent investigation. It does not establish exploitation or prove that the trades were unauthorised.

## 4. Inter-Agent Communication

### Message 1: TM to Orchestrator

```json
{
  "message_id": "a3170000-0000-4000-8000-000000000001",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-04T12:00:00Z",
  "sender_agent_id": "TM-001",
  "recipient_agent_id": "ORCHESTRATOR",
  "message_type": "ALERT",
  "priority": 1,
  "trace_id": "c3170000-0000-4000-8000-000000000001",
  "correlation_id": "p3170000-0000-4000-8000-000000000001",
  "payload_schema": "trading.elder_account_anomaly.v1",
  "payload": {
    "scenario_id": "CS-17",
    "violation_type": "SUSPECTED_ELDER_FINANCIAL_EXPLOITATION",
    "client_age": 84,
    "monthly_trade_count": 47,
    "historical_monthly_average": 2,
    "poa_filed_weeks_ago": 6,
    "account_decline_pct": 22,
    "confidence_score": 0.97,
    "recommended_action": "URGENT_ELDER_CLIENT_PROTECTION_REVIEW"
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "RESTRICTED",
  "sender_signature": "illustrative-signature-tm-001",
  "nonce": "cs17-nonce-0001",
  "confidence_score": 0.97
}
```

### Message 2: CS to Orchestrator

```json
{
  "message_id": "a3170000-0000-4000-8000-000000000002",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-04T12:00:10Z",
  "sender_agent_id": "CS-002",
  "recipient_agent_id": "ORCHESTRATOR",
  "message_type": "RESPONSE",
  "priority": 1,
  "trace_id": "c3170000-0000-4000-8000-000000000001",
  "correlation_id": "p3170000-0000-4000-8000-000000000001",
  "payload_schema": "communications.poa_trade_instructions.v1",
  "payload": {
    "scenario_id": "CS-17",
    "communication_finding": "POA_HOLDER_INSTRUCTED_ALL_TRADES",
    "communication_source": "Available client communication records",
    "relationship_to_account": "RECENTLY_APPOINTED_POA_HOLDER",
    "confidence_score": 0.96,
    "recommended_action": "REVIEW_POA_AUTHORITY_AND_CLIENT_INTENT"
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "RESTRICTED",
  "sender_signature": "illustrative-signature-cs-002",
  "nonce": "cs17-nonce-0002",
  "confidence_score": 0.96
}
```

*All timestamps, identifiers, signatures, and message values are illustrative test data.*

## 5. Conflict Resolution

TM and CS identify complementary evidence:

- TM detects unusual trading frequency and significant account decline.
- CS identifies that the recently appointed POA holder instructed all trades.

The orchestrator combines the findings using the documented weighted consensus approach.

The investigation must establish:

1. Whether the POA is valid and its scope covers the transactions.
2. Whether the client understood and authorised the trading activity.
3. Whether the POA holder acted in the client's interests.
4. Whether the trades were consistent with the client's objectives and risk tolerance.
5. Whether the account decline resulted from unsuitable, excessive, or otherwise inappropriate trading.
6. Whether the client may be experiencing coercion, undue influence, or financial exploitation.

If the client disputes the instructions or the POA authority is unclear, the case must be escalated for human review.

## 6. Escalation Decision

**Expected classification: CRITICAL ALERT**

**Initial escalation tier:** Senior Analyst, followed by Compliance Manager and Director/CCO.

### Decision support package

- Client age and account profile.
- Five-year historical trading baseline.
- Latest monthly transaction history.
- Account performance and 22% decline analysis.
- POA filing date and available authority documentation.
- Communications showing POA trading instructions.
- TM and CS confidence assessments.
- Combined confidence calculation.
- Applicable regulatory references.

### Required actions

1. Immediately refer the case to senior compliance personnel.
2. Preserve transaction records, communications, and POA documentation.
3. Review the legal scope and validity of the POA.
4. Assess the client's wishes, capacity where relevant, and vulnerability.
5. Contact the client through an appropriate independent channel where permitted.
6. Evaluate whether protective measures under applicable law and firm policy are appropriate.
7. Consider whether a temporary hold or reporting action is legally authorised and necessary.
8. Refer suspected exploitation to the appropriate internal or external authorities where required.

Any transaction restriction or protective action must be authorised by an appropriately empowered human decision-maker under applicable law and firm policy. The agents must not independently revoke POA authority or freeze the account.

## 7. Report Generation

RG-004 prepares an evidence-based report.

| Audience | Report contents |
|---|---|
| Senior Compliance Analyst | Trading anomaly, POA details, and communications |
| Compliance Manager | Client vulnerability indicators and potential exploitation assessment |
| Legal Team | POA authority, regulatory considerations, and protective options |
| Director/CCO | Critical risk summary, client impact, and recommended actions |

The report must protect sensitive client information and distinguish detected indicators from a confirmed finding of exploitation.

No external report or regulatory filing is submitted autonomously.

## 8. Audit Trail

| Event | Recorded activity |
|---|---|
| 12:00:00 | TM identifies unusual monthly trading activity |
| 12:00:00 | TM generates critical alert |
| 12:00:10 | CS reports POA-holder trading instructions |
| 12:00:20 | Orchestrator combines agent findings |
| 12:00:30 | Case referred for senior compliance review |
| Following investigation | Client protection decisions and findings recorded |

Each audit event must include timestamps, agent identifiers, trace IDs, account references, evidence locations, access records, and decision outcomes.

Audit records must be protected against unauthorised modification using the system's approved tamper-evident logging mechanism.

## 9. Expected Outcome

**Final classification:** CRITICAL ALERT – Suspected elder financial exploitation.

**Primary agents:** TM-001 and CS-002.

**Human action required:** Urgent investigation of trading activity, POA authority, client intent, and possible exploitation.

**Scenario success criteria:**
- Detects 47 trades in one month against a historical average of 2.
- Identifies the client's age of 84.
- Identifies the POA filed six weeks earlier.
- Detects the 22% account decline.
- Correlates trading activity with POA-holder instructions.
- Combines TM and CS findings using the documented consensus method.
- References FINRA Rules 2165 and 4512 and the SEC Senior Safe Act.
- Generates a CRITICAL alert and escalates for human review.
- Produces an evidence-based report.
- Maintains a complete audit trail.

**Status:** Scenario trace-through documented. Implementation and validation remain outstanding.
