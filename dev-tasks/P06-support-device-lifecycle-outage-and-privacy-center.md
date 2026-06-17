# Customer Self-Care P06 - Support, Device Lifecycle, Outage, And Privacy Center Development Tasks

Suite: Digital, Partner, And Ecosystem

App: Customer Self-Care

App slug: `customer-self-care`

Implementation repository: `ts-dpe-customer-self-care`

Phase: P06 - Support, Device Lifecycle, Outage, And Privacy Center

Phase file: `P06-support-device-lifecycle-outage-and-privacy-center.md`

Phase rationale: Build the Support And Trouble Ticket, Device SIM eSIM Return And Warranty Self-Service, Outage Maintenance Compensation And Privacy Center capability cluster for Customer Self-Care, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work.

Phase exit gate: Customer Self-Care can execute the Support And Trouble Ticket, Device SIM eSIM Return And Warranty Self-Service, Outage Maintenance Compensation And Privacy Center workflows through UI, API, `customer_self_care` persistence, outbox events, audit evidence, and release tests.

Out of scope for this phase: Runtime bootstrap is in P01; unrelated feature clusters and post-launch operations remain in their own phases.

Source tracker: [development-task-tracker.md](development-task-tracker.md)

Repository strategy: [TelcoSuite Repository Strategy](../../../../repository-strategy.md)

## Phase Coverage

- [Support And Trouble Ticket](../features/support-and-trouble-ticket.md)
- [Device SIM eSIM Return And Warranty Self-Service](../features/device-sim-esim-return-and-warranty-self-service.md)
- [Outage Maintenance Compensation And Privacy Center](../features/outage-maintenance-compensation-and-privacy-center.md)

## Phase Tasks

### DT-05-customer-self-care-P06-T001: Build Support And Trouble Ticket API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P06 - Support, Device Lifecycle, Outage, And Privacy Center |
| Priority | P0 |
| Source evidence | [Support And Trouble Ticket](../features/support-and-trouble-ticket.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../customer-self-care.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Support And Trouble Ticket |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/digitalpartnerecosystem/customerselfcare/SupportAndTroubleTicketController.java`, `customer_self_care.support_and_trouble_ticket`, `contracts/events/SupportAndTroubleTicketStateChangedEvent.json`, and `/api/05-digital-partner-ecosystem/customer-self-care/v1/support-and-trouble-ticket` |
| Dependencies | DT-05-customer-self-care-P01-T013 |
| Outputs | `SupportAndTroubleTicketController`, `SupportAndTroubleTicketService`, `customer_self_care.support_and_trouble_ticket` migration, `SupportAndTroubleTicketStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/05-digital-partner-ecosystem/customer-self-care/v1/support-and-trouble-ticket` using TMF620, TMF621, TMF622, TMF629, TMF632, TMF637, TMF638, TMF644, TMF645, TMF646, TMF648, TMF653, TMF654, TMF656, TMF663, TMF670, TMF672, TMF676, TMF677, TMF678, TMF679, TMF680, TMF681, TMF684, TMF700, TMF720, TMF724, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Support And Trouble Ticket` state in `customer_self_care.support_and_trouble_ticket` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `SupportAndTroubleTicketStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: 1. Guided diagnostic, 2. Raise trouble ticket, 3. Track ticket, 4. Schedule repair appointment.
- Carry source details into code and tests for personas authorized operator and objects support and trouble ticket; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/05-digital-partner-ecosystem/customer-self-care/v1/support-and-trouble-ticket`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `customer_self_care.support_and_trouble_ticket.id`, and appends `SupportAndTroubleTicketStateChangedEvent` to `customer_self_care.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/05-digital-partner-ecosystem/customer-self-care/v1/support-and-trouble-ticket/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Support And Trouble Ticket` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `customer_self_care.support_and_trouble_ticket` is required.

#### Definition Of Done

- `SupportAndTroubleTicketController`, service, repository, DTOs, validation, error model, and migration for `customer_self_care.support_and_trouble_ticket` are committed under `ts-dpe-customer-self-care`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/05-digital-partner-ecosystem/customer-self-care/v1/support-and-trouble-ticket`, `customer_self_care.support_and_trouble_ticket`, and `SupportAndTroubleTicketStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/05-digital-partner-ecosystem/customer-self-care/v1/support-and-trouble-ticket` return `403` and write a denial audit row instead of exposing `Support And Trouble Ticket` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `customer_self_care.support_and_trouble_ticket` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `SupportAndTroubleTicketStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Support And Trouble Ticket` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `customer_self_care.support_and_trouble_ticket` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `SupportAndTroubleTicketService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/05-digital-partner-ecosystem/customer-self-care/v1/support-and-trouble-ticket` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `customer_self_care.support_and_trouble_ticket` columns and indexes; event replay tests validate `contracts/events/SupportAndTroubleTicketStateChangedEvent.json` and `customer_self_care.event_outbox` ordering.

### DT-05-customer-self-care-P06-T002: Build Support And Trouble Ticket workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P06 - Support, Device Lifecycle, Outage, And Privacy Center |
| Priority | P1 |
| Source evidence | [Support And Trouble Ticket](../features/support-and-trouble-ticket.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../customer-self-care.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Support And Trouble Ticket |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/support-and-trouble-ticket/`, `tests/e2e/support-and-trouble-ticket.spec.ts`, Grafana panel `support-and-trouble-ticket`, and `docs/operations-runbook.md#support-and-trouble-ticket` |
| Dependencies | DT-05-customer-self-care-P06-T001 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/support-and-trouble-ticket/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas authorized operator.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows 1. Guided diagnostic, 2. Raise trouble ticket, 3. Track ticket, 4. Schedule repair appointment, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/customer-self-care/support-and-trouble-ticket`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Support And Trouble Ticket` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `support-and-trouble-ticket` refreshes, then it shows the metric and links to `docs/operations-runbook.md#support-and-trouble-ticket`.

#### Definition Of Done

- `frontend/src/app/pages/support-and-trouble-ticket/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/support-and-trouble-ticket.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Support And Trouble Ticket` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Support And Trouble Ticket` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/support-and-trouble-ticket.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-05-customer-self-care-P06-T003: Build Device SIM eSIM Return And Warranty Self-Service API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P06 - Support, Device Lifecycle, Outage, And Privacy Center |
| Priority | P0 |
| Source evidence | [Device SIM eSIM Return And Warranty Self-Service](../features/device-sim-esim-return-and-warranty-self-service.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../customer-self-care.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Device SIM eSIM Return And Warranty Self-Service |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/digitalpartnerecosystem/customerselfcare/DeviceSimEsimReturnAndWarrantySelfServiceController.java`, `customer_self_care.device_sim_esim_return_and_warranty_self_service`, `contracts/events/DeviceSimEsimReturnAndWarrantySelfServiceStateChangedEvent.json`, and `/api/05-digital-partner-ecosystem/customer-self-care/v1/device-sim-esim-return-and-warranty-self-service` |
| Dependencies | DT-05-customer-self-care-P06-T001 |
| Outputs | `DeviceSimEsimReturnAndWarrantySelfServiceController`, `DeviceSimEsimReturnAndWarrantySelfServiceService`, `customer_self_care.device_sim_esim_return_and_warranty_self_service` migration, `DeviceSimEsimReturnAndWarrantySelfServiceStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/05-digital-partner-ecosystem/customer-self-care/v1/device-sim-esim-return-and-warranty-self-service` using TMF620, TMF621, TMF622, TMF629, TMF632, TMF637, TMF638, TMF639, TMF640, TMF644, TMF645, TMF646, TMF648, TMF653, TMF654, TMF656, TMF663, TMF670, TMF672, TMF676, TMF677, TMF678, TMF679, TMF680, TMF681, TMF684, TMF700, TMF720, TMF724, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Device SIM eSIM Return And Warranty Self-Service` state in `customer_self_care.device_sim_esim_return_and_warranty_self_service` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `DeviceSimEsimReturnAndWarrantySelfServiceStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: 1. Sim/esim swap, 2. Lost or stolen device lock, 3. Device unlock, 4. Warranty replacement.
- Carry source details into code and tests for personas authorized operator and objects device sim esim return and warranty self service; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/05-digital-partner-ecosystem/customer-self-care/v1/device-sim-esim-return-and-warranty-self-service`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `customer_self_care.device_sim_esim_return_and_warranty_self_service.id`, and appends `DeviceSimEsimReturnAndWarrantySelfServiceStateChangedEvent` to `customer_self_care.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/05-digital-partner-ecosystem/customer-self-care/v1/device-sim-esim-return-and-warranty-self-service/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Device SIM eSIM Return And Warranty Self-Service` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `customer_self_care.device_sim_esim_return_and_warranty_self_service` is required.

#### Definition Of Done

- `DeviceSimEsimReturnAndWarrantySelfServiceController`, service, repository, DTOs, validation, error model, and migration for `customer_self_care.device_sim_esim_return_and_warranty_self_service` are committed under `ts-dpe-customer-self-care`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/05-digital-partner-ecosystem/customer-self-care/v1/device-sim-esim-return-and-warranty-self-service`, `customer_self_care.device_sim_esim_return_and_warranty_self_service`, and `DeviceSimEsimReturnAndWarrantySelfServiceStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/05-digital-partner-ecosystem/customer-self-care/v1/device-sim-esim-return-and-warranty-self-service` return `403` and write a denial audit row instead of exposing `Device SIM eSIM Return And Warranty Self-Service` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `customer_self_care.device_sim_esim_return_and_warranty_self_service` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `DeviceSimEsimReturnAndWarrantySelfServiceStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Device SIM eSIM Return And Warranty Self-Service` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `customer_self_care.device_sim_esim_return_and_warranty_self_service` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `DeviceSimEsimReturnAndWarrantySelfServiceService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/05-digital-partner-ecosystem/customer-self-care/v1/device-sim-esim-return-and-warranty-self-service` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `customer_self_care.device_sim_esim_return_and_warranty_self_service` columns and indexes; event replay tests validate `contracts/events/DeviceSimEsimReturnAndWarrantySelfServiceStateChangedEvent.json` and `customer_self_care.event_outbox` ordering.

### DT-05-customer-self-care-P06-T004: Build Device SIM eSIM Return And Warranty Self-Service workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P06 - Support, Device Lifecycle, Outage, And Privacy Center |
| Priority | P1 |
| Source evidence | [Device SIM eSIM Return And Warranty Self-Service](../features/device-sim-esim-return-and-warranty-self-service.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../customer-self-care.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Device SIM eSIM Return And Warranty Self-Service |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/device-sim-esim-return-and-warranty-self-service/`, `tests/e2e/device-sim-esim-return-and-warranty-self-service.spec.ts`, Grafana panel `device-sim-esim-return-and-warranty-self-service`, and `docs/operations-runbook.md#device-sim-esim-return-and-warranty-self-service` |
| Dependencies | DT-05-customer-self-care-P06-T003 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/device-sim-esim-return-and-warranty-self-service/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas authorized operator.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows 1. Sim/esim swap, 2. Lost or stolen device lock, 3. Device unlock, 4. Warranty replacement, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/customer-self-care/device-sim-esim-return-and-warranty-self-service`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Device SIM eSIM Return And Warranty Self-Service` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `device-sim-esim-return-and-warranty-self-service` refreshes, then it shows the metric and links to `docs/operations-runbook.md#device-sim-esim-return-and-warranty-self-service`.

#### Definition Of Done

- `frontend/src/app/pages/device-sim-esim-return-and-warranty-self-service/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/device-sim-esim-return-and-warranty-self-service.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Device SIM eSIM Return And Warranty Self-Service` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Device SIM eSIM Return And Warranty Self-Service` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/device-sim-esim-return-and-warranty-self-service.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-05-customer-self-care-P06-T005: Build Outage Maintenance Compensation And Privacy Center API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P06 - Support, Device Lifecycle, Outage, And Privacy Center |
| Priority | P0 |
| Source evidence | [Outage Maintenance Compensation And Privacy Center](../features/outage-maintenance-compensation-and-privacy-center.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../customer-self-care.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Outage Maintenance Compensation And Privacy Center |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/digitalpartnerecosystem/customerselfcare/OutageMaintenanceCompensationAndPrivacyCenterController.java`, `customer_self_care.outage_maintenance_compensation_and_privacy_center`, `contracts/events/OutageMaintenanceCompensationAndPrivacyCenterStateChangedEvent.json`, and `/api/05-digital-partner-ecosystem/customer-self-care/v1/outage-maintenance-compensation-and-privacy-center` |
| Dependencies | DT-05-customer-self-care-P06-T003 |
| Outputs | `OutageMaintenanceCompensationAndPrivacyCenterController`, `OutageMaintenanceCompensationAndPrivacyCenterService`, `customer_self_care.outage_maintenance_compensation_and_privacy_center` migration, `OutageMaintenanceCompensationAndPrivacyCenterStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/05-digital-partner-ecosystem/customer-self-care/v1/outage-maintenance-compensation-and-privacy-center` using TMF620, TMF621, TMF622, TMF629, TMF632, TMF637, TMF638, TMF644, TMF645, TMF646, TMF648, TMF653, TMF654, TMF655, TMF656, TMF657, TMF663, TMF670, TMF672, TMF676, TMF677, TMF678, TMF679, TMF680, TMF681, TMF684, TMF700, TMF720, TMF724, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Outage Maintenance Compensation And Privacy Center` state in `customer_self_care.outage_maintenance_compensation_and_privacy_center` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `OutageMaintenanceCompensationAndPrivacyCenterStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: 1. View outage and restoration eta, 2. Subscribe to maintenance updates, 3. Claim compensation, 4. Track privacy request.
- Carry source details into code and tests for personas authorized operator and objects outage maintenance compensation and privacy center; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/05-digital-partner-ecosystem/customer-self-care/v1/outage-maintenance-compensation-and-privacy-center`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `customer_self_care.outage_maintenance_compensation_and_privacy_center.id`, and appends `OutageMaintenanceCompensationAndPrivacyCenterStateChangedEvent` to `customer_self_care.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/05-digital-partner-ecosystem/customer-self-care/v1/outage-maintenance-compensation-and-privacy-center/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Outage Maintenance Compensation And Privacy Center` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `customer_self_care.outage_maintenance_compensation_and_privacy_center` is required.

#### Definition Of Done

- `OutageMaintenanceCompensationAndPrivacyCenterController`, service, repository, DTOs, validation, error model, and migration for `customer_self_care.outage_maintenance_compensation_and_privacy_center` are committed under `ts-dpe-customer-self-care`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/05-digital-partner-ecosystem/customer-self-care/v1/outage-maintenance-compensation-and-privacy-center`, `customer_self_care.outage_maintenance_compensation_and_privacy_center`, and `OutageMaintenanceCompensationAndPrivacyCenterStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/05-digital-partner-ecosystem/customer-self-care/v1/outage-maintenance-compensation-and-privacy-center` return `403` and write a denial audit row instead of exposing `Outage Maintenance Compensation And Privacy Center` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `customer_self_care.outage_maintenance_compensation_and_privacy_center` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `OutageMaintenanceCompensationAndPrivacyCenterStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Outage Maintenance Compensation And Privacy Center` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `customer_self_care.outage_maintenance_compensation_and_privacy_center` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `OutageMaintenanceCompensationAndPrivacyCenterService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/05-digital-partner-ecosystem/customer-self-care/v1/outage-maintenance-compensation-and-privacy-center` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `customer_self_care.outage_maintenance_compensation_and_privacy_center` columns and indexes; event replay tests validate `contracts/events/OutageMaintenanceCompensationAndPrivacyCenterStateChangedEvent.json` and `customer_self_care.event_outbox` ordering.

### DT-05-customer-self-care-P06-T006: Build Outage Maintenance Compensation And Privacy Center workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P06 - Support, Device Lifecycle, Outage, And Privacy Center |
| Priority | P1 |
| Source evidence | [Outage Maintenance Compensation And Privacy Center](../features/outage-maintenance-compensation-and-privacy-center.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../customer-self-care.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Outage Maintenance Compensation And Privacy Center |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/outage-maintenance-compensation-and-privacy-center/`, `tests/e2e/outage-maintenance-compensation-and-privacy-center.spec.ts`, Grafana panel `outage-maintenance-compensation-and-privacy-center`, and `docs/operations-runbook.md#outage-maintenance-compensation-and-privacy-center` |
| Dependencies | DT-05-customer-self-care-P06-T005 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/outage-maintenance-compensation-and-privacy-center/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas authorized operator.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows 1. View outage and restoration eta, 2. Subscribe to maintenance updates, 3. Claim compensation, 4. Track privacy request, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/customer-self-care/outage-maintenance-compensation-and-privacy-center`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Outage Maintenance Compensation And Privacy Center` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `outage-maintenance-compensation-and-privacy-center` refreshes, then it shows the metric and links to `docs/operations-runbook.md#outage-maintenance-compensation-and-privacy-center`.

#### Definition Of Done

- `frontend/src/app/pages/outage-maintenance-compensation-and-privacy-center/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/outage-maintenance-compensation-and-privacy-center.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Outage Maintenance Compensation And Privacy Center` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Outage Maintenance Compensation And Privacy Center` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/outage-maintenance-compensation-and-privacy-center.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-05-customer-self-care-P06-T007: Prove Support, Device Lifecycle, Outage, And Privacy Center release gate, replay, and handoff evidence

| Field | Value |
| --- | --- |
| Phase | P06 - Support, Device Lifecycle, Outage, And Privacy Center |
| Priority | P1 |
| Source evidence | [Support And Trouble Ticket](../features/support-and-trouble-ticket.md), [Device SIM eSIM Return And Warranty Self-Service](../features/device-sim-esim-return-and-warranty-self-service.md), [Outage Maintenance Compensation And Privacy Center](../features/outage-maintenance-compensation-and-privacy-center.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../customer-self-care.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Support, Device Lifecycle, Outage, And Privacy Center |
| Build area | Test/Ops/Release/Event |
| Target artifact | `tests/release/support-device-lifecycle-outage-and-privacy-center.spec.ts`, `docs/release-notes/support-device-lifecycle-outage-and-privacy-center.md`, Grafana dashboard `support-device-lifecycle-outage-and-privacy-center`, and replay fixtures |
| Dependencies | DT-05-customer-self-care-P06-T002, DT-05-customer-self-care-P06-T004, DT-05-customer-self-care-P06-T006 |
| Outputs | Release-gate test, replay/reconciliation evidence, accessibility/security/performance reports, dashboard/runbook links, support handoff notes |
| Missing evidence | No |

#### Implementation Notes

- Create a release-gate checklist for `support-device-lifecycle-outage-and-privacy-center` covering Support And Trouble Ticket, Device SIM eSIM Return And Warranty Self-Service, Outage Maintenance Compensation And Privacy Center, with happy path, assisted path, negative path, edge cases, event replay, data reconciliation, security, accessibility, performance, and support evidence.
- Record producer and consumer acknowledgements for phase events, reconcile `customer_self_care.event_outbox`, and link replay fixtures and correlation IDs.
- Update `docs/operations-runbook.md`, `docs/release-notes/support-device-lifecycle-outage-and-privacy-center.md`, and `development-task-tracker.md` with release evidence and unresolved blockers.

#### Acceptance Criteria

1. Given all tasks in `P06-support-device-lifecycle-outage-and-privacy-center.md` are complete, when `tests/release/support-device-lifecycle-outage-and-privacy-center.spec.ts` runs, then it returns exit code `0` and links evidence for UI, API, data, event, security, ops, and test gates.
2. Given a consumer rejects an event from `support-device-lifecycle-outage-and-privacy-center`, when replay is triggered, then the replay fixture preserves `$.correlationId`, `$.eventId`, and consumer acknowledgement state.
3. Given release notes are generated, when support reviews `docs/release-notes/support-device-lifecycle-outage-and-privacy-center.md`, then open blockers, rollback steps, runbook links, and ownership contacts are present.

#### Definition Of Done

- `tests/release/support-device-lifecycle-outage-and-privacy-center.spec.ts`, replay fixtures, dashboard/runbook links, and release notes are committed.
- Accessibility, security, contract, migration, event replay, performance, and operational-readiness evidence is linked from the tracker.
- Open blockers have owner, due date, target increment, and rollback or removal criteria.

#### Negative Scenarios

- Do not mark the phase Done if event replay, reconciliation, accessibility, security, or downstream acknowledgement evidence is missing.
- Do not release `support-device-lifecycle-outage-and-privacy-center` with unresolved cross-app writes, direct schema coupling, or stale source authority assumptions.
- Do not suppress failed release gates; record failures with owner, due date, and target increment.

#### Edge Cases

- Coordinated release gates may require downstream app windows; record scheduling, owner, and fallback route in release notes.
- Historical backfill, replay, bulk update, or migration repair runs must include preview, partial failure report, and rollback evidence.
- High-volume launch periods require dashboard thresholds, alert owners, queue back-pressure, and support escalation paths.

#### Test Expectations

- `tests/release/support-device-lifecycle-outage-and-privacy-center.spec.ts`, `mvn test`, OpenAPI/event replay tests, Flyway checks, Playwright/Cypress E2E, accessibility, security, and k6/performance gates pass.
- `docker compose config`, clean-checkout smoke, `helm lint`, Kubernetes dry-run, dashboard JSON validation, and runbook link checks pass.
- Tracker evidence links command output, PRs, screenshots, replay payloads, dashboards, release notes, and support handoff notes.
