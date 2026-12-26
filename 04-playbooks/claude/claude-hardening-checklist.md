# Claude hardening checklist

> From *Secure AI at Work*, Chapter 11. The organisation settings to make, in order, before anyone is invited. Checked against Anthropic's documentation on 9 December 2026; check the current documentation before you change a production organisation.

**Organisation settings, in this order.**

1. **Require SSO** · IT

   - Domain verified; `Require SSO for Claude` on; `Restrict organization creation` on.
   - **Done when** a test account on a personal email can't sign up with your domain.

2. **Remove leavers** · IT

   - SCIM on Enterprise, or Just-in-Time plus a monthly member review on Team; two or three Owners.
   - **Done when** a test leaver loses access.

3. **Pin the network to your organisation** · Network team · Enterprise

   - Tenant Restrictions at the proxy.
   - **Done when** another organisation's login fails from the office.

4. **Limit the connectors** · Security lead

   - Vetted ones only; write tools `Always ask` (formerly `Needs approval`); `Let members request connectors` on, routed to intake.
   - **Done when** every enabled connector has an intake record.

5. **Close the network** · Security lead

   - `Allow network egress` off; on Team, the combined experience's `Allow "Skip all approvals" mode` and `Allow "Always allow" for connector tools` off.
   - **Done when** the capabilities page shows off.

6. **Keep sharing inside** · Security lead

   - `Public projects` off; `Share chats externally` off; artifact `External sharing` and `Email invitations outside your organization` off.
   - **Done when** a test artifact can't be shared outside.

7. **Keep the records** · Security lead · Enterprise

   - Retention period set; audit log exported at least weekly; Compliance API on if needed.
   - **Done when** the first export is in the log store.

8. **Cap the spend** · Finance and IT

   - A limit for the organisation on Team, or for each group on Enterprise.
   - **Done when** the limits match the pilot estimate.

9. **Deploy the Claude Code policy** · IT

   - The managed-settings baseline ([managed-settings.json](managed-settings.json)) through device management, with your registries, code host and organisation ID in place of the placeholders.
   - **Done when** it has run on one developer's machine for a day, and Windows developers and CI runners have their own route.
