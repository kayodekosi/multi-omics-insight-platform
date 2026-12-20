# Build plan

Step 1: Set up repository. Create a Git repo and add Dockerfiles; use Git and Bitbucket for version control.
Step 2: Containerize services. Build Docker images for the data ingest service, the vLLM model server, and the dashboard; test with Docker Compose.
Step 3: Deploy to Kubernetes. Write Helm charts to run each container in a K8s cluster; verify pods start and are reachable.
Step 4: Configure retrieval back‑ends. Deploy Elasticsearch and PostgreSQL with pgvector extensions; load sample omics datasets and run simple queries.
Step 5: Integrate LLM serving. Run vLLM on GPU nodes, connect it to the retrieval layer, and test a basic prompt.
Step 6: Add observability. Enable OpenTelemetry in all services, push metrics to Prometheus, and create Grafana dashboards for latency and error rates.
Step 7: Implement safety guards. Add prompt checks that force the model to say "I don't know" when asked about unsupported topics; log refusals.
Step 8: Run end‑to‑end test. Upload a small multi‑omics package, ask a scientific question, and confirm the dashboard shows a coherent answer and chart.

Risks and checks: Data privacy breach – run all services in a VPC and encrypt storage; verify with security scans. Model hallucination – enforce grounded generation and refusal rules; monitor answer confidence. Scaling bottleneck – stress test with synthetic data and adjust GPU allocation; watch Prometheus alerts.
Success targets: All services start automatically after a fresh cluster provision. A user can upload a sample dataset and receive a correct answer within 10 seconds. Observability dashboards show latency under defined SLO thresholds.
