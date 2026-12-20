# How it works

Step 1: User uploads data files. CSV or FASTQ files for gene expression, protein levels, and clinical tables are sent to the platform.
Step 2: Data validation step. The system checks formats and reports any missing columns.
Step 3: Data indexing. Validated data are stored in Elasticsearch for text and PostgreSQL/pgvector for numeric vectors.
Step 4: LLM query processing. A user‑written question is sent to the vLLM server, which retrieves relevant records and generates an answer.
Step 5: Dashboard rendering. The answer and supporting plots are shown in a web UI built with standard chart libraries.

Tools: Docker, Kubernetes, vLLM, Elasticsearch, PostgreSQL, pgvector, OpenTelemetry, Prometheus, Grafana, Git, Bitbucket, Jenkins.
