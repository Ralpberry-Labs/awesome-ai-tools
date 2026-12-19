# Awesome AI Tools for Developers: A Curated List by Category

A curated, regularly reviewed list of **AI tools for developers**: AI coding assistants and terminal agents, LLM APIs and inference providers, **local LLM runners**, agent frameworks, **MCP servers**, RAG and vector databases, document parsing, evaluation and observability, guardrails, fine-tuning, speech, image and video generation, browser automation, self-hosted chat UIs, workflow builders and learning resources.

Every entry links to an official site or repository and has a one-line, plain description. Open-source entries list their license as declared in the repository at review time. Each section starts with **best picks** and why.

> Last reviewed: December 2026. Archived or abandoned projects are removed or marked. Pricing is not listed because it changes constantly; check each site. Inclusion is not endorsement, and this list is independent of every project in it.

---

## Contents

- [How entries are chosen](#how-entries-are-chosen)
- [AI coding assistants (IDE)](#ai-coding-assistants-ide)
- [Terminal coding agents](#terminal-coding-agents)
- [Autonomous and cloud coding agents](#autonomous-and-cloud-coding-agents)
- [AI code review](#ai-code-review)
- [AI app builders](#ai-app-builders)
- [LLM APIs and model providers](#llm-apis-and-model-providers)
- [Inference platforms and gateways](#inference-platforms-and-gateways)
- [Local LLM runners and inference engines](#local-llm-runners-and-inference-engines)
- [Agent frameworks and SDKs](#agent-frameworks-and-sdks)
- [Structured output and prompting libraries](#structured-output-and-prompting-libraries)
- [Model Context Protocol (MCP)](#model-context-protocol-mcp)
- [Vector databases and search](#vector-databases-and-search)
- [RAG engines and memory](#rag-engines-and-memory)
- [Document parsing and web data](#document-parsing-and-web-data)
- [Evaluation, testing and observability](#evaluation-testing-and-observability)
- [Guardrails, safety and red teaming](#guardrails-safety-and-red-teaming)
- [Training and fine-tuning](#training-and-fine-tuning)
- [Code sandboxes and compute](#code-sandboxes-and-compute)
- [Speech and voice](#speech-and-voice)
- [Image and video generation](#image-and-video-generation)
- [Browser automation and agents](#browser-automation-and-agents)
- [Self-hosted chat interfaces](#self-hosted-chat-interfaces)
- [Workflow automation and low-code builders](#workflow-automation-and-low-code-builders)
- [Notebooks and data tools](#notebooks-and-data-tools)
- [Command-line utilities](#command-line-utilities)
- [SDKs, data and labeling](#sdks-data-and-labeling)
- [Leaderboards and benchmarks](#leaderboards-and-benchmarks)
- [Learning resources](#learning-resources)
- [Recently archived or discontinued](#recently-archived-or-discontinued)
- [Starter stacks](#starter-stacks)
- [FAQ](#faq)
- [Where to go next](#where-to-go-next)
- [Contributing](#contributing)
- [License](#license)
- [More free resources](#more-free-resources)

---

## How entries are chosen

An entry gets in if it is:

1. **Useful to developers** building or shipping software with AI.
2. **Real and reachable:** official site or repository, link checked at review time.
3. **Active:** for open source, recent commits and not archived; for products, publicly available.
4. **Described neutrally:** what it does, not marketing claims.

Legend: license in parentheses for open-source projects, for example (MIT). "Custom" means a non-standard license; read it before commercial use. Products without a license note are commercial services, many with free tiers.

---

## AI coding assistants (IDE)

**Best picks:** GitHub Copilot if your team lives on GitHub and wants the broadest editor support; Cursor if you want an AI-first editor; Continue or Cline if you need open source and your own model keys.

- [GitHub Copilot](https://github.com/features/copilot) - AI pair programmer in VS Code, JetBrains, Visual Studio, Xcode and more, with chat, agent mode and a cloud coding agent.
- [Cursor](https://cursor.com) - AI-first code editor (a VS Code fork) with agent mode, multi-file edits and its own CLI.
- [Windsurf](https://windsurf.com) - AI-native editor with an agentic assistant.
- [Zed](https://zed.dev) - Fast collaborative editor written in Rust with built-in AI features and external agent support ([repo](https://github.com/zed-industries/zed), GPL-3.0 and Apache-2.0 components).
- [JetBrains AI](https://www.jetbrains.com/ai/) - AI Assistant and the Junie coding agent inside JetBrains IDEs.
- [Tabnine](https://www.tabnine.com) - Code assistant with private deployment options for enterprises.
- [Continue](https://github.com/continuedev/continue) - Open-source coding agent for VS Code and JetBrains plus a CLI, configurable with any model (Apache-2.0).
- [Cline](https://github.com/cline/cline) - Open-source autonomous coding agent for VS Code, also as SDK and CLI, with explicit approvals (Apache-2.0).
- [Kilo Code](https://github.com/Kilo-Org/kilocode) - Open-source agentic engineering platform with IDE extensions and CLI (MIT).
- [Tabby](https://github.com/TabbyML/tabby) - Self-hosted coding assistant server you run on your own GPU (open core: `ee/` directory under a separate license).

## Terminal coding agents

**Best picks:** Claude Code for depth of features; Codex CLI for open source with strong sandboxing; OpenCode for any-model flexibility. A detailed comparison lives in our terminal agents guide.

- [Claude Code](https://code.claude.com/docs/en/overview) - Anthropic's agentic coding tool for terminal, IDE, desktop and web, with hooks, subagents, skills and MCP.
- [Codex CLI](https://github.com/openai/codex) - OpenAI's open-source terminal agent with OS-level sandbox modes and `codex exec` for CI (Apache-2.0).
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) - Google's open-source terminal agent, now focused on Gemini Code Assist enterprise users and paid API keys (Apache-2.0).
- [Antigravity CLI](https://antigravity.google/product/antigravity-cli) - Google's multi-agent coding terminal for free and Google AI plan users.
- [OpenCode](https://github.com/anomalyco/opencode) - Open-source, provider-agnostic coding agent with a terminal UI (MIT).
- [Aider](https://github.com/Aider-AI/aider) - Git-native AI pair programming in the terminal; every change becomes a commit (Apache-2.0).
- [GitHub Copilot CLI](https://github.com/github/copilot-cli) - Copilot's coding agent in your terminal, included with Copilot plans.
- [Qwen Code](https://github.com/QwenLM/qwen-code) - Open-source terminal agent optimized for Qwen coder models (Apache-2.0).
- [Goose](https://github.com/aaif-goose/goose) - Extensible open-source agent for coding and automation, part of the Linux Foundation's Agentic AI Foundation (Apache-2.0).
- [Crush](https://github.com/charmbracelet/crush) - Charm's glamorous terminal coding agent for many providers (FSL-1.1-MIT, source-available).
- [Amp](https://ampcode.com) - Agentic coding tool with CLI and editor extensions.

## Autonomous and cloud coding agents

**Best picks:** your existing vendor's cloud agent (Copilot coding agent, Codex cloud, Claude Code on the web) for the least setup; OpenHands for an open-source, self-hostable option.

- [Codex cloud](https://chatgpt.com/codex) - OpenAI's cloud agent that works on repositories in isolated containers and proposes pull requests.
- [Jules](https://jules.google) - Google's asynchronous coding agent that works on GitHub repositories.
- [Devin](https://devin.ai) - Autonomous software engineering agent by Cognition.
- [OpenHands](https://github.com/OpenHands/OpenHands) - Open platform for AI software development agents with CLI, GUI, cloud and SDK (MIT).
- [SWE-agent](https://github.com/SWE-agent/SWE-agent) - Research agent that resolves GitHub issues, from the SWE-bench authors (MIT).

## AI code review

**Best picks:** start with the review features of the agent you already use (`codex review`, Copilot code review, Claude Code GitHub integration); add a dedicated reviewer if you want organization-wide rules and dashboards.

- [CodeRabbit](https://www.coderabbit.ai) - AI pull request reviews for GitHub, GitLab and other platforms.
- [Graphite](https://graphite.dev) - Stacked pull requests with AI review.
- [Greptile](https://www.greptile.com) - AI code review with codebase-wide context.
- [Qodo](https://www.qodo.ai) - Code review and test generation tools.
- [Sourcegraph](https://sourcegraph.com) - Code search and intelligence across large codebases, with AI features.

## AI app builders

**Best picks:** v0 for React/Next.js UI, Bolt.new or Lovable for full-stack prototypes, Replit for build-and-host in one place.

- [v0](https://v0.app) - Generates React and Next.js UI and apps from prompts, by Vercel.
- [Bolt.new](https://bolt.new) - Prompt-to-full-stack app builder that runs in the browser.
- [Lovable](https://lovable.dev) - Builds web apps from conversation, with database and auth integrations.
- [Replit](https://replit.com) - Online IDE with an AI agent that builds, runs and deploys apps.
- [Firebase Studio](https://firebase.studio) - Google's browser-based workspace for building full-stack AI apps.

## LLM APIs and model providers

**Best picks:** pick at least two providers so you can fall back during outages and compare quality; start with the vendor whose models score best on your own evaluation set.

- [OpenAI Platform](https://platform.openai.com) - GPT models, Responses API, embeddings, speech, images and tools.
- [Anthropic Console](https://console.anthropic.com) - Claude models via the Claude API, with tool use, prompt caching and batch processing.
- [Google AI Studio](https://aistudio.google.com) - Gemini API keys and a playground for Gemini models.
- [Mistral AI](https://console.mistral.ai) - Mistral's open-weight and commercial models via API.
- [Cohere](https://cohere.com) - Language models plus strong embedding and rerank APIs for retrieval.
- [xAI API](https://x.ai/api) - Grok models via API.
- [DeepSeek Platform](https://platform.deepseek.com) - DeepSeek models via an OpenAI-compatible API.
- [Amazon Bedrock](https://aws.amazon.com/bedrock/) - Many foundation models behind one AWS API with AWS security controls.
- [Azure AI Foundry](https://ai.azure.com) - Microsoft's platform for OpenAI and other models on Azure.
- [Vertex AI](https://cloud.google.com/vertex-ai) - Google Cloud's platform for Gemini and partner models.

## Inference platforms and gateways

**Best picks:** OpenRouter to try many models with one key; LiteLLM (self-hosted) or a managed gateway to add routing, fallbacks, budgets and logging in production.

- [OpenRouter](https://openrouter.ai) - One API and key for hundreds of models across providers.
- [Groq](https://groq.com) - Very fast inference for open models on custom hardware.
- [Cerebras](https://www.cerebras.ai) - High-speed inference on wafer-scale hardware.
- [Together AI](https://www.together.ai) - Hosted inference and fine-tuning for open models.
- [Fireworks AI](https://fireworks.ai) - Fast inference and fine-tuning for open models.
- [Hugging Face Inference Providers](https://huggingface.co/docs/inference-providers/index) - Access many providers through Hugging Face's API and client libraries.
- [Replicate](https://replicate.com) - Run open models (image, video, audio, language) through a simple API.
- [fal](https://fal.ai) - Fast generative media inference (image, video, audio).
- [LiteLLM](https://github.com/BerriAI/litellm) - Python SDK and proxy server that calls 100+ LLM APIs in OpenAI format with budgets and fallbacks (custom: MIT core plus enterprise directory).
- [Portkey Gateway](https://github.com/Portkey-AI/gateway) - Open-source AI gateway with routing, retries and guardrails (MIT).
- [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/) - Caching, rate limiting and analytics in front of AI providers.
- [Vercel AI Gateway](https://vercel.com/ai-gateway) - One endpoint for many model providers with usage tracking.
- [Helicone](https://github.com/Helicone/helicone) - Open-source LLM observability platform and gateway (Apache-2.0).
- [ai-panel](https://github.com/ai-dashboad/ai-panel) - MIT-licensed, self-hosted AI API gateway and token relay in Go (Kratos) with a React console, with OpenAI and Anthropic compatibility, upstream key-pool failover, rate limits and prepaid usage billing.

## Local LLM runners and inference engines

**Best picks:** Ollama for the easiest local start; llama.cpp for maximum portability and control; vLLM or SGLang for serving many users on GPUs; MLX on Apple silicon.

- [Ollama](https://github.com/ollama/ollama) - Pull and run open models locally with one command and an HTTP API (MIT).
- [llama.cpp](https://github.com/ggml-org/llama.cpp) - C/C++ LLM inference for CPUs and GPUs, the engine behind many local tools (MIT).
- [LM Studio](https://lmstudio.ai) - Desktop app to discover, download and run local models with an OpenAI-compatible server.
- [vLLM](https://github.com/vllm-project/vllm) - High-throughput, memory-efficient LLM serving engine (Apache-2.0).
- [SGLang](https://github.com/sgl-project/sglang) - Fast serving framework for LLMs and vision-language models (Apache-2.0).
- [MLX](https://github.com/ml-explore/mlx) and [MLX LM](https://github.com/ml-explore/mlx-lm) - Apple's array framework and LLM tools for Apple silicon (MIT).
- [LocalAI](https://github.com/mudler/LocalAI) - Self-hosted, OpenAI-compatible API for local models of many types (MIT).
- [Jan](https://github.com/janhq/jan) - Desktop app for running models locally (see repo for license).
- [KoboldCpp](https://github.com/LostRuins/koboldcpp) - Single-file local runner built on llama.cpp with a web UI (AGPL-3.0).
- [Text Generation Web UI](https://github.com/oobabooga/textgen) - Web UI supporting many local model backends (AGPL-3.0).
- [ExLlamaV3](https://github.com/turboderp-org/exllamav3) - Fast quantized inference for consumer NVIDIA GPUs (MIT).
- [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) - NVIDIA's library for optimized LLM inference on NVIDIA GPUs (see repo for license).

## Agent frameworks and SDKs

**Best picks:** your model vendor's agent SDK for the simplest path; LangGraph for complex, stateful graphs; Pydantic AI for type-safe Python; Mastra or the Vercel AI SDK for TypeScript.

- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) - Lightweight Python framework for multi-agent workflows with tools, handoffs and tracing (MIT).
- [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python) - Build agents on the same harness that powers Claude Code (MIT).
- [Agent Development Kit (ADK)](https://github.com/google/adk-python) - Google's code-first toolkit for building and deploying agents (Apache-2.0).
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) - Microsoft's framework for agents and multi-agent workflows in Python and .NET, successor to AutoGen and Semantic Kernel agents (MIT).
- [LangGraph](https://github.com/langchain-ai/langgraph) - Build stateful, controllable agent graphs with persistence and human-in-the-loop (MIT).
- [LangChain](https://github.com/langchain-ai/langchain) - Components and integrations for LLM applications and agents (MIT).
- [LlamaIndex](https://github.com/run-llama/llama_index) - Framework for agents and retrieval over your data (MIT).
- [Haystack](https://github.com/deepset-ai/haystack) - Pipeline framework for RAG and agents (Apache-2.0).
- [Pydantic AI](https://github.com/pydantic/pydantic-ai) - Type-safe agent framework from the Pydantic team (MIT).
- [smolagents](https://github.com/huggingface/smolagents) - Minimal agents that think in code, from Hugging Face (Apache-2.0).
- [CrewAI](https://github.com/crewAIInc/crewAI) - Role-based multi-agent orchestration in Python (MIT).
- [AG2](https://github.com/ag2ai/ag2) - Community-driven multi-agent framework continuing the AutoGen lineage (Apache-2.0).
- [Semantic Kernel](https://github.com/microsoft/semantic-kernel) - Microsoft's SDK for integrating LLMs into C#, Python and Java apps (MIT).
- [Mastra](https://github.com/mastra-ai/mastra) - TypeScript framework for agents, workflows and RAG (open core: `ee/` directories under a separate license).
- [Vercel AI SDK](https://github.com/vercel/ai) - TypeScript toolkit for AI apps and agents across providers (Apache-2.0).
- [DSPy](https://github.com/stanfordnlp/dspy) - Program, rather than prompt, language models; optimizes prompts and weights (MIT).
- [Letta](https://github.com/letta-ai/letta) - Platform for stateful agents with long-term memory (Apache-2.0).

## Structured output and prompting libraries

**Best picks:** native structured output from your provider when available; Instructor for Python validation with retries; BAML for typed prompts across languages.

- [Instructor](https://github.com/567-labs/instructor) - Structured outputs from LLMs validated with Pydantic, with retries (MIT).
- [Outlines](https://github.com/dottxt-ai/outlines) - Constrained generation so outputs always match a schema or grammar (Apache-2.0).
- [Guidance](https://github.com/guidance-ai/guidance) - Interleave generation, control flow and constraints in one program (MIT).
- [BAML](https://github.com/BoundaryML/baml) - A typed language for defining LLM functions with generated clients (Apache-2.0).
- [tiktoken](https://github.com/openai/tiktoken) - Fast BPE tokenizer for OpenAI models; count tokens before you send (MIT).
- [Tokenizers](https://github.com/huggingface/tokenizers) - Fast tokenizers used across Hugging Face models (Apache-2.0).

## Model Context Protocol (MCP)

**Best picks:** read the spec site once; start with the reference servers and a browser server; use the official registry to discover more.

- [Model Context Protocol](https://modelcontextprotocol.io) - The open protocol for connecting AI applications to tools and data, with spec and guides.
- [MCP Registry](https://registry.modelcontextprotocol.io) - Official registry of publicly available MCP servers ([repo](https://github.com/modelcontextprotocol/registry)).
- [Reference servers](https://github.com/modelcontextprotocol/servers) - Example MCP servers maintained by the MCP project.
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) - Build MCP servers and clients in Python (MIT).
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) - Build MCP servers and clients in TypeScript.
- [GitHub MCP Server](https://github.com/github/github-mcp-server) - Issues, pull requests, code search and Actions as MCP tools (MIT).
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) - Browser automation through accessibility snapshots (Apache-2.0).

## Vector databases and search

**Best picks:** pgvector if you already run Postgres; Qdrant or Weaviate for a dedicated open-source engine with hybrid search; Chroma or LanceDB for prototypes and embedded use.

- [pgvector](https://github.com/pgvector/pgvector) - Vector similarity search inside PostgreSQL (PostgreSQL License).
- [Qdrant](https://github.com/qdrant/qdrant) - Vector database and search engine in Rust with filtering and hybrid search (Apache-2.0).
- [Weaviate](https://github.com/weaviate/weaviate) - Open-source vector database with hybrid search and modules (BSD-3-Clause and Weaviate License, by directory).
- [Milvus](https://github.com/milvus-io/milvus) - Distributed vector database for large scale (Apache-2.0).
- [Chroma](https://github.com/chroma-core/chroma) - Developer-friendly embedding database (Apache-2.0).
- [LanceDB](https://github.com/lancedb/lancedb) - Embedded, serverless vector database on the Lance columnar format (Apache-2.0).
- [FAISS](https://github.com/facebookresearch/faiss) - Library for efficient similarity search and clustering of dense vectors (MIT).
- [Pinecone](https://www.pinecone.io) - Managed vector database service.
- [sentence-transformers](https://github.com/huggingface/sentence-transformers) - Train and use embedding and reranker models in Python (Apache-2.0).
- [FlagEmbedding](https://github.com/FlagOpen/FlagEmbedding) - BGE embedding and reranker models and tools (MIT).

## RAG engines and memory

**Best picks:** Dify or RAGFlow for a ready-made RAG product; LlamaIndex or Haystack for custom pipelines; Mem0 or Letta for agent memory.

- [Dify](https://github.com/langgenius/dify) - Open-source LLM app platform with visual workflows and knowledge bases (custom license based on Apache-2.0).
- [RAGFlow](https://github.com/infiniflow/ragflow) - RAG engine with deep document understanding (Apache-2.0).
- [GraphRAG](https://github.com/microsoft/graphrag) - Knowledge-graph-based retrieval for questions across a corpus (MIT).
- [Mem0](https://github.com/mem0ai/mem0) - Memory layer for AI agents and assistants (Apache-2.0).
- [LlamaParse](https://www.llamaindex.ai/llamaparse) - Hosted document parsing for RAG by LlamaIndex.

## Document parsing and web data

**Best picks:** Docling or Marker for PDFs with tables; MarkItDown for quick multi-format conversion; Crawl4AI or Firecrawl for web pages to Markdown.

- [Docling](https://github.com/docling-project/docling) - Converts PDFs and Office documents to Markdown/JSON with layout and tables (MIT).
- [Marker](https://github.com/datalab-to/marker) - PDF and document to Markdown with tables and equations (Apache-2.0 code; model weights licensed separately).
- [MarkItDown](https://github.com/microsoft/markitdown) - Convert many file formats to Markdown for LLMs (MIT).
- [Unstructured](https://github.com/Unstructured-IO/unstructured) - Partition documents into typed elements for RAG (Apache-2.0).
- [Crawl4AI](https://github.com/unclecode/crawl4ai) - Open-source crawler that outputs LLM-ready Markdown (Apache-2.0).
- [Firecrawl](https://github.com/firecrawl/firecrawl) - Web scraping and crawling API that returns Markdown and structured data (AGPL-3.0; hosted service available).
- [Jina Reader](https://jina.ai/reader/) - Prefix a URL to get LLM-friendly Markdown.
- [Exa](https://exa.ai) - Search API designed for AI applications.
- [Tavily](https://tavily.com) - Search API for agents and RAG.
- [Brave Search API](https://brave.com/search/api/) - Independent web search index via API.

## Evaluation, testing and observability

**Best picks:** promptfoo for prompt and model tests in CI; Langfuse or Phoenix for open-source tracing; Inspect for rigorous evaluations; Ragas or DeepEval for RAG metrics.

- [promptfoo](https://github.com/promptfoo/promptfoo) - Test and red-team prompts, models and agents from the command line or CI (MIT).
- [Langfuse](https://github.com/langfuse/langfuse) - Open-source LLM engineering platform: tracing, evals, prompt management (custom: MIT core plus enterprise directory).
- [Arize Phoenix](https://github.com/Arize-ai/phoenix) - Open-source AI observability and evaluation (Elastic License 2.0; see repo).
- [Opik](https://github.com/comet-ml/opik) - Open-source tracing and evaluation for LLM apps (Apache-2.0).
- [OpenLLMetry](https://github.com/traceloop/openllmetry) - OpenTelemetry-based observability for LLM applications (Apache-2.0).
- [MLflow](https://github.com/mlflow/mlflow) - ML lifecycle platform with LLM tracing and evaluation (Apache-2.0).
- [W&B Weave](https://github.com/wandb/weave) - Track and evaluate LLM applications (Apache-2.0).
- [LangSmith](https://www.langchain.com/langsmith) - Tracing, evaluation and monitoring platform from LangChain.
- [Braintrust](https://www.braintrust.dev) - Evaluation and observability platform for AI products.
- [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) - Framework for LLM evaluations from the UK AI Security Institute (MIT).
- [DeepEval](https://github.com/confident-ai/deepeval) - Unit-test-style evaluation framework for LLM apps (Apache-2.0).
- [Ragas](https://github.com/vibrantlabsai/ragas) - Evaluation metrics and test data generation for RAG and agents (Apache-2.0).
- [OpenAI Evals](https://github.com/openai/evals) - Framework and registry for evaluating models (see repo for license).

## Guardrails, safety and red teaming

**Best picks:** enforce permissions in code first; add NeMo Guardrails or Guardrails AI for policy checks; red-team with garak, PyRIT or promptfoo before launch.

- [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) - Programmable guardrails for conversational systems (see repo for license).
- [Guardrails AI](https://github.com/guardrails-ai/guardrails) - Input and output validators for LLM apps (Apache-2.0).
- [Presidio](https://github.com/data-privacy-stack/presidio) - Detect and anonymize PII in text and images (MIT).
- [garak](https://github.com/NVIDIA/garak) - LLM vulnerability scanner (Apache-2.0).
- [PyRIT](https://github.com/microsoft/PyRIT) - Microsoft's open-source AI red-teaming toolkit (MIT).
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) - Community guidance on the main risks, starting with prompt injection.

## Training and fine-tuning

**Best picks:** Unsloth for fast, memory-efficient fine-tuning on one GPU; TRL + PEFT for full control in the Hugging Face stack; Axolotl or LlamaFactory for config-driven runs.

- [Transformers](https://github.com/huggingface/transformers) - Model definitions and pipelines for thousands of pretrained models (Apache-2.0).
- [TRL](https://github.com/huggingface/trl) - Post-training: SFT, DPO, GRPO and reward modeling (Apache-2.0).
- [PEFT](https://github.com/huggingface/peft) - Parameter-efficient fine-tuning such as LoRA (Apache-2.0).
- [Unsloth](https://github.com/unslothai/unsloth) - Faster, lower-memory fine-tuning and RL for open models (Apache-2.0).
- [Axolotl](https://github.com/axolotl-ai-cloud/axolotl) - Config-driven fine-tuning for many architectures (Apache-2.0).
- [LlamaFactory](https://github.com/hiyouga/LlamaFactory) - Unified fine-tuning of many LLMs and VLMs with a web UI (Apache-2.0).
- [torchtune](https://github.com/meta-pytorch/torchtune) - PyTorch-native post-training library (BSD-3-Clause).
- [DeepSpeed](https://github.com/deepspeedai/DeepSpeed) - Distributed training and inference optimization (Apache-2.0).
- [Accelerate](https://github.com/huggingface/accelerate) - Run PyTorch training on any distributed setup with minimal changes (Apache-2.0).

## Code sandboxes and compute

**Best picks:** E2B for running AI-generated code safely; Modal for serverless GPUs from Python; SkyPilot to run jobs across clouds.

- [E2B](https://github.com/e2b-dev/E2B) - Secure cloud sandboxes for running AI-generated code (Apache-2.0).
- [Modal](https://modal.com) - Serverless compute and GPUs defined in Python ([client](https://github.com/modal-labs/modal-client), Apache-2.0).
- [SkyPilot](https://github.com/skypilot-org/skypilot) - Run AI workloads on any cloud or Kubernetes with one interface (Apache-2.0).
- [Ray](https://github.com/ray-project/ray) - Distributed compute for training, serving and data processing (Apache-2.0).
- [BentoML](https://github.com/bentoml/BentoML) - Package and serve models and AI apps as APIs (Apache-2.0).

## Speech and voice

**Best picks:** faster-whisper for local transcription; a cloud STT API when you need diarization and streaming without setup; Pipecat or LiveKit Agents for real-time voice agents; Kokoro for small, high-quality local TTS.

- [Whisper](https://github.com/openai/whisper) - OpenAI's open speech recognition model and reference code (MIT).
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) - Whisper on CTranslate2, several times faster, with VAD (MIT).
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) - Whisper in C/C++ for CPUs, Apple Metal, CUDA and more (MIT).
- [WhisperX](https://github.com/m-bain/whisperX) - Word-level timestamps and speaker diarization on top of Whisper (BSD-2-Clause).
- [Kokoro](https://github.com/hexgrad/kokoro) - Small open-weight text-to-speech model (Apache-2.0).
- [Piper](https://github.com/OHF-Voice/piper1-gpl) - Fast local neural text-to-speech (GPL-3.0).
- [Pipecat](https://github.com/pipecat-ai/pipecat) - Framework for real-time voice and multimodal agents (BSD-2-Clause).
- [LiveKit Agents](https://github.com/livekit/agents) - Build real-time voice AI agents on LiveKit (Apache-2.0).
- [Deepgram](https://deepgram.com) - Speech-to-text and text-to-speech APIs, batch and streaming.
- [AssemblyAI](https://www.assemblyai.com) - Speech-to-text API with diarization and audio intelligence features.
- [ElevenLabs](https://elevenlabs.io) - Text-to-speech, voice and speech-to-text APIs.

## Image and video generation

**Best picks:** ComfyUI for full control and the newest open models; Diffusers for code-first pipelines; a hosted API (Replicate, fal) for production without GPUs.

- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) - Node-based engine and UI for diffusion image, video and audio workflows (GPL-3.0).
- [Diffusers](https://github.com/huggingface/diffusers) - Pretrained diffusion pipelines in PyTorch (Apache-2.0).
- [InvokeAI](https://github.com/invoke-ai/InvokeAI) - Creative image generation studio with canvas and workflows (Apache-2.0).
- [Stable Diffusion web UI](https://github.com/AUTOMATIC1111/stable-diffusion-webui) - Classic form-based UI for Stable Diffusion models (AGPL-3.0).
- [Black Forest Labs](https://bfl.ai) - Creators of the FLUX image models, with an API.
- [Stability AI](https://stability.ai) - Stable Diffusion family models and API.

## Browser automation and agents

**Best picks:** Playwright for scripted automation; browser-use or Stagehand for AI-driven steps; Browserbase or similar for hosted browsers at scale.

- [browser-use](https://github.com/browser-use/browser-use) - Python library that lets AI agents control a browser (MIT).
- [Stagehand](https://github.com/browserbase/stagehand) - Mix code and natural-language browser actions in TypeScript, Python or Go (MIT).
- [Playwright](https://github.com/microsoft/playwright) - Reliable browser automation for Chromium, Firefox and WebKit (Apache-2.0).
- [Browserbase](https://www.browserbase.com) - Hosted headless browsers for agents and automation.

## Self-hosted chat interfaces

**Best picks:** Open WebUI with Ollama for a private ChatGPT-style app; LibreChat for many hosted providers; AnythingLLM for document workspaces.

- [Open WebUI](https://github.com/open-webui/open-webui) - Feature-rich self-hosted AI chat UI with RAG, web search and multi-user support (custom BSD-3-style license with branding clause).
- [LibreChat](https://github.com/LibreChat-AI/LibreChat) - Multi-provider chat app with agents, MCP and auth options (MIT).
- [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) - Chat with documents, agents, desktop and Docker versions (MIT).
- [LobeHub](https://github.com/lobehub/lobehub) - Modern chat UI with plugins and agents (custom license).

## Workflow automation and low-code builders

**Best picks:** n8n for technical teams that want self-hosting; Dify or Langflow for LLM-centric visual apps; Activepieces as an open-source Zapier-style option.

- [n8n](https://github.com/n8n-io/n8n) - Workflow automation with AI agent nodes, self-hostable (Sustainable Use License, fair-code).
- [Langflow](https://github.com/langflow-ai/langflow) - Visual builder for agents and RAG flows (MIT).
- [Activepieces](https://github.com/activepieces/activepieces) - Open-source automation with AI pieces (MIT community edition plus commercial).
- [Dify](https://github.com/langgenius/dify) - Visual LLM app and workflow platform (custom license based on Apache-2.0).

## Notebooks and data tools

- [Jupyter AI](https://github.com/jupyterlab/jupyter-ai) - Generative AI chat and magics inside JupyterLab (BSD-3-Clause).
- [marimo](https://github.com/marimo-team/marimo) - Reactive Python notebooks stored as plain Python, with AI assistance (Apache-2.0).
- [Datasette](https://github.com/simonw/datasette) - Explore and publish data, with LLM plugins (Apache-2.0).
- [NotebookLM](https://notebooklm.google) - Google's research assistant grounded in your uploaded sources.

## Command-line utilities

- [LLM](https://github.com/simonw/llm) - CLI and Python library for prompting many models, with logging to SQLite and plugins (Apache-2.0).
- [Ollama CLI](https://github.com/ollama/ollama) - `ollama run <model>` for quick local prompts (MIT).
- [Warp](https://www.warp.dev) - Terminal with built-in AI agents.
- [Raycast](https://www.raycast.com) - macOS launcher with AI commands and extensions.

## SDKs, data and labeling

- [OpenAI Python SDK](https://github.com/openai/openai-python) - Official Python client for the OpenAI API (Apache-2.0).
- [Anthropic Python SDK](https://github.com/anthropics/anthropic-sdk-python) - Official Python client for the Claude API (Apache-2.0).
- [Google Gen AI SDK](https://github.com/googleapis/python-genai) - Official Python SDK for Gemini (Apache-2.0).
- [Ollama Python](https://github.com/ollama/ollama-python) - Python client for a local Ollama server (MIT).
- [FastMCP](https://github.com/PrefectHQ/fastmcp) - Pythonic framework for building MCP servers and clients (Apache-2.0).
- [Context7](https://github.com/upstash/context7) - MCP server that feeds current library docs to coding agents (MIT).
- [Agno](https://github.com/agno-agi/agno) - Python framework and runtime for multi-agent systems (Apache-2.0).
- [Hugging Face Datasets](https://github.com/huggingface/datasets) - Load and process datasets for training and evaluation (Apache-2.0).
- [Label Studio](https://github.com/HumanSignal/label-studio) - Open-source data labeling for text, audio, images and LLM outputs (Apache-2.0).
- [Argilla](https://github.com/argilla-io/argilla) - Collaborate on high-quality datasets and human feedback (Apache-2.0).
- [llamafile](https://github.com/mozilla-ai/llamafile) - Ship an LLM as a single executable file (see repo for license).
- [LLM Compressor](https://github.com/vllm-project/llm-compressor) - Quantize models for efficient vLLM serving (Apache-2.0).
- Embedding and rerank APIs: [Voyage AI](https://www.voyageai.com), [Jina Embeddings](https://jina.ai/embeddings/), [Cohere Rerank](https://cohere.com/rerank).

## Leaderboards and benchmarks

- [LMArena](https://lmarena.ai) - Crowdsourced head-to-head model comparisons.
- [Artificial Analysis](https://artificialanalysis.ai) - Independent comparisons of model quality, speed and price.
- [MTEB Leaderboard](https://huggingface.co/spaces/mteb/leaderboard) - Embedding model benchmark across many tasks.
- [SWE-bench](https://www.swebench.com) - Real GitHub issue resolution benchmark for coding agents.
- [Terminal-Bench](https://www.tbench.ai) - Benchmark for agents working in terminal environments.
- [Hugging Face Models](https://huggingface.co/models) - Browse and filter open models by task, license and size.

## Learning resources

**Best picks:** the Hugging Face LLM course for foundations; vendor cookbooks for practical patterns; build-from-scratch repos to understand internals.

- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course) - Free course on transformers, fine-tuning and LLM apps ([repo](https://github.com/huggingface/course)).
- [Practical Deep Learning for Coders](https://course.fast.ai) - Free top-down deep learning course ([book repo](https://github.com/fastai/fastbook)).
- [DeepLearning.AI short courses](https://www.deeplearning.ai/short-courses/) - Short, practical courses on LLM apps, agents and RAG.
- [Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners) - Microsoft's free lesson series (MIT).
- [Build a Large Language Model (From Scratch) code](https://github.com/rasbt/LLMs-from-scratch) - Code for building a GPT-like model step by step (see repo for license).
- [nanoGPT](https://github.com/karpathy/nanoGPT) - Small, readable GPT training code (MIT).
- [Claude Cookbooks](https://github.com/anthropics/claude-cookbooks) - Notebooks and recipes for the Claude API (MIT).
- [OpenAI Cookbook](https://github.com/openai/openai-cookbook) - Examples and guides for the OpenAI API (MIT).
- [Gemini Cookbook](https://github.com/google-gemini/cookbook) - Examples for the Gemini API (Apache-2.0).
- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) - Practical patterns for agent design.
- Prompting guides: [OpenAI](https://platform.openai.com/docs/guides/prompt-engineering), [Anthropic](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview), [Google](https://ai.google.dev/gemini-api/docs/prompting-strategies).
- [AGENTS.md](https://agents.md) - The shared convention for instructions to coding agents.
- [llms.txt](https://llmstxt.org) - Proposal for publishing LLM-friendly site indexes.

---

## Recently archived or discontinued

Kept here so you can migrate. Check each repository for the recommended successor.

| Project | Status at review | Consider instead |
|---|---|---|
| [AutoGen](https://github.com/microsoft/autogen) | Archived | Microsoft Agent Framework, AG2 |
| [Text Generation Inference](https://github.com/huggingface/text-generation-inference) | Archived | vLLM, SGLang |
| [Flowise](https://github.com/FlowiseAI/Flowise) | Archived | Langflow, Dify, n8n |
| [Daytona](https://github.com/daytonaio/daytona) | Repository archived | E2B, Modal sandboxes |
| [Roo Code](https://github.com/RooCodeInc/Roo-Code) | Archived | Cline, Kilo Code |
| [Kimi CLI (Python)](https://github.com/MoonshotAI/kimi-cli) | Archived | [Kimi Code](https://github.com/MoonshotAI/kimi-code) |
| [GPT4All](https://github.com/nomic-ai/gpt4all) | No commits since mid-2025 | Jan, LM Studio, Ollama |

---

## Starter stacks

Opinionated combinations that work well together.

| Goal | Stack |
|---|---|
| Private ChatGPT for a small team | Ollama + Open WebUI + SearXNG, behind Tailscale |
| RAG over company docs | Docling for parsing, Postgres + pgvector for hybrid search, a cross-encoder reranker, Langfuse for tracing, Ragas or promptfoo for evals |
| Production agent backend (Python) | OpenAI Agents SDK, Claude Agent SDK or Pydantic AI, LiteLLM gateway, Langfuse tracing, E2B for code execution |
| Production agent backend (TypeScript) | Vercel AI SDK or Mastra, a managed gateway, OpenLLMetry tracing |
| Local coding setup without cloud | OpenCode or Aider with a local coder model in Ollama or llama.cpp |
| Voice agent | Pipecat or LiveKit Agents, faster-whisper or a streaming STT API, Kokoro or a hosted TTS |
| Fine-tune a small model on your data | Unsloth or TRL + PEFT, evaluate with Inspect, serve with vLLM |
| Image pipeline | ComfyUI for design, its API for automation, a hosted API for scale |

---

## FAQ

**What are the best AI tools for developers in 2026?**
For most developers: one coding assistant or agent (Copilot, Cursor, Claude Code or Codex CLI), one LLM API with a fallback, a local runner (Ollama) for private experiments, and an observability tool (Langfuse or similar) once you ship. The rest depends on what you build.

**Which AI coding tool is free?**
Several open-source agents (Codex CLI, OpenCode, Aider, Cline, Continue, Goose) are free software; you pay only for model usage or run local models. Many commercial tools have free tiers with limits.

**What is the best way to run LLMs locally?**
Ollama is the simplest start; LM Studio if you prefer a GUI; llama.cpp for control and portability; MLX on Apple silicon; vLLM or SGLang for serving many users on GPUs.

**Which agent framework should I learn?**
Start with your model provider's agent SDK to learn the core loop, then LangGraph or Pydantic AI (Python) or Mastra / Vercel AI SDK (TypeScript) when you need more structure. Frameworks change fast; the concepts transfer.

**What is MCP and do I need it?**
The Model Context Protocol is a standard way to give AI apps and agents tools and data. If you use coding agents or build agents that need many integrations, it saves you writing custom glue for each one.

**Which vector database should I use?**
If you run Postgres, start with pgvector. Otherwise Qdrant, Weaviate or Milvus for dedicated open-source engines, or a managed service. Measure retrieval quality; the database is rarely the bottleneck.

**How do I evaluate an LLM app?**
Build a small labeled test set from real inputs, run it in CI with promptfoo, DeepEval or Inspect, and trace production with Langfuse, Phoenix or similar. Re-run after every prompt or model change.

**Are open-source licenses on this list safe for commercial use?**
MIT, Apache-2.0 and BSD are permissive. AGPL and GPL have obligations when distributing or offering as a network service. Custom and source-available licenses (marked "custom") need a careful read.

**How often is this list updated?**
It is reviewed periodically and dated at the top. Open an issue or PR when something changes.

---

## Where to go next

- Pick one tool from each of these sections and build something small end to end: a coding agent, an LLM API, a local runner, an observability tool.
- Learn the protocols that make tools interoperable: [MCP](https://modelcontextprotocol.io) and [AGENTS.md](https://agents.md).
- Read [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) before writing your first agent.
- Set up evaluation early with [promptfoo](https://github.com/promptfoo/promptfoo) or [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai).
- Browse the [Hugging Face Hub](https://huggingface.co/models) for open models that fit your hardware and license needs.

---

## Contributing

PRs are welcome. To add or change an entry:

1. Put it in the most specific category, in a sensible position (best-known first within a section is fine).
2. Use the format `- [Name](official-link) - One plain sentence on what it does (License).`
3. Link to the official repository or site only; no affiliate, referral or tracking links.
4. Open-source projects must be active (not archived) and have a clear license.
5. No marketing language ("revolutionary", "best-in-class"), no star counts.
6. One PR per tool, with a short note on why it is useful to developers.

Corrections (moved repositories, changed licenses, discontinued products) are especially welcome.

## License

This list is licensed under [CC BY 4.0](LICENSE). Trademarks belong to their owners.

If this helped you, a star helps others find it.

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
