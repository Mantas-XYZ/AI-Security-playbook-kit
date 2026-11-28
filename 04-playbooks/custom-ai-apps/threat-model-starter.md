# Threat-model starter for an app on a model API

> From *Secure AI at Work*, Chapter 15. A one-hour exercise for the builder, the platform lead and the security lead before the launch review. Fill in each part; anything marked "not covered" becomes a condition of launch or an accepted risk with an owner.

## 1. Describe the app in five lines

- **Purpose:** what question or task it handles, for whom.
- **Users:** staff only, named groups, customers, the public.
- **Model and platform:** model, version, direct API or cloud platform, region.
- **Data it reads:** each retrieval source and its data owner; what users type.
- **What it can do:** each tool, and whether it reads, changes or sends.

## 2. Draw the request

Sketch one request from the user to the answer: the user, your app, the system prompt, retrieval (vector database), tools, the model endpoint, your logs. Mark every place where text from outside your control enters: the user's message, documents, web pages, emails, tool results.

## 3. Walk the questions

1. **Who can call the model with our key or identity, and what if the key leaks?** Vault, service identity, own project or workspace, rotation, secret scanning. Covered? \_\_\_ Owner \_\_\_
2. **What does the provider keep, where, for how long?** Retention setting and region setting, recorded in the inventory. Covered? \_\_\_ Owner \_\_\_
3. **What happens if a user tells the app to ignore its instructions?** Guardrail service on input; the system prompt is not the control. Covered? \_\_\_ Owner \_\_\_
4. **What happens if a document or tool result contains instructions?** Document check on; content marked as data; least privilege; approval. Covered? \_\_\_ Owner \_\_\_
5. **Where does the answer go, and what can it do there?** Encoding, own-domain links and images, schema validation, parameterised queries. Covered? \_\_\_ Owner \_\_\_
6. **Can one user's question return another user's data?** Permission filter in the vector query; partitioned indexes. Covered? \_\_\_ Owner \_\_\_
7. **Which tool calls change data or send it out, and who approves them?** Allowlist, the user's own token, approval with a preview. Covered? \_\_\_ Owner \_\_\_
8. **Does any session combine untrusted content, private data and a way to send data out?** A person in the loop, or remove one of the three. Covered? \_\_\_ Owner \_\_\_
9. **What can the app promise, and who answers for it?** Answers grounded in source text; commitments sent to a person or a fixed page. Covered? \_\_\_ Owner \_\_\_
10. **How much can one user, or an attacker, make us spend?** Per-request, per-user, per-app and account limits; alerts. Covered? \_\_\_ Owner \_\_\_
11. **What do the logs contain, and who can read them?** Central store, access control, retention, content kept only as decided. Covered? \_\_\_ Owner \_\_\_
12. **How do we switch it off, and how do we know something is wrong?** Tested kill switch; alerts on spend, users and guardrail hits. Covered? \_\_\_ Owner \_\_\_
13. **What ordinary web flaws could sit around the AI?** No default or test accounts; authorisation on every record; standard application security testing. Covered? \_\_\_ Owner \_\_\_

## 4. Decide

- **Conditions before launch:** \_\_\_
- **Accepted risks, with owner and review date:** \_\_\_
- **Tests to add to the evaluation set:** \_\_\_

Attach this page to the launch review and update it when the app gains a tool, a data source or a new kind of user.
