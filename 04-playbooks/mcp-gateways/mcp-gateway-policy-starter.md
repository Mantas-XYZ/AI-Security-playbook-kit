# MCP gateway policy starter

> From *Secure AI at Work*, Chapter 15. The rules for putting MCP servers behind a registry, the clients' own allowlists and, when you need one, a gateway. Each step has an owner, a stage and a done check. Checked against vendor documentation and the MCP specification on 28 November 2026.

## Scope

This policy covers every MCP server that any AI client in the company may use: chat assistants (Claude, ChatGPT, Microsoft 365 Copilot), coding agents and IDEs, agents the company builds, and the AI factory.

## When a gateway is required

Put a gateway in front of the company's MCP servers at the first of these four triggers:

- more than about five servers are in use;
- an agent can write to business systems;
- regulated or client data sits behind a server;
- people with different rights in the system behind a server use the same server.

Until then, the base steps below are the control. **Base** steps apply from the first server; **With a gateway** steps start at the first trigger.

Until a gateway exists, a server that reaches company systems is approved only as the system vendor's own remote server with per-user sign-in, or in the AI factory with test data.

## Steps

0. **List every client** · IT lead · Base

   - The connector and app lists in the Claude, ChatGPT and Microsoft 365 admin consoles.
   - An MDM or EDR query for MCP configuration files on laptops (for example `claude_desktop_config.json`), or the EDR's local AI agent inventory where it reports configured MCP servers.
   - **Done when** every client has been listed once.

1. **Keep one registry** · Security lead · Base

   - One entry per server: owner, source, pinning (exact version and package hash for local and community packages, or "vendor remote, watched" for a vendor's remote server), tool-list hash, tools allowed (write tools marked), data reached and data owner, approver, approval date, where it may run (production, AI factory, both), who hosts it.
   - **Done when** every server in use has an entry.

2. **Set the client allowlists** · IT lead · Base

   - In each AI product, set the allowlist to the registry, with managed-only enforcement where the product offers it.
   - Claude: connector permissions `Always ask` (formerly `Needs approval`) for write tools, `Blocked` for tools not needed. Claude Code: `allowedMcpServers` with `allowManagedMcpServersOnly` (server-managed settings need Team or Enterprise). ChatGPT: approved custom MCP servers, republished only after review (full MCP needs Business, Enterprise or Edu). Microsoft 365: `Agent and plugin access` with external MCP servers on request. GitHub Copilot: the URL allowlist in `managed-settings.json`, with IDEs and the CLI at a version that enforces it; don't rely on the preview registry policy, which matches names only and can be bypassed by editing configuration files.
   - GitHub Copilot in the cloud enforces neither method, so cloud agents don't yet pass this check.
   - **Done when** a test user can't add an unlisted server in any client.

3. **Sign in per user** · IT lead · With a gateway

   - Your identity provider is the authorization server. The gateway accepts only tokens issued for itself and never forwards them. Downstream tokens and secrets live in the gateway's vault.
   - A shared service account only for read-only servers whose data every user may see, recorded in the registry.
   - A gateway at a public address: sign-in on every request, no tools for anonymous callers, only the AI vendors' published address ranges allowed at the firewall (Anthropic publishes its ranges; ask OpenAI and Microsoft), a web application firewall and rate limits in front.
   - **Done when** a call in the logs shows the person, not a service account.

4. **Filter the tools** · IT lead runs it; security lead and data owner approve · With a gateway

   - Only the tools each use needs, per server. Write tools per role. Tools that send, delete or pay wait for a person in the client.
   - Before the gateway, use the clients' own per-tool settings.
   - **Done when** each role's tool list matches its registry entries.

5. **Log every call** · IT lead · With a gateway

   - Fields: time, person, agent, server, tool, version, arguments with secrets masked, result and rule, request identifier.
   - Send to the company log store; keep as long as other security logs.
   - Alert on denied calls, new tools and calls outside normal patterns.
   - Before the gateway, pull the AI vendors' own records through their APIs at least weekly and well inside each vendor's retention, and every day where the vendor keeps 30 days or less or you alert on them. They show who connected which server and roughly when it was used, not every tool call with its arguments, and local servers leave no central record.
   - **Done when** an alert on a denied call reaches the security lead.

6. **Watch for change** · IT lead · Base, with a gateway or a script

   - A daily job sends each server a `tools/list` request, hashes each tool's full definition (name, title, description, input and output schema, annotations), and compares the result with the registry entry. A change takes the server off the production list and back to intake.
   - Unless `Use dynamic tools` is on, ChatGPT keeps an approved server's tool snapshot until an admin republishes it; review before you republish.
   - For a vendor's remote server, also follow the vendor's change notices and keep a kill switch that takes the server off the list in minutes.
   - **Done when** a planted change triggers the alert.

7. **Limit and inspect** · IT lead · With a gateway, as use grows

   - Rate limits per person and per agent, set from two weeks of measured use with headroom.
   - Content inspection on servers that read outside content (mail, tickets, web pages). Inspection catches only some attempts; tool limits and approvals stay in place.
   - **Done when** a test loop is stopped by the limit.

8. **Local servers** · IT lead · Base

   - Local servers run in a container or sandbox with limited files and network, pinned by version and package hash. Servers that reach company systems move to the gateway as remote servers.
   - **Done when** no local server holds company credentials.

## Exceptions

A server that fails vetting stays in the AI factory with test data, or goes through the exception process with compensating controls and an end date.

## Review

Review the registry every quarter: remove unused servers, re-check owners, and re-read the tool lists of servers whose hash changed.
