# Copilot readiness checklist

> From *Secure AI at Work*, Chapter 12. What to finish before Microsoft 365 Copilot licences go out, and the gates for widening the pilot. Checked against Microsoft's documentation on 28 November 2026.

**Week 0.**

1. One Copilot licence assigned to an IT account through a dedicated group.
2. EU, EFTA, UK: Anthropic setting chosen; *No users* selected before 9 December 2026 if you want it off.

**Before the pilot licences go out.**

3. Default link type set to specific people; Anyone links set to expire or turned off.
4. Snapshot and activity reports run; sites open to everyone listed with owners; OneDrive, public teams, ownerless sites and guests checked.
5. Owner access reviews done for the sites the pilot users can reach.
6. Sites not yet fixed under Restricted Content Discovery, each with an owner and a date.
7. Labels published. E3 or Business Premium: Restricted encrypted without the extract right. E5 or a Purview add-on: DLP blocks Confidential and Restricted.
8. DLP blocks sensitive prompts and web search for them, after two weeks in simulation.
9. `Allow web search in Copilot` set explicitly; agent `User access` limited to the pilot group; external agents on request.
10. Audit on and Copilot records in the log store; retention set for *Microsoft Copilot experiences*; old Teams-and-Copilot policies replaced before 15 January 2027.
11. Office, Teams, Edge and mobile Copilot apps on a managed update channel.
12. Inactive site policy started.

**Pilot gates.**

| Gate | Pass when | Owner |
|---|---|---|
| Oversharing | No site with "Everyone except external users" or an organisation-wide link holds confidential content in the latest snapshot | SharePoint admin |
| DLP | Every Copilot DLP match from the last two weeks reviewed | Purview admin |
| Debt | Fewer sites held back than at pilot start, none past its date | SharePoint admin |
| Adoption | At least 60% of pilot users active each week, two to three weeks in a row | AI owner |
| Sign-off | Security lead and AI owner agree | Security lead |

Stop and roll back the pilot if a user reports seeing HR, salary or customer data they shouldn't.
