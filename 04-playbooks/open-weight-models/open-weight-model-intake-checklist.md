# Open-weight model intake checklist

> From *Secure AI at Work*, Chapter 13. The checks every open-weight model passes before it enters your internal model mirror, with owner and a done check. Re-run them for every new version, every derivative (quantised, fine-tuned, merged or adapter) and every licence change. Checked against publishers' documentation on 28 November 2026.

1. **Use case and owner** · requester

   - What the model is for, which data it will see, who owns it.
   - Why a commercial service does not fit: data that may not go to a vendor, cost at volume, offline use or fine-tuning.
   - **Done when** the request names one business owner and the reason.

2. **Licence** · legal

   - Licence type: permissive (for example Apache 2.0) or a custom licence.
   - Use policy attached, user caps, naming and notice duties, and what you must pass on to anyone you distribute to.
   - Whether the publisher reserves a right to restrict use.
   - **Done when** legal has signed off for this model family and version, and the answer is in the intake record.

3. **Provenance** · security lead

   - Taken from the publisher's own organisation account on the hub.
   - Revision (commit hash) recorded; signature verified where the publisher signs releases, otherwise file hashes recorded.
   - The model card's `base_model` checked: is this a fine-tune, adapter, quantised copy or merge, and of what?
   - **Done when** the revision is pinned and the hashes are recorded.

4. **Format and scan** · IT

   - Safetensors, or GGUF with its chat template reviewed for unexpected conditional logic or hidden instructions.
   - No pickle files (`.bin`, `.pt`, `.pkl`) admitted.
   - `trust_remote_code` off, unless the repository's code has been reviewed at the pinned revision.
   - Scanned with a current scanner; a scan that fails or errors for any reason counts as a rejection.
   - **Done when** the scan passed with no errors.

5. **Evaluation** · requester and security lead

   - The exact file you will run (including its quantisation) tested on the real task.
   - Prompt-injection and harmful-output tests; a guardrail model planned if the model will answer people directly.
   - **Done when** the results are attached to the request.

6. **Mirror and inventory** · IT

   - Files copied into the internal mirror; runtimes pull from the mirror only.
   - Entry in the AI inventory: licence, revision, hashes, owner, where it runs, re-check date.
   - **Done when** a runtime can pull the model from the mirror and from nowhere else.

## Where it may run

- **Laptop:** admitted models only, runtime listening on localhost, cloud features off, pulls through the company proxy.
- **Your own servers:** behind a gateway with authentication, rate limits and logs; inference nodes on an isolated network; security advisories tracked.
- **Inference provider:** the provider passed your AI vendor gates (retention, training, region, logging); your own guardrails and logs in front.

## If a check fails

Offer a route back: the publisher's own safetensors version, a different model family, or a trial in an isolated environment with no company data.
