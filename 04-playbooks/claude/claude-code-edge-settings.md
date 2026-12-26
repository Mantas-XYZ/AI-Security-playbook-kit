# Claude Code: edge settings

Companion to the Claude playbook (chapter 11 of *Secure AI at Work*). These settings matter once the baseline is in place, or for a minority of machines and sessions. Checked against Anthropic's documentation on 28 November 2026; check again before you change a production organisation.

## Console delivery of the policy

| Setting | Recommended | Why |
|---|---|---|
| `forceRemoteSettingsRefresh` | `true` | Claude Code fetches console-managed settings at startup and every hour. If a fetch fails it falls back to the cached settings, and once the cache has expired (24 hours after the last successful fetch) a session can start with no remote policy at all. Set to `true`, Claude Code exits instead of starting without the policy. The cost: an outage at Anthropic's API stops those developers until the fetch works again. |

Console delivery doesn't reach sessions that use a Console API key, another model provider or a non-default `ANTHROPIC_BASE_URL`. Use device management for company laptops.

## Cloud sessions and Remote Control

| Setting | Recommended | Why |
|---|---|---|
| Cloud sessions and Remote Control | On once the pilot users know the rules | Switched on early, sessions run where your laptop policy doesn't reach. An Owner turns them on or off for the whole organisation. |
| Cloud environment network | `Limited`, as an organisation-shared environment | Wider, cloud sessions can reach any host. Only Owners create shared environments (the Admin role can't open that page), and there is no organisation-wide allowlist that admins can push to every member's environments, so a shared `Limited` environment is the way to standardise. |

Notes for cloud sessions:

- MCP connector traffic from cloud sessions goes through Anthropic's servers, so it bypasses the environment's network allowlist. Hold connectors to the same vetting as on the laptop.
- GitHub credentials stay outside the session's virtual machine behind a proxy. The proxy rejects branch deletions and tag pushes but doesn't limit which branches a push can update, so use branch protection for that.

Owner: IT, with the security lead. Re-check at each Claude Code release that changes managed settings.
