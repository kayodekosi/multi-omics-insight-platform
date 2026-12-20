# Architecture - Multi‑Omics Insight Platform

## Components

```mermaid
flowchart LR
  U(["User / client"]) --> A["app: FastAPI API + web UI"]
  A --> G["Guardrails"]
  A --> DB[("PostgreSQL + pgvector")]
  A --> L["LLM endpoint (vLLM)"]
  P["Prometheus"] -- scrapes /metrics --> A
  GR["Grafana"] --> P
  A --> ES[("Elasticsearch")]
  A -- traces --> O["OpenTelemetry collector"]
```

- **app** (FastAPI): `/ask`, `/documents`, `/health`, `/metrics` and the web UI. Stateless, so Swarm can run several replicas.
- **Guardrails** (`app/guardrails.py`): input length and prompt-injection checks before the model; grounding and empty-answer checks after it.
- **Retriever** (`app/retrieval.py`): stores passages with a 256-dimension embedding in PostgreSQL + pgvector (or in memory for tests). The built-in hashing embedder needs no external service; swap in a real embedding model for production quality.
- **LLM client** (`app/llm.py`): any OpenAI-compatible chat endpoint, including the optional vLLM service (GPU profile).
- **Monitoring**: Prometheus scrapes `/metrics`; Grafana ships with a dashboard for request rate, latency and refusals.
- **Elasticsearch**: full-text search over the same documents (keyword side of hybrid search).
- **OpenTelemetry collector**: receives traces from the app.

## Request flow

```mermaid
flowchart TD
  S0["1. User uploads data files"]
  S0 --> S1
  S1["2. Data validation step"]
  S1 --> S2
  S2["3. Data indexing"]
  S2 --> S3
  S3["4. LLM query processing"]
  S3 --> S4
  S4["5. Dashboard rendering"]
```

1. **User uploads data files** - CSV or FASTQ files for gene expression, protein levels, and clinical tables are sent to the platform.
2. **Data validation step** - The system checks formats and reports any missing columns.
3. **Data indexing** - Validated data are stored in Elasticsearch for text and PostgreSQL/pgvector for numeric vectors.
4. **LLM query processing** - A user‑written question is sent to the vLLM server, which retrieves relevant records and generates an answer.
5. **Dashboard rendering** - The answer and supporting plots are shown in a web UI built with standard chart libraries.

## Request sequence

```mermaid
sequenceDiagram
  participant U as User
  participant A as API
  participant G as Guardrails
  participant R as Retriever (pgvector)
  participant L as LLM
  U->>A: POST /ask {question}
  A->>G: check_input()
  alt unsafe or out of scope
    G-->>A: refuse
    A-->>U: refusal (logged)
  else allowed
    A->>R: search(question, k)
    R-->>A: top-k passages
    A->>L: system prompt + passages + question
    L-->>A: draft answer
    A->>G: check_output()
    A-->>U: answer + sources
  end
```

## Kubernetes

The proposal mentions Kubernetes. The Swarm stack maps directly: each service becomes a Deployment (app with 2 replicas and a readiness probe on /health), the database a StatefulSet with a PersistentVolumeClaim, Swarm secrets become Kubernetes Secrets, and Prometheus scrapes the app Service. Start with Swarm, then convert with Helm when the cluster is ready.

---
Copyright (c) 2026 Kayode Okosi.
