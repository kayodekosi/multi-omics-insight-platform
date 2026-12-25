# Multi‑Omics Insight Platform

> Turn complex biology data into clear, AI‑driven answers.

**Status: proposed project - starter code.** This repository is the foundation of a planned project. The service already runs end to end, but it is an early version: it is not a finished product and claims no users or results.

**Start here: [docs/GUIDE.md](docs/GUIDE.md)** - a step-by-step guide with pictures: run it on your PC, change it, put it online, open its links and monitoring.

## What it does

The platform lets scientists upload gene, protein, and patient data in one place. An LLM reads the combined data and produces plain‑language insights and visual charts. Researchers can explore patterns without writing code. The result is a single dashboard that shows what the data mean for their experiments.

**Problem.** Biomedical labs must juggle many data types and lack tools that connect them with AI. This makes discovery slow and error‑prone.

**Solution.** Provide a unified, containerized service that merges omics data, runs an LLM, and displays results in an interactive dashboard.

**Who it is for.** Biomedical researchers and bioinformaticians working with transcriptomics, proteomics, and clinical metadata.

## How a request flows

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

## Architecture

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

More detail, including the request sequence: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Quick start (local, Docker Compose)

```bash
cp .env.example .env        # set LLM_BASE_URL, LLM_API_KEY and LLM_MODEL
make up                     # or: docker compose up -d --build
make seed                   # load the sample documents
curl -s localhost:8000/health
curl -s -X POST localhost:8000/ask -H 'content-type: application/json' -d '{"question": "Explain Multi‑Omics Insight Platform in simple words"}'
```

- Web UI: http://localhost:8000  ·  API docs: http://localhost:8000/docs
- Prometheus: http://localhost:9090  ·  Grafana: http://localhost:3000 (admin / the GRAFANA_PASSWORD in .env)

With no LLM configured the API still runs: `/ask` returns the retrieved passages and says the model is not set up.

## Production (Docker Swarm)

```bash
docker swarm init                       # once, on the manager node
export LLM_API_KEY=... POSTGRES_PASSWORD=... GRAFANA_PASSWORD=...
./scripts/deploy-swarm.sh              # creates the secrets and runs: docker stack deploy -c docker-stack.yml multi-omics-insight-platform
```

The stack runs 2 API replicas with rolling, start-first updates, keeps passwords in Swarm secrets, and pins the database to a node labelled `db=true`. See [docs/OPERATIONS.md](docs/OPERATIONS.md).

## Free deployment (Docker Swarm + Cloudflare Tunnel)

Run the stack on a free server (Azure free services with Azure PostgreSQL, Oracle Cloud Always Free, or your own laptop) and publish it through a free Cloudflare Tunnel: create the Azure resources with `scripts/azure-create.sh` (or set up any Ubuntu server with `scripts/setup-free-vm.sh`), add the secrets, then run **Actions > deploy**. Step by step: [docs/DEPLOY_FREE.md](docs/DEPLOY_FREE.md).

## Repository layout

```
app/                FastAPI service (API, guardrails, retrieval, search, events, LLM client, metrics)
worker/             event consumer (Valkey stream, consumer group)
app/prompt.txt      system prompt of the assistant
web/index.html      small chat UI served at /
db/init.sql         pgvector schema
ingest/             loads documents into the store
data/               sample documents
eval/               evaluation questions and runner
tests/              unit tests (pytest)
monitoring/         Prometheus config, Grafana datasource and dashboard
docker-compose.yml  local stack
docker-stack.yml    Docker Swarm stack
deploy/             Cloudflare Tunnel stack files (named or quick link)
scripts/            deploy-swarm.sh, azure-create.sh, setup-free-vm.sh, tunnel-url.sh, report-link.sh
.github/workflows/  ci (tests, image for Intel + ARM) and deploy (to your swarm over SSH)
docs/               architecture, build plan, operations, security, evaluation
```

## Build plan

- [ ] **1. Set up repository** - Create a Git repo and add Dockerfiles; use Git and Bitbucket for version control.
- [ ] **2. Containerize services** - Build Docker images for the data ingest service, the vLLM model server, and the dashboard; test with Docker Compose.
- [ ] **3. Deploy to Kubernetes** - Write Helm charts to run each container in a K8s cluster; verify pods start and are reachable.
- [ ] **4. Configure retrieval back‑ends** - Deploy Elasticsearch and PostgreSQL with pgvector extensions; load sample omics datasets and run simple queries.
- [ ] **5. Integrate LLM serving** - Run vLLM on GPU nodes, connect it to the retrieval layer, and test a basic prompt.
- [ ] **6. Add observability** - Enable OpenTelemetry in all services, push metrics to Prometheus, and create Grafana dashboards for latency and error rates.
- [ ] **7. Implement safety guards** - Add prompt checks that force the model to say "I don't know" when asked about unsupported topics; log refusals.
- [ ] **8. Run end‑to‑end test** - Upload a small multi‑omics package, ask a scientific question, and confirm the dashboard shows a coherent answer and chart.

## Planned tools

Docker · Kubernetes · vLLM · Elasticsearch · PostgreSQL · pgvector · OpenTelemetry · Prometheus · Grafana · Git · Bitbucket · Jenkins

## Risks and checks

- Data privacy breach – run all services in a VPC and encrypt storage; verify with security scans.,- Model hallucination – enforce grounded generation and refusal rules; monitor answer confidence.,- Scaling bottleneck – stress test with synthetic data and adjust GPU allocation; watch Prometheus alerts.

## Success targets

- All services start automatically after a fresh cluster provision.,- A user can upload a sample dataset and receive a correct answer within 10 seconds.,- Observability dashboards show latency under defined SLO thresholds.

## Try asking

- Explain Multi‑Omics Insight Platform in simple words,- How would Multi‑Omics Insight Platform work for the organisation, step by step?,- Which tools would you use to build Multi‑Omics Insight Platform, and why?,- How would you test that Multi‑Omics Insight Platform works well?

## Configuration

| Variable | Purpose | Default |
|---|---|---|
| `LLM_BASE_URL` | OpenAI-compatible endpoint (vLLM, OpenRouter, OpenAI, Azure OpenAI...) | empty = no LLM |
| `LLM_MODEL` | model name | `gpt-4o-mini` |
| `LLM_API_KEY` | API key (in Swarm: the `llm_api_key` secret) | empty |
| `DATABASE_URL` | PostgreSQL with pgvector | in-memory store if empty |
| `STRICT_GROUNDING` | refuse when nothing relevant is retrieved | `true` |
| `DOCS_TOKEN` | token for `POST /documents` | empty = endpoint off |
| `SEARCH_URL` | OpenSearch / Elasticsearch URI (e.g. Aiven for OpenSearch) for `/search` | empty = vector store |
| `STREAM_URL` | Valkey / Redis URI (e.g. Aiven for Valkey) for events, read by `worker/` | empty = events off |

## Copyright

Copyright (c) 2026 Kayode Okosi. Released under the MIT License (see LICENSE).
