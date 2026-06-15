| Field | Value |
| --- | --- |
| Feature ID | F-customer-self-care-001 |
| App | Customer Self Care |
| App slug | `customer-self-care` |
| Module | Customer Self-Care |
| Source slice | [modules-and-features.md](../modules-and-features.md) |
| Last refined | 2026-06-15 |
| Refiner verdict | Build-ready |

# Product And Service View Feature Specification


Reviewed: 2026-06-07

Suite: Digital, Partner, And Ecosystem

App: [Customer Self-Care App](../README.md)

Source module detail: [Modules And Features](../modules-and-features.md)

Feature area slug: `product-and-service-view`

## Feature Intent

Give a residential customer, enterprise admin, care agent, and digital product owner a reliable self-care projection of installed products, active services, add-ons, devices, contracts, lifecycle states, service health, and allowed self-service actions. Customer Self-Care owns the experience projection, saved filters, action affordances, and telemetry; Inventory And Topology, Product And Offer Studio, Order Management Hub, Billing, and Assurance remain masters for product, service, resource, catalog, order, billing, and health state.

The Product And Service View feature participates in Suite 05 digital lifecycle coverage for lead-to-order, order-to-activate, trouble-to-resolve, usage-to-cash, and govern-to-comply journeys by turning customer intent into API-backed drafts, source-system handoffs, customer-visible status, and auditable evidence. The feature must never become a shadow master for customer, product, service, resource, bill, payment, usage, appointment, shipment, or trouble-ticket data.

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
| Residential customer | Use the installed product projection during view products and services, inspect service health, launch upgrade or downgrade with role-aware data, clear next actions, and source-system status. | The residential customer can complete or recover the installed product projection lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Enterprise admin | Use the installed product projection during view products and services, inspect service health, launch upgrade or downgrade with role-aware data, clear next actions, and source-system status. | The enterprise admin can complete or recover the installed product projection lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Care agent | Use the installed product projection during view products and services, inspect service health, launch upgrade or downgrade with role-aware data, clear next actions, and source-system status. | The care agent can complete or recover the installed product projection lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Digital product owner | Use the installed product projection during view products and services, inspect service health, launch upgrade or downgrade with role-aware data, clear next actions, and source-system status. | The digital product owner can complete or recover the installed product projection lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Accessibility/localization owner | Use the installed product projection during view products and services, inspect service health, launch upgrade or downgrade with role-aware data, clear next actions, and source-system status. | The accessibility/localization owner can complete or recover the installed product projection lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Security and privacy officer | Use the installed product projection during view products and services, inspect service health, launch upgrade or downgrade with role-aware data, clear next actions, and source-system status. | The security and privacy officer can complete or recover the installed product projection lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |

## Core Workflows

| Workflow | Trigger | Validation and decision rights | Orchestration, exception, and completion evidence |
| --- | --- | --- | --- |
| 1. View products and services | Customer, enterprise admin, care agent, or event trigger starts the view products and services workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the view products and services journey. | The app stores the self-care draft for view products and services, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 2. Inspect service health | Customer, enterprise admin, care agent, or event trigger starts the inspect service health workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the inspect service health journey. | The app stores the self-care draft for inspect service health, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 3. Launch upgrade or downgrade | Customer, enterprise admin, care agent, or event trigger starts the launch upgrade or downgrade workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the launch upgrade or downgrade journey. | The app stores the self-care draft for launch upgrade or downgrade, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 4. Start suspend or resume | Customer, enterprise admin, care agent, or event trigger starts the start suspend or resume workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the start suspend or resume journey. | The app stores the self-care draft for start suspend or resume, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 5. Compare contract state | Customer, enterprise admin, care agent, or event trigger starts the compare contract state workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the compare contract state journey. | The app stores the self-care draft for compare contract state, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |

## Detailed Feature Backlog

| Feature ID | Feature | Priority guidance | Backlog outcome |
| --- | --- | --- | --- |
| F-product-and-service-view-01 | Installed product and service projection | Critical: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | show product, service, add-on, device, contract, site, and lifecycle status from mastered source APIs with freshness and confidence indicators. |
| F-product-and-service-view-02 | Self-service action eligibility | Critical: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | calculate upgrade, downgrade, add-on, move, suspend, resume, disconnect, and ticket actions from product, catalog, order, billing, serviceability, and assurance state. |
| F-product-and-service-view-03 | Enterprise hierarchy view | High: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | support account, site, cost-center, product group, and delegated role filters for enterprise admins. |
| F-product-and-service-view-04 | Service health and diagnostics affordance | High: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | display incident, service problem, maintenance, test eligibility, and known issue links without making self-care the assurance master. |
| F-product-and-service-view-05 | Contract and entitlement view | Medium: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | show term, early termination charge, warranty, device finance, SLA, and renewal signals from billing and agreement sources. |

## Acceptance Criteria

1. **AC-product-and-service-view-01:** Given a customer opens the product list during a network incident, when the self-care view loads active products and service health, then the app shows source timestamp, incident link, allowed ticket or compensation action, and suppresses misleading upgrade prompts for impacted services.
2. **AC-product-and-service-view-02:** Given an enterprise admin filters services by site and delegated role, when the admin selects a branch location, then the app shows only products, services, devices, orders, and tickets inside the delegated account and site boundary.
3. **AC-product-and-service-view-03:** Given a customer selects downgrade on a broadband bundle, when the action card is opened, then the app checks catalog, contract, billing, order, serviceability, and active trouble state before launching the correct quote or MACD flow.
4. **AC-product-and-service-view-04:** Given inventory reports an eSIM profile but billing has no active mobile product, when the projection is refreshed, then the app marks the inconsistency, blocks customer-visible swap actions, and creates a data correction handoff to the owning apps.
5. **AC-product-and-service-view-05:** Given a care agent views a customer product timeline, when the customer asks why an action is unavailable, then the app shows eligibility reason, source app, related order/ticket/bill, and next assisted recovery action.
6. **AC-product-and-service-view-06:** Given a digital product owner reviews product-view telemetry, when the owner opens the dashboard, then the app reports search success, action click-through, stale source frequency, downstream latency, and accessibility errors by product family.

## Negative Scenarios

Negative scenarios for this feature include permission denial, missing source data, stale dependency state, policy failure, duplicate or replayed request, downstream timeout, reconciliation mismatch, and any feature-specific negative scenario additions listed in the suite gap-review closure addendum.

## Edge Cases

| Scenario | Expected behavior |
| --- | --- |
| Installed product suspended for collections | The self-care action list hides incompatible upgrade and add-on actions, shows payment or care handoff, and records the billing restriction reason without exposing collections notes. |
| Partial service inventory relationship | The product card displays confidence level and missing service/resource references instead of hiding the uncertainty from the customer or admin. |
| Overlapping orders for same product | The action launcher blocks duplicate MACD or disconnect submissions and links the in-flight product order with allowed amend or cancel options. |
| Unauthorized account or tenant access | The self-care API rejects the action, masks customer, bill, service, and ticket data, and records the denied access decision with tenant, role, purpose, and correlation ID. |
| Stale projection from a source app | The self-care view shows the source timestamp and confidence state, refreshes through the owning API, and blocks irreversible customer actions until the source app confirms current data. |
| Downstream owning app unavailable | The self-care journey preserves the customer draft only when asynchronous submission is allowed, queues retry with idempotency key, and shows the customer or care agent a recoverable status. |
| Out-of-order event or duplicate callback | The self-care event handler uses source sequence, lifecycle state, and idempotency key so an older order, ticket, payment, or inventory event cannot overwrite a newer projection. |

## API, Event, And Data Requirements

Related APIs and API areas: [TMF637](../../../../../references/tmforum-open-apis/openapi-specs/TMF637_ProductInventory), [TMF638](../../../../../references/tmforum-open-apis/openapi-specs/TMF638_ServiceInventory), [TMF620](../../../../../references/tmforum-open-apis/openapi-specs/TMF620_ProductCatalog)

TMF and extension fit:

- Non-TMF extension APIs are required for customer-facing service-health aggregation, eligibility explanation text, and UX action-card layout because TMF637, TMF638, and TMF620 expose source entities rather than self-care presentation state.
- The Product And Service View feature must use TMF-aligned APIs as source-domain contracts and must store only self-care drafts, customer-facing projection metadata, notification choices, journey telemetry, and evidence references owned by Customer Self-Care.
- The Product And Service View feature must publish self-care events for draft created, validation failed, submitted to source app, source state changed, customer notified, exception raised, exception resolved, and journey completed with idempotency key and correlation ID.
- The Product And Service View feature must expose query APIs for customer-visible status, timeline, saved draft, allowed next action, accessibility/localization content, and audit retrieval without exposing private source app databases.

## Integrations And Handoffs

- Inventory And Topology for installed product, service, resource, SIM/eSIM, CPE, and topology references.
- NOC, Service Problem, Service Test, and Performance apps for customer-visible health state, outage links, and diagnostic affordances.
- BSS customer and party management for customer, party, account, delegated access, consent, interaction, and care-case source records.
- BSS sales, cart, product order, billing, payment, prepay, and usage apps for commercial transactions and customer-facing financial state.
- OSS inventory, fulfillment, appointment, shipment, assurance, service test, incident, and service problem apps for service, device, activation, field, and trouble state.
- IAM, fraud, consent, notification/preference, eventing/API gateway, data platform, and audit services for access, policy, communications, telemetry, and evidence.

## Non-Functional Requirements

- Product and service projections must support high-volume account portfolios with pagination, site filtering, and source-state refresh without requiring direct database access; customer-facing P95 card load should remain under 800 ms for common residential accounts.
- The Product And Service View API and UI path must support idempotent submit, retry, resume, and cancel behavior for long-running customer actions, with back-pressure and customer-safe messaging during downstream outages.
- The Product And Service View journey must meet accessibility, localization, and mobile performance expectations for residential customers and large enterprise admins, including keyboard navigation, screen-reader labels, locale-aware dates/currency, and clear error recovery.
- The Product And Service View telemetry model must retain channel, tenant, product family, source app, API latency, exception reason, and completion quality so digital product owners can tune the journey without reading source app databases.

## Compliance Security Privacy Controls

- The Product And Service View feature must enforce OAuth scopes, delegated enterprise roles, consent purpose, tenant isolation, data masking, retention, legal hold, and regional data residency before displaying or submitting any installed product projection.
- The Product And Service View feature must treat payment tokens, identity secrets, fraud signals, vulnerable customer flags, device identifiers, and customer documents as restricted data with purpose-limited display and audit evidence.
- The Product And Service View feature must record actor, role, source channel, policy decision, reason, old and new values where applicable, source API response, and notification evidence for regulated customer actions.

## Observability And Operations

- Track product projection freshness for the Product And Service View journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track eligibility denial causes for the Product And Service View journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track inventory-to-billing mismatch count for the Product And Service View journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track service health card latency for the Product And Service View journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track self-service action conversion for the Product And Service View journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Alert the Customer Self-Care owner when Product And Service View submissions fail, source projections go stale, event publishing lags, notification delivery fails, or exception queues breach SLA/OLA.
- Provide dashboards for Product And Service View draft volume, completion rate, source-app latency, abandonment, assisted recovery, policy overrides, accessibility defects, and customer-impact severity.

## Test Approach

| Test layer | Required coverage |
| --- | --- |
| Journey tests | Cover happy path, assisted recovery, abandoned draft, source-app timeout, duplicate submit, cancellation, rollback or compensation, and customer notification for Product And Service View. |
| API and event contract tests | Validate TMF-aligned request/response payloads, extension API contracts, idempotency, correlation ID, version compatibility, event ordering, and DLQ replay for Product And Service View. |
| Security and privacy tests | Validate OAuth scopes, delegated roles, masking, consent, legal hold, retention, tenant isolation, fraud step-up, and audit evidence for Product And Service View. |
| NFR and operations tests | Validate scale, latency, queue back-pressure, mobile/browser resilience, accessibility, localization, dashboard accuracy, and alert thresholds for Product And Service View. |

## Out Of Scope And Dependencies

- The Product And Service View feature does not write directly to BSS, OSS, IAM, payment, fraud, inventory, assurance, fulfillment, shipping, billing, usage, or customer master databases.
- The Product And Service View feature depends on source apps to provide documented APIs, events, lifecycle states, policy decisions, and correction paths for the source records it projects.
- The Product And Service View feature may store customer-entered drafts, projection metadata, evidence links, notification choices, and journey telemetry in the Customer Self-Care logical database only.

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

This refinement converts the feature review material for Product And Service View into delivery slices that can become epics, stories, API contracts, migrations, and test cases. Treat Customer Self-Care App as the owning application for this feature within Suite Digital, Partner, And Ecosystem and schema `customer_self_care`.

| Workstream | Build-ready delivery guidance |
| --- | --- |
| UX and workflow | Build the Product And Service View workbench for Residential customer, Enterprise admin, Care agent, Digital product owner, Accessibility/localization owner, Security and privacy officer. Include search or intake, guided validation, detail view, lifecycle timeline, decision panel, evidence drawer, exception queue, bulk or replay controls where relevant, saved filters, SLA/OLA aging, empty/error states, and role-aware masking. The UI must expose create, validate, approve, correct, close, and audit product and service view state and block closure when required evidence, approval, reconciliation, or downstream acknowledgement is missing. |
| API and events | Implement command and query APIs around product-and-service-view using TMF637, TMF638, TMF620. Command APIs for Product And Service View should cover create/initiate, validate, update, approve/reject, hold/release, retry, correct, cancel or compensate, and close where those states apply. The Product And Service View feature must expose query APIs for customer-visible status, timeline, saved draft, allowed next action, accessibility/localization content, and audit retrieval without exposing private... The Product And Service View feature must publish self-care events for draft created, validation failed, submitted to source app, source state changed, customer notified, exception raised, exception resolved, and... Non-TMF extension APIs are required for customer-facing service-health aggregation, eligibility explanation text, and UX action-card layout because TMF637, TMF638, and TMF620 expose source entities rather than self-care... Every command, query, and event must carry tenant/brand/market where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, lifecycle state, and version metadata. |
| Data and controls | Persist product and service view record inside `customer_self_care` with typed lifecycle, owner, status reason, timestamps, policy decision, source freshness, confidence, old/new value, evidence, and reconciliation fields. Customer Self-Care App owns the app-local lifecycle and evidence records for Product And Service View; consumers must use APIs, events, projections, workflow tasks, or certified data products. Keep TMF payloads, extension characteristics, imported evidence, and low-stability metadata in JSONB while promoting operationally searched lifecycle fields to typed columns. |
| Integration and handoff | Exchange not yet specified with Inventory And Topology for installed product, service, resource, SIM/eSIM, CPE, and topology references., NOC, Service Problem, Service Test, and Performance apps for customer-visible health state, outage links, and diagnostic... only through APIs, events, workflow tasks, governed projections, adapters, evidence packages, or certified data products. Show source owner, freshness, confidence, dependency state, retry status, blocked consumer, and completion evidence so the app does not create shadow mastership or direct cross-schema coupling. |
| Security, privacy, and compliance | Enforce RBAC/ABAC, tenant and residency boundaries, least privilege, separation of duties, masking, purpose limitation, retention, legal hold, export control, manual override expiry, immutable audit, and evidence chain of custody for Product And Service View. Sensitive customer, revenue, partner, security, network, credential, or regulatory evidence must be masked unless the persona has explicit operational purpose. |
| Tests and operations | Create unit, API contract, event replay/idempotency, workflow, integration, migration, data reconciliation, security/privacy, accessibility/localization, performance, dashboard, alert, and runbook tests for Product And Service View. Cover happy path, assisted path, automated path, exception path, bulk/project path, stale or duplicate input, downstream outage, policy denial, manual override, and reconciliation mismatch. Use the existing review scope - cross-feature journey resume, customer trust center, assisted digital handoff, source freshness, accessibility, privacy, and payment/support recovery. - as mandatory backlog and test evidence. |

Implementation notes:

- Treat Customer Self-Care App as the lifecycle owner for product and service view record; referenced data such as not yet specified must remain references, snapshots, projections, evidence packages, or consumer acknowledgements unless the source file explicitly gives this app mastership.
- Make TMF alignment visible in every story: use named TMF resources where they fit, document non-TMF extension APIs with OpenAPI, and keep extension payloads compatible with TMF-style identifiers, lifecycle state, related entities, pagination, errors, and event envelopes.
- Build UI and API behavior around decision evidence, not only CRUD: surface the permitted next actions, policy decision, state reason, owner, SLA/OLA timer, blocked dependency, retry or compensation path, and closure proof.
- Add development tasks for route/page/component work, command/query handlers, DTO validation, entity/repository/migration changes, outbox/event contracts, projection refresh, privacy/security checks, and operational dashboards.
- Definition-of-done evidence must show downstream consumers can use published state through APIs, events, projections, workflow tasks, or certified data products without direct database reads or manual spreadsheet reconciliation.

## Definition Of Done

1. Product owner confirms the Product And Service View feature supports the named customer, enterprise admin, care agent, digital product owner, accessibility/localization owner, and security/privacy officer jobs.
2. Architecture owner confirms the Product And Service View feature uses TMF-aligned source APIs, documented extension APIs, private self-care storage, events, idempotency, and ODA component boundaries.
3. QA owner confirms acceptance criteria, negative scenarios, telecom edge cases, contract tests, accessibility/localization tests, and resilience tests are automated or explicitly evidenced.
4. Operations owner confirms dashboards, alerts, runbooks, retry/DLQ handling, exception queues, and ownership handoffs are live for Product And Service View.
5. Data steward confirms source-app mastership, projection lineage, retention, consent, legal hold, and data residency controls for Product And Service View.
6. Compliance and security owners confirm audit evidence, masking, OAuth scopes, delegated access, fraud/privacy controls, and regulated customer communications for Product And Service View.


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
- Assisted path: Not applicable — feature is persona-driven happy path; assisted path is owned by exception / approval features.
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

- AC1 (AC-product-and-service-view-01): Given a customer opens the product list during a network incident, when the self-care view loads active products and service health, then the app shows source timestamp, incident link, allowed ticket or compensation action, and suppresses misleading upgrade prompts for impacted services.
- AC2 (AC-product-and-service-view-02): Given an enterprise admin filters services by site and delegated role, when the admin selects a branch location, then the app shows only products, services, devices, orders, and tickets inside the delegated account and site boundary.
- AC3 (AC-product-and-service-view-03): Given a customer selects downgrade on a broadband bundle, when the action card is opened, then the app checks catalog, contract, billing, order, serviceability, and active trouble state before launching the correct quote or MACD flow.
- AC4 (AC-product-and-service-view-04): Given inventory reports an eSIM profile but billing has no active mobile product, when the projection is refreshed, then the app marks the inconsistency, blocks customer-visible swap actions, and creates a data correction handoff to the owning apps.
- AC5 (AC-product-and-service-view-05): Given a care agent views a customer product timeline, when the customer asks why an action is unavailable, then the app shows eligibility reason, source app, related order/ticket/bill, and next assisted recovery action.
- AC6 (AC-product-and-service-view-06): Given a digital product owner reviews product-view telemetry, when the owner opens the dashboard, then the app reports search success, action click-through, stale source frequency, downstream latency, and accessibility errors by product family.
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
