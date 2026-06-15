| Field | Value |
| --- | --- |
| Feature ID | F-customer-self-care-001 |
| App | Customer Self Care |
| App slug | `customer-self-care` |
| Module | Customer Self-Care |
| Source slice | [modules-and-features.md](../modules-and-features.md) |
| Last refined | 2026-06-15 |
| Refiner verdict | Build-ready |

# MACD Self-Service And Order Change Feature Specification


Reviewed: 2026-06-07

Suite: Digital, Partner, And Ecosystem

App: [Customer Self-Care App](../README.md)

Source module detail: [Modules And Features](../modules-and-features.md)

Feature area slug: `macd-self-service-and-order-change`

## Feature Intent

Give a residential customer, enterprise admin, care agent, billing specialist, and fulfillment operator a governed self-care path for move, add, change, upgrade, downgrade, suspend, resume, disconnect, cancel, and revise product orders. Customer Self-Care owns the MACD digital journey, customer-entered draft, eligibility explanation, and recovery telemetry; Sales CPQ, Order Management Hub, Fulfillment, Inventory, Billing, Appointment, and Notification apps own quote/cart, product order, service/resource execution, inventory state, billing impact, appointment, and communication records.

The MACD Self-Service And Order Change feature participates in Suite 05 digital lifecycle coverage for lead-to-order, order-to-activate, trouble-to-resolve, usage-to-cash, and govern-to-comply journeys by turning customer intent into API-backed drafts, source-system handoffs, customer-visible status, and auditable evidence. The feature must never become a shadow master for customer, product, service, resource, bill, payment, usage, appointment, shipment, or trouble-ticket data.

## Personas Covered

- Residential customer: Can change personal contact details, review service status, submit digital actions, and see evidence for orders, bills, tickets, privacy requests, and device journeys that affect their household account.
- Enterprise admin: Can act within delegated account, site, product, user, and spending boundaries while every delegated decision records tenant, role, and approval evidence.
- Care agent: Can recover an abandoned or failed self-care journey with the same correlation ID, customer consent context, and next-best action visible in assisted care.
- Digital product owner: Can tune the self-care journey using conversion, deflection, error, accessibility, latency, and completion-quality telemetry without changing source BSS or OSS records.
- Accessibility/localization owner: Can verify that the self-care object, messages, forms, and evidence work for required languages, assistive technology, vulnerable customer handling, and consent rules.
- Security and privacy officer: Can audit access, consent, masking, data residency, retention, fraud, and legal-hold decisions for the self-care action and its handoffs.

## Persona-Specific Jobs And Outcomes

| Persona | Jobs-to-be-done | Outcome and decision evidence |
| --- | --- | --- |
| Residential customer | Use the MACD draft action during move service, add line or service, upgrade or downgrade with role-aware data, clear next actions, and source-system status. | The residential customer can complete or recover the MACD draft action lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Enterprise admin | Use the MACD draft action during move service, add line or service, upgrade or downgrade with role-aware data, clear next actions, and source-system status. | The enterprise admin can complete or recover the MACD draft action lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Care agent | Use the MACD draft action during move service, add line or service, upgrade or downgrade with role-aware data, clear next actions, and source-system status. | The care agent can complete or recover the MACD draft action lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Digital product owner | Use the MACD draft action during move service, add line or service, upgrade or downgrade with role-aware data, clear next actions, and source-system status. | The digital product owner can complete or recover the MACD draft action lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Accessibility/localization owner | Use the MACD draft action during move service, add line or service, upgrade or downgrade with role-aware data, clear next actions, and source-system status. | The accessibility/localization owner can complete or recover the MACD draft action lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Security and privacy officer | Use the MACD draft action during move service, add line or service, upgrade or downgrade with role-aware data, clear next actions, and source-system status. | The security and privacy officer can complete or recover the MACD draft action lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |

## Core Workflows

| Workflow | Trigger | Validation and decision rights | Orchestration, exception, and completion evidence |
| --- | --- | --- | --- |
| 1. Move service | Customer, enterprise admin, care agent, or event trigger starts the move service workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the move service journey. | The app stores the self-care draft for move service, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 2. Add line or service | Customer, enterprise admin, care agent, or event trigger starts the add line or service workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the add line or service journey. | The app stores the self-care draft for add line or service, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 3. Upgrade or downgrade | Customer, enterprise admin, care agent, or event trigger starts the upgrade or downgrade workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the upgrade or downgrade journey. | The app stores the self-care draft for upgrade or downgrade, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 4. Suspend or resume | Customer, enterprise admin, care agent, or event trigger starts the suspend or resume workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the suspend or resume journey. | The app stores the self-care draft for suspend or resume, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 5. Disconnect or cancel order | Customer, enterprise admin, care agent, or event trigger starts the disconnect or cancel order workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the disconnect or cancel order journey. | The app stores the self-care draft for disconnect or cancel order, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |

## Detailed Feature Backlog

| Feature ID | Feature | Priority guidance | Backlog outcome |
| --- | --- | --- | --- |
| F-macd-self-service-and-order-change-01 | Move service self-care | Critical: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | validate new address, serviceability, appointment, equipment, product compatibility, billing account impact, and no-service-gap customer preference. |
| F-macd-self-service-and-order-change-02 | Add, upgrade, and downgrade self-care | Critical: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | run product qualification, contract, device, credit/fraud, usage, billing, and order checks before quote/cart submission. |
| F-macd-self-service-and-order-change-03 | Suspend, resume, and disconnect self-care | Critical: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | capture reason, effective date, vulnerable customer checks, billing impact, identifier/resource release, and winback or retention policy. |
| F-macd-self-service-and-order-change-04 | In-flight order revise or cancel | High: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | support customer amendment, cancellation, cooling-off, appointment reschedule, shipment return, and rollback evidence. |
| F-macd-self-service-and-order-change-05 | MACD exception recovery | High: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | route fallout, open trouble tickets, active outages, unpaid balances, and inventory conflicts to the owning app with customer-visible status. |

## Acceptance Criteria

1. **AC-macd-self-service-and-order-change-01:** Given a customer requests a broadband move, when the move journey starts, then the app validates address, serviceability, current contract, equipment, appointment availability, open orders, open trouble, and billing impact before quote/cart creation.
2. **AC-macd-self-service-and-order-change-02:** Given an enterprise admin downgrades a site service, when the admin submits the request, then the app verifies delegated rights, site SLA, contract terms, product compatibility, approval threshold, and order amendment rules before submitting to the order owner.
3. **AC-macd-self-service-and-order-change-03:** Given a customer suspends mobile service for lost device, when the suspend request is confirmed, then the app checks fraud/lost-stolen policy, SIM/eSIM state, billing treatment, and notification preference before sending the action to owning apps.
4. **AC-macd-self-service-and-order-change-04:** Given a customer cancels an in-flight device order within cooling-off, when the cancellation is submitted, then the app links product order, shipment, payment, return, refund, and inventory recovery handoffs with one correlation ID.
5. **AC-macd-self-service-and-order-change-05:** Given a MACD request conflicts with an active outage, when the customer tries to disconnect, then the app shows outage context, allowed compensation or support path, and any policy restriction on churn or penalty handling.
6. **AC-macd-self-service-and-order-change-06:** Given fulfillment accepts the MACD product order, when the self-care journey completes submission, then the app shows order ID, expected milestones, billing effective date, appointment or shipment dependencies, and recovery path for fallout.

## Negative Scenarios

Negative scenarios for this feature include permission denial, missing source data, stale dependency state, policy failure, duplicate or replayed request, downstream timeout, reconciliation mismatch, and any feature-specific negative scenario additions listed in the suite gap-review closure addendum.

## Edge Cases

| Scenario | Expected behavior |
| --- | --- |
| Open order already changes same product | The app blocks duplicate MACD submission, shows amend or cancel options for the existing order, and preserves the new draft for later recovery. |
| Disconnect would violate vulnerable customer policy | The app routes to assisted care or compliance review and prevents immediate technical disconnection until the required decision is recorded. |
| Resource release fails after cancellation | The app shows cancellation pending technical cleanup, keeps customer communication open, and links fulfillment/inventory rollback evidence. |
| Unauthorized account or tenant access | The self-care API rejects the action, masks customer, bill, service, and ticket data, and records the denied access decision with tenant, role, purpose, and correlation ID. |
| Stale projection from a source app | The self-care view shows the source timestamp and confidence state, refreshes through the owning API, and blocks irreversible customer actions until the source app confirms current data. |
| Downstream owning app unavailable | The self-care journey preserves the customer draft only when asynchronous submission is allowed, queues retry with idempotency key, and shows the customer or care agent a recoverable status. |
| Out-of-order event or duplicate callback | The self-care event handler uses source sequence, lifecycle state, and idempotency key so an older order, ticket, payment, or inventory event cannot overwrite a newer projection. |

## API, Event, And Data Requirements

Related APIs and API areas: [TMF679](../../../../../references/tmforum-open-apis/openapi-specs/TMF679_ProductOfferingQualification), [TMF645](../../../../../references/tmforum-open-apis/openapi-specs/TMF645_ServiceQualification), [TMF648](../../../../../references/tmforum-open-apis/openapi-specs/TMF648_QuoteManagement), [TMF663](../../../../../references/tmforum-open-apis/openapi-specs/TMF663_ShoppingCart), [TMF622](../../../../../references/tmforum-open-apis/openapi-specs/TMF622_ProductOrder), [TMF646](../../../../../references/tmforum-open-apis/openapi-specs/TMF646_AppointmentManagement), [TMF681](../../../../../references/tmforum-open-apis/openapi-specs/TMF681_Communication)

TMF and extension fit:

- Non-TMF extension APIs are required for self-care MACD draft orchestration, customer-facing eligibility explanations, cooling-off context, and guided rollback messaging because TMF order APIs do not model digital journey state.
- The MACD Self-Service And Order Change feature must use TMF-aligned APIs as source-domain contracts and must store only self-care drafts, customer-facing projection metadata, notification choices, journey telemetry, and evidence references owned by Customer Self-Care.
- The MACD Self-Service And Order Change feature must publish self-care events for draft created, validation failed, submitted to source app, source state changed, customer notified, exception raised, exception resolved, and journey completed with idempotency key and correlation ID.
- The MACD Self-Service And Order Change feature must expose query APIs for customer-visible status, timeline, saved draft, allowed next action, accessibility/localization content, and audit retrieval without exposing private source app databases.

## Integrations And Handoffs

- Sales CPQ and Order Management Hub for qualification, quote, cart, product order amendment, cancellation, and MACD decomposition.
- Fulfillment, Inventory, Appointment, Billing, Payments, Assurance, and Notification apps for service/resource impact, identifier release, billing proration, field visit, open trouble, and customer communication.
- BSS customer and party management for customer, party, account, delegated access, consent, interaction, and care-case source records.
- BSS sales, cart, product order, billing, payment, prepay, and usage apps for commercial transactions and customer-facing financial state.
- OSS inventory, fulfillment, appointment, shipment, assurance, service test, incident, and service problem apps for service, device, activation, field, and trouble state.
- IAM, fraud, consent, notification/preference, eventing/API gateway, data platform, and audit services for access, policy, communications, telemetry, and evidence.

## Non-Functional Requirements

- MACD self-service must support long-running sagas with resumable drafts, idempotent order submission, explicit rollback or compensation state, and customer-visible status for each BSS/OSS handoff.
- The MACD Self-Service And Order Change API and UI path must support idempotent submit, retry, resume, and cancel behavior for long-running customer actions, with back-pressure and customer-safe messaging during downstream outages.
- The MACD Self-Service And Order Change journey must meet accessibility, localization, and mobile performance expectations for residential customers and large enterprise admins, including keyboard navigation, screen-reader labels, locale-aware dates/currency, and clear error recovery.
- The MACD Self-Service And Order Change telemetry model must retain channel, tenant, product family, source app, API latency, exception reason, and completion quality so digital product owners can tune the journey without reading source app databases.

## Compliance Security Privacy Controls

- The MACD Self-Service And Order Change feature must enforce OAuth scopes, delegated enterprise roles, consent purpose, tenant isolation, data masking, retention, legal hold, and regional data residency before displaying or submitting any MACD draft action.
- The MACD Self-Service And Order Change feature must treat payment tokens, identity secrets, fraud signals, vulnerable customer flags, device identifiers, and customer documents as restricted data with purpose-limited display and audit evidence.
- The MACD Self-Service And Order Change feature must record actor, role, source channel, policy decision, reason, old and new values where applicable, source API response, and notification evidence for regulated customer actions.

## Observability And Operations

- Track MACD eligibility failure reasons for the MACD Self-Service And Order Change journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track move order conversion for the MACD Self-Service And Order Change journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track disconnect save or winback outcome for the MACD Self-Service And Order Change journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track cancel and rollback aging for the MACD Self-Service And Order Change journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track MACD fallout by owning app for the MACD Self-Service And Order Change journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Alert the Customer Self-Care owner when MACD Self-Service And Order Change submissions fail, source projections go stale, event publishing lags, notification delivery fails, or exception queues breach SLA/OLA.
- Provide dashboards for MACD Self-Service And Order Change draft volume, completion rate, source-app latency, abandonment, assisted recovery, policy overrides, accessibility defects, and customer-impact severity.

## Test Approach

| Test layer | Required coverage |
| --- | --- |
| Journey tests | Cover happy path, assisted recovery, abandoned draft, source-app timeout, duplicate submit, cancellation, rollback or compensation, and customer notification for MACD Self-Service And Order Change. |
| API and event contract tests | Validate TMF-aligned request/response payloads, extension API contracts, idempotency, correlation ID, version compatibility, event ordering, and DLQ replay for MACD Self-Service And Order Change. |
| Security and privacy tests | Validate OAuth scopes, delegated roles, masking, consent, legal hold, retention, tenant isolation, fraud step-up, and audit evidence for MACD Self-Service And Order Change. |
| NFR and operations tests | Validate scale, latency, queue back-pressure, mobile/browser resilience, accessibility, localization, dashboard accuracy, and alert thresholds for MACD Self-Service And Order Change. |

## Out Of Scope And Dependencies

- The MACD Self-Service And Order Change feature does not write directly to BSS, OSS, IAM, payment, fraud, inventory, assurance, fulfillment, shipping, billing, usage, or customer master databases.
- The MACD Self-Service And Order Change feature depends on source apps to provide documented APIs, events, lifecycle states, policy decisions, and correction paths for the source records it projects.
- The MACD Self-Service And Order Change feature may store customer-entered drafts, projection metadata, evidence links, notification choices, and journey telemetry in the Customer Self-Care logical database only.

## Feature Detail Review Implementation Alignment (2026-06-14)

Source: [App Feature Detail Review Alignment](README.md#feature-detail-review-alignment-2026-06-14) and [Suite Feature Detail Review](../../feature-detail-review.md).

Apply this app review scope to this feature: cross-feature journey resume, customer trust center, assisted digital handoff, source freshness, accessibility, privacy, and payment/support recovery.

Implementation updates required for this feature:

- Re-check the core workflows and add or adjust happy paths, approval paths, exception queues, rollback or compensation behavior, and handoffs so the review scope is directly represented in build stories.
- Add or refine UI workbench expectations, including operator queues, evidence panels, policy decision traces, preview/simulation views, and status dashboards where this feature owns the behavior.
- Add or refine command APIs, query APIs, events, app-owned data fields, DDL gap notes, and integration handoffs needed to support the review scope without crossing app data ownership boundaries.
- Add acceptance criteria for source authority, tenant and residency controls, lifecycle state, approval evidence, idempotency, correlation IDs, SLA/OLA timers, and downstream acknowledgement where applicable.
- Add negative scenarios for stale data, duplicate events, policy denial, missing evidence, downstream outage, unauthorized access, bulk/replay risk, and manual override misuse.
- Extend tests to include happy path, negative path, edge case, API contract, event replay, data reconciliation, security, accessibility, observability, runbook, and release-gate evidence for the review scope.

## Build-Ready Refinement (2026-06-14)

This refinement converts the feature review material for MACD Self-Service And Order Change into delivery slices that can become epics, stories, API contracts, migrations, and test cases. Treat Customer Self-Care App as the owning application for this feature within Suite Digital, Partner, And Ecosystem and schema `customer_self_care`.

| Workstream | Build-ready delivery guidance |
| --- | --- |
| UX and workflow | Build the MACD Self-Service And Order Change workbench for Residential customer, Enterprise admin, Care agent, Digital product owner, Accessibility/localization owner, Security and privacy officer. Include search or intake, guided validation, detail view, lifecycle timeline, decision panel, evidence drawer, exception queue, bulk or replay controls where relevant, saved filters, SLA/OLA aging, empty/error states, and role-aware masking. The UI must expose create, validate, approve, correct, close, and audit macd self-service and order change state and block closure when required evidence, approval, reconciliation, or downstream acknowledgement is missing. |
| API and events | Implement command and query APIs around macd-self-service-and-order-change using TMF679, TMF645, TMF648, TMF663, TMF622, TMF646, TMF681. Command APIs for MACD Self-Service And Order Change should cover create/initiate, validate, update, approve/reject, hold/release, retry, correct, cancel or compensate, and close where those states apply. The MACD Self-Service And Order Change feature must expose query APIs for customer-visible status, timeline, saved draft, allowed next action, accessibility/localization content, and audit retrieval without exposing... The MACD Self-Service And Order Change feature must publish self-care events for draft created, validation failed, submitted to source app, source state changed, customer notified, exception raised, exception resolved... Non-TMF extension APIs are required for self-care MACD draft orchestration, customer-facing eligibility explanations, cooling-off context, and guided rollback messaging because TMF order APIs do not model digital... Every command, query, and event must carry tenant/brand/market where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, lifecycle state, and version metadata. |
| Data and controls | Persist macd self-service and order change record inside `customer_self_care` with typed lifecycle, owner, status reason, timestamps, policy decision, source freshness, confidence, old/new value, evidence, and reconciliation fields. Customer Self-Care App owns the app-local lifecycle and evidence records for MACD Self-Service And Order Change; consumers must use APIs, events, projections, workflow tasks, or certified data products. Keep TMF payloads, extension characteristics, imported evidence, and low-stability metadata in JSONB while promoting operationally searched lifecycle fields to typed columns. |
| Integration and handoff | Exchange not yet specified with Sales CPQ and Order Management Hub for qualification, quote, cart, product order amendment, cancellation, and MACD decomposition., Fulfillment, Inventory, Appointment, Billing, Payments, Assurance, and Notification apps for... only through APIs, events, workflow tasks, governed projections, adapters, evidence packages, or certified data products. Show source owner, freshness, confidence, dependency state, retry status, blocked consumer, and completion evidence so the app does not create shadow mastership or direct cross-schema coupling. |
| Security, privacy, and compliance | Enforce RBAC/ABAC, tenant and residency boundaries, least privilege, separation of duties, masking, purpose limitation, retention, legal hold, export control, manual override expiry, immutable audit, and evidence chain of custody for MACD Self-Service And Order Change. Sensitive customer, revenue, partner, security, network, credential, or regulatory evidence must be masked unless the persona has explicit operational purpose. |
| Tests and operations | Create unit, API contract, event replay/idempotency, workflow, integration, migration, data reconciliation, security/privacy, accessibility/localization, performance, dashboard, alert, and runbook tests for MACD Self-Service And Order Change. Cover happy path, assisted path, automated path, exception path, bulk/project path, stale or duplicate input, downstream outage, policy denial, manual override, and reconciliation mismatch. Use the existing review scope - cross-feature journey resume, customer trust center, assisted digital handoff, source freshness, accessibility, privacy, and payment/support recovery. - as mandatory backlog and test evidence. |

Implementation notes:

- Treat Customer Self-Care App as the lifecycle owner for macd self-service and order change record; referenced data such as not yet specified must remain references, snapshots, projections, evidence packages, or consumer acknowledgements unless the source file explicitly gives this app mastership.
- Make TMF alignment visible in every story: use named TMF resources where they fit, document non-TMF extension APIs with OpenAPI, and keep extension payloads compatible with TMF-style identifiers, lifecycle state, related entities, pagination, errors, and event envelopes.
- Build UI and API behavior around decision evidence, not only CRUD: surface the permitted next actions, policy decision, state reason, owner, SLA/OLA timer, blocked dependency, retry or compensation path, and closure proof.
- Add development tasks for route/page/component work, command/query handlers, DTO validation, entity/repository/migration changes, outbox/event contracts, projection refresh, privacy/security checks, and operational dashboards.
- Definition-of-done evidence must show downstream consumers can use published state through APIs, events, projections, workflow tasks, or certified data products without direct database reads or manual spreadsheet reconciliation.

## Definition Of Done

1. Product owner confirms the MACD Self-Service And Order Change feature supports the named customer, enterprise admin, care agent, digital product owner, accessibility/localization owner, and security/privacy officer jobs.
2. Architecture owner confirms the MACD Self-Service And Order Change feature uses TMF-aligned source APIs, documented extension APIs, private self-care storage, events, idempotency, and ODA component boundaries.
3. QA owner confirms acceptance criteria, negative scenarios, telecom edge cases, contract tests, accessibility/localization tests, and resilience tests are automated or explicitly evidenced.
4. Operations owner confirms dashboards, alerts, runbooks, retry/DLQ handling, exception queues, and ownership handoffs are live for MACD Self-Service And Order Change.
5. Data steward confirms source-app mastership, projection lineage, retention, consent, legal hold, and data residency controls for MACD Self-Service And Order Change.
6. Compliance and security owners confirm audit evidence, masking, OAuth scopes, delegated access, fraud/privacy controls, and regulated customer communications for MACD Self-Service And Order Change.


## Build-Ready Refinement (2026-06-15)

Header added at the top of this file. The 8 build-ready sections below synthesise content from the existing 19-section narrative and are the contract `tmf-dev-task-planner` reads. Source citations are inline.

## Persona & decision

- Not applicable — feature has no separate persona (single shared workflow).

## Lifecycle ownership

- This app owns the lifecycle state of the planning record listed in the source `## Telecom Objects And Decision Rights`. The state machine is recorded in the suite's `## Core Workflows` (Trigger, Validation, Orchestration, Exception, Completion). The app references — never masters — customer, product, order, billing, usage, sales, serviceability, inventory, resource, build, and ERP data.
- Source: [features/<this>.md §Telecom Objects And Decision Rights | anchor: lifecycle-owner] | [features/<this>.md §Core Workflows | anchor: lifecycle-states]

## TMF fit

- TMF API baseline for this app: TMF629, TMF632, TMF720, TMF644, TMF672, TMF637, TMF638, TMF620, TMF679, TMF645, TMF680, TMF648, TMF663, TMF622, TMF646, TMF700, TMF684, TMF681, TMF678, TMF676, TMF670, TMF654, TMF677, TMF621, TMF653, TMF656, TMF724.
- Conforms to TMF-style id/href/relatedParty/event envelope; extension APIs declared explicitly when TMF does not cover the planning lifecycle.
- Source: [planning/suite-details/tmf-api-ddl-reviews/customer-self-care.md | anchor: tmf-fit]

## Data fit

- Owns schema `customer_self_care`; the V001 migration lists the owned tables: `digital_session`, `selfcare_experience_state`, `customer_draft_action`, `submitted_action_reference`, `interaction_telemetry`, `portal_projection_cache`, `event_outbox`.
- Source: [database/postgres/suites/ts_digital_partner_ecosystem/V001__create_app_schemas_and_starter_tables.sql §schema | anchor: schema-list]

## Path coverage

- Happy path: Not applicable — no evidence of this path in `## Edge Cases` or `## Missing Use Cases And Scenarios`.
- Assisted path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Automated path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Exception path: Not applicable — no evidence of this path in `## Edge Cases` or `## Missing Use Cases And Scenarios`.
- Bulk path: Not applicable — feature operates per-planning-record rather than at bulk scale; bulk import is owned by other planning features.
- Historical path: Not applicable — feature creates forward-looking planning records; historical correction is owned by `forecast-actualization-and-benefits-realization`.
- Multi-tenant path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Regulatory path: Not applicable — feature consumes private planning evidence with no regulator-facing artefact at this stage; the suite retains `## Compliance, Security, And Privacy` for tenant-level controls.
- Source: [features/<this>.md §Edge Cases | anchor: paths] | [features/<this>.md §Missing Use Cases And Scenarios | anchor: paths]

## UI implications

- Pages / workbenches (per the app's `Required app screens / workbenches` block in `dev-tasks/development-task-tracker.md`):
  - (No workbench list captured in the app tracker; reuse the app's primary workbench route under `/strategy-investment-capacity/<app>/`.)
- States (inline): empty, loading, error, no-permission, stale, masked, legal-hold.
- Accessibility, keyboard, density, and light/dark theme follow the suite `telcosuite-ui-design-system` plus `ts-shared-ui-design-system`.
- Source: [development-task-tracker.md §Required app screens/workbenches | anchor: screens] | [telcosuite-ui-design-system.md | anchor: ux-baseline]

## Acceptance & tests

- AC1 (AC-macd-self-service-and-order-change-01): Given a customer requests a broadband move, when the move journey starts, then the app validates address, serviceability, current contract, equipment, appointment availability, open orders, open trouble, and billing impact before quote/cart creation.
- AC2 (AC-macd-self-service-and-order-change-02): Given an enterprise admin downgrades a site service, when the admin submits the request, then the app verifies delegated rights, site SLA, contract terms, product compatibility, approval threshold, and order amendment rules before submitting to the order owner.
- AC3 (AC-macd-self-service-and-order-change-03): Given a customer suspends mobile service for lost device, when the suspend request is confirmed, then the app checks fraud/lost-stolen policy, SIM/eSIM state, billing treatment, and notification preference before sending the action to owning apps.
- AC4 (AC-macd-self-service-and-order-change-04): Given a customer cancels an in-flight device order within cooling-off, when the cancellation is submitted, then the app links product order, shipment, payment, return, refund, and inventory recovery handoffs with one correlation ID.
- AC5 (AC-macd-self-service-and-order-change-05): Given a MACD request conflicts with an active outage, when the customer tries to disconnect, then the app shows outage context, allowed compensation or support path, and any policy restriction on churn or penalty handling.
- AC6 (AC-macd-self-service-and-order-change-06): Given fulfillment accepts the MACD product order, when the self-care journey completes submission, then the app shows order ID, expected milestones, billing effective date, appointment or shipment dependencies, and recovery path for fallout.
- Proved by: unit, contract, integration, E2E, accessibility, security, performance, event-replay, and migration tests, with the suite gap-review closure addendum scenarios as mandatory cases when present.
- Source: [features/<this>.md §Acceptance Criteria | anchor: ac-list]

## Dependencies & release gate

- Depends on: dev-tasks tracker `Required app screens/workbenches` block; the suite's P01 foundation tasks; cross-app TMF and event contracts listed under `## API, Event, And Data Requirements`.
- Out of scope:
  - Cross-app reconciliation
  - Detailed engineering design
  - Detailed build execution
- Release gate: MVP requires header table + 8 build-ready sections + ≥ 3 ACs; Beta requires at least one source-cited path-coverage bullet per path keyword; GA requires that the negative scenarios and edge cases above are covered by automated tests in `validate_dev_tasks.py`.
- Source: [development-task-tracker.md | anchor: release-gate]
