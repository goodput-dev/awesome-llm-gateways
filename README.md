# Awesome LLM Gateways

A curated list of open source LLM gateways, proxies and routers, the inference-aware load balancers behind them, and the benchmarks and papers used to judge them.

An application that calls a large language model usually talks to one provider's API. As soon as it uses more than one model, or more than one team shares the same keys, a layer appears between the application and the providers. An **LLM gateway** (or proxy) is that layer: it gives every caller one API, usually OpenAI-compatible, and handles provider keys, retries, fallbacks, rate limits, budgets, logging and access control in one place. An **LLM router** goes one step further and decides *which* model should answer each request, for example sending easy prompts to a small, cheap model and hard ones to a large model. Inside a self-hosted cluster, **inference-aware routers** pick the replica that already holds the right prompt in its cache or has the shortest queue. This list collects open projects in all three layers, plus the benchmarks and papers used to compare routing strategies.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" or "(maintained by the list authors' affiliates)" are disclosed in [Disclosure](#disclosure).

## Contents

- [Gateways and proxies](#gateways-and-proxies)
- [Model routers](#model-routers)
- [Inference-aware routing and load balancing](#inference-aware-routing-and-load-balancing)
- [Benchmarks](#benchmarks)
- [Papers](#papers)
- [Related lists](#related-lists)

## Gateways and proxies

- [Agent Router](https://github.com/theagentrouter/agent-router) - Gateway built on Envoy Gateway that gives applications unified, policy-controlled access to generative AI services.
- [ai-panel](https://github.com/ai-dashboad/ai-panel) - Self-hosted gateway written in Go that exposes OpenAI- and Anthropic-compatible APIs over a pool of upstream keys.
- [Apache APISIX](https://github.com/apache/apisix) - Cloud-native API gateway whose AI plugins proxy, rate-limit and load-balance requests to LLM providers.
- [Bifrost](https://github.com/maximhq/bifrost) - Gateway written in Go that exposes many LLM providers behind one OpenAI-compatible API, with fallbacks, load balancing and budgets.
- [fast-litellm](https://github.com/neul-labs/fast-litellm) - Rust extension for LiteLLM that speeds up connection pooling, rate limiting and token counting (maintained by the list authors' affiliates).
- [Helicone AI Gateway](https://github.com/Helicone/ai-gateway) - Rust gateway that routes requests to many LLM providers with load balancing, caching and rate limits, in one container.
- [Higress](https://github.com/higress-group/higress) - Cloud-native API gateway built on Envoy and Istio, with plugins for proxying and governing LLM and MCP traffic.
- [Kaeso](https://github.com/logicplanes/kaeso) - Self-hosted MIT Rust AI gateway where apps keep an OpenAI, Anthropic, Gemini, or ElevenLabs SDK and change the base URL and key.
- [kgateway](https://github.com/kgateway-dev/kgateway) - Kubernetes-native gateway built on Envoy, with AI gateway features for routing and securing LLM traffic.
- [Kong](https://github.com/Kong/kong) - API gateway whose AI plugins proxy requests to several LLM providers and add prompt guards, rate limits and analytics.
- [LiteLLM](https://github.com/BerriAI/litellm) - Python SDK and proxy server that calls over a hundred LLM APIs in the OpenAI format, with keys, budgets, fallbacks and logging.
- [New API](https://github.com/QuantumNous/new-api) - Self-hosted gateway that aggregates LLM providers behind OpenAI-, Claude- and Gemini-compatible APIs, with key and quota management.
- [Plano](https://github.com/katanemo/plano) - Proxy and data plane for agents, built on Envoy, that handles routing, guardrails and observability of LLM traffic (formerly archgw).
- [Portkey Gateway](https://github.com/Portkey-AI/gateway) - Lightweight gateway that routes requests to many LLMs through one API, with retries, fallbacks, load balancing and guardrails.
- [SolanaLM](https://github.com/cryptuon/solanalm) - Experimental OpenAI-compatible gateway that routes inference requests to independent model nodes, with per-request payments on Solana that are simulated by default (maintained by the list authors' affiliates).
- [ultrallm](https://github.com/goodput-dev/ultrallm) - OpenAI-compatible LLM gateway in a single Rust binary that loads LiteLLM proxy configs, with virtual keys, rate limits and budgets (maintained by the list authors).

## Model routers

- [LLMRouter](https://github.com/ulab-uiuc/LLMRouter) - Research library that implements and compares many LLM routing methods behind one interface.
- [NVIDIA LLM Router blueprint](https://github.com/NVIDIA-AI-Blueprints/llm-router) - Reference blueprint that classifies each prompt and routes it to the model best suited to the task.
- [route-switch](https://github.com/goodput-dev/route-switch) - OpenAI-compatible router written in Go, with MIPROv2 prompt optimisation, a prompt registry and per-route analytics (maintained by the list authors).
- [Semantic Router](https://github.com/aurelio-labs/semantic-router) - Python library that routes requests by the semantic similarity of their embeddings to example utterances.
- [vLLM Semantic Router](https://github.com/vllm-project/semantic-router) - Router that classifies requests by intent and complexity and sends them to the most suitable model, with security filters.

## Inference-aware routing and load balancing

- [AIBrix](https://github.com/vllm-project/aibrix) - Kubernetes control plane for vLLM deployments, with an LLM-aware gateway, prefix-cache-aware routing and autoscaling.
- [Dynamo](https://github.com/ai-dynamo/dynamo) - Distributed inference framework with a KV-cache-aware router that sends requests to the worker that already holds their prefix.
- [Gateway API Inference Extension](https://github.com/kubernetes-sigs/gateway-api-inference-extension) - Kubernetes Gateway API extension that adds model-aware routing and endpoint selection for self-hosted LLM servers.
- [llm-d](https://github.com/llm-d/llm-d) - Kubernetes-native distributed inference stack built on vLLM, with cache-aware scheduling and disaggregated serving.
- [llm-d Router](https://github.com/llm-d/llm-d-router) - Entry point for llm-d that scores replicas by cache hits, load and queue length and routes each request accordingly.
- [vLLM Production Stack](https://github.com/vllm-project/production-stack) - Reference stack for running vLLM on Kubernetes, including a router with session and prefix-aware routing.

## Benchmarks

- [RouterArena](https://github.com/RouteWorks/RouterArena) - Open framework, datasets and leaderboard for evaluating LLM routers on accuracy and cost.

## Papers

- [FrugalGPT](https://arxiv.org/abs/2305.05176) - Paper on cutting LLM cost with prompt adaptation, model approximation and a cascade that stops at the first good-enough answer.
- [Hybrid LLM](https://arxiv.org/abs/2404.14618) - Paper on routing each query to a small or a large model based on predicted difficulty and a tunable quality target.
- [RouteLLM](https://arxiv.org/abs/2406.18665) - Paper on learning routers from preference data to choose between a strong and a weak model.
- [RouterBench](https://arxiv.org/abs/2403.12031) - Paper and dataset for evaluating multi-LLM routing systems on quality and cost.

## Related lists

- [Awesome LLM Routing](https://github.com/dstripelis/Awesome-LLM-Routing) - Papers, resources and projects on LLM and model routing.
- [Awesome LLM Routing and Cascading](https://github.com/ymoslem/awesome-llm-routing-cascading) - Companion list to a survey on dynamic model routing and cascading.
- [Awesome LLMOps](https://github.com/tensorchord/Awesome-LLMOps) - Broad list of tools for building and running LLM applications.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by goodput-dev, which also maintains this list. Entries marked "(maintained by the list authors' affiliates)" are maintained by organisations run by the same people. All of them are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
