# Claude and Claude Code

> From *Secure AI at Work*, Chapter 11. Checked on 28 November 2026.

- [claude-hardening-checklist.md](claude-hardening-checklist.md): organisation settings for Claude Team or Enterprise, in order, with owner and a done check.
- [managed-settings.json](managed-settings.json): a starting point for Claude Code managed settings on macOS and Linux.

## Before you deploy `managed-settings.json`

- **Replace the placeholders** with your registries, code host and organisation ID.
- **Plugins.** The empty `strictKnownMarketplaces` blocks every plugin until you approve a marketplace and add it.
- **Windows.** Native Windows can't run the sandbox, so Claude Code won't start there. Move those developers to WSL2 or a cloud environment first.
- **Pipelines.** `forceLoginOrgUUID` blocks sessions that use `ANTHROPIC_API_KEY`, so CI runners need their own settings.
- **Pilot first.** Run it on one developer's machine for a day. After the pilot, add `"allowManagedPermissionRulesOnly": true` with a managed `allow` list for the commands teams need.

Put the file where device management deploys it:

| System | Path |
|---|---|
| macOS | `/Library/Application Support/ClaudeCode/managed-settings.json` |
| Linux and WSL | `/etc/claude-code/managed-settings.json` (on WSL users can write this folder, so treat WSL as unmanaged) |
| Windows | `C:\\Program Files\\ClaudeCode\\managed-settings.json` |
