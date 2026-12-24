# Rajat Malik

Backend and AI systems engineer. Final-year B.E. Computer Science (AI & ML) student at Chandigarh University (Expected 2027).

[rajatmalik.online](https://rajatmalik.online) · [LinkedIn](https://linkedin.com/in/rajat-malik-a62876278) · [HuggingFace](https://huggingface.co/rajat5039) · [Email](mailto:rajatmalik5039@gmail.com)

---

### Experience

**Python Developer Intern — EDSHODH LLP** (`Jun 2025 – Dec 2025`)
- Owned an internal LangChain automation pipeline from workflow design through evaluation and production rollout.
- Exposed an automated email reply service as an MCP (Model Context Protocol) server for programmatic agent and tool invocation.
- Built secure on-device Flask REST APIs with OAuth 2.0 and request logging for sensitive client data; reduced local LLM inference latency by 80% (2.0 s to 400 ms) using GGUF quantization and Ollama.

---

### Selected Projects

**[Nexus Workplace AI](https://github.com/Rajat25022005/Nexus-chat)** — [Live](https://www.nexusainow.online) · [Audit Report](https://github.com/Rajat25022005/Nexus-chat/blob/master/docs/production_verification_report.md)  
`Go` · `Python` · `Elixir` · `React / TypeScript` · `PostgreSQL` · `Qdrant` · `BigQuery` · `AWS`  
Live 6-microservice multi-tenant AI platform featuring Hybrid RAG (`bge-m3`, Qdrant, cross-encoder reranking), a 5-provider LLM gateway with circuit breakers and failover, and `nexus-billing` — a GAAP double-entry PostgreSQL billing and reconciliation service with idempotent Stripe webhooks and BigQuery WAL metering (11/11 billing chaos tests, 0 unbalanced ledgers, 0 token discrepancies, 0 cross-tenant leakage, 140/140 ExUnit tests).

**[Intelligent Mail Assistant (`nexus-mail`)](https://github.com/Rajat25022005/Intelligent-Mail-Assistant)**  
`Go` · `PostgreSQL RLS` · `gRPC / Buf` · `Redis` · `Gmail & Calendar APIs` · `OAuth 2.0`  
Multi-tenant Go email triage and drafting microservice integrated with `Nexus-chat`, Gmail Pub/Sub webhooks, and Google Calendar FreeBusy scheduling. Enforces draft-first human approval before sending, prompt-injection isolation, private RAG note redaction, and reply-loop guards, passing `go test -race` across 13 tested packages in CI.

**[Companion](https://github.com/Rajat25022005/Companion)**  
`Rust (19 Crates)` · `PostgreSQL` · `MCP (JSON-RPC 2.0)` · `Axum` · `SSE`  
Modular Rust autonomous agent runtime with structured task contracts, multi-tier memory, MCP tool transport, policy-enforced capability guards, human-in-the-loop approval gates, PII/secret redaction, a live approval dashboard, and a SHA-256 hash-chained audit log (`/v1/audit/verify`).

**[CodeMind](https://github.com/Rajat25022005/CodeMind)**  
`Python` · `FastAPI` · `LangGraph` · `Neo4j` · `Qdrant` · `Ollama` · `React / TypeScript`  
Local 5-stage codebase memory tool (with a LangGraph reasoning workflow) that indexes git commits and PR diffs into a Neo4j and Qdrant knowledge graph so engineers can trace why code changed.

---

### Research & Open Source

- **[think-in-silence](https://github.com/Rajat25022005/think-in-silence)** — Latent-space reasoning architecture without chain-of-thought tokens. Published [model checkpoint](https://huggingface.co/rajat5039/think-in-silence) and [500K-pair multi-hop QA dataset (17.6K+ downloads)](https://huggingface.co/datasets/rajat5039/wiki-multihop-qa-500k) on HuggingFace.
- **[prompt-guard-v1](https://github.com/Rajat25022005/prompt-guard-v1)** — Prompt-injection and jailbreak detection training and ONNX export pipeline built on `microsoft/mdeberta-v3-base` across 16 safety datasets.
- **[Silent-Bridge](https://github.com/Rajat25022005/Silent-Bridge)** & **[self-supervised-text-jepa](https://github.com/Rajat25022005/self-supervised-text-jepa)** — Latent representation learning and JEPA experiments.

---

### Core Stack

- **Languages:** Python, Go, Rust, SQL (PostgreSQL / PLpgSQL), TypeScript, JavaScript, Elixir
- **AI & Agents:** LangGraph, LangChain, MCP (JSON-RPC 2.0), Hybrid RAG, Multi-Model Routing, HITL Approval Flows, Prompt-Injection Guardrails, Ollama, GGUF Quantization
- **Systems & Cloud:** REST, gRPC / Protobuf, OAuth 2.0, WebSockets / SSE, FastAPI, Flask, Stripe Webhooks, PostgreSQL (RLS, Double-Entry Ledgers), BigQuery, Qdrant, Neo4j, Redis, Docker, Kubernetes, Terraform, GCP, AWS, GitHub Actions
