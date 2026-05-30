# Data Model Suggestion 2: Hybrid Relational + JSONB

> Project: Search-as-a-Service · Created: 2026-05-26

## Philosophy

The hybrid approach consolidates index configuration — fields, ranking rules, synonyms, embedding settings — into JSONB columns on the index row, while keeping high-volume operational data (query logs) and tenant identity relational. A single index row contains everything the search engine needs to configure itself: the field schema, BM25/HNSW parameters, ranking profiles with RRF weights, synonym groups, and embedding model connections. Reading one row gives the complete picture.

This design matches how search platforms actually consume configuration: the search engine loads an index configuration as a single document, applies it atomically, and caches it until it changes. Normalising fields, rankings, and synonyms into separate tables creates JOINs that add latency to configuration reads without providing meaningful query flexibility — operators rarely ask "which indexes use field weight > 2.0 on their title field" across the entire fleet.

The trade-off is that updating a single field's boost weight requires a JSONB patch on the index row. Since configuration changes are infrequent (minutes to hours between changes) and always applied atomically (the search engine reloads the full config), this is an acceptable cost. Query logs remain relational and partitioned because they are write-heavy and benefit from time-range pruning.

**Best for:** Rapid MVP development where index configuration is loaded and cached atomically by the search engine, and the priority is simplicity of the management API over fine-grained relational queries across configuration.

**Trade-offs:**
- Pro: Complete index configuration in one row — single read for search engine config loading
- Pro: Adding new field types or ranking parameters requires no schema migration
- Pro: Fewer tables (6) means simpler operational surface
- Pro: Index schema evolution (adding fields, changing types) is a JSONB update, not DDL
- Con: Cross-index queries on field configuration require JSONB path queries
- Con: No foreign key enforcement between embedded embedding model references and their credentials
- Con: Large JSONB columns on indexes with hundreds of fields and many synonym groups
- Con: Concurrent field updates on the same index require optimistic locking on the JSONB column

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| BM25 (Okapi) | Index config_json stores k1 and b parameters with TREC defaults |
| Reciprocal Rank Fusion | Ranking profiles in index embed RRF k parameter and lexical/vector weight ratio |
| HNSW | Index config_json stores ef_construction, m, ef_search parameters |
| JSON Schema 2020-12 | Document schema embedded in index for ingestion validation |
| OpenAPI 3.2 | API key scoping in tenant config aligns with OpenAPI security schemes |
| OAuth 2.0 (RFC 6749) | User and API key authentication models in tenants.users_json |
| ISO/IEC 27001 | Audit log for ISMS; API key rotation tracked in tenant config |
| GDPR | Document PII tracking; tenant-scoped data isolation |
| MCP | Index config exportable as MCP tool definition for AI agent integration |

---

## Tenant Configuration

### tenants

```sql
CREATE TABLE tenants (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  slug TEXT NOT NULL UNIQUE,
  status TEXT NOT NULL DEFAULT 'active'
    CHECK (status IN ('active','suspended','cancelled')),

  -- Embedded users
  users_json JSONB NOT NULL DEFAULT '[]',
  -- Example users_json:
  -- [
  --   {
  --     "id": "uuid", "email": "dev@example.com", "name": "Dev User",
  --     "role": "developer", "is_active": true
  --   }
  -- ]

  -- API keys (scoped per index and operation)
  api_keys_json JSONB NOT NULL DEFAULT '[]',
  -- Example api_keys_json:
  -- [
  --   {
  --     "id": "uuid", "name": "Frontend Search Key",
  --     "key_hash": "sha256...", "key_prefix": "sk_search_abc",
  --     "scope": "search",
  --     "index_slugs": ["products", "articles"],
  --     "rate_limit_per_second": 100,
  --     "expires_at": null, "is_active": true,
  --     "last_used_at": "2026-05-26T10:00:00Z"
  --   },
  --   {
  --     "id": "uuid", "name": "Backend Write Key",
  --     "key_hash": "sha256...", "key_prefix": "sk_write_xyz",
  --     "scope": "write",
  --     "index_slugs": ["products"],
  --     "rate_limit_per_second": 50,
  --     "is_active": true
  --   }
  -- ]

  -- Embedding model connections
  embedding_models_json JSONB NOT NULL DEFAULT '[]',
  -- Example embedding_models_json:
  -- [
  --   {
  --     "id": "uuid", "name": "OpenAI text-embedding-3-small",
  --     "provider": "openai",
  --     "model_name": "text-embedding-3-small",
  --     "dimensions": 1536,
  --     "max_tokens": 8191,
  --     "credentials_ref": "vault://openai/tenant-abc",
  --     "cost_per_1k_tokens_microcents": 2000,
  --     "is_active": true
  --   },
  --   {
  --     "id": "uuid", "name": "Local E5-base",
  --     "provider": "local",
  --     "model_name": "intfloat/e5-base-v2",
  --     "dimensions": 768,
  --     "max_tokens": 512,
  --     "is_active": true
  --   }
  -- ]

  -- Tenant-level configuration
  config_json JSONB NOT NULL DEFAULT '{}',
  -- Example config_json:
  -- {
  --   "plan": "pro",
  --   "max_indexes": 20,
  --   "max_documents_per_index": 1000000,
  --   "max_queries_per_second": 200,
  --   "storage_limit_bytes": 10737418240,
  --   "default_embedding_model_id": "uuid",
  --   "webhook_url": "https://api.example.com/search/events",
  --   "webhook_signing_secret": "whsec_...",
  --   "integrations": {
  --     "prometheus_endpoint": "https://metrics.example.com",
  --     "mcp_enabled": true
  --   }
  -- }

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_tenants_slug ON tenants(slug);
CREATE INDEX idx_tenants_api_keys ON tenants USING GIN (api_keys_json);
```

**API key lookup query:**

```sql
SELECT id, api_keys_json
FROM tenants
WHERE api_keys_json @> '[{"key_prefix": "sk_search_abc"}]'::jsonb;
```

---

## Index Configuration

### indexes

```sql
CREATE TABLE indexes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL,
  name TEXT NOT NULL,
  slug TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'active'
    CHECK (status IN ('creating','active','reindexing','suspended','deleted')),

  -- Field schema (replaces index_fields table)
  fields_json JSONB NOT NULL DEFAULT '[]',
  -- Example fields_json:
  -- [
  --   {
  --     "name": "title", "type": "text",
  --     "searchable": true, "filterable": false,
  --     "sortable": false, "facetable": false,
  --     "boost_weight": 3.0,
  --     "analyzer": "standard", "language": "en"
  --   },
  --   {
  --     "name": "description", "type": "text",
  --     "searchable": true, "filterable": false,
  --     "boost_weight": 1.5
  --   },
  --   {
  --     "name": "price", "type": "float",
  --     "searchable": false, "filterable": true,
  --     "sortable": true, "facetable": true
  --   },
  --   {
  --     "name": "category", "type": "keyword",
  --     "searchable": false, "filterable": true,
  --     "facetable": true
  --   },
  --   {
  --     "name": "title_embedding", "type": "dense_vector",
  --     "dimensions": 1536,
  --     "embedding_model_id": "uuid",
  --     "source_field": "title"
  --   }
  -- ]

  -- Search engine configuration
  config_json JSONB NOT NULL DEFAULT '{}',
  -- Example config_json:
  -- {
  --   "bm25": {"k1": 1.2, "b": 0.75},
  --   "vector": {
  --     "enabled": true, "distance_metric": "cosine",
  --     "hnsw": {"ef_construction": 200, "m": 16, "ef_search": 100}
  --   },
  --   "hybrid": {"enabled": true},
  --   "typo_tolerance": {
  --     "enabled": true,
  --     "min_word_size_one_typo": 4,
  --     "min_word_size_two_typos": 8,
  --     "disabled_on_fields": ["sku", "product_id"]
  --   },
  --   "document_schema": {
  --     "$schema": "https://json-schema.org/draft/2020-12/schema",
  --     "type": "object",
  --     "required": ["title"]
  --   }
  -- }

  -- Ranking profiles (multiple profiles for A/B testing)
  ranking_json JSONB NOT NULL DEFAULT '[]',
  -- Example ranking_json:
  -- [
  --   {
  --     "id": "uuid", "name": "default", "is_default": true,
  --     "rrf_k": 60,
  --     "lexical_weight": 0.5, "vector_weight": 0.5,
  --     "ranking_rules": ["typo","words","proximity","attribute","word_position","exact"],
  --     "field_weights": {"title": 3.0, "description": 1.5},
  --     "reranking": {"enabled": false}
  --   },
  --   {
  --     "id": "uuid", "name": "semantic_heavy",
  --     "is_default": false,
  --     "rrf_k": 60,
  --     "lexical_weight": 0.3, "vector_weight": 0.7,
  --     "field_weights": {"title": 2.0, "description": 2.0},
  --     "reranking": {
  --       "enabled": true,
  --       "model": "cross-encoder/ms-marco-MiniLM-L-12-v2",
  --       "top_k": 100
  --     },
  --     "boosting_rules": [
  --       {"field": "is_featured", "value": true, "boost": 5.0}
  --     ]
  --   }
  -- ]

  -- Synonyms
  synonyms_json JSONB NOT NULL DEFAULT '[]',
  -- Example synonyms_json:
  -- [
  --   {
  --     "type": "equivalent",
  --     "synonyms": ["sneaker", "trainer", "running shoe"]
  --   },
  --   {
  --     "type": "one_way",
  --     "source": "iphone",
  --     "synonyms": ["apple phone", "smartphone"]
  --   }
  -- ]

  -- Index statistics
  stats_json JSONB NOT NULL DEFAULT '{}',
  -- Example stats_json:
  -- {
  --   "document_count": 125000,
  --   "storage_bytes": 524288000,
  --   "last_indexed_at": "2026-05-26T09:45:00Z",
  --   "avg_document_size_bytes": 4194,
  --   "vector_index_size_bytes": 195035648,
  --   "query_count_24h": 15000,
  --   "avg_latency_ms_24h": 12,
  --   "p95_latency_ms_24h": 45
  -- }

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE(tenant_id, slug)
);

CREATE INDEX idx_indexes_tenant ON indexes(tenant_id);
CREATE INDEX idx_indexes_fields ON indexes USING GIN (fields_json);
```

**Load complete index configuration for search engine:**

```sql
SELECT
  i.id, i.slug, i.fields_json, i.config_json,
  i.ranking_json, i.synonyms_json,
  t.embedding_models_json
FROM indexes i
JOIN tenants t ON t.id = i.tenant_id
WHERE i.tenant_id = $1 AND i.slug = $2 AND i.status = 'active';
```

---

## Analytics & Experimentation

### query_log

```sql
CREATE TABLE query_log (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL,
  index_id UUID NOT NULL,
  api_key_id TEXT,
  query_text TEXT NOT NULL,
  query_type TEXT NOT NULL DEFAULT 'keyword'
    CHECK (query_type IN ('keyword','vector','hybrid','semantic')),
  -- Performance
  latency_ms INTEGER NOT NULL,
  total_results INTEGER NOT NULL,
  results_returned INTEGER NOT NULL,
  -- Search context
  search_params JSONB,
  -- Example search_params:
  -- {
  --   "filters": {"category": "electronics", "price": {"$gte": 50}},
  --   "facets": ["category", "brand"],
  --   "ranking_profile": "semantic_heavy",
  --   "page": 1, "per_page": 20
  -- }
  -- Scoring details
  scoring_json JSONB,
  -- Example scoring_json:
  -- {
  --   "lexical_top_score": 12.45,
  --   "vector_top_score": 0.892,
  --   "rrf_top_score": 0.0323,
  --   "reranking_applied": true,
  --   "reranking_latency_ms": 35,
  --   "typo_corrections": 1
  -- }
  -- Experiment tracking
  experiment_json JSONB,
  -- Example experiment_json:
  -- {
  --   "experiment_id": "uuid",
  --   "variant_id": "uuid",
  --   "variant_name": "semantic_heavy"
  -- }
  -- Client context
  client_ip INET,
  user_agent TEXT,
  trace_id TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_query_log_tenant ON query_log(tenant_id, created_at DESC);
CREATE INDEX idx_query_log_index ON query_log(index_id, created_at DESC);
CREATE INDEX idx_query_log_latency ON query_log(tenant_id, latency_ms)
  WHERE latency_ms > 1000;
```

### experiments

```sql
CREATE TABLE experiments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL,
  index_id UUID NOT NULL,
  name TEXT NOT NULL,
  description TEXT,
  status TEXT NOT NULL DEFAULT 'draft'
    CHECK (status IN ('draft','running','paused','completed','cancelled')),
  traffic_percentage INTEGER NOT NULL DEFAULT 100
    CHECK (traffic_percentage BETWEEN 1 AND 100),

  -- Variants with ranking profile overrides
  variants_json JSONB NOT NULL DEFAULT '[]',
  -- Example variants_json:
  -- [
  --   {
  --     "id": "uuid", "name": "control",
  --     "is_control": true, "traffic_weight": 50,
  --     "ranking_profile_name": "default"
  --   },
  --   {
  --     "id": "uuid", "name": "semantic_heavy",
  --     "is_control": false, "traffic_weight": 50,
  --     "config_overrides": {
  --       "lexical_weight": 0.3, "vector_weight": 0.7,
  --       "reranking": {"enabled": true, "top_k": 50}
  --     }
  --   }
  -- ]

  -- Statistical configuration
  stats_config_json JSONB NOT NULL DEFAULT '{}',
  -- Example stats_config_json:
  -- {
  --   "primary_metric": "click_through_rate",
  --   "secondary_metrics": ["mean_reciprocal_rank", "zero_result_rate"],
  --   "min_sample_size": 1000,
  --   "confidence_level": 0.95
  -- }

  -- Results (updated as experiment runs)
  results_json JSONB NOT NULL DEFAULT '{}',
  -- Example results_json:
  -- {
  --   "control": {
  --     "query_count": 5230,
  --     "click_through_rate": 0.342,
  --     "mean_reciprocal_rank": 0.671,
  --     "ndcg": 0.583,
  --     "zero_result_rate": 0.045,
  --     "latency_p95_ms": 42
  --   },
  --   "semantic_heavy": {
  --     "query_count": 5180,
  --     "click_through_rate": 0.389,
  --     "mean_reciprocal_rank": 0.714,
  --     "ndcg": 0.621,
  --     "zero_result_rate": 0.032,
  --     "latency_p95_ms": 78
  --   },
  --   "winner": "semantic_heavy",
  --   "p_value": 0.003,
  --   "is_significant": true
  -- }

  started_at TIMESTAMPTZ,
  ended_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_experiments_tenant ON experiments(tenant_id);
CREATE INDEX idx_experiments_status ON experiments(status)
  WHERE status = 'running';
```

---

## Operations

### ai_suggestions

```sql
CREATE TABLE ai_suggestions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL,
  suggestion_type TEXT NOT NULL
    CHECK (suggestion_type IN (
      'relevance_tuning','synonym_discovery','field_weight_optimization',
      'hybrid_ratio_optimization','embedding_model_recommendation',
      'typo_threshold_tuning','cost_optimization','query_intent_classification',
      'result_explanation','index_schema_suggestion'
    )),
  title TEXT NOT NULL,
  description TEXT NOT NULL,
  confidence NUMERIC(3,2) NOT NULL CHECK (confidence BETWEEN 0 AND 1),
  entity_type TEXT NOT NULL,
  entity_id TEXT NOT NULL,
  suggestion_data JSONB NOT NULL,
  status TEXT NOT NULL DEFAULT 'pending'
    CHECK (status IN ('pending','accepted','dismissed','expired')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  resolved_at TIMESTAMPTZ
);

CREATE INDEX idx_ai_suggestions_tenant ON ai_suggestions(tenant_id, status);
```

### audit_log

```sql
CREATE TABLE audit_log (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL,
  actor_id TEXT,
  actor_type TEXT NOT NULL
    CHECK (actor_type IN ('user','system','api_key','ai')),
  action TEXT NOT NULL,
  entity_type TEXT NOT NULL,
  entity_id TEXT NOT NULL,
  changes JSONB,
  ip_address INET,
  user_agent TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_log_tenant ON audit_log(tenant_id, created_at DESC);
CREATE INDEX idx_audit_log_entity ON audit_log(entity_type, entity_id, created_at DESC);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Tenant Configuration | 1 | Embeds users, API keys, embedding models, config |
| Index Configuration | 1 | Embeds fields, ranking profiles, synonyms, stats |
| Analytics | 1 | query_log (partitioned) |
| Experimentation | 1 | Embeds variants, stats config, results |
| Operations | 2 | ai_suggestions, audit_log (partitioned) |
| **Total** | **6** | 2 partitioned tables |

---

## Key Design Decisions

1. **Index as a self-contained configuration document** — Fields, ranking profiles, synonyms, BM25/HNSW config, and statistics are all embedded in the index row. The search engine loads one row and has everything needed to configure itself. This matches how search engines actually consume configuration: atomically, as a single unit. Configuration cache invalidation is trivial — watch the index's updated_at timestamp.

2. **Multiple ranking profiles embedded in index** — The ranking_json array holds multiple named profiles (e.g., "default", "semantic_heavy", "ecommerce_boost"). A/B experiments reference profiles by name. This enables relevance experimentation without creating separate database entities — the experiment just specifies which profile name each variant uses.

3. **API keys embedded in tenant** — Following Meilisearch's pattern, API keys with scope (search/write/admin) and index restrictions live in the tenant's api_keys_json. Key lookup uses a GIN-indexed JSONB containment query on the key_prefix. The trade-off: no foreign key enforcement on index references within the key, and concurrent key operations require tenant-row-level locking.

4. **Embedding models as tenant-level resources** — Embedding model connections (provider, credentials, dimensions, cost) are embedded in the tenant rather than the index. A model can be referenced by multiple indexes' vector fields via its embedded ID. This keeps credential management centralised while allowing per-field model selection.

5. **Query log remains relational** — Despite the JSONB-heavy design, query_log stays in its own partitioned table because it is write-heavy (every search query generates a row) and benefits from time-range partitioning, columnar aggregation on latency_ms, and SQL GROUP BY queries for analytics dashboards. Scoring details and experiment context are embedded as JSONB within each log row.

6. **Experiment results embedded in experiment** — Per-variant results (CTR, MRR, NDCG, zero-result rate, latency) are tracked in results_json on the experiment row. This makes the experiment a self-contained document — no need to JOIN with variant tables or aggregate from query logs to display experiment status. Results are updated periodically by a background projection from the query log.

7. **Synonym groups as simple JSONB array** — Synonyms are embedded in the index as a flat array of synonym groups rather than a separate table. This matches how search engines consume synonyms (load all synonyms for an index at once) and simplifies bulk synonym operations (replace the entire array). The trade-off: individual synonym updates require reading and rewriting the full array.

8. **Index statistics pre-computed** — stats_json on the index stores pre-computed metrics (document count, storage, query volume, latency percentiles). These are updated periodically by a background job rather than computed on-demand from query logs. This avoids expensive aggregation queries on every dashboard load.

9. **Scoring details per query** — Each query log entry includes scoring_json with the top scores from lexical and vector retrieval, the final RRF score, and whether reranking was applied. This provides the relevance transparency that no incumbent offers — operators can see exactly how each query was scored and whether the vector or lexical component dominated.

10. **No documents_meta table** — Document tracking (ingestion status, PII flags) is handled by the search engine's own metadata layer rather than duplicated in PostgreSQL. The management API proxies document operations to the search engine. This avoids the synchronisation problem of maintaining parallel document state in two systems.
