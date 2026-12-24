<div align="center">

# Rajat Malik

**Backend & AI Systems Engineer**

*AI Agents · Billing & Data Systems · Production Testing*

[![Portfolio](https://img.shields.io/badge/Portfolio-rajatmalik.online-0F4C81?style=flat-square)](https://rajatmalik.online)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/rajat-malik-a62876278)
[![HuggingFace](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/rajat5039)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:rajatmalik5039@gmail.com)

</div>

---

## About

Final-year **B.E. Computer Science (AI & ML)** student at Chandigarh University (Expected 2027, CGPA 7.62/10.0) and former **Python Developer Intern at EDSHODH LLP** (Jun 2025 – Dec 2025), where I built local-LLM Flask APIs (OAuth 2.0 + 100% on-device execution), an **MCP server** for automated email replies, end-to-end **LangChain** internal workflows, and GGUF/Ollama inference optimizations (**80% latency reduction: 2.0 s → 400 ms**).

I focus on building AI systems that hold up in real use: **multi-tenant isolation, GAAP double-entry billing ledgers, human-in-the-loop approval flows, and chaos/race/eval verification**.

---

## Featured Production AI Systems

| Project | Stack & Verified Engineering Proof | Links |
|---|---|---|
| **Nexus Workplace AI** | Live 6-microservice multi-tenant AI platform on AWS EC2 (**Go, Python, Elixir, React/TS, PostgreSQL, Qdrant, BigQuery**). Includes `bge-m3` Hybrid RAG + cross-encoder reranking, 5-provider LLM gateway (`gobreaker` pre-commit failover), and **`nexus-billing`** (GAAP double-entry ledger, idempotent Stripe webhooks, SHA-256 hash chaining, BigQuery WAL). Verified: **11/11 billing chaos tests** (**0 unbalanced ledgers**, **0 token discrepancies**), **6/6 gateway chaos & 5/5 evals**, **16/16 RAG unit & 6/6 evals** (**0 cross-tenant leakage**), **140/140 ExUnit tests**, green CI. | [Live](https://www.nexusainow.online) · [Repo](https://github.com/Rajat25022005/Nexus-chat) · [Audit Report](https://github.com/Rajat25022005/Nexus-chat/blob/master/docs/production_verification_report.md) |
| **Intelligent Mail Assistant (`nexus-mail`)** | 4,300+ LOC multi-tenant **Go** email triage & drafting service integrated with `Nexus-chat` (gRPC gateway & RAG, Redis events, A2UI v1.0 cards), Gmail OAuth 2.0 + Pub/Sub webhooks, Google Calendar FreeBusy, and **PostgreSQL Row-Level Security (RLS)**. Enforces draft-first **human approval gates**, prompt-injection detection, `[private]` RAG note redaction, and reply-loop guards. Passes `go test -race` across **13 tested packages**. | [Repo (7★)](https://github.com/Rajat25022005/Intelligent-Mail-Assistant) |
| **Companion** | Modular **19-crate Rust** autonomous agent runtime with structured task contracts, multi-tier memory, **MCP (JSON-RPC 2.0)** tool transport, policy-enforced capability guards, **HITL approval gates**, PII/secret redaction, live SSE web dashboard, and **SHA-256 hash-chained audit logs** (`/v1/audit/verify`). | [Repo](https://github.com/Rajat25022005/Companion) |
| **CodeMind** | Local **5-stage agentic pipeline** (with a **LangGraph** reasoning workflow) parsing git commits and PR diffs into a **Neo4j + Qdrant** knowledge graph with FastAPI WebSockets and a React/TypeScript UI. | [Repo](https://github.com/Rajat25022005/CodeMind) |
| **Prompt Guard v1** | Prompt-injection & jailbreak detection training and ONNX export pipeline on `microsoft/mdeberta-v3-base` across 16 safety datasets. | [Repo](https://github.com/Rajat25022005/prompt-guard-v1) |

---

## Independent ML Research

- **[think-in-silence](https://github.com/Rajat25022005/think-in-silence)** — Latent-space K-step reasoning architecture (Gemma-3-4B-it + JEPA objective, zero CoT tokens). Published [checkpoint](https://huggingface.co/rajat5039/think-in-silence) and [500K-pair multi-hop QA dataset (**17.6K+ downloads**)](https://huggingface.co/datasets/rajat5039/wiki-multihop-qa-500k) on HuggingFace.
- **[Silent-Bridge](https://github.com/Rajat25022005/Silent-Bridge)** & **[self-supervised-text-jepa](https://github.com/Rajat25022005/self-supervised-text-jepa)** — Bidirectional latent midpoint reasoning and text-domain JEPA implementations.

---

## Core Stack

- **Languages:** Python, Go, Rust, SQL (PostgreSQL / PLpgSQL), TypeScript, JavaScript, Elixir
- **AI & Agents:** LangGraph, LangChain, MCP (JSON-RPC 2.0), Hybrid RAG (BGE-M3 / Reranker), Multi-Model Routing, HITL Approval Flows, Prompt-Injection Guardrails, Ollama, GGUF Quantization
- **APIs, Data & Cloud:** REST, gRPC/Protobuf, OAuth 2.0, WebSockets/SSE, FastAPI, Flask, Stripe Webhooks, Gmail & Calendar APIs, PostgreSQL (RLS, Double-Entry Ledgers), BigQuery, Qdrant, Neo4j, Redis, Docker, Kubernetes, Terraform, GCP, AWS, GitHub Actions
