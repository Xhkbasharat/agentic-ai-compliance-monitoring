# CS-02: Market Manipulation – Spoofing in Futures Markets

## 1. Scenario Overview

An algorithmic trading desk places large limit orders in crude oil futures that are consistently cancelled within 200–500 milliseconds.

Orders are placed on one side of the market, followed by rapid execution on the opposite side. This pattern occurs 47 times during a single trading session.

**Primary Agent:** Transaction Monitor (TM-001)

**Complexity:** Medium

**Expected Outcome:** HIGH ALERT – Suspected spoofing or layering.

**Applicable Regulations:**
- Dodd-Frank Act Section 747
- Commodity Exchange Act (CEA) Section 4c(a)(5)
- CME Rule 575

## 2. Initial Detection

### Transaction Monitor (TM-001)

The Transaction Monitor continuously monitors crude oil futures order-book and execution data.

It identifies the following suspicious pattern:

- Large limit orders are repeatedly submitted.
- Orders are cancelled within 200–500 milliseconds.
- Orders appear on one side of the market.
- The trader executes transactions on the opposite side.
- The pattern repeats 47 times in one session.

**Illustrative confidence score:** 0.91

The system identifies a potential spoofing or layering pattern requiring investigation.

## 3. Detection Analysis

The Transaction Monitor evaluates:

| Detection factor | Observed behaviour |
|---|---|
| Order placement | Large limit orders |
| Cancellation time | 200–500 milliseconds |
| Trading pattern | Orders placed on one side, executions on the opposite side |
| Repetition | 47 occurrences |
| Instrument | Crude oil futures |
| Risk classification | HIGH |

The repeated pattern is treated as suspicious because the displayed orders may create a misleading impression of market demand or supply.

The system must preserve the original order and execution records for review.

## 4. Inter-Agent Communication

TM-001 is the primary detecting agent. It records the detection and sends an alert to the central orchestration system.

### Message 1: Transaction Monitor to Orchestrator

```json
{
  "message_id": "660e8400-e29b-41d4-a716-446655440001",
  "protocol_version": "1.0.0",
  "timestamp": "2026-12-03T11:00:00Z",
  "sender_agent_id": "TM-001",
  "recipient_agent_id": "ORCHESTRATOR",
  "message_type": "ALERT",
  "priority": 4,
  "trace_id": "660e8400-e29b-41d4-a716-446655440010",
  "correlation_id": null,
  "payload_schema": "market-manipulation-alert-v1",
  "payload": {
    "scenario_id": "CS-02",
    "instrument": "Crude oil futures",
    "detected_pattern": "Potential spoofing or layering",
    "large_order_cancellation_window_ms": "200-500",
    "repeated_occurrences": 47,
    "behaviour": "Large orders placed on one side followed by rapid execution on the opposite side",
    "recommended_action": "Preserve order-book and execution records and initiate compliance investigation"
  },
  "ttl_seconds": 300,
  "retry_count": 0,
  "audit_classification": "CONFIDENTIAL",
  "sender_signature": "illustrative-tm-signature",
  "nonce": "tm-cs02-20261203
