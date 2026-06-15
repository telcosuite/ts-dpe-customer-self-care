| Field | Value |
| --- | --- |
| Feature ID | F-customer-self-care-001 |
| App | Customer Self Care |
| App slug | `customer-self-care` |
| Module | Customer Self-Care |
| Source slice | [modules-and-features.md](../modules-and-features.md) |
| Last refined | 2026-06-15 |
| Refiner verdict | Build-ready |

# Outage Maintenance Compensation And Privacy Center Feature Specification


Reviewed: 2026-06-07

Suite: Digital, Partner, And Ecosystem

App: [Customer Self-Care App](../README.md)

Source module detail: [Modules And Features](../modules-and-features.md)

Feature area slug: `outage-maintenance-compensation-and-privacy-center`

## Feature Intent

Give a residential customer, enterprise admin, care agent, compliance officer, and digital product owner a self-care center for outage status, planned maintenance, restoration ETA, impact evidence, compensation claim, SLA credit handoff, notification preferences, consent, data subject request, and privacy request tracking. Customer Self-Care owns the customer-facing outage/privacy experience, claim draft, preference overlay, and telemetry; NOC, Change, Performance/SLA, Billing, Customer 360, Security/Compliance, and Notification apps own incidents, maintenance windows, SLA evidence, credits, consent master, legal holds, privacy cases, and delivery records.

The Outage Maintenance Compensation And Privacy Center feature participates in Suite 05 digital lifecycle coverage for lead-to-order, order-to-activate, trouble-to-resolve, usage-to-cash, and govern-to-comply journeys by turning customer intent into API-backed drafts, source-system handoffs, customer-visible status, and auditable evidence. The feature must never become a shadow master for customer, product, service, resource, bill, payment, usage, appointment, shipment, or trouble-ticket data.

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
| Residential customer | Use the outage status view during view outage and restoration ETA, subscribe to maintenance updates, claim compensation with role-aware data, clear next actions, and source-system status. | The residential customer can complete or recover the outage status view lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Enterprise admin | Use the outage status view during view outage and restoration ETA, subscribe to maintenance updates, claim compensation with role-aware data, clear next actions, and source-system status. | The enterprise admin can complete or recover the outage status view lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Care agent | Use the outage status view during view outage and restoration ETA, subscribe to maintenance updates, claim compensation with role-aware data, clear next actions, and source-system status. | The care agent can complete or recover the outage status view lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Digital product owner | Use the outage status view during view outage and restoration ETA, subscribe to maintenance updates, claim compensation with role-aware data, clear next actions, and source-system status. | The digital product owner can complete or recover the outage status view lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Accessibility/localization owner | Use the outage status view during view outage and restoration ETA, subscribe to maintenance updates, claim compensation with role-aware data, clear next actions, and source-system status. | The accessibility/localization owner can complete or recover the outage status view lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Security and privacy officer | Use the outage status view during view outage and restoration ETA, subscribe to maintenance updates, claim compensation with role-aware data, clear next actions, and source-system status. | The security and privacy officer can complete or recover the outage status view lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |

## Core Workflows

| Workflow | Trigger | Validation and decision rights | Orchestration, exception, and completion evidence |
| --- | --- | --- | --- |
| 1. View outage and restoration eta | Customer, enterprise admin, care agent, or event trigger starts the view outage and restoration ETA workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the view outage and restoration ETA journey. | The app stores the self-care draft for view outage and restoration ETA, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 2. Subscribe to maintenance updates | Customer, enterprise admin, care agent, or event trigger starts the subscribe to maintenance updates workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the subscribe to maintenance updates journey. | The app stores the self-care draft for subscribe to maintenance updates, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 3. Claim compensation | Customer, enterprise admin, care agent, or event trigger starts the claim compensation workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the claim compensation journey. | The app stores the self-care draft for claim compensation, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 4. Track privacy request | Customer, enterprise admin, care agent, or event trigger starts the track privacy request workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the track privacy request journey. | The app stores the self-care draft for track privacy request, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 5. Manage notification preferences | Customer, enterprise admin, care agent, or event trigger starts the manage notification preferences workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the manage notification preferences journey. | The app stores the self-care draft for manage notification preferences, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |

## Detailed Feature Backlog

| Feature ID | Feature | Priority guidance | Backlog outcome |
| --- | --- | --- | --- |
| F-outage-maintenance-compensation-and-privacy-center-01 | Outage and maintenance status center | Critical: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | show active incident, planned maintenance, affected products/sites, restoration ETA, source confidence, and communication history. |
| F-outage-maintenance-compensation-and-privacy-center-02 | Compensation and SLA credit claim | High: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | capture customer impact, eligibility, incident/SLA evidence, bill credit handoff, denial reason, and appeal route. |
| F-outage-maintenance-compensation-and-privacy-center-03 | Notification preference and subscription overlay | High: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | manage service, billing, outage, maintenance, marketing, and partner notifications without overriding consent mastership. |
| F-outage-maintenance-compensation-and-privacy-center-04 | Privacy request tracker | High: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | show access, correction, deletion, portability, restriction, objection, legal-hold, and completion state from privacy owners. |
| F-outage-maintenance-compensation-and-privacy-center-05 | Enterprise impact and executive update view | Medium: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | support site, SLA, severity, executive contact, and maintenance calendar filters for enterprise admins. |

## Acceptance Criteria

1. **AC-outage-maintenance-compensation-and-privacy-center-01:** Given a customer opens self-care during a major outage, when the outage center loads, then the app shows impacted products, incident ID, restoration ETA, last update, affected services, ticket guidance, and compensation eligibility state.
2. **AC-outage-maintenance-compensation-and-privacy-center-02:** Given an enterprise admin subscribes to planned maintenance updates, when the admin selects affected sites and contacts, then the app validates delegated scope, preference policy, maintenance window IDs, and communication channel rules before subscription.
3. **AC-outage-maintenance-compensation-and-privacy-center-03:** Given a customer files a compensation claim after restoration, when the claim is submitted, then the app links incident, service quality/SLA evidence, bill account, customer impact period, and customer statement before sending to billing or SLA owner.
4. **AC-outage-maintenance-compensation-and-privacy-center-04:** Given a privacy deletion request conflicts with retention policy, when the customer tracks the request, then the app shows allowed status, legal-hold or retention reason, owning case, and expected decision date without exposing restricted evidence.
5. **AC-outage-maintenance-compensation-and-privacy-center-05:** Given an outage affects a vulnerable customer, when the communication decision is made, then the app applies preference, accessibility, language, and vulnerable customer controls and records the policy decision.
6. **AC-outage-maintenance-compensation-and-privacy-center-06:** Given a maintenance window is cancelled, when the change event arrives, then the app updates notices, suppresses obsolete reminders, and records delivered and cancelled communication evidence.

## Negative Scenarios

Negative scenarios for this feature include permission denial, missing source data, stale dependency state, policy failure, duplicate or replayed request, downstream timeout, reconciliation mismatch, and any feature-specific negative scenario additions listed in the suite gap-review closure addendum.

## Edge Cases

| Scenario | Expected behavior |
| --- | --- |
| Customer outside affected footprint claims outage credit | The app validates product, service location, incident impact, SLA or compensation rule, and billing account before accepting or rejecting the claim with evidence. |
| Privacy request submitted by unauthorized delegate | The app blocks request submission, records access decision, and provides lawful delegation requirements without exposing customer records. |
| Incident ETA changes repeatedly | The app preserves update history, sends preference-aware revision notices, and avoids promising compensation until the owning policy decision exists. |
| Unauthorized account or tenant access | The self-care API rejects the action, masks customer, bill, service, and ticket data, and records the denied access decision with tenant, role, purpose, and correlation ID. |
| Stale projection from a source app | The self-care view shows the source timestamp and confidence state, refreshes through the owning API, and blocks irreversible customer actions until the source app confirms current data. |
| Downstream owning app unavailable | The self-care journey preserves the customer draft only when asynchronous submission is allowed, queues retry with idempotency key, and shows the customer or care agent a recoverable status. |
| Out-of-order event or duplicate callback | The self-care event handler uses source sequence, lifecycle state, and idempotency key so an older order, ticket, payment, or inventory event cannot overwrite a newer projection. |

## Suite Gap Review Closure Addendum

Source review: [05 Digital Partner Ecosystem Gap Review](../../../../suite-gap-reviews/05-digital-partner-ecosystem-gap-review.md)

This addendum applies the suite gap-review findings tied to this feature file. It supplements the baseline feature specification and should be carried into epic, story, API, event, data, and test refinement.

### Review Backlog Items Addressed

| Severity | Gap-review item | Closure expectation |
| --- | --- | --- |
| High | Customer trust center for identity, sessions, devices, consent, privacy, and fraud alerts. | Add concrete happy path, negative path, edge-case, API/event/data control, reporting, and test evidence for this feature area. |
| Medium | Accessibility and localization test gates for core self-care journeys. | Add concrete happy path, negative path, edge-case, API/event/data control, reporting, and test evidence for this feature area. |

### Acceptance Criteria Additions

1. Given a customer starts a digital sales or support journey and leaves before completion, when they return or contact care, then the app restores eligible state, source freshness, next action, and consented context without duplicating orders or tickets.
2. Given an enterprise admin recovery is requested, when fraud lock, delegated role, MFA, KYC, and account authority are validated, then recovery either restores scoped access or remains blocked with evidence and customer-safe status.
3. Given a self-care page displays source-app data, when the source is stale or unavailable, then the page shows timestamp, confidence, blocked actions, and escalation route.

### Negative Scenario Additions

1. Customer submits the same MACD change twice after session timeout; idempotency prevents duplicate product orders.
2. eSIM recovery request occurs during fraud lock; block self-service and require step-up/care-assisted path.
3. Outage compensation is requested but SLA credit has already been applied; show existing credit and prevent duplicate claim.

### API, Event, Data, And Reporting Updates

- Add or refine command/query APIs so the owning app remains the system of record and consumers do not bypass app APIs.
- Add lifecycle events for the reviewed gap, including created, validated, blocked, approved, completed, failed, corrected, replayed, and reconciliation-failed variants where applicable.
- Capture idempotency keys, correlation IDs, source freshness, lineage, confidence, policy version, owner, SLA/OLA timers, and audit evidence.
- Add dashboards or operational reports for aging, failure reason, confidence/quality, consumer impact, exception backlog, and closure proof.
- Extend the test approach with happy-path, negative, edge-case, contract, event replay, data reconciliation, security, accessibility, and operational-readiness tests for the listed review items.

## API, Event, And Data Requirements

Related APIs and API areas: [TMF724](../../../../../references/tmforum-open-apis/openapi-specs/TMF724_IncidentManagement), [TMF655](../../../../../references/tmforum-open-apis/openapi-specs/TMF655_ChangeManagement), [TMF657](../../../../../references/tmforum-open-apis/openapi-specs/TMF657_ServiceQualityManagement), [TMF681](../../../../../references/tmforum-open-apis/openapi-specs/TMF681_Communication), [TMF644](../../../../../references/tmforum-open-apis/openapi-specs/TMF644_Privacy), [TMF678](../../../../../references/tmforum-open-apis/openapi-specs/TMF678_CustomerBill)

TMF and extension fit:

- Non-TMF extension APIs are required for customer-facing outage map aggregation, compensation claim intake, preference overlay, and privacy request tracker UX because TMF incident, change, quality, communication, privacy, and bill APIs do not define the complete self-care center.
- The Outage Maintenance Compensation And Privacy Center feature must use TMF-aligned APIs as source-domain contracts and must store only self-care drafts, customer-facing projection metadata, notification choices, journey telemetry, and evidence references owned by Customer Self-Care.
- The Outage Maintenance Compensation And Privacy Center feature must publish self-care events for draft created, validation failed, submitted to source app, source state changed, customer notified, exception raised, exception resolved, and journey completed with idempotency key and correlation ID.
- The Outage Maintenance Compensation And Privacy Center feature must expose query APIs for customer-visible status, timeline, saved draft, allowed next action, accessibility/localization content, and audit retrieval without exposing private source app databases.

## Integrations And Handoffs

- NOC, Change/Maintenance, Performance/SLA, Billing, Customer 360, and Security/Compliance for incident, planned work, quality breach, credit, consent, legal-hold, and privacy-case state.
- Notification/Preference, GIS/serviceability, Data Platform, and Care apps for impact mapping, preference-aware messaging, journey metrics, and assisted escalation.
- BSS customer and party management for customer, party, account, delegated access, consent, interaction, and care-case source records.
- BSS sales, cart, product order, billing, payment, prepay, and usage apps for commercial transactions and customer-facing financial state.
- OSS inventory, fulfillment, appointment, shipment, assurance, service test, incident, and service problem apps for service, device, activation, field, and trouble state.
- IAM, fraud, consent, notification/preference, eventing/API gateway, data platform, and audit services for access, policy, communications, telemetry, and evidence.

## Non-Functional Requirements

- Outage, maintenance, compensation, and privacy journeys must scale for mass incident traffic, use cached status when assurance APIs degrade, and preserve compensation/privacy evidence with retention, legal hold, and regional data residency controls.
- The Outage Maintenance Compensation And Privacy Center API and UI path must support idempotent submit, retry, resume, and cancel behavior for long-running customer actions, with back-pressure and customer-safe messaging during downstream outages.
- The Outage Maintenance Compensation And Privacy Center journey must meet accessibility, localization, and mobile performance expectations for residential customers and large enterprise admins, including keyboard navigation, screen-reader labels, locale-aware dates/currency, and clear error recovery.
- The Outage Maintenance Compensation And Privacy Center telemetry model must retain channel, tenant, product family, source app, API latency, exception reason, and completion quality so digital product owners can tune the journey without reading source app databases.

## Compliance Security Privacy Controls

- The Outage Maintenance Compensation And Privacy Center feature must enforce OAuth scopes, delegated enterprise roles, consent purpose, tenant isolation, data masking, retention, legal hold, and regional data residency before displaying or submitting any outage status view.
- The Outage Maintenance Compensation And Privacy Center feature must treat payment tokens, identity secrets, fraud signals, vulnerable customer flags, device identifiers, and customer documents as restricted data with purpose-limited display and audit evidence.
- The Outage Maintenance Compensation And Privacy Center feature must record actor, role, source channel, policy decision, reason, old and new values where applicable, source API response, and notification evidence for regulated customer actions.

## Observability And Operations

- Track outage center traffic for the Outage Maintenance Compensation And Privacy Center journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track ETA update latency for the Outage Maintenance Compensation And Privacy Center journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track compensation claim aging for the Outage Maintenance Compensation And Privacy Center journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track privacy request status accuracy for the Outage Maintenance Compensation And Privacy Center journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track notification delivery success for the Outage Maintenance Compensation And Privacy Center journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Alert the Customer Self-Care owner when Outage Maintenance Compensation And Privacy Center submissions fail, source projections go stale, event publishing lags, notification delivery fails, or exception queues breach SLA/OLA.
- Provide dashboards for Outage Maintenance Compensation And Privacy Center draft volume, completion rate, source-app latency, abandonment, assisted recovery, policy overrides, accessibility defects, and customer-impact severity.

## Test Approach

| Test layer | Required coverage |
| --- | --- |
| Journey tests | Cover happy path, assisted recovery, abandoned draft, source-app timeout, duplicate submit, cancellation, rollback or compensation, and customer notification for Outage Maintenance Compensation And Privacy Center. |
| API and event contract tests | Validate TMF-aligned request/response payloads, extension API contracts, idempotency, correlation ID, version compatibility, event ordering, and DLQ replay for Outage Maintenance Compensation And Privacy Center. |
| Security and privacy tests | Validate OAuth scopes, delegated roles, masking, consent, legal hold, retention, tenant isolation, fraud step-up, and audit evidence for Outage Maintenance Compensation And Privacy Center. |
| NFR and operations tests | Validate scale, latency, queue back-pressure, mobile/browser resilience, accessibility, localization, dashboard accuracy, and alert thresholds for Outage Maintenance Compensation And Privacy Center. |

## Out Of Scope And Dependencies

- The Outage Maintenance Compensation And Privacy Center feature does not write directly to BSS, OSS, IAM, payment, fraud, inventory, assurance, fulfillment, shipping, billing, usage, or customer master databases.
- The Outage Maintenance Compensation And Privacy Center feature depends on source apps to provide documented APIs, events, lifecycle states, policy decisions, and correction paths for the source records it projects.
- The Outage Maintenance Compensation And Privacy Center feature may store customer-entered drafts, projection metadata, evidence links, notification choices, and journey telemetry in the Customer Self-Care logical database only.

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

This refinement converts the feature review material for Outage Maintenance Compensation And Privacy Center into delivery slices that can become epics, stories, API contracts, migrations, and test cases. Treat Customer Self-Care App as the owning application for this feature within Suite Digital, Partner, And Ecosystem and schema `customer_self_care`.

| Workstream | Build-ready delivery guidance |
| --- | --- |
| UX and workflow | Build the Outage Maintenance Compensation And Privacy Center workbench for Residential customer, Enterprise admin, Care agent, Digital product owner, Accessibility/localization owner, Security and privacy officer. Include search or intake, guided validation, detail view, lifecycle timeline, decision panel, evidence drawer, exception queue, bulk or replay controls where relevant, saved filters, SLA/OLA aging, empty/error states, and role-aware masking. The UI must expose create, validate, approve, correct, close, and audit outage maintenance compensation and privacy center state and block closure when required evidence, approval, reconciliation, or downstream acknowledgement is missing. |
| API and events | Implement command and query APIs around outage-maintenance-compensation-and-privacy-center using TMF724, TMF655, TMF657, TMF681, TMF644, TMF678. Command APIs for Outage Maintenance Compensation And Privacy Center should cover create/initiate, validate, update, approve/reject, hold/release, retry, correct, cancel or compensate, and close where those states apply. The Outage Maintenance Compensation And Privacy Center feature must expose query APIs for customer-visible status, timeline, saved draft, allowed next action, accessibility/localization content, and audit retrieval... The Outage Maintenance Compensation And Privacy Center feature must publish self-care events for draft created, validation failed, submitted to source app, source state changed, customer notified, exception raised... Non-TMF extension APIs are required for customer-facing outage map aggregation, compensation claim intake, preference overlay, and privacy request tracker UX because TMF incident, change, quality, communication... Every command, query, and event must carry tenant/brand/market where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, lifecycle state, and version metadata. |
| Data and controls | Persist outage maintenance compensation and privacy center record inside `customer_self_care` with typed lifecycle, owner, status reason, timestamps, policy decision, source freshness, confidence, old/new value, evidence, and reconciliation fields. Customer Self-Care App owns the app-local lifecycle and evidence records for Outage Maintenance Compensation And Privacy Center; consumers must use APIs, events, projections, workflow tasks, or certified data products. Keep TMF payloads, extension characteristics, imported evidence, and low-stability metadata in JSONB while promoting operationally searched lifecycle fields to typed columns. |
| Integration and handoff | Exchange not yet specified with NOC, Change/Maintenance, Performance/SLA, Billing, Customer 360, and Security/Compliance for incident, planned work, quality breach, credit, consent, legal-hold, and privacy-case state., Notification/Preference... only through APIs, events, workflow tasks, governed projections, adapters, evidence packages, or certified data products. Show source owner, freshness, confidence, dependency state, retry status, blocked consumer, and completion evidence so the app does not create shadow mastership or direct cross-schema coupling. |
| Security, privacy, and compliance | Enforce RBAC/ABAC, tenant and residency boundaries, least privilege, separation of duties, masking, purpose limitation, retention, legal hold, export control, manual override expiry, immutable audit, and evidence chain of custody for Outage Maintenance Compensation And Privacy Center. Sensitive customer, revenue, partner, security, network, credential, or regulatory evidence must be masked unless the persona has explicit operational purpose. |
| Tests and operations | Create unit, API contract, event replay/idempotency, workflow, integration, migration, data reconciliation, security/privacy, accessibility/localization, performance, dashboard, alert, and runbook tests for Outage Maintenance Compensation And Privacy Center. Cover happy path, assisted path, automated path, exception path, bulk/project path, stale or duplicate input, downstream outage, policy denial, manual override, and reconciliation mismatch. Use the existing review scope - cross-feature journey resume, customer trust center, assisted digital handoff, source freshness, accessibility, privacy, and payment/support recovery. - as mandatory backlog and test evidence. |

Implementation notes:

- Treat Customer Self-Care App as the lifecycle owner for outage maintenance compensation and privacy center record; referenced data such as not yet specified must remain references, snapshots, projections, evidence packages, or consumer acknowledgements unless the source file explicitly gives this app mastership.
- Make TMF alignment visible in every story: use named TMF resources where they fit, document non-TMF extension APIs with OpenAPI, and keep extension payloads compatible with TMF-style identifiers, lifecycle state, related entities, pagination, errors, and event envelopes.
- Build UI and API behavior around decision evidence, not only CRUD: surface the permitted next actions, policy decision, state reason, owner, SLA/OLA timer, blocked dependency, retry or compensation path, and closure proof.
- Add development tasks for route/page/component work, command/query handlers, DTO validation, entity/repository/migration changes, outbox/event contracts, projection refresh, privacy/security checks, and operational dashboards.
- Definition-of-done evidence must show downstream consumers can use published state through APIs, events, projections, workflow tasks, or certified data products without direct database reads or manual spreadsheet reconciliation.

## Definition Of Done

1. Product owner confirms the Outage Maintenance Compensation And Privacy Center feature supports the named customer, enterprise admin, care agent, digital product owner, accessibility/localization owner, and security/privacy officer jobs.
2. Architecture owner confirms the Outage Maintenance Compensation And Privacy Center feature uses TMF-aligned source APIs, documented extension APIs, private self-care storage, events, idempotency, and ODA component boundaries.
3. QA owner confirms acceptance criteria, negative scenarios, telecom edge cases, contract tests, accessibility/localization tests, and resilience tests are automated or explicitly evidenced.
4. Operations owner confirms dashboards, alerts, runbooks, retry/DLQ handling, exception queues, and ownership handoffs are live for Outage Maintenance Compensation And Privacy Center.
5. Data steward confirms source-app mastership, projection lineage, retention, consent, legal hold, and data residency controls for Outage Maintenance Compensation And Privacy Center.
6. Compliance and security owners confirm audit evidence, masking, OAuth scopes, delegated access, fraud/privacy controls, and regulated customer communications for Outage Maintenance Compensation And Privacy Center.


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

- AC1 (AC-outage-maintenance-compensation-and-privacy-center-01): Given a customer opens self-care during a major outage, when the outage center loads, then the app shows impacted products, incident ID, restoration ETA, last update, affected services, ticket guidance, and compensation eligibility state.
- AC2 (AC-outage-maintenance-compensation-and-privacy-center-02): Given an enterprise admin subscribes to planned maintenance updates, when the admin selects affected sites and contacts, then the app validates delegated scope, preference policy, maintenance window IDs, and communication channel rules before subscription.
- AC3 (AC-outage-maintenance-compensation-and-privacy-center-03): Given a customer files a compensation claim after restoration, when the claim is submitted, then the app links incident, service quality/SLA evidence, bill account, customer impact period, and customer statement before sending to billing or SLA owner.
- AC4 (AC-outage-maintenance-compensation-and-privacy-center-04): Given a privacy deletion request conflicts with retention policy, when the customer tracks the request, then the app shows allowed status, legal-hold or retention reason, owning case, and expected decision date without exposing restricted evidence.
- AC5 (AC-outage-maintenance-compensation-and-privacy-center-05): Given an outage affects a vulnerable customer, when the communication decision is made, then the app applies preference, accessibility, language, and vulnerable customer controls and records the policy decision.
- AC6 (AC-outage-maintenance-compensation-and-privacy-center-06): Given a maintenance window is cancelled, when the change event arrives, then the app updates notices, suppresses obsolete reminders, and records delivered and cancelled communication evidence.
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
