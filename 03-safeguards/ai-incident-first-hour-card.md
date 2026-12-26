# AI incident first-hour card

> From *Secure AI at Work*, Chapter 8. What to do in the first hour of an AI incident.

**Call:** security lead \_\_\_ · IT on-call \_\_\_ · use owner of the agent \_\_\_ · privacy and DPO \_\_\_

**Switch off (first 30 minutes):** the agent (kill switch) · the connector or MCP server · its grant in the identity provider and its refresh token

**Do not:** delete the agent, reset the workspace or wipe the device before the evidence is exported

**Keep (same day):** prompts and outputs (hold) · tool calls · model and version · agent settings and memory view · the relevant logs, hashed, in the evidence store

**Clocks:** personal data → privacy assesses the risk on day 1; regulator within 72 hours of awareness unless unlikely to result in risk · we are a processor → tell the customer within \_\_\_ hours (contract) · sector rule (NIS2, DORA) → \_\_\_ hours · high-risk AI system, serious incident (from December 2027) → tell the provider at once, then the authority

**Then:** rotate any secret the agent could see · clear its memory · back one stage · lessons to the steering group

The steps behind the card are in Chapter 8 of the book.
