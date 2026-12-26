# Microsoft 365 Copilot and GitHub Copilot: all settings

Companion to chapter 12 of *Secure AI at Work*, which prints the settings that matter most and explains the thinking. Checked against the vendors' documentation on 9 December 2026; check again before you change a production tenant.

**Layer** says where a control is enforced. *Product setting*: an admin sets it in the console. *Harness*: a rule the agent itself applies, only as strong as the setting that delivers it. *Outside the product*: your identity provider, proxy, device management or log store enforces it.

## Labels and DLP

| Setting | Layer | Recommended | Why |
|---|---|---|---|
| Sensitivity labels | Product setting | Four labels (Public, Internal, Confidential, Restricted), published to everyone; manual on E3 and Business Premium, automatic on E5 | Without labels, DLP has nothing to act on; automatic labelling needs E5 or a Purview add-on ([source](https://learn.microsoft.com/en-us/office365/servicedescriptions/microsoft-365-service-descriptions/microsoft-365-tenantlevel-services-licensing-guidance/microsoft-purview-service-description)). |
| Encryption on Restricted (E3 or Business Premium) | Product setting | Encrypt without the extract right for most people | With the extract right granted widely, Copilot summarises the file for everyone who can open it ([source](https://learn.microsoft.com/en-us/purview/ai-m365-copilot)). |
| Block labelled files and emails (E5 or a Purview add-on) | Product setting | On for Confidential and Restricted | Left off, Copilot uses their content for anyone with access; with it on, they can still appear in citations ([source](https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about)). |
| Block prompts with sensitive information types (preview) | Product setting | On for card numbers, national ID and tax numbers, and IBANs | The block works for every Copilot and Copilot Chat user, and without it nothing stops a card number typed into a prompt ([source](https://learn.microsoft.com/en-us/office365/servicedescriptions/microsoft-365-service-descriptions/microsoft-365-tenantlevel-services-licensing-guidance/microsoft-purview-service-description)). |
| Block web search for those prompts (E5) | Product setting | On | Copilot still answers from internal data, and a query built from the blocked prompt stays away from Bing ([source](https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about)). |
| Exclude email from external senders (preview) | Product setting | Pilot it with one team first | Left off, any outsider's email can feed Copilot's answer; switched on, Copilot won't summarise customer emails, which some teams need; not supported for Cowork yet ([source](https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about)). |

## Web search and models

| Setting | Layer | Recommended | Why |
|---|---|---|---|
| `Allow web search in Copilot` | Product setting | For regulated work: *Disabled in Microsoft Copilot Work mode; Enabled in Microsoft Copilot Web mode and Microsoft Copilot Chat*. Otherwise: enabled, with DLP blocking sensitive prompts | Left unset, search queries leave Enterprise Data Protection for Bing ([source](https://learn.microsoft.com/en-us/copilot/plan/enterprise-data-protection)); switched off everywhere, people take current-information questions to personal tools. The first option also turns off web search in Researcher and Cowork. |
| `AI providers operating as Microsoft subprocessors` | Product setting | *All users* for most companies; *No users* or *Specific users and groups* if a works council asks; if you need the EU Data Boundary, also *Models hosted within the EU*, with flex routing off | Left at a default, the choice can change under you (on 9 December 2026 Microsoft reset some tenants to *All users*). Only some Claude models are processed inside the EU Data Boundary, and with flex routing on, inference can leave it at peak times ([source](https://learn.microsoft.com/en-us/copilot/implement/connect-to-ai-subprocessor)). |
| `Anthropic models with Data Retention` | Product setting | Off | This option puts the use under Anthropic's own terms instead of Microsoft's data protection terms ([source](https://learn.microsoft.com/en-us/copilot/implement/connect-to-ai-subprocessor)). |

## Where agents come from, before you change anything

| Where the agent comes from | What stands before users | Who gets it by default |
|---|---|---|
| Built by Microsoft | `Agent and plugin access` | All users |
| Published by your organisation | Admin approval | All users once approved |
| Agent Builder agents | The maker shares it | Whoever the maker picks |
| Copilot Studio agents | The maker shares it; data policies apply | Whoever the maker picks |
| External publishers | `Agent and plugin access` | All users, if allowed |
| Plugins, MCP servers and connectors | `Agent and plugin access` | All users, if allowed |

## Agents, plugins and connectors

| Setting | Layer | Recommended | Why |
|---|---|---|---|
| `Agent and plugin access` | Product setting | Allow Microsoft and your organisation's agents; external publishers only on request | Left open, outside agents, plugins, MCP servers and connectors reach users without anyone vetting them ([source](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-settings)). |
| `User access` | Product setting | Specific users or groups during the pilot | It defaults to All users, so every agent you allow reaches the whole company at once ([source](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-settings)). |
| `Sharing` (Agent Builder agents) | Product setting | Specific users | Even with *No users*, people can still share directly with named individuals, so an agent spreads hand to hand ([source](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-settings)). |
| Copilot Studio data policies | Product setting | Block the connectors you don't need, in the Power Platform admin centre (chapter 9 of the book) | An unblocked connector is one a maker can wire into an agent; data policies sort connectors into business, non-business and blocked ([source](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-data-loss-prevention)). |
| `Browser use in Microsoft Copilot` (Copilot, Cowork, Settings) | Product setting | A pilot group only; change it before 21 January 2027 | Microsoft has announced it will be on by default from that date and keeps a setting you have already changed ([source](https://learn.microsoft.com/en-us/copilot/cowork/cowork-manage-local-browser)) |
| Scheduled tasks in Copilot | No separate switch | Tell the pilot what is allowed; review monthly | Every licensed user can create them ([source](https://learn.microsoft.com/en-us/copilot/manage/scheduled-prompts)) |
| Copilot connectors | Product setting | Synced connectors only for sources whose permissions are clean | Synced connectors index outside content into Graph with its source permissions, so an overshared source becomes overshared in Copilot ([source](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/overview)). |

## Audit, retention and eDiscovery

| Setting | Layer | Recommended | Why |
|---|---|---|---|
| Audit (Standard) | Product setting | On; pull Copilot records into your log store through the Office 365 Management Activity API or your SIEM's Microsoft 365 connector | Without it you can't say afterwards which files Copilot used; it records Copilot interactions on E3 and Business plans once Copilot is licensed and in use ([source](https://learn.microsoft.com/en-us/office365/servicedescriptions/microsoft-365-service-descriptions/microsoft-365-tenantlevel-services-licensing-guidance/microsoft-purview-service-description)). |
| Audit retention | Product setting | Keep Copilot records in your log store beyond 180 days | Audit (Standard) keeps records for 180 days, so an incident found in month seven has no Copilot trail left in Purview ([source](https://learn.microsoft.com/en-us/purview/audit-log-retention-policies)). |
| Retention policy for *Microsoft Copilot experiences* | Product setting | Your records period; without one, the period you keep Teams chats | Copilot prompts and responses have their own retention location, so a policy written for chats alone may leave them out ([source](https://learn.microsoft.com/en-us/purview/retention-policies-copilot)). |
| Old *Teams chats and Copilot interactions* policies | Product setting | Replace them with separate policies | Left in place, they stop covering Copilot interactions from 15 January 2027, including those already kept ([source](https://learn.microsoft.com/en-us/purview/create-retention-policies)). |
| eDiscovery | Product setting | Search with the type "Copilot activity" when an investigation needs the text | Without it an investigation can't see what was asked ([source](https://learn.microsoft.com/en-us/purview/ai-m365-copilot)). |

## GitHub Copilot's cloud agent

| Setting | Layer | Recommended | Why |
|---|---|---|---|
| `Copilot in the cloud`, with `Repository access` | Product setting | Selected repositories during the pilot | At the default, the agent can work in every repository of the organisation from the day the policy is on ([source](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/add-copilot-cloud-agent)). |
| `Enable firewall` and `Recommended allowlist` (organisation, Internet access) | Product setting | Enabled at organisation level, not `Let repositories decide` | Left to repositories, any repository admin can turn the firewall off, and without it the agent can connect to any host ([source](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/customize-the-agent-firewall)). |
| `Allow repository custom rules` | Product setting | Disabled; keep extra hosts on the organisation's list | Enabled by default, so every repository admin can add hosts to the allowlist ([source](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/customize-the-agent-firewall)). |
| MCP configuration (repository settings) | Harness | Vetted servers only, with `tools` limited to the read-only tools the task needs | The agent calls configured MCP tools without asking anyone first ([source](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/mcp-and-cloud-agent)). |
| Agents secrets and variables | Product setting | Only what the build needs; MCP credentials named with the `COPILOT_MCP_` prefix | Other secrets and variables reach the agent as environment variables (in a cloud sandbox, secrets only), so whatever it runs can read them; prefixed ones go only to MCP servers ([source](https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/configure-secrets-and-variables)). |
| `Require approval for workflow runs` (repository, Policies) | Product setting | Keep it enabled, the default | Turned off, workflows run on code the agent wrote before anyone has read it, and that code can reach Actions secrets or gain write access to the repository ([source](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/configuring-agent-settings)). |
| `Allow automations` | Product setting | Off until the pilot has run | Allowed by default where the agent is available, and automations start work without a person starting each task ([source](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/add-copilot-cloud-agent)). |

Owner: ___ · Next review: ___
