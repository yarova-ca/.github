# Rohith Yadla

**Staff AI Platform Engineer** · Founder of [Yarova Inc.](https://yarova.ca) · Vancouver, Canada

I build multi-tenant platforms where the isolation, the blast radius, and the zero-failure story are proven, not claimed. The repos below are the portfolio behind that claim.

> **Currently open to Staff / Principal platform roles.**
> Remote US, remote Canada, or Vancouver / Toronto in-person.
> [rohithvarmayadla@gmail.com](mailto:rohithvarmayadla@gmail.com) · [linkedin.com/in/rohithyadla](https://linkedin.com/in/rohithyadla) · [yarova.ca](https://yarova.ca)

---

## What I build

**AI platform + agent runtime.** LLM Gateway (multi-tenant routing, semantic cache, per-tenant cost attribution, provider failover), LangGraph + Temporal for durable agents, MCP tool servers with per-tenant allowlisting, Langfuse for eval and trace.

**Kubernetes platform at scale.** EKS and OpenShift, Karpenter for CPU and GPU pools, Argo CD GitOps, Argo Rollouts progressive delivery with analysis gates, Terraform module libraries, multi-account AWS governance via Organizations and SCPs.

**Data at multi-tenant scale.** PostgreSQL with CloudNativePG and Patroni HA, PgBouncer for connection pooling, pgvector for embeddings, ClickHouse for high-cardinality analytics, Kafka for ingest fan-out.

**Observability and reliability.** Prometheus, Grafana, OpenTelemetry, Loki, Tempo. SLO frameworks with multi-window multi-burn-rate alerting and error-budget policy. Per-tenant cardinality controls.

**Security and supply chain.** Vault with External Secrets Operator for zero-trust dynamic credentials, OPA Gatekeeper admission, Trivy continuous scanning, cosign image signing, IRSA for pod identity, KMS envelope encryption per tenant.

---

## Pinned repositories

### [platform-engineering-ai-agents](https://github.com/yarova-ca/platform-engineering-ai-agents)

A 24-component multi-tenant platform reference with full AI runtime. Five sovereignty archetypes (B2B, B2B AI-native, B2B2C, regulated, B2C) with stated Zero-Failure Constraints, cellularization passing the Rule of 5 percent, CAP choice per flow, expand / dual-write / backfill / shift / contract migration rhythm, burn-rate SLO alerts, and a forget-tenant drill. Distinguished-level L8 design documents mapping architectural decisions to real code.

**Hiring managers start here:** [`docs/archetypes/b2b.md`](https://github.com/yarova-ca/platform-engineering-ai-agents/blob/main/docs/archetypes/b2b.md). Zero-to-L8 walkthrough of a complete B2B platform in one document.

### [llm-gateway-demo](https://github.com/yarova-ca/llm-gateway-demo)

Runnable multi-tenant LLM Gateway. FastAPI. OpenAI-compatible `/v1/chat/completions`. Tenant auth via Bearer key, per-tenant rate limits in Redis, exact-match cache, policy-based routing with provider fallback, OTEL tracing. `docker compose up` and it answers requests.

### [langgraph-temporal-demo](https://github.com/yarova-ca/langgraph-temporal-demo)

Runnable durable agent. LangGraph for the graph of thinking, Temporal for crash-safe workflow state, Postgres checkpointer, human-in-the-loop approval via Temporal signal, MCP-style tool with per-tenant allowlisting. `docker compose up` and the agent pauses for human approval before proceeding.

---

## Experience in one paragraph

Founded **Yarova Inc.** in Feb 2018 as a boutique platform-engineering consultancy. Current engagement (2023 to present): **Stripe**, on multi-tenant LLM platform, agent runtime, vector retrieval, and observability at fintech scale. Prior engagement (2018 to 2023, 5 years): **Salesforce**, embedded Staff Platform Engineer on a Kubernetes platform serving 30+ teams and 200+ microservices across multi-AZ. Before Yarova: **CIBC** Toronto (regulated platform modernization) and **Morgan Stanley** Montreal (institutional data warehousing and initial cloud migration groundwork).

---

## Engineering writing

The `docs/` tree of the main repo is the book. Topics include:

- **Cellularization and the Rule of 5%.** Why a sealed failure domain beats any IAM-policy wall, and how to size it.
- **Zero-Failure Constraint.** The one-sentence rule that, if broken, ends a platform, stated per sovereignty archetype.
- **Jitter rule and thundering herd.** `Wait = min(cap, base * 2^attempt) + random(0, jitter)`. Where every retry uses it.
- **Migration rhythm.** Expand, dual-write, backfill, shift, contract. Every schema change, every system swap.
- **CAP choice under partition.** Stated per flow, up front, instead of discovered at 3 AM.
- **Kill switches.** Pre-declared trades when a scenario fires.
- **AI platform patterns.** Per-tenant LLM Gateway, cryptographic sharding on prompt logs, durable agents with HITL, eval-gated rollouts.

---

## Open to new roles

| Title | Tier |
|---|---|
| Staff AI Platform Engineer | Primary |
| Agent Platform Engineer | Primary |
| AI Infrastructure Engineer | Primary |
| LLM Platform Engineer | Primary |
| Staff Platform Engineer (Kubernetes) | Secondary |
| Principal Platform Engineer | Stretch |

**Locations.** Remote (Canada and US), Vancouver, Toronto, San Francisco Bay Area, Seattle, New York.

**Target comp.** Total comp in the $280K to $450K range (USD or CAD equivalent, depending on market). Base plus equity plus bonus.

**Work authorization.** Canadian citizen. TN visa available for US roles.

---

## Contact

- [rohithvarmayadla@gmail.com](mailto:rohithvarmayadla@gmail.com)
- [linkedin.com/in/rohithyadla](https://linkedin.com/in/rohithyadla)
- [yarova.ca](https://yarova.ca)
