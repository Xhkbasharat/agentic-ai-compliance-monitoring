# Monitoring Dashboard Specification

## 1. Purpose

This document defines the monitoring dashboard for the Multi-Agent Compliance Monitoring System.

The dashboard provides operational visibility into agent health, compliance detection effectiveness, and escalation activity. It is designed for technology operations, compliance analysts, managers, and senior leadership.

## 2. Dashboard Structure

The dashboard contains three mandatory panels:

1. System Health
2. Compliance Effectiveness
3. Operational Intelligence

Each panel must support relevant time filters, historical comparisons, and role-appropriate access.

## 3. Panel One: System Health

**Objective:** Monitor the availability, reliability, and processing performance of all four agents and their supporting infrastructure.

### 3.1 Agent Status

Display the current status of:

- Transaction Monitor (TM-001)
- Communication Scanner (CS-002)
- Regulatory Update Tracker (RUT-003)
- Report Generator (RG-004)

Suggested status values:

- HEALTHY
- DEGRADED
- UNAVAILABLE
- RECOVERING

Monitor agent heartbeats. The proposed default heartbeat interval is 30 seconds.

### 3.2 Message Queue Health

Display:

- Current queue depth.
- Message throughput.
- Pending message count.
- Failed delivery count.
- Retry count.
- Dead-letter queue volume.

Proposed thresholds:

| Queue Utilisation | Status |
|---|---|
| Below 80% | Normal |
| 80% to below 95% | Warning |
| 95% or above | Critical |

### 3.3 Processing Latency

Display P50, P95, and P99 processing latency for:

- Agent execution.
- Inter-agent message delivery.
- Detection workflows.
- Escalation workflows.
- Report generation.

### 3.4 Infrastructure Metrics

Monitor:

- CPU utilisation.
- Memory utilisation.
- Network utilisation.
- Storage capacity.
- Service availability.
- Error rates.

Use statistical process control or approved alert thresholds to identify abnormal error-rate changes.

## 4. Panel Two: Compliance Effectiveness

**Objective:** Measure whether the system detects compliance risks accurately and processes them within operational expectations.

### 4.1 Detection Performance

Display:

- Detection volume by violation type.
- Detection volume by agent.
- Daily, weekly, and monthly detection trends.
- Detection rates by jurisdiction.
- Detection latency.

### 4.2 False-Positive Monitoring

Display false-positive rates by:

- Agent.
- Violation type.
- Detection rule.
- Jurisdiction.
- Time period.

Include the CS-18 legitimate block-trade scenario as a validation reference. It must be correctly classified as a false positive and must not be escalated.

### 4.3 Case Resolution Metrics

Track:

- Time from detection to initial review.
- Time from detection to escalation.
- Time from escalation to human decision.
- Time from detection to case resolution.
- Open and overdue cases.

### 4.4 Regulatory Reporting Quality

Display:

- Regulatory filing accuracy.
- Filing timeliness.
- Reports pending approval.
- Reports rejected during validation.
- Reporting status by jurisdiction.

## 5. Panel Three: Operational Intelligence

**Objective:** Provide management with insight into workload, escalation patterns, and human oversight.

### 5.1 Escalation Analytics

Display escalation volume by:

- Escalation tier.
- Agent.
- Violation type.
- Jurisdiction.
- Severity.
- Time period.

The escalation tiers are:

1. Analyst
2. Senior Analyst
3. Manager
4. Director / Chief Compliance Officer

### 5.2 Human Decision Metrics

Track:

- Human approval rate.
- Human rejection rate.
- Override rate.
- Requests for additional information.
- Average human response time.
- Cases pending human review.

### 5.3 Workload and Operational Trends

Display:

- Active cases by review tier.
- Cases assigned per analyst.
- Escalation backlog.
- Overdue review tasks.
- Case resolution trends.

## 6. Filters and Drill-Down

The dashboard should support filtering by:

- Date range.
- Agent.
- Case ID.
- Violation type.
- Risk severity.
- Jurisdiction.
- Escalation tier.
- Case status.

Authorised users should be able to drill down from aggregate metrics into individual cases and their associated audit records.

## 7. Alerting Requirements

Generate operational alerts for:

- Agent heartbeat failures.
- Agent unavailability.
- Queue utilisation reaching warning or critical thresholds.
- Abnormal processing latency.
- Increased error rates.
- Failed audit ingestion.
- Critical compliance detections.
- Overdue escalations.
- Report-generation failures.

Alerts must be routed according to severity and the escalation framework.

## 8. Access Control

Dashboard access must follow role-based access control.

| Role | Access |
|---|---|
| Compliance Analyst | Assigned cases and operational metrics |
| Senior Analyst | Team cases and escalation metrics |
| Compliance Manager | Department-level performance and workload |
| Director / CCO | Executive compliance and operational overview |
| Technology Operations | Infrastructure and system health |
| Internal Audit | Authorised historical and audit views |

Sensitive case details must only be available to authorised users.

## 9. Data Sources

Dashboard metrics should be derived from:

- Agent lifecycle logs.
- Detection event logs.
- Inter-agent communication logs.
- Escalation records.
- Human decision records.
- Report generation logs.
- System performance metrics.
- Security events.
- Immutable audit records.

Metric definitions and calculations must be documented to ensure consistent interpretation.

## 10. Availability and Reliability

The dashboard should:

- Display the timestamp of the latest successful data refresh.
- Identify stale or unavailable data.
- Avoid presenting missing data as zero.
- Preserve historical metrics.
- Provide authorised export capabilities.
- Record administrative changes and access to sensitive views.

## 11. Success Criteria

The dashboard is considered operationally complete when:

- All four agents have visible health status.
- Queue utilisation and latency are monitored.
- All three required dashboard panels are implemented.
- Detection and false-positive trends are measurable.
- Escalation and human decision metrics are available.
- Users can filter and investigate individual cases.
- Access controls protect sensitive information.

## 12. Ownership and Review

Technology Operations owns infrastructure monitoring. Compliance Operations owns compliance effectiveness metrics. Compliance Management owns operational intelligence and escalation oversight.

The dashboard design must be reviewed periodically and whenever system architecture or regulatory requirements change.

**Document Status:** Draft — proposed monitoring dashboard specification.
