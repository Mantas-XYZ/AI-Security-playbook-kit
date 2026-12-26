# Claude and Claude Code: all settings

Companion to chapter 11 of *Secure AI at Work*, which prints the settings that matter most and explains the thinking. Checked against the vendors' documentation on 9 December 2026, browser and WSL settings on 26 December 2026; check again before you change a production tenant.

**Layer** says where a control is enforced. *Product setting*: an admin sets it in the console. *Harness*: a rule the agent itself applies, only as strong as the setting that delivers it. *Outside the product*: your identity provider, proxy, device management or log store enforces it.

## Identity and access

| Setting | Layer | Recommended | Why |
|---|---|---|---|
| `Require SSO for Claude` | Product setting | On | Passwords skip your MFA and conditional access ([source](https://support.claude.com/en/articles/13132885-set-up-single-sign-on-sso)). |
| `Restrict organization creation` | Product setting | On, after domain verification | Otherwise anyone on your domain can create their own Claude organisation outside your settings ([source](https://support.claude.com/en/articles/13132885-set-up-single-sign-on-sso)). |
| User provisioning | Outside the product | SCIM on Enterprise; Just-in-Time on Team | Just-in-Time adds people at first sign-in and never removes them ([source](https://support.claude.com/en/articles/13133195-set-up-jit-or-scim-provisioning)). |
| Domain capture (`Migrate accounts using your domain`), Enterprise | Product setting | On, once SSO and provisioning work | It can't be undone, and personal accounts not moved within 30 days are closed with their data ([source](https://support.claude.com/en/articles/14625619-claim-and-migrate-accounts-on-your-domain)). |
| Roles | Product setting | Two or three Owners; Admin for the helpdesk; Custom roles on Enterprise | Only Owners and the Primary Owner can enable integrations and capabilities, control project sharing and add Admins or Owners, while Admins invite and remove members; a Custom-role member has only the permissions of their groups' roles ([source](https://support.claude.com/en/articles/9267276-roles-and-permissions)). |
| Tenant Restrictions, Enterprise | Outside the product | On, at a web proxy that inspects TLS | The proxy adds the `anthropic-allowed-org-ids` header, so only your organisation works from the corporate network ([source](https://support.claude.com/en/articles/13198485-enforce-network-level-access-control-with-tenant-restrictions)). |

## Connectors and remote MCP

| Setting | Layer | Recommended | Why |
|---|---|---|---|
| Connectors | Product setting | Only those that passed the vetting of chapter 7 of the book | An unvetted connector reaches company data with each user's rights. |
| Custom connectors | Product setting | Owners only; a custom role on Enterprise for the platform team | Anyone with the right can connect a server you have never seen; on Team only Owners can add them ([source](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)). |
| Connector authentication | Outside the product | Each user signs in; no shared keys | A shared credential gives everyone who uses the connector that credential's access ([source](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)). |
| Connector permissions | Harness | `Always ask` for tools that write or send; `Blocked` for tools you don't need | An injected instruction can otherwise write or send through the connector unseen; the setting applies to everyone and users can't override it ([source](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)). |
| `Let members request connectors` | Product setting | On, routed to intake | People who can't ask find another tool; it is on by default on Team and off on Enterprise ([source](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)). |
| `Share chats that use connectors` | Product setting | Off where connectors reach confidential data | A shared chat can show colleagues what the connector returned to someone with more access ([source](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)). |

## Web, code execution and network access

| Setting | Layer | Recommended | Why |
|---|---|---|---|
| Web search | Product setting | On | Without it people take their questions to other tools. An Owner must enable it before members can use it ([source](https://support.claude.com/en/articles/10684626-enable-and-use-web-search)). |
| Code execution and file creation | Product setting | On | Files, charts and artifacts stop working without it ([source](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans)), and the combined experience on Team needs it ([source](https://support.claude.com/en/articles/18342806-set-up-and-manage-the-new-unified-claude-experience-for-your-team-organization)). |
| `Allow network egress` | Product setting | Off at first; then package managers plus listed domains | At a wider level, code in the sandbox can send data to any allowed host, Anthropic's API included ([source](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude)). |
| `Allow "Skip all approvals" mode` and `Allow "Always allow" for connector tools` (combined experience) | Harness | Off | These let users tell Claude to stop asking before connector tools make changes, or skip approvals in scheduled tasks and the browser ([source](https://support.claude.com/en/articles/18342806-set-up-and-manage-the-new-unified-claude-experience-for-your-team-organization)). |
| Scheduled tasks | Product setting | Off for the organisation until a pilot | With the switch off, no scheduled task runs in the cloud; "Always allow" limits do not cover scheduled tasks, so set risky connector tools to Always ask or Blocked ([source](https://support.claude.com/en/articles/18342806)) |
| `Claude in Chrome` (browser extension) | Product setting | Off until a pilot; then `Default for all sites` on `Block all sites`, with an allowlist of the sites the pilot needs. Block the extension in the managed browser too | It is on by default on Team and Enterprise (HIPAA organisations excepted) once a user installs it, and works inside the user's signed-in sessions ([source](https://support.claude.com/en/articles/13065128-claude-in-chrome-admin-controls)). |
| Built-in browser of Claude Desktop | Product setting | Off until the same pilot | It starts switched on for Enterprise ([source](https://support.claude.com/en/articles/13065128-claude-in-chrome-admin-controls)). |

## Sharing: projects, chats and artifacts

| Setting | Recommended | Why |
|---|---|---|
| `Share projects` | On | Otherwise teams copy files into private chats and lose the shared instructions. |
| `Public projects` | Off at first | One click opens a project's files to the whole company; owners can still share with named people ([source](https://support.claude.com/en/articles/9927533-control-project-sharing-for-your-organization)). |
| `Share chats externally` | Off | A chat and what it quotes could leave the company ([source](https://support.claude.com/en/articles/16762496-share-a-chat-with-specific-people)). |
| Artifacts: `External sharing` | Off | Artifacts and the files attached to their chats could be shared outside the organisation ([source](https://support.claude.com/en/articles/9547008-share-artifacts)). |
| `Email invitations outside your organization` | Off | Members can invite outsiders by email while it is on, which is the default on Team and not on Enterprise ([source](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans)). |

## Retention, audit and spend

| Setting | Layer | Recommended | Why |
|---|---|---|---|
| Custom data retention | Product setting | The period your records policy sets, for example 90 days | Enterprise keeps chats indefinitely until a period is set ([source](https://support.claude.com/en/articles/10440198)). |
| Audit log export | Outside the product | Pull it into your log store at least weekly | It holds the last 180 days of organisation events, without chat content, so older events are gone unless you keep them ([source](https://support.claude.com/en/articles/9970975-access-audit-logs)). |
| Compliance API | Product setting | On where you need eDiscovery or a SIEM feed | Without it an investigation has no content; only the Primary Owner can enable it, and Admins can't see the page ([source](https://support.claude.com/en/articles/13015708-access-the-compliance-api)). |
| Spend limits | Product setting | A monthly organisation limit on Team; group limits on Enterprise | Team sets one limit for the organisation, with per-member limits only in some organisations ([source](https://support.claude.com/en/articles/12005970-manage-usage-credits-for-team-and-seat-based-enterprise-plans)); on Enterprise a member with no individual or group limit has no per-member limit ([source](https://support.claude.com/en/articles/13799932-manage-groups-and-group-spend-limits-on-enterprise-plans)). |
| `cleanupPeriodDays` (Claude Code) | Product setting | 30, the default, or less | Local Claude Code transcripts can hold code and secrets ([source](https://code.claude.com/docs/en/settings-reference)). |

## Claude Code: how the policy reaches laptops

| Setting | Layer | Recommended | Why |
|---|---|---|---|
| `forceRemoteSettingsRefresh` (with console delivery, set in the device-managed file) | Product setting | `true` | Unset, a session can start before the policy loads, or without it when the fetch fails and the cache has expired; set it through device management, because only an endpoint-managed source makes Claude Code exit instead ([source](https://code.claude.com/docs/en/server-managed-settings)). |
| `forceLoginOrgUUID` | Product setting | Your organisation's ID | Otherwise developers can sign in to a personal or other claude.ai organisation on a company laptop. It also blocks sessions that authenticate with an API key or token from the environment, so pipelines that use `ANTHROPIC_API_KEY` need their own settings ([source](https://code.claude.com/docs/en/admin-setup)). |
| `allowManagedPermissionRulesOnly` and the other `allowManaged…Only` settings | Product setting | `true` after the pilot | Until then, developers and projects can add their own allow rules and extensions to yours ([source](https://code.claude.com/docs/en/managed-settings)). |
| Policy source on macOS and Windows | Outside the product | The macOS profile domain or the machine-wide Windows key | The user can change the per-user Windows key; the machine-wide key and the profile need admin rights ([source](https://code.claude.com/docs/en/admin-setup)). |
| `wslInheritsWindowsSettings` (in the admin-only Windows policy) | Product setting | `true` where developers use WSL | The Linux settings folder in WSL can be written by the user; this brings the Windows policy into WSL ([source](https://code.claude.com/docs/en/admin-setup)). |

## Claude Code: permissions and automatic review

| Setting | Layer | Recommended | Why |
|---|---|---|---|
| `permissions.disableBypassPermissionsMode` | Product setting | `"disable"` | Bypass switches off prompts and the reviewer together and offers no protection against prompt injection; it belongs only in isolated containers without internet access ([source](https://code.claude.com/docs/en/permission-modes)). |
| `permissions.deny` and `autoMode.hard_deny` | Harness | The actions that must never run | In auto mode's own lists a developer's `allow` entry can override an organisation's `soft_deny` ([source](https://code.claude.com/docs/en/auto-mode-config)). |
| `permissions.ask` | Harness | The always-approve list of chapter 7 | A boundary stated only in the conversation can be lost when the context is summarised ([source](https://code.claude.com/docs/en/auto-mode-config)). |
| `autoMode.environment` | Harness | Your repositories, hosts, buckets and internal services | By default the reviewer trusts only the working folder and the repository's configured remotes, so it blocks work on your own systems and developers start adding allow rules ([source](https://code.claude.com/docs/en/auto-mode-config)). |
| `autoMode.classifyAllShell` | Harness | `true` on machines that reach production | A narrow allow rule otherwise lets a shell command past the reviewer unseen ([source](https://code.claude.com/docs/en/auto-mode-config)). |
| Mode in pipelines | Harness | `dontAsk` with a short allowlist | Other modes wait for a person who isn't there, and bypass removes the checks; `dontAsk` denies whatever isn't pre-approved ([source](https://code.claude.com/docs/en/permission-modes)). |

## Claude Code: sandbox, hooks, MCP and plugins

| Setting | Layer | Recommended | Why |
|---|---|---|---|
| `sandbox.enabled`, `sandbox.failIfUnavailable`, `sandbox.allowUnsandboxedCommands` | Harness | `true`, `true`, `false` | Unsandboxed, commands reach everything the developer can. Without the fail switch, commands run unsandboxed wherever the sandbox can't start, and without the last one Claude can retry a blocked command outside it ([source](https://code.claude.com/docs/en/sandboxing)). |
| Read deny rules and `sandbox.credentials` | Harness | Deny reads of `~/.ssh`, `~/.aws` and `.env` | By default sandboxed commands can still read most of the machine, including SSH keys ([source](https://code.claude.com/docs/en/sandboxing)). |
| `sandbox.network.allowedDomains` with `sandbox.network.allowManagedDomainsOnly` | Harness | Your registries and code host only | Denying the web-fetch tool doesn't stop `curl`; without the sandbox's network list, a command can send data anywhere ([source](https://code.claude.com/docs/en/admin-setup)). |
| `allowManagedHooksOnly` | Product setting | `true` | Hooks from any repository a developer trusts would run with the developer's permissions ([source](https://code.claude.com/docs/en/settings-reference)). |
| `allowedMcpServers` with `allowManagedMcpServersOnly` | Product setting | Your vetted servers | Without the list, any server a developer or a project adds can run on the laptop ([source](https://code.claude.com/docs/en/managed-mcp)). |
| `strictKnownMarketplaces` | Product setting | An empty list until you approve a marketplace, then the approved ones | An empty list blocks every marketplace, Anthropic's included, while no list at all allows plugins from any of them ([source](https://code.claude.com/docs/en/settings-reference)). |

Owner: ___ · Next review: ___
