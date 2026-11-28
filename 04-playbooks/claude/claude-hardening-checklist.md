# Claude hardening checklist

> From *Secure AI at Work*, Chapter 10. The organisation settings to make, in order, before anyone is invited. Checked against Anthropic's documentation on 28 November 2026; check the current documentation before you change a production organisation.

**Organisation settings, in this order.**

| Step | Setting | Owner | Done when |
|---|---|---|---|
| 1 | Domain verified; `Require SSO for Claude` on; `Restrict organization creation` on | IT | A test account on a personal email can't sign up with your domain |
| 2 | SCIM (Enterprise), or Just-in-Time plus a monthly member review (Team); two or three Owners | IT | A test leaver loses access |
| 3 | Tenant Restrictions at the proxy (Enterprise) | Network team | Another organisation's login fails from the office |
| 4 | Connectors: only vetted ones; write tools `Needs approval`; `Let members request connectors` on, routed to intake | Security lead | Every enabled connector has an intake record |
| 5 | `Allow network egress` off; combined experience kept disabled until steps 1 to 7 are done | Security lead | The capabilities page shows off |
| 6 | `Public projects` off; `Share chats externally` off; artifact `External sharing` and `Email invitations outside your organization` off | Security lead | A test artifact can't be shared outside |
| 7 | Enterprise: retention period set; audit log exported monthly; Compliance API on if needed | Security lead | First export is in the log store |
| 8 | Spend limit for the organisation (Team) or each group (Enterprise) | Finance and IT | Limits match the pilot estimate |
