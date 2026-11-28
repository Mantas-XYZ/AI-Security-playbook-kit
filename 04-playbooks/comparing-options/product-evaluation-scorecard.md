# Product evaluation scorecard and exit plan

From *Secure AI at Work*, chapter 16 "Comparing the options".
Use it to compare AI products (assistants, coding agents, model platforms, open-weight models) on the same criteria, and to write the exit plan for the one you approve.

Settings, plans, prices and limits change often. Record the date of every piece of evidence.

## Before you start

- **At most two candidates plus the incumbent.** The tool the company already uses keeps running until the decision, and it is scored the same way as the others.
- **An enterprise trial.** Ask each vendor's sales team for an enterprise trial or a proof-of-concept tenant with the enterprise settings available. A business-plan trial can't show SCIM, retention periods or the audit export.

## How to run it (four weeks)

1. **Week 1: fix the criteria.** Write down the uses, the data classes each use needs, and the criteria below before any demo. Send every vendor the same questions.
2. **Week 2: test the settings.** IT applies the playbook's settings in a trial organisation or workspace. The security lead tests a leaver, a blocked connector, a retention period and an audit export.
3. **Week 3: pilot real tasks.** Ten to twenty people from the teams that asked run the same five tasks in each candidate, with test or internal data.
4. **Week 4: score and decide.** Score each option, write the exit plan for the winner, and take both to the executive owner of AI.

Treat every vendor the same way, including the one the company already uses.

## Scorecard

Score each criterion 2 (built in and tested), 1 (partly, an add-on or your own work) or 0 (missing).
Any 0 on a criterion the data class requires rules the option out; sum the rest.

| # | Criterion | Owner | What to check | Evidence | Option A | Option B | Incumbent |
|---|---|---|---|---|---|---|---|
| 1 | Sign-on and leavers | IT | SSO with MFA; automatic removal of leavers (SCIM); a test leaver loses access | Test result | | | |
| 2 | Retention and residency | Security lead | Shortest retention period you can set; storage and inference regions; what sits outside the region | Settings page and terms, dated | | | |
| 3 | Audit and export | Security lead | What the audit log holds; how long the vendor keeps it; how it reaches your log store | A first export in your log store | | | |
| 4 | Connectors and agents | Security lead | Per-tool or per-action approval; allowlist of MCP servers; agent and code-execution defaults; sandbox | A blocked connector and an approval prompt seen in the trial | | | |
| 5 | Admin controls | IT | Roles; per-group policies; sharing settings; settings that users and projects can't override | Settings page, dated | | | |
| 6 | Contract | Legal | No training on your content; processor terms; legal hold and preservation terms; zero data retention if needed; notice before terms change | Clause numbers | | | |
| 7 | Total cost | Finance | Seats at list or quoted price, usage at the pilot's rate, add-ons, preparation, running costs, for two years; the plan's seat minimum and term | Pilot's monthly cost per active user; the quote | | | |
| 8 | Exit | Security lead | Export of conversations and built work; written deletion confirmation on exit; how long a move would take | A test export | | | |
| | **Total** (only for options with no ruling-out 0) | | | | | | |

Which criteria a data class requires is set by your data classification. For confidential data, criteria 1, 3 and 6 usually are; a 0 there rules the option out unless a compensating step is written down and approved (for example, a monthly manual leaver review on a business plan).

## Retiring the tool that loses

Announce the decision, open an export window, and set a closing date.
Teams export what they built into your repository during the window; close the workspace on the date and file the vendor's deletion confirmation with the exit plan.

One line for leadership: "We chose [tool] for [use] because it passed the scorecard; [old tool] closes on [date] after a [n]-week export window."

## Exit plan (one page per approved tool)

Write it at approval, and get the vendor's written answers to anything its documentation doesn't cover (built work export, deletion confirmation) before you sign.
Review it at each renewal and whenever the vendor announces a change.

- **Tool and plan:**
- **Owner:**
- **Review date:**

1. **Data out.** How conversations and files reach your archive, and how often (for example, a daily or weekly compliance export).
2. **Built work.** Where prompts, skills, agents and evaluation sets are kept (master copies in your own repository). Connectors built as MCP servers behind your gateway.
3. **Identity and deletion.** How accounts are removed; the vendor's written confirmation that data is deleted after exit, and within what time.
4. **Fallback.** Which option takes over the use, and how long the move would take.

## Licence

Text licensed as described in this repository's LICENSE-CONTENT.md.
