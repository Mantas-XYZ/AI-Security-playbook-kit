# AI metrics

Companion to chapter 18 of *Secure AI at Work*, which starts with eight of these. Add the others when their trigger arrives. Record a baseline for each, count from a log or console where you can, and mark estimates as estimates.

## Adoption, value and speed

| Metric | Source | Baseline from | Starting target | Read more |
|---|---|---|---|---|
| Active users against licences (value, board) | Admin console | Pilot start | 60% weekly, as at the gate | Chapter 18 |
| Use cases live | Inventory | Pilot start | Rising each quarter | Chapter 4 |
| Time people say they save (value, estimate) | Short user survey | Pilot start | Reported, marked as an estimate | Chapter 3 |
| Spend per active user against the pilot estimate (value) | Invoices, admin console | Pilot | Within the estimate | Chapter 17 |
| Days from request to decision (speed, board) | Request route, intake | First request | Fast lane within two working days | Chapter 4 |
| Minutes to revoke a connector (speed) | Drill record | First drill | 30 minutes in working hours | Chapter 7 |
| Days to answer a customer's AI questionnaire (speed) | Sales or bid team | First questionnaire | Falling | Chapter 5 |

## Exposure you can count within the 90 days

| Metric | Source | Baseline from | Starting target | Read more |
|---|---|---|---|---|
| Share of AI use on approved tools (board) | AI sign-ins or proxy hits | Day-30 inventory | Rising each month | Chapter 4 |
| Tools behind sign-on with logs exported | Identity provider, log store | Day-30 inventory | All approved tools | Chapter 6 |
| Incidents and near misses (board) | Incident log | Day 1 | Each one reviewed, with an owner | Chapter 8 |
| Exceptions past their end date | Exception register | Intake opens | None | Chapter 4 |
| Confidential sites open to everyone | Sharing report | First report | None before each wave | Chapter 12 |
| Live AI uses without an owner, an inventory entry and a review date | Inventory | Intake opens | None | Chapter 4 |

## Exposure that starts when its trigger arrives

| Metric | Source | Baseline from | Starting target | Read more |
|---|---|---|---|---|
| Approvals each approver sees a day, and the share rejected | Approval logs | First agent with approvals | Few enough that each one is read | Chapter 3 |
| Agents that read untrusted content, hold private data and can send data out, with no approval step | Agent inventory | First agent | None | Chapter 2 |
| Coding agents, MCP servers and models in use but not in the registry or mirror | Endpoint inventory, proxy logs, AI admin consoles | First inventory | None after 90 days | Chapter 15 |
| Calls with a shared credential on servers where people have different rights | Gateway or vendor logs | First gateway | None | Chapter 15 |
| Inference ports open to the internet, and API keys without an expiry or a living owner | External scan, key inventory | First scan | None | Chapter 14 and Chapter 16 |
| Apps whose evaluation set didn't run on the last change or model upgrade | Release records | First app you build | None | Chapter 16 |
| Approved tools with an exit plan reviewed in the last year | Exit plans | First renewal | All | Chapter 17 |

Owner: security lead · Next review: ___
