# First 90 days: plan tracker

> From *Secure AI at Work*, Chapter 18. A tracker for the security lead's first 90 days of AI adoption in a company of about 50 to 1,000 people. Fill in the owners and dates, tick each step when its "done when" is true, and bring the tracker to the steering group every two weeks.

Company \_\_\_ · executive owner of AI \_\_\_ · security lead \_\_\_ · IT lead \_\_\_ · start date (day 1) \_\_\_

## Days 1 to 30: one approved tool on a baseline

1. **Owner named.** The CEO names one executive owner of AI; a short risk appetite is agreed.
   - Owner: CEO · Due: day 7 · Done when: the name and the appetite are in writing.
2. **Quick wins.** Approved route page published (tool, data rules, request form); consent control on; audit logs on and exported.
   - Owner: security lead with IT lead · Due: day 14 · Done when: the page is live, a test consent request lands with IT, and the first export has run.
3. **Inventory.** AI tools found from sign-in logs, app grants, the web proxy and expenses; short survey sent to staff.
   - Owner: security lead · Due: day 21 · Done when: every tool has a row with an owner; the approved-tool share is recorded as the day-one baseline.
4. **Approved tool.** One assistant on a business plan chosen and its gates passed: contract, no training on your content, retention set, data location checked, sign-in through the identity provider with SCIM.
   - Owner: IT lead (privacy for contract and location) · Due: day 30 · Done when: the approval record shows every gate with its evidence and date.
5. **Baseline.** Identity, tool gates, data rules, consent control and logs in place for the approved tool.
   - Owner: IT lead · Due: day 30 · Done when: removing a test user removes their access, and a named person has read the first week of logs.
6. **Existing tools.** For each tool already in use: approve, replace or block, with a date and the route to the approved tool.
   - Owner: security lead · Due: day 30 · Done when: every inventory row has a decision and a date.
7. **Dated deadlines.** Product deadlines in the playbooks checked for tools you already have.
   - Owner: IT lead · Due: day 14 · Done when: each one is in the plan with an owner.

## Days 31 to 60: the policy and a pilot

8. **Policy.** One-page acceptable use policy and approved tool list published; two-page AI policy signed.
   - Owner: executive owner of AI, HR publishes · Due: day 40 · Done when: staff have confirmed they read the acceptable use policy.
9. **Intake.** Request form with a fast lane and an exception route open.
   - Owner: IT lead · Due: day 40 · Done when: a test request is answered within the fast-lane time.
10. **Pilot.** 20 to 50 users from teams whose files are clean, plus IT, security and one development team; licences through one group.
    - Owner: executive owner of AI · Due: day 45 · Done when: the pilot group exists and the users are briefed on what they will notice.
11. **Champions.** One per team, from the pilot, with an hour a week for office hours.
    - Owner: executive owner of AI · Due: day 45 · Done when: names are published.
12. **Training.** Base course for everyone before access; approver and builder layers planned.
    - Owner: HR, content from the security lead · Due: before each user's access · Done when: the internal training record lists names and dates.
13. **Gates.** Baseline holds on every pilot account; data clean; people using it. Stop and roll back if anyone sees data they should not.
    - Owner: IT lead, data owners, executive owner of AI · Due: weekly from day 50 · Done when: all three pass and the security lead and executive owner sign off.

## Days 61 to 90: measure and report

14. **Widen.** Access grows in waves while the gates keep passing.
    - Owner: security lead · Due: from day 60.
15. **Monthly review.** New unapproved tools from the inventory feeds: approve, replace or block.
    - Owner: IT lead and security lead · Due: day 70.
16. **Alerts and drill.** First AI alerts tuned; the incident first-hour card rehearsed; time to revoke a connector recorded.
    - Owner: security lead · Due: day 80.
17. **Board update.** One page: plan status, four metrics against the day-one baseline, open risks with owners, and the year-one plan as the decision asked.
    - Owner: executive owner of AI, drafted by the security lead · Due: day 90.

## Metrics to record from day 1

- **Value:** active users against licences; use cases live; time saved (survey estimate).
- **Risk:** share of AI use on approved tools; tools behind sign-on with logs exported; incidents and near misses; exceptions past their end date.
- **Speed:** days from request to decision; minutes to revoke a connector in the last drill.

## After day 90: year-one plan (move each step when its trigger appears)

- **Agents:** one agent at stage 1, read-only; kill switch tested before it writes; stage 2 on evidence.
- **Gateways:** MCP allowlist from the first request; MCP gateway at more than about five servers or the first agent that writes; AI gateway when a second app calls model APIs.
- **AI factory and custom apps:** factory opens with test data; first result promoted through IT into a landing zone; custom apps on model APIs.
- **Evaluation:** evaluations on every change to an app you build; outside test before a customer-facing launch; incident exercise and policy review once a year.
