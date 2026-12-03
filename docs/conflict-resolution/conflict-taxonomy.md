# Conflict Taxonomy

## 1. Purpose
Classify disagreements between agents and define how each conflict is handled.

## 2. Conflict Types

### Type 1: Detection Conflict
- Description: One agent detects a violation while another does not.
- Example: TM identifies suspicious trading activity, but CS finds no related communication evidence.
- Resolution: Review available evidence and calculate confidence scores.

### Type 2: Severity Conflict
- Description: Agents agree that an issue exists but disagree about its severity.
- Example: TM classifies a transaction as HIGH risk while another assessment suggests MEDIUM risk.
- Resolution: Apply the severity criteria and request additional evidence if needed.

### Type 3: Evidence Conflict
- Description: Agents provide contradictory or inconsistent evidence.
- Example: Transaction records and communication records show conflicting timelines.
- Resolution: Validate source records, timestamps, and evidence integrity.

### Type 4: Regulatory Interpretation Conflict
- Description: Agents disagree about the regulatory requirements applicable to an event.
- Example: RUT identifies a regulatory update that changes how a transaction pattern should be assessed.
- Resolution: Refer to the relevant regulatory source and request compliance review when interpretation remains uncertain.

### Type 5: Confidence Conflict
- Description: Agents assign significantly different confidence scores.
- Example: TM reports 0.90 confidence while CS reports 0.45.
- Resolution: Apply the consensus algorithm and examine evidence quality.

### Type 6: Data Quality Conflict
- Description: Agents receive incomplete, duplicated, or inconsistent data.
- Resolution: Flag the data issue, request correction, and avoid unsupported conclusions.

## 3. Conflict Resolution Process
1. Identify and classify the conflict.
2. Collect assessments and supporting evidence.
3. Validate data quality and agent authority.
4. Apply the consensus algorithm.
5. Request further evidence if necessary.
6. Escalate unresolved material conflicts to a human reviewer.
7. Record the final decision and rationale.

## 4. Escalation Conditions
Escalate when:
- A critical compliance risk is identified.
- Material evidence remains contradictory.
- Consensus cannot be reached.
- Regulatory interpretation requires human judgement.
- Data integrity is potentially compromised.

## 5. Audit Requirements
Record the conflict type, involved agents, evidence, confidence scores, resolution method, final decision, and timestamps.
