# Microsoft 365 Copilot readiness checklist

> From *Secure AI at Work*, Chapter 12. The clean-up and tenant settings before Copilot licences go beyond one IT account, in order, with owner and a done check. Checked against Microsoft's documentation on 28 November 2026.

1. **Unlock the clean-up tools** · IT lead · week 0

   - One Copilot licence to an IT account through a dedicated group; the Anthropic setting chosen explicitly.
   - **Done when** the SharePoint admin can run the data access governance reports.

2. **Stop new oversharing** · SharePoint admin

   - Default link type set to specific people; Anyone links set to expire or turned off.
   - **Done when** a new sharing link defaults to specific people.

3. **Find and fix** · SharePoint admin, site owners

   - Snapshot and activity reports run; OneDrive, public teams, ownerless sites and guests checked; owner reviews for the sites the pilot users can reach.
   - **Done when** no site the pilot can reach is open to everyone with confidential content.

4. **Hold back the rest** · SharePoint admin

   - Restricted Content Discovery on the sites not yet fixed, each with an owner and a date.
   - **Done when** every held-back site has both.

5. **Keep groups current** · IT lead, HR

   - Licences only through the group; old groups removed at every move; quarterly review of sensitive groups.
   - **Done when** a test mover loses the old team's sites at the move.

6. **Label and protect** · Purview admin

   - Labels published. E3 or Business Premium: Restricted encrypted without the extract right. E5 or a Purview add-on: DLP blocks Confidential and Restricted. Sensitive prompts and their web search blocked after two weeks in simulation.
   - **Done when** a test prompt with a card number shows the policy message.

7. **Set the tenant-wide switches** · Microsoft 365 admin

   - `Allow web search in Copilot` set explicitly; agent `User access` limited to the pilot group; external agents on request.
   - **Done when** each value and its reason is written in the decision log.

8. **Keep the records** · Purview admin, security lead

   - Audit on and Copilot records in the log store; retention set for *Microsoft Copilot experiences*; old combined *Teams chats and Copilot interactions* policies replaced.
   - **Done when** a test interaction shows up in the log store.

9. **Patch the apps** · IT lead

   - Office, Teams, Edge and mobile Copilot apps on a managed update channel; the inactive site policy started.
   - **Done when** every pilot device reports the current channel.

## Pilot gates

| Gate | Pass when | Owner |
|---|---|---|
| Oversharing | No site with "Everyone except external users" or an organisation-wide link holds confidential content in the latest snapshot | SharePoint admin |
| DLP | Every Copilot DLP match from the last two weeks reviewed | Purview admin |
| Debt | Fewer sites held back than at pilot start, none past its date | SharePoint admin |
| Adoption | At least 60% of pilot users active each week, two to three weeks in a row | AI owner |
| Sign-off | Security lead and AI owner agree | Security lead |
