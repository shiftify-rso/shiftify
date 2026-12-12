# Course requirements

How Shiftify covers each requirement of *Project instructions and grading criteria* (RSO 2026/27, 18 Oct 2026). The PDF stays local and is not in the repo.

## How we are graded
- **Passing:** every mandatory requirement **(M)**, ≥50% of the points of requirements 1–20, and a GUI + 2 microservices per person (6 for us).
- **Code 20% · report 40% · final presentation 40%.** Code and report are scored per requirement, all or nothing. So every requirement we implement also needs a section in the report that describes and analyzes it.
- **Presentation:** an architecture overview plus a demo. Highlight at least one requirement from each group (configuration, functionality, technology, bonus). The TA may ask about any requirement we implemented.
- **Bonus:** the interim presentation is up to +10%; requirements 22–24 are up to +15% (they total exactly 15).

**Plan:** all of 1–20 (100 pts) plus bonus 21–24.

## Mapping
| # | Requirement | Pts | How we cover it | Spec | Demo proof |
|---|---|---|---|---|---|
| 1 | Repository **(M)** | 2 | GitHub org; README with setup; trunk-based branching (`main` + short-lived branches, PR-only, squash) | README | repos, rulesets |
| 2 | Microservices + K8s **(M)** | 5 | 8 services + BFF + web, one repo each. Helm renders Deployments/Services. `setup.sh`. One standard service layout (clean architecture) from the golden path | §10–11, build plan Phase 0 | `kubectl get deploy,svc,pod` |
| 3 | DB per service **(M)** | 3 | CloudNativePG, one DB + user per service on a shared server; only that service's users can connect. No cross-service access; other data comes via APIs or event-built replicas | §12 | a service's user can't open another service's DB |
| 4 | Documentation **(M)** | 3 | `docs/` here, plus README/SPEC/contracts in every repo | §13 | — |
| 5 | API documentation | 4 | OpenAPI 3.1 per service with example payloads and problem+json errors for every operation; GraphQL schema; `.proto` | §12, each repo's `contracts/` | rendered OpenAPI |
| 6 | CI/CD | 6 | GitHub Actions build + test on every PR; on `main`, the image goes to GHCR and **Argo CD Image Updater** deploys it to prod. Before grading, a freeze PR pins digests | §12 | merge a PR → new pod on AKS |
| 7 | Helm | 5 | A chart per service with `values-dev.yaml` (kind) and `values-prod.yaml` (AKS); Tilt applies dev, Argo CD applies prod | §12 | values diff, rollout history |
| 8 | Cloud **(M)** | 6 | AKS, public through Envoy Gateway with TLS on a public hostname; up during grading | §12 | public URL |
| 9 | External API | 4 | **Public holidays API** (API key in a Sealed Secret), used by `rules`: holiday shifts, plus holidays marked on the grid | §3 | holiday on the grid, `fair_distribution` holiday |
| 10 | Multitenancy | 6 | Pooled. Service: `org_id` from the JWT enforced everywhere. DB: Postgres row-level security. K8s: a namespace per tenant [O-tenant] | §1 | two orgs side by side |
| 11 | Health checks | 5 | Actuator liveness/readiness → K8s liveness/readiness/startup probes | §12 | stop a service's DB → pod goes unready |
| 12 | Event sourcing + CQRS | 6 | `swap`: an event stream per request plus separate read-model projections; a replay rebuilds them | §6 | drop the read models, replay, same result |
| 13 | Isolation + fault tolerance | 6 | Resilience4j (timeout, retry, circuit breaker, bulkhead) on every sync call; async work via Kafka/RabbitMQ; "Failure behaviour" in every service spec | §12 | stop `rules` → editing continues, circuit opens and recovers |
| 14 | Configuration management | 5 | Layered sources (`application.yaml` → env → ConfigMap → Sealed Secrets). ConfigMap changes reload live. Every parameter is listed in the README with purpose and default | §12 | change the log level / a feature flag live |
| 15 | GUI **(M)** | 5 | SvelteKit, multiple pages (§7 views). Talks to the BFF via GraphQL over HTTP. **TA question 1** | §7 | — |
| 16 | Serverless | 6 | **Timefold solver as an Azure Function** (HTTP trigger), called by `autoscheduler` workers; Azure scales it; monitored | §8 | burst of jobs → instance count graph |
| 17 | GraphQL + gRPC | 5 | GraphQL at `bff`; **gRPC for `rules` validate** (`schedule`, `swap`, `autoscheduler` → `rules`) | §11 | — |
| 18 | Event streaming | 6 | Kafka for events, RabbitMQ for tasks | §11 | publish → notification arrives |
| 19 | Centralized logging | 6 | Loki collects every pod's logs; Grafana alert rules on log patterns | §12 [O-observe] | trigger an alert |
| 20 | Metrics | 6 | Prometheus + Grafana (RED + p99). A k6 load test, then a tuning change, with before/after numbers | §12 [O-observe] | dashboard before/after |
| 21 | Interim presentation | +10 | Architecture + walking skeleton | build plan | — |
| 22 | Terraform | +3 | OpenTofu with Terraform-compatible HCL, modules, plan/apply. **TA question 2** | §12 | `tofu plan` / `apply` |
| 23 | API Gateway | +8 | Envoy Gateway: L7 routing (`web`, `bff`, Keycloak, `/api/<service>/v1/…`), TLS termination, JWT authn + role authz, rate limiting | §11–12 | curl several services by URL; 429 on burst |
| 24 | IAM / OAuth2 / OIDC | +4 | Keycloak: OIDC login, OAuth2 bearer tokens to the APIs, roles Admin/Manager/Employee | §10 | log in, role-gated actions |

## Questions for the TA
1. **Req 15:** does the GUI calling our BFF via GraphQL over HTTP count as "communicates via REST APIs"? *Fallback:* `web` calls some service REST APIs directly; they are already exposed at the gateway.
2. **Req 22:** does OpenTofu count as Terraform? *Fallback:* run the same code with the `terraform` CLI.
3. **Req 8:** must the cluster be reachable at all times, or only during grading and presentations? This decides the credit budget.
4. Where is the "separate document" about the final deliverable and the report format, and when is the interim presentation?
