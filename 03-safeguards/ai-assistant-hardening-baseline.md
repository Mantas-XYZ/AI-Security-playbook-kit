# AI assistant hardening baseline

> From *Secure AI at Work*, the book's Appendix A. Vendor-neutral settings for any AI assistant, in the order to set them. The product playbooks give the named settings.

**Product:** ___ **Plan:** ___ **Settings checked on:** ___ **By:** ___

1. **Buy a business plan** · IT lead

   - A plan whose terms exclude your content from training by default and give admins control; save a dated copy of the terms.
   - **Done when** the vendor questions are answered and filed (see ai-vendor-questions.md in 02-governance).

2. **Require single sign-on** · IT

   - Domain verified; sign-in only through your identity provider; two or three admins, one of them a break-glass account.
   - **Done when** a test account cannot sign in without single sign-on.

3. **Remove leavers automatically** · IT

   - Automatic provisioning where the plan offers it; otherwise a leaver step in HR offboarding and a monthly member review.
   - **Done when** a test leaver loses access within a day.

4. **Set training, feedback and retention** · Security lead

   - Training on your content off for the whole company; feedback off, or its handling understood; retention set to the shortest period your records allow.
   - **Done when** the settings match the answers on the vendor card.

5. **Keep sharing inside the company** · Security lead

   - Public links and sharing outside the company off; a named exception with an end date for a team that needs it.
   - **Done when** a test share to an outside address fails.

6. **Limit connectors and add-ons** · Security lead

   - Only vetted connectors, plugins and MCP servers; read-only first; write actions need a person's approval; new ones requested through intake.
   - **Done when** every enabled connector has an intake record.

7. **Keep the records** · Security lead

   - Audit logs of use and admin changes exported to your log store, with an owner who reads the alerts.
   - **Done when** two weeks of exports arrive without gaps.

8. **Fix oversharing before the assistant reads company data** · IT lead and data owners

   - Review sites and folders open to everyone; label confidential data so data loss prevention can act on it.
   - **Done when** the most-shared sites are reviewed and the fixes are made.

9. **Hold back agents, memory and network access** · Security lead

   - Agent features, memory, code execution and outbound network access for a pilot group only, until the agent approval card is done.
   - **Done when** nobody outside the pilot group has them.

10. **Cap the spend and pin the tenant** · Finance and IT

    - A spending limit per group; where the product supports it, block sign-in to other organisations' accounts from company networks.
    - **Done when** the limits match the pilot estimate and a test login to another organisation fails.

**Re-check** settings and terms every quarter and before each renewal, and write the date at the top.
