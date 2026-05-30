# Data Model Suggestion 3: Event-Sourced / Audit-First

> Project: Search-as-a-Service · Created: 2026-05-26

## Philosophy

Every state change in the search platform — index created, field added, ranking profile tuned, synonym updated, document ingested, query executed — is captured as an immutable event in a single append-only event store. The current state of any entity is derived by replaying its event stream. Read-optimised materialised views serve the search engine configuration hot path, analytics dashboards, and experiment results.

This architecture is a natural fit for a search platform because relevance tuning is inherently iterative and experimental: teams adjust field weights, change RRF ratios, add synonyms, and run A/B tests — then need to understand which changes improved or degraded search quality. An event-sourced model makes every configuration change a first-class event that can be correlated with query performance metrics. "Search quality dropped after the March 15 deploy" becomes a queryable temporal question: replay events to see exactly what configuration was active on that date.

The CQRS pattern separates the write path (append configuration and query events) from the read path (search engine reads `rm_index_config`, dashboards read `rm_query_analytics`). Each read model is optimised for its access pattern while the event store preserves the complete, immutable history of every relevance tuning decision.

**Best for:** Teams running a search platform where relevance tuning accountability, temporal configuration queries, and post-hoc analysis of ranking changes are critical — particularly in regulated environments or platforms serving multiple business units with different search quality requirements.

**Trade-offs:**
- Pro: Complete history of every relevance tuning decision — who changed what, when, and why
- Pro: Temporal queries are native: "what was the ranking configuration when query X was slow?"
- Pro: Configuration replay enables debugging ranking changes and their impact on search quality
- Pro: New analytics dimensions can be added by projecting over existing events
- Con: Eventual consistency between event store and search engine configuration (milliseconds in practice)
- Con: High event volume from query logging (every search is an event)
- Con: Configuration changes require event append + read model update instead of direct UPDATE
- Con: Event schema evolution requires careful versioning — old events must remain replayable

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| CloudEvents 1.0 | Event envelope follows CloudEvents spec: ce_source, ce_type, ce_specversion, ce_time |
| BM25 (Okapi) | Index configuration events capture k1 and b parameter changes |
| Reciprocal Rank Fusion | Ranking profile events capture RRF k parameter and lexical/vector weight changes |
| HNSW | Index events capture ef_construction, m, ef_search parameter changes |
| JSON Schema 2020-12 | Index schema changes recorded as events with full schema snapshots |
| OAuth 2.0 (RFC 6749) | API key lifecycle events track creation, scoping, rotation, revocation |
| ISO/IEC 27001 | Event store IS the audit trail — complete, immutable, tamper-evident |
| GDPR | Document events track PII presence; right-to-erasure events recorded with compliance proof |
| MCP | Configuration events enable MCP tool definition generation from current index state |

---

## Event Store Infrastructure

### event_store

```sql
CREATE TABLE event_store (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  stream_type TEXT NOT NULL
    CHECK (stream_type IN (
      'tenant','user','api_key','index','embedding_model',
      'experiment','query','document','ai','config'
    )),
  stream_id UUID NOT NULL,
  version BIGINT NOT NULL,
  event_type TEXT NOT NULL,
  event_data JSONB NOT NULL,
  metadata JSONB NOT NULL DEFAULT '{}',
  -- CloudEvents 1.0 envelope
  ce_source TEXT NOT NULL DEFAULT '/search-service',
  ce_specversion TEXT NOT NULL DEFAULT '1.0',
  ce_type TEXT NOT NULL,
  ce_time TIMESTAMPTZ NOT NULL DEFAULT now(),
  -- Actor
  actor_id UUID,
  actor_type TEXT NOT NULL
    CHECK (actor_type IN (
      'user','system','api_key','embedding_pipeline',
      'reindexer','experiment_engine','analytics_engine','ai'
    )),
  tenant_id UUID NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE(stream_type, stream_id, version)
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_events_stream ON event_store(stream_type, stream_id, version);
CREATE INDEX idx_events_tenant ON event_store(tenant_id, created_at DESC);
CREATE INDEX idx_events_type ON event_store(event_type, created_at DESC);
CREATE INDEX idx_events_ce_type ON event_store(ce_type, ce_time DESC);
```

### stream_snapshots

```sql
CREATE TABLE stream_snapshots (
  stream_type TEXT NOT NULL,
  stream_id UUID NOT NULL,
  version BIGINT NOT NULL,
  snapshot_data JSONB NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (stream_type, stream_id)
);
```

### projection_checkpoints

```sql
CREATE TABLE projection_checkpoints (
  projection_name TEXT PRIMARY KEY,
  last_event_id UUID NOT NULL,
  last_event_time TIMESTAMPTZ NOT NULL,
  events_processed BIGINT NOT NULL DEFAULT 0,
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Event Catalogue

### Tenant Stream

| Event Type | Key Fields | Actor Types |
|------------|------------|-------------|
| tenant.created | name, slug, plan, limits | user |
| tenant.updated | changed_fields | user |
| tenant.plan_changed | old_plan, new_plan, new_limits | user, system |
| tenant.suspended | reason | user, system |
| tenant.reactivated | — | user |

### API Key Stream

| Event Type | Key Fields | Actor Types |
|------------|------------|-------------|
| api_key.created | name, scope (search/write/admin), index_slugs, rate_limit | user |
| api_key.rotated | old_prefix, new_prefix | user |
| api_key.scope_changed | old_scope, new_scope, old_indexes, new_indexes | user |
| api_key.revoked | reason | user, system |
| api_key.expired | — | system |
| api_key.rate_limited | requests_per_second, limit | system |

### Index Stream

| Event Type | Key Fields | Actor Types |
|------------|------------|-------------|
| index.created | name, slug, initial_config (bm25, vector, typo_tolerance) | user |
| index.field_added | field_name, field_type, searchable, filterable, sortable, facetable, boost_weight | user |
| index.field_updated | field_name, changed_attributes | user |
| index.field_removed | field_name | user |
| index.bm25_config_changed | old_k1, new_k1, old_b, new_b | user, ai |
| index.vector_enabled | dimensions, distance_metric, hnsw_config, embedding_model_id | user |
| index.hnsw_config_changed | old_config, new_config | user, ai |
| index.typo_tolerance_changed | old_config, new_config | user, ai |
| index.ranking_profile_created | profile_name, rrf_k, lexical_weight, vector_weight, field_weights, reranking_config | user |
| index.ranking_profile_updated | profile_name, changed_fields | user, ai |
| index.ranking_profile_set_default | profile_name, previous_default | user |
| index.ranking_profile_deleted | profile_name | user |
| index.synonym_added | synonym_type, source_term, synonyms | user, ai |
| index.synonym_removed | synonym_group_id | user |
| index.synonyms_bulk_replaced | count, source | user |
| index.schema_validated | schema_json | system |
| index.reindex_started | reason, estimated_duration_ms | user, system |
| index.reindex_completed | duration_ms, document_count | system |
| index.suspended | reason | user, system |
| index.deleted | — | user |

### Document Stream

| Event Type | Key Fields | Actor Types |
|------------|------------|-------------|
| document.ingested | external_doc_id, size_bytes, field_count | api_key |
| document.embedding_generated | external_doc_id, model_id, dimensions, latency_ms, cost_microcents | embedding_pipeline |
| document.indexed | external_doc_id, indexing_latency_ms | system |
| document.index_failed | external_doc_id, error_message | system |
| document.updated | external_doc_id, version, changed_fields | api_key |
| document.deleted | external_doc_id, reason | api_key, user |
| document.pii_detected | external_doc_id, pii_fields, pii_types | ai |
| document.bulk_ingested | count, total_size_bytes, duration_ms | api_key |

### Query Stream

| Event Type | Key Fields | Actor Types |
|------------|------------|-------------|
| query.executed | query_text, query_type, index_slug, latency_ms, total_results, results_returned | api_key |
| query.scored | lexical_top_score, vector_top_score, rrf_top_score, reranking_applied, reranking_latency_ms | system |
| query.filtered | filters_used, facets_requested, facet_counts | system |
| query.typo_corrected | original_query, corrected_query, corrections_count | system |
| query.zero_results | query_text, index_slug, filters_used | system |
| query.slow | query_text, latency_ms, threshold_ms | system |
| query.experiment_assigned | experiment_id, variant_id, variant_name | experiment_engine |
| query.result_clicked | query_id, document_id, position, latency_to_click_ms | api_key |

### Experiment Stream

| Event Type | Key Fields | Actor Types |
|------------|------------|-------------|
| experiment.created | name, index_slug, variants (with config overrides), stats_config | user |
| experiment.started | traffic_percentage | user |
| experiment.variant_results_updated | variant_id, query_count, ctr, mrr, ndcg, zero_result_rate, latency_p95 | analytics_engine |
| experiment.paused | reason | user |
| experiment.resumed | — | user |
| experiment.winner_declared | variant_id, p_value, is_significant | user, ai |
| experiment.completed | winning_variant, applied_to_default | user |
| experiment.cancelled | reason | user |

### Embedding Model Stream

| Event Type | Key Fields | Actor Types |
|------------|------------|-------------|
| embedding_model.added | provider, model_name, dimensions, cost_per_1k_tokens | user |
| embedding_model.updated | changed_fields | user |
| embedding_model.deactivated | reason | user, system |
| embedding_model.cost_updated | old_cost, new_cost | system |
| embedding_model.error_detected | error_type, error_count, last_error | system |

### AI Stream

| Event Type | Key Fields | Actor Types |
|------------|------------|-------------|
| ai.suggestion_generated | suggestion_type, entity_type, entity_id, confidence, suggestion_data | ai |
| ai.suggestion_accepted | suggestion_id, applied_changes | user |
| ai.suggestion_dismissed | suggestion_id, reason | user |
| ai.synonym_discovered | index_id, term, discovered_synonyms, confidence | ai |
| ai.field_weight_optimized | index_id, profile_name, old_weights, new_weights, improvement_metric | ai |
| ai.hybrid_ratio_optimized | index_id, old_ratio, new_ratio, improvement_metric | ai |
| ai.cost_prediction | index_id, predicted_monthly_cost, embedding_cost, query_cost | ai |

---

## Read Models

### rm_index_config

Pre-computed index configuration for the search engine hot path.

```sql
CREATE TABLE rm_index_config (
  tenant_id UUID NOT NULL,
  index_id UUID NOT NULL,
  index_slug TEXT NOT NULL,
  config_hash TEXT NOT NULL,
  -- Complete configuration document
  fields JSONB NOT NULL,
  bm25_config JSONB NOT NULL,
  vector_config JSONB,
  typo_tolerance JSONB NOT NULL,
  ranking_profiles JSONB NOT NULL,
  synonyms JSONB NOT NULL DEFAULT '[]',
  document_schema JSONB,
  -- Embedding model details (denormalized for search engine)
  embedding_models JSONB,
  -- Stats
  document_count BIGINT NOT NULL DEFAULT 0,
  storage_bytes BIGINT NOT NULL DEFAULT 0,
  last_indexed_at TIMESTAMPTZ,
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (tenant_id, index_id)
);

CREATE UNIQUE INDEX idx_rm_index_config_slug ON rm_index_config(tenant_id, index_slug);
```

### rm_query_analytics

Time-bucketed query analytics for dashboards.

```sql
CREATE TABLE rm_query_analytics (
  tenant_id UUID NOT NULL,
  index_id UUID NOT NULL,
  bucket TIMESTAMPTZ NOT NULL,
  granularity TEXT NOT NULL DEFAULT '1h'
    CHECK (granularity IN ('1m','5m','1h','1d')),
  -- Query counts
  total_queries INTEGER NOT NULL DEFAULT 0,
  keyword_queries INTEGER NOT NULL DEFAULT 0,
  vector_queries INTEGER NOT NULL DEFAULT 0,
  hybrid_queries INTEGER NOT NULL DEFAULT 0,
  -- Performance
  avg_latency_ms INTEGER,
  p50_latency_ms INTEGER,
  p95_latency_ms INTEGER,
  p99_latency_ms INTEGER,
  -- Quality
  zero_result_count INTEGER NOT NULL DEFAULT 0,
  zero_result_rate NUMERIC(5,4),
  avg_results_returned NUMERIC(8,2),
  typo_correction_count INTEGER NOT NULL DEFAULT 0,
  -- Reranking
  reranking_count INTEGER NOT NULL DEFAULT 0,
  avg_reranking_latency_ms INTEGER,
  -- Click metrics
  click_through_count INTEGER NOT NULL DEFAULT 0,
  click_through_rate NUMERIC(5,4),
  avg_click_position NUMERIC(5,2),
  -- Scoring breakdown
  avg_lexical_top_score NUMERIC(10,4),
  avg_vector_top_score NUMERIC(10,4),
  -- Slow queries
  slow_query_count INTEGER NOT NULL DEFAULT 0,
  -- Cost
  embedding_cost_microcents BIGINT NOT NULL DEFAULT 0,
  -- Top queries (for discovery)
  top_queries JSONB NOT NULL DEFAULT '[]',
  -- Example top_queries:
  -- [
  --   {"query": "wireless headphones", "count": 450, "avg_latency_ms": 12, "ctr": 0.42},
  --   {"query": "usb c cable", "count": 380, "avg_latency_ms": 8, "ctr": 0.55}
  -- ]
  -- Top zero-result queries
  top_zero_result_queries JSONB NOT NULL DEFAULT '[]',
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (tenant_id, index_id, bucket, granularity)
);

CREATE INDEX idx_rm_query_analytics_tenant ON rm_query_analytics(tenant_id, bucket DESC);
```

### rm_experiment_dashboard

Current experiment state and results.

```sql
CREATE TABLE rm_experiment_dashboard (
  experiment_id UUID PRIMARY KEY,
  tenant_id UUID NOT NULL,
  index_id UUID NOT NULL,
  index_slug TEXT NOT NULL,
  name TEXT NOT NULL,
  status TEXT NOT NULL,
  traffic_percentage INTEGER NOT NULL,
  -- Per-variant results
  variants JSONB NOT NULL DEFAULT '[]',
  -- Example variants:
  -- [
  --   {
  --     "id": "uuid", "name": "control", "is_control": true,
  --     "traffic_weight": 50,
  --     "config": {"lexical_weight": 0.5, "vector_weight": 0.5},
  --     "results": {
  --       "query_count": 5230,
  --       "click_through_rate": 0.342,
  --       "mean_reciprocal_rank": 0.671,
  --       "ndcg": 0.583,
  --       "zero_result_rate": 0.045,
  --       "latency_p95_ms": 42,
  --       "latency_trend": [38, 40, 42, 41, 42]
  --     }
  --   },
  --   {
  --     "id": "uuid", "name": "semantic_heavy", "is_control": false,
  --     "traffic_weight": 50,
  --     "config": {"lexical_weight": 0.3, "vector_weight": 0.7},
  --     "results": {
  --       "query_count": 5180,
  --       "click_through_rate": 0.389,
  --       "mean_reciprocal_rank": 0.714,
  --       "ndcg": 0.621,
  --       "zero_result_rate": 0.032,
  --       "latency_p95_ms": 78
  --     }
  --   }
  -- ]
  -- Statistical result
  winner_variant_id UUID,
  p_value NUMERIC(6,4),
  is_significant BOOLEAN,
  started_at TIMESTAMPTZ,
  ended_at TIMESTAMPTZ,
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_experiment_tenant ON rm_experiment_dashboard(tenant_id);
CREATE INDEX idx_rm_experiment_status ON rm_experiment_dashboard(status)
  WHERE status = 'running';
```

### rm_document_pipeline

Document ingestion and indexing pipeline status.

```sql
CREATE TABLE rm_document_pipeline (
  tenant_id UUID NOT NULL,
  index_id UUID NOT NULL,
  -- Pipeline stats
  documents_pending INTEGER NOT NULL DEFAULT 0,
  documents_indexing INTEGER NOT NULL DEFAULT 0,
  documents_indexed BIGINT NOT NULL DEFAULT 0,
  documents_failed INTEGER NOT NULL DEFAULT 0,
  -- Performance
  avg_ingestion_latency_ms INTEGER,
  avg_embedding_latency_ms INTEGER,
  avg_indexing_latency_ms INTEGER,
  p95_end_to_end_latency_ms INTEGER,
  -- Cost
  embedding_cost_24h_microcents BIGINT NOT NULL DEFAULT 0,
  -- PII tracking
  documents_with_pii INTEGER NOT NULL DEFAULT 0,
  -- Recent errors
  recent_errors JSONB NOT NULL DEFAULT '[]',
  -- Example recent_errors:
  -- [
  --   {
  --     "external_doc_id": "doc-123",
  --     "error": "embedding model timeout",
  --     "at": "2026-05-26T09:45:00Z"
  --   }
  -- ]
  -- Throughput
  documents_ingested_1h INTEGER NOT NULL DEFAULT 0,
  documents_ingested_24h INTEGER NOT NULL DEFAULT 0,
  last_document_at TIMESTAMPTZ,
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (tenant_id, index_id)
);
```

### rm_api_key_usage

API key usage and rate limiting state.

```sql
CREATE TABLE rm_api_key_usage (
  tenant_id UUID NOT NULL,
  api_key_id UUID NOT NULL,
  api_key_prefix TEXT NOT NULL,
  name TEXT NOT NULL,
  scope TEXT NOT NULL,
  index_slugs TEXT[],
  is_active BOOLEAN NOT NULL,
  -- Usage stats
  requests_1h INTEGER NOT NULL DEFAULT 0,
  requests_24h INTEGER NOT NULL DEFAULT 0,
  requests_total BIGINT NOT NULL DEFAULT 0,
  -- Rate limiting
  current_rps INTEGER NOT NULL DEFAULT 0,
  rate_limit_rps INTEGER,
  rate_limited_count_24h INTEGER NOT NULL DEFAULT 0,
  -- Error stats
  error_count_24h INTEGER NOT NULL DEFAULT 0,
  -- Timing
  last_used_at TIMESTAMPTZ,
  expires_at TIMESTAMPTZ,
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (tenant_id, api_key_id)
);

CREATE INDEX idx_rm_api_key_prefix ON rm_api_key_usage(api_key_prefix);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Infrastructure | 3 | event_store (partitioned), stream_snapshots, projection_checkpoints |
| Read Models | 5 | rm_index_config, rm_query_analytics, rm_experiment_dashboard, rm_document_pipeline, rm_api_key_usage |
| **Total** | **8** | 1 partitioned table (event_store) |

---

## Key Design Decisions

1. **Index configuration changes as granular events** — Each field addition, weight change, synonym update, and ranking profile modification is a separate event. This enables temporal correlation: "search quality dropped after the March 15 field weight change" is answerable by replaying events and correlating with query performance events from the same period. The alternative (storing full configuration snapshots) would hide which specific change caused the degradation.

2. **Query events for relevance analytics** — Every search query generates a query.executed event with full scoring details (lexical score, vector score, RRF score, reranking applied). This provides the search performance debugging and relevance explanation capabilities identified as underserved areas. The event stream can be replayed to compute new metrics retroactively.

3. **Experiment lifecycle as events** — Experiments generate events for each state transition (created → started → variant_results_updated → winner_declared → completed). The results_updated events arrive from the analytics engine as it processes query events. This enables auditing of experiment decisions: who declared the winner, when, and based on what statistical evidence.

4. **Ranking profile changes tracked individually** — Each ranking profile creation, update, and deletion is an event with a diff. This enables a "relevance tuning changelog" — teams can see the full history of ranking configuration changes, who made them, and correlate them with search quality metrics. No incumbent offers this level of relevance change auditing.

5. **rm_index_config as atomic configuration snapshot** — The search engine reads `rm_index_config` — a single row per index containing the complete configuration (fields, BM25, vector, rankings, synonyms, embedding models). This is projected from index stream events. The config_hash field enables cache invalidation: the search engine caches config and re-reads only when the hash changes.

6. **Query analytics with top queries and zero-result queries** — The rm_query_analytics read model pre-computes time-bucketed metrics including the top queries and top zero-result queries per bucket. This enables the analytics dashboard identified in the MVP feature scope without expensive real-time aggregation over raw query events.

7. **Document pipeline as a read model** — Document ingestion, embedding generation, and indexing status are projected from document stream events into rm_document_pipeline. This provides the document-to-searchable latency SLA monitoring identified as an underserved area — the p95_end_to_end_latency_ms field directly tracks whether the freshness SLA is being met.

8. **10 stream types covering the full search domain** — tenant, user, api_key, index, embedding_model, experiment, query, document, ai, config. The query stream is the highest volume; document and index streams contain the most business-critical configuration events. Each stream type has its own event catalogue.

9. **Actor types include infrastructure components** — Beyond user/system/ai, actor types include embedding_pipeline (for vector generation events), reindexer (for reindexing lifecycle), experiment_engine (for experiment assignment events), and analytics_engine (for metric computation events). This enables per-component debugging and performance analysis.

10. **API key usage as a read model** — API key rate limiting state and usage statistics are projected from api_key and query events into rm_api_key_usage. This separates rate limiting enforcement (which reads the read model) from rate limiting policy (which is stored as events). Rate limit changes are auditable events rather than mutable state updates.
