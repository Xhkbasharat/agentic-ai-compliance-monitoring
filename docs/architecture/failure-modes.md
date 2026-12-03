# Failure Modes and Recovery

## 1. Transaction Monitor Failure
- **Risk:** Transaction data is not processed.
- **Impact:** Suspicious transactions may go undetected.
- **Recovery:** Retry processing and alert the system operator.

## 2. Communication Scanner Failure
- **Risk:** Communications are not scanned.
- **Impact:** Potential misconduct may be missed.
- **Recovery:** Queue unprocessed messages and resume scanning after recovery.

## 3. Regulatory Update Tracker Failure
- **Risk:** Regulatory changes are not detected.
- **Impact:** Compliance requirements may become outdated.
- **Recovery:** Retry source checks and flag stale regulatory data.

## 4. Report Generator Failure
- **Risk:** Compliance reports are not produced.
- **Impact:** Compliance teams may not receive complete findings.
- **Recovery:** Preserve agent findings and regenerate the report.

## 5. Communication Failure Between Agents
- **Risk:** Messages are delayed, lost, or duplicated.
- **Impact:** Incomplete or inconsistent decisions.
- **Recovery:** Use retries, message identifiers, and a dead-letter queue.

## 6. Data Source Failure
- **Risk:** An external data source becomes unavailable.
- **Impact:** Monitoring may be incomplete.
- **Recovery:** Record the outage, retry safely, and notify operators.

## 7. Security Incident
- **Risk:** Unauthorised access or data exposure.
- **Impact:** Confidentiality and system integrity may be compromised.
- **Recovery:** Restrict affected access, preserve audit evidence, and initiate incident response.

## 8. General Resilience Measures
- Monitor agent health using heartbeats.
- Record failures and recovery actions.
- Avoid silently dropping messages.
- Escalate unresolved failures to human operators.
