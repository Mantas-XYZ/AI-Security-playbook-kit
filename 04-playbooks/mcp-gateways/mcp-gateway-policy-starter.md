# MCP gateway policy starter

> From *Secure AI at Work*, Chapter 14. The rules for putting MCP servers behind a registry, the clients' own allow lists and, when you need one, a gateway. Each step has an owner and a done check. Checked against vendor documentation and the MCP specification on 28 November 2026.

## Scope

This policy covers every MCP server that any AI client in the company may use: chat assistants (Claude, ChatGPT, Microsoft 365 Copilot), coding agents and IDEs, agents the company builds, and the AI factory.

## When a gateway is required

Put a gateway in front of the company's MCP servers when any of these is true:

- more than about five servers, or more than one AI client, use them;
- an agent can write to business systems;
- regulated or client data sits behind a server;
- people with different rights in the system behind a server use the same server.

Until then, the registry and the clients' managed allow lists (steps 1 and 2) are the control.

## Steps

1. **Keep one registry** · Security lead

   - One entry per server: owner, source, version or package, tool-list hash, tools allowed (write tools marked), data reached and data owner, approver, approval date, where it may run (production, AI factory, both), who hosts it.
   - **Done when** every server in use has an entry.

2. **Set the client allow lists** · IT lead

   - In each AI product, set the allow list to the registry, with managed-only enforcement where the product offers it.
   - Claude: connector permissions `Needs approval` for write tools, `Blocked` for tools not needed. Claude Code: `allowedMcpServers` with `allowManagedMcpServersOnly`. ChatGPT: approved custom MCP servers, republished only after review. Microsoft 365: `Agent and plugin access` with external MCP servers on request. GitHub Copilot: the URL allowlist in `managed-settings.json`.
   - **Done when** a test user can't add an unlisted server in any client.

3. **Sign in per user** · IT lead

   - Your identity provider is the authorization server. The gateway accepts only tokens issued for itself and never forwards them. Downstream tokens and secrets live in the gateway's vault.
   - A shared service account only for read-only servers whose data every user may see, recorded in the registry.
   - **Done when** a call in the logs shows the person, not a service account.

4. **Filter the tools** · Security lead and data owner

   - Only the tools each use needs, per server. Write tools per role. Tools that send, delete or pay wait for a person in the client.
   - **Done when** each role's tool list matches its registry entries.

5. **Log every call** · IT lead

   - Fields: time, person, agent, server, tool, version, arguments with secrets masked, result and rule, request identifier.
   - Send to the company log store; keep as long as other security logs.
   - Alert on denied calls, new tools and calls outside normal patterns.
   - **Done when** an alert on a denied call reaches the security lead.

6. **Watch for change** · IT lead

   - Check each server's tool-list hash daily. A change takes the server off the production list and back to intake.
   - **Done when** a planted change triggers the alert.

7. **Limit and inspect** · IT lead, when use grows

   - Rate limits per person and per agent, set from two weeks of measured use with headroom.
   - Content inspection on servers that read outside content (mail, tickets, web pages). Inspection is a filter that catches some attempts; tool limits and approvals stay in place.
   - **Done when** a test loop is stopped by the limit.

8. **Local servers** · IT lead

   - Local servers run in a container or sandbox with limited files and network. Servers that reach company systems move to the gateway as remote servers.
   - **Done when** no local server holds company credentials.

## Exceptions

A server that fails vetting stays in the AI factory with test data, or goes through the exception process with compensating controls and an end date.

## Review

Review the registry every quarter: remove unused servers, re-check owners, and re-read the tool lists of servers whose hash changed.
