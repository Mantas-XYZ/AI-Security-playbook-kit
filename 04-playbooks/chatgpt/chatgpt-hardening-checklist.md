# ChatGPT hardening checklist

> From *Secure AI at Work*, Chapter 13. Workspace settings for ChatGPT Business or Enterprise, in order, with owner and a done check. Checked against OpenAI's documentation on 10 December 2026.

1. **Audit the workspace** · IT lead

   - List connected apps, shared links, shared GPTs and plugins, saved memories and admins.
   - **Done when** the audit list is filed.

2. **Own the plugins that replace GPTs** · IT lead

   - List the GPTs people relied on. On Enterprise, an admin can still migrate them through the ChatGPT Admin plugin until 28 February 2027, even after they stopped opening. Rebuild custom actions as vetted apps and give every plugin an owner.
   - **Done when** every plugin has an owner and no team still depends on a GPT.

3. **Require SSO** · IT lead

   - Verify domains; SSO on Optional, then Required; a second Owner or global admin as break-glass.
   - **Done when** a test account can't sign in without SSO.

4. **Remove leavers** · IT lead

   - Enterprise: SCIM on, groups assigned, automatic account creation off, manual members reviewed. Business: a leaver step in HR offboarding, checked monthly.
   - **Done when** a test leaver loses access within one sync, or the monthly check finds nobody.

5. **Create the roles** · IT lead · Enterprise

   - Regulated, pilot and lockdown roles; memory and Work off by default, granted by role.
   - **Done when** a test user's effective access matches their role.

6. **Limit the apps** · Security lead

   - Vetted apps only, read actions, approval on Always ask, restricted drives blocked.
   - **Done when** every enabled app has an intake record.

7. **Keep plugins and any remaining GPTs inside** · IT lead

   - Plugin sharing and publishing for builders only; where GPTs remain, sharing within the workspace, third-party GPTs owner-approved, action domains listed.
   - **Done when** the sharing settings match.

8. **Pilot Work, agents and Codex** · Security lead

   - Work, Workspace Agents and Codex for the pilot role only; agent-owned connections off; Codex sandbox and approval requirements set centrally.
   - **Done when** nobody outside the pilot role has them, and a developer can't switch Codex to full access.

9. **Keep the records** · IT lead · Enterprise

   - Retention period set, compliance export running, admin key scoped with an expiry.
   - **Done when** two weeks of exports have no gaps.
