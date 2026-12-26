# Claude and Claude Code

> From *Secure AI at Work*, Chapter 11. Checked on 9 December 2026.

- [claude-hardening-checklist.md](claude-hardening-checklist.md): organisation settings for Claude Team or Enterprise, in order, with owner and a done check.
- [managed-settings.json](managed-settings.json): a starting point for Claude Code managed settings on macOS and Linux.

## Before you deploy `managed-settings.json`

- **Replace the placeholders** with your registries, code host and organisation ID.
- **Plugins.** The empty `strictKnownMarketplaces` blocks every plugin until you approve a marketplace and add it.
- **Windows.** Native Windows can't run the sandbox, so with `failIfUnavailable` Claude Code won't start there. Move those developers to WSL2, with `wslInheritsWindowsSettings` set to `true` in the Windows policy, or to a cloud environment first.
- **A way out stays open.** The list allows `github.com`, so a hijacked agent could push data to someone else's repository on the same host. Keep secrets off the laptop, and use your company's own code host name where you have one.
- **Pipelines.** `forceLoginOrgUUID` blocks sessions that use `ANTHROPIC_API_KEY`, so CI runners need their own settings.
- **Pilot first.** Run it on one developer's machine for a day. After the pilot, add `"allowManagedPermissionRulesOnly": true` with a managed `allow` list for the commands teams need.

## Where device management puts the policy

Use device management for company laptops. Console-delivered settings are a client-side control that a user on an unmanaged machine can get around; use them for machines you don't manage, with `forceRemoteSettingsRefresh: true`.

| System | Managed settings file | Policy key or profile |
|---|---|---|
| macOS | `/Library/Application Support/ClaudeCode/managed-settings.json` | Profile domain `com.anthropic.claudecode` |
| Linux and WSL | `/etc/claude-code/managed-settings.json` | none |
| Windows | `C:\Program Files\ClaudeCode\managed-settings.json` | `HKLM\SOFTWARE\Policies\ClaudeCode` |

- On WSL, `/etc/claude-code` can be written by the user, so set `wslInheritsWindowsSettings` to `true` in the Windows file or registry key. Until then, treat WSL as unmanaged.
- On macOS and Windows, prefer the profile domain or the machine-wide key: both need admin rights to change, unlike the per-user Windows key.
- File paths: Claude Code managed-settings guide. Profile domain and registry key: Claude Code admin setup guide.
