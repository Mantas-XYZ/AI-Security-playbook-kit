# ChatGPT hardening checklist

> From *Secure AI at Work*, Chapter 13. Workspace settings for ChatGPT Business or Enterprise, in order, with owner and a done check. Checked against OpenAI's documentation on 28 November 2026.

1. **Migrate the GPTs** · IT lead · before 11 December 2026

   - Pull the inventory, triage by use, migrate the ones that matter.
   - **Done when** every active GPT is migrated or its owner has a retirement notice.

2. **Audit the workspace** · IT lead

   - List connected apps, shared links, public GPTs, saved memories and admins.
   - **Done when** the audit list is filed.

3. **Require SSO** · IT lead

   - Verify domains; SSO on Optional, then Required; a second Owner or global admin as break-glass.
   - **Done when** a test account can't sign in without SSO.

4. **Remove leavers automatically** · IT lead · Enterprise

   - SCIM on, groups assigned, automatic account creation off, manual members reviewed. On Business: a leaver step in HR offboarding.
   - **Done when** a test leaver loses access within one sync.

5. **Create the roles** · IT lead · Enterprise

   - Regulated, pilot and lockdown roles; memory and Work off by default, granted by role.
   - **Done when** a test user's effective access matches their role.

6. **Limit the apps** · Security lead

   - Vetted apps only, read actions, approval on Always ask, restricted drives blocked.
   - **Done when** every enabled app has an intake record.

7. **Keep GPTs and plugins inside** · IT lead

   - Sharing within the workspace, third-party GPTs owner-approved, action domains listed.
   - **Done when** the sharing settings match.

8. **Pilot Work and agents** · Security lead

   - Work, Workspace Agents and Codex for the pilot role only; agent-owned connections off.
   - **Done when** nobody outside the pilot role has them.

9. **Keep the records** · IT lead · Enterprise

   - Retention period set, compliance export running, admin key scoped with an expiry.
   - **Done when** two weeks of exports have no gaps.
