# ChatGPT hardening checklist

> From *Secure AI at Work*, Chapter 12. Workspace settings for ChatGPT Business or Enterprise, in order, with owner and a done check. Checked against OpenAI's documentation on 28 November 2026 (draft, under review).

| Step | Setting | Owner | Done when |
|---|---|---|---|
| 1 | Domains verified; SSO Optional, then Required; one break-glass account | IT | A test account without SSO can't sign in |
| 2 | SCIM on and automatic account creation off (Enterprise) | IT | A test leaver loses access |
| 3 | Apps: only vetted ones; read actions; approval on Always ask or Allow read actions | Security lead | Every enabled app has an intake record |
| 4 | Safety & Security Controls block restricted drives and labels (Enterprise) | Security lead | A restricted site doesn't appear in a test search |
| 5 | GPT sharing invite-only or workspace; inventory pulled; migration done before 11 December 2026 | Owner | Every active GPT has a plugin or a retirement date |
| 6 | Memory off for regulated roles; shared links off if not needed (Enterprise) | Security lead | Role settings match the list |
| 7 | Agent mode and Workspace Agents for a pilot role only; Lockdown Mode role for the most exposed staff | Security lead | Pilot role assigned |
| 8 | Retention period set; compliance export running; admin key scoped with an expiry | Archive owner | Two weeks of exports without gaps |
