# Message Routing Logic

## 1. Agent Routing

| Sending Agent | Receiving Agent | Purpose |
|---|---|---|
| TM | CS | Request communication evidence related to a transaction |
| TM | RG | Submit transaction findings |
| CS | TM | Share communication evidence relevant to transactions |
| CS | RG | Submit communication findings |
| RUT | TM | Share regulatory changes affecting transaction monitoring |
| RUT | CS | Share regulatory changes affecting communication monitoring |
| RUT | RG | Submit regulatory impact updates |
| TM, CS, RUT | RG | Provide findings for consolidated reports |

## 2. Priority Classification

| Priority | Level | Target Acknowledgement SLA |
|---|---|---|
| 1 | CRITICAL | 1 minute |
| 2 | HIGH | 5 minutes |
| 3 | MEDIUM | 15 minutes |
| 4 | LOW | 1 hour |
| 5 | INFORMATIONAL | 4 hours |

These are proposed internal targets and must be validated during deployment.

## 3. Routing Rules
- Route ALERT messages to the relevant specialist agent and Report Generator.
- Route QUERY messages to the agent responsible for the requested information.
- Route RESPONSE messages to the original sender using the correlation ID.
- Route UPDATE messages to agents affected by the update.
- Send HEARTBEAT messages to the system monitoring service.
- Route ESCALATION messages to the appropriate human review tier.

## 4. Error Handling
- Apply configurable timeouts to message delivery.
- Retry temporary failures with exponential backoff.
- Prevent duplicate processing using message IDs.
- Move messages to a dead-letter queue after the maximum retry limit.
- Alert operators when critical messages cannot be delivered.

## 5. Versioning
- Use semantic versioning for protocol changes.
- Validate messages against the declared schema version.
- Maintain compatibility during controlled upgrades.

## 6. Bandwidth and Back-Pressure
- Apply queue limits and message-size limits.
- Prioritise CRITICAL and HIGH messages during congestion.
- Use rate limiting to protect overloaded agents.
- Pause or slow message producers when queues approach capacity.
- Monitor queue depth and processing latency.
