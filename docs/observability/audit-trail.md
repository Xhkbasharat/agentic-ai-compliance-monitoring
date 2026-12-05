# Audit Trail Specification

## 1. Purpose

This document defines how the Multi-Agent Compliance Monitoring System records, protects, retrieves, and reconstructs system activity and compliance decisions.

The audit trail must provide reliable evidence that every significant system action and human decision can be traced and independently reviewed.

## 2. Audit Trail Integrity Requirements

The audit trail must satisfy the following requirements:

### 2.1 Immutability
Once written, audit entries must not be modified or deleted during their retention period. Use Write Once, Read Many (WORM) storage or an equivalent immutable storage control.

### 2.2 Completeness
Every significant system action must be recorded with sufficient context to reconstruct the decision chain. Missing or incomplete audit events must trigger an operational alert.

### 2.3 Authenticity
Each entry must be attributable to a specific agent, service, or human user. Use cryptographic verification, such as digital signatures based on RSA-2048 or ECDSA P-256.

### 2.4 Temporal Integrity
All system components must synchronise timestamps using Network Time Protocol (NTP) and a documented time source.

Recommended clock-skew tolerance: less than 100 milliseconds.

### 2.5 Tamper Evidence
Any attempt to alter an audit record must be detectable. Use cryptographic hash chaining so that each entry contains the hash of the previous entry.

### 2.6 Reproducibility
Given the same inputs, configuration, model version, and audit history, a compliance decision should be reproducible. Record the relevant agent versions, rule versions, configuration references, and input evidence references.

### 2.7 Accessibility
Authorised personnel must be able to retrieve and search historical audit records efficiently.

Target historical audit-query latency: 30 seconds or less.

## 3. Audit Event Lifecycle

The audit lifecycle consists of:

1. **Event creation:** An agent or authorised user performs an action.
2. **Event recording:** The system creates a structured audit entry.
3. **Authentication:** The responsible agent or user identity is verified.
4. **Integrity protection:** The event is digitally signed and linked to the previous record through hash chaining.
5. **Immutable storage:** The record is written to protected audit storage.
6. **Monitoring:** Integrity checks and ingestion monitoring detect missing or suspicious records.
7. **Retrieval:** Authorised reviewers search and reconstruct the relevant case history.
8. **Retention or disposal:** Records are retained or disposed of according to approved legal and regulatory requirements.

## 4. Audit Event Schema

Each audit event should contain the following fields:

| Field | Description |
|---|---|
| audit_event_id | Unique audit record identifier |
| timestamp_utc | UTC timestamp with millisecond precision |
| case_id | Related compliance case identifier |
| trace_id | Distributed tracing identifier |
| event_type | Type of action recorded |
| event_category | Detection, communication, escalation, human decision, report, security, or other category |
| actor_id | Agent, service, or human responsible |
| actor_type | AGENT, SERVICE, or HUMAN |
| action | Action performed |
| input_reference | Reference to the input or evidence used |
| output_reference | Reference to the resulting decision or output |
| decision_rationale | Explanation or reference to the decision rationale |
| model_version | Relevant model or agent version |
| rule_version | Relevant detection or regulatory rule version |
| previous_hash | Hash of the preceding audit entry |
| event_hash | Cryptographic hash of the current entry |
| digital_signature | Signature used to verify authenticity |
| outcome | SUCCESS, FAILURE, or REQUIRES_REVIEW |

Sensitive information should be referenced through protected evidence storage rather than copied unnecessarily into audit records.

## 5. Cryptographic Hash Chaining

The system should maintain an ordered chain of audit events.

For each new event:

1. Retrieve the hash of the previous event.
2. Construct a canonical representation of the new event.
3. Include the previous hash in the new event.
4. Calculate a cryptographic hash using SHA-256 or a stronger approved algorithm.
5. Digitally sign the resulting record.
6. Store the event and its integrity metadata in immutable storage.

Conceptual formula:

`event_hash = SHA256(canonical_event_data + previous_hash)`

The first event in a chain uses a defined genesis value.

Any change to an earlier event should invalidate the hashes of subsequent events, making tampering detectable.

Hash chaining must be supplemented by protected signing keys, access controls, periodic integrity verification, and secure backups.

## 6. Agent-Specific Audit Events

### Transaction Monitor (TM-001)
Record transaction ingestion references, monitoring rules evaluated, detected patterns, confidence scores, and alert decisions.

### Communication Scanner (CS-002)
Record communication evidence references, scanning outcomes, risk indicators, and alert decisions. Protect confidential and privileged communications.

### Regulatory Update Tracker (RUT-003)
Record regulatory source references, retrieved updates, publication dates, effective dates, impact assessments, and notifications.

### Report Generator (RG-004)
Record report requests, evidence references, report versions, validation outcomes, approvals, and distribution events.

## 7. Human Decision Audit

Every human intervention must record:

- Reviewer identity and role.
- Case ID and decision timestamp.
- Original agent recommendation.
- Human decision: APPROVE, REJECT, OVERRIDE, or REQUEST_MORE_INFORMATION.
- Reason for the decision.
- Evidence reviewed.
- Authorisation level.
- Any subsequent escalation or reassignment.

Human overrides must never silently replace the original agent recommendation. Both the recommendation and the final human decision must remain traceable.

## 8. Audit Trail Reconstruction

An authorised reviewer should be able to reconstruct a compliance case in chronological order.

The reconstructed history must include:

1. Initial detection signal.
2. Evidence references and agent confidence assessments.
3. Inter-agent messages and responses.
4. Conflict-resolution outcomes.
5. Escalation triggers and assigned review tiers.
6. Human decisions and overrides.
7. Report generation, validation, and distribution.
8. Relevant system errors and recovery actions.

Case ID and trace ID must support end-to-end retrieval.

## 9. Access Control and Security

- Apply role-based access control.
- Restrict audit administration to specifically authorised personnel.
- Encrypt audit records in transit and at rest.
- Protect signing keys using an approved key-management system.
- Log all audit-record access and administrative actions.
- Separate audit review permissions from audit modification and configuration permissions.
- Test backup restoration and integrity verification.
- Apply legal holds when required.

## 10. Monitoring and Integrity Verification

The system must monitor:

- Missing audit events.
- Failed event ingestion.
- Invalid digital signatures.
- Hash-chain verification failures.
- Unexpected timestamp discrepancies.
- Unauthorised access attempts.
- Attempts to modify or delete protected records.
- Audit storage and backup failures.

Critical integrity failures must trigger immediate security investigation and escalation.

## 11. Retention and Regulatory Alignment

Audit records must follow the retention periods defined in `retention-policy.md`.

The design references SEC Rule 17a-4(f) and equivalent requirements in other jurisdictions. Legal and compliance teams must validate the applicable requirements before production deployment.

## 12. Ownership and Review

Compliance Technology owns the implementation of this specification. Information Security, Legal, Compliance, and Internal Audit should review the controls.

This document must be reviewed whenever the system architecture, cryptographic controls, or applicable regulatory obligations change.

**Document Status:** Draft — proposed audit architecture specification.
