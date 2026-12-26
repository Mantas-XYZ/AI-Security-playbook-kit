# AI Security Playbook Kit

Copy-and-paste templates, checklists and configuration baselines for adopting AI securely at a company of about 50 to 1,000 people.

They come from the illustrated handbook **Secure AI at Work** by The AI CISO, where each one is explained in its chapter.
Take them, fill the blanks (`___`), and adapt them to your company.

## How to use it

1. Find the template you need in the table below.
2. Copy the file, or the part you need, into your own wiki, policy store or repository.
3. Fill the blanks and delete the options that don't apply (`on / off`, `A / B / C`).
4. Give each filled-in copy an owner and a review date.

The sources behind the book, chapter by chapter, are in [SOURCES.md](SOURCES.md).

## Part I · The thinking

| Template | What it is for | Explained in |
|---|---|---|
| [Five questions to find the AI already in use](01-thinking/find-ai-in-use.md) | Send to team leads, finance, IT, developers and vendors to build the first AI inventory. | Chapter 1 |
| [One-page architecture check](01-thinking/architecture-check.md) | Check any AI system against the security principles before it goes live. | Chapter 2 |

## Part II · Governance

| Template | What it is for | Explained in |
|---|---|---|
| [Terms of reference for the AI steering group](02-governance/steering-group-terms-of-reference.md) | Who sits on the group, what it decides and how often it meets. | Chapter 3 |
| [AI request form](02-governance/ai-request-form.md) | The intake form for a new AI tool, connector, agent or use case. | Chapter 4 |
| [AI acceptable use policy](02-governance/ai-acceptable-use-policy.md) | The short policy every employee reads. | Chapter 4 |
| [AI policy](02-governance/ai-policy.md) | The full company AI policy. | Appendix A |
| [AI regulation check (one page)](02-governance/ai-regulation-check.md) | Which laws and frameworks apply to a use, and what each asks. | Chapter 5 |
| [AI vendor questions](02-governance/ai-vendor-questions.md) | Questions to send to an AI vendor before you buy. | Appendix A |
| [AI risk register](02-governance/ai-risk-register.md) | Fields, rating and starter rows for tracking AI risks. | Appendix A |
| [AI exception request](02-governance/ai-exception-request.md) | Ask for, decide and close an exception to the AI policy. | Appendix A |

## Part III · Safeguards

| Template | What it is for | Explained in |
|---|---|---|
| [Data-to-tool matrix and approval gates](03-safeguards/data-to-tool-matrix.md) | Which data classes may go into which AI tools, and the gates a tool passes to be approved. | Chapter 6 |
| [Agent approval card](03-safeguards/agent-approval-card.md) | The one-page record for approving an agent: tools, data, autonomy, owner and kill switch. | Chapter 7 |
| [AI incident first-hour card](03-safeguards/ai-incident-first-hour-card.md) | What to do in the first hour of an AI incident. | Chapter 8 |
| [AI assistant hardening baseline](03-safeguards/ai-assistant-hardening-baseline.md) | Vendor-neutral settings for any AI assistant, with owner and a done check. | Appendix A |

## Part IV · Product playbooks

| Template | What it is for | Explained in |
|---|---|---|
| [Harness evaluation questions](04-playbooks/harness-evaluation-questions.md) | Ten questions to ask about any coding agent or agent platform in intake. | Chapter 10 |
| [Claude hardening checklist](04-playbooks/claude/claude-hardening-checklist.md) | Organisation settings for Claude Team or Enterprise, in order, with owner and a done check. | Chapter 11 |
| [Claude Code managed settings](04-playbooks/claude/managed-settings.json) | A starting policy for Claude Code on macOS and Linux; read the [notes](04-playbooks/claude/README.md) first. | Chapter 11 |
| [Claude settings](04-playbooks/claude/claude-settings.md) | Every setting the playbook checked, with layer, recommended value, reason and source. | Chapter 11 |
| [Copilot readiness checklist](04-playbooks/microsoft-365-copilot/copilot-readiness-checklist.md) | What to finish before Microsoft 365 Copilot licences go out, and the pilot gates. | Chapter 12 |
| [Copilot settings](04-playbooks/microsoft-365-copilot/copilot-settings.md) | The same for Microsoft 365 Copilot and GitHub Copilot's cloud agent. | Chapter 12 |
| [ChatGPT hardening checklist](04-playbooks/chatgpt/chatgpt-hardening-checklist.md) | Workspace settings for ChatGPT Business or Enterprise, with owner and done check. | Chapter 13 |
| [ChatGPT settings](04-playbooks/chatgpt/chatgpt-settings.md) | The same for ChatGPT and Codex. | Chapter 13 |
| [Open-weight model intake checklist](04-playbooks/open-weight-models/open-weight-model-intake-checklist.md) | Admit an open-weight model: licence, provenance, file format, scan and evaluation. | Chapter 14 |
| [Open-weight model settings](04-playbooks/open-weight-models/open-weight-settings.md) | Loading rules, a local runtime and a self-hosted server. | Chapter 14 |
| [MCP server vetting checklist](04-playbooks/mcp-gateways/mcp-server-vetting-checklist.md) | Vet an MCP server before it goes on the approved list. | Chapter 15 |
| [MCP gateway policy starter](04-playbooks/mcp-gateways/mcp-gateway-policy-starter.md) | A starting policy for the registry, sign-in, tool filtering and logs. | Chapter 15 |
| [MCP gateways compared](04-playbooks/mcp-gateways/mcp-gateways-compared.md) | Seven gateways: what each does, its main gap and what to set first. | Chapter 15 |
| [Pre-launch security review](04-playbooks/custom-ai-apps/pre-launch-security-review.md) | The checks an app on a model API passes before launch. | Chapter 16 |
| [Threat-model starter](04-playbooks/custom-ai-apps/threat-model-starter.md) | Questions to threat-model an app on a model API. | Chapter 16 |
| [Model platform settings](04-playbooks/custom-ai-apps/model-platform-settings.md) | Retention, identity, logging, region and guardrails on five model platforms. | Chapter 16 |
| [Product evaluation scorecard and exit plan](04-playbooks/comparing-options/product-evaluation-scorecard.md) | Score candidate AI products on the same criteria, and plan the exit. | Chapter 17 |
| [Coding agents compared](04-playbooks/comparing-options/coding-agents-compared.md) | Claude Code, GitHub Copilot's coding agent and Codex on six questions. | Chapter 17 |
| [List prices](04-playbooks/comparing-options/list-prices.md) | Published seat prices, minimums and terms, with the check date. | Chapter 17 |

## Part V · Running it

| Template | What it is for | Explained in |
|---|---|---|
| [AI factory workspace request and promotion checklist](05-running-it/ai-factory-workspace-and-promotion.md) | Request a sandboxed workspace, and take a result from the factory to production. | Chapter 9 |
| [First 90 days plan tracker](05-running-it/first-90-days-plan-tracker.md) | The 90-day plan with owners, effort and gates. | Chapter 18 |
| [AI metrics](05-running-it/ai-metrics.md) | Twenty metrics with source, baseline and starting target; the first eight are in the book. | Chapter 18 |
| [Day-90 board update](05-running-it/day-90-board-update.md) | A one-page update for the board at day 90. | Chapter 18 |

## Settings and product names change

Product settings, plan names and defaults change often.
Every playbook file carries the date it was checked; check the vendor's current documentation before you change a production tenant.

## Independence

The book and this kit are independent of every vendor they cover.
Product names are trademarks of their owners and are used only to identify the products.

## Licence

- Templates and checklists (`.md`): [Creative Commons Attribution 4.0](LICENSE-CONTENT.md). Reuse and adapt them; credit *Secure AI at Work* (The AI CISO).
- Configuration files (`.json`, `.yaml` and similar): [MIT](LICENSE).

No template is legal advice. Have counsel review policies before you adopt them.
