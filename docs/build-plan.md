# Build plan

**Status:** proposal, for the team to agree.

**Approach: walking skeleton first.** Build one thin slice that goes through every layer (edge, BFF, a service, its DB, outbox → Kafka, a consumer, GitOps deploy), then widen. Integration risks surface in week one, not at the end. Course requirements are tagged **R*n*** ([requirements.md](requirements.md)).

## Phase 0 — Foundations (`infra`)
- **Local cluster (dev):**
  - kind + Tilt, with Tilt **profiles** so each dev runs only the slice they work on
  - set a memory budget, since the full stack is about 12–16 GB
- **Operators, single replica locally:** CloudNativePG, Strimzi (one Kafka broker + Kafka Connect with Debezium), Keycloak, Apicurio, RabbitMQ.
- **Edge:** Envoy Gateway with a JWT policy against Keycloak (R23, R24).
- **AKS:**
  - an OpenTofu module for the cluster plus the Argo CD bootstrap (R8, R22)
  - `staging` and `prod` namespaces; TLS on a public hostname (R7, R23)
  - Argo CD Image Updater → staging (R6)
  - create it only for demos and grading, destroy it after
- **CI:** a skeleton workflow (build + test + image) that later gets copied into every repo (R6).
- **Golden path** (decide: template repo or convention plugin). Every service gets these from day one:
  - clean-architecture package layout (R2)
  - Actuator probes (R11)
  - Resilience4j defaults (R13)
  - layered config + ConfigMap reload (R14)
  - `org_id` from the JWT + row-level security (R10)
  - OTel/Prometheus/Loki wiring (R19, R20)
  - OpenAPI generation with examples (R5)

## Phase 1 — Walking skeleton
| Component | Slice |
|---|---|
| `staff` | Organization + Employee CRUD with RLS; outbox → Debezium → `employee.created` |
| `auth` | Consume `employee.created` → create the Keycloak user; map claims incl. `org_id` |
| `bff` | GraphQL `employees` query + `createEmployee` mutation, JWT-checked |
| `web` | Keycloak login; list and create employees |

**Done when:** an admin logs in on kind, creates an employee, and that employee can log in. Merging to `main` deploys the same commit to staging automatically.

**What this proves:** gateway + JWT, DB per service, outbox/CDC, Kafka + Apicurio, GraphQL, GitOps auto-deploy. It's a good state for the **interim presentation (R21)**.

## Phase 2 — Core scheduling
- `rules`:
  - rule CRUD + **gRPC** validate (R17); start with `max_hours_per_week`, `min_rest_between_shifts`, `required_skills`, `min_seniority_count`
  - public holidays from the external API (R9)
- `schedule`: drafts, shifts, assignments, live validation (circuit breaker on `rules`, R13), publish.
- `availability`: availability + time off.
- `notification`: in-app + Mailpit on `schedule.published`.
- `web`: week grid + my schedule views.

## Phase 3 — Showcase features
- `autoscheduler`: RabbitMQ jobs and proposals. Timefold runs in the **Azure Function** (R16); KEDA scales the workers.
- `swap`: eligibility, an **event-sourced** state machine with CQRS projections and replay (R12), delayed-message expiry.
- Second demo org + per-tenant namespaces (R10).
- The remaining rule types; timeline + coverage views; saved views; GraphQL subscriptions.

## Phase 4 — Hardening & demo
- NetworkPolicies, the full CI gates (scans, SBOM, signing), rate limiting at the gateway (R23).
- Grafana dashboards, log-pattern alerts (R19), SLOs. A k6 load test → tuning change → before/after numbers (R20).
- Playwright runs the SPEC §15 demo scenario.
- **Report:** one section per implemented requirement (describe + analyze), with updated architecture diagrams.

## Open for the team
- **Course milestones and deadlines:** these set the dates for each phase. The interim presentation date is unknown.
- **Ownership:** who leads which components; e.g. one person per phase-1 pair plus `infra`.
- **Dev machines:** how much RAM each has, to set the local memory budget.
- **TA questions:** see [requirements.md](requirements.md#questions-for-the-ta).
