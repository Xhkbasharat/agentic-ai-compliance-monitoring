# Consensus Algorithm

## 1. Objective
Resolve conflicting assessments from the Transaction Monitor (TM), Communication Scanner (CS), and Regulatory Update Tracker (RUT).

## 2. Selected Approach
Use a hybrid weighted-voting and Bayesian approach.

Each agent submits:
- Finding and violation category
- Confidence score between 0 and 1
- Supporting evidence
- Applicable regulatory references
- Timestamp and agent ID

## 3. Agent Weights
Initial domain weights:

| Agent | Weight |
|---|---:|
| TM | 0.40 |
| CS | 0.35 |
| RUT | 0.25 |

Only agents relevant to a case participate. Recalculate weights proportionally among participating agents.

## 4. Weighted Confidence
For each proposed finding:

Weighted Score = Sum of (Agent Weight × Agent Confidence)

Normalise participating agent weights so their total equals 1.

## 5. Decision Rules
- Score >= 0.80: Strong support for the finding.
- Score >= 0.60 and < 0.80: Moderate support; request additional evidence.
- Score < 0.60: Insufficient consensus; retain as unresolved.
- Material disagreement between agents: initiate conflict review.
- Critical risk indicators must be escalated even if consensus is not reached.

## 6. Bayesian Evidence Update
Where independent evidence is available, update the prior probability using:

Posterior Odds = Prior Odds × Likelihood Ratio

Posterior Probability = Posterior Odds / (1 + Posterior Odds)

Evidence dependence must be considered to avoid double-counting correlated signals.

## 7. Tie-Breaking
1. Prefer the assessment supported by stronger verified evidence.
2. Give domain-specific findings greater weight to the responsible specialist agent.
3. Request additional evidence when a tie remains.
4. Escalate unresolved material conflicts to a human compliance reviewer.

## 8. Pseudocode

1. Collect assessments from relevant agents.
2. Validate agent identity, evidence, and confidence scores.
3. Remove duplicate or invalid assessments.
4. Normalise weights for participating agents.
5. Calculate weighted confidence for each finding.
6. Update confidence using independent evidence where available.
7. Apply decision thresholds.
8. Escalate critical risks and unresolved material conflicts.
9. Record the inputs, calculations, decision, and reviewer actions.

## 9. Audit Trail
Record:
- All agent assessments and evidence references
- Agent weights and confidence scores
- Consensus calculations
- Conflicts and tie-breaking decisions
- Escalation decisions
- Human overrides and rationale
- Final outcome and timestamp

## 10. Determinism
Use fixed thresholds, versioned weights, defined rounding rules, and recorded inputs so the same evidence produces the same result.
