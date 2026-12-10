---
hide:
  - toc
  - navigation
---

<style>
/* Hero Section */
.hero-section {
  text-align: center;
  padding: 0.5rem 0 1rem;
  max-width: 1100px;
  margin: 0 auto;
}

.hero-section h1 {
  font-size: 2.25rem !important;
  margin-bottom: 0.5rem !important;
  margin-top: 0 !important;
}

.hero-tagline {
  font-size: 1.1rem;
  color: var(--md-default-fg-color--light);
  line-height: 1.5;
  margin-bottom: 0.25rem;
}

.hero-description {
  font-size: 0.9rem;
  color: var(--md-default-fg-color--lighter);
  line-height: 1.5;
  max-width: 100%;
  margin: 0 auto;
}

/* Cards Grid */
.cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1.25rem;
  margin: 1rem 0;
}

@media (max-width: 900px) {
  .cards-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .cards-grid {
    grid-template-columns: 1fr;
  }
}

.card {
  border: 1px solid var(--md-default-fg-color--lightest);
  border-radius: 8px;
  padding: 1.25rem;
  background: var(--md-default-bg-color);
  transition: all 0.2s ease;
  position: relative;
  overflow: hidden;
}

.card:hover {
  border-color: var(--md-accent-fg-color);
  box-shadow: 0 4px 16px rgba(0,0,0,0.1);
  transform: translateY(-2px);
}

.card-header {
  margin-bottom: 0.75rem;
}

/* Title row with icon */
.card-title-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
}

.card-title-row h3 {
  margin: 0 !important;
  font-size: 1.1rem !important;
  line-height: 1.2;
}

/* ICON SIZE — Lucide icons at 56px */
.card-icon {
  width: 48px !important;
  height: 48px !important;
  flex: 0 0 48px !important;
  display: block !important;
  stroke: var(--md-default-fg-color--light);
  stroke-width: 1.5;
  stroke-linecap: round;
  stroke-linejoin: round;
  fill: none;

  /* defeat theme/global svg sizing rules */
  max-width: none !important;
  max-height: none !important;
}

.card-description {
  color: var(--md-default-fg-color--light);
  font-size: 0.875rem;
  line-height: 1.5;
  margin-bottom: 1rem;
}

.card-link {
  font-size: 0.875rem;
  font-weight: 500;
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  color: var(--md-accent-fg-color);
  text-decoration: none !important;
}

.card-link:hover {
  text-decoration: underline;
}

/* Labs Section Header */
.labs-header {
  display: flex;
  align-items: center;
  gap: 1.25rem;
  margin-bottom: 0.75rem;
}

.labs-header .labs-logo-light,
.labs-header .labs-logo-dark {
  height: 52px;
  width: auto;
}

[data-md-color-scheme="default"] .labs-header .labs-logo-dark { display: none; }
[data-md-color-scheme="default"] .labs-header .labs-logo-light { display: block; }
[data-md-color-scheme="slate"] .labs-header .labs-logo-light { display: none; }
[data-md-color-scheme="slate"] .labs-header .labs-logo-dark { display: block; }

.labs-header p {
  color: var(--md-default-fg-color--light);
  font-size: 0.95rem;
  margin: 0;
}

.labs-divider {
  height: 3px;
  border-radius: 2px;
  background: linear-gradient(90deg, #3e92ba, #9e3e97, #f47820);
  margin-bottom: 1.5rem;
}

/* Section Headers */
.section-header {
  margin: 1.5rem 0 1rem 0;
}

.section-header:first-of-type {
  margin-top: 0.5rem;
}

.section-header h2 {
  margin-bottom: 0.5rem !important;
  font-size: 1.8rem !important;
}

.section-header p {
  color: var(--md-default-fg-color--light);
  font-size: 0.95rem;
}

/* Extensions Grid - 4 columns */
.extensions-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 2rem;
  margin: 2rem 0;
}

@media (max-width: 900px) {
  .extensions-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .extensions-grid {
    grid-template-columns: 1fr;
  }
}

.extension-group h3 {
  font-size: 0.85rem !important;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: var(--md-default-fg-color--light);
  margin-bottom: 1rem !important;
  padding-bottom: 0.5rem;
  border-bottom: 2px solid var(--md-default-fg-color--lightest);
}

.extension-list {
  list-style: none !important;
  padding: 0 !important;
  margin: 0 !important;
}

.extension-list li {
  padding: 0.5rem 0;
  border-bottom: 1px solid var(--md-default-fg-color--lightest);
  margin: 0 !important;
}

.extension-list li:last-child {
  border-bottom: none;
}

.extension-list li::before {
  display: none !important;
}

.ext-desc {
  display: block;
  font-size: 0.75rem;
  color: var(--md-default-fg-color--light);
  margin-top: 0.15rem;
}

/* Sub-headings within extension lists */
.extension-list .ext-subheading {
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: var(--md-default-fg-color--light);
  padding: 0.6rem 0 0.2rem;
  border-bottom: none;
}

.extension-list .ext-subheading:first-child {
  padding-top: 0;
}

/* Dividers within extension lists */
.extension-list .ext-divider {
  padding: 0;
  border-bottom: 1px solid var(--md-default-fg-color--lightest);
}

/* Featured card - gradient glow for new/highlighted cards */
.card-featured {
  border-color: var(--md-accent-fg-color);
  box-shadow: 0 0 20px rgba(0, 188, 212, 0.15),
              0 0 40px rgba(0, 188, 212, 0.08);
}

[data-md-color-scheme="slate"] .card-featured {
  box-shadow: 0 0 20px rgba(0, 188, 212, 0.25),
              0 0 40px rgba(0, 188, 212, 0.12);
}

.card-featured:hover {
  box-shadow: 0 0 24px rgba(0, 188, 212, 0.25),
              0 0 48px rgba(0, 188, 212, 0.12);
}

[data-md-color-scheme="slate"] .card-featured:hover {
  box-shadow: 0 0 24px rgba(0, 188, 212, 0.35),
              0 0 48px rgba(0, 188, 212, 0.18);
}

/* NEW chip badge */
.chip-new {
  display: inline-block;
  font-size: 0.55rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  background: var(--md-accent-fg-color);
  color: white;
  padding: 0.1rem 0.4rem;
  border-radius: 9999px;
  vertical-align: middle;
  margin-left: 0.4rem;
  line-height: 1.4;
}

</style>

<!-- Hero Section -->
<div class="hero-section">
  <h1>Welcome to pgEdge Documentation</h1>
  <p class="hero-tagline">
    <strong>Enterprise-grade PostgreSQL for distributed data and agentic AI.</strong>
  </p>
  <p class="hero-description">
    pgEdge delivers hardened, production-grade PostgreSQL with a complete AI toolkit and a seamless path from a single database through highly available, globally distributed deployments — self-hosted, in your cloud, or fully managed.
  </p>
</div>

<!-- Getting Started -->
<div class="section-header">
  <h2>Getting Started - Choose your Deployment</h2>
</div>

<div class="cards-grid">

  <!-- VMs & Bare Metal -->
  <div class="card">
    <div class="card-header">
      <div class="card-title-row">
        <h3>VMs &amp; Bare Metal</h3>
        <svg class="card-icon" viewBox="0 0 24 24" aria-hidden="true">
          <rect width="20" height="8" x="2" y="2" rx="2" ry="2" />
          <rect width="20" height="8" x="2" y="14" rx="2" ry="2" />
          <line x1="6" x2="6.01" y1="6" y2="6" />
          <line x1="6" x2="6.01" y1="18" y2="18" />
        </svg>
      </div>
    </div>
    <p class="card-description">Direct installs on servers.</p>
    <a href="control-plane/" class="card-link">View Documentation →</a>
  </div>

  <!-- Containers & Kubernetes -->
  <div class="card">
    <div class="card-header">
      <div class="card-title-row">
        <h3>Containers &amp; Kubernetes</h3>
        <svg class="card-icon" viewBox="0 0 24 24" aria-hidden="true">
          <path d="M22 7.7c0-.6-.4-1.2-.8-1.5l-6.3-3.9a1.72 1.72 0 0 0-1.7 0l-10.3 6c-.5.2-.9.8-.9 1.4v6.6c0 .5.4 1.2.8 1.5l6.3 3.9a1.72 1.72 0 0 0 1.7 0l10.3-6c.5-.3.9-1 .9-1.5Z" />
          <path d="M10 21.9V14L2.1 9.1" />
          <path d="m10 14 11.9-6.9" />
          <path d="M14 19.8v-8.1" />
          <path d="M18 17.5V9.4" />
        </svg>
      </div>
    </div>
    <p class="card-description">Helm + CloudNativePG, from one region to many.</p>
    <a href="kubernetes/" class="card-link">View Documentation →</a>
  </div>

  <!-- pgEdge Starfleet -->
  <div class="card">
    <div class="card-header">
      <div class="card-title-row">
        <h3>pgEdge Starfleet</h3>
        <svg class="card-icon" viewBox="0 0 24 24" aria-hidden="true">
          <path d="M17.5 19H9a7 7 0 1 1 6.71-9h1.79a4.5 4.5 0 1 1 0 9Z" />
        </svg>
      </div>
    </div>
    <p class="card-description">Fully managed or BYOC PostgreSQL service.</p>
    <a href="pgedge-starfleet/" class="card-link">View Documentation →</a>
  </div>

</div>


<!-- Key Components -->
<div class="section-header">
  <h2>Key Components</h2>
</div>

<div class="cards-grid">

  <!-- AI DBA Workbench -->
  <div class="card card-featured">
    <div class="card-header">
      <div class="card-title-row">
        <h3>AI DBA Workbench <span class="chip-new">NEW</span></h3>
        <svg class="card-icon" viewBox="0 0 24 24" aria-hidden="true">
          <rect x="3" y="3" width="7" height="7" rx="1" />
          <rect x="14" y="3" width="7" height="7" rx="1" />
          <rect x="3" y="14" width="7" height="7" rx="1" />
          <rect x="14" y="14" width="7" height="7" rx="1" />
          <path d="M6.5 5.5v2" />
          <path d="M17.5 5.5v2" />
          <path d="M6.5 16.5v2" />
          <path d="M17.5 16.5v2" />
        </svg>
      </div>
    </div>
    <p class="card-description">PostgreSQL estate monitoring and troubleshooting with optional AI assistance.</p>
    <a href="ai-dba-workbench/" class="card-link">View Documentation →</a>
  </div>

  <!-- MCP Server -->
  <div class="card">
    <div class="card-header">
      <div class="card-title-row">
        <h3>pgEdge Postgres MCP Server</h3>
        <svg class="card-icon" viewBox="0 0 24 24" aria-hidden="true">
          <path d="M11.017 2.814a1 1 0 0 1 1.966 0l1.051 5.558a2 2 0 0 0 1.594 1.594l5.558 1.051a1 1 0 0 1 0 1.966l-5.558 1.051a2 2 0 0 0-1.594 1.594l-1.051 5.558a1 1 0 0 1-1.966 0l-1.051-5.558a2 2 0 0 0-1.594-1.594l-5.558-1.051a1 1 0 0 1 0-1.966l5.558-1.051a2 2 0 0 0 1.594-1.594z" />
          <path d="M20 2v4" />
          <path d="M22 4h-4" />
        </svg>
      </div>
    </div>
    <p class="card-description">Give AI agents secure, structured access to PostgreSQL.</p>
    <a href="pgedge-postgres-mcp-server/" class="card-link">View Documentation →</a>
  </div>

  <!-- Enterprise Repository -->
  <div class="card">
    <div class="card-header">
      <div class="card-title-row">
        <h3>Enterprise Repository</h3>
        <svg class="card-icon" viewBox="0 0 24 24" aria-hidden="true">
          <path d="M11 21.73a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73z" />
          <path d="M12 22V12" />
          <polyline points="3.29 7 12 12 20.71 7" />
          <path d="m7.5 4.27 9 5.15" />
        </svg>
      </div>
    </div>
    <p class="card-description">Hardened PostgreSQL packages.</p>
    <a href="enterprise/" class="card-link">View Documentation →</a>
  </div>

  <!-- Spock -->
  <div class="card">
    <div class="card-header">
      <div class="card-title-row">
        <h3>Spock</h3>
        <svg class="card-icon" viewBox="0 0 24 24" aria-hidden="true">
          <path d="m17 2 4 4-4 4" />
          <path d="M3 11v-1a4 4 0 0 1 4-4h14" />
          <path d="m7 22-4-4 4-4" />
          <path d="M21 13v1a4 4 0 0 1-4 4H3" />
        </svg>
      </div>
    </div>
    <p class="card-description">Multi-master replication for PostgreSQL.</p>
    <a href="spock-v5/" class="card-link">View Documentation →</a>
  </div>

</div>

<!-- Learn by Example -->
<div class="section-header">
  <h2>Learn by Example</h2>
</div>

<div class="cards-grid">

  <!-- Ellie's Postgres Cookbook -->
  <div class="card card-featured">
    <div class="card-header">
      <div class="card-title-row">
        <h3>Ellie's Postgres Cookbook <span class="chip-new">NEW</span></h3>
        <svg class="card-icon" viewBox="0 0 24 24" aria-hidden="true">
          <path d="M2 5c3-1 7-1 10 1v14c-3-2-7-2-10-1z" />
          <path d="M22 5c-3-1-7-1-10 1v14c3-2 7-2 10-1z" />
        </svg>
      </div>
    </div>
    <p class="card-description">Tested recipes with code samples for PostgreSQL, the RAG Server, the AI DBA Workbench and pgEdge Starfleet, in Python, TypeScript, Go and more.</p>
    <a href="ellies-postgres-cookbook/" class="card-link">View the Cookbook →</a>
  </div>

</div>

<!-- All Documentation -->
<div class="section-header">
  <h2>All Documentation</h2>
</div>

<div class="extensions-grid">
  <div class="extension-group">
    <h3>Deployment</h3>
    <ul class="extension-list">
      <li>
        <a href="control-plane/"><strong>Control Plane</strong></a>
        <span class="ext-desc">Declarative API for deploying and managing PostgreSQL clusters on VMs and bare metal</span>
      </li>
      <li>
        <a href="enterprise/"><strong>Enterprise Repository</strong></a>
        <span class="ext-desc">Hardened, tested PostgreSQL packages for enterprise Linux and Debian/Ubuntu</span>
      </li>
      <li>
        <a href="ansible/"><strong>Ansible</strong></a>
        <span class="ext-desc">Automated cluster deployment and configuration management with Ansible playbooks</span>
      </li>
      <li class="ext-divider"></li>
      <li>
        <a href="kubernetes/"><strong>pgEdge Enterprise Postgres for Kubernetes</strong></a>
        <span class="ext-desc">Run pgEdge Enterprise Postgres across one or more Kubernetes clusters with CloudNativePG</span>
      </li>
      <li>
        <a href="pgedge-helm/"><strong>pgEdge Helm</strong></a>
        <span class="ext-desc">Helm chart for single-region and multi-region active-active deployments</span>
      </li>
      <li>
        <a href="container-images/"><strong>pgEdge Container Registry</strong></a>
        <span class="ext-desc">Postgres, AI Toolkit, and tool images for amd64 and arm64</span>
      </li>
      <li class="ext-divider"></li>
      <li>
        <a href="pgedge-starfleet/"><strong>pgEdge Starfleet</strong></a>
        <span class="ext-desc">Fully managed, globally distributed PostgreSQL as a service</span>
      </li>
    </ul>
  </div>

  <div class="extension-group">
    <h3>AI Toolkit</h3>
    <ul class="extension-list">
      <li>
        <a href="ai-toolkit/"><strong>Overview</strong></a>
        <span class="ext-desc">Architecture guide covering agent access and RAG pipelines</span>
      </li>
      <li class="ext-divider"></li>
      <li class="ext-subheading">pgEdge Components</li>
      <li>
        <a href="ai-dba-workbench/"><strong>AI DBA Workbench</strong> <span class="chip-new">NEW</span></a>
        <span class="ext-desc">PostgreSQL estate monitoring and troubleshooting with optional AI assistance</span>
      </li>
      <li>
        <a href="pgedge-postgres-mcp-server/"><strong>MCP Server</strong></a>
        <span class="ext-desc">Connect LLMs and AI agents directly to PostgreSQL via the Model Context Protocol</span>
      </li>
      <li>
        <a href="pgedge-rag-server/"><strong>RAG Server</strong></a>
        <span class="ext-desc">High-performance retrieval-augmented generation API with hybrid vector and keyword search</span>
      </li>
      <li>
        <a href="pgedge-docloader/"><strong>Docloader</strong></a>
        <span class="ext-desc">CLI tool for loading and chunking documents into PostgreSQL for AI applications</span>
      </li>
      <li>
        <a href="pgedge-vectorizer/"><strong>Vectorizer</strong></a>
        <span class="ext-desc">Automatic document chunking and vector embedding generation inside PostgreSQL</span>
      </li>
      <li class="ext-divider"></li>
      <li class="ext-subheading">Community Components</li>
      <li>
        <a href="pg-tokenizer/"><strong>pg_tokenizer</strong></a>
        <span class="ext-desc">Tokenization and text processing for search and AI workloads</span>
      </li>
      <li>
        <a href="pg-vectorize/"><strong>pg_vectorize</strong></a>
        <span class="ext-desc">RAG-focused automated vector search pipelines for PostgreSQL</span>
      </li>
      <li>
        <a href="pgvector/"><strong>pgVector</strong></a>
        <span class="ext-desc">Open-source vector similarity search for PostgreSQL</span>
      </li>
      <li>
        <a href="vchord-bm25/"><strong>vchord_bm25</strong></a>
        <span class="ext-desc">BM25 full-text ranking algorithm for PostgreSQL</span>
      </li>
    </ul>
  </div>

  <div class="extension-group">
    <h3>Database</h3>
    <ul class="extension-list">
      <li>
        <a href="postgresql/"><strong>PostgreSQL</strong></a>
        <span class="ext-desc">Reference documentation for PostgreSQL 16, 17, and 18</span>
      </li>
      <li class="ext-divider"></li>
      <li class="ext-subheading">pgEdge Extensions</li>
      <li>
        <a href="coldfront/"><strong>ColdFront</strong> <span class="chip-new">NEW</span></a>
        <span class="ext-desc">Transparent data tiering that archives cold data to Apache Iceberg whilst keeping it readable and writable through standard SQL</span>
      </li>
      <li>
        <a href="spock-v5/"><strong>Spock</strong></a>
        <span class="ext-desc">Multi-master logical replication with conflict resolution for globally distributed clusters</span>
      </li>
      <li>
        <a href="lolor/"><strong>LOLOR</strong></a>
        <span class="ext-desc">Large object replication for handling BLOBs across distributed PostgreSQL nodes</span>
      </li>
      <li>
        <a href="pgedge-safesession/"><strong>SafeSession</strong> <span class="chip-new">NEW</span></a>
        <span class="ext-desc">Enforces read-only sessions for specified database roles, blocking DML, DDL and other write operations</span>
      </li>
      <li>
        <a href="snowflake/"><strong>Snowflake</strong></a>
        <span class="ext-desc">Cluster-wide unique sequence generation without node coordination</span>
      </li>
      <li>
        <a href="pgedge-vectorizer/"><strong>Vectorizer</strong></a>
        <span class="ext-desc">Automatic document chunking and vector embedding generation inside PostgreSQL</span>
      </li>
      <li class="ext-divider"></li>
      <li class="ext-subheading">Community Extensions</li>
      <li>
        <a href="pg-cron/"><strong>pg_cron</strong></a>
        <span class="ext-desc">Job scheduler for PostgreSQL, running SQL on a schedule</span>
      </li>
      <li>
        <a href="pg-stat-monitor/"><strong>pg_stat_monitor</strong></a>
        <span class="ext-desc">Query performance monitoring with histogram aggregation</span>
      </li>
      <li>
        <a href="pgaudit/"><strong>pgAudit</strong></a>
        <span class="ext-desc">Detailed session and object audit logging for PostgreSQL</span>
      </li>
      <li>
        <a href="pgmq/"><strong>pgmq</strong></a>
        <span class="ext-desc">Lightweight message queue built on PostgreSQL</span>
      </li>
      <li>
        <a href="pgvector/"><strong>pgVector</strong></a>
        <span class="ext-desc">Open-source vector similarity search for PostgreSQL</span>
      </li>
      <li>
        <a href="pldebugger/"><strong>pldebugger</strong></a>
        <span class="ext-desc">Interactive debugger for PL/pgSQL functions</span>
      </li>
      <li>
        <a href="postgis/"><strong>PostGIS</strong></a>
        <span class="ext-desc">Spatial and geographic object support for PostgreSQL</span>
      </li>
      <li>
        <a href="system-stats/"><strong>system_stats</strong></a>
        <span class="ext-desc">System-level CPU, memory, and disk statistics from PostgreSQL</span>
      </li>
    </ul>
  </div>

  <div class="extension-group">
    <h3>Tools</h3>
    <ul class="extension-list">
      <li class="ext-subheading">pgEdge Tools</li>
      <li>
        <a href="ai-dba-workbench/"><strong>AI DBA Workbench</strong> <span class="chip-new">NEW</span></a>
        <span class="ext-desc">PostgreSQL estate monitoring and troubleshooting with optional AI assistance</span>
      </li>
      <li>
        <a href="ace/"><strong>ACE</strong></a>
        <span class="ext-desc">Automated data integrity verification and repair across replicated cluster nodes</span>
      </li>
      <li>
        <a href="pgedge-anonymizer/"><strong>Anonymizer</strong></a>
        <span class="ext-desc">Replace PII with realistic fake data for safe dev/test database copies</span>
      </li>
      <li>
        <a href="pgedge-loadgen/"><strong>Loadgen</strong></a>
        <span class="ext-desc">Generate realistic PostgreSQL workloads for performance testing and benchmarking</span>
      </li>
      <li>
        <a href="radar/"><strong>Radar</strong></a>
        <span class="ext-desc">Agentless diagnostic data collection for PostgreSQL and system metrics</span>
      </li>
      <li class="ext-divider"></li>
      <li class="ext-subheading">Community Tools</li>
      <li>
        <a href="barman-cloud-plugin/"><strong>Barman Cloud Plugin</strong></a>
        <span class="ext-desc">Object storage backup and recovery for CloudNativePG</span>
      </li>
      <li>
        <a href="cloudnativepg/"><strong>CloudNativePG</strong></a>
        <span class="ext-desc">Kubernetes operator for PostgreSQL</span>
      </li>
      <li>
        <a href="patroni/"><strong>Patroni</strong></a>
        <span class="ext-desc">High availability template for PostgreSQL</span>
      </li>
      <li>
        <a href="pgadmin-4/"><strong>pgAdmin 4</strong></a>
        <span class="ext-desc">Web-based administration and management tool for PostgreSQL</span>
      </li>
      <li>
        <a href="pgbackrest/"><strong>pgBackRest</strong></a>
        <span class="ext-desc">Reliable PostgreSQL backup and restore</span>
      </li>
      <li>
        <a href="pgbouncer/"><strong>PgBouncer</strong></a>
        <span class="ext-desc">Lightweight connection pooler for PostgreSQL</span>
      </li>
      <li>
        <a href="postgrest/"><strong>PostgREST</strong></a>
        <span class="ext-desc">RESTful API server for any PostgreSQL database</span>
      </li>
      <li>
        <a href="psycopg2/"><strong>psycopg2</strong></a>
        <span class="ext-desc">PostgreSQL database adapter for Python</span>
      </li>
    </ul>
  </div>
</div>

<!-- Labs -->
<div class="labs-header">
  <img src="img/pgEdgeLabs_icon_color.svg" alt="pgEdge Labs" class="labs-logo-light">
  <img src="img/pgEdgeLabs_icon_white_color.svg" alt="pgEdge Labs" class="labs-logo-dark">
  <p>Experimental projects under active development. APIs and features may change without notice.</p>
</div>
<div class="labs-divider"></div>

<div class="cards-grid">

  <!-- pgEdge CLI -->
  <div class="card card-featured">
    <div class="card-header">
      <div class="card-title-row">
        <h3>pgEdge CLI (<a href="https://github.com/pgEdge/pgedge-cli">pgedge-cli</a>) <span class="chip-new">NEW</span></h3>
      </div>
    </div>
    <p class="card-description">One command line for Starfleet and Control Plane: provision, connect, back up and operate, with output built for scripts and AI agents.</p>
    <a href="pgedge-cli/" class="card-link">View Documentation →</a>
  </div>

  <!-- Semantic Cache -->
  <div class="card">
    <div class="card-header">
      <div class="card-title-row">
        <h3>Semantic Cache (<a href="https://github.com/pgEdge/pg_semantic_cache">pg_semantic_cache</a>)</h3>
      </div>
    </div>
    <p class="card-description">Semantic similarity caching for PostgreSQL.</p>
    <a href="pg-semantic-cache/" class="card-link">View Documentation →</a>
  </div>

  <!-- pgVolvra -->
  <div class="card">
    <div class="card-header">
      <div class="card-title-row">
        <h3>Row-Level Undo (<a href="https://github.com/pgEdge/pgvolvra">pgvolvra</a>)</h3>
      </div>
    </div>
    <p class="card-description">Row-level undo and history for PostgreSQL. Plain SQL, no extension, no superuser.</p>
    <a href="pgvolvra/" class="card-link">View Documentation →</a>
  </div>

  <!-- Postgres Healthcheck -->
  <div class="card">
    <div class="card-header">
      <div class="card-title-row">
        <h3>Postgres Healthcheck (<a href="https://github.com/pgEdge/pg-healthcheck">pg-healthcheck</a>)</h3>
      </div>
    </div>
    <p class="card-description">Comprehensive health monitoring for PostgreSQL instances.</p>
    <a href="pg-healthcheck/" class="card-link">View Documentation →</a>
  </div>

  <!-- MCP Bridge -->
  <div class="card">
    <div class="card-header">
      <div class="card-title-row">
        <h3>MCP Bridge (<a href="https://github.com/pgEdge/pgedge-mcp-bridge">pgedge-mcp-bridge</a>)</h3>
      </div>
    </div>
    <p class="card-description">Bidirectional MCP transport proxy bridging HTTP/SSE and stdio, with OAuth and token-based authentication.</p>
    <a href="pgedge-mcp-bridge/" class="card-link">View Documentation →</a>
  </div>

</div>

<!-- Footer -->
<hr style="margin: 3rem 0; border: 0; height: 1px; background: var(--md-default-fg-color--lightest);">

<div style="text-align: center; color: var(--md-default-fg-color--light); font-size: 0.875rem; line-height: 1.6;">
  <p>
    <strong>Resources:</strong>
    <a href="https://github.com/pgEdge" style="margin: 0 0.75rem;">GitHub</a> •
    <a href="https://www.pgedge.com" style="margin: 0 0.75rem;">Website</a> •
    <a href="https://www.pgedge.com/support" style="margin: 0 0.75rem;">Support</a> •
    <a href="https://discord.com/invite/pgedge" style="margin: 0 0.75rem;">Discord</a> •
    <a href="/security/" style="margin: 0 0.75rem;">Security</a>
  </p>
  <p style="margin-top: 1rem; font-size: 0.8rem;">
    pgEdge is built by industry veterans with decades of PostgreSQL expertise. Founded in 2022 and headquartered in Northern Virginia, pgEdge serves prominent enterprises including Bertelsmann, Qube RT, European Parliament, and multiple U.S. government agencies.
  </p>
</div>
