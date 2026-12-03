# Transaction Monitor (TM-001)

## 1. Purpose
Continuously monitor trading and financial transaction activity to identify unusual patterns that may indicate regulatory violations.

## 2. Responsibilities
- Detect insider trading patterns.
- Identify market manipulation, including spoofing, layering, and wash trading.
- Detect front-running and late trading.
- Monitor excessive position concentration.
- Monitor jurisdiction-specific regulatory thresholds.
- Analyse transaction patterns across multiple time windows.
- Identify unusual counterparty concentrations and circular trading.
- Detect correlated activity across markets and instruments.

## 3. Inputs
- Trade and order records
- Transaction timestamps
- Instrument and asset-class information
- Counterparty data
- Market data
- Position and exposure records
- Applicable regulatory thresholds

## 4. Outputs
- Transaction surveillance alerts
- Violation category and severity
- Confidence score
- Supporting transaction evidence
- Relevant time windows
- Case references for further investigation

## 5. Detection Capabilities
- Statistical anomaly detection
- Threshold monitoring
- Temporal pattern analysis
- Counterparty analysis
- Cross-market surveillance

## 6. Agent Coordination
- Sends transaction alerts to the Communication Scanner when related communications may provide evidence.
- Requests regulatory context from the Regulatory Update Tracker.
- Sends validated findings and evidence to the Report Generator.
- Participates in consensus resolution when agent assessments conflict.

## 7. Constraints
- Cannot access raw customer communications; relies on the Communication Scanner.
- Confidence scores must be calibrated against historical false-positive rates.
- Cannot issue trading halts autonomously.
- Must operate within defined computational resource boundaries.
- Must maintain sub-second latency for real-time monitoring.

## 8. Security and Audit
- Authenticate all inter-agent messages.
- Protect transaction data through encryption and access controls.
- Record detection events, confidence scores, evidence references, and agent decisions.

## 9. Performance Measures
- Detection accuracy
- False-positive rate
- Detection latency
- Processing throughput
- Agent availability
