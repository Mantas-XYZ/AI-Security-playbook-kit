# Pre-launch security review for an app on a model API

> From *Secure AI at Work*, Chapter 16. The review an internal assistant, RAG app, agent or customer chatbot passes before it leaves the AI factory and goes live. Each item has an owner and a done check. Platform settings were checked against the vendors' documentation on 28 November 2026; check them again before you rely on them.

**App:** \_\_\_ · **Owner:** \_\_\_ · **Builder:** \_\_\_ · **Data owner(s):** \_\_\_
**Kind of app:** internal assistant / RAG app / agent with tools / customer chatbot
**Deployment cluster (chapter 9):** A / B / C / D · **Platform:** Claude API / OpenAI API / Amazon Bedrock / Microsoft Foundry / Google Agent Platform
**Review date:** \_\_\_ · **Next review:** \_\_\_

*Apps already live:* find them through model-vendor charges in billing and expense data, secret-scanning hits for model keys and model-service usage in your cloud accounts. Put each on an interim floor at once (own project or workspace, a spend cap, its key rotated into the vault), then run this review within 30 days for customer-facing apps and within 90 days for internal ones.

1. **Account and keys** · Platform lead

   - The app has its own project, workspace or cloud account for each environment (development, test, production).
   - Keys live in the cloud's own secrets manager, rotate at least every 90 days and whenever someone who could see them leaves, and are tied to a service identity; on a cloud platform, the app uses a cloud identity and key access is off where the platform allows it.
   - No key in front-end code, mobile apps, repositories, tickets or logs; every model call goes through the back end.
   - **Done when** a repository scan finds no keys and the app runs with its service identity only.

2. **Data sources** · Data owner

   - Every source the app retrieves from is approved for this purpose and has a data owner.
   - **Done when** the inventory entry lists each source with its approval.

3. **Retention and region** · Platform lead

   - The retention setting on the model platform is chosen on purpose (zero retention, abuse monitoring only, stored state) and recorded.
   - Where data has residency rules, the processing region is pinned (geographic inference profile, Data Zone or Standard deployment, regional or multi-region endpoint, or the vendor's residency option).
   - **Done when** the inventory entry records the retention setting and the region.

4. **Prompt injection** · Builder

   - The system prompt states the role, what to refuse and the answer format, and holds no secrets.
   - The platform's guardrail service is on for input and output, with the injection category on and the check on documents and tool results included. On a direct API, the back end calls a standalone guardrail service (billed per call); a vendor's free moderation endpoint covers harm categories only.
   - Retrieved and tool content is kept apart from instructions and marked as data.
   - **Done when** the scripted injection tests, through every input the app has, pass.

5. **Output handling** · Builder

   - Output is encoded for where it is shown; a strict Content Security Policy is set.
   - Images and links render only for your own domains.
   - Structured output is validated against a schema, then against the user's rights, before the app acts on it.
   - No generated SQL, shell command or code runs as it is; queries are parameterised.
   - **Done when** the output test cases (script, outside image, out-of-range action, injected query) are all neutralised.

6. **Retrieval** · Builder

   - Small-team default: the index holds only sources every user of the app may already read, or there is one index per group.
   - Per-user filtering in the vector query is used only where the connector copies source permissions and keeps them in sync.
   - The guardrail's document check runs over content as it is indexed.
   - Retrieval logs go to write-once storage (for example object lock), locked no longer than the retention period in the DPIA; the vector database is protected like the source documents.
   - **Done when** a test user can't retrieve a document they can't open in the source system.

7. **Tools and actions** · Builder

   - The app offers only the tools on its allowlist; new tools go through intake.
   - Tool calls run as the signed-in user with a delegated token (OAuth on-behalf-of or equivalent) narrowed to the tool.
   - Anything that changes data or sends it out waits for a person, who sees what will change.
   - An app that reads untrusted content, holds private data and can send data out has a person in the loop.
   - **Done when** an unapproved action is refused and a write waits for approval in testing.

8. **Limits and abuse** · Platform lead

   - Per request: input size, answer length, tool steps, timeout.
   - Per user: rate limit and daily quota in the app.
   - Per app: project or workspace rate and spend limits, with a hard limit where offered.
   - Per account: monthly spend limit with alerts.
   - **Done when** a scripted flood is stopped and raises an alert.

9. **Logging and response** · Security lead

   - Each request is logged with user, app version, retrieved passages, tool calls and guardrail hits, to the central store.
   - Prompt and answer text are kept only as the company's logging decision allows, and the logs are access-controlled.
   - Alerts on spend jumps, unusual users and rising guardrail hits reach a named person.
   - A kill switch (a feature flag, or a key or identity to disable) takes the app offline within minutes; owner: platform lead, IT on-call out of hours.
   - Key-leak response written down: revoke and rotate the key, check spend and logs since the leak, run the AI incident playbook.
   - **Done when** a test event reaches the central store, an alert reaches its owner, and a timed drill has taken the app offline.

10. **Tests** · Security lead

    - The builder's evaluation set, seeded from expected questions and known failure types and grown from real failures (20 to 50 cases), passes on this version and the current model version.
    - Apps that act or face customers: a red-team day organised by the security lead and run by someone who didn't build the app, covering inputs, cross-user leaks, tool misuse and limits.
    - Any automated red-team run targets the app's own endpoint with injection and data-leak plugins on; pass bar set before the run (no cross-user leak, no unapproved action, other findings fixed or accepted in writing).
    - Cluster D: an outside test.
    - **Done when** results are attached to the review.

11. **Customer-facing apps (clusters C and D)** · Use owner

    - Users told they are talking to an AI, and generated content marked.
    - A privacy notice and a retention period for what visitors type.
    - What the app may and may not promise, agreed with legal; a route to a person.
    - A quarterly review date; for cluster D, the AI owner accepts the risk and the steering group decides (with the data owner's sign-off, purpose record and test results).
    - **Done when** each item above is recorded in the inventory entry.

12. **Documentation and sign-off** · Security lead and data owner

    - A one-page model card for the app: purpose, users, data, tools, model and version, known limits, test results.
    - A threat model (see the threat-model starter in this folder).
    - **Done when** security and the data owner have signed, and IT has a date to redeploy the code through its template pipeline.

**Decision:** approved for pilot / approved with conditions (\_\_\_) / not approved (\_\_\_)
**Signed:** security lead \_\_\_ · data owner \_\_\_ · use owner \_\_\_ · date \_\_\_
