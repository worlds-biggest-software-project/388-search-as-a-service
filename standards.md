# Standards & API Reference

> Project: Search-as-a-Service · Generated: 2026-05-06

## Industry Standards & Specifications

### ISO Standards

**ISO/IEC 25010:2023 — Systems and Software Quality Requirements and Evaluation (SQuaRE)**
- URL: https://www.iso.org/standard/78176.html
- Defines eight product quality characteristics (functional suitability, performance efficiency, reliability, compatibility, usability, portability, maintainability, security) applicable to search service design. Performance efficiency sub-characteristics (time behaviour, resource utilisation, capacity) directly map to search latency SLAs, throughput targets, and ANN index sizing decisions.

**ISO/IEC 27001:2022 — Information Security Management Systems**
- URL: https://www.iso.org/standard/82875.html
- Widely required by enterprise buyers for SOC 2 / ISMS certification. Governs access controls, encryption key management, audit logging, and incident response procedures — all relevant to multi-tenant search infrastructure handling customer data.

---

### W3C & IETF Standards

**OpenSearch Description Document (OSDD) 1.1**
- URL: https://github.com/dewitt/opensearch/blob/master/opensearch-1-1-draft-6.md
- MDN reference: https://developer.mozilla.org/en-US/docs/Web/XML/Guides/OpenSearch
- OGC-standardised specification (OpenSearch 1.0): https://www.ogc.org/standards/opensearch/
- XML description format that allows browsers and clients to auto-discover a site's search interface. Not to be confused with Amazon/OpenSearch software; this is the older A9/Amazon search description protocol. Relevant for enabling search endpoint discovery in web applications.

**RFC 9110 — HTTP Semantics**
- URL: https://www.rfc-editor.org/rfc/rfc9110
- Foundation specification for all REST search APIs: defines request methods (GET, POST, PUT, DELETE), status codes, caching headers (Cache-Control, ETag), content negotiation, and conditional requests. All search-as-a-service REST APIs are built on this foundation.

**RFC 8288 — Web Linking**
- URL: https://www.rfc-editor.org/rfc/rfc8288
- Defines the Link header field used in cursor-based and page-based pagination (rel="next", rel="prev", rel="first", rel="last"). Pagination of search result sets should conform to this standard.

**RFC 6749 — OAuth 2.0 Authorization Framework**
- URL: https://www.rfc-editor.org/rfc/rfc6749
- Standard for delegated API access. Most enterprise search APIs require OAuth 2.0 (client credentials flow for M2M) alongside API key authentication. Mandatory for compliance requirements (SOC 2, ISO 27001, GDPR Article 32).

**RFC 7519 — JSON Web Token (JWT)**
- URL: https://www.rfc-editor.org/rfc/rfc7519
- Bearer token format used in OAuth 2.0 flows. Used for scoped, expiring access to search API endpoints. JWT claims can encode tenant identifiers for multi-tenant index isolation.

**RFC 9449 — OAuth 2.0 Demonstrating Proof of Possession (DPoP)**
- URL: https://www.rfc-editor.org/rfc/rfc9449
- Cryptographically binds access tokens to a specific client, preventing token replay attacks — relevant for high-security search API deployments.

**JSON:API v1.1 Specification**
- URL: https://jsonapi.org/format/
- De facto standard for RESTful JSON API design covering pagination, filtering, sorting, error responses, and resource relationships. Defines cursor-pagination profile at https://jsonapi.org/profiles/ethanresnick/cursor-pagination/. Relevant for designing consistent search query request and response schemas.

---

### Data Model & API Specifications

**OpenAPI Specification (OAS) 3.2**
- URL: https://spec.openapis.org/oas/v3.2.0.html
- Industry-standard machine-readable API description format. Elasticsearch publishes an OpenAPI schema at https://github.com/elastic/elasticsearch-specification. A search-as-a-service platform should publish an OpenAPI spec to enable SDK auto-generation, interactive documentation (Swagger UI / Redoc), and client code generation.

**JSON Schema (Draft 2020-12)**
- URL: https://json-schema.org/draft/2020-12
- Used to validate document schemas submitted for indexing, query DSL shapes, and API request/response payloads. OpenAPI 3.1+ uses JSON Schema 2020-12 natively.

**BM25 — Okapi Best Match 25 Retrieval Algorithm**
- Reference paper: Cormack et al. (2009) "Reciprocal Rank Fusion outperforms Condorcet and Individual Rank Learning Methods" — SIGIR 2009: https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf
- BM25 background (Wikipedia): https://en.wikipedia.org/wiki/Okapi_BM25
- Originated in the Okapi IR system at City University London (1980s–1990s). Probabilistic retrieval model; the de facto standard relevance scoring function used by Elasticsearch (via Lucene), OpenSearch, Typesense, Meilisearch, Solr, and ParadeDB. Parameterised by k1 (term saturation) and b (length normalisation); TREC-calibrated defaults are k1=1.2, b=0.75.

**Reciprocal Rank Fusion (RRF)**
- Original paper: Cormack, Clarke & Buettcher (2009): https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf
- Elasticsearch RRF reference: https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reciprocal-rank-fusion
- Azure AI Search RRF documentation: https://learn.microsoft.com/en-us/azure/search/hybrid-search-ranking
- Patent-free hybrid ranking algorithm published 2009. Merges ranked lists from lexical and vector retrieval without score normalisation. RRF score formula: `score = Σ 1/(k + rank)` with k=60 recommended. Implemented natively in Elasticsearch, OpenSearch, Azure AI Search, Weaviate, and Qdrant.

**ANN Index Algorithms — HNSW and IVF**
- FAISS documentation: https://faiss.ai/index.html
- HNSW explanation (Pinecone): https://www.pinecone.io/learn/series/faiss/hnsw/
- ANN-Benchmarks: https://ann-benchmarks.com/
- HNSW (Hierarchical Navigable Small Worlds) is the dominant ANN algorithm for in-memory vector search, providing recall@k of 0.90–0.99 with sub-millisecond query times. IVF (Inverted File Index) is preferred for GPU-accelerated and disk-based scenarios. No single ISO/IEEE standard; de facto implementation reference is FAISS (Meta AI, MIT licence).

**Meilisearch Search API Specification**
- URL: https://specs.meilisearch.dev/specifications/text/0118-search-api.html
- Publicly available formal specification for the Meilisearch search query API. Useful reference for designing a search query DSL covering fields, filters, facets, sort, pagination, highlight, and cropping parameters.

---

### Security & Authentication Standards

**OWASP API Security Top 10 (2023)**
- URL: https://owasp.org/API-Security/editions/2023/en/0xa2-broken-authentication/
- OWASP OAuth 2.0 Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/OAuth2_Cheat_Sheet.html
- Defines the 10 most critical API security risks. Particularly relevant: Broken Object Level Authorization (BOLA/IDOR) for per-tenant index isolation, Broken Authentication, Excessive Data Exposure in search responses, and Unrestricted Resource Consumption (rate limiting). The cheat sheet specifies current OAuth 2.0 security best practices derived from RFC 9700.

**GDPR (EU) 2016/679 — General Data Protection Regulation**
- URL: https://gdpr-info.eu/
- Regulates personal data within EU-origin search indexes. Key requirements: data minimisation, right to erasure (document deletion propagated to indexes), data residency (index storage within jurisdiction), encryption at rest and in transit (Article 32), and audit logging. If personal data is indexed, GDPR compliance must be designed in from the start.

**FIPS 140-2 / FIPS 197 — Cryptographic Module Standards**
- FIPS 140-2: https://csrc.nist.gov/publications/detail/fips/140/2/final
- FIPS 197 (AES): https://csrc.nist.gov/publications/detail/fips/197/final
- AES-256 encryption at rest is the industry standard for GDPR-compliant, SOC 2-certified, and FedRAMP search infrastructure. ICO guidance specifically recommends FIPS 140-2 and FIPS 197 for GDPR Article 32 encryption obligations.

---

### MCP Server Specifications

**Model Context Protocol (MCP)**
- URL: https://modelcontextprotocol.io/
- GitHub specification: https://github.com/modelcontextprotocol/specification
- Open protocol (Anthropic, 2024) standardising how AI agents discover and invoke tools and resources. A search-as-a-service platform implementing an MCP server would allow any MCP-compatible AI agent to query search indexes without bespoke integration code. Directly relevant for RAG and AI agent use cases, which represent the largest growth segment for search infrastructure in 2026.

---

## Similar Products — Developer Documentation & APIs

### Algolia

- **Description:** Typo-tolerant search SaaS optimised for e-commerce and content discovery. Sub-millisecond query latency; strong non-technical relevance tuning UI.
- **API Documentation:** https://www.algolia.com/doc/rest-api/search
- **SDKs/Libraries:** JavaScript, Python, Ruby, Java, Go, Kotlin, Swift, PHP, .NET — https://www.algolia.com/developers/
- **Developer Guide:** https://www.algolia.com/doc/guides/getting-started/quick-start/
- **Standards:** REST/JSON; custom query DSL; OpenAPI spec not published
- **Authentication:** Application ID + API key (search key, write key, admin key per index)

---

### Elasticsearch

- **Description:** Mature full-text search engine built on Apache Lucene. ELSER sparse vectors, weighted RRF, real-time aggregations, rich ecosystem.
- **API Documentation:** https://www.elastic.co/docs/api/doc/elasticsearch/
- **OpenAPI Specification:** https://github.com/elastic/elasticsearch-specification
- **SDKs/Libraries:** Python, JavaScript, Go, Java, Rust, PHP, .NET, Ruby — https://www.elastic.co/guide/en/elasticsearch/client/
- **Developer Guide:** https://www.elastic.co/guide/en/elasticsearch/reference/current/getting-started.html
- **Standards:** REST/JSON; Query DSL (proprietary); OpenAPI 2.0 for Elastic Cloud management API
- **Authentication:** API key (preferred), username/password, TLS client certificates, OAuth 2.0 (Elastic Cloud)

---

### OpenSearch (opensearch.org)

- **Description:** Apache 2.0 fork of Elasticsearch maintained by AWS and community. REST API broadly compatible with Elasticsearch; gRPC experimental in OpenSearch 3.0.
- **API Documentation:** https://docs.opensearch.org/latest/api-reference/
- **OpenAPI Specification:** https://github.com/opensearch-project/opensearch-api-specification
- **SDKs/Libraries:** Python (opensearch-py), JavaScript, Java, Go, Rust, .NET — https://docs.opensearch.org/latest/clients/
- **Developer Guide:** https://docs.opensearch.org/latest/getting-started/
- **Standards:** REST/JSON; OpenSearch API Specification in OpenAPI format; gRPC (experimental, OpenSearch 3.0+)
- **Authentication:** HTTP Basic, API key, IAM (AWS SigV4 for OpenSearch Service), SAML

---

### Amazon OpenSearch Service (Serverless)

- **Description:** AWS-managed OpenSearch with auto-scaling, sparse vector semantic enrichment without external ML infrastructure.
- **API Documentation:** https://docs.aws.amazon.com/opensearch-service/latest/developerguide/
- **SDKs/Libraries:** AWS SDK for Python (boto3), JavaScript, Java, Go, Rust, .NET — https://aws.amazon.com/developer/tools/
- **Developer Guide:** https://docs.aws.amazon.com/opensearch-service/latest/developerguide/gsg.html
- **Standards:** REST/JSON (OpenSearch compatible); AWS SigV4 request signing
- **Authentication:** AWS IAM (SigV4 signing), fine-grained access control (OpenID Connect / SAML)

---

### Azure AI Search

- **Description:** Microsoft-managed search service with hybrid search (BM25 + vector), semantic ranking (L2 reranking), and multimodal search via Azure AI integration.
- **API Documentation:** https://learn.microsoft.com/en-us/rest/api/searchservice/
- **API Versions:** https://learn.microsoft.com/en-us/rest/api/searchservice/search-service-api-versions
- **OpenAPI Specification:** https://github.com/Azure/azure-rest-api-specs (TypeSpec and OpenAPI formats)
- **SDKs/Libraries:** .NET, Python, JavaScript, Java — https://learn.microsoft.com/en-us/azure/search/search-sdk-overview
- **Developer Guide:** https://learn.microsoft.com/en-us/azure/search/search-get-started-rest
- **Standards:** REST/JSON; OData query syntax for filtering; OpenAPI 3.x (TypeSpec-generated)
- **Authentication:** API key (query key / admin key), Azure AD (OAuth 2.0 + RBAC), Managed Identity

---

### Typesense

- **Description:** AGPL v3 open-source search engine optimised for developer ergonomics. Query-time parameter configuration; built-in S-BERT and E-5 embedding generation; conversational RAG.
- **API Documentation:** https://typesense.org/docs/30.2/api/ (latest version)
- **All Versions:** https://typesense.org/docs/
- **SDKs/Libraries:** JavaScript, Python, Ruby, Go, PHP, Java, C#, Dart, Swift — https://typesense.org/docs/guide/installing-client.html
- **Developer Guide:** https://typesense.org/docs/guide/
- **Standards:** REST/JSON; versioned API spec (no published OpenAPI); Postman collection at https://www.postman.com/typesense/typesense-api/
- **Authentication:** API key per collection/operation scope; no OAuth 2.0

---

### Meilisearch

- **Description:** MIT-licensed open-source search engine with zero-config instant search, hybrid search, and simple REST API. Low operational overhead.
- **API Documentation:** https://www.meilisearch.com/docs/reference/api/overview
- **Formal Spec:** https://specs.meilisearch.dev/specifications/text/0118-search-api.html
- **SDKs/Libraries:** JavaScript, Python, Rust, Go, Ruby, PHP, Java, .NET, Swift, Dart — https://www.meilisearch.com/docs/learn/getting_started/supported_sdks
- **Developer Guide:** https://www.meilisearch.com/docs/getting_started/overview
- **Standards:** REST/JSON; no published OpenAPI; internal spec available at specs.meilisearch.dev
- **Authentication:** Master key (admin) + scoped API keys (generated from master); tenant tokens for multi-tenant isolation

---

### Weaviate

- **Description:** Vector-first database optimised for semantic search and RAG pipelines. Supports REST, GraphQL, and gRPC; multi-vector search; built-in generative search.
- **API Documentation:** https://weaviate.io/developers/weaviate/api
- **REST API:** https://docs.weaviate.io/weaviate/api/rest
- **GraphQL API:** https://docs.weaviate.io/weaviate/api/graphql
- **SDKs/Libraries:** Python (v4+), TypeScript (v3+), Go, Java — https://weaviate.io/developers/weaviate/client-libraries
- **Developer Guide:** https://docs.weaviate.io/weaviate/quickstart/local
- **Standards:** REST/JSON; GraphQL (query interface); gRPC (high-performance batch and search, Python v4+ / TS v3+ default)
- **Authentication:** API key (Weaviate Cloud), OIDC (OpenID Connect), anonymous (self-hosted)

---

### Pinecone

- **Description:** Fully managed serverless vector database specialised for dense and hybrid (dense+sparse) semantic search. Integrated embedding generation option.
- **API Documentation:** https://docs.pinecone.io/guides/get-started/overview
- **SDK Documentation:** https://sdk.pinecone.io/
- **SDKs/Libraries:** Python (pinecone), JavaScript/TypeScript — https://docs.pinecone.io/reference/api/introduction
- **Developer Guide:** https://docs.pinecone.io/guides/get-started/quickstart
- **Standards:** REST/JSON; current stable API version: 2025-10 (pin in headers/SDK config)
- **Authentication:** API key per project; no OAuth 2.0

---

### Qdrant

- **Description:** Open-source (Apache 2.0) vector search engine with REST and gRPC APIs, structured filtering on vector results, and payload indexing.
- **API Documentation:** https://qdrant.tech/documentation/interfaces/
- **Cloud API:** https://qdrant.tech/documentation/cloud-api/
- **Python Client:** https://python-client.qdrant.tech/
- **SDKs/Libraries:** Python (qdrant-client), JavaScript, Go, Rust, Java — https://github.com/qdrant/qdrant-client
- **Developer Guide:** https://qdrant.tech/documentation/quickstart/
- **Standards:** REST/JSON (port 6333); gRPC (port 6334); OpenAPI spec published
- **Authentication:** API key; no built-in OAuth 2.0 (Qdrant Cloud adds token-based auth)

---

### ParadeDB (pg_search)

- **Description:** PostgreSQL extension providing BM25 full-text search and hybrid search (BM25 + pgvector) using Tantivy (Rust/Lucene-equivalent). SQL-native; no separate index cluster.
- **API Documentation:** https://docs.paradedb.com/documentation/concepts/bm25
- **v2 API blog:** https://www.paradedb.com/blog/v2api
- **SDKs/Libraries:** Any PostgreSQL client or ORM (psycopg2, asyncpg, SQLAlchemy, Prisma, TypeORM, etc.)
- **Developer Guide:** https://www.paradedb.com/blog/hybrid-search-in-postgresql-the-missing-manual
- **Standards:** SQL (PostgreSQL dialect); @@@ operator for BM25 queries; pgvector for vector similarity; standard COPY/INSERT for ingestion
- **Authentication:** PostgreSQL role-based access control (RBAC); all auth handled by Postgres layer

---

## Notes

**Evolving Standards — Vector Search**
No ISO or IEEE standard currently governs ANN indexing algorithms or vector search quality metrics. ANN-Benchmarks (https://ann-benchmarks.com/) provides de facto community benchmarking. The industry uses recall@k (k=1, 10, 100) as the primary quality metric; latency at a given recall threshold (e.g., 0.95-recall P99 latency) is the dominant performance SLA pattern. HNSW is effectively the dominant in-memory ANN algorithm as of 2026, but IVF-PQ variants remain common for disk-based and GPU-accelerated workloads.

**MCP as Emerging Standard**
Model Context Protocol (MCP) is seeing rapid adoption in 2026 as a standard integration layer between search services and AI agents. Building an MCP server alongside the REST API would enable drop-in compatibility with Claude, LangChain, LlamaIndex, and other AI agent frameworks without custom integration code.

**gRPC as High-Performance Alternative**
Both OpenSearch (3.0+, experimental) and Weaviate (Python v4+, TypeScript v3+) have adopted gRPC as a high-performance complement to REST for batch ingestion and search-heavy workloads. Qdrant has supported dual REST/gRPC from inception. A new search platform should consider gRPC for its SDK layer while maintaining REST for broad compatibility.

**OpenAPI Specification Adoption**
Elasticsearch publishes a machine-readable OpenAPI schema; OpenSearch publishes an OpenAPI API specification repository. Meilisearch and Typesense do not publish formal OpenAPI schemas. Publishing an OpenAPI 3.2 spec from day one enables SDK generation, interactive documentation, and contract testing — a significant developer experience advantage.
