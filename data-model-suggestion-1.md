# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Search-as-a-Service · Created: 2026-05-26

## Philosophy

Every configuration concept in the search platform — index, field, embedding model, ranking profile, synonym group, experiment — lives in its own table with strict foreign key relationships. This model governs the management and configuration layer of the search service, not the actual search index storage (which lives in the search engine's inverted index and ANN structures). The PostgreSQL schema handles tenant management, index configuration, API key scoping, relevance tuning, query analytics, and A/B experimentation.

The normalized design reflects the natural hierarchy of a search service: a tenant has indexes, each index has fields with per-field configuration (searchable, filterable, boost weight), each index has a ranking profile that controls BM25 parameters and RRF fusion weights, and each field can optionally reference an embedding model for automatic vector generation. These relationships are best expressed through foreign keys rather than nested documents because they change independently — updating a field's boost weight should not require rewriting the entire index configuration.

The trade-off is that reading a complete index configuration for the search engine requires JOINing across indexes, index_fields, ranking_profiles, synonym_groups, and embedding_models. For a configuration that changes infrequently and is cached aggressively, this is an acceptable cost for the integrity guarantees and query flexibility that normalisation provides.

**Best for:** Teams operating a multi-tenant search platform with complex per-index configuration, fine-grained API key scoping, and a mature relevance tuning workflow involving A/B experiments.

**Trade-offs:**
- Pro: Full referential integrity across indexes, fields, ranking profiles, and embedding models
- Pro: Per-field configuration (boost weights, searchable/filterable flags) is independently updatable
- Pro: API keys scoped to specific indexes with separate search/write/admin permissions
- Pro: Query log enables cross-index, cross-tenant analytics with standard SQL
- Con: Index configuration read requires JOINing 4-5 tables (cached in practice)
- Con: 14 tables increases migration complexity for schema evolution
- Con: Synonym groups as separate table adds write overhead for bulk synonym updates
- Con: Document metadata tracking at scale requires partitioning

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| BM25 (Okapi) | Ranking profiles store k1 and b parameters per index; TREC defaults k1=1.2, b=0.75 |
| Reciprocal Rank Fusion | Ranking profiles store RRF k parameter (default 60) and lexical/vector weight ratio |
| HNSW | Index vector configuration stores ef_construction, m, and ef_search parameters |
| OpenAPI 3.2 | API key scoping aligns with OpenAPI security schemes; index schemas map to JSON Schema |
| JSON Schema 2020-12 | Document schema stored per index for ingestion validation |
| OAuth 2.0 (RFC 6749) | User authentication; API keys support client_credentials flow for M2M access |
| JWT (RFC 7519) | Scoped API tokens encode tenant_id and index permissions in JWT claims |
| ISO/IEC 27001 | Audit log, API key rotation, encryption references align with ISMS requirements |
| GDPR | Document metadata tracks PII flags; audit log records data access; right to erasure via document deletion |
| MCP | Index configuration exportable as MCP tool definitions for AI agent integration |
| OWASP API Security | API key scoping prevents BOLA/IDOR; rate limiting per key; per-tenant index isolation |

---

## Tenant & Access Management

### tenants

```sql
CREATE TABLE tenants (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  slug TEXT NOT NULL UNIQUE,
  status TEXT NOT NULL DEFAULT 'active'
    CHECK (status IN ('active','suspended','cancelled')),
  plan TEXT NOT NULL DEFAULT 'free'
    CHECK (plan IN ('free','starter','pro','enterprise')),
  max_indexes INTEGER NOT NULL DEFAULT 5,
  max_documents_per_index INTEGER NOT NULL DEFAULT 100000,
  max_queries_per_second INTEGER NOT NULL DEFAULT 50,
  storage_limit_bytes BIGINT NOT NULL DEFAULT 1073741824,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### users

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id),
  email TEXT NOT NULL,
  name TEXT NOT NULL,
  role TEXT NOT NULL DEFAULT 'developer'
    CHECK (role IN ('owner','admin','developer','analyst','billing','service_account')),
  is_active BOOLEAN NOT NULL DEFAULT true,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE(tenant_id, email)
);

CREATE INDEX idx_users_tenant ON users(tenant_id);
```

### api_keys

```sql
CREATE TABLE api_keys (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id),
  created_by UUID NOT NULL REFERENCES users(id),
  name TEXT NOT NULL,
  key_hash TEXT NOT NULL,
  key_prefix TEXT NOT NULL,
  scope TEXT NOT NULL
    CHECK (scope IN ('search','write','admin')),
  index_ids UUID[],
  rate_limit_per_second INTEGER,
  expires_at TIMESTAMPTZ,
  is_active BOOLEAN NOT NULL DEFAULT true,
  last_used_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_api_keys_prefix ON api_keys(key_prefix);
CREATE INDEX idx_api_keys_tenant ON api_keys(tenant_id);
```

---

## Index Configuration

### indexes

```sql
CREATE TABLE indexes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id),
  name TEXT NOT NULL,
  slug TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'active'
    CHECK (status IN ('creating','active','reindexing','suspended','deleted')),
  -- BM25 configuration
  bm25_k1 NUMERIC(4,2) NOT NULL DEFAULT 1.2,
  bm25_b NUMERIC(4,2) NOT NULL DEFAULT 0.75,
  -- Vector configuration
  vector_enabled BOOLEAN NOT NULL DEFAULT false,
  vector_dimensions INTEGER,
  vector_distance_metric TEXT DEFAULT 'cosine'
    CHECK (vector_distance_metric IN ('cosine','euclidean','dot_product')),
  -- HNSW parameters
  hnsw_ef_construction INTEGER DEFAULT 200,
  hnsw_m INTEGER DEFAULT 16,
  hnsw_ef_search INTEGER DEFAULT 100,
  -- Hybrid search
  hybrid_enabled BOOLEAN NOT NULL DEFAULT false,
  -- Typo tolerance
  typo_tolerance_enabled BOOLEAN NOT NULL DEFAULT true,
  typo_min_word_size_one INTEGER NOT NULL DEFAULT 4,
  typo_min_word_size_two INTEGER NOT NULL DEFAULT 8,
  -- Document schema
  document_schema JSONB,
  -- Example document_schema (JSON Schema 2020-12):
  -- {
  --   "$schema": "https://json-schema.org/draft/2020-12/schema",
  --   "type": "object",
  --   "properties": {
  --     "title": {"type": "string"},
  --     "description": {"type": "string"},
  --     "price": {"type": "number"},
  --     "category": {"type": "string"}
  --   },
  --   "required": ["title"]
  -- }
  -- Stats
  document_count BIGINT NOT NULL DEFAULT 0,
  storage_bytes BIGINT NOT NULL DEFAULT 0,
  last_indexed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE(tenant_id, slug)
);

CREATE INDEX idx_indexes_tenant ON indexes(tenant_id);
```

### index_fields

```sql
CREATE TABLE index_fields (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  index_id UUID NOT NULL REFERENCES indexes(id) ON DELETE CASCADE,
  field_name TEXT NOT NULL,
  field_type TEXT NOT NULL
    CHECK (field_type IN (
      'text','keyword','integer','float','boolean',
      'date','geo_point','dense_vector','sparse_vector','nested'
    )),
  is_searchable BOOLEAN NOT NULL DEFAULT true,
  is_filterable BOOLEAN NOT NULL DEFAULT false,
  is_sortable BOOLEAN NOT NULL DEFAULT false,
  is_facetable BOOLEAN NOT NULL DEFAULT false,
  is_stored BOOLEAN NOT NULL DEFAULT true,
  boost_weight NUMERIC(5,2) NOT NULL DEFAULT 1.0,
  -- Vector field configuration
  embedding_model_id UUID REFERENCES embedding_models(id),
  vector_dimensions INTEGER,
  -- Text analysis
  analyzer TEXT DEFAULT 'standard',
  language TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE(index_id, field_name)
);

CREATE INDEX idx_index_fields_index ON index_fields(index_id);
```

### embedding_models

```sql
CREATE TABLE embedding_models (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id),
  name TEXT NOT NULL,
  provider TEXT NOT NULL
    CHECK (provider IN ('openai','cohere','huggingface','local','custom')),
  model_name TEXT NOT NULL,
  dimensions INTEGER NOT NULL,
  max_tokens INTEGER,
  credentials_ref TEXT,
  base_url TEXT,
  cost_per_1k_tokens_microcents INTEGER,
  is_active BOOLEAN NOT NULL DEFAULT true,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_embedding_models_tenant ON embedding_models(tenant_id);
```

---

## Relevance Tuning

### ranking_profiles

```sql
CREATE TABLE ranking_profiles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  index_id UUID NOT NULL REFERENCES indexes(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  is_default BOOLEAN NOT NULL DEFAULT false,
  -- RRF configuration
  rrf_k INTEGER NOT NULL DEFAULT 60,
  lexical_weight NUMERIC(3,2) NOT NULL DEFAULT 0.5,
  vector_weight NUMERIC(3,2) NOT NULL DEFAULT 0.5,
  -- Ranking rule order
  ranking_rules TEXT[] NOT NULL DEFAULT '{typo,words,proximity,attribute,word_position,exact}',
  -- Field weight overrides (field_name → weight)
  field_weights JSONB NOT NULL DEFAULT '{}',
  -- Example field_weights:
  -- {"title": 3.0, "description": 1.5, "category": 1.0}
  -- Semantic reranking (L2)
  reranking_enabled BOOLEAN NOT NULL DEFAULT false,
  reranking_model TEXT,
  reranking_top_k INTEGER DEFAULT 100,
  -- Custom boosting rules
  boosting_rules JSONB,
  -- Example boosting_rules:
  -- [
  --   {"field": "is_featured", "value": true, "boost": 5.0},
  --   {"field": "created_at", "decay": "exponential", "origin": "now", "scale": "7d"}
  -- ]
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ranking_profiles_index ON ranking_profiles(index_id);
CREATE UNIQUE INDEX idx_ranking_profiles_default ON ranking_profiles(index_id)
  WHERE is_default = true;
```

### synonym_groups

```sql
CREATE TABLE synonym_groups (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  index_id UUID NOT NULL REFERENCES indexes(id) ON DELETE CASCADE,
  synonym_type TEXT NOT NULL DEFAULT 'equivalent'
    CHECK (synonym_type IN ('equivalent','one_way')),
  source_term TEXT,
  synonyms TEXT[] NOT NULL,
  is_active BOOLEAN NOT NULL DEFAULT true,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_synonym_groups_index ON synonym_groups(index_id);
```

---

## Document Tracking

### documents_meta

```sql
CREATE TABLE documents_meta (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  index_id UUID NOT NULL,
  tenant_id UUID NOT NULL,
  external_doc_id TEXT NOT NULL,
  version INTEGER NOT NULL DEFAULT 1,
  status TEXT NOT NULL DEFAULT 'pending'
    CHECK (status IN ('pending','indexing','indexed','failed','deleted')),
  size_bytes INTEGER,
  field_count INTEGER,
  has_vector BOOLEAN NOT NULL DEFAULT false,
  embedding_latency_ms INTEGER,
  indexing_latency_ms INTEGER,
  contains_pii BOOLEAN NOT NULL DEFAULT false,
  error_message TEXT,
  indexed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE(index_id, external_doc_id)
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_documents_meta_index ON documents_meta(index_id, status);
CREATE INDEX idx_documents_meta_tenant ON documents_meta(tenant_id, created_at DESC);
CREATE INDEX idx_documents_meta_external ON documents_meta(index_id, external_doc_id);
```

---

## Analytics & Experimentation

### query_log

```sql
CREATE TABLE query_log (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL,
  index_id UUID NOT NULL,
  api_key_id UUID,
  query_text TEXT NOT NULL,
  query_type TEXT NOT NULL DEFAULT 'keyword'
    CHECK (query_type IN ('keyword','vector','hybrid','semantic')),
  -- Performance
  latency_ms INTEGER NOT NULL,
  total_results INTEGER NOT NULL,
  results_returned INTEGER NOT NULL,
  -- Search parameters
  filters_used JSONB,
  facets_requested TEXT[],
  ranking_profile_id UUID,
  -- Scores
  rrf_scores JSONB,
  lexical_top_score NUMERIC(10,4),
  vector_top_score NUMERIC(10,4),
  -- Typo tolerance
  typo_corrections INTEGER NOT NULL DEFAULT 0,
  -- Reranking
  reranking_applied BOOLEAN NOT NULL DEFAULT false,
  reranking_latency_ms INTEGER,
  -- Experiment
  experiment_id UUID,
  variant_id UUID,
  -- Client context
  client_ip INET,
  user_agent TEXT,
  trace_id TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_query_log_tenant ON query_log(tenant_id, created_at DESC);
CREATE INDEX idx_query_log_index ON query_log(index_id, created_at DESC);
CREATE INDEX idx_query_log_experiment ON query_log(experiment_id, created_at DESC)
  WHERE experiment_id IS NOT NULL;
CREATE INDEX idx_query_log_latency ON query_log(tenant_id, latency_ms)
  WHERE latency_ms > 1000;
```

### experiments

```sql
CREATE TABLE experiments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id),
  index_id UUID NOT NULL REFERENCES indexes(id),
  name TEXT NOT NULL,
  description TEXT,
  status TEXT NOT NULL DEFAULT 'draft'
    CHECK (status IN ('draft','running','paused','completed','cancelled')),
  traffic_percentage INTEGER NOT NULL DEFAULT 100
    CHECK (traffic_percentage BETWEEN 1 AND 100),
  -- Statistical configuration
  min_sample_size INTEGER NOT NULL DEFAULT 1000,
  confidence_level NUMERIC(3,2) NOT NULL DEFAULT 0.95,
  -- Metrics
  primary_metric TEXT NOT NULL DEFAULT 'click_through_rate'
    CHECK (primary_metric IN (
      'click_through_rate','mean_reciprocal_rank','ndcg',
      'zero_result_rate','latency_p95','conversion_rate'
    )),
  -- Results
  winner_variant_id UUID,
  started_at TIMESTAMPTZ,
  ended_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_experiments_tenant ON experiments(tenant_id);
CREATE INDEX idx_experiments_index ON experiments(index_id);
CREATE INDEX idx_experiments_status ON experiments(status)
  WHERE status = 'running';
```

### experiment_variants

```sql
CREATE TABLE experiment_variants (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  experiment_id UUID NOT NULL REFERENCES experiments(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  is_control BOOLEAN NOT NULL DEFAULT false,
  traffic_weight INTEGER NOT NULL DEFAULT 50,
  ranking_profile_id UUID REFERENCES ranking_profiles(id),
  -- Variant-specific overrides
  config_overrides JSONB NOT NULL DEFAULT '{}',
  -- Example config_overrides:
  -- {
  --   "lexical_weight": 0.7, "vector_weight": 0.3,
  --   "field_weights": {"title": 5.0},
  --   "reranking_enabled": true
  -- }
  -- Results
  query_count INTEGER NOT NULL DEFAULT 0,
  click_through_rate NUMERIC(5,4),
  mean_reciprocal_rank NUMERIC(5,4),
  ndcg NUMERIC(5,4),
  zero_result_rate NUMERIC(5,4),
  latency_p95_ms INTEGER,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_experiment_variants_experiment ON experiment_variants(experiment_id);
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
  entity_id UUID NOT NULL,
  suggestion_data JSONB NOT NULL,
  status TEXT NOT NULL DEFAULT 'pending'
    CHECK (status IN ('pending','accepted','dismissed','expired')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  resolved_at TIMESTAMPTZ
);

CREATE INDEX idx_ai_suggestions_tenant ON ai_suggestions(tenant_id, status);
CREATE INDEX idx_ai_suggestions_entity ON ai_suggestions(entity_type, entity_id);
```

### audit_log

```sql
CREATE TABLE audit_log (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL,
  actor_id UUID,
  actor_type TEXT NOT NULL
    CHECK (actor_type IN ('user','system','api_key','ai')),
  action TEXT NOT NULL,
  entity_type TEXT NOT NULL,
  entity_id UUID NOT NULL,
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
| Tenant & Access | 3 | tenants, users, api_keys |
| Index Configuration | 3 | indexes, index_fields, embedding_models |
| Relevance Tuning | 2 | ranking_profiles, synonym_groups |
| Document Tracking | 1 | documents_meta (partitioned) |
| Analytics & Experimentation | 3 | query_log (partitioned), experiments, experiment_variants |
| Operations | 2 | ai_suggestions, audit_log (partitioned) |
| **Total** | **14** | 3 partitioned tables |

---

## Key Design Decisions

1. **Configuration layer, not document store** — This schema manages the metadata and configuration of the search service, not the actual indexed documents or vector embeddings. The search engine's own storage (inverted indexes, HNSW graphs) is the source of truth for search content. PostgreSQL handles tenants, API keys, index configuration, ranking profiles, and analytics.

2. **Per-field configuration as separate table** — Each field in an index has its own row in index_fields with independently tunable attributes: searchable, filterable, sortable, facetable, boost_weight. This enables fine-grained relevance tuning without rewriting the entire index configuration. The alternative (fields as JSONB on the index) would require parsing and patching JSON to update a single field's weight.

3. **API keys scoped to indexes and operations** — Following Algolia's pattern, API keys have a scope (search/write/admin) and an optional index_ids array restricting which indexes the key can access. This enables least-privilege access: a frontend search key can only read specific indexes, while a backend write key can update documents. Aligns with OWASP BOLA prevention.

4. **BM25 and HNSW parameters on index table** — BM25 k1/b and HNSW ef_construction/m/ef_search are stored directly on the index rather than in a separate configuration table. These are fundamental index-level settings that rarely change independently. The TREC-calibrated defaults (k1=1.2, b=0.75) and common HNSW defaults (ef_construction=200, m=16) are set as column defaults.

5. **Ranking profiles as a separate entity** — Ranking profiles (field weights, RRF parameters, reranking config, boosting rules) are independent of indexes so that multiple profiles can exist per index — one default and others used by A/B experiments. This separation enables relevance experimentation without modifying the production ranking configuration.

6. **Query log captures RRF scoring details** — Each logged query records the top scores from both lexical and vector retrieval, enabling post-hoc analysis of how the hybrid ranking performed. This addresses the "relevance explanation" gap identified in the market research — operators can see whether a query was dominated by lexical or vector results.

7. **Experiment variants reference ranking profiles** — A/B experiments compare different ranking profiles (different field weights, RRF ratios, reranking settings) by routing traffic to variant-specific configurations. Results are tracked per-variant with IR metrics (MRR, NDCG, CTR, zero-result rate). This provides the built-in relevance evaluation framework that no incumbent offers.

8. **Document metadata, not document content** — The documents_meta table tracks document lifecycle (pending → indexing → indexed → deleted) and metadata (size, field count, vector presence, PII flag) without storing the actual document content. The search engine handles content storage. This enables ingestion pipeline monitoring and GDPR compliance tracking.

9. **Embedding model as a shared tenant resource** — Embedding models are tenant-level entities referenced by index fields, not per-index or per-field configurations. A tenant might use one OpenAI model across multiple indexes or different Cohere models for different content types. Cost tracking (cost_per_1k_tokens_microcents) enables the cost prediction feature identified as an underserved area.

10. **Typo tolerance parameters on index** — Following Algolia's pattern, typo tolerance thresholds (min word size for 1 typo, 2 typos) are index-level settings. This enables per-index tuning — an e-commerce catalog might want aggressive typo tolerance while a code search index might want none.
