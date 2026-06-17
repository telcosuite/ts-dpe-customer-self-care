# Customer Self-Care P03 - Product And Service View Self-Care Development Tasks

Suite: Digital, Partner, And Ecosystem

App: Customer Self-Care

App slug: `customer-self-care`

Implementation repository: `ts-dpe-customer-self-care`

Phase: P03 - Product And Service View Self-Care

Phase file: `P03-product-and-service-view-self-care.md`

Phase rationale: Build the Product And Service View capability cluster for Customer Self-Care, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work.

Phase exit gate: Customer Self-Care can execute the Product And Service View workflows through UI, API, `customer_self_care` persistence, outbox events, audit evidence, and release tests.

Out of scope for this phase: Runtime bootstrap is in P01; unrelated feature clusters and post-launch operations remain in their own phases.

Source tracker: [development-task-tracker.md](development-task-tracker.md)

Repository strategy: [TelcoSuite Repository Strategy](../../../../repository-strategy.md)

## Phase Coverage

- [Product And Service View](../features/product-and-service-view.md)

## Phase Tasks

### DT-05-customer-self-care-P03-T001: Build Product And Service View API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P03 - Product And Service View Self-Care |
| Priority | P0 |
| Source evidence | [Product And Service View](../features/product-and-service-view.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../customer-self-care.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Product And Service View |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/digitalpartnerecosystem/customerselfcare/ProductAndServiceViewController.java`, `customer_self_care.product_and_service_view`, `contracts/events/ProductAndServiceViewStateChangedEvent.json`, and `/api/05-digital-partner-ecosystem/customer-self-care/v1/product-and-service-view` |
| Dependencies | DT-05-customer-self-care-P01-T013 |
| Outputs | `ProductAndServiceViewController`, `ProductAndServiceViewService`, `customer_self_care.product_and_service_view` migration, `ProductAndServiceViewStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/05-digital-partner-ecosystem/customer-self-care/v1/product-and-service-view` using TMF620, TMF621, TMF622, TMF629, TMF632, TMF637, TMF638, TMF644, TMF645, TMF646, TMF648, TMF653, TMF654, TMF656, TMF663, TMF670, TMF672, TMF676, TMF677, TMF678, TMF679, TMF680, TMF681, TMF684, TMF700, TMF720, TMF724, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Product And Service View` state in `customer_self_care.product_and_service_view` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `ProductAndServiceViewStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: 1. View products and services, 2. Inspect service health, 3. Launch upgrade or downgrade, 4. Start suspend or resume.
- Carry source details into code and tests for personas authorized operator and objects product and service view; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/05-digital-partner-ecosystem/customer-self-care/v1/product-and-service-view`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `customer_self_care.product_and_service_view.id`, and appends `ProductAndServiceViewStateChangedEvent` to `customer_self_care.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/05-digital-partner-ecosystem/customer-self-care/v1/product-and-service-view/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Product And Service View` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `customer_self_care.product_and_service_view` is required.

#### Definition Of Done

- `ProductAndServiceViewController`, service, repository, DTOs, validation, error model, and migration for `customer_self_care.product_and_service_view` are committed under `ts-dpe-customer-self-care`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/05-digital-partner-ecosystem/customer-self-care/v1/product-and-service-view`, `customer_self_care.product_and_service_view`, and `ProductAndServiceViewStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/05-digital-partner-ecosystem/customer-self-care/v1/product-and-service-view` return `403` and write a denial audit row instead of exposing `Product And Service View` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `customer_self_care.product_and_service_view` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `ProductAndServiceViewStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Product And Service View` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `customer_self_care.product_and_service_view` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `ProductAndServiceViewService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/05-digital-partner-ecosystem/customer-self-care/v1/product-and-service-view` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `customer_self_care.product_and_service_view` columns and indexes; event replay tests validate `contracts/events/ProductAndServiceViewStateChangedEvent.json` and `customer_self_care.event_outbox` ordering.

### DT-05-customer-self-care-P03-T002: Build Product And Service View workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P03 - Product And Service View Self-Care |
| Priority | P1 |
| Source evidence | [Product And Service View](../features/product-and-service-view.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../customer-self-care.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Product And Service View |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/product-and-service-view/`, `tests/e2e/product-and-service-view.spec.ts`, Grafana panel `product-and-service-view`, and `docs/operations-runbook.md#product-and-service-view` |
| Dependencies | DT-05-customer-self-care-P03-T001 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/product-and-service-view/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas authorized operator.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows 1. View products and services, 2. Inspect service health, 3. Launch upgrade or downgrade, 4. Start suspend or resume, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/customer-self-care/product-and-service-view`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Product And Service View` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `product-and-service-view` refreshes, then it shows the metric and links to `docs/operations-runbook.md#product-and-service-view`.

#### Definition Of Done

- `frontend/src/app/pages/product-and-service-view/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/product-and-service-view.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Product And Service View` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Product And Service View` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/product-and-service-view.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-05-customer-self-care-P03-T003: Prove Product And Service View Self-Care release gate, replay, and handoff evidence

| Field | Value |
| --- | --- |
| Phase | P03 - Product And Service View Self-Care |
| Priority | P1 |
| Source evidence | [Product And Service View](../features/product-and-service-view.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../customer-self-care.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Product And Service View Self-Care |
| Build area | Test/Ops/Release/Event |
| Target artifact | `tests/release/product-and-service-view-self-care.spec.ts`, `docs/release-notes/product-and-service-view-self-care.md`, Grafana dashboard `product-and-service-view-self-care`, and replay fixtures |
| Dependencies | DT-05-customer-self-care-P03-T002 |
| Outputs | Release-gate test, replay/reconciliation evidence, accessibility/security/performance reports, dashboard/runbook links, support handoff notes |
| Missing evidence | No |

#### Implementation Notes

- Create a release-gate checklist for `product-and-service-view-self-care` covering Product And Service View, with happy path, assisted path, negative path, edge cases, event replay, data reconciliation, security, accessibility, performance, and support evidence.
- Record producer and consumer acknowledgements for phase events, reconcile `customer_self_care.event_outbox`, and link replay fixtures and correlation IDs.
- Update `docs/operations-runbook.md`, `docs/release-notes/product-and-service-view-self-care.md`, and `development-task-tracker.md` with release evidence and unresolved blockers.

#### Acceptance Criteria

1. Given all tasks in `P03-product-and-service-view-self-care.md` are complete, when `tests/release/product-and-service-view-self-care.spec.ts` runs, then it returns exit code `0` and links evidence for UI, API, data, event, security, ops, and test gates.
2. Given a consumer rejects an event from `product-and-service-view-self-care`, when replay is triggered, then the replay fixture preserves `$.correlationId`, `$.eventId`, and consumer acknowledgement state.
3. Given release notes are generated, when support reviews `docs/release-notes/product-and-service-view-self-care.md`, then open blockers, rollback steps, runbook links, and ownership contacts are present.

#### Definition Of Done

- `tests/release/product-and-service-view-self-care.spec.ts`, replay fixtures, dashboard/runbook links, and release notes are committed.
- Accessibility, security, contract, migration, event replay, performance, and operational-readiness evidence is linked from the tracker.
- Open blockers have owner, due date, target increment, and rollback or removal criteria.

#### Negative Scenarios

- Do not mark the phase Done if event replay, reconciliation, accessibility, security, or downstream acknowledgement evidence is missing.
- Do not release `product-and-service-view-self-care` with unresolved cross-app writes, direct schema coupling, or stale source authority assumptions.
- Do not suppress failed release gates; record failures with owner, due date, and target increment.

#### Edge Cases

- Coordinated release gates may require downstream app windows; record scheduling, owner, and fallback route in release notes.
- Historical backfill, replay, bulk update, or migration repair runs must include preview, partial failure report, and rollback evidence.
- High-volume launch periods require dashboard thresholds, alert owners, queue back-pressure, and support escalation paths.

#### Test Expectations

- `tests/release/product-and-service-view-self-care.spec.ts`, `mvn test`, OpenAPI/event replay tests, Flyway checks, Playwright/Cypress E2E, accessibility, security, and k6/performance gates pass.
- `docker compose config`, clean-checkout smoke, `helm lint`, Kubernetes dry-run, dashboard JSON validation, and runbook link checks pass.
- Tracker evidence links command output, PRs, screenshots, replay payloads, dashboards, release notes, and support handoff notes.
