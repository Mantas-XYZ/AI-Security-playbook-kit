# Product evaluation scorecard and exit plan

From *Secure AI at Work*, chapter 16 "Comparing the options".
Use it to compare AI products (assistants, coding agents, model platforms, open-weight models) on the same criteria, and to write the exit plan for the one you approve.

Settings, plans and limits change often. Record the date of every piece of evidence.

## How to run it (four weeks)

1. **Week 1: fix the criteria.** Write down the uses, the data classes each use needs, and the criteria below before any demo. Send every vendor the same questions.
2. **Week 2: test the settings.** IT applies the playbook's settings in a trial organisation or workspace. The security lead tests a leaver, a blocked connector, a retention period and an audit export.
3. **Week 3: pilot real tasks.** Ten to twenty people from the teams that asked run the same five tasks in each candidate, with test or internal data.
4. **Week 4: score and decide.** Score each option, write the exit plan for the winner, and take both to the executive owner of AI.

Treat every vendor the same way, including the one the company already uses.

## Scorecard

Score each criterion 2 (built in and tested), 1 (partly, an add-on or your own work) or 0 (missing).

| # | Criterion | Owner | What to check | Evidence | Option A | Option B | Option C |
|---|---|---|---|---|---|---|---|
| 1 | Sign-on and leavers | IT | SSO with MFA; automatic removal of leavers (SCIM); a test leaver loses access | Test result | | | |
| 2 | Retention and residency | Security lead | Shortest retention period you can set; storage and inference regions; what sits outside the region | Settings page and terms, dated | | | |
| 3 | Audit and export | Security lead | What the audit log holds; how long the vendor keeps it; how it reaches your log store | A first export in your log store | | | |
| 4 | Connectors and agents | Security lead | Per-tool or per-action approval; allowlist of MCP servers; agent and code-execution defaults; sandbox | A blocked connector and an approval prompt seen in the trial | | | |
| 5 | Admin controls | IT | Roles; per-group policies; sharing settings; settings that users and projects can't override | Settings page, dated | | | |
| 6 | Contract | Legal | No training on your content; processor terms; zero data retention if needed; notice before terms change | Clause numbers | | | |
| 7 | Total cost | Finance | Seats, usage at the pilot's rate, add-ons, preparation, running costs, for two years | Pilot's monthly cost per active user | | | |
| 8 | Exit | Security lead | Export of conversations and built work; deletion on exit; how long a move would take | A test export | | | |
| | **Total** | | | | | | |

A 0 on criterion 1, 3 or 6 is a deal-breaker for confidential data unless a compensating step is written down (for example, a monthly manual leaver review on a business plan).

## Exit plan (one page per approved tool)

Write it at approval. Review it at each renewal and whenever the vendor announces a change.

- **Tool and plan:**
- **Owner:**
- **Review date:**

1. **Data out.** How conversations and files reach your archive, and how often (for example, a daily compliance export).
2. **Built work.** Where prompts, skills, agents and evaluation sets are kept (master copies in your own repository). Connectors built as MCP servers behind your gateway.
3. **Identity and deletion.** How accounts are removed; the vendor's written confirmation that data is deleted after exit, and within what time.
4. **Fallback.** Which option takes over the use, and how long the move would take.

## Licence

Text licensed as described in this repository's LICENSE-CONTENT.md.
