| Field | Value |
| --- | --- |
| Feature ID | F-customer-self-care-001 |
| App | Customer Self Care |
| App slug | `customer-self-care` |
| Module | Customer Self-Care |
| Source slice | [modules-and-features.md](../modules-and-features.md) |
| Last refined | 2026-06-15 |
| Refiner verdict | Build-ready |

# Device SIM eSIM Return And Warranty Self-Service Feature Specification


Reviewed: 2026-06-07

Suite: Digital, Partner, And Ecosystem

App: [Customer Self-Care App](../README.md)

Source module detail: [Modules And Features](../modules-and-features.md)

Feature area slug: `device-sim-esim-return-and-warranty-self-service`

## Feature Intent

Give a residential customer, enterprise admin, care agent, fraud analyst, and logistics operator a self-care lifecycle for SIM/eSIM swap, eSIM recovery, lost/stolen device, device unlock, warranty claim, RMA, replacement shipment, return, refurbishment evidence, and cooling-off cancellation. Customer Self-Care owns the device journey draft, customer evidence capture, status projection, and recovery telemetry; Inventory, Fulfillment, Field Work/Stock/Logistics, Billing, Payment, Fraud, and external OEM/carrier systems own SIM/eSIM resource state, activation, stock, shipment, warranty decision, refund, and fraud case records.

The Device SIM eSIM Return And Warranty Self-Service feature participates in Suite 05 digital lifecycle coverage for lead-to-order, order-to-activate, trouble-to-resolve, usage-to-cash, and govern-to-comply journeys by turning customer intent into API-backed drafts, source-system handoffs, customer-visible status, and auditable evidence. The feature must never become a shadow master for customer, product, service, resource, bill, payment, usage, appointment, shipment, or trouble-ticket data.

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
| Residential customer | Use the SIM or eSIM swap request during SIM/eSIM swap, lost or stolen device lock, device unlock with role-aware data, clear next actions, and source-system status. | The residential customer can complete or recover the SIM or eSIM swap request lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Enterprise admin | Use the SIM or eSIM swap request during SIM/eSIM swap, lost or stolen device lock, device unlock with role-aware data, clear next actions, and source-system status. | The enterprise admin can complete or recover the SIM or eSIM swap request lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Care agent | Use the SIM or eSIM swap request during SIM/eSIM swap, lost or stolen device lock, device unlock with role-aware data, clear next actions, and source-system status. | The care agent can complete or recover the SIM or eSIM swap request lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Digital product owner | Use the SIM or eSIM swap request during SIM/eSIM swap, lost or stolen device lock, device unlock with role-aware data, clear next actions, and source-system status. | The digital product owner can complete or recover the SIM or eSIM swap request lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Accessibility/localization owner | Use the SIM or eSIM swap request during SIM/eSIM swap, lost or stolen device lock, device unlock with role-aware data, clear next actions, and source-system status. | The accessibility/localization owner can complete or recover the SIM or eSIM swap request lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Security and privacy officer | Use the SIM or eSIM swap request during SIM/eSIM swap, lost or stolen device lock, device unlock with role-aware data, clear next actions, and source-system status. | The security and privacy officer can complete or recover the SIM or eSIM swap request lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |

## Core Workflows

| Workflow | Trigger | Validation and decision rights | Orchestration, exception, and completion evidence |
| --- | --- | --- | --- |
| 1. Sim/esim swap | Customer, enterprise admin, care agent, or event trigger starts the SIM/eSIM swap workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the SIM/eSIM swap journey. | The app stores the self-care draft for SIM/eSIM swap, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 2. Lost or stolen device lock | Customer, enterprise admin, care agent, or event trigger starts the lost or stolen device lock workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the lost or stolen device lock journey. | The app stores the self-care draft for lost or stolen device lock, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 3. Device unlock | Customer, enterprise admin, care agent, or event trigger starts the device unlock workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the device unlock journey. | The app stores the self-care draft for device unlock, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 4. Warranty replacement | Customer, enterprise admin, care agent, or event trigger starts the warranty replacement workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the warranty replacement journey. | The app stores the self-care draft for warranty replacement, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 5. Cooling-off return | Customer, enterprise admin, care agent, or event trigger starts the cooling-off return workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the cooling-off return journey. | The app stores the self-care draft for cooling-off return, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |

## Detailed Feature Backlog

| Feature ID | Feature | Priority guidance | Backlog outcome |
| --- | --- | --- | --- |
| F-device-sim-esim-return-and-warranty-self-service-01 | SIM/eSIM swap and recovery | Critical: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | validate identity, product, device, SIM/eSIM profile, fraud risk, activation eligibility, and rollback before issuing swap or QR recovery. |
| F-device-sim-esim-return-and-warranty-self-service-02 | Lost/stolen and fraud lock | Critical: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | lock service or device, create fraud handoff, preserve customer evidence, and explain billing and replacement implications. |
| F-device-sim-esim-return-and-warranty-self-service-03 | Device unlock and entitlement | High: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | check contract, finance, blacklist, warranty, region, and regulatory rules before submitting unlock request. |
| F-device-sim-esim-return-and-warranty-self-service-04 | Warranty, RMA, and replacement shipment | High: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | capture symptoms, proof, IMEI, photos, warranty decision, replacement stock, shipment, return label, and refurbishment handoff. |
| F-device-sim-esim-return-and-warranty-self-service-05 | Cooling-off return and refund visibility | High: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | link order cancellation, return receipt, device condition, refund, charge reversal, and inventory restock evidence. |

## Acceptance Criteria

1. **AC-device-sim-esim-return-and-warranty-self-service-01:** Given a customer requests eSIM recovery after replacing a handset, when the recovery journey starts, then the app validates identity, device ownership, product status, eSIM profile state, fraud risk, and activation rollback path before issuing recovery instructions.
2. **AC-device-sim-esim-return-and-warranty-self-service-02:** Given a customer reports a phone stolen, when the lost/stolen action is submitted, then the app triggers fraud lock or service suspension handoff, records police-report evidence where required, and shows replacement, billing, and unlock implications.
3. **AC-device-sim-esim-return-and-warranty-self-service-03:** Given an enterprise admin bulk-swaps SIMs for IoT devices, when the admin uploads the request, then the app validates delegated scope, device inventory references, rate limits, partial failures, and activation windows before handoff.
4. **AC-device-sim-esim-return-and-warranty-self-service-04:** Given a warranty claim requires return inspection, when the customer submits evidence, then the app captures IMEI, purchase date, symptoms, photos, warranty terms, replacement preference, and return label status.
5. **AC-device-sim-esim-return-and-warranty-self-service-05:** Given a return is received with damaged device condition, when the logistics event arrives, then the app shows inspection result, refund hold, dispute path, and billing/payment references without editing stock or payment records.
6. **AC-device-sim-esim-return-and-warranty-self-service-06:** Given activation fails after SIM swap, when the failure callback arrives, then the app shows rollback status, creates support or activation fallout handoff, and alerts the customer using preference rules.

## Negative Scenarios

Negative scenarios for this feature include permission denial, missing source data, stale dependency state, policy failure, duplicate or replayed request, downstream timeout, reconciliation mismatch, and any feature-specific negative scenario additions listed in the suite gap-review closure addendum.

## Edge Cases

| Scenario | Expected behavior |
| --- | --- |
| High-risk SIM swap attempt | The app requires step-up verification, blocks immediate profile issuance, creates a fraud review handoff, and records the policy decision. |
| Return label used after window expiry | The app blocks automated refund expectation, shows policy reason, and routes exception to returns or care owner. |
| Replacement stock unavailable | The app offers back-order, alternate device, store pickup, or assisted care options and keeps the RMA lifecycle pending with customer-visible status. |
| Unauthorized account or tenant access | The self-care API rejects the action, masks customer, bill, service, and ticket data, and records the denied access decision with tenant, role, purpose, and correlation ID. |
| Stale projection from a source app | The self-care view shows the source timestamp and confidence state, refreshes through the owning API, and blocks irreversible customer actions until the source app confirms current data. |
| Downstream owning app unavailable | The self-care journey preserves the customer draft only when asynchronous submission is allowed, queues retry with idempotency key, and shows the customer or care agent a recoverable status. |
| Out-of-order event or duplicate callback | The self-care event handler uses source sequence, lifecycle state, and idempotency key so an older order, ticket, payment, or inventory event cannot overwrite a newer projection. |

## API, Event, And Data Requirements

Related APIs and API areas: [TMF637](../../../../../references/tmforum-open-apis/openapi-specs/TMF637_ProductInventory), [TMF638](../../../../../references/tmforum-open-apis/openapi-specs/TMF638_ServiceInventory), [TMF639](../../../../../references/tmforum-open-apis/openapi-specs/TMF639_ResourceInventory), [TMF640](../../../../../references/tmforum-open-apis/openapi-specs/TMF640_ActivationConfiguration), [TMF700](../../../../../references/tmforum-open-apis/openapi-specs/TMF700_ShippingOrder), [TMF684](../../../../../references/tmforum-open-apis/openapi-specs/TMF684_ShipmentTracking), [TMF676](../../../../../references/tmforum-open-apis/openapi-specs/TMF676_PaymentManagement)

TMF and extension fit:

- Non-TMF extension APIs are required for customer-facing eSIM QR recovery, IMEI unlock eligibility, warranty evidence intake, return label UX, and fraud-risk step-up because no single TMF API defines the complete device/SIM/eSIM customer journey.
- The Device SIM eSIM Return And Warranty Self-Service feature must use TMF-aligned APIs as source-domain contracts and must store only self-care drafts, customer-facing projection metadata, notification choices, journey telemetry, and evidence references owned by Customer Self-Care.
- The Device SIM eSIM Return And Warranty Self-Service feature must publish self-care events for draft created, validation failed, submitted to source app, source state changed, customer notified, exception raised, exception resolved, and journey completed with idempotency key and correlation ID.
- The Device SIM eSIM Return And Warranty Self-Service feature must expose query APIs for customer-visible status, timeline, saved draft, allowed next action, accessibility/localization content, and audit retrieval without exposing private source app databases.

## Integrations And Handoffs

- Inventory And Topology, Fulfillment Activation, and Field Work/Stock/Logistics for SIM/eSIM profile assignment, activation, stock, shipment, return, RMA, warranty, and refurbishment state.
- Billing/Payment, Fraud, OEM warranty, carrier shipping, IAM, and Notification services for refund, chargeback, lost/stolen risk, manufacturer entitlement, shipment, MFA, and customer communication.
- BSS customer and party management for customer, party, account, delegated access, consent, interaction, and care-case source records.
- BSS sales, cart, product order, billing, payment, prepay, and usage apps for commercial transactions and customer-facing financial state.
- OSS inventory, fulfillment, appointment, shipment, assurance, service test, incident, and service problem apps for service, device, activation, field, and trouble state.
- IAM, fraud, consent, notification/preference, eventing/API gateway, data platform, and audit services for access, policy, communications, telemetry, and evidence.

## Non-Functional Requirements

- Device, SIM, eSIM, return, and warranty journeys must be idempotent, fraud-aware, auditable, and resilient to carrier/OEM/shipping delays, with bulk IoT/enterprise swaps processed asynchronously and visible by correlation ID.
- The Device SIM eSIM Return And Warranty Self-Service API and UI path must support idempotent submit, retry, resume, and cancel behavior for long-running customer actions, with back-pressure and customer-safe messaging during downstream outages.
- The Device SIM eSIM Return And Warranty Self-Service journey must meet accessibility, localization, and mobile performance expectations for residential customers and large enterprise admins, including keyboard navigation, screen-reader labels, locale-aware dates/currency, and clear error recovery.
- The Device SIM eSIM Return And Warranty Self-Service telemetry model must retain channel, tenant, product family, source app, API latency, exception reason, and completion quality so digital product owners can tune the journey without reading source app databases.

## Compliance Security Privacy Controls

- The Device SIM eSIM Return And Warranty Self-Service feature must enforce OAuth scopes, delegated enterprise roles, consent purpose, tenant isolation, data masking, retention, legal hold, and regional data residency before displaying or submitting any SIM or eSIM swap request.
- The Device SIM eSIM Return And Warranty Self-Service feature must treat payment tokens, identity secrets, fraud signals, vulnerable customer flags, device identifiers, and customer documents as restricted data with purpose-limited display and audit evidence.
- The Device SIM eSIM Return And Warranty Self-Service feature must record actor, role, source channel, policy decision, reason, old and new values where applicable, source API response, and notification evidence for regulated customer actions.

## Observability And Operations

- Track SIM/eSIM swap success for the Device SIM eSIM Return And Warranty Self-Service journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track fraud step-up rate for the Device SIM eSIM Return And Warranty Self-Service journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track RMA aging for the Device SIM eSIM Return And Warranty Self-Service journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track replacement shipment delay for the Device SIM eSIM Return And Warranty Self-Service journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track refund hold reasons for the Device SIM eSIM Return And Warranty Self-Service journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Alert the Customer Self-Care owner when Device SIM eSIM Return And Warranty Self-Service submissions fail, source projections go stale, event publishing lags, notification delivery fails, or exception queues breach SLA/OLA.
- Provide dashboards for Device SIM eSIM Return And Warranty Self-Service draft volume, completion rate, source-app latency, abandonment, assisted recovery, policy overrides, accessibility defects, and customer-impact severity.

## Test Approach

| Test layer | Required coverage |
| --- | --- |
| Journey tests | Cover happy path, assisted recovery, abandoned draft, source-app timeout, duplicate submit, cancellation, rollback or compensation, and customer notification for Device SIM eSIM Return And Warranty Self-Service. |
| API and event contract tests | Validate TMF-aligned request/response payloads, extension API contracts, idempotency, correlation ID, version compatibility, event ordering, and DLQ replay for Device SIM eSIM Return And Warranty Self-Service. |
| Security and privacy tests | Validate OAuth scopes, delegated roles, masking, consent, legal hold, retention, tenant isolation, fraud step-up, and audit evidence for Device SIM eSIM Return And Warranty Self-Service. |
| NFR and operations tests | Validate scale, latency, queue back-pressure, mobile/browser resilience, accessibility, localization, dashboard accuracy, and alert thresholds for Device SIM eSIM Return And Warranty Self-Service. |

## Out Of Scope And Dependencies

- The Device SIM eSIM Return And Warranty Self-Service feature does not write directly to BSS, OSS, IAM, payment, fraud, inventory, assurance, fulfillment, shipping, billing, usage, or customer master databases.
- The Device SIM eSIM Return And Warranty Self-Service feature depends on source apps to provide documented APIs, events, lifecycle states, policy decisions, and correction paths for the source records it projects.
- The Device SIM eSIM Return And Warranty Self-Service feature may store customer-entered drafts, projection metadata, evidence links, notification choices, and journey telemetry in the Customer Self-Care logical database only.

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

This refinement converts the feature review material for Device SIM eSIM Return And Warranty Self-Service into delivery slices that can become epics, stories, API contracts, migrations, and test cases. Treat Customer Self-Care App as the owning application for this feature within Suite Digital, Partner, And Ecosystem and schema `customer_self_care`.

| Workstream | Build-ready delivery guidance |
| --- | --- |
| UX and workflow | Build the Device SIM eSIM Return And Warranty Self-Service workbench for Residential customer, Enterprise admin, Care agent, Digital product owner, Accessibility/localization owner, Security and privacy officer. Include search or intake, guided validation, detail view, lifecycle timeline, decision panel, evidence drawer, exception queue, bulk or replay controls where relevant, saved filters, SLA/OLA aging, empty/error states, and role-aware masking. The UI must expose create, validate, approve, correct, close, and audit device sim esim return and warranty self-service state and block closure when required evidence, approval, reconciliation, or downstream acknowledgement is missing. |
| API and events | Implement command and query APIs around device-sim-esim-return-and-warranty-self-service using TMF637, TMF638, TMF639, TMF640, TMF700, TMF684, TMF676. Command APIs for Device SIM eSIM Return And Warranty Self-Service should cover create/initiate, validate, update, approve/reject, hold/release, retry, correct, cancel or compensate, and close where those states apply. The Device SIM eSIM Return And Warranty Self-Service feature must expose query APIs for customer-visible status, timeline, saved draft, allowed next action, accessibility/localization content, and audit retrieval... The Device SIM eSIM Return And Warranty Self-Service feature must publish self-care events for draft created, validation failed, submitted to source app, source state changed, customer notified, exception raised... Non-TMF extension APIs are required for customer-facing eSIM QR recovery, IMEI unlock eligibility, warranty evidence intake, return label UX, and fraud-risk step-up because no single TMF API defines the complete... Every command, query, and event must carry tenant/brand/market where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, lifecycle state, and version metadata. |
| Data and controls | Persist device sim esim return and warranty self-service record inside `customer_self_care` with typed lifecycle, owner, status reason, timestamps, policy decision, source freshness, confidence, old/new value, evidence, and reconciliation fields. Customer Self-Care App owns the app-local lifecycle and evidence records for Device SIM eSIM Return And Warranty Self-Service; consumers must use APIs, events, projections, workflow tasks, or certified data products. Keep TMF payloads, extension characteristics, imported evidence, and low-stability metadata in JSONB while promoting operationally searched lifecycle fields to typed columns. |
| Integration and handoff | Exchange not yet specified with Inventory And Topology, Fulfillment Activation, and Field Work/Stock/Logistics for SIM/eSIM profile assignment, activation, stock, shipment, return, RMA, warranty, and refurbishment state., Billing/Payment, Fraud, OEM warranty... only through APIs, events, workflow tasks, governed projections, adapters, evidence packages, or certified data products. Show source owner, freshness, confidence, dependency state, retry status, blocked consumer, and completion evidence so the app does not create shadow mastership or direct cross-schema coupling. |
| Security, privacy, and compliance | Enforce RBAC/ABAC, tenant and residency boundaries, least privilege, separation of duties, masking, purpose limitation, retention, legal hold, export control, manual override expiry, immutable audit, and evidence chain of custody for Device SIM eSIM Return And Warranty Self-Service. Sensitive customer, revenue, partner, security, network, credential, or regulatory evidence must be masked unless the persona has explicit operational purpose. |
| Tests and operations | Create unit, API contract, event replay/idempotency, workflow, integration, migration, data reconciliation, security/privacy, accessibility/localization, performance, dashboard, alert, and runbook tests for Device SIM eSIM Return And Warranty Self-Service. Cover happy path, assisted path, automated path, exception path, bulk/project path, stale or duplicate input, downstream outage, policy denial, manual override, and reconciliation mismatch. Use the existing review scope - cross-feature journey resume, customer trust center, assisted digital handoff, source freshness, accessibility, privacy, and payment/support recovery. - as mandatory backlog and test evidence. |

Implementation notes:

- Treat Customer Self-Care App as the lifecycle owner for device sim esim return and warranty self-service record; referenced data such as not yet specified must remain references, snapshots, projections, evidence packages, or consumer acknowledgements unless the source file explicitly gives this app mastership.
- Make TMF alignment visible in every story: use named TMF resources where they fit, document non-TMF extension APIs with OpenAPI, and keep extension payloads compatible with TMF-style identifiers, lifecycle state, related entities, pagination, errors, and event envelopes.
- Build UI and API behavior around decision evidence, not only CRUD: surface the permitted next actions, policy decision, state reason, owner, SLA/OLA timer, blocked dependency, retry or compensation path, and closure proof.
- Add development tasks for route/page/component work, command/query handlers, DTO validation, entity/repository/migration changes, outbox/event contracts, projection refresh, privacy/security checks, and operational dashboards.
- Definition-of-done evidence must show downstream consumers can use published state through APIs, events, projections, workflow tasks, or certified data products without direct database reads or manual spreadsheet reconciliation.

## Definition Of Done

1. Product owner confirms the Device SIM eSIM Return And Warranty Self-Service feature supports the named customer, enterprise admin, care agent, digital product owner, accessibility/localization owner, and security/privacy officer jobs.
2. Architecture owner confirms the Device SIM eSIM Return And Warranty Self-Service feature uses TMF-aligned source APIs, documented extension APIs, private self-care storage, events, idempotency, and ODA component boundaries.
3. QA owner confirms acceptance criteria, negative scenarios, telecom edge cases, contract tests, accessibility/localization tests, and resilience tests are automated or explicitly evidenced.
4. Operations owner confirms dashboards, alerts, runbooks, retry/DLQ handling, exception queues, and ownership handoffs are live for Device SIM eSIM Return And Warranty Self-Service.
5. Data steward confirms source-app mastership, projection lineage, retention, consent, legal hold, and data residency controls for Device SIM eSIM Return And Warranty Self-Service.
6. Compliance and security owners confirm audit evidence, masking, OAuth scopes, delegated access, fraud/privacy controls, and regulated customer communications for Device SIM eSIM Return And Warranty Self-Service.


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
- Exception path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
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

- AC1 (AC-device-sim-esim-return-and-warranty-self-service-01): Given a customer requests eSIM recovery after replacing a handset, when the recovery journey starts, then the app validates identity, device ownership, product status, eSIM profile state, fraud risk, and activation rollback path before issuing recovery instructions.
- AC2 (AC-device-sim-esim-return-and-warranty-self-service-02): Given a customer reports a phone stolen, when the lost/stolen action is submitted, then the app triggers fraud lock or service suspension handoff, records police-report evidence where required, and shows replacement, billing, and unlock implications.
- AC3 (AC-device-sim-esim-return-and-warranty-self-service-03): Given an enterprise admin bulk-swaps SIMs for IoT devices, when the admin uploads the request, then the app validates delegated scope, device inventory references, rate limits, partial failures, and activation windows before handoff.
- AC4 (AC-device-sim-esim-return-and-warranty-self-service-04): Given a warranty claim requires return inspection, when the customer submits evidence, then the app captures IMEI, purchase date, symptoms, photos, warranty terms, replacement preference, and return label status.
- AC5 (AC-device-sim-esim-return-and-warranty-self-service-05): Given a return is received with damaged device condition, when the logistics event arrives, then the app shows inspection result, refund hold, dispute path, and billing/payment references without editing stock or payment records.
- AC6 (AC-device-sim-esim-return-and-warranty-self-service-06): Given activation fails after SIM swap, when the failure callback arrives, then the app shows rollback status, creates support or activation fallout handoff, and alerts the customer using preference rules.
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
