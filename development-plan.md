# Search-as-a-Service — Phased Development Plan

> Project: 388-search-as-a-service · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the three `data-model-suggestion-*.md` files. The configuration/control-plane schema follows **Data Model Suggestion 1 (Entity-Centric Normalized Relational)** because the MVP and v1.1 scope require fine-grained API-key scoping, per-field relevance tuning, and A/B experimentation — all of which benefit from referential integrity and independent updatability. High-volume `query_log` and `audit_log` remain partitioned, exactly as that model prescribes.

---

## Core Requirements Synthesis

**What it does:** A managed, AI-native search platform that handles full-text (BM25), vector (ANN), and hybrid (RRF) retrieval behind a single REST API, with relevance tuning, multi-tenancy, analytics, and AI-driven relevance/operations assistance.

**Who uses it:** Product engineering teams adding search or RAG retrieval to applications; platform teams consolidating multiple search backends behind one managed service.

**Key differentiators (AI-native):** ML-inferred field weights and lexical/vector ratios from query logs; LLM-powered synonym discovery and intent classification; natural-language result-ranking explanations; cost prediction and cheaper-strategy suggestions; built-in relevance evaluation (A/B with IR metrics) — all gaps the research flags as underserved.

**Deployment model:** Self-hosted and managed cloud; REST API + SDKs (JS, Python) as the primary surface; an MCP server for AI-agent integration; PostgreSQL-native mode on the backlog.

**Standards to implement:** BM25 (k1=1.2, b=0.75 defaults), RRF (k=60), HNSW (ef_construction/m/ef_search), OpenAPI 3.2, JSON Schema 2020-12, RFC 9110/8288 (HTTP + Link-header pagination), RFC 6749/7519 (OAuth2 client-credentials + JWT), OWASP API Security Top 10 (BOLA isolation, rate limiting), GDPR Article 32 (encryption, erasure, audit), MCP.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | Python 3.12 | The product is embedding-, LLM-, and ML-heavy (synonym discovery, intent classification, field-weight inference, result explanation). Python has first-class clients for OpenAI/Cohere/HuggingFace, FAISS, and IR tooling. SDK parity for JS is a thin generated client. |
| API framework | FastAPI | Native OpenAPI 3.1/JSON-Schema-2020-12 generation (a stated DX differentiator), Pydantic v2 validation for document/query DSL, async I/O for fan-out to lexical + vector + embedding backends. |
| Lexical search engine | Tantivy (via `tantivy-py`) | Rust/Lucene-equivalent BM25 used by ParadeDB; production-grade scoring with tunable k1/b, no JVM, embeddable in-process. Avoids Elastic/SSPL licence entanglement. |
| Vector index | FAISS (HNSW) | De-facto ANN reference (MIT licence), HNSW gives recall@k 0.90–0.99 at sub-ms latency; `ef_construction`/`m`/`ef_search` map directly to the data model. Per-index in-process index with disk snapshot. |
| Sparse vectors (v1.1) | SPLADE-style via local HF model | ELSER-like sparse retrieval without external GPU; matches the "no external ML infra" differentiator. |
| Control-plane DB | PostgreSQL 16 | Data Model Suggestion 1 schema; JSONB for document_schema/field_weights/boosting_rules; declarative range partitioning for query_log/audit_log/documents_meta. pgvector available later for the backlog Postgres-native mode. |
| Cache / rate limiter / queue | Redis 7 | Config cache (compiled index config keyed by config_hash), token-bucket rate limiting per API key, and a lightweight stream-based ingestion/embedding queue. |
| Async workers | arq (Redis-backed) | Embedding generation and indexing are async, long-running, and bursty; arq is Pythonic, integrates with the Redis already present, and avoids the operational weight of Celery+broker. |
| Embedding providers | Pluggable: OpenAI, Cohere, local HF (`sentence-transformers`) | README mandates pluggable hosted + local models. A provider interface isolates the rest of the system from SDK churn. |
| LLM provider (AI features) | Anthropic Claude (via Anthropic SDK), provider-abstracted | Synonym discovery, intent classification, result explanation, cost narration. Abstraction allows swapping providers. |
| Frontend | Next.js 15 (App Router) + shadcn/ui + Recharts | Analytics dashboard (queries, latency, errors), index/field config, relevance tuning UI, experiment dashboard. Server Components for data fetch, client charts for time-series. |
| Auth | API keys (hashed, prefixed, scoped) + OAuth2 client-credentials → JWT | Algolia/Meilisearch-style scoped keys for the data plane; OAuth2+JWT for the management console and M2M (RFC 6749/7519). |
| MCP server | `mcp` Python SDK | Exposes `search`, `list_indexes`, `get_schema` tools so any MCP agent can query indexes (research flags AI agents as the largest 2026 growth segment). |
| Containerisation | Docker + docker-compose | Self-hosted deployment is a first-class mode; compose wires api + worker + postgres + redis + frontend. |
| Testing | pytest + pytest-asyncio + httpx.AsyncClient + testcontainers | Unit + integration (real Postgres/Redis via testcontainers) + e2e against the running API. Vitest for the JS SDK. |
| Quality tools | ruff (lint+format), mypy (strict), pre-commit | Single fast toolchain; mypy strict enforces the typed Pydantic/dataclass contracts in this plan. |
| Package manager | uv | Fast, lockfile-based, reproducible Python env; manages the monorepo Python workspace. |
| Observability | OpenTelemetry → Prometheus + structured JSON logs | README requires Prometheus/CloudWatch integration; OTel traces give per-query span breakdown (lexical/vector/rerank). |

### Project Structure

```
search-as-a-service/
├── pyproject.toml                 # uv workspace root
├── uv.lock
├── Dockerfile                     # api + worker image
├── docker-compose.yml             # api, worker, postgres, redis, frontend
├── .pre-commit-config.yaml
├── openapi/
│   └── search-service.json        # generated OpenAPI 3.2 (checked in, contract-tested)
├── migrations/                    # alembic
│   ├── env.py
│   └── versions/
├── src/
│   └── saas/
│       ├── __init__.py
│       ├── config.py              # Settings (pydantic-settings)
│       ├── main.py                # FastAPI app factory
│       ├── db/
│       │   ├── engine.py          # async SQLAlchemy engine/session
│       │   ├── models.py          # ORM models (Data Model Suggestion 1)
│       │   └── partitions.py      # partition management helpers
│       ├── auth/
│       │   ├── apikeys.py         # hash, verify, scope checks
│       │   ├── oauth.py           # client-credentials → JWT
│       │   └── deps.py            # FastAPI dependencies (require_scope, tenant ctx)
│       ├── ratelimit/
│       │   └── token_bucket.py    # Redis token bucket per key
│       ├── engine/                # the search engine core
│       │   ├── lexical.py         # Tantivy wrapper (BM25)
│       │   ├── vector.py          # FAISS HNSW wrapper
│       │   ├── sparse.py          # v1.1 SPLADE-style
│       │   ├── fusion.py          # RRF + weighted RRF
│       │   ├── typo.py            # typo tolerance / fuzzy
│       │   ├── analyzer.py        # tokenisation, stemming, synonyms
│       │   ├── rerank.py          # v1.1 L2 cross-encoder rerank
│       │   └── index_store.py     # per-index lifecycle, snapshot/load
│       ├── ingestion/
│       │   ├── pipeline.py        # validate → embed → index
│       │   ├── embeddings/
│       │   │   ├── base.py        # EmbeddingProvider protocol
│       │   │   ├── openai.py
│       │   │   ├── cohere.py
│       │   │   └── local.py
│       │   └── tasks.py           # arq task definitions
│       ├── query/
│       │   ├── dsl.py             # Pydantic query request/response models
│       │   ├── planner.py         # build retrieval plan from query + ranking profile
│       │   └── executor.py        # run plan, fuse, rerank, log
│       ├── config_compiler/
│       │   └── compiler.py        # JOIN config tables → CompiledIndexConfig, hash, cache
│       ├── analytics/
│       │   ├── projector.py       # query_log → time-bucketed metrics
│       │   └── metrics.py         # MRR, NDCG, CTR, zero-result-rate
│       ├── experiments/
│       │   ├── assignment.py      # variant assignment
│       │   └── stats.py           # significance testing
│       ├── ai/
│       │   ├── llm.py             # LLMProvider protocol + Anthropic impl
│       │   ├── synonyms.py        # LLM synonym discovery
│       │   ├── intent.py          # NL query → filters/sorts
│       │   ├── explain.py         # result ranking explanation
│       │   ├── weights.py         # ML field-weight / ratio inference
│       │   └── cost.py            # cost prediction & strategy suggestion
│       ├── mcp/
│       │   └── server.py          # MCP tool server
│       ├── api/
│       │   ├── routes/
│       │   │   ├── indexes.py
│       │   │   ├── fields.py
│       │   │   ├── documents.py
│       │   │   ├── search.py
│       │   │   ├── ranking.py
│       │   │   ├── synonyms.py
│       │   │   ├── keys.py
│       │   │   ├── analytics.py
│       │   │   ├── experiments.py
│       │   │   ├── suggestions.py
│       │   │   └── health.py
│       │   └── errors.py          # RFC 9457 problem+json handlers
│       └── telemetry/
│           └── otel.py
├── sdks/
│   ├── python/                    # generated + hand-tuned client
│   └── javascript/                # generated TS client
├── frontend/                      # Next.js dashboard
│   └── ...
└── tests/
    ├── unit/
    ├── integration/
    ├── e2e/
    └── fixtures/                  # sample docs, query golden sets, SARIF-like outputs
```

The structure groups by concern (auth, engine, ingestion, query, analytics, ai) so each phase adds modules without restructuring.

---

## Phase 1: Foundation — Project Skeleton, Config, Database, Auth

### Purpose
Establish the runnable scaffold: the FastAPI app, settings, the PostgreSQL schema (Data Model Suggestion 1), migrations, Redis connectivity, API-key authentication with scoping, and the Docker compose stack. After this phase, the service boots, authenticates requests, enforces per-tenant/per-scope access, and exposes an auto-generated OpenAPI spec — but performs no search yet.

### Tasks

#### 1.1 — Project scaffold, settings, app factory

**What:** A `uv` workspace, FastAPI app factory, typed settings, structured logging, and a `/healthz` endpoint.

**Design:**
```python
# saas/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str            # postgresql+asyncpg://...
    redis_url: str = "redis://localhost:6379/0"
    jwt_secret: str
    jwt_issuer: str = "search-service"
    api_key_pepper: str          # HMAC pepper for key hashing
    default_embedding_provider: str = "local"
    log_level: str = "INFO"
    environment: str = "development"
    class Config: env_prefix = "SAAS_"

# saas/main.py
def create_app(settings: Settings | None = None) -> FastAPI: ...
```
- `create_app` registers routers, exception handlers (RFC 9457 problem+json), OTel middleware, and a startup hook that pings Postgres and Redis.
- `GET /healthz` → `{"status":"ok","db":"ok","redis":"ok","version":"<semver>"}`; returns 503 if a dependency is down.

**Testing:**
- `Unit: Settings loads from env with SAAS_ prefix → correct types/defaults`
- `Unit: missing required env (jwt_secret) → ValidationError naming the field`
- `Integration: GET /healthz with live deps → 200, all "ok"`
- `Integration: GET /healthz with Redis down → 503, redis:"down"`

#### 1.2 — Database schema & migrations (Data Model Suggestion 1)

**What:** Alembic migrations creating all 14 tables from Data Model Suggestion 1, including range-partitioned `documents_meta`, `query_log`, `audit_log`.

**Design:**
- Implement tables verbatim from `data-model-suggestion-1.md`: `tenants`, `users`, `api_keys`, `indexes`, `index_fields`, `embedding_models`, `ranking_profiles`, `synonym_groups`, `documents_meta` (partitioned), `query_log` (partitioned), `experiments`, `experiment_variants`, `ai_suggestions`, `audit_log` (partitioned).
- SQLAlchemy 2.0 typed ORM mirrors the DDL; `CHECK` constraints expressed via `CheckConstraint`.
- `saas/db/partitions.py`: helper `ensure_monthly_partition(table, month)` that creates `<table>_yYYYYmMM` partitions; a startup job ensures current + next month exist.
- Key defaults match standards: `bm25_k1=1.2`, `bm25_b=0.75`, `hnsw_ef_construction=200`, `hnsw_m=16`, `hnsw_ef_search=100`, `rrf_k=60`, `lexical_weight=0.5`, `vector_weight=0.5`.

**Testing:**
- `Integration (real Postgres via testcontainers): run all migrations up → 14 tables + partitions exist`
- `Integration: migrations down then up → idempotent, no error`
- `Integration: insert index without bm25_k1 → defaults to 1.2`
- `Integration: insert ranking_profile with lexical_weight=2.0 → numeric stored; insert two defaults for one index → unique partial index violation`
- `Unit: ensure_monthly_partition('query_log', date(2026,6,1)) → emits correct CREATE TABLE ... FOR VALUES FROM ... TO ...`

#### 1.3 — API key issuance, hashing, and verification

**What:** Generate, store (hashed), and verify scoped API keys.

**Design:**
```python
# saas/auth/apikeys.py
@dataclass
class IssuedKey:
    raw: str            # returned once: e.g. "sk_search_ab12.<secret>"
    prefix: str         # "sk_search_ab12"
    key_hash: str       # HMAC-SHA256(secret, pepper) hex

def issue_key(scope: Literal["search","write","admin"], pepper: str) -> IssuedKey: ...
def verify_key(raw: str, key_hash: str, pepper: str) -> bool:  # constant-time compare
```
- Raw format `sk_<scope>_<8-char-prefix>.<32-byte-base62-secret>`; only `prefix` + `key_hash` persisted (`api_keys.key_hash`, `key_prefix`).
- Lookup path: parse prefix → `SELECT ... WHERE key_prefix=$1 AND is_active` → constant-time verify → check `expires_at`.

**Testing:**
- `Unit: issue_key("search") → raw startswith "sk_search_", verify_key(raw, hash) is True`
- `Unit: verify_key(tampered_raw, hash) is False`
- `Unit: expired key (expires_at in past) → rejected by verification helper`
- `Unit: timing — verify_key uses hmac.compare_digest (assert call)`

#### 1.4 — Auth dependencies, scope enforcement, tenant context, rate limiting

**What:** FastAPI dependencies that authenticate a request, attach tenant context, enforce scope + index access (BOLA prevention), and apply per-key rate limits.

**Design:**
```python
# saas/auth/deps.py
@dataclass
class RequestContext:
    tenant_id: UUID
    api_key_id: UUID
    scope: str
    allowed_index_ids: list[UUID] | None   # None = all tenant indexes

def require_scope(min_scope: Literal["search","write","admin"]) -> Callable: ...
def require_index_access(index_id_param: str = "index_id") -> Callable: ...
```
- Scope ordering: `search < write < admin`. `require_scope("write")` rejects a `search` key with 403.
- `require_index_access` checks `index.tenant_id == ctx.tenant_id` (BOLA) and, if `allowed_index_ids` is set, membership; mismatch → 404 (not 403, to avoid existence leak) per OWASP guidance.
- Rate limiting (`saas/ratelimit/token_bucket.py`): Redis token bucket keyed `rl:{api_key_id}`, capacity = `api_keys.rate_limit_per_second or tenant.max_queries_per_second`; exceed → 429 with `Retry-After`.

**Testing:**
- `Integration (mocked DB): valid search key on GET search route → 200, ctx populated`
- `Integration: search key on POST documents (write route) → 403`
- `Integration: key A requesting index owned by tenant B → 404`
- `Integration: key with allowed_index_ids=[X] requesting Y → 404`
- `Integration (real Redis): 11 requests in 1s against limit 10 → 11th is 429 with Retry-After`
- `Unit: missing/invalid Authorization header → 401 problem+json`

#### 1.5 — Docker compose stack & OpenAPI export

**What:** Compose file wiring api+worker+postgres+redis+frontend; a CLI command to export the OpenAPI 3.2 spec.

**Design:**
- `docker-compose.yml` services: `postgres:16`, `redis:7`, `api` (uvicorn), `worker` (arq), `frontend`. Healthchecks gate `api` on `postgres`/`redis`.
- `python -m saas.tools.export_openapi > openapi/search-service.json` dumps `app.openapi()`; CI fails if the checked-in spec diverges (contract test).

**Testing:**
- `Integration: docker compose up → /healthz reachable on host port`
- `Unit: exported OpenAPI is valid OAS 3.1+ (openapi-spec-validator passes)`
- `CI: regenerate spec → byte-identical to committed openapi/search-service.json`

---

## Phase 2: Lexical Search Engine (BM25)

### Purpose
Build the in-process full-text engine: index creation, field schema, document ingestion (synchronous path), tokenisation/analysis, BM25 scoring, typo tolerance, filtering, faceting, and pagination. After this phase the platform can create an index, ingest documents, and serve relevant keyword search — the table-stakes core.

### Tasks

#### 2.1 — Index lifecycle & per-index store

**What:** Create/describe/delete indexes; manage a per-index Tantivy store with disk snapshot and reload.

**Design:**
```python
# saas/engine/index_store.py
class IndexStore:
    def create(self, index_id: UUID, schema: TantivySchema) -> None: ...
    def open(self, index_id: UUID) -> TantivyIndex: ...        # lazy, cached
    def snapshot(self, index_id: UUID) -> Path: ...            # persist to disk
    def drop(self, index_id: UUID) -> None: ...
```
- Schema built from `index_fields`: `is_searchable→TEXT`, `is_filterable/sortable→fast field`, `is_facetable→facet`, `is_stored→stored`.
- State machine: `creating → active → reindexing → suspended → deleted` (matches `indexes.status`).
- Index files under `${SAAS_DATA_DIR}/indexes/{index_id}/`; snapshot on N writes or T seconds.

**Testing:**
- `Unit: build_tantivy_schema(index_fields) → searchable text field present, filterable field is fast`
- `Integration: create index → status active, store directory exists`
- `Integration: drop index → directory removed, status deleted`
- `Integration: open after process restart (reload from snapshot) → returns same doc count`

#### 2.2 — Document ingestion (synchronous) with schema validation

**What:** `POST /indexes/{index_id}/documents` validates against `document_schema` (JSON Schema 2020-12), upserts into Tantivy, and records `documents_meta`.

**Design:**
- Request: `{"documents":[{...}], "primary_key":"id"}`. Each doc validated with `jsonschema` (Draft 2020-12) against `indexes.document_schema`.
- Upsert keyed by `external_doc_id` (the primary_key field). Tantivy delete-by-term + add.
- `documents_meta` row per doc: status `indexed`, `size_bytes`, `field_count`, `indexing_latency_ms`. On validation failure: status `failed`, `error_message`, doc skipped.
- Response (207-style summary): `{"indexed": n, "failed": m, "errors":[{"doc_id","message"}]}`.

**Testing:**
- `Integration: ingest 3 valid docs → indexed=3, documents_meta has 3 'indexed' rows, index doc_count=3`
- `Integration: doc missing required "title" → failed=1 with field name in error, others indexed`
- `Integration: re-ingest same primary_key with new title → version increments, single doc in index`
- `Unit: validate_document(doc, schema) for type mismatch (price as string) → ValidationError`

#### 2.3 — Analyzer: tokenisation, stemming, stop words, synonym expansion

**What:** Configurable text analysis pipeline applied at index and query time.

**Design:**
```python
# saas/engine/analyzer.py
@dataclass
class AnalyzerConfig:
    language: str = "en"
    stemming: bool = True
    stop_words: bool = True
    lowercase: bool = True

def analyze(text: str, cfg: AnalyzerConfig, synonyms: list[SynonymGroup]) -> list[str]: ...
```
- Per-field `analyzer`/`language` from `index_fields`. Synonym expansion: equivalent groups expand bidirectionally; one-way expand source→synonyms only.
- Query-time synonym expansion produces an OR-group of terms; index-time keeps surface terms (expansion at query time keeps the index small).

**Testing:**
- `Unit: analyze("Running shoes", stemming=True) → ["run","shoe"]`
- `Unit: stop_words removes "the" from "the red shoe"`
- `Unit: equivalent synonym group [sneaker,trainer] expands query "sneaker" → both terms`
- `Unit: one_way source "iphone"→["apple phone"] does not expand "apple phone"→"iphone"`

#### 2.4 — Typo tolerance

**What:** Fuzzy matching with Algolia-style per-word-size thresholds.

**Design:**
- From `indexes`: `typo_tolerance_enabled`, `typo_min_word_size_one` (default 4), `typo_min_word_size_two` (default 8).
- For each query term: words ≥ `min_word_size_one` allow edit distance 1; ≥ `min_word_size_two` allow 2; shorter words exact only. Implemented as Tantivy `FuzzyTermQuery` with computed distance. Track `typo_corrections` count for logging.

**Testing:**
- `Unit: term "shoe" (len 4, threshold 4) → max_distance 1`
- `Unit: term "headphones" (len 10, threshold 8) → max_distance 2`
- `Unit: term "cat" (len 3) → exact only (distance 0)`
- `Integration: search "hpadhones" → matches "headphones" doc, typo_corrections=1`

#### 2.5 — Filtering, faceting, sorting, pagination

**What:** Apply filters, compute facet counts, sort, and paginate with RFC 8288 Link headers.

**Design:**
```python
# saas/query/dsl.py
class SearchRequest(BaseModel):
    q: str = ""
    filters: dict | None = None       # {"category":"electronics","price":{"$gte":50}}
    facets: list[str] | None = None
    sort: list[str] | None = None     # ["price:asc","created_at:desc"]
    page: int = 1
    per_page: int = 20
    ranking_profile: str | None = None

class SearchHit(BaseModel):
    id: str; score: float; document: dict; highlights: dict[str, list[str]] | None = None

class SearchResponse(BaseModel):
    hits: list[SearchHit]; total: int; page: int; per_page: int
    facets: dict[str, dict[str, int]] | None = None
    processing_time_ms: int
```
- Filter operators: `$eq,$ne,$gt,$gte,$lt,$lte,$in`. Only `is_filterable` fields accept filters; otherwise 400.
- Facets computed over `is_facetable` fields. Pagination emits `Link: <...page=2>; rel="next"`.

**Testing:**
- `Unit: parse filter {"price":{"$gte":50}} → range query on price fast field`
- `Integration: search with filter category=electronics → only matching docs`
- `Integration: facets=["category"] → counts per category value`
- `Integration: filter on non-filterable field → 400 naming the field`
- `Integration: per_page=2 over 5 results → page 1 has Link rel="next", page 3 has rel="prev" only`

#### 2.6 — `GET/POST /indexes/{index_id}/search` (lexical) + query logging

**What:** Wire the executor for keyword search and write a `query_log` row per query.

**Design:**
- `saas/query/executor.py` runs: analyze → build BM25 query (+typo, +synonyms, +filters) → score with the index's `bm25_k1/b` → sort/paginate → build response.
- `query_log` row: `query_type='keyword'`, `latency_ms`, `total_results`, `results_returned`, `filters_used`, `lexical_top_score`, `typo_corrections`, `api_key_id`, `trace_id`. Logging is fire-and-forget (does not block the response).

**Testing:**
- `Integration: search returns hits sorted by BM25 desc; processing_time_ms > 0`
- `Integration: query_log row written with query_type='keyword', lexical_top_score set`
- `Integration: empty q with filter → returns filtered docs (match-all), total correct`
- `E2E: create index → ingest fixtures → search "wireless" → expected top doc id, 200`

---

## Phase 3: Vector & Hybrid Search (the heart of the product)

### Purpose
Add dense vector retrieval (FAISS HNSW), pluggable embedding generation, and hybrid fusion via RRF/weighted RRF. This is the core value proposition: a single API serving lexical, vector, and hybrid retrieval. After this phase, hybrid search with tunable lexical/vector weighting works end-to-end.

### Tasks

#### 3.1 — Embedding provider abstraction

**What:** A provider interface with OpenAI, Cohere, and local HF implementations, configured via `embedding_models`.

**Design:**
```python
# saas/ingestion/embeddings/base.py
class EmbeddingProvider(Protocol):
    dimensions: int
    async def embed(self, texts: list[str]) -> list[list[float]]: ...
    def estimate_cost_microcents(self, texts: list[str]) -> int: ...

def build_provider(model: EmbeddingModelRow) -> EmbeddingProvider: ...
```
- `openai.py` (text-embedding-3-*), `cohere.py`, `local.py` (`sentence-transformers`, e.g. `intfloat/e5-base-v2`). Credentials resolved via `embedding_models.credentials_ref` (env/secret indirection, never stored raw).
- Batched, retried with backoff; cost from `cost_per_1k_tokens_microcents`.

**Testing:**
- `Unit (mocked SDK): openai provider embed(["x"]) → vector of declared dimensions`
- `Unit: estimate_cost_microcents for 2000 tokens at 2000 µ¢/1k → 4000`
- `Unit: build_provider(provider='local') → loads HF model, dimensions match`
- `Integration (real local model, marked slow): embed two similar sentences → cosine > 0.7`

#### 3.2 — FAISS HNSW per-index vector store

**What:** Per-index HNSW index with configurable params, add/search/delete, and disk persistence.

**Design:**
```python
# saas/engine/vector.py
class VectorStore:
    def create(self, index_id, dim, metric, ef_construction, m) -> None: ...
    def add(self, index_id, ids: list[str], vectors: list[list[float]]) -> None: ...
    def search(self, index_id, vector, k, ef_search) -> list[tuple[str, float]]: ...
    def delete(self, index_id, ids: list[str]) -> None: ...
    def snapshot(self, index_id) -> Path: ...
```
- Backed by `faiss.IndexHNSWFlat` (metric from `indexes.vector_distance_metric`). External string id ↔ int64 ordinal map persisted alongside the index.
- Params from `indexes`: `hnsw_m`, `hnsw_ef_construction`, `hnsw_ef_search`.

**Testing:**
- `Unit: create(dim=8) then add 100 random → search returns the planted nearest neighbour first`
- `Unit: cosine vs dot_product metric changes ordering as expected on crafted vectors`
- `Integration: snapshot then reload → identical search results`
- `Integration: delete id then search → id absent from results`

#### 3.3 — Vector ingestion path (sync) & vector search endpoint

**What:** On ingestion, generate embeddings for fields whose `field_type='dense_vector'` (sourced from a text field) and add to the vector store; serve `query_type='vector'`.

**Design:**
- A dense_vector field references `embedding_model_id` and a source text field. During 2.2 ingestion, after lexical add, embed the source text and `VectorStore.add`. Update `documents_meta.has_vector=true`, `embedding_latency_ms`.
- Vector search: embed the query string with the same model → `VectorStore.search(k=per_page*overfetch, ef_search)` → hydrate documents from Tantivy stored fields.
- Records `vector_top_score` in `query_log`.

**Testing:**
- `Integration (mocked embeddings): ingest docs with dense_vector field → has_vector=true, vectors count matches`
- `Integration: vector search for query semantically near doc A → A ranked first`
- `Integration: index with vector_enabled=false → vector search → 400 "vector search not enabled"`

#### 3.4 — Hybrid search via RRF and weighted RRF

**What:** Combine lexical and vector ranked lists with Reciprocal Rank Fusion; support weighted RRF from the ranking profile.

**Design:**
```python
# saas/engine/fusion.py
def rrf(
    lexical: list[tuple[str, float]],   # (id, score) ordered
    vector: list[tuple[str, float]],
    k: int = 60,
    lexical_weight: float = 0.5,
    vector_weight: float = 0.5,
) -> list[tuple[str, float]]:
    # score(d) = lw * 1/(k + rank_lex(d)) + vw * 1/(k + rank_vec(d))
```
- `query_type='hybrid'` runs lexical (2.6) and vector (3.3) concurrently (`asyncio.gather`), fuses by rank (no score normalisation), paginates fused list. `k`, `lexical_weight`, `vector_weight` from the active ranking profile.
- Records `rrf_scores` summary, `lexical_top_score`, `vector_top_score` in `query_log`.

**Testing:**
- `Unit: rrf with doc X rank 1 in both lists, k=60, weights 0.5/0.5 → score = 0.5*(1/61)+0.5*(1/61)`
- `Unit: vector_weight=1.0 → ordering equals pure vector ranking`
- `Unit: doc present only in lexical list still receives a score`
- `Integration: hybrid search returns docs strong in either modality; total reflects union`
- `E2E: ingest fixtures with text+vector → hybrid query → expected ordering vs golden set`

#### 3.5 — Compiled index config cache

**What:** Compile the normalized config (indexes + index_fields + ranking_profiles + synonym_groups + embedding_models) into a single cached `CompiledIndexConfig` keyed by a content hash.

**Design:**
```python
# saas/config_compiler/compiler.py
@dataclass(frozen=True)
class CompiledIndexConfig:
    index_id: UUID; config_hash: str
    fields: list[FieldSpec]; bm25: Bm25Cfg; vector: VectorCfg | None
    typo: TypoCfg; ranking_profiles: dict[str, RankingProfile]
    synonyms: list[SynonymGroup]; embedding_models: dict[UUID, EmbeddingModelRow]

async def compile_config(index_id: UUID) -> CompiledIndexConfig: ...   # JOIN 5 tables
```
- Result cached in Redis `cfg:{index_id}` with `config_hash`; invalidated whenever any config row changes (config-mutating routes bump the hash / delete the key). This is the normalized model's "cached aggressively" mitigation for the JOIN cost.

**Testing:**
- `Integration: compile_config JOINs and returns all fields/profiles/synonyms`
- `Integration: second call hits Redis (DB not queried — assert via spy)`
- `Integration: update a ranking_profile → cache invalidated → recompiled with new weights`
- `Unit: config_hash stable for unchanged input, changes when a field weight changes`

---

## Phase 4: Relevance Tuning & Management API

### Purpose
Expose the full configuration surface — fields, ranking profiles (field weights, ranking rules, boosting), synonyms, embedding models, API keys — and make query-time parameter changes take effect without reindexing. After this phase, operators can tune relevance through the API and changes apply on the next query.

### Tasks

#### 4.1 — Field & index configuration endpoints

**What:** CRUD for `indexes` and `index_fields` with validation and cache invalidation.

**Design:**
- `POST /indexes`, `GET/PATCH/DELETE /indexes/{id}`, `POST /indexes/{id}/fields`, `PATCH /indexes/{id}/fields/{name}`. Admin scope required.
- Changing `boost_weight`, `is_searchable`, etc. updates `index_fields` and bumps the compiled-config hash. Adding a new field that requires backfill (e.g., new dense_vector) sets index status `reindexing` and enqueues a reindex task (Phase 5).

**Testing:**
- `Integration: create index with fields → 201, GET reflects fields`
- `Integration: PATCH field boost_weight=3.0 → next search uses new weight (cache invalidated)`
- `Integration: add dense_vector field → index status reindexing, reindex task enqueued`
- `Integration: write-scope key creating index → 403 (admin required)`

#### 4.2 — Ranking profiles

**What:** CRUD for `ranking_profiles`; enforce single default; apply field weights, ranking rules, RRF weights, and boosting rules at query time.

**Design:**
- `field_weights` JSONB applied as per-field BM25 boost multipliers. `boosting_rules` JSONB: value boosts (`{"field":"is_featured","value":true,"boost":5.0}`) and decay functions (`{"field":"created_at","decay":"exponential","origin":"now","scale":"7d"}`) applied as multiplicative post-scores.
- `ranking_rules` ordering (typo, words, proximity, attribute, word_position, exact) used as tie-breakers.
- Selecting a profile per query via `SearchRequest.ranking_profile` (name); falls back to the index default.

**Testing:**
- `Integration: create second default profile → unique partial index error surfaced as 409`
- `Unit: apply field_weights {"title":3.0} → title-match doc outranks description-match doc`
- `Unit: boosting rule is_featured=true boost 5.0 → featured doc rises`
- `Unit: exponential decay on created_at → newer doc scores higher, all else equal`
- `Integration: query with ranking_profile="semantic_heavy" → uses its 0.3/0.7 weights`

#### 4.3 — Synonyms management

**What:** CRUD for `synonym_groups` (equivalent + one-way), applied at query time.

**Design:**
- `POST/GET/DELETE /indexes/{id}/synonyms`. Bulk replace endpoint for full-set updates. Invalidates compiled config. Consumed by the analyzer (2.3).

**Testing:**
- `Integration: add equivalent group → query for one term matches docs with the other`
- `Integration: delete group → expansion no longer applied`
- `Integration: bulk replace → previous groups gone, new set active`

#### 4.4 — Embedding model & API key management

**What:** CRUD for `embedding_models` and `api_keys` (issue/list/rotate/revoke).

**Design:**
- `POST /embedding-models` validates provider enum, dimensions, credentials_ref. `POST /api-keys` returns the raw key once (1.3), persists hash+prefix+scope+index_ids. `POST /api-keys/{id}/rotate` issues a new secret, retains scope. `DELETE` sets `is_active=false`.
- Every mutation writes an `audit_log` row (actor, action, entity, changes).

**Testing:**
- `Integration: create embedding_model with provider="bogus" → 400`
- `Integration: issue key → raw returned once; GET keys never returns raw or hash`
- `Integration: rotate key → old prefix rejected, new prefix works, scope unchanged`
- `Integration: any key mutation → audit_log row with correct action`

---

## Phase 5: Asynchronous Ingestion, Reindexing & Freshness SLA

### Purpose
Move ingestion and embedding off the request path into arq workers for near-real-time, high-throughput indexing without degrading query latency; add blue-green reindexing; and expose document-to-searchable latency tracking (an underserved gap the research highlights). After this phase, bulk ingestion scales and freshness is measurable.

### Tasks

#### 5.1 — Async ingestion queue

**What:** `POST .../documents` enqueues batches to arq; workers validate → embed → index → update `documents_meta`.

**Design:**
- Endpoint returns `202 Accepted` with a `batch_id`; `documents_meta` rows created with status `pending`. Worker transitions `pending → indexing → indexed|failed`, recording `embedding_latency_ms`, `indexing_latency_ms`.
- `GET .../documents/{external_doc_id}` returns current status. A synchronous mode (`?wait=true`, small batches) preserved for dev ergonomics.
- Write/read isolation: workers write to the index; queries read the latest committed snapshot.

**Testing:**
- `Integration (real Redis+worker): enqueue 50 docs → poll until all 'indexed'; searchable afterwards`
- `Integration: doc that fails embedding → status 'failed' with error_message; batch continues`
- `Integration: query latency during bulk ingest stays within bound (no lock contention) — timing assertion`

#### 5.2 — Freshness SLA tracking

**What:** Compute and expose document-to-searchable latency (P50/P95/P99) per index.

**Design:**
- End-to-end latency = `documents_meta.indexed_at - created_at`. `GET /indexes/{id}/freshness` → `{"p50_ms","p95_ms","p99_ms","window":"1h","sla_target_ms":500,"sla_met":bool}`.
- Percentiles computed over a recent window; `sla_target_ms` configurable per index.

**Testing:**
- `Unit: percentile computation over known latencies → correct P95`
- `Integration: ingest batch then GET freshness → non-null percentiles, sla_met reflects target`

#### 5.3 — Blue-green reindexing

**What:** Rebuild an index into a shadow store and atomically swap, enabling zero-downtime schema/embedding changes.

**Design:**
- `POST /indexes/{id}/reindex` sets status `reindexing`, builds `{index_id}:shadow` store from `documents_meta` source-of-record (or re-pull), then atomic pointer swap; old store dropped after swap. Records `index.reindex_started/completed` semantics in `audit_log`.
- Queries continue serving the live store throughout.

**Testing:**
- `Integration: reindex after changing analyzer → search reflects new analysis post-swap`
- `Integration: queries during reindex never 5xx (served by live store)`
- `Integration: reindex failure → live store retained, status back to active, error logged`

---

## Phase 6: Analytics, Dashboards & Observability

### Purpose
Turn `query_log` into actionable analytics (queries, latency, errors, zero-result, top queries) and ship the Next.js dashboard, plus OpenTelemetry/Prometheus integration. After this phase, operators can see how their search performs.

### Tasks

#### 6.1 — Analytics projector & metrics

**What:** Background projection of `query_log` into time-bucketed analytics and on-demand IR metrics.

**Design:**
```python
# saas/analytics/metrics.py
def ndcg(relevances: list[float], k: int) -> float: ...
def mrr(first_relevant_ranks: list[int]) -> float: ...
def zero_result_rate(total: int, zero: int) -> float: ...
```
- An arq cron projects `query_log` → per-(index, bucket) aggregates (total/keyword/vector/hybrid counts, latency percentiles, zero-result rate, top queries, top zero-result queries). Stored in a lightweight `query_analytics` rollup (added via migration; optional — can also compute on demand for MVP).

**Testing:**
- `Unit: ndcg([3,2,3,0,1,2], k=6) → matches reference value`
- `Unit: mrr([1,3,2]) → (1 + 1/3 + 1/2)/3`
- `Integration: seed query_log → projector → bucket has correct totals and P95`

#### 6.2 — Analytics API

**What:** Endpoints powering the dashboard.

**Design:**
- `GET /indexes/{id}/analytics?from&to&granularity` → time-series of volume, latency percentiles, zero-result rate.
- `GET /indexes/{id}/analytics/top-queries` and `/zero-result-queries`.
- `GET /indexes/{id}/analytics/errors` → recent failed ingests/queries.

**Testing:**
- `Integration: analytics endpoint over seeded logs → correct series, respects granularity`
- `Integration: top-queries returns descending by count`
- `Integration: analyst-scope key can read analytics but not mutate config`

#### 6.3 — Next.js dashboard

**What:** Console for index management, relevance tuning, and analytics.

**Design:**
- Pages: Indexes list/detail, Fields editor, Ranking profiles editor, Synonyms, API keys, Analytics (Recharts time-series), Experiments (Phase 7). Server Components fetch via the REST API using an OAuth2 session; client components for charts and live search preview.
- A "search playground" panel runs live queries and shows hit scores and (Phase 8) explanations.

**Testing:**
- `E2E (Playwright): log in → create index → add field → run playground search → see hits`
- `E2E: analytics page renders latency chart from seeded data`
- `Component: RankingProfileForm validates weights sum is not required but bounds 0..1`

#### 6.4 — OpenTelemetry & Prometheus

**What:** Per-query tracing spans (lexical/vector/rerank/fusion) and Prometheus metrics endpoint.

**Design:**
- OTel spans around each retrieval stage; trace_id propagated into `query_log.trace_id`. `GET /metrics` (Prometheus) exposes `search_query_latency_ms` histogram (labels: index, query_type), `ingestion_lag_ms`, `rate_limited_total`.

**Testing:**
- `Integration: a hybrid query produces spans for lexical, vector, fusion`
- `Integration: GET /metrics → exposes search_query_latency_ms histogram`

---

## Phase 7: A/B Experimentation & Relevance Evaluation

### Purpose
Deliver the built-in relevance evaluation framework that no incumbent offers: route traffic across ranking-profile variants, collect IR metrics, and compute statistical significance. After this phase, teams can measure whether a tuning change actually improves search quality.

### Tasks

#### 7.1 — Experiment & variant model and assignment

**What:** Create experiments with variants (each referencing a ranking profile or config overrides); assign queries to variants deterministically.

**Design:**
```python
# saas/experiments/assignment.py
def assign_variant(experiment: Experiment, bucket_key: str) -> Variant:
    # stable hash(bucket_key) % 100 within traffic_percentage, weighted by traffic_weight
```
- `bucket_key` = stable per end-user (client-supplied `user_token`) or per-request fallback. Respect `traffic_percentage` and per-variant `traffic_weight`. The chosen variant's ranking profile/overrides drive the query. Records `experiment_id`, `variant_id` in `query_log`.

**Testing:**
- `Unit: assignment with 50/50 weights over 10k keys → ~50% each (±2%)`
- `Unit: traffic_percentage=20 → ~80% unassigned (control/default)`
- `Unit: same bucket_key → same variant across calls`

#### 7.2 — Result-click tracking & metric computation

**What:** Ingest click events and compute per-variant CTR/MRR/NDCG/zero-result/latency into `experiment_variants`.

**Design:**
- `POST /indexes/{id}/events/click` `{query_id, document_id, position}` correlated to the originating `query_log` row. A projector aggregates per variant: `click_through_rate`, `mean_reciprocal_rank`, `ndcg`, `zero_result_rate`, `latency_p95_ms`, `query_count`.

**Testing:**
- `Integration: log queries + clicks → variant CTR matches manual computation`
- `Integration: MRR uses click position of first relevant result`

#### 7.3 — Significance testing & winner declaration

**What:** Determine when an experiment reaches significance and declare a winner.

**Design:**
```python
# saas/experiments/stats.py
def two_proportion_ztest(c1, n1, c2, n2) -> tuple[float, float]: ...  # (z, p_value)
def is_significant(p_value: float, confidence: float = 0.95) -> bool: ...
```
- Gate on `min_sample_size`. When significant and sample sufficient, set `experiments.winner_variant_id` and allow promoting the winner to the index default profile.

**Testing:**
- `Unit: z-test on clearly different proportions → p < 0.05`
- `Unit: insufficient sample (< min_sample_size) → not significant regardless of p`
- `Integration: running experiment crosses threshold → winner declared, promotable`

---

## Phase 8: AI-Native Features

### Purpose
Implement the differentiators: LLM synonym discovery, intent detection, result-ranking explanation, ML field-weight/ratio inference, and cost prediction. After this phase, the platform actively improves relevance and operations rather than only executing manual configuration.

### Tasks

#### 8.1 — LLM provider abstraction & suggestion store

**What:** A provider-abstracted LLM client and the `ai_suggestions` workflow (generate → pending → accept/dismiss).

**Design:**
```python
# saas/ai/llm.py
class LLMProvider(Protocol):
    async def complete(self, system: str, user: str, *, json_schema: dict | None=None) -> dict | str: ...
```
- Anthropic implementation with prompt caching of long system prompts. Suggestions persisted in `ai_suggestions` (type, title, description, confidence, entity_type/id, suggestion_data). `POST /suggestions/{id}/accept` applies `suggestion_data` to the target entity; `dismiss` closes it. All recorded in `audit_log` with actor_type `ai`.

**Testing:**
- `Unit (mocked LLM): structured completion returns dict conforming to json_schema`
- `Integration: accept a field_weight suggestion → ranking_profile updated, suggestion 'accepted'`
- `Integration: dismiss → status 'dismissed', no config change`

#### 8.2 — Synonym discovery

**What:** Mine query logs for candidate synonyms and propose `synonym_groups`.

**Design:**
- System prompt: "You are a search relevance expert. Given frequent queries and zero-result queries for a {domain} index, propose synonym groups. Return JSON: `{groups:[{type, terms[]}]}`." Inputs: top queries, top zero-result queries, sample field values. Output → `ai_suggestions` (type `synonym_discovery`).

**Testing:**
- `Integration (mocked LLM): zero-result "sneakers" + catalog "trainers" → suggestion grouping them`
- `Unit: malformed LLM JSON → rejected, no suggestion created`

#### 8.3 — Intent detection (NL → filters/sorts)

**What:** Convert natural-language queries into structured filters/sorts at query time.

**Design:**
- Optional `SearchRequest.intent=true`. The LLM, given the field schema (filterable/sortable fields), returns `{cleaned_query, filters, sort}`. Example: "cheap red running shoes under $50" → `{q:"running shoes", filters:{color:"red", price:{"$lte":50}}, sort:[]}`. Result merged into the search plan; recorded in `query_log.filters_used`.

**Testing:**
- `Integration (mocked LLM): NL query → expected filters/sort applied; hits respect them`
- `Unit: LLM proposing a filter on a non-filterable field → dropped with warning`

#### 8.4 — Result-ranking explanation

**What:** Natural-language explanation of why a result ranked where it did (the "relevance explanation" gap).

**Design:**
- `GET /indexes/{id}/search?explain=true` or `POST .../explain` `{query, document_id}`. Inputs to the LLM: the doc's lexical sub-score, vector similarity, RRF contribution, applied boosts, matched terms. Output: a short rationale plus a structured breakdown. Cheap path returns the structured breakdown without an LLM call; LLM only when `explain=verbose`.

**Testing:**
- `Integration: explain=true returns per-hit score breakdown (lexical, vector, rrf, boosts)`
- `Integration (mocked LLM): explain=verbose → human-readable rationale referencing matched terms`

#### 8.5 — ML field-weight & hybrid-ratio inference

**What:** Learn optimal field weights and lexical/vector ratio from click data.

**Design:**
- Offline job builds (query, clicked-doc) judgments from `query_log` + clicks; coordinate-ascent / grid search over `field_weights` and `lexical_weight:vector_weight` maximising NDCG on a held-out split. Emits a `field_weight_optimization` / `hybrid_ratio_optimization` suggestion with before/after NDCG and confidence. Acceptance creates a candidate ranking profile (safe to A/B test via Phase 7).

**Testing:**
- `Unit: optimiser on synthetic judgments where title matters most → recommends higher title weight`
- `Unit: insufficient judgments (< threshold) → no suggestion (low confidence)`
- `Integration: accept suggestion → new ranking profile created, not auto-defaulted`

#### 8.6 — Cost prediction & strategy suggestion

**What:** Predict monthly embedding + query cost and suggest cheaper retrieval strategies (sparse vs dense).

**Design:**
- From `documents_meta.embedding_latency_ms`/counts and `embedding_models.cost_per_1k_tokens_microcents` + query volume, project monthly cost: `GET /indexes/{id}/cost-forecast` → `{embedding_cost, query_cost, total, breakdown}`. A `cost_optimization` suggestion fires when dense recall gains are marginal vs sparse, recommending a switch.

**Testing:**
- `Unit: cost projection for 1M docs at known token cost → expected embedding_cost`
- `Integration: high-cost dense index with low ranking lift → cost_optimization suggestion emitted`

---

## Phase 9: MCP Server, SDKs & v1.1 Retrieval Enhancements

### Purpose
Maximise integration reach (MCP for AI agents, JS/Python SDKs) and complete the v1.1 retrieval features (sparse vectors, semantic L2 reranking). After this phase the platform is consumable by agents and applications and offers the full advertised retrieval spectrum.

### Tasks

#### 9.1 — MCP server

**What:** Expose `search`, `list_indexes`, `get_schema` as MCP tools.

**Design:**
- `saas/mcp/server.py` using the `mcp` SDK. Tools authenticate via an API key passed in the MCP session config; `search(index, query, mode)` maps to the REST search executor; tenant isolation enforced identically to REST. Returns hits with scores.

**Testing:**
- `Integration: MCP client lists tools → search/list_indexes/get_schema present`
- `Integration: MCP search with a search-scope key → returns hits; with no key → auth error`
- `Integration: MCP search across tenants → BOLA-isolated (cannot reach other tenant indexes)`

#### 9.2 — Python & JavaScript SDKs

**What:** Generate typed clients from the OpenAPI spec, with thin ergonomic wrappers.

**Design:**
- Python: generate from `openapi/search-service.json`; wrapper `Client(api_key).index("products").search("shoes", mode="hybrid")`. JS/TS: same surface. Both published with the index/document/search/analytics operations.

**Testing:**
- `Integration: Python SDK against running API → create index, ingest, hybrid search`
- `Unit (Vitest): JS SDK builds correct request for hybrid search with filters`
- `CI: SDKs regenerate cleanly from committed OpenAPI (no drift)`

#### 9.3 — Sparse vector search (ELSER-like)

**What:** Local SPLADE-style sparse encoder and sparse retrieval, fusible into hybrid.

**Design:**
- `saas/engine/sparse.py`: encode text → term:weight map via a local HF SPLADE model; store as an impact-weighted inverted index (can reuse Tantivy with custom term weights or a dedicated sparse store). `query_type` extended; sparse list can join the RRF fusion as a third source.

**Testing:**
- `Unit: sparse encode produces non-zero weights for salient terms`
- `Integration: sparse retrieval beats pure BM25 recall on a labelled fixture set`
- `Integration: hybrid with lexical+vector+sparse → all three contribute to fused ranking`

#### 9.4 — Semantic L2 reranking

**What:** Cross-encoder reranking of the top-k fused results.

**Design:**
- `saas/engine/rerank.py`: when `ranking_profiles.reranking_enabled`, take top `reranking_top_k` fused hits, score with a cross-encoder (`cross-encoder/ms-marco-MiniLM-L-12-v2`), reorder. Records `reranking_applied`, `reranking_latency_ms` in `query_log`.

**Testing:**
- `Unit (mocked cross-encoder): rerank reorders by model scores`
- `Integration: reranking_enabled profile improves NDCG on labelled fixtures vs no rerank`
- `Integration: reranking_latency_ms recorded; disabled profile skips rerank`

---

## Phase 10: Hardening — Security, Compliance, Performance & Release

### Purpose
Make the platform production-ready: OAuth2 management auth, GDPR tooling, encryption, load/latency validation against SLAs, and release artefacts. After this phase the platform meets the ISO/OWASP/GDPR posture the standards require.

### Tasks

#### 10.1 — OAuth2 client-credentials + JWT for the management plane

**What:** Issue and validate JWTs for console/M2M access (RFC 6749/7519).

**Design:**
- `POST /oauth/token` (client_credentials) → JWT with `tenant_id`, `scope`, `exp`. Management routes accept either a JWT (console) or an admin API key. JWT claims encode tenant for isolation.

**Testing:**
- `Integration: client_credentials → valid JWT; expired JWT → 401`
- `Integration: JWT for tenant A cannot mutate tenant B resources → 404/403`

#### 10.2 — GDPR & compliance tooling

**What:** Right-to-erasure propagation, PII flagging, audit completeness, encryption at rest.

**Design:**
- `DELETE /indexes/{id}/documents/{external_doc_id}` removes from lexical + vector stores and marks `documents_meta.status='deleted'`; erasure recorded in `audit_log`. `documents_meta.contains_pii` set by an optional PII scan on ingest. Encryption at rest for index files and Postgres (AES-256, FIPS 197) via deployment config; secrets via `credentials_ref` indirection only.

**Testing:**
- `Integration: erasure → doc absent from lexical AND vector search; audit_log records deletion`
- `Integration: PII-flagged doc → contains_pii=true, surfaced in compliance report`
- `Integration: audit_log captures every config mutation across a session (completeness check)`

#### 10.3 — Load & latency SLA validation

**What:** Benchmark query latency and ingestion throughput against targets.

**Design:**
- Locust/k6 scenarios: sustained hybrid QPS measuring P95/P99; bulk-ingest throughput and freshness P95. Assert sub-second query latency at the target corpus size and that freshness P95 ≤ configured SLA. Capture recall@k against ANN-Benchmarks-style labelled set.

**Testing:**
- `Load: hybrid search at target QPS → P95 < 1000ms (recorded, gated in CI perf job)`
- `Load: bulk ingest → freshness P95 within SLA`
- `Quality: recall@10 ≥ 0.90 on labelled vector set at configured ef_search`

#### 10.4 — Release: images, OpenAPI publish, docs, licence

**What:** Publish container images, the OpenAPI 3.2 spec, Redoc/Swagger docs, and finalise licence (README notes licence TBD; research recommends a permissive choice given competitors' restrictive licences).

**Design:**
- Multi-stage Docker images for api/worker/frontend; semver tags. Publish `openapi/search-service.json` and host Redoc. Quickstart docs (create index → ingest → search). Choose MIT/Apache-2.0 to avoid the Elastic/SSPL/BSL/AGPL constraints the research flags.

**Testing:**
- `Integration: pulled image boots and serves /healthz`
- `CI: Redoc renders the published OpenAPI without errors`
- `E2E: quickstart steps from docs succeed end-to-end against a fresh stack`

---

## Phase Summary & Dependencies

```
Phase 1: Foundation (auth, DB, compose)        ─── required by everything
    │
Phase 2: Lexical engine (BM25)                 ─── requires 1
    │
Phase 3: Vector & Hybrid (RRF) [CORE VALUE]    ─── requires 2
    │
Phase 4: Relevance tuning & mgmt API           ─── requires 3
    │
    ├── Phase 5: Async ingestion & reindex      ─── requires 4 (can parallel with 6)
    ├── Phase 6: Analytics, dashboard, OTel      ─── requires 4 (can parallel with 5)
    │
Phase 7: A/B experimentation                    ─── requires 4 + 6 (uses analytics)
    │
Phase 8: AI-native features                     ─── requires 6 (logs) + 7 (eval loop)
    │
Phase 9: MCP, SDKs, sparse, rerank              ─── requires 3 (sparse/rerank) + 4 (SDK surface); 9.1/9.2 can parallel with 8
    │
Phase 10: Hardening, compliance, release        ─── requires all
```

**Parallelism opportunities:**
- Phases 5 and 6 can be developed concurrently once Phase 4 is complete.
- Phase 9.1 (MCP) and 9.2 (SDKs) can proceed in parallel with Phase 8 once Phase 4 ships, since they only depend on the stable REST/OpenAPI surface.
- Frontend (6.3) can be built incrementally alongside backend phases against the OpenAPI contract.

---

## Definition of Done (per phase)

1. All tasks in the phase implemented.
2. All unit and integration tests pass; integration tests run against real Postgres/Redis via testcontainers.
3. `ruff check` and `ruff format --check` pass; `mypy --strict` passes.
4. `docker compose up` builds and the affected services start healthy.
5. The feature works end-to-end via the REST API (verified by an e2e test or documented manual run).
6. New config options documented (env vars in `config.py`, README snippet).
7. New/changed API endpoints appear in the regenerated `openapi/search-service.json`, and the committed spec is byte-identical (contract test passes).
8. New database tables/columns have an Alembic migration that runs up and down cleanly; partitioned tables have partition-management coverage.
9. Standards touched in the phase are honoured (e.g., RRF k=60 default, BM25 k1=1.2/b=0.75, RFC 8288 Link pagination, OWASP BOLA 404 behaviour) and asserted by tests.
10. Observability: new critical paths emit OTel spans and/or Prometheus metrics where applicable.
```
