# First 90 days: plan tracker

> From *Secure AI at Work*, Chapter 18. A tracker for the security lead's first 90 days of AI adoption in a company of about 50 to 1,000 people. Fill in the names and dates, tick each step when its "done when" is true, and bring the tracker to the steering group (or, in a small company, the monthly half hour with the AI owner) every two weeks.

Company \_\_\_ · AI owner \_\_\_ · security lead \_\_\_ · IT lead \_\_\_ · privacy and legal \_\_\_ · start date (day 1) \_\_\_

**How to read it.**

- **Always** steps are the minimum path: every company needs them from the first day. An always step with a reduced version says what the minimum path keeps of it. **Menu** steps are added as time allows.
- **Owner** is the one accountable role for the step, copied from the book's "who owns each step" matrix (figure fig-ch18-raci). Only step 1 belongs to the CEO.
- **Effort** is the book's rough estimate of hours for the security lead (SL) and for IT, for a company of a few hundred people. Privacy, legal and HR time comes on top.
- The full tracker is about 105 hours of the security lead's time and about 55 hours of IT time over 13 weeks, with the first month the heaviest (about ten hours a week).
- **One day a week or less?** Do the always steps only, some in their reduced version (about 25 hours in the first month). Then the inventory is one pull of sign-in logs, only high-risk existing tools get a decision, the policy is the one-page acceptable use policy, the request route stands in for intake, the pilot runs as one wave behind the baseline gate, the drill waits, and the board gets a short note with two numbers.

## Week one

1. **Owner named.** *Always.* The CEO names the AI owner, the one executive accountable for AI; a short risk appetite is agreed.
   - Owner: CEO · Effort: SL 2 h · Due: day 5 · Done when: the name and the appetite are in writing.
2. **Budget.** *Always.* Budget approved for pilot seats and for a plan tier that includes single sign-on, SCIM and audit log export.
   - Owner: AI owner · Effort: SL 2 h, IT 2 h · Due: day 7 · Done when: the budget line and the plan tier are approved in writing.
   - No plan with single sign-on in budget? Either approve the plan with a named upgrade date and keep it to public and internal data until then, or pick another product.
3. **Contract and data protection checked.** *Always.* Procurement and the legal and data protection review of the likely contract start now, together with any works council consultation; they usually take longer than the settings and set the pilot's start date. If they slip, do not start a team on trial terms: use the weeks for the clean-up and the training content.
   - Owner: privacy and legal · Effort: SL 3 h, IT 1 h · Due: started day 7, signed before go-live (plan for about six weeks) · Done when: contract and data processing terms are signed, no training on your content, retention and data location recorded.
4. **Request route.** *Always.* A shared mailbox or simple form for AI requests, and a named person who answers within a few working days. It stays the route to yes until intake opens in month two.
   - Owner: security lead · Effort: SL 2 h, IT 1 h · Due: day 7 · Done when: the route is on the intranet and a test request has been answered.

## Days 1 to 30: one approved tool on a baseline

5. **Inventory.** *Always (reduced version: one pull of sign-in logs).* AI tools found from sign-in logs, app grants, the web proxy and expenses; short survey sent to staff asking what they use and what they need. Do this before choosing the tool.
   - Owner: security lead · Effort: SL 12 h, IT 6 h · Due: day 14 · Done when: every tool has a row with an owner, and the day-30 baselines are recorded (approved-tool share, share of tools behind sign-on with logs exported).
6. **Approved tool.** *Always.* One assistant on a business plan chosen from what the inventory shows. If the company already pays for a candidate (a Microsoft 365 tenant, ChatGPT seats a team bought), harden what you have first and choose a second product only if the inventory shows work it cannot do.
   - Owner: AI owner · Effort: SL 6 h, IT 4 h · Due: day 18 · Done when: the choice and the reason are recorded.
7. **Quick wins and baseline.** *Always.* The five baseline items for the approved tool: sign-in through the identity provider with SCIM; the tool's gates (contract, no training, retention, location); one-page data rules; consent control; audit logs on, exported and read. Approved-route page published once the tool is chosen.
   - Owner: security lead · Effort: SL 8 h, IT 16 h · Due: day 30 · Done when: removing a test user removes their access, a test consent request lands with IT, and a named person has read the first week of logs.
   - Tell people before consent control and blocks go live: adding an app now opens a request instead of a consent prompt, and a blocked site shows a page naming the approved tool and the request route.
8. **Existing tools.** *Menu; always for high-risk tools.* For each tool already in use: approve, replace or block, with a date. Block a tool only after the people who rely on it have the approved tool in their wave. Tools that are high-risk now, such as personal accounts holding confidential data, are blocked at once, with the request route as the way back.
   - Owner: security lead · Effort: SL 8 h, IT 2 h · Due: day 30 · Done when: every inventory row has a decision and a date.
9. **Dated deadlines.** *Menu.* Product deadlines in the playbooks checked for the tools you already have.
   - Owner: security lead · Effort: SL 1 h · Due: day 14 · Done when: each one is in the plan with a date.

## Days 31 to 60: the policy and a pilot

10. **Policy.** *Always (reduced version: the one-page acceptable use policy and the approved tool list).* One-page acceptable use policy and approved tool list published; two-page AI policy signed.
    - Owner: AI owner (HR publishes) · Effort: SL 12 h, IT 1 h · Due: day 40 · Done when: staff have confirmed they read the acceptable use policy.
11. **Announcement sent.** *Menu.* Which tool is approved, what it is for, where the policy lives, how to ask for more, and what users will see when consent control and blocks go live.
    - Owner: AI owner · Effort: SL 2 h · Due: day 40 · Done when: the message has gone to all staff.
12. **Base training content ready.** *Menu (in the EU, keep at least a recorded base briefing).* Short base course for everyone before access; approver and builder layers planned.
    - Owner: security lead (written with HR) · Effort: SL 8 h · Due: day 40 · Done when: the course exists and the training record template is ready.
13. **Intake.** *Menu (the minimum path keeps the request route).* Request form with a fast lane and an exception route open; it takes over from the request route.
    - Owner: security lead · Effort: SL 6 h, IT 4 h · Due: day 45 · Done when: a test request is answered within the fast-lane time.
14. **Pilot.** *Always (reduced version: one wave behind the baseline gate).* 20 to 50 users from teams whose files are clean, plus IT, security and one development team; licences through one group; one champion per team with an hour a week; base training done and recorded.
    - Owner: AI owner · Effort: SL 12 h, IT 8 h (including weekly gate checks) · Due: day 45 · Done when: the pilot group exists, users are briefed, and the training record lists names and dates.
15. **Gates.** *Menu.* Checked weekly; the pilot runs at least two to three weeks. Starting values are the book's advice.
    - 1 Baseline holds: every pilot account signs in through the identity provider; policy and logs reach all of them. IT lead fixes gaps.
    - 2 Data clean: no confidential content open to everyone among the sites pilot users reach; where DLP is in place, every match reviewed; where it is not, an oversharing report or a site-permission review. Data owners hold back what is not ready.
    - 3 Used: at least 60% of pilot users active each week, for two to three weeks in a row. The IT lead or the champions pull the number from the admin console.
    - Sign-off: the AI owner. Stop: anyone may report seeing HR, salary or customer data they should not; the security lead decides to stop and roll back, then investigates with the AI incident first-hour card.

## Days 61 to 90: measure and report

16. **Widen.** *Menu.* Access grows in waves of about 25 to 50% of the remaining staff, at least a week apart, with the gates checked again before each wave.
    - Owner: AI owner · Effort: SL 6 h, IT 6 h · Due: from day 60 · Done when: each wave is signed off and recorded.
17. **Monthly review.** *Menu.* New unapproved tools from the inventory feeds: approve, replace or block.
    - Owner: security lead · Effort: SL 2 h, IT 2 h · Due: day 70.
18. **Alerts and drill.** *Menu.* First AI alerts tuned; the incident first-hour card rehearsed; time to revoke a connector recorded.
    - Owner: security lead · Effort: SL 6 h, IT 2 h · Due: day 80.
19. **Board update.** *Always (reduced version: a short note with active users and the approved-tool share).* One page: plan status, four metrics against their baselines, open risks with owners, and the year-one plan as the decision asked.
    - Owner: AI owner (drafted by the security lead) · Effort: SL 8 h, IT 1 h · Due: day 90.

## Metrics and their baselines

The book's metric set (chapter 18). The four marked "board" go on the day-90 page. Targets are the book's starting values.

| Metric | Source | Baseline from | Starting target |
|---|---|---|---|
| Active users against licences (value, board) | Admin console | Pilot start | 60% weekly, as at the gate |
| Use cases live | Inventory | Pilot start | Rising each quarter |
| Time people say they save (value, estimate) | Short user survey | Pilot start | Reported, marked as an estimate |
| Share of AI use on approved tools (risk, board) | AI sign-ins or proxy hits | Day-30 inventory | Rising each month |
| Tools behind sign-on with logs exported (risk) | Identity provider, log store | Day-30 inventory | All approved tools |
| Incidents and near misses (risk, board) | Incident log | Day 1 | Each one reviewed, with an owner |
| Exceptions past their end date (risk) | Exception register | Intake opens | None |
| Days from request to decision (speed, board) | Request route, intake | First request | Fast lane within two working days |
| Minutes to revoke a connector (speed) | Drill record | First drill | 30 minutes in working hours |

**Approved-tool share, measured the same way each month:** of all sign-ins to AI tools in the identity provider, or all web proxy hits to AI sites, the share that goes to approved tools. Name the source on the page.

## After day 90: year-one plan (move each step when its trigger appears)

| Workstream | Trigger | Owner | Small-company minimum |
|---|---|---|---|
| Agents | First agent request with a named use owner, once the baseline holds and the pilot has widened | Agent's use owner (security lead sets the stage) | One read-only agent at stage 1 in a product you already approved; kill switch tested before it writes; stage 2 on evidence |
| Gateways | More than about five MCP servers or the first agent that writes (MCP gateway); a second app calling model APIs (AI gateway) | IT lead | Client allowlists and a registry in a spreadsheet until the trigger |
| AI factory and custom apps | A builder whose idea needs company data sources a cloud development environment on test data cannot give | AI factory owner in IT (AI owner accountable) | A workspace in the agent or low-code platform you already license as the first factory, a folder of test data and a person who decides what may connect; it can open once the baseline holds, often before day 90; results reach production only through IT |
| Evaluation | The first app you build, or the first agent that reads untrusted content | The app or agent owner | A scripted test set with injection attempts, run by the app's owner on every change; an outside test priced into the launch budget of anything customer-facing; yearly incident exercise and policy review |

Builders who cannot wait for the factory: in month one, give them a cloud development environment or a vendor-hosted agent environment working on a masked test copy of the data, with no live customer records, and move the work into the factory when it opens.

Framework: align to one in year one (ISO/IEC 42001 if you hold or plan ISO 27001 or sell to larger European companies, the NIST AI RMF if not), and decide on certification when customers or tenders require it.
