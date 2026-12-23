# Free deployment - Multi‑Omics Insight Platform

This puts the Docker Swarm stack on the internet for free: the containers run on a free server (Azure free services, Oracle Cloud or your own laptop), the database can be a managed Azure PostgreSQL, and Cloudflare (free account) gives it a public HTTPS link without opening any port.

```mermaid
flowchart LR
  V(["Visitor"]) -- HTTPS --> CF["Cloudflare (free)"]
  CF -- tunnel --> T["cloudflared service"]
  subgraph S["Free server: one-node Docker Swarm"]
    T --> A["app x2"]
    A --> D[("PostgreSQL + pgvector")]
    P["Prometheus"] --> A
    G["Grafana"] --> P
  end
  GH["GitHub Actions: deploy"] -- SSH --> S
```

## Where it can run for free

| Option | Cost | Good for | Notes |
|---|---|---|---|
| **Azure free services** (B2ats v2 VM + Azure Database for PostgreSQL B1ms) | free within the monthly free amounts | a link that stays up, with a managed database | The free VMs have about 1 GB of memory, so the database moves to Azure PostgreSQL and the stack runs in small-server mode (one API replica, optional extras off). `scripts/azure-create.sh` creates both. |
| **Oracle Cloud Always Free** (Ampere A1 VM, Ubuntu) | free | a bigger free server |  Up to 4 ARM cores and 24 GB memory in the free tier. The CI builds ARM and Intel images, so it runs there. Needs a card to sign up. |
| **Your own laptop (WSL + Docker)** | free | demos, interviews | Online only while the laptop is on. Same steps, run on the laptop. |
| **Play with Docker** (labs.play-with-docker.com) | free | trying Swarm | Sessions end after 4 hours. |
| Cloudflare Containers | $5/month Workers Paid plan | - | Not Docker Swarm, and not on the free plan. **The free Cloudflare plan cannot run these containers**; here it provides the tunnel, the link, HTTPS and protection. |

## Azure (free services)

1. **Repository.** Push it from the hub (Push to GitHub); the ci workflow publishes the image.
2. **Create the resources.** Open Azure Cloud Shell (the `>_` icon in the portal), upload `scripts/azure-create.sh` and run `DB_PASSWORD='Long-Random-Pass-123' bash azure-create.sh uksouth`. For your first project it creates the shared VM and PostgreSQL server (with pgvector allowed); for later projects it reuses them and only adds a database. It prints every value you need. If the VM size is not offered in that region, try another region or `VM_SIZE=Standard_B2pts_v2` (ARM, also in the free list).
3. **Set up the VM (first project only).** `ssh azureuser@<ip>`, upload `scripts/setup-free-vm.sh`, run `bash setup-free-vm.sh` twice. It also adds swap, which a 1 GB VM needs.
4. **Search and events (optional, free on Aiven).** At console.aiven.io create (once, shared by all projects) a free **OpenSearch** service and a free **Valkey** service. Copy each one's *Service URI* from its Overview page: OpenSearch looks like `https://avnadmin:…@….aivencloud.com:12345`, Valkey like `rediss://default:…@….aivencloud.com:12345`. Each project uses its own index (`multi-omics-insight-platform`) and stream (`multi-omics-insight-platform:events`), so they never mix.
5. **GitHub.** Secrets: `SWARM_HOST`, `SWARM_USER` (`azureuser`), `SWARM_SSH_KEY`, `EXTERNAL_DATABASE_URL` (printed by the script), `LLM_API_KEY`, `GRAFANA_PASSWORD`, `DOCS_TOKEN` (any long random text: it lets `make seed` add documents), and if you made them `SEARCH_URL` and `STREAM_URL`. Variable: `SMALL_SERVER` = `1`. With `SEARCH_URL` set no Elasticsearch container runs; with `STREAM_URL` set no Kafka container runs and a small `worker` service reads the stream instead.
6. **Deploy.** Actions > deploy > Run workflow. The database table is created on the first run, and the run summary shows the public Cloudflare link.
6b. **Live link in the hub.** After each deploy the server reports its public link to the Agents Hub, and re-checks it every 5 minutes, so the current link shows under the hub's **Push to GitHub** button. Pushing from the hub sets this up (it adds the `HUB_DEPLOY_TOKEN` secret). For a fixed link, add the secret `PUBLIC_URL` (e.g. `https://multi-omics-insight-platform.your-domain.com`) next to `CLOUDFLARE_TUNNEL_TOKEN`.
7. **Check.** Open `<link>/health`: it lists `search` (`opensearch` or `vector-store`) and `events` (`valkey-stream` or `off`). Add a document (`make seed`, or `POST /documents`), then try `<link>/search?q=…`. On the VM: `docker service logs multi-omics-insight-platform_worker` shows each event the worker handled.
8. **Watch the cost.** Keep to one VM of each free size and the one B1ms server; check Cost Management in the portal.

### Where each tool of this project runs

| Tool | Where | On the free Azure setup |
|---|---|---|
| Docker | inside the app container on the free VM | yes |
| Kubernetes | replaced by Docker Swarm here (AKS nodes are not free) | Swarm instead |
| vLLM | needs a GPU server (not free); use an LLM API instead | no (set to 0 replicas) |
| Elasticsearch | Aiven for OpenSearch, free tier (SEARCH_URL) | yes, outside the VM |
| PostgreSQL | Azure Database for PostgreSQL (B1ms, free amount) | yes |
| pgvector | Azure Database for PostgreSQL (B1ms, free amount) | yes |
| OpenTelemetry | inside the app, or add it as a service | check its memory use |
| Prometheus | Docker Swarm on the free VM | yes (MONITORING_REPLICAS=0 to save memory) |
| Grafana | Docker Swarm on the free VM | yes (MONITORING_REPLICAS=0 to save memory) |
| Git | inside the app, or add it as a service | check its memory use |
| Bitbucket | inside the app, or add it as a service | check its memory use |
| Jenkins | replaced by GitHub Actions | GitHub Actions instead |
| public link | Cloudflare Tunnel (free) | yes |

### Several projects on one server

Only the projects you deploy are hosted: nothing runs until you press **Run workflow** in a repository (or set its AUTO_DEPLOY variable). Every project you deploy becomes its own stack on the same swarm, with its own networks, volumes, secrets (`<project>_...`), database and Cloudflare link, so they never mix. A 1 GB VM holds about two projects in small-server mode; for a third, leave out the extra monitoring with the repository variable `MONITORING_REPLICAS` = `0`, or stop one: `docker stack rm <project>`. See what runs: `docker stack ls`.

### When the free period ends, or moving to another Azure account

- **What ends:** the free VM hours and the free PostgreSQL B1ms are monthly amounts of the free services, and the PostgreSQL one lasts 12 months. Anything still running after its free amount or period is billed at pay-as-you-go rates. A free account that is not upgraded is disabled after its trial, and its resources stop. Check *Cost Management* and set a budget alert so nothing surprises you.
- **Nothing is lost:** the code, the stack and the deploy workflow live in GitHub. Only the database content lives in Azure.
- **Move:** 1) back up each database: `docker run --rm pgvector/pgvector:pg16 pg_dump "$OLD_URL" > multi-omics-insight-platform.sql`; 2) in the new account run `azure-create.sh` again; 3) restore: `docker run --rm -i pgvector/pgvector:pg16 psql "$NEW_URL" < multi-omics-insight-platform.sql` (or just re-run `make seed`, which reloads the sample documents); 4) update the `SWARM_HOST`, `SWARM_SSH_KEY` and `EXTERNAL_DATABASE_URL` secrets; 5) run the deploy workflow. A named Cloudflare tunnel keeps the same link; a quick tunnel gets a new one. 6) Delete the old resources: `az group delete -n free-swarm-rg`.

> Elasticsearch runs on Aiven OpenSearch (SEARCH_URL). Without those secrets, small-server mode simply leaves them out.

## Other servers (Oracle Cloud, your laptop)

1. **Repository.** Push it from the hub (Push to GitHub). The ci workflow tests it and publishes the image to GitHub Packages (`ghcr.io/kayodekosi/multi-omics-insight-platform`).
2. **Server.** Create an Oracle Cloud Always Free VM: shape *VM.Standard.A1.Flex* (2 cores, 12 GB is plenty), image *Ubuntu 24.04*, and save the SSH key it offers. Keep only SSH open: the tunnel needs no open ports.
3. **Set it up.** Connect (`ssh -i key.pem ubuntu@<server-ip>`), copy `scripts/setup-free-vm.sh` there and run `bash setup-free-vm.sh` twice (the first run installs Docker).
4. **Secrets.** On GitHub: Settings > Secrets and variables > Actions > New repository secret. Add `SWARM_HOST` (server IP), `SWARM_USER` (`ubuntu`), `SWARM_SSH_KEY` (the whole private key file), `LLM_API_KEY`, `POSTGRES_PASSWORD`, `GRAFANA_PASSWORD`. Free servers have no GPU, so also add `LLM_BASE_URL` = `https://openrouter.ai/api/v1` and `LLM_MODEL` (for example `openai/gpt-4o-mini`); the vLLM service is set to 0 replicas.
5. **Deploy.** Actions > deploy > Run workflow. The run summary shows the public link.
6. **Fixed link (optional).** With a domain on your free Cloudflare account: Zero Trust > Networks > Tunnels > Create a tunnel (Cloudflared), copy the token into the `CLOUDFLARE_TUNNEL_TOKEN` secret, and add a public hostname (for example `multi-omics-insight-platform.your-domain.com`) pointing to `http://app:8000`. Run the workflow again. Without a domain you get a quick-tunnel link (`https://<words>.trycloudflare.com`) that changes on restart.
7. **Check.** Open the link, `/health` and `/docs`. On the server: `docker stack services multi-omics-insight-platform` (every line should show 1/1 or 2/2).

## Updates and rollback

- Every push to `main` builds a new image. Run the deploy workflow again, or set the repository variable `AUTO_DEPLOY` = `true` to deploy automatically after ci passes.
- Updates roll out one replica at a time (start-first) and roll back by themselves if the new version fails. Manual rollback: `docker service rollback multi-omics-insight-platform_app`.
- Stop everything: `docker stack rm multi-omics-insight-platform` (the database volume is kept).

## Without GitHub Actions

```bash
git clone <your repository> && cd multi-omics-insight-platform
export LLM_API_KEY=... GRAFANA_PASSWORD=... POSTGRES_PASSWORD=...   # or EXTERNAL_DATABASE_URL=... SMALL_SERVER=1 on Azure
export TUNNEL=quick          # or: export CLOUDFLARE_TUNNEL_TOKEN=... for a fixed link
./scripts/deploy-swarm.sh
```
