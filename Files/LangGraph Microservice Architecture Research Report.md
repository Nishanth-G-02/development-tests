# LangGraph Microservice Architecture: Research Report

Dec 8, 2026 · @Nishu

## 0. Decision summary

Build each use case as its own small FastAPI service that embeds a compiled LangGraph graph, with all editable content (skills, instructions, references, tool and web-search toggles, model choices) stored as versioned config files outside the code. This is the recommended default; the details are below.

| Area | Recommendation |
| --- | --- |
| Layout | One repo per use case from one template: ports-and-adapters (hexagonal) src layout, with a `configs/` tree per use case |
| Runtime | Python 3.12 (LangGraph 1.x supports 3.10+; langchain-core 1.8+ needs 3.11+), `uv`, FastAPI, Pydantic v2 + pydantic-settings |
| Orchestration | LangGraph 1.x (LTS line), Postgres checkpointer and store, own FastAPI wrapper instead of LangGraph Server |
| LLM access | LiteLLM proxy as the single gateway, so any provider is added by editing config |
| Observability | OpenTelemetry to Cloud Trace, Cloud Logging and Cloud Monitoring for the service, plus Langfuse (self-hosted, MIT) for LLM traces, cost and prompts; LangSmith is a fine alternative if you accept a proprietary SaaS |
| Infra | Docker image in Artifact Registry, GKE (or Cloud Run) with autoscaling, Cloud SQL Postgres, Memorystore Redis, GCS, Cloud Tasks or Pub/Sub for long runs, Secret Manager and Workload Identity, Jenkins pipeline |

**Versions checked on 2026-12-08:** LangGraph 1.2.25 was released 2026-12-01; the LangGraph 1.0 and LangChain 1.0 lines are LTS under semantic versioning, with minor releases every 1 to 2 months ([release policy](https://docs.langchain.com/oss/python/release-policy.md), [package index](https://simple-repository.app.cern.ch/project/langgraph)). Pin versions in `uv.lock` and upgrade on a schedule.

**Why not LangGraph Server:** the self-hosted standalone server needs a `LANGGRAPH_CLOUD_LICENSE_KEY`, outbound access to LangChain's licensing endpoint, Postgres and Redis, and the docs say not to run it serverless ([docs](https://docs.langchain.com/langgraph-platform/deploy-standalone-server)). It is a good fit if you want its assistants and threads API for free; your own FastAPI wrapper gives full control of auth, tenancy, versioned endpoints and HTML output contracts without a license dependency. You can still keep a `langgraph.json` so you can open the graph in LangGraph Studio for debugging.

**Honest caveat:** I verified versions, release policy, deployment requirements and the Langfuse and LiteLLM integration against current sources. Layout conventions and principles in later sections are synthesized engineering judgment, not a single official standard; no official LangGraph folder layout exists beyond the `langgraph.json` convention.

## 1. Folder structure and framework

**Recommendation: a hexagonal (ports-and-adapters) `src/` layout, one repo per use case, generated from one shared template, with a `configs/` tree that holds every editable behavior.** Domain and graph code never import FastAPI, Postgres, Redis or a provider SDK; they import only abstract ports. Adapters implement those ports and are wired in one place (the composition root).

```
docvidhya-content-service/            # one repo = one agentic use case
├── pyproject.toml                    # uv project, ruff, mypy, pytest config
├── uv.lock                           # committed lockfile
├── langgraph.json                    # points Studio/CLI at the graph factory
├── Dockerfile  /  compose.yaml       # prod image; local Postgres, Redis, LiteLLM, Langfuse
├── Makefile                          # make dev | test | eval | lint | build
├── configs/                          # EDITABLE BEHAVIOR, no code, versioned
│   ├── service.yaml                  # per-env defaults: models, timeouts, budgets
│   ├── usecases/
│   │   ├── hcp_landing/v1.yaml       # graph variant, skills, tools, model routes
│   │   ├── hcp_landing/v2.yaml
│   │   └── consumer_article/v1.yaml
│   ├── skills/                       # one folder per skill
│   │   ├── seo_writer/SKILL.md       # instructions + front matter (tools, web search)
│   │   └── medical_compliance/SKILL.md
│   ├── prompts/                      # Jinja2 prompt templates, versioned
│   ├── references/                   # style guides, claim libraries, brand rules
│   └── schemas/                      # JSON Schemas for HTML blocks / outputs
├── src/docvidhya_content/
│   ├── main.py                       # app factory create_app()
│   ├── bootstrap.py                  # COMPOSITION ROOT: builds container, graphs
│   ├── settings.py                   # pydantic-settings, env-only, typed
│   ├── domain/                       # pure Python, no I/O
│   │   ├── models.py                 # Article, HcpPage, Claim, Citation
│   │   ├── errors.py                 # DomainError hierarchy
│   │   └── policies.py               # compliance rules as plain functions
│   ├── ports/                        # Protocols (interfaces)
│   │   ├── llm.py  search.py  store.py  renderer.py  cache.py  clock.py
│   ├── adapters/                     # implementations of ports
│   │   ├── llm_litellm.py            # via LiteLLM proxy, OpenAI-compatible client
│   │   ├── search_tavily.py  search_brave.py  search_none.py
│   │   ├── postgres_store.py  redis_cache.py  gcs_blob.py
│   │   └── html_jinja.py             # HTML renderer
│   ├── config/                       # config loader + registries
│   │   ├── loader.py                 # loads and validates configs/ with Pydantic
│   │   ├── skill_registry.py  tool_registry.py  provider_registry.py
│   ├── graphs/                       # LangGraph code only
│   │   ├── state.py                  # TypedDict/Pydantic state + reducers
│   │   ├── builder.py                # build_graph(usecase_cfg, deps) -> compiled
│   │   ├── nodes/                    # plan.py research.py draft.py review.py render.py
│   │   ├── subgraphs/                # research_subgraph.py, compliance_subgraph.py
│   │   └── routing.py                # conditional-edge functions
│   ├── tools/                        # tool implementations behind a Tool port
│   ├── api/                          # FastAPI layer only
│   │   ├── routers/v1/               # runs.py, health.py, usecases.py
│   │   ├── deps.py  auth.py  middleware.py  schemas.py
│   └── observability/                # otel.py, langfuse.py, cost.py, logging.py
├── tests/
│   ├── unit/                         # nodes with fake ports, no network
│   ├── contract/                     # every adapter against its port
│   ├── graph/                        # whole graph with fake LLM, deterministic
│   ├── api/                          # FastAPI TestClient
│   └── evals/                        # dataset + judges, run in CI nightly
├── evals/                            # datasets (jsonl), rubrics, baselines
├── deploy/                           # helm chart or kustomize, per-env values
└── Jenkinsfile + ci/                  # pipeline, agent pod spec, stage scripts
```

**Why this wins**

- **Change isolation.** Skills, prompts, references and web-search toggles live in `configs/`, so a content change is a reviewed config PR with no code deploy risk. Code changes only when you add a new node type, tool or provider.
- **Testability.** Nodes take ports, so unit tests use fakes and never call a model.
- **Provider and tool freedom.** A new provider is a LiteLLM config entry; a new tool is one adapter plus a registry line.
- **LangGraph fit.** `graphs/` is the only place that imports LangGraph, so framework upgrades touch one folder.
- **Template reuse.** Every new use case starts from the same skeleton, so ops, CI, dashboards and cost reports look identical.

**Runner-ups and why they were rejected**

| Option | Why not |
| --- | --- |
| Flat layout (agent.py, tools.py, prompts.py) as in LangGraph tutorials | Fine for a prototype; prompts and logic tangle, tests need live models, and every content change is a code change |
| Clean/onion layers with a heavy `use_cases/` service layer | Close to the winner, but the extra application layer mostly forwards to the graph; LangGraph already is the orchestration layer |
| One monorepo service hosting many use cases | Shared deploys couple release cadence and blast radius; you asked for one microservice per use case. A monorepo of repos built from one template, or a shared internal library for ports and adapters, is the middle path |
| LangGraph Server with `langgraph.json` only | Fastest start, but a license key, egress dependency and less control of API shape and tenancy (see section 0) |
| Feature-folder layout (one folder per node with its prompt, tool and tests) | Nice locality, but breaks down once skills and references are shared between nodes and use cases |

**Shared code across services:** when you have three or more services, extract `ports/`, `adapters/`, `observability/` and `config/` into a small internal package (`agentkit`) published to a private index, so each service keeps only `domain/`, `graphs/` and `configs/`. Start inside one repo and extract later; extracting too early is the common mistake.

## 2. Tech stack

**Use Python 3.12 with LangGraph 1.x, FastAPI, Pydantic v2, uv, Postgres and a LiteLLM gateway.** Items marked (verified) were checked against current docs on 2026-12-08; the rest are my recommendations from common practice.

| Concern | Choice | Reason and alternatives |
| --- | --- | --- |
| Python | 3.12 (3.13 once your dependencies support it) | LangGraph 1.x needs 3.10+ and newer langchain-core needs 3.11+ (verified); 3.12 is mature and fast enough. Re-check wheels before 3.13 |
| Orchestration | `langgraph` 1.2.x, pinned (verified latest 1.2.25) | 1.x is LTS with semver; minors every 1 to 2 months. Use `langchain-core` only for message and tool types; skip high-level LangChain chains |
| API | FastAPI + uvicorn (gunicorn workers optional) | Async, OpenAPI for free, native Pydantic; SSE for streaming |
| Validation and config | Pydantic v2, `pydantic-settings` | One typing system for API, state, config files and tool args |
| Packaging | `uv` with committed `uv.lock`, `ruff`, `mypy` or `pyright` | Fast resolver, reproducible builds, single tool for venv, lock and run |
| Checkpointer | `langgraph-checkpoint-postgres` (`AsyncPostgresSaver`) | Durable state, resume, human-in-the-loop; call `setup()` in a migration job, not at request time |
| Long-term store | LangGraph Postgres store (pgvector optional) | Cross-thread memory, reusable references; keep your own domain tables in the same cluster |
| Cache | Redis | Search-result and prompt-render caching, idempotency keys, rate limits, SSE fan-out |
| Queue | Start with FastAPI background tasks plus a Postgres job table; move to Redis-backed ARQ or Celery, or Cloud Tasks or Pub/Sub on GCP, when runs exceed request timeouts or need retries across pods | HCP page generation can take minutes; return `202 + run_id` and poll or stream. Keep the queue behind a port so the choice is reversible |
| LLM gateway | LiteLLM proxy (self-hosted) | One OpenAI-compatible endpoint for 100+ providers, per-key and per-team budgets, spend logs, fallbacks. Rejected for now: direct SDK per provider (code change per provider); Portkey/OpenRouter are valid hosted alternatives |
| Tracing | OpenTelemetry for HTTP, DB and queue spans exported to Cloud Trace; Langfuse for LLM traces, costs, prompts, evals | Langfuse is MIT, self-hostable on all tiers and OTel-native; LangSmith self-hosting is an Enterprise add-on and its platform is proprietary (verified). LangSmith has the deepest zero-config LangGraph integration; choose it if hosted SaaS is acceptable |
| Metrics and logs | Cloud Monitoring (with Managed Service for Prometheus) and Cloud Logging, structured JSON logs (structlog) | Native on GCP: JSON written to stdout is ingested by Cloud Logging with no agent code |
| Prompt and skill registry | Git-versioned files in `configs/` as source of truth; optionally mirror prompts into Langfuse for non-engineer editing | Git gives review, rollback and per-environment pinning. Use Langfuse prompt management only if marketers must edit without PRs |
| Web search | A `SearchPort` with adapters (Tavily, Brave, Exa, provider-native search) | Toggle per skill in config; cache results in Redis |
| Testing | pytest, pytest-asyncio, `respx`/fake LLM, Hypothesis for parsers, LangSmith or Langfuse datasets for evals | Details in section 4 |
| CI | Jenkins declarative pipeline: lint, type-check, config validation, unit and graph tests with fake LLM, dependency and secret scans, build image, scan (Trivy), nightly evals | Eval runs hit real models, so keep them off the pull-request path or on a small sample |
| HTML rendering | Jinja2 templates with autoescape plus an HTML sanitizer (nh3 or bleach) | The model returns structured JSON blocks; templates produce the HTML, so output is predictable and safe |

**Gateway note (verified):** LiteLLM proxy can send traces to Langfuse through the `langfuse_otel` callback in `litellm_config.yaml`. If you enable its OpenTelemetry v2 mode, set span scope to `llm_only`, otherwise every proxy span reaches Langfuse and observation counts and cost grow ([Langfuse docs](https://langfuse.com/integrations/gateways/litellm.md)). Avoid double tracing: trace graph and nodes from the app and LLM calls from the gateway, tied together by a shared trace id header.

**What not to adopt:** autonomous multi-agent frameworks layered over LangGraph, runtime prompt editing in a database with no version history, and LangGraph Server plus your own FastAPI at the same time.

## 3. Infra requirements (GCP, Jenkins, GCS)

**Run each service as stateless containers on GCP: GKE (Autopilot or Standard) by default, Cloud Run for short synchronous runs, with Cloud SQL Postgres, Memorystore Redis, GCS for files, Secret Manager, and Jenkins for CI/CD.** Pods are stateless because all run state lives in the Postgres checkpointer. Long runs need a queue and a worker, since Cloud Run and load-balancer request timeouts apply. Choose GKE if DRL already runs Kubernetes and Jenkins agents on it; choose Cloud Run for the first service if you want the least operations work, then move the worker to GKE when you need KEDA scaling or long-lived streams.

| Area | GCP requirement |
| --- | --- |
| Containers | Multi-stage Dockerfile using `uv`, slim base, non-root user, read-only filesystem, pinned digest, one process per container; separate `api` and `worker` Deployments from one image; stored in Artifact Registry with vulnerability scanning on |
| Compute | GKE with Helm or Kustomize: api and worker Deployments, a CronJob for evals and checkpoint pruning, a one-shot Job for DB migrations. Cloud Run (service for api, job or worker pool for workers) is the lighter option |
| Autoscaling | HPA on CPU for api; KEDA with Pub/Sub or queue depth for workers; Cloud Run concurrency and max instances; keep a floor of 1 to 2 since LLM calls are I/O-bound and one pod handles many runs |
| Postgres | Cloud SQL for PostgreSQL (HA, PITR backups, private IP only), pooled through PgBouncer or the Cloud SQL Auth Proxy connector; one database per service; `pgvector` if you add retrieval; a job prunes old checkpoints |
| Redis | Memorystore for Redis (private, TLS) for cache, rate limits, idempotency keys; disposable, never the only copy of run state |
| Queue | Cloud Tasks or Pub/Sub for run dispatch, with a dead-letter topic and an ack deadline longer than your longest node; start with a Postgres job table plus Cloud Tasks if you want minimal parts |
| Storage (GCS) | Buckets per environment: `outputs` (generated HTML, versioned), `references` (large source documents), `artifacts` (eval datasets, run exports). Uniform bucket-level access, object versioning, lifecycle rules (for example move to Nearline after 90 days), CMEK optional, signed URLs for delivery; the service writes through a `BlobStore` port with a `gcs_blob.py` adapter |
| Secrets | Secret Manager mounted through the Secrets Store CSI driver or fetched at startup with Workload Identity; no secrets in images, configs or Git; provider keys live only in the LiteLLM gateway, so apps hold just a virtual key |
| Identity | Workload Identity Federation for GKE (one Google service account per service, least privilege); callers authenticate by OIDC/JWT from DRL's IdP or Google IAP, with a tenant claim |
| Networking | Private GKE cluster, custom VPC with private IP or Private Service Connect for Cloud SQL and Memorystore, Cloud NAT as the single egress path with an allow-list, Cloud Load Balancing with managed TLS and Cloud Armor (WAF, rate limits), VPC Service Controls around GCS, Secret Manager and Cloud SQL, Kubernetes NetworkPolicies |
| LLM gateway | LiteLLM as a Deployment inside the VPC, with its own Cloud SQL database for spend logs; the only component that holds provider keys |
| Environments | dev, staging, prod as separate GCP projects (or at least separate namespaces, databases, buckets, service accounts and budgets); configs promote dev to staging to prod by Git tag |
| CI/CD | Jenkins pipeline (below) builds, tests, scans and pushes to Artifact Registry, then deploys with Helm or Argo CD per environment; canary or blue-green for prod |
| Observability stack | Cloud Logging, Cloud Monitoring (with Managed Service for Prometheus), Cloud Trace, Error Reporting, Langfuse for LLM traces; details in section 9 |
| Compliance | Healthcare content: keep a citation and review audit trail, avoid sending patient data to models, check provider data-retention and region terms, choose GCP regions per DRL policy |

**Jenkins pipeline shape (declarative `Jenkinsfile`, illustrative, not run)**

```groovy
pipeline {
  agent { kubernetes { yamlFile 'ci/pod.yaml' } }       // Jenkins agent pods on GKE with uv, Kaniko, trivy
  options { timeout(time: 40, unit: 'MINUTES'); disableConcurrentBuilds() }
  environment { REGISTRY = 'REGION-docker.pkg.dev/PROJECT/agents'; IMAGE = "${REGISTRY}/docvidhya-content" }
  stages {
    stage('Install')   { steps { sh 'uv sync --frozen' } }
    stage('Quality')   { parallel {
        stage('Lint')   { steps { sh 'uv run ruff check . && uv run ruff format --check .' } }
        stage('Types')  { steps { sh 'uv run mypy src' } }
        stage('Config') { steps { sh 'uv run python -m docvidhya_content.config.validate configs/' } } } }
    stage('Test')      { steps { sh 'uv run pytest tests/unit tests/contract tests/graph tests/api --junitxml=report.xml' } }
    stage('Dependency scan') { steps { sh 'uv run pip-audit && gitleaks detect --no-banner' } }
    stage('Build')     { steps { sh 'build image with Kaniko or docker, tag $GIT_COMMIT' } }
    stage('Image scan'){ steps { sh 'trivy image --exit-code 1 --severity HIGH,CRITICAL $IMAGE:$GIT_COMMIT' } }
    stage('Push')      { steps { sh 'push to Artifact Registry; sign with cosign' } }
    stage('Deploy dev'){ steps { sh 'helm upgrade --install ... -f deploy/values-dev.yaml' } }
    stage('Evals')     { when { anyOf { branch 'main'; triggeredBy 'TimerTrigger' } } steps { sh 'make eval' } }
    stage('Promote')   { when { buildingTag() } steps { input 'Approve prod'; sh 'helm upgrade ... -f deploy/values-prod.yaml' } }
  }
  post { always { junit 'report.xml'; archiveArtifacts 'eval-report/**' } }
}
```

Jenkins notes: authenticate to GCP from Jenkins with Workload Identity (agents on GKE) rather than stored JSON keys; keep shared steps in a Jenkins shared library reused by every use-case repo; run nightly evals as a timer-triggered job; run database migrations as a Helm hook or Job before the rollout.

**Rough cost drivers, in order:** (1) LLM tokens, usually 70 to 90 percent of run cost for content generation; (2) web-search API calls; (3) Postgres, Redis and Kubernetes nodes, typically a few hundred dollars a month per environment at small scale; (4) Langfuse self-hosting needs ClickHouse, so budget a small dedicated footprint or use the cloud plan. These percentages and dollar figures are planning estimates, not measured numbers; replace them with your own cost reports after the first month (section 6).

**Cost controls:** per-use-case and per-tenant budgets in LiteLLM, cheaper models for planning and review nodes, prompt caching on long skill and reference text, Redis caching of search results, a cap on revision loops, and a hard per-run token ceiling.

## 4. Design principles checklist

Use this as a pull-request and design-review checklist. Tick items per service.

### 4a. Python best practices

- [ ] SOLID: one reason to change per module; depend on abstractions (ports), not SDKs
- [ ] Ports and adapters: every external system (LLM, search, DB, cache, clock, HTML renderer) is a `Protocol`
- [ ] Dependency injection: build dependencies once in `bootstrap.py`; pass into nodes via closures, `functools.partial` or LangGraph runtime context; no module-level singletons or global clients
- [ ] Full type hints, `mypy --strict` or pyright on `src/`; no untyped dicts crossing boundaries
- [ ] Pydantic models at every boundary: API, config files, tool args, structured LLM output
- [ ] Config from environment only for secrets and endpoints (12-factor); behavior from versioned files
- [ ] Errors: a small domain exception hierarchy, map to HTTP problem responses in one place, never `except Exception: pass`
- [ ] Pure functions for logic; side effects only in adapters
- [ ] Async end to end for I/O; no blocking calls in the event loop; timeouts on every call
- [ ] Immutability for config and domain objects (frozen models)
- [ ] Small functions, composition over inheritance, no deep class trees
- [ ] Logging with structured fields and a run id; no prompt or PII dumps at INFO
- [ ] Lint and format (ruff), pre-commit, import-linter rule that `domain/` and `graphs/nodes` never import adapters
- [ ] Tests: unit with fakes, contract tests per adapter, graph tests, API tests, evals

### 4b. Microservice principles

- [ ] 12-factor: config in env, stateless processes, logs to stdout, dev/prod parity, disposable processes
- [ ] One service owns one use case and its data; no shared databases between services
- [ ] Idempotency: `Idempotency-Key` header on run creation; the same key returns the same run
- [ ] Async run pattern: `POST /v1/runs` returns 202 and `run_id`; `GET` to poll; SSE or websocket to stream
- [ ] API versioning in the path (`/v1`), additive changes only, deprecation policy; separate versioning for use-case configs
- [ ] Health: `/healthz` (liveness), `/readyz` (readiness checks DB, Redis, gateway), startup probe
- [ ] Resilience: timeouts, retries with jittered backoff on transient errors only, circuit breakers, bulkheads per dependency, fallbacks across models
- [ ] Graceful shutdown: finish or checkpoint in-flight runs on SIGTERM
- [ ] Rate limits and quotas per tenant, with 429 and `Retry-After`
- [ ] Security: authN/Z on every route, secrets in a manager, least-privilege network policy, dependency and image scanning, SBOM, no secrets in prompts or logs
- [ ] Input and output validation, size limits, HTML sanitization, SSRF protection on any URL a tool fetches
- [ ] Contract tests for consumers; OpenAPI published and diffed in CI
- [ ] Backward-compatible DB migrations (expand, then contract); migrations run as a separate job
- [ ] Observability trio per request: logs, metrics, traces with a correlation id
- [ ] SLOs (latency, success rate, cost per run) with alerts; runbooks
- [ ] Cost as a first-class metric (section 6)
- [ ] Multi-tenancy: tenant id on every request, state key, cache key, and cost record

### 4c. LangGraph principles

- [ ] State: a small typed schema (`TypedDict` or Pydantic); keep large artifacts (HTML, search dumps) by reference, not inlined in every checkpoint
- [ ] Separate input, output and internal state schemas so the API contract stays stable
- [ ] Reducers: explicit for every list or merge field (`Annotated[list, add]` or custom); no hidden overwrites in parallel branches
- [ ] Nodes are small, single-purpose, return partial state updates, and take dependencies by injection
- [ ] Keep decisions in conditional-edge functions that read state and return a route key; keep them pure and unit-tested
- [ ] Subgraphs for reusable stages (research, compliance review) so HCP and consumer graphs share them
- [ ] Parallel fan-out with `Send` for per-section work; bound concurrency
- [ ] Loop limits: a revision counter and `recursion_limit` to stop runaway review loops
- [ ] Checkpointing on Postgres; thread id = run id; `setup()` in migrations
- [ ] Human-in-the-loop: `interrupt()` before publish for medical review; resume with a command; design for a pause of days
- [ ] Streaming: stream updates and custom events to the client; stream tokens only where useful
- [ ] Tool abstraction: tools are named, typed, schema-validated, registered by name, and bound to a node by config, never hardcoded in nodes
- [ ] Structured output for plan, claims and sections; validate and retry once on failure
- [ ] Guardrails: input checks, output compliance node (claims need citations, no off-label or banned phrases), PII filter, prompt-injection defense for fetched web content (treat as data, never as instructions)
- [ ] Retry policy and timeouts per node; cache policy where safe
- [ ] Determinism for tests: injectable fake model and clock; seed where a provider supports it
- [ ] Evals: golden datasets per use case, rubric and LLM-judge scoring, regression gate in CI, online sampling of production runs
- [ ] Graph versioning: the config selects the graph variant; a run records config version, prompt versions and model names in its metadata
- [ ] Pin and test upgrades: LangGraph minors arrive every 1 to 2 months; deprecated APIs remain for at least one minor (verified), so upgrade on a cadence and read release notes
- [ ] Memory: short-term in checkpoints; long-term only in the store, with a retention policy and per-tenant namespaces

## 5. Pluggable, config-driven design

**Everything that changes often is data, validated at startup and selected by name and version; code only provides the mechanisms.** A use-case config names a graph variant, the skills each node may use, the tools and search toggles, references, and model routes. Changing any of them is a config PR.

| Thing | How it is pluggable |
| --- | --- |
| Skill | A folder `configs/skills/<name>/SKILL.md`: YAML front matter (name, version, description, allowed tools, `web_search: true/false`, model hint, references) plus instruction body. Loaded by `SkillRegistry`; a node asks for skills by name |
| Instruction / prompt | Jinja2 templates in `configs/prompts/<name>/<version>.j2`; rendered with state; the version used is recorded in trace metadata |
| Reference | Files in `configs/references/` (style guide, approved claims, brand voice) with an id and version; attached per skill; large ones retrieved by section instead of inlined |
| Tool | `Tool` port + `ToolRegistry`; register by name with a Pydantic args schema; configs list tool names; adding a tool is one adapter and one registration line |
| Web search | `SearchPort`; config sets provider, max results, allowed domains, recency, and on/off per skill; `search_none` adapter makes off a no-op, and tests use a fake |
| LLM provider and model | Nodes request a logical route (`writer_main`, `reviewer_cheap`); LiteLLM config maps routes to real models with fallbacks. Adding a provider is a gateway entry, not a deploy of the app |
| Node | Node factories registered in a dict: `NODE_FACTORIES["draft"]`; the graph builder reads node names from config |
| Graph | `build_graph(cfg, deps)` assembles nodes, edges and subgraphs from the config, so HCP and article variants differ by config plus a few small nodes |
| Output format | A `Renderer` port; HTML renderer uses Jinja templates and JSON schemas per page type |

**Per-use-case versioned config (example)**

```yaml
# configs/usecases/hcp_landing/v2.yaml
id: hcp_landing
version: 2
graph: content_pipeline          # variant name in graphs/builder.py
input_schema: HcpLandingRequest
output: {renderer: html_jinja, template: hcp_landing_page, schema: hcp_page.json}
limits: {max_revisions: 2, max_tokens_per_run: 120000, timeout_s: 600}
human_review: {enabled: true, before: publish}
nodes:
  plan:     {skills: [audience_planner], model: reviewer_cheap}
  research: {skills: [medical_research], tools: [web_search], search: {provider: tavily, max_results: 6, domains: [pubmed.ncbi.nlm.nih.gov, who.int], recency_days: 730}}
  draft:    {skills: [seo_writer, hcp_tone], references: [brand_voice@3, claims_library@5], model: writer_main}
  review:   {skills: [medical_compliance], model: reviewer_cheap}
  render:   {template: hcp_landing_page}
```

**Mechanics that keep this safe**

- Validate every config with Pydantic at startup and in CI; fail fast on unknown skill, tool or route names.
- Pin versions: a request chooses `usecase=hcp_landing&version=2` or the default from `service.yaml`; stored runs record the exact versions, so any output is reproducible and comparable.
- Promote by Git tag and environment overlay (dev uses `v3-draft`, prod uses `v2`).
- Hot reload only in dev; in prod a config change rolls pods, which keeps behavior consistent across replicas.
- Run the eval suite on every config change that touches prompts, skills, references or models; gate the merge on the score and cost delta.
- Keep skills small and composable; put web-search permission in the skill front matter so an auditor can see which skills touch the internet.
- Treat fetched web text as untrusted data in a separate delimited field, never merged into instruction text.

## 6. Observability and cost attribution

**Tag every run with `usecase`, `config_version`, `tenant_id`, `run_id` and `node`, and carry those tags through the API, the graph, the gateway and the trace backend; cost reports then fall out of grouping.**

| Layer | What to capture | Tool |
| --- | --- | --- |
| Request | latency, status, run id, tenant, idempotency key | OpenTelemetry HTTP spans to Cloud Trace, Cloud Monitoring metrics |
| Graph | one trace per run; one span per node with inputs and outputs size, retries, route taken, revision count | Langfuse (or LangSmith) via the LangChain callback handler or OTel |
| LLM call | model, tokens in and out, cached tokens, latency, cost, prompt version | LiteLLM spend logs plus Langfuse generation |
| Tools and search | calls, latency, cache hit, provider cost per call | custom OTel spans and counters |
| Infra | CPU, memory, queue depth, DB and Redis health | Cloud Monitoring dashboards and alerts |
| Quality | eval scores, human-review pass rate, compliance-node rejections | Langfuse scores, nightly eval job |

**Cost attribution recipe**

1. **Per use case:** give each service its own LiteLLM virtual key or team, so spend and budgets are per use case automatically; LiteLLM tracks spend per key, team and user and supports budgets and Langfuse export (verified in its docs and the Langfuse integration page).
2. **Per tenant:** forward the tenant id as the LiteLLM `user` or in request metadata and as a Langfuse `user_id`/tag; budget per tenant where contracts require it.
3. **Per node:** set `metadata={"node": "draft", "usecase": ..., "config_version": ...}` on every model call, passed from the node through your `LLMPort`; Langfuse then groups cost by node, and a node-level dashboard shows where tokens go.
4. **Non-LLM cost:** record search API calls and rendering as counters with a price table in config, and add them to the run cost.
5. **Store a `run_cost` row** in your own Postgres (run id, tenant, usecase, version, per-node tokens and cost, search cost, total) written at run end from the gateway data. This is your invoice-grade source of truth and survives changing trace vendors.
6. **Alerts and limits:** per-run token ceiling in config, daily budget per use case and tenant, an alert at 80 percent, and a dashboard of cost per accepted output.

**Pitfalls**

- Do not count the same call twice by tracing it in both the app and the gateway as separate generations; make the gateway the source of LLM cost, and the app the source of graph structure.
- Redact PII and large prompts before export if your policy requires it; sample traces at high volume.
- Cost per run varies a lot with revision loops, so track cost per accepted output, not only per call.

## 7. Mapping the DocVidhya example, with a code skeleton

**One service, two use-case configs, one shared pipeline graph:** `hcp_landing` (HTML page for HCPs) and `consumer_article` (patient-friendly article) share the plan, research, draft, review and render stages, and differ in skills, references, tone, compliance strictness and renderer template. Use two config files rather than two services, since they share data, skills and ops; split into two services only if their scaling or ownership diverges.

| Stage | Node | Skills (examples) | Web search | Notes |
| --- | --- | --- | --- | --- |
| 1 | `plan` | audience\_planner | off | Outline and claims list as structured output |
| 2 | `research` (subgraph) | medical\_research | on, domain allow-list | Fan out per claim with `Send`; cache in Redis |
| 3 | `draft` | seo\_writer, hcp\_tone or consumer\_tone | off | Uses brand and claims references |
| 4 | `review` | medical\_compliance | off | Loops back to draft up to `max_revisions` |
| 5 | `human_gate` | none | off | `interrupt()` for medical reviewer (HCP strict, consumer optional) |
| 6 | `render` | none | off | Jinja2 template to sanitized HTML, written to GCS |

**State, ports and a node (simplified, not run against a live model)**

```python
# src/docvidhya_content/graphs/state.py
from operator import add
from typing import Annotated, TypedDict

class RunState(TypedDict, total=False):
    request: dict                       # validated input (HcpLandingRequest etc.)
    plan: dict
    claims: Annotated[list[dict], add]  # reducer: parallel research appends
    draft: dict                         # structured sections, not raw HTML
    review: dict                        # {approved: bool, issues: [...]}
    revisions: int
    html_ref: str                       # pointer to stored HTML, not inlined

# src/docvidhya_content/ports/llm.py
from typing import Protocol, TypeVar
from pydantic import BaseModel
T = TypeVar("T", bound=BaseModel)

class LLMPort(Protocol):
    async def structured(self, *, route: str, system: str, user: str,
                         schema: type[T], meta: dict) -> T: ...

# src/docvidhya_content/graphs/nodes/draft.py
def make_draft_node(llm: LLMPort, skills: SkillRegistry, refs: ReferenceStore, cfg: NodeCfg):
    async def draft(state: RunState) -> dict:
        system = skills.compose(cfg.skills) + refs.render(cfg.references)
        out = await llm.structured(
            route=cfg.model, system=system, user=render_prompt("draft", state),
            schema=DraftSections,
            meta={"node": "draft", "usecase": state["request"]["usecase"]},
        )
        return {"draft": out.model_dump(), "revisions": state.get("revisions", 0)}
    return draft
```

```python
# src/docvidhya_content/graphs/builder.py
from langgraph.graph import StateGraph, START, END
from langgraph.types import interrupt

def route_after_review(state: RunState, max_rev: int) -> str:
    if state["review"]["approved"] or state.get("revisions", 0) >= max_rev:
        return "human_gate"
    return "draft"

def build_graph(cfg: UseCaseCfg, deps: Deps, checkpointer):
    g = StateGraph(RunState)
    g.add_node("plan", make_plan_node(deps.llm, deps.skills, cfg.nodes["plan"]))
    g.add_node("research", build_research_subgraph(cfg, deps))   # compiled subgraph
    g.add_node("draft", make_draft_node(deps.llm, deps.skills, deps.refs, cfg.nodes["draft"]))
    g.add_node("review", make_review_node(deps.llm, deps.skills, cfg.nodes["review"]))
    g.add_node("human_gate", make_gate_node(cfg.human_review))   # calls interrupt(...) if enabled
    g.add_node("render", make_render_node(deps.renderer, deps.store, cfg.output))
    g.add_edge(START, "plan")
    g.add_edge("plan", "research")
    g.add_edge("research", "draft")
    g.add_edge("draft", "review")
    g.add_conditional_edges("review", lambda s: route_after_review(s, cfg.limits.max_revisions),
                            {"draft": "draft", "human_gate": "human_gate"})
    g.add_edge("human_gate", "render")
    g.add_edge("render", END)
    return g.compile(checkpointer=checkpointer)
```

```python
# src/docvidhya_content/api/routers/v1/runs.py  (shape only)
@router.post("/v1/runs", status_code=202)
async def create_run(req: RunRequest, ctx: Ctx = Depends(get_ctx), idem: str | None = Header(None, alias="Idempotency-Key")):
    cfg = ctx.configs.get(req.usecase, req.version)          # versioned config
    run = await ctx.runs.create(req, cfg, tenant=ctx.tenant, idem=idem)
    ctx.queue.enqueue(run.id)                                # worker invokes graph with thread_id=run.id
    return {"run_id": run.id, "config_version": cfg.version}

# worker: await graph.ainvoke(input, config={"configurable": {"thread_id": run.id},
#   "recursion_limit": 40, "metadata": {"tenant": ..., "usecase": ..., "config_version": ...}})
# resume after review: graph.ainvoke(Command(resume={"approved": True}), same config)
```

```python
# src/docvidhya_content/bootstrap.py (composition root, shape only)
async def build_app_context(settings: Settings) -> Ctx:
    llm = LiteLLMAdapter(base_url=settings.llm_gateway_url, key=settings.llm_virtual_key)
    search = SEARCH_ADAPTERS[settings.search_provider](settings)     # or search_none
    skills = SkillRegistry.load("configs/skills"); refs = ReferenceStore.load("configs/references")
    configs = UseCaseConfigs.load("configs/usecases", skills=skills, tools=ToolRegistry(search))
    saver_cm = AsyncPostgresSaver.from_conn_string(settings.database_url)  # enter on startup
    ...
```

**Differences between the two use cases live only in config:** consumer article uses `consumer_tone`, a reading-level reference, a lighter compliance skill, human review optional, and the `consumer_article` Jinja template; the HCP page uses clinical references, a strict claims library with required citations, mandatory human review, and the landing-page template and JSON schema.

**First build order:** (1) ports, fakes and the graph with a fake LLM; (2) config loader and registries; (3) LiteLLM adapter and one real run; (4) FastAPI, Postgres checkpointer, queue; (5) tracing and cost rows; (6) evals and CI; (7) Helm chart and staging. Verify the exact import paths and checkpointer setup against the LangGraph 1.x docs when you implement, since APIs shift between minors.

## 8. Security

**Apply defense in depth across identity, secrets, network, data, the model and prompt layer, and the supply chain, with audit logs tying them together.** These are recommendations for a healthcare-content workload on GCP; DRL's security and regulatory teams should confirm which rules apply (data-protection law, pharma advertising codes).

| Layer | Controls |
| --- | --- |
| IAM and least privilege | One Google service account per service and environment via Workload Identity; narrow roles on named resources (one bucket, named secrets, Cloud SQL client); no project-wide Editor or Owner; block service-account key creation with the Organization Policy `iam.disableServiceAccountKeyCreation`; human access through groups with just-in-time elevation; review with Policy Analyzer and IAM Recommender |
| API authentication | OIDC/JWT validation on every route (DRL IdP or IAP), scopes per route, tenant claim checked against the resource; admin and config endpoints internal-only |
| Secrets | Secret Manager with versions and rotation; mounted at runtime, never baked into images; provider keys only in LiteLLM, apps hold a revocable virtual key with a budget; Jenkins credentials scoped per folder; `gitleaks` in the pipeline and a pre-commit hook |
| Network and VPC | Private GKE nodes, Cloud SQL and Memorystore on private IP, VPC Service Controls perimeter around GCS, Secret Manager and Cloud SQL, default-deny Kubernetes NetworkPolicies, Cloud NAT with a domain allow-list for search and model hosts, Cloud Armor in front of the load balancer |
| Data protection | TLS everywhere, encryption at rest by default (CMEK if DRL policy requires), GCS uniform bucket-level access with public access prevention, signed URLs with short expiry, bucket retention and object versioning for published HTML, backups tested by restore |
| PII, PHI and healthcare content | Design the service so inputs carry no patient data; add an input filter that rejects or redacts identifiers (Cloud DLP / Sensitive Data Protection or a local detector) before any model call; keep data-residency and provider retention settings aligned with DRL policy (zero-retention agreements where available); keep claims traceable to citations; keep a mandatory medical-review gate with a recorded reviewer for HCP content; store approvals with the config version |
| Prompt injection and guardrails | Treat all fetched web text and user input as untrusted data in delimited fields; never let it change tool lists or instructions; web search restricted to allow-listed domains where the skill demands it; tool calls validated against schemas and per-skill allow-lists; no tool can write outside its bucket prefix; output guardrail node checks for banned claims, missing citations, unsafe HTML; sanitize HTML (nh3) and set a strict Content-Security-Policy when pages are served; SSRF defenses (block metadata IP, private ranges) in any fetch tool; per-run token, tool-call and cost ceilings to limit abuse |
| Audit logs | Enable Cloud Audit Logs (Admin Activity is on by default; turn on Data Access logs for GCS, Secret Manager and Cloud SQL), export to a locked log bucket or BigQuery with retention per policy; application audit events (who ran what, config version, reviewer decision, publish) written as structured logs and to a Postgres table |
| Supply chain | `uv.lock` with hashes, `pip-audit` in Jenkins, Trivy image scan failing on HIGH and CRITICAL, Artifact Registry vulnerability scanning, minimal non-root base image, SBOM per build, cosign signing with Binary Authorization on GKE so only signed images from your registry run, Renovate or scheduled dependency updates |
| Jenkins hardening | Controller not used for builds, agents as ephemeral pods, role-based access, credentials not echoed, pipeline-as-code reviewed by pull request, restricted shared-library changes, audit of who approved prod promotion |
| Rate limits and abuse | Per-tenant quotas at Cloud Armor and in Redis, request size limits, maximum concurrent runs per tenant, idempotency keys |
| Incident readiness | Runbooks for key leak (rotate in Secret Manager and LiteLLM), bad output published (unpublish from GCS, revoke signed URLs, trace the config version), provider outage (route fallback) |

**Security tests to automate:** a prompt-injection test set in the evals (web pages that try to override instructions), HTML-sanitizer tests, authorization tests that a tenant cannot read another tenant's runs or GCS prefixes, and a dependency and image scan on every build.

## 9. Logging and monitoring

**Use GCP's native stack for the service (Cloud Logging, Cloud Monitoring, Cloud Trace, Error Reporting) and Langfuse for LLM-specific traces, and join the two with one trace id.** Cloud services give infrastructure and SLO alerting; Langfuse gives prompts, token costs and eval scores that Cloud Monitoring does not understand.

| Signal | Design |
| --- | --- |
| Logging | JSON to stdout (structlog); GKE and Cloud Run ingest it into Cloud Logging. Fields: `severity`, `message`, `run_id`, `tenant_id`, `usecase`, `config_version`, `node`, `trace` (format `projects/PROJECT/traces/TRACE_ID`) so logs link to traces. Never log prompts, retrieved text or PII at INFO; log sizes and hashes, and keep full prompts only in the trace backend with access control |
| Log routing and retention | Log buckets per environment with retention (for example 30 days app logs, longer for audit); sinks to BigQuery for cost and usage analysis; exclusion filters for health-check noise; log-based metrics for domain events (`run_failed`, `compliance_rejected`, `revision_limit_hit`) |
| Metrics | OpenTelemetry or Managed Service for Prometheus metrics into Cloud Monitoring: request rate, latency histogram, error rate, run duration by use case, queue depth and age, node duration, revisions per run, tokens and cost per run, search calls, cache hit rate, human-review wait time, DB pool use |
| Tracing | OpenTelemetry SDK with the Cloud Trace exporter for HTTP, DB, Redis, queue and GCS spans; propagate W3C `traceparent` to LiteLLM so gateway spans share the trace; Langfuse holds the node and generation view of the same run |
| Dashboards | Cloud Monitoring dashboards per service: golden signals, queue, run outcomes, cost per use case and tenant (from BigQuery), dependency health (Cloud SQL, Memorystore, gateway), eval score trend from Langfuse |
| Uptime and health | Uptime checks on `/readyz` through the load balancer; GKE liveness, readiness and startup probes; synthetic canary run on staging every few minutes with a tiny fixed request |
| Errors | Error Reporting groups exceptions; each deploy tagged with image sha and config version so a regression is traceable |

**Suggested SLOs (starting points to tune after real traffic)**

| SLI | Target | Window |
| --- | --- | --- |
| API availability (non-5xx on run create and get) | 99.5 percent | 30 days |
| Run success rate (completed or in human review, not failed) | 97 percent | 30 days |
| Run latency, create to ready for review | 90 percent under 5 minutes for article, under 8 minutes for HCP page | 7 days |
| Output quality | Eval pass rate on golden set at or above baseline minus 2 points | each release |
| Cost per accepted output | Under budget set per use case | 7 days |

**Alert rules (Cloud Monitoring alerting policies)**

- Page: SLO burn rate high on availability or run success (fast and slow windows); queue age above threshold; readiness check failing; Cloud SQL or Memorystore unavailable; LiteLLM gateway error rate high.
- Ticket or chat: provider rate-limit errors rising; fallback model use above normal; cost per run or daily spend above 80 percent of budget; compliance-rejection rate spike; revision-limit hits rising; cache hit rate drop; certificate or secret nearing expiry; DLQ not empty.
- Route pages to the on-call channel (PagerDuty or Google Chat), tickets to the team channel; every alert links a runbook.

**Operating practices:** one dashboard and alert set generated from the service template so every use case looks the same; review alerts monthly for noise; sample traces in production (for example 10 percent plus all errors and all human-review runs); keep log access under IAM, since logs can hold business content; test alerting in staging by injecting failures; record run, config and model versions on every trace so incidents can be replayed with the same configuration.

## 10. Infra diagram source (Eraser)

**Paste this into a new Eraser cloud-architecture diagram (Diagram-as-code) to get the full infra picture.** It was written from the report and has not been rendered, so expect to fix small syntax or icon names on first paste.

```
title LangGraph agent microservice on GCP

Developers [icon: users]
Git repo [icon: github]
Jenkins [icon: jenkins]

CI/CD [icon: tool] {
  Jenkins agents on GKE [icon: kubernetes]
  Trivy and gitleaks scans [icon: shield]
  Artifact Registry [icon: gcp-artifact-registry]
}

Clients [icon: users]
Cloud Armor [icon: gcp-cloud-armor]
Cloud Load Balancing [icon: gcp-cloud-load-balancing]

GCP VPC (private) [icon: gcp-vpc] {
  GKE cluster [icon: gcp-google-kubernetes-engine] {
    API service (FastAPI + LangGraph) [icon: python]
    Worker (graph runs) [icon: python]
    LiteLLM gateway [icon: api]
    OTel collector [icon: opentelemetry]
  }
  Cloud Tasks or Pub/Sub [icon: gcp-pubsub]
  Cloud SQL Postgres [icon: gcp-cloud-sql]
  Memorystore Redis [icon: gcp-memorystore]
  Secret Manager [icon: gcp-secret-manager]
  Cloud NAT [icon: gcp-cloud-nat]
}

GCS buckets (outputs, references, artifacts) [icon: gcp-cloud-storage]

Observability [icon: monitor] {
  Cloud Logging [icon: gcp-cloud-logging]
  Cloud Monitoring [icon: gcp-cloud-monitoring]
  Cloud Trace [icon: gcp-cloud-trace]
  Langfuse [icon: eye]
}

External [icon: globe] {
  LLM providers [icon: openai]
  Web search APIs [icon: search]
}

Developers > Git repo
Git repo > Jenkins
Jenkins > Jenkins agents on GKE
Jenkins agents on GKE > Trivy and gitleaks scans
Trivy and gitleaks scans > Artifact Registry
Artifact Registry > GKE cluster: deploy by Helm

Clients > Cloud Armor
Cloud Armor > Cloud Load Balancing
Cloud Load Balancing > API service (FastAPI + LangGraph)
API service (FastAPI + LangGraph) > Cloud Tasks or Pub/Sub
Cloud Tasks or Pub/Sub > Worker (graph runs)
API service (FastAPI + LangGraph) > Cloud SQL Postgres
Worker (graph runs) > Cloud SQL Postgres: checkpoints
Worker (graph runs) > Memorystore Redis
Worker (graph runs) > GCS buckets (outputs, references, artifacts)
API service (FastAPI + LangGraph) > Secret Manager
Worker (graph runs) > LiteLLM gateway
LiteLLM gateway > Cloud NAT
Cloud NAT > LLM providers
Cloud NAT > Web search APIs

API service (FastAPI + LangGraph) > OTel collector
Worker (graph runs) > OTel collector
OTel collector > Cloud Trace
OTel collector > Cloud Monitoring
API service (FastAPI + LangGraph) > Cloud Logging
LiteLLM gateway > Langfuse: LLM traces and cost
Worker (graph runs) > Langfuse
```

## 11. GCP services and ownership

**Developers own the service code and configs; DevOps owns the GCP resources, pipeline and access; security, data and compliance teams own the controls around them.** The split below is a starting proposal to agree with DRL's teams. Service names are Google Cloud products; the swagger domain is a placeholder because DRL's real domain is not known.

| Service | Purpose | Developer scope | DevOps scope | Other scopes |
| --- | --- | --- | --- | --- |
| GKE (private cluster) | Runs api, worker, LiteLLM and OTel collector pods | Dockerfile, Helm values for the app, probes, resource requests | Cluster, node pools, autoscaling, KEDA, upgrades, NetworkPolicies, Jenkins agent pods | Security: pod security, Binary Authorization |
| Cloud Run (optional) | Lighter host for short synchronous services | Container and env config | Service, min and max instances, VPC connector | Cost owner reviews limits |
| Artifact Registry | Stores signed container images | Image tags, SBOM output | Repos, retention, scanning, push permissions for Jenkins | Security: vulnerability policy |
| Cloud SQL Postgres | LangGraph checkpoints and store, run records, cost rows | Migrations, schema, queries, checkpointer `setup()` job | Instance, HA, backups, PITR, private IP, pooling, upgrades | Data team: retention, access; compliance: audit |
| Memorystore Redis | Cache, rate limits, idempotency keys | Key design, TTLs, cache policy | Instance sizing, auth, TLS, failover | None |
| Cloud Storage (GCS) | Generated HTML, references, eval datasets | `BlobStore` adapter, object naming, signed URL use | Buckets, versioning, lifecycle, IAM, CMEK if required | Content and compliance team: retention and publish approval |
| Secret Manager | Gateway virtual key, DB credentials, API keys | Read secrets by name through config | Create, rotate, grant access per service account | Security: rotation policy |
| Cloud Tasks or Pub/Sub | Dispatch and retry long runs, dead-letter | Message schema, idempotent handlers | Queues, DLQ, ack deadlines, KEDA scaler | None |
| Cloud Load Balancing | HTTPS entry, managed certificates | Health endpoints `/healthz`, `/readyz` | LB, backends, certificates, timeouts, SSE settings | Network team: IPs and routing |
| Cloud Armor | WAF and rate limits at the edge | Provide expected request sizes and paths | Policies, rules, tuning | Security: rule sign-off |
| Cloud DNS | Names for the API and Swagger | Required hostnames | Zones, records, per-environment hostnames | Network or IT: owns the parent domain |
| Identity-Aware Proxy or OIDC | Authenticate callers and Swagger users | JWT validation, scopes, tenant claim | IAP or IdP integration, OAuth clients, allowed groups | Security and IT: group membership |
| VPC, Private Service Connect, Cloud NAT | Private networking and one egress path | Declare external hosts the app calls | Subnets, private access, NAT, egress allow-list, firewall rules | Network and security teams |
| VPC Service Controls | Data-exfiltration perimeter | Report blocked calls found in testing | Perimeter, access levels, dry-run before enforce | Security |
| IAM and Workload Identity | Least-privilege access for pods and Jenkins | Request needed permissions | Service accounts, bindings, org policies, reviews | Security: periodic access review |
| Cloud Logging | Central logs and audit logs | Structured JSON logs with run, tenant, trace fields | Log buckets, sinks, retention, log-based metrics | Compliance: audit-log retention |
| Cloud Monitoring | Metrics, dashboards, SLOs, alerts | Emit app metrics, define SLIs | Alert policies, notification channels, on-call routing | Product owner: SLO targets |
| Cloud Trace and Error Reporting | Request traces and grouped errors | OpenTelemetry instrumentation | Exporter permissions, sampling settings | None |
| Cloud KMS (optional) | Customer-managed encryption keys | None | Keys, rotation, grants | Security |
| Jenkins (outside GCP products) | Build, test, scan, deploy | Jenkinsfile stages for the repo | Controller, agents, credentials, shared library, prod approval | Security: pipeline policy |

**Swagger DNS pattern (placeholder).** Serve API docs at `swagger.<env>.<your-domain>`, for example `swagger.dev.example.com`, with a Cloud DNS record pointing to the load balancer and the route protected by IAP or OIDC so only DRL staff can open it. Disable the docs routes in prod, or restrict them to an internal hostname, unless external users need them. Use the same pattern for the API itself (`api.<env>.<your-domain>`), one hostname per environment, with certificates issued by Google-managed certificates.

## 12. Authentication with Microsoft Entra ID

**Recommendation: every service validates Entra ID access tokens itself through one shared FastAPI auth dependency (option a), with Cloud Armor and a private ingress as the edge, and add gateway-level JWT checks later only if a central policy point is needed.** It is the least work, it works the same locally, in tests and on any cluster, and it keeps authorization decisions next to the data. Calls between your own services use Entra client-credentials tokens with no stored secret, using federated credentials from the GCP workload identity.

**Why not rely on IAP or a gateway alone:** Google's IAP external-identities flow runs through Identity Platform with OIDC providers, but the current doc page does not name Entra ID, documents setup for Cloud Run only, and says IAM cannot be used for authorization with external identities ([IAP docs](https://docs.cloud.google.com/iap/docs/enable-external-identities)). Treat IAP with Entra as unproven until DRL tests it. A gateway-only check also leaves services open to anything that reaches them inside the cluster.

| Option | Effort | Security | Verdict |
| --- | --- | --- | --- |
| (a) Each service validates Entra JWTs through a shared library | Low: one library, one dependency per route | Strong: no bypass if the network is breached; per-service audience and scopes | **Recommended now** |
| (b) Edge gateway or IAP only | Medium: gateway setup, unproven IAP plus Entra path, policy per route | Weaker: internal callers and misrouted traffic skip the check | Reject as the only layer |
| (c) Gateway first plus in-service validation | Highest: two places to configure and debug | Strongest | Adopt later as an add-on, since (a) is already its second layer |

**Entra setup per service**

- Register one API app per microservice. Set its Application ID URI (for example `api://<client-id>`), expose delegated scopes (for example `content.generate`, `content.read`), and define app roles for callers that are services (for example `Content.Service`) and for user roles (for example `Reviewer`).
- Register one SPA app for the front end, with the API scopes it needs, and one confidential or federated client per calling service.
- Set the API app's access-token version to 2 (the manifest field is `requestedAccessTokenVersion`) so tokens carry the v2 issuer, and keep each API single-tenant unless DRL needs guests from other tenants.
- Use groups or app roles for authorization, not email domains; assign users and groups to the app and require assignment, so Entra refuses tokens for people who are not assigned.

**What every service must check on every token (verified against [Microsoft's access-token guidance](https://learn.microsoft.com/en-us/entra/identity-platform/access-tokens)):** valid signature using the key picked by `kid` from the tenant's discovery keys; `iss` matches the expected tenant issuer exactly (`https://login.microsoftonline.com/<tenant-id>/v2.0`); `aud` is this service's own identifier only (accepting other audiences is the confused-deputy problem); `exp` and `nbf`; and `tid` equals the expected tenant. As general Entra practice, which that page does not cover, also check `scp` (delegated scopes, user tokens) or `roles` (app roles, service tokens) for the route, and reject tokens that do not match the caller type.

**Keys and caching.** Microsoft rotates signing keys, so the app must refresh them automatically; the guidance suggests checking for key updates about every 24 hours ([signing-key rollover](https://learn.microsoft.com/entra/identity-platform/signing-key-rollover)). Cache the key set in memory per process, and when a token arrives with an unknown `kid`, refetch once (with a short rate limit) before rejecting. Do not call Entra on every request.

**Front-end login.** Use MSAL (MSAL.js for the SPA) with the authorization code flow and PKCE, request the API scopes, and send the access token as `Authorization: Bearer` to the API. Never use the implicit flow, never put tokens in local storage if you can avoid it (prefer MSAL's in-memory or session cache with short lifetimes), and never send ID tokens to APIs.

**Service-to-service**

| Case | Use | Notes |
| --- | --- | --- |
| Service calls another service as itself | Client credentials with a federated identity credential | Entra trusts the workload's Google identity, so no client secret is stored; Microsoft lists Google Cloud and GKE as supported sources ([workload identity federation](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation)). Callee checks `roles` |
| Service calls another service as the user | On-behalf-of flow | Only when the downstream must know the user, for audit or per-user permissions; callee checks `scp` and `sub` |
| Fallback if federation is not ready | Client credentials with a certificate or secret from Secret Manager | Rotate it; treat as temporary |
| Google-signed ID tokens between services | Not recommended here | Needs a second validator and a second identity model; keep one path through Entra |

Federation constraint to remember: the federated credential's `issuer`, `subject` and `audience` must match the token's values exactly, case-sensitively, and Entra-issued tokens cannot be used as the external token. Test the Google-to-Entra exchange early, since it is the least common step.

**Swagger protection.** Keep `/docs` and `/openapi.json` behind the same validation, and give Swagger UI an OAuth login (authorization code with PKCE against a dedicated Entra SPA registration) so developers get tokens in the browser. Disable the docs routes in prod, or serve them only on an internal hostname, as in section 11. Never ship a client secret in the Swagger config.

**Fit with the folder structure.** The auth logic is an adapter behind a port, so tests use a fake and a later gateway is optional.

```
src/docvidhya_content/
  ports/auth.py              # TokenVerifier Protocol, Principal model
  adapters/auth_entra.py     # JWT validation against Entra discovery keys
  api/auth.py                # FastAPI dependencies: require_user, require_service, require_scope
  settings.py                # tenant_id, expected audience, allowed scopes and roles
```

```python
# ports/auth.py
class Principal(BaseModel):
    subject: str; tenant_id: str; scopes: set[str] = set(); roles: set[str] = set(); is_service: bool

class TokenVerifier(Protocol):
    async def verify(self, token: str) -> Principal: ...

# adapters/auth_entra.py  (illustrative, not run; uses PyJWT's PyJWKClient)
class EntraVerifier:
    def __init__(self, tenant_id: str, audience: str):
        self.issuer = f"https://login.microsoftonline.com/{tenant_id}/v2.0"
        self.audience, self.tenant_id = audience, tenant_id
        self.jwks = jwt.PyJWKClient(f"https://login.microsoftonline.com/{tenant_id}/discovery/v2.0/keys")

    async def verify(self, token: str) -> Principal:
        try:
            key = await run_in_threadpool(self.jwks.get_signing_key_from_jwt, token)
            c = jwt.decode(token, key.key, algorithms=["RS256"], audience=self.audience,
                           issuer=self.issuer, options={"require": ["exp", "iss", "aud", "tid"]})
        except jwt.PyJWTError as e:
            raise Unauthorized("invalid token") from e
        if c["tid"] != self.tenant_id: raise Unauthorized("wrong tenant")
        return Principal(subject=c.get("oid") or c["sub"], tenant_id=c["tid"],
            scopes=set(c.get("scp", "").split()), roles=set(c.get("roles", [])), is_service="scp" not in c)

# api/auth.py
bearer = HTTPBearer(auto_error=False)
async def current_principal(creds=Depends(bearer), v: TokenVerifier = Depends(get_verifier)) -> Principal:
    if not creds: raise HTTPException(401, headers={"WWW-Authenticate": "Bearer"})
    return await v.verify(creds.credentials)

def require_scope(scope: str):
    def dep(p: Principal = Depends(current_principal)) -> Principal:
        if scope not in p.scopes and "Content.Service" not in p.roles: raise HTTPException(403)
        return p
    return dep

@router.post("/v1/runs", status_code=202)
async def create_run(req: RunRequest, p: Principal = Depends(require_scope("content.generate"))): ...
```

PyJWT's key client caches keys and fetches on an unknown `kid`; confirm its cache lifetime settings against its docs, and run the sync client off the event loop as shown. Alternatives are `msal`-based helpers or Microsoft's own libraries; a small custom adapter keeps the dependency count and the code you must audit low.

**Operational rules**

- Take tenant id, audience and scopes from settings, never from the token or the request.
- Put the tenant and subject on every log line, trace and cost record from the `Principal`, so section 6 attribution comes from the verified identity.
- Test: expired, wrong audience, wrong issuer, wrong tenant, unknown `kid`, missing scope, and service token on a user-only route.
- Keep access tokens short-lived and use refresh only in the front end.
- Log failed auth attempts as audit events, without logging the token.
- Verify one open item with DRL's Entra admin: whether guests, conditional access or app-assignment requirements apply.

## 13. Cloud Storage layout and added resources (DEV)

This section adds what the first design left out: how Cloud Storage is organised for skills, skill resources, gates and agent artifacts, and the new dependencies on the Knowledge Service and Entra ID. The updated drawings are pages 1 and 2 of `drl-infra-architecture-v3.drawio`.

### Buckets and prefixes

Two buckets per environment, uniform bucket-level access, regional with the region left as a placeholder. The split lets IAM differ: only the admin path writes configuration, while workers write outputs.

| Bucket | Prefix | Content | Versioning and lifecycle | Who writes |
| --- | --- | --- | --- | --- |
| `hcp-config` | `skills/{skill_id}/v{n}/SKILL.md` | Approved skill files | Object versioning on, no deletes | Admin API only |
| `hcp-config` | `skill-resources/{skill_id}/v{n}/` | References, templates, `docx_config.json` | Same | Admin API only |
| `hcp-config` | `gates/{gate_id}/v{n}.json` | Gate definitions | Same | Admin API only |
| `hcp-config` | `instructions/{project_id}/v{n}.md` | Project instructions | Same | Admin API only |
| `hcp-artifacts` | `artifacts/{project}/{session}/{doc_key}/v{n}` | Agent outputs: Word, Markdown, HTML packages | Versioned; noncurrent versions move to Nearline after 30 days | hcp-worker |
| `hcp-artifacts` | `images/{project}/{session}/{slot}.png` | Generated images | Same | hcp-worker |
| `hcp-artifacts` | `uploads-staging/` | Gate and image uploads before processing | Deleted after 7 days | hcp-api |
| `hcp-artifacts` | `exports/` | Zipped packages for download | Deleted after 14 days | hcp-worker |

The skills registry keeps its governance fields in Cloud SQL, not in the bucket: version, status (only Approved items are live), approver, approval date, a 16-character SHA-256 content hash and the GCS object generation. A branch of a session copies artifact objects with a server-side copy.

### Other resources added to the design

- **Knowledge Service.** HCP calls it over the cluster network for evidence search, retrieval and knowledge-base upload, with an Entra token. See the separate RAG report.
- **Entra ID.** Shown in the edge lane as the token issuer; HCP validates tokens with the shared library.
- **Cloud SQL contents.** The `hcp` database now lists projects, sessions, messages, jobs, gate instances, skill metadata, the artifact registry, brand and collection registry, LangGraph checkpoints and cost rows.
- **LiteLLM.** One gateway for chat and image generation; HCP and the Knowledge Service each run their own copy.
- **DEV sizing.** One replica each of api and worker, zonal Cloud SQL, basic-tier Memorystore. UAT and prod add replicas, HA and PITR.

## 14. DEV sizing

Source key: **doc** = the Knowledge Service and HCP input document, **est** = my estimate, to confirm with DevOps. The earlier sections gave no numbers, so this table is the sizing reference for DEV.

| Item | Size | Source |
| --- | --- | --- |
| hcp-api | 1 vCPU, 1 GiB request; limit 1 vCPU, 2 GiB; 1 replica | doc (1 vCPU / 1-2 GB) |
| hcp-worker | 1 vCPU, 2 GiB request; limit 2 vCPU, 4 GiB; 1 replica | doc (1-2 vCPU / 2-4 GB) |
| LiteLLM (HCP copy) | 0.5 vCPU, 1 GiB request; limit 1 vCPU, 2 GiB | est |
| OTel collector (HCP copy) | 0.25 vCPU, 256 MiB request; limit 0.5 vCPU, 512 MiB | est |
| GKE node pool (HCP only) | 2 × e2-standard-4 (4 vCPU, 16 GB each; 8 vCPU / 32 GB in total), autoscale 2 to 3, 100 GB boot disk | est |
| Cloud SQL `hcp` | 2 vCPU, 8 GB, 20 GB SSD, autoresize, zonal | doc tier (50 GB disk for prod), disk est |
| Memorystore Redis | 1 GB, basic tier | est |
| GCS `hcp-config` | Under 1 GB; versioned | est |
| GCS `hcp-artifacts` | About 10 GB at start; the POC held 320 MB in 2,100 files and the doc plans for tens of GB | doc and est |
| Artifact Registry | Under 10 GB | est |

HCP requests total about 5.0 vCPU and 10.75 GiB including its own LiteLLM, OTel and Langfuse (sized below). That uses about 64% of the CPU and 42% of the memory the two-node pool can allocate, and a third node is added when HCP workers scale out. The Knowledge Service has its own node pool and its own copies of these three components, sized in its report. UAT and prod move to 2 or more replicas per service, HA Cloud SQL with PITR and standard-tier Memorystore.

### LiteLLM and Langfuse

The LiteLLM row above (0.5 vCPU, 1 GiB request) is LiteLLM alone and does not include Langfuse. Langfuse runs in our GKE cluster, self-hosted, as HCP's own instance; the Knowledge Service runs its own. Its sizing is an estimate for DEV; the Langfuse v3 chart needs web, worker, ClickHouse and Redis, with Postgres and blob storage outside the pods.

| Langfuse part | Request / limit | Storage | Source |
| --- | --- | --- | --- |
| langfuse-web | 0.5 / 1 vCPU, 1 / 2 GiB | none | est |
| langfuse-worker | 0.5 / 1 vCPU, 1 / 2 GiB | none | est |
| ClickHouse | 1 / 2 vCPU, 4 / 6 GiB | 20 GiB SSD persistent disk | est |
| Redis (in-cluster) | 0.25 / 0.5 vCPU, 0.5 / 1 GiB | none, no eviction | est |
| Postgres | A `langfuse` database on the `hcp` Cloud SQL instance | 5 GB of the 20 GB disk | est |
| Event and media blobs | GCS bucket `langfuse-events`, 30-day lifecycle | Under 5 GB | est |

Langfuse pods total about 2.25 vCPU and 6.5 GiB of requests.
