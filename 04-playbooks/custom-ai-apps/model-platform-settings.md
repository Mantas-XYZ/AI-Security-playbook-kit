# Model APIs and cloud platforms: all settings

Companion to chapter 16 of *Secure AI at Work*, which prints the settings that matter most and explains the thinking. Checked against the vendors' documentation on 28 November 2026; check again before you change a production tenant.

**Layer** says where a control is enforced. *Product setting*: an admin sets it in the console. *Harness*: a rule the agent itself applies, only as strong as the setting that delivers it. *Outside the product*: your identity provider, proxy, device management or log store enforces it.

## What each platform keeps

| Platform | Kept by default | Setting and recommended value | Who can get zero retention |
|---|---|---|---|
| OpenAI API | Abuse monitoring logs up to 30 days; Responses API state at least 30 days | `store` on the Responses API: `false`, unless the app needs stored state | Organisations OpenAI approves in advance ([source](https://developers.openai.com/api/docs/guides/your-data)). |
| Claude API | Anthropic's documents differ: deleted within 30 days ([source](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data)), or not kept except on models that require 30 days; batches 29 days; files until you delete them or they expire | Zero data retention for apps on regulated data; models that need 30 days in a workspace other than the default | Organisations that agree it with Anthropic; flagged content may still be kept for up to two years ([source](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)). |
| Amazon Bedrock | Each model's own default, in a Region you haven't set | Data retention mode (per Region and per endpoint): `none`; a separate project for a model that requires retention | Any account; models that require retention are blocked unless the account is approved for them ([source](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html)). |
| Microsoft Foundry | Flagged prompts may be kept for human review in the resource's geography | Modified abuse monitoring: apply only if staff review of flagged prompts is unacceptable, and check it per model | Managed customers who apply and are approved; no longer offered for models first made available from 15 January 2027, while existing approvals keep covering earlier ones ([source](https://learn.microsoft.com/en-us/azure/ai-foundry/responsible-ai/openai/data-privacy)). |
| Google Agent Platform | Prompt cache up to 24 hours; Grounding with Google Search keeps queries up to three days, with no off switch | `cacheConfig`: `disableCache` set to `true` for confidential apps; no search grounding on confidential prompts | Customers who take Google's listed steps, for Google's models; an approved project, for OpenAI's ([source](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/data-governance)). |

## Identity, logging and region

| Platform | Setting | Layer | Recommended | Why |
|---|---|---|---|---|
| Amazon Bedrock | Model invocation logging | Product setting | On, to a protected bucket in the app's account; send calls through `bedrock-runtime` | Off by default, and calls through `bedrock-mantle` aren't logged ([source](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html)). |
| Amazon Bedrock | Inference profile | Product setting | Geographic, for data with residency rules | Global can route to any commercial Region ([source](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html)). |
| Microsoft Foundry | `disableLocalAuth` | Product setting | `true`, with Entra managed identities | Entra sign-in replaces keys; allow several hours for the change to take effect ([source](https://learn.microsoft.com/en-us/azure/ai-services/disable-local-auth)). |
| Microsoft Foundry | Deployment type | Product setting | Data Zone Standard or Standard for data with residency rules | Global types may process in any Azure region, and new models reach the geography-bound types last ([source](https://learn.microsoft.com/en-us/azure/ai-foundry/foundry-models/concepts/deployment-types)). |
| Google Agent Platform | Endpoint | Product setting | `eu` or `us` multi-region, or a regional endpoint | The global endpoint can't be pinned, and no endpoint on its own guarantees data residency, so confirm it in Google's terms ([source](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/locations)). |
| Google Agent Platform | Request-response logging | Product setting | On, with a sampling rate you can afford | Off by default; it writes the sample to BigQuery ([source](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/multimodal/request-response-logging)). |
| Claude API | `allowed_inference_geos` (workspace) | Product setting | `us` only if your rules require it | The only inference choices are global and US, and workspace storage is US only ([source](https://platform.claude.com/docs/en/manage-claude/data-residency)). |
| OpenAI API | Data and inference residency (project) | Product setting | Chosen at creation, for eligible organisations | It can't be changed later, and some regions store data without processing it there ([source](https://developers.openai.com/api/docs/guides/data-residency)). |

## Keys and accounts

| Platform | Setting | Layer | Recommended | Why |
|---|---|---|---|---|
| OpenAI API | Project API key permissions | Product setting | `Restricted` to what the app needs, on a service account | A key's permissions default to `All`, and a service account represents the system rather than a person ([source](https://help.openai.com/en/articles/9186755-managing-projects-in-the-api-platform)). |
| Claude API | Credential type and expiry | Product setting | Workload Identity Federation, or service-account keys with an organisation maximum expiry | Federation exchanges your cloud or pipeline identity token for a short-lived access token with no static key, and legacy workspace keys outlive their creator ([source](https://platform.claude.com/docs/en/manage-claude/authentication)). |
| Amazon Bedrock, Google Agent Platform | Access | Product setting | IAM roles for the app's workload identity | Access follows your cloud's identity and audit trail ([source 1](https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html), [source 2](https://docs.cloud.google.com/vertex-ai/docs/general/access-control)). |

## Guardrails

| Platform | Setting | Layer | Recommended | Why |
|---|---|---|---|---|
| Amazon Bedrock | Guardrails content filters, prompt attack category | Product setting | On, for every app that takes user input | It is the injection check; the other filters cover harmful content, topics and sensitive data ([source](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html)). |
| Microsoft Foundry | Prompt Shields document attack detection | Product setting | On, with retrieved and tool text sent in the `documents` field | Only the user prompt check is on by default, and the document check scans only that field ([source](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/concepts/content-filter-prompt-shields)). |
| Google Agent Platform | Model Armor prompt injection and jailbreak screening | Product setting | On, for prompts and responses | It screens both directions, also for sensitive data and malicious links ([source](https://docs.cloud.google.com/model-armor/overview)). |
| OpenAI API, Claude API | A standalone guardrail called from your back end | Outside the product | Injection category on; input and output screened; budget for the cost of each call | The direct APIs have no platform guardrail in front of the app. |

Owner: ___ · Next review: ___
