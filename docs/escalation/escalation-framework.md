# Human-in-the-Loop Escalation Framework

## 1. Purpose
Ensure that serious, uncertain, or unresolved compliance findings receive appropriate human review.

## 2. Escalation Tiers

### Tier 1: Analyst
- Reviews routine alerts.
- Validates evidence and removes confirmed false positives.
- Refers unresolved cases to the Senior Analyst.

### Tier 2: Senior Analyst
- Reviews complex or repeated alerts.
- Evaluates conflicting agent findings.
- Refers high-risk cases to the Manager.

### Tier 3: Manager
- Reviews significant compliance incidents.
- Coordinates investigations and remediation.
- Refers critical or material cases to the Director/CCO.

### Tier 4: Director / Chief Compliance Officer
- Reviews critical compliance matters.
- Approves major compliance actions.
- Oversees regulatory notification and reporting decisions.

## 3. Escalation Triggers
Escalate when:
- A critical-risk finding is detected.
- Multiple agents identify related suspicious activity.
- Material evidence conflicts remain unresolved.
- An agent detects a potential regulatory breach.
- A case exceeds its assigned review SLA.
- A security or data-integrity incident affects monitoring.

## 4. Decision Support Package
Every escalated case must include:
- Case ID and timestamp
- Detection source and involved agents
- Violation category and severity
- Confidence scores and consensus result
- Supporting evidence and source references
- Relevant regulatory provisions
- Previous actions and communication history
- Recommended next steps
- Audit trail reference

## 5. Human Override Controls
- Only authorised reviewers may approve or override agent recommendations.
- Record reviewer identity, role, timestamp, decision, and rationale.
- Require additional approval for material regulatory filing decisions.
- Preserve the original agent assessment.
- Never allow an override to erase audit evidence.

## 6. SLA and Re-escalation
- Assign a review deadline to every escalation.
- Monitor pending cases against their SLA.
- Automatically notify the next tier when an SLA is missed.
- Record missed deadlines and re-escalation events.

## 7. Feedback Loop
- Record human decisions and corrections.
- Review recurring false positives and missed detections.
- Use approved feedback to improve agent rules and models.
- Validate changes before deployment.

## 8. Regulatory Filing Control
The system may prepare regulatory filing drafts, but must not submit them without human authorisation and required dual sign-off.

## 9. Audit Requirements
Record every escalation, assignment, review, decision, override, approval, and resolution with timestamps and reviewer identity.
