# Open-weight models: runtime and server settings

Companion to chapter 14 of *Secure AI at Work*, which prints the settings that matter most and explains the thinking. Checked against the vendors' documentation on 28 November 2026; check again before you change a production tenant.

**Layer** says where a control is enforced. *Product setting*: an admin sets it in the console. *Harness*: a rule the agent itself applies, only as strong as the setting that delivers it. *Outside the product*: your identity provider, proxy, device management or log store enforces it.

Here the runtime or library is the product, so its own configuration counts as a product setting, and your intake, proxy and gateway sit outside it.

## Loading model files

| Setting or rule | Layer | Recommended | Why |
|---|---|---|---|
| File format | Outside the product | Safetensors, or GGUF from the publisher's own organisation with a matching chat template; no pickle files | Pickle runs code on load ([source](https://huggingface.co/docs/hub/security-pickle)). |
| `trust_remote_code` | Product setting | `False`, unless you have reviewed the repository's code at the pinned revision | It runs the model author's Python on your machine ([source](https://huggingface.co/docs/transformers/en/models)). |
| `revision` | Product setting | The commit hash you admitted | Pinning stops a later commit from changing what you load ([source](https://huggingface.co/docs/transformers/en/models)). |
| A failed or broken scan | Outside the product | Block the model | A scan that errors out hasn't cleared the file ([source](https://jfrog.com/blog/unveiling-3-zero-day-vulnerabilities-in-picklescan/)). |

## A local runtime, with Ollama as the example

| Setting | Layer | Recommended | Why |
|---|---|---|---|
| `OLLAMA_HOST` | Product setting | Leave at `127.0.0.1:11434` | Anything wider exposes a model with no authentication ([source](https://www.wiz.io/blog/probllama-ollama-vulnerability-cve-2024-37032)). |
| `OLLAMA_NO_CLOUD` | Product setting | `1` | Turns off Ollama's cloud models, so prompts stay on the laptop ([source](https://docs.ollama.com/faq)). |
| `HTTPS_PROXY` | Outside the product | Your proxy, allowing only your mirror, or blocking Ollama's public registry when IT pre-stages models | Ollama pulls models from the internet ([source](https://docs.ollama.com/faq)), and the proxy keeps pulls to admitted files. |
| Runtime version | Outside the product | Managed by your software deployment tool | Runtimes have had remote-code flaws ([source](https://www.wiz.io/blog/probllama-ollama-vulnerability-cve-2024-37032)). |

## A self-hosted inference server, with vLLM as the example

| Control | Layer | Recommended | Why |
|---|---|---|---|
| Gateway in front | Outside the product | A reverse proxy or API gateway that allowlists only the endpoints users need | The server's own key leaves some endpoints open ([source](https://docs.vllm.ai/en/latest/usage/security.html)). |
| Authentication | Outside the product | Company sign-in or per-app keys at the gateway; never exposed without them | Cisco advises key- or token-based authentication for every LLM server ([source](https://blogs.cisco.com/security/detecting-exposed-llm-servers-shodan-case-study-on-ollama)). |
| `VLLM_HOST_IP` | Product setting | A specific internal address | Some components otherwise listen on all interfaces ([source](https://docs.vllm.ai/en/latest/usage/security.html)). |
| Node network | Outside the product | An isolated network for the inference nodes | Traffic between nodes is unprotected by default ([source](https://docs.vllm.ai/en/latest/usage/security.html)). |
| Rate limits and logs | Outside the product | At the gateway, logs to your central store (chapter 8 of the book) | Cisco also recommends rate limits, throttling and logging ([source](https://blogs.cisco.com/security/detecting-exposed-llm-servers-shodan-case-study-on-ollama)). |
| Patching | Outside the product | Subscribe to the security advisories of each runtime and server you run, and to your scanner's release notes | A 2025 flaw rated 10.0 allowed remote code execution in deployments using one vLLM integration ([source](https://github.com/vllm-project/vllm/security/advisories/GHSA-hj4w-hm2g-p6w5)). |

Owner: ___ · Next review: ___
