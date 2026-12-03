# Agent Capability Matrix and Boundaries

## 1. Capability Matrix

| Capability | Transaction Monitor (TM) | Communication Scanner (CS) | Regulatory Update Tracker (RUT) | Report Generator (RG) |
|---|---|---|---|---|
| Transaction pattern detection | Primary | No | Regulatory context | Reports findings |
| Communication surveillance | No | Primary | Regulatory context | Reports findings |
| Regulatory feed monitoring | No | No | Primary | Reports updates |
| Regulatory impact assessment | Supports | Supports | Primary | Reports assessments |
| Cross-agent evidence compilation | Provides evidence | Provides evidence | Provides evidence | Primary |
| Alert generation | Primary | Primary | Primary | No |
| Conflict resolution | Participates | Participates | Participates | Records outcome |
| Human escalation | Triggers | Triggers | Triggers | Documents decisions |
| Regulatory report preparation | Supplies data | Supplies data | Supplies regulatory context | Primary |

## 2. Agent Boundaries

### TM — Transaction Monitor
- Owns transaction and trading surveillance.
- Does not access raw customer communications.
- Requests communication evidence from CS when needed.
- Cannot independently issue trading halts.

### CS — Communication Scanner
- Owns communication surveillance and record-keeping checks.
- Cannot decrypt end-to-end encrypted communications.
- Cannot independently determine legal privilege.
- Applies privacy and retention controls.

### RUT — Regulatory Update Tracker
- Owns regulatory source monitoring and preliminary impact assessment.
- Cannot provide definitive legal interpretations.
- Cannot independently change compliance rules.
- Requires human validation of impact assessments.

### RG — Report Generator
- Owns report compilation, formatting, and distribution workflows.
- Cannot independently approve or submit regulatory filings.
- Requires dual human sign-off for regulatory submissions.
- Cannot include privileged materials without legal clearance.

## 3. Boundary Contracts Between Agent Pairs

### TM ↔ CS
TM requests relevant communication evidence when transaction patterns require contextual analysis. CS returns authorised findings and source references, not unrestricted communication archives.

### TM ↔ RUT
RUT supplies applicable regulatory updates and thresholds. TM applies approved monitoring parameters and reports potential implementation gaps.

### TM ↔ RG
TM supplies transaction alerts, confidence scores, and supporting evidence. RG preserves source attribution and reports unresolved findings.

### CS ↔ RUT
RUT supplies regulatory requirements for communications monitoring and record retention. CS reports potential gaps and surveillance findings.

### CS ↔ RG
CS supplies authorised communication findings and evidence references. RG applies privacy, privilege, and distribution restrictions.

### RUT ↔ RG
RUT supplies regulatory updates, deadlines, and impact assessments. RG incorporates validated information into relevant reports.

## 4. Shared Responsibility Protocol
1. The detecting agent creates an alert with a unique identifier.
2. The detecting agent identifies other agents whose expertise is required.
3. Agents exchange structured messages using the communication protocol.
4. Each agent retains responsibility for its own specialist assessment.
5. Conflicting findings are sent through the documented consensus process.
6. Unresolved or high-risk cases enter the human escalation framework.
7. RG compiles the final evidence package and records human decisions.

## 5. Coverage Gaps and Mitigations

| Potential gap | Risk | Mitigation |
|---|---|---|
| Encrypted communications unavailable | Relevant evidence may be missed | Flag coverage limitation and request lawful alternative evidence |
| Ambiguous regulatory language | Incorrect interpretation | Refer to legal and compliance specialists |
| Incomplete source data | False or missed detections | Apply data-quality checks and flag uncertainty |
| Unmapped regulatory obligation | Monitoring gap | Maintain human-reviewed regulatory coverage register |
| Privileged communication detected | Improper access or disclosure | Restrict access and request legal review |
| Conflicting agent conclusions | Inconsistent decisions | Apply consensus and escalation procedures |

## 6. Proposed Performance SLAs

These are initial design targets and require validation through testing.

| Agent | Throughput target | Latency target | Accuracy target | Availability target |
|---|---|---|---|---|
| TM | Support 2.4 million transactions/day | Sub-second real-time detection | Calibrate against historical false positives | 99.9% |
| CS | Support 850,000 communications/day | Near-real-time scanning | Validate precision and recall | 99.9% |
| RUT | Continuous monitoring of configured official sources | Alert on detected material updates within 15 minutes | Human-validated impact assessments | 99.5% |
| RG | Support scheduled and event-triggered reports | Critical reports within 15 minutes | Evidence and formatting validation | 99.5% |

## 7. Governance
- Changes to agent responsibilities require documented approval.
- No agent may bypass human authorisation requirements.
- All inter-agent exchanges must be traceable.
- Performance targets must be reviewed using operational evidence.
- Capability gaps and unresolved risks must be reported to compliance management.
