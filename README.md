<div align="center">
  <a href="https://rajatmalik.online/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
      <img alt="Rajat Malik — AI Systems &amp; ML Research Engineer" src="./assets/banner-dark.svg" width="100%" />
    </picture>
  </a>

  <br /><br />

  <a href="https://rajatmalik.online/"><img src="https://img.shields.io/badge/Portfolio-rajatmalik.online-141413?style=flat-square&logo=vercel&logoColor=f0ede6&labelColor=2c2a27" alt="Portfolio" /></a>
  <a href="https://huggingface.co/rajat5039"><img src="https://img.shields.io/badge/Hugging%20Face-rajat5039-141413?style=flat-square&logo=huggingface&logoColor=FFD21E&labelColor=2c2a27" alt="Hugging Face" /></a>
  <a href="https://www.linkedin.com/in/rajat-malik-a62876278"><img src="https://img.shields.io/badge/LinkedIn-Rajat%20Malik-141413?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2YwZWRlNiI+PHBhdGggZD0iTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOSAxLjYzNy0xLjg1IDMuMzcxLTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2MtMS4xNDQgMC0yLjA2My0uOTI2LTIuMDYzLTIuMDY1IDAtMS4xMzguOTItMi4wNjMgMi4wNjMtMi4wNjMgMS4xNCAwIDIuMDY0LjkyNSAyLjA2NCAyLjA2MyAwIDEuMTM5LS45MjUgMi4wNjUtMi4wNjQgMi4wNjV6bTEuNzg3IDEzLjAxOUgzLjU1NVY5aDMuNTY5djExLjQ1MnpNMjIuMjI1IDBIMi43NzFDMS4yNDIgMCAwIDEuMjI5IDAgMi43NDV2MTguNTA5QzAgMjIuNzcgMS4yNDIgMjQgMi43NzEgMjRoMTkuNDUxQzIzLjc1NSAyNCAyNCAyMi43NyAyNCAyMS4yNTVWMi43NDVDMjQgMS4yMjkgMjMuNzU1IDAgMjIuMjI1IDB6Ii8+PC9zdmc%2B&labelColor=2c2a27" alt="LinkedIn" /></a>
  <a href="mailto:rajatmalik5039@gmail.com"><img src="https://img.shields.io/badge/Email-rajatmalik5039%40gmail.com-141413?style=flat-square&logo=gmail&logoColor=f0ede6&labelColor=2c2a27" alt="Email" /></a>
  <a href="https://www.nexusainow.online/"><img src="https://img.shields.io/badge/Live%20Platform-nexusainow.online-141413?style=flat-square&logo=statuspage&logoColor=34d399&labelColor=2c2a27" alt="Nexus Live" /></a>
</div>

<br />

Final-year B.E. Computer Science (AI & ML) student at **Chandigarh University ('27)** · **Ex-Python Developer Intern at EDSHODH LLP**.  
I work across two connected layers: **hybrid-attention & latent-reasoning architectures in PyTorch**, and **production multi-tenant AI platforms, Rust agent runtimes, and double-entry billing backends in Go, Rust, Python, and SQL**.

---

### ML Architecture & Open Research

| Artifact | Focus | Verified Results | Links |
| :--- | :--- | :--- | :--- |
| **[`kda-engram-220m`](https://github.com/Rajat25022005/kda-engram-220m)** | `225.86M` active / `575.90M` total **3:1 Kimi Delta Attention + Global NoPE GQA + DeepSeek Engram** LM trained end-to-end across `2K → 8K → 16K` contexts | **`-20.3%` PPL** vs. matched dense RoPE GQA · **`27/27` (`100%`)** 16K NIAH · **`73.7%` KV-cache savings** · native Apple M2 (`37–71 tok/s`) | [Code](https://github.com/Rajat25022005/kda-engram-220m) · [HF Weights](https://huggingface.co/rajat5039/kda-engram-220m) · [Report](https://github.com/Rajat25022005/kda-engram-220m/blob/main/eval/full_run_report.md) |
| **[`think-in-silence`](https://github.com/Rajat25022005/think-in-silence)** | Latent-space reasoning via recurrent cross-attention (`K` thought steps) trained with an EMA JEPA objective — no CoT tokens, no RL | Scales from `0.2%` (`K=0`) to **`50.4%` R@1** (`K=4`) and **`0.594` ROUGE-1** (`K=8`) on the same checkpoint | [Code](https://github.com/Rajat25022005/think-in-silence) · [HF Model](https://huggingface.co/rajat5039/think-in-silence) |
| **[`wiki-multihop-qa-500k`](https://huggingface.co/datasets/rajat5039/wiki-multihop-qa-500k)** | `500K` synthetic multi-hop QA pairs (`~95%` multi-hop after 8-stage filtering & Jaccard dedup) built from 500K Wikipedia articles | **`18.8K+` downloads** on Hugging Face · CC BY 4.0 · Parquet + Croissant ready | [HF Dataset](https://huggingface.co/datasets/rajat5039/wiki-multihop-qa-500k) |
| **[`prompt-guard-v1`](https://github.com/Rajat25022005/prompt-guard-v1)** | 3-class (`BENIGN` / `INJECTION` / `JAILBREAK`) prompt-injection & jailbreak classifier fine-tuned from `microsoft/mdeberta-v3-base` | Trained across **16 merged safety datasets** with deterministic ONNX export pipeline | [Code](https://github.com/Rajat25022005/prompt-guard-v1) |

> **Ongoing explorations:** [`Silent-Bridge`](https://github.com/Rajat25022005/Silent-Bridge) (bidirectional latent proof-midpoint reasoning) · [`hybrid-moe-7b`](https://github.com/Rajat25022005/hybrid-moe-7b) (7B / 1.7B active Mamba2 + sparse attention MoE) · [`self-supervised-text-jepa`](https://github.com/Rajat25022005/self-supervised-text-jepa) (embedding-space JEPA for text).

---

### Production AI Systems & Agent Infrastructure

| System | Stack | Architecture & Verification | Links |
| :--- | :--- | :--- | :--- |
| **[`Nexus Workplace AI`](https://github.com/Rajat25022005/Nexus-chat)** | `Go` `Python` `Elixir` `React/TS` `PostgreSQL` `Qdrant` `BigQuery` `AWS` | Live 6-microservice multi-tenant AI platform: Hybrid RAG (`bge-m3` + cross-encoder reranking), 5-provider LLM gateway with circuit breakers, and `nexus-billing` GAAP double-entry Stripe ledger (**`11/11` billing chaos tests · `0` unbalanced ledgers · `140/140` ExUnit tests**) | [Code](https://github.com/Rajat25022005/Nexus-chat) · [Live](https://www.nexusainow.online/) · [Audit](https://github.com/Rajat25022005/Nexus-chat/blob/master/docs/production_verification_report.md) |
| **[`Intelligent Mail Assistant`](https://github.com/Rajat25022005/Intelligent-Mail-Assistant)** | `Go` `PostgreSQL RLS` `gRPC/Buf` `Redis` `Gmail & Calendar APIs` `OAuth 2.0` | Multi-tenant Go email triage & drafting microservice (`nexus-mail`) with Gmail Pub/Sub webhooks, Calendar FreeBusy scheduling, draft-first HITL approval, prompt-injection isolation, private RAG redaction & reply-loop guards (**passes `go test -race` across 13 packages**) | [Code](https://github.com/Rajat25022005/Intelligent-Mail-Assistant) |
| **[`Companion`](https://github.com/Rajat25022005/Companion)** | `Rust (19 Crates)` `Axum` `PostgreSQL` `MCP (JSON-RPC 2.0)` `SSE` | Deterministic autonomous agent runtime with strict task contracts, 7-tier hierarchical memory, MCP tool transport, policy capability guards, HITL approval UI, PII/secret redaction, and SHA-256 hash-chained audit log (`/v1/audit/verify`) | [Code](https://github.com/Rajat25022005/Companion) |
| **[`CodeMind`](https://github.com/Rajat25022005/CodeMind)** | `Python` `FastAPI` `LangGraph` `Neo4j` `Qdrant` `Ollama` `React/TS` | Local 5-stage codebase memory engine that indexes git commits & PR diffs into a temporal Neo4j + Qdrant knowledge graph so engineers can trace *why* code changed | [Code](https://github.com/Rajat25022005/CodeMind) |

---

### Experience

**Python Developer Intern — EDSHODH LLP** · `Jun 2025 – Dec 2025`
- Owned an internal **LangChain** automation pipeline from workflow design through evaluation and production rollout.
- Exposed an automated email reply service as an **MCP (Model Context Protocol) server** for programmatic agent and tool invocation.
- Built on-device **Flask REST APIs** with OAuth 2.0 and audit logging for sensitive client data; cut local LLM inference latency by **80% (`2.0 s → 400 ms`)** via GGUF quantization and Ollama.

---

### Core Stack

<p>
  <strong>Languages</strong><br />
  <img src="https://img.shields.io/badge/Python-141413?style=flat-square&logo=python&logoColor=3776AB" alt="Python" />
  <img src="https://img.shields.io/badge/Go-141413?style=flat-square&logo=go&logoColor=00ADD8" alt="Go" />
  <img src="https://img.shields.io/badge/Rust-141413?style=flat-square&logo=rust&logoColor=f0ede6" alt="Rust" />
  <img src="https://img.shields.io/badge/SQL_(PostgreSQL)-141413?style=flat-square&logo=postgresql&logoColor=4169E1" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/TypeScript-141413?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Elixir-141413?style=flat-square&logo=elixir&logoColor=9B72CF" alt="Elixir" />
</p>

<p>
  <strong>ML Research &amp; AI Systems</strong><br />
  <img src="https://img.shields.io/badge/PyTorch-141413?style=flat-square&logo=pytorch&logoColor=EE4C2C" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Hugging_Face-141413?style=flat-square&logo=huggingface&logoColor=FFD21E" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/ONNX-141413?style=flat-square&logo=onnx&logoColor=f0ede6" alt="ONNX" />
  <img src="https://img.shields.io/badge/LangGraph-141413?style=flat-square&logo=langchain&logoColor=34d399" alt="LangGraph" />
  <img src="https://img.shields.io/badge/MCP_(JSON--RPC)-141413?style=flat-square&logo=anthropic&logoColor=f0ede6" alt="MCP" />
  <img src="https://img.shields.io/badge/Ollama_%2F_GGUF-141413?style=flat-square&logo=ollama&logoColor=f0ede6" alt="Ollama" />
  <img src="https://img.shields.io/badge/Hybrid_RAG-141413?style=flat-square&logoColor=f0ede6" alt="Hybrid RAG" />
</p>

<p>
  <strong>Distributed Systems &amp; Cloud</strong><br />
  <img src="https://img.shields.io/badge/gRPC_/_Protobuf-141413?style=flat-square&logo=googlecloud&logoColor=4285F4" alt="gRPC" />
  <img src="https://img.shields.io/badge/FastAPI-141413?style=flat-square&logo=fastapi&logoColor=009688" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Qdrant-141413?style=flat-square&logoColor=f0ede6" alt="Qdrant" />
  <img src="https://img.shields.io/badge/Neo4j-141413?style=flat-square&logo=neo4j&logoColor=4581C3" alt="Neo4j" />
  <img src="https://img.shields.io/badge/Redis-141413?style=flat-square&logo=redis&logoColor=FF4438" alt="Redis" />
  <img src="https://img.shields.io/badge/BigQuery-141413?style=flat-square&logo=googlebigquery&logoColor=669DF6" alt="BigQuery" />
  <img src="https://img.shields.io/badge/Docker-141413?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker" />
  <img src="https://img.shields.io/badge/Kubernetes-141413?style=flat-square&logo=kubernetes&logoColor=326CE5" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/AWS_%2F_GCP-141413?style=flat-square&logo=googlecloud&logoColor=4285F4" alt="AWS and GCP" />
</p>
