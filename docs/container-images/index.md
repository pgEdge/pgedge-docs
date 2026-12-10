# pgEdge Container Registry

pgEdge publishes container images to the GitHub Container Registry 
(GHCR) for deploying pgEdge components in containerized environments.
To review the available pgEdge container images, visit the pgEdge
GitHub Container Registry at:

[github.com/orgs/pgEdge/packages](https://github.com/orgs/pgEdge/packages?visibility=public)

All pgEdge container images follow security best practices:

- Images run as unprivileged users for non-root execution.
- Rocky Linux 9 (database images) and Red Hat UBI 9 (AI Toolkit images) serve as enterprise base images.
- Final images contain only runtime dependencies through multi-stage builds.
- pgEdge rebuilds images regularly to include security patches.


## Authentication

You can pull public images without authentication. To avoid rate
limits, authenticate with a GitHub Personal Access Token
(PAT):

```bash
echo $GITHUB_TOKEN | docker login ghcr.io -u YOUR_USERNAME --password-stdin
```

Your PAT needs the `read:packages` scope to pull images.

## Available Images

Select from the pgEdge images listed below for your containerized deployments.

### Postgres

| Image | Description | Source |
|-------|-------------|--------|
| `ghcr.io/pgedge/pgedge-postgres` | pgEdge Enterprise PostgreSQL with extensions pre-installed | [pgEdge/postgres-images](https://github.com/pgEdge/postgres-images) |

### Control Plane

| Image | Description | Source |
|-------|-------------|--------|
| `ghcr.io/pgedge/control-plane` | Orchestration and management control plane | [pgEdge/control-plane](https://github.com/pgEdge/control-plane) |

### Kubernetes

| Image | Description | Source |
|-------|-------------|--------|
| `ghcr.io/pgedge/cloudnative-pg` | CloudNativePG operator for Kubernetes deployments | [pgEdge/pgedge-cnpg-dist](https://github.com/pgEdge/pgedge-cnpg-dist) |
| `ghcr.io/pgedge/plugin-barman-cloud` | Barman Cloud backup plugin | [pgEdge/pgedge-cnpg-dist](https://github.com/pgEdge/pgedge-cnpg-dist) |
| `ghcr.io/pgedge/plugin-barman-cloud-sidecar` | Barman Cloud backup sidecar | [pgEdge/pgedge-cnpg-dist](https://github.com/pgEdge/pgedge-cnpg-dist) |
| `ghcr.io/pgedge/pgedge-helm-utils` | pgEdge Helm utility image containing spock configuration scripts | [pgEdge/pgedge-helm](https://github.com/pgEdge/pgedge-helm) |

### AI Toolkit

| Image | Description | Source |
|-------|-------------|--------|
| `ghcr.io/pgedge/postgres-mcp` | MCP server with PostgreSQL tools for AI agents | [pgEdge/pgedge-postgres-mcp](https://github.com/pgEdge/pgedge-postgres-mcp) |
| `ghcr.io/pgedge/nla-web` | Natural Language Agent web UI | [pgEdge/pgedge-postgres-mcp](https://github.com/pgEdge/pgedge-postgres-mcp) |
| `ghcr.io/pgedge/nla-cli` | Natural Language Agent command-line client | [pgEdge/pgedge-postgres-mcp](https://github.com/pgEdge/pgedge-postgres-mcp) |
| `ghcr.io/pgedge/rag-server` | RAG (Retrieval-Augmented Generation) server | [pgEdge/pgedge-rag-server](https://github.com/pgEdge/pgedge-rag-server) |
| `ghcr.io/pgedge/ai-dba-server` | pgEdge AI DBA Workbench server | [pgEdge/ai-dba-workbench](https://github.com/pgEdge/ai-dba-workbench) |
| `ghcr.io/pgedge/ai-dba-client` | pgEdge AI DBA Workbench client | [pgEdge/ai-dba-workbench](https://github.com/pgEdge/ai-dba-workbench) |
| `ghcr.io/pgedge/ai-dba-collector` | pgEdge AI DBA Workbench metrics collector | [pgEdge/ai-dba-workbench](https://github.com/pgEdge/ai-dba-workbench) |
| `ghcr.io/pgedge/ai-dba-alerter` | pgEdge AI DBA Workbench alerting service | [pgEdge/ai-dba-workbench](https://github.com/pgEdge/ai-dba-workbench) |

### Tools

| Image | Description | Source |
|-------|-------------|--------|
| `ghcr.io/pgedge/ace` | Active Consistency Engine for distributed PostgreSQL | [pgEdge/ace](https://github.com/pgEdge/ace) |
| `ghcr.io/pgedge/postgrest` | pgEdge build of PostgREST, a RESTful API server for PostgreSQL | [PostgREST/postgrest](https://github.com/PostgREST/postgrest) |
| `ghcr.io/pgedge/radar-analyst` | pgEdge Radar Analyst, which analyzes Radar diagnostic archives | [pgEdge/radar-analyst](https://github.com/pgEdge/radar-analyst) |
