# The AI Agents Repository

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![Stars](https://img.shields.io/github/stars/frangelbarrera/awesome-ai-agents?style=flat-square)](https://github.com/frangelbarrera/awesome-ai-agents/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/frangelbarrera/awesome-ai-agents?style=flat-square)](https://github.com/frangelbarrera/awesome-ai-agents/commits)
[![Issues](https://img.shields.io/github/issues/frangelbarrera/awesome-ai-agents?style=flat-square)](https://github.com/frangelbarrera/awesome-ai-agents/issues)
[![Contributors](https://img.shields.io/github/contributors/frangelbarrera/awesome-ai-agents?style=flat-square)](https://github.com/frangelbarrera/awesome-ai-agents/graphs/contributors)
[![Repo Size](https://img.shields.io/github/repo-size/frangelbarrera/awesome-ai-agents?style=flat-square)](https://github.com/frangelbarrera/awesome-ai-agents)

A curated index of AI agent frameworks, security tools, and autonomous workflows for 2026. Covers offensive security, OSINT, coding assistants, and emerging protocols — with honest technical assessments.
---
## 📖 Glossary
To ensure clarity across all repository tables, we classify tools using the following parameters:
- **Engine Classification**:
  - **Local Inference**: Requires access to local hardware resources (GPUs/TPUs) or is optimized for edge/local deployment using quantized models.
  - **API-based**: Execution relies heavily or entirely on managed external endpoints (e.g., OpenAI, Anthropic, Gemini APIs).
  - **Hybrid**: Can operate utilizing both local system intelligence and fallback/routing to external provider APIs.
- **Deployment Mode**: The primary interface for utilizing the tool (e.g., *CLI*, *Web UI*, *Docker*, *Library* / *SDK*).

---
> [!TIP]
*Other project by the maintainer*
> - **[Cyber Defense Skills.](https://github.com/frangelbarrera/Cyber-Defense-Skills):** Inspired by the new wave of autonomous security agents, built for the defensive side. It gives your AI the checks a defender runs: known vulnerabilities, open ports, file hashes, and collected logs.
---

## 📑 Index
1. [AI Agent Frameworks](#1-ai-agent-frameworks)
2. [Programming and Coding Agents](#2-programming-and-coding-agents)
3. [Agentic Workflows and Automation](#3-agentic-workflows-and-automation)
4. [Ethical Hacking and Bug Hunting](#4-ethical-hacking-and-bug-hunting)
5. [OSINT (Open Source Intelligence)](#5-osint-open-source-intelligence)
6. [PC Control and Desktop Automation](#6-pc-control-and-desktop-automation)
7. [Uncensored Models and Jailbreak](#7-uncensored-models-and-jailbreak)
8. [Protocols and Standards](#8-protocols-and-standards)
9. [Observability and Evaluation](#9-observability-and-evaluation)
10. [Local and Self-Hosted AI Agents](#10-local-and-self-hosted-ai-agents)
11. [Advanced Guides, Tips, and Prompts](#11-advanced-guides-tips-and-prompts)
12. [Enterprise and CI/CD Agents](#12-enterprise-and-cicd-agents)
13. [Agent Directories and Marketplaces](#13-agent-directories-and-marketplaces)
14. [Specialized Agents](#14-specialized-agents)
15. [Memory and Persistence for Agents](#15-memory-and-persistence-for-agents)
16. [Evaluation Benchmarks](#16-evaluation-benchmarks)
17. [Simulations of Societies and Virtual Worlds](#17-simulations-of-societies-and-virtual-worlds)
18. [Security, Guardrails, and Alignment](#18-security-guardrails-and-alignment)
19. [Edge and Local AI Agents (Mobile/IoT)](#19-edge-and-local-ai-agents-mobileiot)
20. [Web3 and Crypto Agents](#20-web3-and-crypto-agents)
21. [Voice and Real-Time Audio Agents](#21-voice-and-real-time-audio-agents)
22. [Data Engineering and Analytics Agents](#22-data-engineering-and-analytics-agents)

---

## 1. AI Agent Frameworks
Base infrastructure to build autonomous agents.

| Repository | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LangChain** | Graph-based routing for NLP operations. Executes abstraction wrappers over proprietary REST APIs and local inferences. | Python/TS | Hybrid | Library | [Link](https://github.com/langchain-ai/langchain) |
| **LangGraph** | Stateful multi-actor orchestrator mapping iterative nodes via Directed Cyclic Graphs (DCGs) with check-pointing. | Python/TS | Hybrid | Library | [Link](https://github.com/langchain-ai/langgraph) |
| **LightAgent** | Lightweight Python agent framework with tool calling, memory, MCP/SSE integration, deterministic workflows, and LightSwarm collaboration. | Python | Hybrid | Library | [Link](https://github.com/wanxingai/LightAgent) |
| **CrewAI** | Role-delegated DAG executor orchestrating task arrays through inter-agent message passing and memory state sharing. | Python | Hybrid | Library | [Link](https://github.com/crewAIInc/crewAI) |
| **Microsoft Agent Framework** | Open-source framework for building and orchestrating AI agents and workflows in Python and .NET; direct successor to AutoGen and Semantic Kernel. | Python/.NET | Hybrid | Library | [Link](https://github.com/microsoft/agent-framework) |
| **MetaGPT** | Waterfall SOP emulator mapping standard operational procedures to agent hierarchies for complex codebase iteration. | Python | Hybrid | CLI | [Link](https://github.com/geekan/MetaGPT) |
| **AutoGPT** | Recursive heuristic loop agent generating execution plans with local filesystem caching and vector embeddings. | Python/Docker | Hybrid | Web UI | [Link](https://github.com/Significant-Gravitas/AutoGPT) |
| **Dify** | Backend-as-a-Service architecture unifying API gateways for LLM requests with embedded vector DB routing. | Docker/Python | Hybrid | Web UI | [Link](https://github.com/langgenius/dify) |
| **Bifrost** | Open-source Go gateway exposing an OpenAI-compatible API for multi-provider routing, fallbacks, MCP, and request observability. | Go | Hybrid | Docker | [Link](https://github.com/maximhq/bifrost) |
| **Camel-AI** | Sociodynamic role-playing simulator executing prompt-based adversarial networks through isolated inference channels. | Python | Hybrid | Library | [Link](https://github.com/camel-ai/camel) |
| **SmolAgents** | Minimal dependency wrapper supporting local safetensors parsing and direct execution of inline python tools. | Python | Hybrid | Library | [Link](https://github.com/huggingface/smolagents) |
| **SuperAGI (historical; inactive since Jan 2025)** | Open-source Docker-based platform for building and running autonomous agents with tool integrations and monitoring; last repository push was January 22, 2025. | Docker/Python | Hybrid | Web UI | [Link](https://github.com/TransformerOptimus/SuperAGI) |
| **SandBase Harness** | Self-hosted runtime for AI coding agents with isolated workspaces, policy-gated tool execution, MCP support, and auditable task receipts. | TypeScript/Docker | Hybrid | Docker | [Link](https://github.com/sandbaseai/sandbase-harness) |

---

## 2. Programming and Coding Agents
Development, review, and scaling of source code managed by AI.

| Repository | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Aider** | Command-line AST manipulator supporting real-time git-diff integration and context-aware repository embeddings. | Python | Hybrid | CLI | [Link](https://github.com/Aider-AI/aider) |
| **OpenHands** | Container-isolated execution environment with bidirectional headless browser manipulation and pseudo-TTY interfaces. | Docker/Python | Hybrid | Web UI | [Link](https://github.com/All-Hands-AI/OpenHands) |
| **Void (deprecated)** | Archived VS Code fork; the maintainers state that it is deprecated and no longer accepting contributions. Retained as a historical reference for AI-native editor integrations. | TypeScript | Local Inference | IDE Extension | [Link](https://github.com/voideditor/void) |
| **Continue** | IDE proxy layer routing context payloads and FIM requests to strictly configured local/remote inference endpoints. | TypeScript | Hybrid | IDE Extension | [Link](https://github.com/continuedev/continue) |
| **SWE-agent** | Automated patching daemon mapping GitHub issues to local repository diffs utilizing isolated bash evaluation. | Python | Hybrid | CLI | [Link](https://github.com/princeton-nlp/SWE-agent) |
| **GPT-Engineer** | Scaffolding compiler converting high-level markdown specs to fully initialized workspaces via sequential AST generation. | Python | API-based | CLI | [Link](https://github.com/gpt-engineer-org/gpt-engineer) |
| **Agentlas OS** | Local-first agent OS for portable agent teams, cross-host orchestration, MCP/A2A, and verification gates. | Python | Hybrid | CLI | [Link](https://github.com/agentlas-ai/Agentlas-OS) |
| **Cline** | IDE-embedded background worker interacting with the Language Server Protocol and filesystem watchdogs for code mutating. | TypeScript | Hybrid | IDE Extension | [Link](https://github.com/cline/cline) |
| **molt** | Coding agent that won't say done on a false claim; verification on disk with receipts for accepts and refusals. Terminal and desktop. | TypeScript | Hybrid | CLI | [Link](https://github.com/solvyxtech/molt) |
| **Plandex (inactive since Oct 2025)** | Open-source Go coding agent for large projects and real-world tasks; the repository's last push was October 3, 2025. | Go | Hybrid | CLI | [Link](https://github.com/plandex-ai/plandex) |
| **Tabby** | Rust-optimized inference engine providing low-latency FIM (Fill-In-the-Middle) payload processing for code completion. | Rust/Docker | Local Inference | Docker | [Link](https://github.com/TabbyML/tabby) |
| **fractal** | Hierarchical coding-agent runtime executing recursive loops in per-node Git worktrees with persistent SQLite state and configurable iteration, depth, child, cost, and time limits. | Python | API-based | CLI | [Link](https://github.com/plasma-ai/fractal) |
| **Atomic Agent** | Coding and agentic runtime running open-weight models entirely on the local machine through a llama.cpp fork, with no account or API key required. Ships 56 built-in tools (browser, filesystem, git, memory, vision), MCP support, and a five-layer local memory system. Currently a developer preview: APIs, commands, and config are still moving. | TypeScript | Local Inference | CLI | [Link](https://github.com/AtomicBot-ai/atomic-agent) |
| **YYLO** | Command-line orchestrator for coding agents, repeatable workflows, and receipt-backed repository changes. Each task freezes the protected target SHA and runs in a dedicated branch/worktree behind typed task, validation, merge, and release-readiness boundaries; the merge queue owns risk-based review. Installs via npm as @yylo/cli and orchestrates Pi and Codex subagents. | Python/TS | API-based | CLI | [Link](https://github.com/yylo-dev/yylo) |
| **CodePilot** | Embeddable Python runtime for autonomous coding agent with ReAct execution, filesystem, terminal, MCP and Python tools. Uses text based code-as-interface protocol rather than native JSON tool calling. | Python | Hybrid | Library | [Link](https://github.com/Jahanzeb-git/codepilot) |
| **Sillage** | Self-hosted mobile-first web UI that drives the native Claude Code and Codex CLIs on your own machine, with server-side session journals that outlive the client, full-text search across conversations, an IDE panel (files, editor, diffs, terminal), and a board the agents read through its own MCP server. Installable PWA with push. | TypeScript | Hybrid | Web UI / Docker | [Link](https://github.com/MarlBurroW/sillage) |
| **Zaru** | Terminal agent that runs model-requested tool calls behind per-call permission prompts, re-runs project-declared validator commands until they pass, and logs every step to a JSONL transcript. Pre-alpha, Linux only. | Rust | Hybrid | CLI | [Link](https://github.com/100monkeys-ai/zaru-cli) |
| **Open Max** | A high-performance, self-extensible terminal coding agent harness in Rust, optimized for prompt caching. The agent can write new tools and skills as files and call them on its next step. MIT. | Rust | Hybrid | CLI | [Link](https://github.com/Max17190/open-max) |

---

## 3. Agentic Workflows and Automation
Integration of agents with APIs, nodes, and conditional process flows.

| Repository | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **API.market MCP Gateway** | Proprietary hosted gateway with five tools for API discovery, execution, usage and subscriptions; OAuth or API keys; per-API free tiers and paid plans. | TypeScript/MCP | API-based | Web UI | [Gateway](https://api.market/api/mcp/gateway) |
| **Aident Loadout** | Proprietary hosted MCP server (Streamable HTTP, OAuth sign-in) and CLI that let MCP clients search and run actions in connected third-party apps and use 400+ prebuilt Skills; stored API keys stay in Aident Vault and each action is logged in Audit; account required, pay-as-you-go. | TypeScript/MCP | API-based | CLI / Web UI | [Link](https://aident.ai) · [Docs](https://docs.aident.ai/loadout/mcp) |
| **GitHub Agentic Workflows** | CI/CD pipeline wrapper converting natural language to GitHub Action YAML files triggering matrix runners. | YAML/TS | API-based | Docker | [Link](https://github.com/github/gh-aw) |
| **Composio** | Authentication middleware providing OAuth2 bridging and strictly-typed endpoint mapping between LLM and 3rd party APIs. | Python/TS | Hybrid | Web UI | [Link](https://github.com/ComposioHQ/composio) |
| **n8n** | Node-based visual workflow engine running native JS sandbox execution and asynchronous event-driven RPC triggers. | TS/Docker | Hybrid | Web UI | [Link](https://github.com/n8n-io/n8n) |
| **PydanticAI** | Type-safe middleware guaranteeing structured JSON output adherence through hardcoded schema validation and retry loops. | Python | Hybrid | Library | [Link](https://github.com/pydantic/pydantic-ai) |
| **Agent-Orchestrator** | Automated PR lifecycle controller validating diffs against test suites using headless execution inside ephemeral CI. | Python | API-based | CLI | [Link](https://github.com/ComposioHQ/agent-orchestrator) |
| **LLM Workflow Engine** | Pipeline executor processing sequential prompts and branching logic through deterministic finite automata state machines. | Python | Hybrid | Web UI | [Link](https://github.com/llm-workflow-engine/llm-workflow-engine) |
| **Bee Agent Framework** | Enterprise-grade SDK enforcing hardened guardrails, strict data plane routing, and audit-logging compliance. | TypeScript | Hybrid | Library | [Link](https://github.com/i-am-bee/bee-agent-framework) |
| **Awesome LLM Apps** | Technical boilerplate and infrastructure definitions for production RAG microservices and scalable vector integrations. | Markdown | N/A | Document | [Link](https://github.com/Shubhamsaboo/awesome-llm-apps) |
| **Agent Coordinator** | Per-user Codex skill that runs bounded dependency-graph work inline or through optional specialists, stores revisioned local state, rejects concurrent live work with overlapping declared write scopes, reconciles uncertain operations before retry, and reruns authored closeout checks. | Python/Codex Skill | API-based | CLI | [Link](https://github.com/alanhoff/agent-coordinator) |
| **Agent Barn** | Open-source (Apache-2.0) control plane for AI agent teams: chat front ends in Slack, Teams, Telegram, Discord and email, audit logging of conversations, tool calls and costs; runs agent runtimes like Hermes and OpenClaw on your own Kubernetes cluster via Helm. | Python | API-based | Kubernetes (Helm) | [Link](https://github.com/aai-labs/agent-barn) |
| **Trustabl Forge (Agent Reliability Skills)** | MCP server that reads a repository's dependency manifests, identifies the agent SDKs it uses, and generates a repository-specific `SKILL.md` from Trustabl's detection rules so a coding agent applies them while writing code; the skill is regenerated as dependencies and rules change. Covers Claude Agent SDK, OpenAI Agents SDK, Google ADK, MCP, LangChain/LangGraph, CrewAI, Pydantic AI, Vercel AI SDK and AutoGen. | JavaScript | N/A | CLI | [Link](https://github.com/trustabl/agent-reliability-skills) |

---

## 4. Ethical Hacking and Bug Hunting
Penetration testing, vulnerability analysis, and offensive or defensive assessment workflows.

| Repository | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **HexStrike AI** | Execution of native offensive dependencies. Requires root privileges for raw sockets and offers basic EDR evasion. | Python | API-based | CLI | [Link](https://github.com/0x4m4/hexstrike-ai) |
| **Claude Bug Bounty** | AST repository analyzer. Generates dry structured payloads (does not auto-execute dynamic payloads). | Python/TS | API-based | CLI | [Link](https://github.com/shuvonsec/claude-bug-bounty) |
| **PentestAgent** | Black-Box operator using network sub-processes. Unencrypted traffic detectable by standard IDS; statically auto-generated payloads. | Python | Hybrid | CLI | [Link](https://github.com/GH05TCREW/pentestagent) |
| **Darkmoon** | Autonomous offensive engine with per-technology sub-agents (web, cloud, AD, K8s); validates findings via real exploit execution; Privacy Gateway masks sensitive data from the model. | Python | Hybrid | CLI | [Link](https://github.com/ASCIT31/Dark-Moon) |
| **Pentagi** | Kill Chain execution delegated to Docker. Lacks obfuscation or native L7 firewall bypass. | Docker/Go | Hybrid | Web UI | [Link](https://github.com/vxcontrol/pentagi) |
| **CAI** | TCP/UDP services inference. Passive protocols without offensive exploitation payload generation. | Python | Hybrid | Library | [Link](https://github.com/aliasrobotics/CAI) |
| **HACK THE MIRROR** | Operator-controlled defensive MCP for source-cited vulnerability assessment across OT/ICS, enterprise IT and IoT. Platform intelligence spans Windows, Linux, macOS, Android and iOS; live NVD lookups cover 415,000+ CVE records in NVD, enriched with CISA KEV and FIRST EPSS (Alpha). | Python / Node.js | Hybrid | CLI / MCP | [Link](https://github.com/frangelbarrera/HACK-THE-MIRROR) |
| **Awesome AI Cybersecurity** | Structured references for Red Team modeling. Purely documentary passive environment. | Markdown | N/A | Document | [Link](https://github.com/ElNiak/awesome-ai-cybersecurity) |

---

## 5. OSINT (Open Source Intelligence)
Extraction, filtering, and summarization of information from public sources.

| Repository | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **OSINT AI Agent** | Continuous domain reconnaissance sequences. Executes massive queries to APIs (Shodan/Censys) susceptible to cap limits. | Python | API-based | CLI | [Link](https://github.com/dazzyddos/OSINT_AI_Agent) |
| **AI OSINT** | Automated tracking of Google Dorks syntax. Extracts extensive indexes; requires proxy rotation to evade bans. | Python | API-based | CLI | [Link](https://github.com/7WaySecurity/ai_osint) |
| **AI-Resources** | Scripts for static headless scraping (Selenium). Extracts profile networks but struggles with dynamic JS validations and CAPTCHAs. | Python | Hybrid | CLI | [Link](https://github.com/The-Osint-Toolbox/AI-Resources) |
| **Awesome Cybersecurity Agentic AI** | Compilation of repositories and passive analysis schemas for OSINT sources. | Markdown | N/A | Document | [Link](https://github.com/raphabot/awesome-cybersecurity-agentic-ai) |
| **Ubikron Graph Architecture** | Correlation of intelligence entities via graph databases. Maps iterative B2B relationships. | Graph/Neo4j | Local Inference | Web UI | [Link](https://github.com/ubikron/Awesome-AI-OSINT) |
| **Awesome OSINT Digester** | Comprehensive directory of OSINT sources for manual intelligence gathering and agentic ingestion. | Python | Hybrid | CLI | [Link](https://github.com/jivoi/awesome-osint) |

---

## 6. PC Control and Desktop Automation
Multimodal interactors for graphical interfaces via mouse and keyboard clicks.

| Repository | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Self-Operating Computer** | Mouse and keyboard management through multimodal models. | Python | API-based | CLI | [Link](https://github.com/othersideai/self-operating-computer) |
| **Agent S** | Asynchronous progressive processing for complex OS tasks. | Python | Hybrid | CLI | [Link](https://github.com/simular-ai/agent-s) |
| **Browser-use** | Direct interface between LLMs and web browser instances. | Python | API-based | CLI | [Link](https://github.com/browser-use/browser-use) |
| **Agent QA** | Natural-language web, Android, and iOS UI testing with execution memory; source-available under FSL-1.1-ALv2. | TypeScript | Hybrid | CLI / Web UI | [Link](https://github.com/vostride/agent-qa) |
| **CUA** | Desktop container simulation environment. | Docker/Py | Local Inference | Docker | [Link](https://github.com/trycua/cua) |
| **Bytebot** | Control of containers with natural language commands. | Python | Hybrid | Docker | [Link](https://github.com/bytebot-ai/bytebot) |
| **Agent-Desktop** | Structured native adapter for GUI applications. | Rust | Local Inference | CLI | [Link](https://github.com/lahfir/agent-desktop) |

---

## 7. Uncensored Models and Jailbreak
Red Teaming, filter evasion, and tensor alteration in base models.

| Repository | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Heretic** | Orthogonal tensor ablation. VRAM: 12GB+ (8B), 24GB+ (32B). Formats: Safetensors. Framework: HF Transformers/Native PyTorch. | Python | Local Inference | CLI | [Link](https://github.com/p-e-w/heretic) |
| **USB-Uncensored-LLM** | Encapsulated binary environment. VRAM: 8GB to 16GB. Supported formats: GGUF (Q4_K_M, Q5_K_M). Framework: llama.cpp. | Python/CPP | Local Inference | Docker | [Link](https://github.com/techjarves/USB-Uncensored-LLM) |
| **Dolphin Mixtral** | Derived MoE model weights. VRAM: 32GB+ (GGUF Q4) or 2x24GB (AWQ/GPTQ). Frameworks: vLLM (for AWQ), Ollama (GGUF). | Weights | Local Inference | Web UI | [Link](https://github.com/udbhav-44/Dolphin_uncensored) |
| **Awesome Jailbreak on LLMs** | Iterative attack vectors (GCG) and heuristic injection over model context windows. | Markdown | N/A | Document | [Link](https://github.com/yueliu1999/Awesome-Jailbreak-on-LLMs) |
| **LLM-Jailbreaks** | Logical exploits based on overflow or semantic validators and pre-prompts manipulation. | Text | Hybrid | Document | [Link](https://github.com/langgptai/LLM-Jailbreaks) |
| **Red Team AI Benchmark** | Automated pipelines for robustness evaluation and filtering across MLaaS endpoints and local nodes. | Python | Hybrid | CLI | [Link](https://github.com/toxy4ny/redteam-ai-benchmark) |
| **Geneva** | Native TCP/IP root manipulation to evade Layer 7 firewalls and Deep Packet Inspection (DPI) over LLM traffic. | Python | Local Inference | Docker | [Link](https://github.com/Kkevsterrr/geneva) |

---

## 8. Protocols and Standards
Interoperability protocols, tool-use specifications, and agent communication standards.

| Repository | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MCP (Model Context Protocol)** | Open protocol for connecting AI applications to external tools and data through JSON-RPC; donated to the Agentic AI Foundation under the Linux Foundation. | TypeScript/Python | Hybrid | Library | [Link](https://github.com/modelcontextprotocol/modelcontextprotocol) |
| **A2A (Agent-to-Agent)** | Open standard for communication between independent agents, including capability discovery, task delegation, streaming, and asynchronous updates; originally contributed by Google to the Linux Foundation and now part of the Agentic AI Foundation. | Python | Hybrid | Library | [Link](https://github.com/a2aproject/A2A) |
| **OpenAI Realtime API** | Low-latency speech-to-speech API for real-time agents and tool use; browser clients can connect over WebRTC, server-side clients over WebSocket, and telephony integrations over SIP. | Python/TS | API-based | API | [Link](https://developers.openai.com/api/docs/guides/realtime) |


---

## 9. Observability and Evaluation
Tracing, monitoring, and debugging agent executions in production.

| Repository | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Langfuse** | Open-source LLM observability platform tracing agent runs, prompt versions, and cost metrics with self-hosted option. | TypeScript/Python | API-based | Web UI | [Link](https://github.com/langfuse/langfuse) |
| **LangSmith** | LangChain's native tracing and evaluation platform for debugging multi-step agent pipelines and regression testing. | Python/TS | API-based | Web UI | [Link](https://github.com/langchain-ai/langsmith-sdk) |
| **Arize Phoenix** | Open-source AI observability engine for tracing LLM calls, evaluating RAG quality, and detecting hallucinations. | Python | Local Inference | Jupyter | [Link](https://github.com/Arize-ai/phoenix) |
| **Helicone** | Open-source proxy layer logging LLM requests with caching, rate limiting, and cost analytics dashboards. | TypeScript | API-based | Web UI | [Link](https://github.com/Helicone/helicone) |
| **Braintrust** | Evaluation framework for scoring agent outputs against golden datasets with automatic regression detection. | TypeScript | API-based | Web UI | [Link](https://github.com/braintrustdata/braintrust-sdk) |
| **antiburn** | Local desktop app that checks coding agent sessions for common causes of token burn: sessions too deep, overpowered subagents, broken caching, and unused MCP servers, skills, and tools. Supports Claude Code, Codex, Cursor, Copilot, Pi, and more. | Rust/Tauri | N/A | App | [Link](https://github.com/antiburn/antiburn) |
| **OrcaReplay** | Local record-and-replay proxy for agent runs: captures provider traffic (prompts, tool calls, responses) into a trace and replays the run from it without calling the provider again, for deterministic debugging and regression diffs. | TypeScript/Node | Hybrid | CLI | [Link](https://github.com/Continuum-AI-Corp/OrcaReplay) |
| **Self-Auditing Agent** | Public audit log for an agent's own claims: each recorded conclusion links a runnable command a third party can execute, so the process is reviewable rather than just its output. Ships gatecheck, a mutation tester that runs 175 mutations against the project's own validator and reports the ones it fails to catch. | Python | N/A | CLI | [Link](https://github.com/simin-yuan/self-auditing-agent) |
| **EvalShift** | Replays recorded agent runs (model calls, tool calls, final output) on the current and a candidate model and reports per-case tool-call and output regressions with paired statistics; a GitHub Action gates model changes in CI. | Python | Hybrid | CLI | [Link](https://github.com/evalshift/evalshift-cli) |

---

## 10. Local and Self-Hosted AI Agents
Privacy-first agents running entirely on local hardware without cloud API dependencies.

| Repository | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Ollama** | Lightweight daemon serving quantized LLMs locally with a REST API and model management for agent backends. | Go/C++ | Local Inference | CLI | [Link](https://github.com/ollama/ollama) |
| **Jan** | Desktop application running local LLMs with an embedded agent runtime and GPU-accelerated inference. | TypeScript/C++ | Local Inference | App/Web | [Link](https://github.com/janhq/jan) |
| **LocalAI** | Drop-in OpenAI-compatible API server running on CPU/GPU with model quantization and function calling support. | Go/Python | Local Inference | Docker | [Link](https://github.com/mudler/LocalAI) |
| **LM Studio** | Desktop GUI for discovering, downloading, and running local LLMs with agent-compatible chat completions API. | TypeScript/C++ | Local Inference | App/Web | [Link](https://lmstudio.ai/) |
| **llama.cpp** | Minimal C/C++ inference engine for running LLaMA models on consumer hardware with GGUF quantization. | C/C++ | Local Inference | CLI | [Link](https://github.com/ggml-org/llama.cpp) |
| **Hivekeep** | Self-hosted platform of persistent AI agents that collaborate, build their own tools, and answer over Telegram, Slack, Discord, and Matrix. | TypeScript/Bun/SQLite | Hybrid | Docker | [Link](https://github.com/MarlBurroW/hivekeep) |
| **Orkas** | Local-first desktop workspace where a Commander decomposes goals and coordinates specialist agents; model calls go only to user-selected providers. | TypeScript/Electron | Hybrid | App | [Link](https://github.com/Orkas-AI/Orkas) |

---
## 11. Advanced Guides, Tips, and Prompts
Context architecture, design manuals, and additional directories.

| Repository | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Prompt Engineering Guide** | Exhaustive techniques for structuring LLMs and agents. | Markdown | N/A | Document | [Link](https://github.com/dair-ai/Prompt-Engineering-Guide) |
| **12-Factor Agents** | Technical specification regarding agentic state control. | Markdown | N/A | Document | [Link](https://github.com/humanlayer/12-factor-agents) |
| **Awesome LLM Skills** | Reusable functions and dependencies for pipelines. | Markdown | N/A | Document | [Link](https://github.com/Prat011/awesome-llm-skills) |
| **Useful AI Prompts** | Technical prompts aimed at programmers and deployment. | Markdown | N/A | Document | [Link](https://github.com/aj-geddes/useful-ai-prompts) |
| **AI Agent Best Practices** | Architecture and risk control of scalable systems. | Markdown | N/A | Document | [Link](https://github.com/github/awesome-copilot/blob/main/instructions/ai-prompt-engineering-safety-best-practices.instructions.md) |
| **Hugging Face Agents documentation** | Official guide to connecting agents to the Hugging Face Hub using MCP, agent skills, and the huggingface_hub SDK. | Python / Web | N/A | Document | [Link](https://huggingface.co/docs/hub/en/agents) |
| **Awesome AI Agents** | Massive E2B directory with 100+ extra repositories. | Markdown | N/A | Document | [Link](https://github.com/e2b-dev/awesome-ai-agents) |
| **Awesome Agents (Kyrolabs)** | Extensive compilation of autonomy tools. | Markdown | N/A | Document | [Link](https://github.com/kyrolabs/awesome-agents) |
| **Awesome AI Agents 2026** | List of emerging repositories and trends. | Markdown | N/A | Document | [Link](https://github.com/caramaschiHG/awesome-ai-agents-2026) |
| **Awesome AI Agents (ianwieds)** | Categorized list of agent frameworks, coding and browser agents, voice, sandboxes and research. | Markdown | N/A | Document | [Link](https://github.com/ianwieds/awesome-ai-agents) |

---

## 12. Enterprise and CI/CD Agents
Agents integrated into enterprise pipelines, DevSecOps workflows, and corporate infrastructure.

| Project | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitLab Duo Agent Platform** | Agentic ecosystem integration in native CI/CD cycles. | Integration | API-based | Web UI | [Link](https://about.gitlab.com/gitlab-duo-agent-platform/) |
| **Virtual Company Kernel** | Corporate structural role simulation with pure AI. | Python | Hybrid | CLI | [Link](https://gitlab.com/borrowbrain/virtual-company-kernel) |
| **Ray Agentic Core** | Base layer for distributed routing, state management, and inference execution across multi-agent node clusters. | C++/Python | Hybrid | Docker | [Link](https://github.com/ray-project/ray) |


---

## 13. Agent Directories and Marketplaces
Portals to compare frameworks and hosted agents.

| Repository | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **AI Agents Directory** | Categorized index of +1,300 utilities. | Web | N/A | Web UI | [Link](https://aiagentsdirectory.com/) |
| **AI Agents List** | Feature and pricing evaluation of +600 software solutions. | Web | N/A | Web UI | [Link](https://aiagentslist.com/) |
| **Glama MCP Directory** | Curated directory of MCP servers and AI agent tools with real-time availability checks. | Web | N/A | Web UI | [Link](https://glama.ai/mcp/servers) |
| **Smithery** | Agent tool registry and marketplace enabling one-click installation of MCP-compatible agent extensions. | Web | N/A | Web UI | [Link](https://smithery.ai/) |

---

## 14. Specialized Agents
Optimized semantic processing for professional and regulated fields.

### Finance and Investment
| Project | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FinRobot** | Ingestion and quantitative analysis of corporate documents. | Python | API-based | Library | [Link](https://github.com/ai4finance-foundation/finrobot) |
| **Dexter** | Iterative balance sheet research via reflection chains. | Python | API-based | CLI | [Link](https://github.com/virattt/dexter) |
| **TradingAgents** | Distributed environment for transaction simulation. | Python | Hybrid | Docker | [Link](https://tradingagents-ai.github.io/) |

### Medicine and Healthcare
| Project | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **AI Agents Healthcare** | Modeling for FHIR compliance and US revenue analysis. | Various | API-based | Library | [Link](https://github.com/AgenticHealthAI/Awesome-AI-Agents-for-Healthcare) |
| **OpenClaw Medical Skills** | Pre-trained operations on biomedical variables. | Python | Hybrid | Web UI | [Link](https://github.com/FreedomIntelligence/OpenClaw-Medical-Skills) |
| **HealthcareAgent** | Unification of logic layers and interfaces in clinical applications. | Python/Java | API-based | Library | [Link](https://github.com/AI-Hub-Admin/HealthcareAgent) |
| **CareJobs.Now MCP** | Remote MCP server for US healthcare job search: open jobs, posted pay, employers and states. | TypeScript | N/A | Library | [Link](https://github.com/yumaheymans/carejobs-mcp) |

### Legal and Auditing
| Project | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LawGlance** | RAG engine bounded to regulatory processing. | Python/React | Hybrid | Web UI | [Link](https://github.com/lawglance/lawglance) |
| **Octochains** | Strict execution conditionals based on regulatory risks. | TS/Python | API-based | Web UI | [Link](https://github.com/ahmadvh/octochains) |
| **LawAgent** | Sub-routines for iterative structuring of legal opinions. | Python | API-based | Web UI | [Link](https://github.com/AI-Hub-Admin/LawAgent) |

### Marketing and Advertising
| Project | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LogNorm** | Hosted MCP server that hands a site's SEO and AI-visibility backlog (audits, fixes, content drafts) to Claude Code, Codex and Cursor. | MCP (hosted) | API-based | CLI | [Link](https://lognorm.com) |
| **NotFair** | Claude Code skill set for SEO, GEO, Google Ads, and Meta Ads. Connects to live account data via Google Ads MCP, Meta Ads MCP, Google Search Console MCP, and Google Analytics (GA4) MCP to execute audits, keyword research, creative analysis, and bid management. | TypeScript | API-based | CLI | [Link](https://github.com/nowork-studio/NotFair) |
| **Robot Speed** | Hosted SEO and AI-visibility MCP. OAuth remote exposes 39 tools; a rate-limited, read-only no-auth endpoint exposes 12 ([docs](https://www.robot-speed.com/mcp)). EU-hosted (Supabase + Vercel); read-only except 4 write tools. Submitted by the publisher. | Remote MCP (MIT) | API-based | Web UI | [Link](https://github.com/robot-speed/mcp) |

---

## 15. Memory and Persistence for Agents
Semantic hypervectorial storage persisting across context limitations.

| Repository | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Mem0** | Automatic interaction extraction into universal LTM layers. | Python | Hybrid | Web UI | [Link](https://github.com/mem0ai/mem0) |
| **Letta (formerly MemGPT)** | Stateful agent runtime with persistent memory and continual learning; the current Letta Code source includes a terminal agent, App Server, channels, and a self-hosted runtime. | TypeScript | Hybrid | CLI / Web UI | [Link](https://github.com/letta-ai/letta-code) |
| **Zep** | Managed context platform for agent memory and enterprise knowledge built around temporal Context Graphs. The self-hosted Community Edition is deprecated; Graphiti remains its open-source context-graph framework. | Python/TS/Go | API-based | Cloud / API | [Link](https://help.getzep.com/overview) |
| **Graphiti** | Open-source framework for temporal knowledge graphs, with entity resolution and time-aware relationships for agent memory and context retrieval. | Python | Hybrid | Library | [Link](https://github.com/getzep/graphiti) |
| **AgentMemory** | Indexable segmented vectors focused on code dependencies. | Python | Local Inference | CLI | [Link](https://github.com/rohitg00/agentmemory) |
| **Tree Ring Memory** | Local-first memory lifecycle layer with scoped recall, forgetting, and consolidation. | Rust/SQLite | N/A | CLI | [Link](https://github.com/TerminallyLazy/Tree-Ring-Memory) |
| **SoloPup Memory (public beta)** | DeepSeek Harness text-memory plugin with source references, project/global scope, conditions and correction history; lexical recall. | Node.js/JavaScript/SQLite | API-based | Library | [Link](https://github.com/OakcoderX/solopup-memory) |

---

## 16. Evaluation Benchmarks
Parameterized sets of cases for deterministic measurement.

| Benchmark | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GAIA** | Asynchronous resolution metric via general agents. | Python/HF | N/A | Document | [Link](https://huggingface.co/datasets/gaia-benchmark/GAIA) |
| **SWE-bench** | Success ratio on repository merges and bug fixes. | Docker/Py | N/A | CLI | [Link](https://github.com/princeton-nlp/SWE-bench) |
| **AgentBench** | Synthetic agent verification across 8 types of sandbox environments. | Python | N/A | CLI | [Link](https://github.com/THUDM/AgentBench) |
| **WebArena** | Automated interactivity score across 4 cloned web microservices. | Docker/TS | N/A | CLI | [Link](https://github.com/web-arena-x/webarena) |
| **ClawBench** | Live-site browser-agent benchmark with 283 V1/V2 tasks and five-layer execution traces. | Python/Docker | N/A | CLI | [Link](https://github.com/TIGER-AI-Lab/ClawBench) |
| **WebsiteBench** | Benchmark for agents that reconstruct full-stack websites through browser exploration, evaluated on appearance and behavior. | Python/Harbor/Docker | N/A | CLI | [Link](https://github.com/TIGER-AI-Lab/WebsiteBench) |
| **YYLO Benchmark** | Every candidate receives a dedicated fresh repository; evaluator profiles support deterministic commands and configurable LLM judges, and retained receipts, manifests, terminals, and evaluator provenance form one hash-verified evidence chain. | TypeScript/Node | N/A | CLI | [Link](https://github.com/yylo-dev/yylo-benchmark) |

---

## 17. Simulations of Societies and Virtual Worlds
Experimentation on autonomous group behaviors by unifying multiple LLMs.

| Repository | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Generative Agents** | 2D social emulation based on cyclic priorities over memories. | Python | API-based | Web UI | [Link](https://github.com/joonspk-research/generative_agents) |
| **AgentSociety** | C++ orchestration for simulating metropolises of up to 30K agents. | C++/Python | Hybrid | Web UI | [Link](https://github.com/tsinghua-fib-lab/agentsociety) |
| **OASIS** | Optimized inference for virtual networks of one million entities. | Python/GPU | Hybrid | Web UI | [Link](https://github.com/camel-ai/oasis) |
| **Gamma-World** | Generative computation and regression of social and mundane variables. | Python | API-based | Web UI | [Link](https://github.com/nv-tlabs/Gamma-World) |


---

## 18. Security, Guardrails, and Alignment
Frameworks and pipelines designed to enforce policy constraints, prevent prompt injections, and align autonomous agents to specific safety protocols.

| Repository | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **NeMo Guardrails** | Configurable execution constraint mechanisms enforcing topological programmable limits via semantic similarity vectors. | Python | Hybrid | Library | [Link](https://github.com/NVIDIA/NeMo-Guardrails) |
| **Llama Guard** | Tuned safeguard classifier determining adversarial input topologies to reject unsafe conversational payloads. | Llama | API-based | Library | [Link](https://github.com/meta-llama/PurpleLlama) |
| **Garak** | Systematic vulnerability scanner probing for hallucination vectors and jailbreak surfaces in LLM agents. | Python | API-based | CLI | [Link](https://github.com/leondz/garak) |
| **Lakera Guard** | AI security and guardrail service for screening prompts, model outputs, and tool interactions for prompt injection, jailbreaks, and sensitive-data leakage. | API | API-based | API | [Link](https://docs.lakera.ai/guard) |
| **Ironheights** | Static pre-install scanner for agent skill folders (SKILL.md and bundled files) that flags prompt injection, hidden text, credential reads, remote-exec installs and persistence, with integrity baselines and SARIF output. Rules run offline; optional LLM review via Ollama or an OpenAI-compatible API. | TypeScript/Node.js | Hybrid | CLI | [Link](https://github.com/Frank-Masciopinto/ironheights) |
| **HOL Guard** | Local-first policy and approval controls for AI coding agents, evaluating shell, secrets and MCP changes before execution. | Python | N/A | CLI | [Link](https://hol.org/guard) |
| **Know Your Agent** | Educational signed-credential and scoped-authorization examples with narrowed delegation and revocation for synthetic agent purchases. | Python | N/A | Library | [Link](https://github.com/RishabhPande/know-your-agent) |
| **Agent Reliability Analyzer (Trustabl)** | Deterministic static analyzer for AI agent and MCP server code: flags missing timeouts and retry handling, unbounded agent loops, untyped tool parameters, vague tool descriptions, subagents granted shell access and user-controlled URLs reaching fetches, scores each tool, agent, subagent and skill separately, and applies the suggested fixes to source with `trustabl enrich --apply`. Scanning runs offline with no model; human, JSON and SARIF 2.1.0 output, and a local stdio MCP server. | Go | Hybrid | CLI | [Link](https://github.com/trustabl/agent-reliability-analyzer) |
| **Trustabl Probe** | Runs an agent tool in an isolated OpenShell sandbox, observes the network destinations it actually reaches, and generates a least-privilege OpenShell `network_policies` draft from that evidence instead of a hand-written allow list; static analysis also flags hardcoded credentials and missing timeouts with AI-generated fixes reviewed one by one. Static analysis covers Python, Go, JavaScript/TypeScript, Ruby and Shell. | Go | Hybrid | CLI | [Link](https://github.com/trustabl/agent-network-access-probe) |

---

## 19. Edge and Local AI Agents (Mobile/IoT)
Small language models (SLMs) and pruned tensors optimized natively for device-edge execution on resource-constrained hardware.

| Repository | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MLC LLM** | Universal compiler deploying LLMs with aggressive static memory allocation to iOS, Android, and WebGPU architectures. | C++/Python | Local Inference | App/Web | [Link](https://github.com/mlc-ai/mlc-llm) |
| **ExecuTorch** | PyTorch-native runtime supporting optimized quantized execution of specialized sub-agents on microcontroller environments. | C++/PyTorch | Local Inference | Embedded | [Link](https://github.com/pytorch/executorch) |


---

## 20. Web3 and Crypto Agents
Autonomous financial agents interacting natively with blockchain nodes, executing deterministic EVM smart contracts, or trading autonomously.

| Repository | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Agent Payment Node** | Local CLI and stdio MCP payments on macOS Apple Silicon; every signature requires foreground owner approval. Only documented EVM/Solana/TRON networks and listed assets are supported. Asset/issuer, chain/provider, irreversible-transfer and variable network/third-party fee risks remain. Payment execution was not tested. | TypeScript / Node 24 | N/A | CLI | [Link](https://github.com/nuanu-ai/agent-payment-node) |
| **Eliza** | Specialized multi-agent framework tailored for interacting with crypto endpoints, executing DeFi operations, and orchestrating decentralized DAOs. | TypeScript | Hybrid | Node | [Link](https://github.com/elizaOS/eliza) |
| **Rig** | Rust-native ecosystem building secure Web3 agents capable of deterministic contract execution and complex state transitions. | Rust | Hybrid | Node | [Link](https://github.com/0xPlaygrounds/rig) |
| **Goat** | The Great Open Agent Toolkit. Middleware connecting off-chain AI reasoning with on-chain EVM transactional networks. | TypeScript | Hybrid | Web UI | [Link](https://github.com/goat-sdk/goat) |
| **Spectral** | On-chain autonomous agent framework executing DeFi strategies with verifiable transaction logs. | Solidity/Python | Hybrid | Web UI | [Link](https://github.com/Spectral-Finance) |
| **OLAS** | Open-source framework for deploying autonomous off-chain agents that interact with smart contracts and DAOs. | Python | Hybrid | Docker | [Link](https://github.com/valory-xyz/open-autonomy) |

---

## 21. Voice and Real-Time Audio Agents
Frameworks and pipelines optimized for low-latency voice-to-voice communication, streaming speech recognition, and synthesized audio reasoning.

| Repository | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Pipecat** | Open-source framework for building voice and multimodal conversational agents featuring WebRTC bindings and streaming VAD. | Python/TS | API-based | Web/Node | [Link](https://github.com/pipecat-ai/pipecat) |
| **LiveKit Agents** | High-performance infrastructure explicitly designed to host real-time programmable audio agents over globally distributed WebRTC meshes. | Go/Python | API-based | SDK | [Link](https://github.com/livekit/agents) |
| **Vapi** | Developer platform for building and operating voice agents with configurable speech-to-text, language-model, and text-to-speech providers, telephony, and real-time call workflows. | TypeScript | API-based | API / Web UI | [Link](https://docs.vapi.ai/quickstart/introduction) |
| **Retell AI** | Voice AI API for creating and operating agents that place and receive phone calls, with telephony, speech, model, event, and transcript interfaces. | TypeScript/Python | API-based | API | [Link](https://www.retellai.com/features/voice-ai-api) |

---

## 22. Data Engineering and Analytics Agents
Automated systems that ingest chaotic data environments, generate complex SQL/Python transformations, and auto-orchestrate ETL pipelines.

| Repository | Description | Stack | Engine | Deployment | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Dataherald** | Natural Language-to-SQL engine constructed over relational databases, supporting RAG-style schema alignment and determinism. | Python | Hybrid | Web UI | [Link](https://github.com/Dataherald/dataherald) |
| **PandasAI** | Conversational data analysis library that allows users to interact with their databases and dataframes using natural language. | Python | API-based | Jupyter | [Link](https://github.com/sinaptik-ai/pandas-ai) |
| **LlamaIndex** | Though a data framework, its Agentic Data Engines autonomously route, synthesis, and query disparate vector and SQL nodes. | Python/TS | Hybrid | Library | [Link](https://github.com/run-llama/llama_index) |
| **BlazeSQL** | Natural language to SQL agent supporting multiple database engines with query optimization and schema learning. | Python | API-based | Web UI | [Link](https://github.com/blazesql) |
| **AI for Database** | Agentic AI that connects to any database (Postgres, MySQL, MongoDB) and enables natural language querying, self-refreshing dashboards, and workflow automation. | SaaS | Hybrid | Web UI | [Link](https://aifordatabase.com) |

---

## 🤝 Contributing

Contributions are welcome! Please read the [Contributing Guide](CONTRIBUTING.md) for format requirements and submission guidelines.

**Quick start:** Fork → Add tool to correct section → Verify link → Submit PR

## Curation and safety

Entries are reviewed for relevance, link validity, and safe authorized use. Links and projects can change after review; verify a project’s current ownership, license, and security posture before using it. Report compromised or malicious entries privately. See [SECURITY.md](SECURITY.md) and [CONTRIBUTING.md](CONTRIBUTING.md).
