---
title: "Configure an AI provider"
description: "Select an AI provider, model, and API key to enable the optional VSM assistant."
semantic_keywords:
  - "configure VSM AI provider model API key"
  - "test apply disable VSM assistant"
  - "VSM AI provider test failure results"
use_cases:
  - configure_ai_provider
  - test_ai_provider
  - enable_vsm_assistant
  - disable_vsm_assistant
tags:
  - vsm
  - private-ai
  - ai-provider
  - assistant
  - api-key
  - llm
categories:
  - VSM
  - Private AI
---

# Configure an AI provider

**Applies to:** Both

**Required role:** Platform administrator at global scope

A platform administrator can open **Settings > AI provider** to select a provider, enter the exact model identifier, and store an API key. Native monitoring and management remain available when chat is disabled or the provider is unavailable.

| Provider | Protocol | Authentication |
| --- | --- | --- |
| Anthropic | Messages | API key |
| OpenAI | Responses (default), Chat Completions | API key |
| Google Gemini | Native streaming GenerateContent | API key |
| xAI Grok | Responses, with storage disabled | API key |
| Amazon Bedrock | Native ConverseStream | Bedrock API key or agent workload IAM |
| Ollama | Chat Completions | None or API key |
| Custom OpenAI-compatible | Chat Completions or Responses | None or API key |

The Ollama preset uses its [documented Chat Completions fields](https://docs.ollama.com/api/openai-compatibility), including `max_tokens` for the probe limit.

Model names are free text. Use a model available to your account that supports streaming and function tools; a successful plain-text chat request alone does not prove compatibility. For Bedrock, enter a model ID or inference-profile identifier and its AWS region. Workload IAM uses the agent's AWS identity; it never falls back to a provider API key. Grant the model's required Bedrock streaming-inference permissions to that identity.

For a local server, supply a base URL reachable **from the agent**, including its API path (for example, `http://llm.example.com:11434/v1`). `localhost` means the agent container, not the administrator's browser. Enable private-network access and, only for an HTTP URL, unencrypted HTTP. DNS answers are validated and pinned for the turn. Metadata, link-local, unspecified and other reserved targets stay blocked; redirects are rejected and HTTPS certificates must validate. URLs cannot contain embedded credentials, query parameters or fragments.

If an endpoint redirects, enter the final API URL shown by the provider or proxy. VSM deliberately does not follow the redirect or forward credentials to its destination.

If the endpoint presents a certificate from a private certificate authority, add that authority under **Settings > Identity & certificates** before testing. The provider must be trusted inside the VSM service containers; trust on the host alone is insufficient.

If provider traffic must leave through an outbound proxy, the proxy must route **AI providers**. On an appliance, set this under **Settings > Outbound proxy** in **Services using the proxy**. On Kubernetes, the Helm release configures the proxy (`global.egressProxy`) and the page shows it as externally managed. A TLS-inspecting proxy also requires its issuing certificate in the outbound trusted certificate authorities.

OpenRouter works through **Custom OpenAI-compatible > Chat Completions**, with `https://openrouter.ai/api/v1`, an OpenRouter key, and a provider-qualified model identifier. See [OpenRouter's quickstart](https://openrouter.ai/docs/quickstart).

## Test, apply, and disable

1. Select the provider, model and authentication settings. Enter a key where required.
2. **Test connection** sends two small synthetic requests through the agent. It checks streaming, a schema-valid tool call, and the tool-result response. Tests may incur provider charges. They send no System inventory or conversation history and execute no VSM tools. The page identifies the stage that passed or failed: connection, tool call, or final answer. It may show a bounded, sanitized excerpt of final assistant content. If the excerpt contains the submitted API key, VSM replaces the key with `[redacted]`. The page never displays raw provider bodies, headers, credentials, or a separate reasoning stream.
3. **Test and apply** repeats the test for the exact candidate, then commits the configuration, encrypted key and audit record together. Failed tests leave the current provider unchanged. The active configuration card identifies the saved revision. A concurrent administrator edit requires reloading before applying.
4. New chat turns use the saved revision immediately. A running turn retains its original provider. Disable the provider and apply to stop new chat turns without contacting an unavailable model. Retry chat after repairing the configuration.

Keys are write-only: keep, replace, or clear the stored key. Clear requires disabling an API-key provider. Changing provider, endpoint, region or authentication mode requires a new key rather than reusing a credential from the previous destination. A key is never returned in API responses, agent-tool output, conversation history, or audit details.

Clearing deletes its encrypted Settings record. Backups retain historical database records according to the installation's backup policy.

Keys are used exactly as entered. Spaces, line breaks, and control characters are rejected; punctuation is allowed because custom providers do not share one universal key alphabet. VSM does not silently trim or rewrite a submitted key.

## Failure results

| Result | Check |
| --- | --- |
| Authentication or access denied | API key, account access, model entitlement, or workload IAM permissions |
| Model or endpoint not found | Exact model identifier, API base path and Bedrock region |
| Rate or quota limit | Provider account quota and rate limits |
| Endpoint blocked | Address and explicit private-network/HTTP options |
| TLS verification failed | Trusted certificate chain in **Identity & certificates** and endpoint hostname |
| Redirect rejected | Replace the draft base URL with the final provider API URL |
| Connection failed or timeout | DNS, agent routing, outbound proxy, firewall and model response time |
| Required tool call missing | Select a model with tool/function-calling support |
| Tool arguments invalid or extra tool call | Model tool-call conformance and selected protocol |
| Stream incomplete | Provider response limits, timeout and selected protocol |
| Final answer mismatch | Review the sanitized final-answer preview; reasoning-only output cannot satisfy the probe |
| Protocol unsupported | Selected API protocol and provider compatibility |
| Agent unavailable | Agent health, envelope keys and shared provider transport key |

## Upgrades

The assistant service always runs, even before you choose a provider. On Kubernetes, supply its envelope signing keys as described in [Install VSM on Kubernetes](../../plan-and-deploy/implementation-guide/kubernetes.md#agent-keys).

After a VSM upgrade, chat can be briefly unavailable while the API and assistant services restart. Wait for both to finish before you retry chat or change provider settings. Native pages stay available.

