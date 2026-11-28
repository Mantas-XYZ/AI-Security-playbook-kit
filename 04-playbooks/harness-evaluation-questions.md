# Harness evaluation questions

> From *Secure AI at Work*, Chapter 9. Ten questions to ask in intake about any coding agent or agent platform, with the answer to look for on a laptop and the route to yes when an answer falls short.

| # | Question | Good answer for a laptop | If not, the route to yes |
|---|---|---|---|
| 1 | What runs without a person, and what reviews it: rules, a classifier, nothing? | Risky actions need approval or a reviewer | Pilot only, in a cloud environment |
| 2 | Is there an operating-system sandbox, is it on by default, what does it cover? | Yes, on, shell commands at least | Cloud development environment only |
| 3 | Can commands reach any host by default? Can you set an allow list? | Network off or allow-listed | Cloud environment, no company secrets |
| 4 | Can IT push settings that users and projects can't override? Which plan does that need? | Yes, on your plan | Pilot only, with written rules |
| 5 | Can the agent edit its own settings, rules or configuration files? | No | Not approved |
| 6 | Who can add MCP servers, plugins or hooks? Can you allow only approved ones? | Admin-approved list | Extensions off |
| 7 | Does the vendor train on your code or prompts? How long does it keep them, and where? | No training; retention you accept | Public or test repositories only |
| 8 | Does it use company sign-on, and do leavers lose access? | SSO and provisioning | Named users, reviewed monthly |
| 9 | Can you cap turns, run time and spend, including in CI runs that skip prompts? | Yes | No unattended runs |
| 10 | What does it log, can logs reach your store, and how fast are advisories fixed? | Logs exported; updates within days | Pilot only, re-check quarterly |

Owner: security lead. Evidence: vendor documentation and the hands-on test. Re-run on each major version, or every quarter.
