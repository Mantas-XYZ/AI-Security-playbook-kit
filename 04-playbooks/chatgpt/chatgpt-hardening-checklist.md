# ChatGPT hardening checklist

> From *Secure AI at Work*, Chapter 12. Workspace settings for ChatGPT Business or Enterprise, in order, with owner and a done check. Checked against OpenAI's documentation on 28 November 2026.

| Step | Setting | Owner | Done when |
|---|---|---|---|
| 1 | GPT inventory pulled; triage done; migration before 11 December 2026 | IT lead | Every active GPT is migrated or has a retirement notice |
| 2 | Workspace audit: apps, shared links, public GPTs, memories, admins | IT lead | Audit list filed |
| 3 | Domains verified; SSO Optional, then Required; second Owner or global admin as break-glass | IT lead | A test account other than break-glass can't sign in without SSO |
| 4 | SCIM on, groups assigned, automatic account creation off, manual members reviewed (Enterprise; on Business, a leaver step in HR offboarding instead) | IT lead | A test leaver loses access within one sync |
| 5 | Custom roles: regulated, pilot, lockdown; workspace default off for memory and Work (Enterprise only) | IT lead | Effective access of a test user matches the role |
| 6 | Apps: vetted only; read actions; approval on Always ask or Allow read actions; restricted drives blocked | Security lead | Every enabled app has an intake record |
| 7 | GPT and plugin sharing within the workspace; third-party GPTs owner-approved; action domains listed | IT lead | Sharing settings match |
| 8 | Work, Workspace Agents and Codex for the pilot role only; agent-owned connections off | Security lead | Nobody outside the pilot role has them |
| 9 | Retention period set; compliance export running; admin key scoped, with expiry, by a durable Owner (Enterprise only) | IT lead | Two weeks of exports without gaps |
