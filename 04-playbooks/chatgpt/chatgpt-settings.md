# ChatGPT and Codex: all settings

Companion to chapter 13 of *Secure AI at Work*, which prints the settings that matter most and explains the thinking. Checked against the vendors' documentation on 10 December 2026; check again before you change a production tenant.

**Layer** says where a control is enforced. *Product setting*: an admin sets it in the console. *Harness*: a rule the agent itself applies, only as strong as the setting that delivers it. *Outside the product*: your identity provider, proxy, device management or log store enforces it.

## Identity and roles

| Setting | Layer | Recommended | Why |
|---|---|---|---|
| Domain verification | Product setting | Every company domain | Unverified, a domain sits outside the sign-on and account controls that depend on it ([source](https://help.openai.com/en/articles/8871611-verifying-your-domain-for-openai-identity)). |
| SSO sign-in policy | Product setting | Optional while testing, then Required | Left on Optional, people can sign in around your identity provider, and its MFA and conditional access never apply ([source](https://help.openai.com/en/articles/9534785-single-sign-on-sso-setup-for-openai-products)). |
| `Allow login without SSO` | Product setting | Only for named external members | Granted widely, it opens a way in without your MFA; it exempts only members whose domain the workspace hasn't verified, and only an Owner can grant it ([source](https://help.openai.com/en/articles/9534785-single-sign-on-sso-setup-for-openai-products)). |
| `Enable Directory Sync` (SCIM, Enterprise) | Product setting | On, with groups assigned to the workspace | Synced without group assignment, users exist in the tenant but get no access, and teams fall back to manual invites ([source](https://help.openai.com/en/articles/20001264-chatgpt-enterprise-admin-quickstart)). |
| Automatic account creation | Product setting | Off once SCIM runs | Left on, people added at sign-in may not be SCIM-managed, so removing them in the identity provider may not remove their access ([source](https://help.openai.com/en/articles/10011769-scim-provisioning-and-management)). |
| Custom roles (Enterprise) | Product setting | Create "regulated", "pilot" and "lockdown" roles first | Without roles, memory, Work and Lockdown Mode can only be all or nothing, because they are set per role ([source](https://help.openai.com/en/articles/11750701-managing-feature-access-with-role-based-access-control-in-chatgpt)). |
| `Enable IP allowlist` (Enterprise) | Product setting | Only with an always-on VPN for remote and mobile users | Switched on without the VPN, off-range users can sign in but can't load data ([source](https://help.openai.com/en/articles/12111596-ip-allowlisting-for-chatgpt)). |

## Apps, plugins and custom MCP

| # | Setting | Layer | Recommended | Why |
|---|---|---|---|---|
| 1 | Plugin installation policy | Product setting | Only apps that passed the vetting of chapter 7 of the book | Left open, any app reaches company data through its connection the day a user connects it. |
| 2 | App actions | Product setting | Read actions on; write actions only where needed; new actions read only | A write action left on can send or change data on the user's behalf ([source](https://help.openai.com/en/articles/11509118-admin-controls-security-and-compliance-for-plugins-and-apps)). |
| 3 | Plugin permissions (approval) | Harness | Always ask, or Allow read actions | Allow all actions is offered only per app, and with it on an injected instruction can write without anyone confirming ([source](https://help.openai.com/en/articles/11509118-admin-controls-security-and-compliance-for-plugins-and-apps)). |
| 4 | Safety & Security Controls (Enterprise) | Product setting | Block shared drives, SharePoint sites and labels that hold restricted data | An app reaches whatever the connecting user can; the controls work per shared drive or site, so a restricted folder in an open drive stays reachable ([source](https://help.openai.com/en/articles/11509118-admin-controls-security-and-compliance-for-plugins-and-apps)). |
| 5 | Manage domains, and the verified-domain restriction through Support (Enterprise) | Product setting | Your domains only | Left open, work accounts can be connected from personal workspaces, where your settings don't apply; existing connections aren't automatically disconnected when you add the restriction ([source](https://help.openai.com/en/articles/11509118-admin-controls-security-and-compliance-for-plugins-and-apps)). |
| 6 | `Create plugins with MCPs` | Product setting | Admins and Owners; on Enterprise a custom role for builders | Granted widely, anyone can connect an unverified custom app to company data ([source](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)). |

## Sharing

| Setting | Layer | Recommended | Why |
|---|---|---|---|
| `Share chats and scheduled tasks in the workspace` (Enterprise) | Product setting | Off, unless teams need workspace links | A link opens for every member and never expires ([source](https://help.openai.com/en/articles/7925741-chatgpt-shared-links-faq)). |

## Work and Workspace Agents

| Setting | Layer | Recommended | Why |
|---|---|---|---|
| Lockdown Mode role (Enterprise) | Product setting | For staff who read outside mail or handle the most sensitive data | Without it, deep research and live browsing stay available to the people most likely to receive an injected email ([source](https://help.openai.com/en/articles/20001061-lockdown-mode)). |
| `Allow event-triggered scheduled tasks` (Enterprise) | Product setting | Off, as by default, until a pilot role needs it | Switched on, an incoming Gmail or Slack message can start a task with nobody there; Business has these tasks without a documented admin switch ([source](https://help.openai.com/en/articles/8411955)) |
| Team tasks (Enterprise) | Product setting | Limit who may create teams and team tasks | They run under the team's service account with the team's connections ([source](https://help.openai.com/en/articles/20001540-creating-and-managing-team-tasks-in-chatgpt)) |
| `Work Cloud`, `Work Local` (role controls documented for Enterprise; on Business, Work is part of the normal chat) | Product setting | Off for the default role, on for a pilot role | Left at the default, everyone gets long-running tasks that browse and use apps before you have piloted them ([source](https://help.openai.com/en/articles/20001275-agentic-tools-in-chatgpt)). |
| `Enable agents`, `Enable agent building`, `Enable agent publishing` | Product setting | A pilot role; write actions on Always ask | Granted to everyone, any member can publish an agent that acts through the connections it was given ([source](https://help.openai.com/en/articles/20001143-chatgpt-workspace-agents-for-enterprise-and-business)). |
| `Enable agent publishing with agent-owned connections` | Product setting | Off | Others could act through the builder's credentials ([source](https://help.openai.com/en/articles/20001143-chatgpt-workspace-agents-for-enterprise-and-business)). |

## Codex

| Setting | Layer | Recommended | Why |
|---|---|---|---|
| `sandbox_mode` | Harness | `workspace-write` in repositories; `read-only` for folders outside version control; never `danger-full-access` on a laptop | With full access, a command the agent runs can read and change any file the developer can ([source](https://learn.chatgpt.com/docs/agent-approvals-security)). |
| `network_access` under `[sandbox_workspace_write]` | Harness | Off; turn it on per project when a build needs it | With network on, an injected command can send code or secrets out of the machine ([source](https://learn.chatgpt.com/docs/agent-approvals-security)). |
| `approval_policy` | Harness | `on-request`; `never` only inside a disposable sandbox; remove the retired `untrusted` value | With `never`, Codex runs whatever the sandbox allows without asking, so the sandbox is the only check left; a leftover `untrusted` can stop the client from starting ([source](https://learn.chatgpt.com/docs/agent-approvals-security)). |
| Managed configuration: `allowed_approval_policies`, `allowed_permission_profiles` and a managed `default_permissions` | Product setting | Set in Agent Security in the Admin Console, or in `requirements.toml` on managed devices; keep `allowed_sandbox_modes` only for older deployments that still set `sandbox_mode` | Defaults alone can be changed by every developer; requirements can't ([source](https://learn.chatgpt.com/docs/enterprise/managed-configuration)). |
| `Use Codex in the cloud`, `Manage workspace environments` (Enterprise) | Product setting | Off until a developer pilot; then a shared environment | Codex cloud starts off unless it was already on, and shared environments need their own permission ([source](https://learn.chatgpt.com/docs/enterprise/admin-setup)). |
| Cloud environment internet access | Product setting | `Enable all public internet access` off; `Enable package manager domains` and `Additional allowed domains` only for what the build needs | Full access turns off the narrower controls, so a task can reach any public host your Agent Security restrictions allow ([source](https://learn.chatgpt.com/docs/environments/cloud-environments)). |

## Retention and compliance

| Setting | Layer | Recommended | Why |
|---|---|---|---|
| Custom data retention policy (Enterprise) | Product setting | Your records period, at least 90 days | Without it chats are kept indefinitely, long after your records policy says they should go ([source](https://academy.openai.com/public/clubs/admins-6o6xf/resources/data-governance-and-compliance)). |
| Compliance export | Outside the product | Pull continuously into your archive or eDiscovery tool | The platform keeps logs for 30 days only, so a pull that stops for a month loses that month for good ([source](https://help.openai.com/en/articles/9261474)). |
| Admin key for the export | Product setting | Narrow permissions, an expiry, created by a durable Owner account | Owner keys can default to all permissions and no expiry, expiry can't be changed later, and a key stops working when its creator loses access ([source](https://help.openai.com/en/articles/20001407-managing-admin-keys-in-admin-console)). |
| Workspace analytics | Product setting | Use for adoption tracking | They are aggregated and show no message text, so they can't replace the export in an investigation ([source](https://help.openai.com/en/articles/10875114-workspace-analytics-for-chatgpt-enterprise-and-edu)). |

Owner: ___ · Next review: ___
