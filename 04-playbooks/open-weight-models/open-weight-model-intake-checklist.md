# Open-weight model intake checklist

> From *Secure AI at Work*, Chapter 13. The checks every open-weight model passes before it enters your internal model mirror, with owner and a done check. Re-run them for every new version, every derivative (quantised, fine-tuned, merged or adapter) and every licence change. Checked against publishers' documentation on 28 November 2026.

1. **Use case and owner** · requester

   - What the model is for, which data it will see, who owns it.
   - Why a commercial service does not fit: data that may not go to a vendor, cost at volume, offline use or fine-tuning.
   - **Done when** the request names one business owner and the reason.

2. **Licence** · legal

   - Licence type: on your pre-approved list (for example Apache 2.0), or a custom licence.
   - A listed permissive licence needs no legal review of its own: check that the licence file matches the listed text.
   - Custom licences (for example Llama, or the Gemma terms for Gemma 1 to 3) go to legal or outside counsel once per family and version.
   - Use policy attached, user caps, regional restrictions, naming and notice duties, and what you must pass on to anyone you distribute to.
   - Whether the publisher reserves a right to restrict use.
   - Any restriction your customers or regulators place on models from this maker.
   - **Done when** the licence is on the pre-approved list, or legal or outside counsel has signed off for this family and version, and the answer is in the intake record.

3. **Provenance** · IT, approved by the security lead

   - Taken from the publisher's own organisation account on the hub.
   - Revision (commit hash) recorded; signature verified where the publisher signs releases, otherwise file hashes recorded.
   - The model card's `base_model` checked: is this a fine-tune, adapter, quantised copy or merge, and of what?
   - **Done when** the revision is pinned, the hashes are recorded and the security lead has approved.

4. **Format and scan** · IT

   - Safetensors from the publisher's own repository: the scan confirms that no other file type came along.
   - GGUF only from the publisher's own organisation, with a chat template that matches the one in the publisher's original model repository; if it differs, or there is no publisher GGUF, use the safetensors version.
   - No pickle files (`.bin`, `.pt`, `.pkl`) admitted, whatever the scan says. If a model exists only as pickle, convert it to safetensors in an isolated environment with no company data or credentials, and admit the converted file as a new model with its own hashes.
   - `trust_remote_code` off, unless the repository's code has been reviewed at the pinned revision.
   - Scanned in an isolated environment with a current model scanner or a scanning repository proxy; a scan that fails or errors for any reason counts as a rejection.
   - **Done when** the scanner passed with no errors.

5. **Evaluation** · requester, with business owner sign-off

   - Acceptance criteria written by the requester before any test: for example the accuracy the task needs on a set number of real samples, and zero failures on your prompt-injection test set.
   - The exact file you will run (including its quantisation) tested against them; a guardrail model planned if the model will answer people directly.
   - **Done when** every criterion passes and the business owner has signed off; any failure sends the request back.

6. **Mirror and inventory** · IT

   - Files copied into the internal mirror, or pre-staged on laptops by the software deployment tool; runtimes pull from nowhere else.
   - Entry in the AI inventory: licence, revision, hashes, owner, where it runs, re-check date.
   - **Done when** a runtime can get the model from the mirror or the pre-staged copy and from nowhere else.

## Where it may run

- **Inference provider (the default for a small team):** a provider you already contract with, that passed your AI vendor gates (retention, training, region, logging); your own guardrails and logs in front.
- **Your own servers (when data rules forbid any provider):** behind a gateway with authentication, rate limits and logs; inference nodes on an isolated network; security advisories tracked.
- **Laptop (individuals, on data they can already see):** admitted models only, runtime listening on localhost, cloud features off; pulls through the company proxy to the mirror, or models pre-staged by IT with the public registry blocked.

## If a check fails

Offer a route back: the publisher's own safetensors version, a safetensors copy converted in isolation, a different model family, or a trial in an isolated environment with no company data.
