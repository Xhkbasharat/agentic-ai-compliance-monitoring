# Inter-Agent Communication Protocol

## 1. Purpose
This protocol defines how the Transaction Monitor (TM), Communication Scanner (CS), Regulatory Update Tracker (RUT), and Report Generator (RG) exchange information.

## 2. Supported Message Types
- ALERT: Reports a detected compliance risk.
- QUERY: Requests information from another agent.
- RESPONSE: Returns requested information.
- UPDATE: Shares new regulatory or operational information.
- HEARTBEAT: Reports agent health and availability.
- ESCALATION: Sends an issue for higher-level review.

## 3. Message Requirements
Every message must include:
- A unique message ID
- Protocol version
- Timestamp in UTC
- Sender and recipient agent IDs
- Message type
- Priority level
- Trace ID
- Structured payload
- Time-to-live (TTL)
- Retry count
- Audit classification
- Sender authentication signature
- Nonce for replay prevention

## 4. Priority Levels
1. CRITICAL
2. HIGH
3. MEDIUM
4. LOW
5. INFORMATIONAL

## 5. Delivery and Error Handling
- Retry temporary delivery failures.
- Use timeouts for unanswered requests.
- Send repeatedly failed messages to a dead-letter queue.
- Prevent duplicate processing using unique message IDs.
- Record delivery failures in the audit log.

## 6. Protocol Versioning
Use semantic versioning: MAJOR.MINOR.PATCH.
Maintain backward compatibility for minor updates where possible.

## 7. Security
- Authenticate sending agents.
- Encrypt messages in transit.
- Validate message schemas.
- Reject unauthorised or malformed messages.

## 8. Auditability
Record message creation, delivery, acknowledgement, failure, and processing events.
