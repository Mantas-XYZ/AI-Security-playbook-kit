# Pre-launch security review for an app on a model API

> From *Secure AI at Work*, Chapter 15. The review an internal assistant, RAG app, agent or customer chatbot passes before it leaves the AI factory and goes live. Each item has an owner and a done check. Platform settings were checked against the vendors' documentation on 28 November 2026; check them again before you rely on them.

**App:** \_\_\_ · **Owner:** \_\_\_ · **Builder:** \_\_\_ · **Data owner(s):** \_\_\_
**Kind of app:** internal assistant / RAG app / agent with tools / customer chatbot
**Deployment cluster (chapter 17):** A / B / C / D · **Platform:** Claude API / OpenAI API / Amazon Bedrock / Microsoft Foundry / Google Agent Platform
**Review date:** \_\_\_ · **Next review:** \_\_\_

1. **Account and keys** · Platform lead

   - The app has its own project, workspace or cloud account for each environment (development, test, production).
   - Keys live in the vault, rotate on a schedule and are tied to a service identity; on a cloud platform, the app uses a cloud identity and key access is off where the platform allows it.
   - No key in front-end code, mobile apps, repositories, tickets or logs; every model call goes through the back end.
   - **Done when** a repository scan finds no keys and the app runs with its service identity only.

2. **Data, retention and region** · Data owner

   - Every source the app retrieves from is approved for this purpose and has a data owner.
   - The retention setting on the model platform is chosen on purpose (zero retention, abuse monitoring only, stored state) and recorded.
   - Where data has residency rules, the processing region is pinned (geographic inference profile, Data Zone or Standard deployment, regional or multi-region endpoint, or the vendor's residency option).
   - **Done when** the inventory entry lists the sources, the retention setting and the region.

3. **Prompt injection** · Builder

   - The system prompt states the role, what to refuse and the answer format, and holds no secrets.
   - The platform's guardrail service is on for input and output, including the check on documents and tool results.
   - Retrieved and tool content is kept apart from instructions and marked as data.
   - **Done when** the scripted injection tests, through every input the app has, pass.

4. **Output handling** · Builder

   - Output is encoded for where it is shown; a strict Content Security Policy is set.
   - Images and links render only for your own domains.
   - Structured output is validated against a schema, then against the user's rights, before the app acts on it.
   - No generated SQL, shell command or code runs as it is; queries are parameterised.
   - **Done when** the output test cases (script, outside image, out-of-range action, injected query) are all neutralised.

5. **Retrieval** · Builder

   - Each indexed passage carries the permissions of its source, kept in sync.
   - The vector query filters by the signed-in user's identity and groups.
   - Indexes are partitioned by department or sensitivity; the vector database is protected like the source documents.
   - **Done when** a test user can't retrieve a document they can't open in the source system.

6. **Tools and actions** · Builder

   - The app offers only the tools on its allowlist; new tools go through intake.
   - Tool calls run as the signed-in user with a narrow token.
   - Anything that changes data or sends it out waits for a person, who sees what will change.
   - An app that reads untrusted content, holds private data and can send data out has a person in the loop.
   - **Done when** an unapproved action is refused and a write waits for approval in testing.

7. **Limits and abuse** · Platform lead

   - Per request: input size, answer length, tool steps, timeout.
   - Per user: rate limit and daily quota in the app.
   - Per app: project or workspace rate and spend limits, with a hard limit where offered.
   - Per account: monthly spend limit with alerts.
   - **Done when** a scripted flood is stopped and raises an alert.

8. **Logging and response** · Security lead

   - Each request is logged with user, app version, retrieved passages, tool calls and guardrail hits, to the central store.
   - Prompt and answer text are kept only as the company's logging decision allows, and the logs are access-controlled.
   - Alerts on spend jumps, unusual users and rising guardrail hits reach a named person.
   - A kill switch that takes the app offline has been tested.
   - **Done when** a test event reaches the central store and an alert reaches its owner.

9. **Tests** · Security lead

   - The evaluation set (start with 20 to 50 cases from real failures) passes on this version and the current model version.
   - Apps that act or face customers: a red-team session by someone who didn't build the app.
   - Customer-facing apps on confidential data: an outside test.
   - **Done when** results are attached to the review.

10. **Documentation and sign-off** · Security lead and data owner

    - A one-page model card for the app: purpose, users, data, tools, model and version, known limits, test results.
    - A threat model (see the threat-model starter in this folder).
    - For customer-facing apps: what the app may and may not promise, agreed with legal and the business owner; a route to a person; an AI notice where required.
    - **Done when** security and the data owner have signed, and IT has a deployment date.

**Decision:** approved for pilot / approved with conditions (\_\_\_) / not approved (\_\_\_)
**Signed:** security lead \_\_\_ · data owner \_\_\_ · business owner \_\_\_ · date \_\_\_
