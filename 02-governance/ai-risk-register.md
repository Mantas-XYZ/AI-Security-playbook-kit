# AI risk register

> From *Secure AI at Work*, the book's Appendix A. The fields for each AI risk and eight starter rows (invented examples) to adapt.

**Owner of the register:** security lead ___ · **Reviewed:** monthly for open risks, twice a year in full · **Last review:** ___

**For each row, record:**

1. **ID and risk.** A short ID (AI-01) and one sentence: what could go wrong, through which tool or use.
2. **Rating.** Likelihood and impact on your usual scale; red, amber or green is enough to start. Green maps to the fast lane, amber to a standard review with controls, red to the steering group or "not allowed".
3. **Response.** Accept, mitigate, transfer or avoid, and the controls that carry it.
4. **Owner.** One named person, usually the use owner, who can make the decision and answer for it.
5. **Status and next review.** Open, in progress or closed, and the date someone looks again. An accepted risk stays in the register and keeps its review date.
6. **Links.** The inventory entry, the intake request, and any exception or impact assessment.

**Starter rows (invented examples).**

1. **AI-01 · Staff paste customer data into personal chatbot accounts.**

   - Rating: high likelihood, high impact.
   - Response: mitigate with the approved assistant, the acceptable use policy and browser warnings on managed devices.
   - Owner: ___ · Next review: ___

2. **AI-02 · An agent sends, pays or deletes without a person's approval.**

   - Rating: medium likelihood, high impact.
   - Response: avoid by removing the tool, or mitigate with an approval step and a kill switch.
   - Owner: use owner of the agent · Next review: ___

3. **AI-03 · Hidden instructions in an email, web page or file steer an assistant that has connectors.**

   - Rating: medium likelihood, high impact.
   - Response: mitigate by giving assistants that read outside content fewer rights, and by requiring approval for write actions.
   - Owner: ___ · Next review: ___

4. **AI-04 · The assistant surfaces files that were shared too widely.**

   - Rating: high likelihood, medium impact.
   - Response: mitigate by fixing permissions on the most-shared sites before rollout, and adding sensitivity labels.
   - Owner: IT lead and data owners · Next review: ___

5. **AI-05 · An unvetted MCP server, plugin or extension runs on laptops.**

   - Rating: medium likelihood, high impact.
   - Response: mitigate with discovery reports, a registry of vetted servers, and the AI factory for trying new ones.
   - Owner: ___ · Next review: ___

6. **AI-06 · A vendor changes its data terms after approval.**

   - Rating: medium likelihood, medium impact.
   - Response: mitigate with change notices, a quarterly re-read and a dated copy of the approved terms.
   - Owner: legal or procurement · Next review: ___

7. **AI-07 · An AI answer with a wrong fact reaches a customer.**

   - Rating: medium likelihood, medium impact.
   - Response: mitigate with the "check before it leaves" rule and review of customer-facing outputs; accept what remains.
   - Owner: ___ · Next review: ___

8. **AI-08 · A vendor keeps prompts for 30 days for abuse checks.**

   - Rating: low likelihood, medium impact.
   - Response: accept until renewal; no restricted data in the tool.
   - Owner: ___ · Next review: at renewal
