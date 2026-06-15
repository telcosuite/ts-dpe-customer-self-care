| Field | Value |
| --- | --- |
| Feature ID | F-customer-self-care-001 |
| App | Customer Self Care |
| App slug | `customer-self-care` |
| Module | Customer Self-Care |
| Source slice | [modules-and-features.md](../modules-and-features.md) |
| Last refined | 2026-06-15 |
| Refiner verdict | Build-ready |

# Billing Payment And Usage Feature Specification


Reviewed: 2026-06-07

Suite: Digital, Partner, And Ecosystem

App: [Customer Self-Care App](../README.md)

Source module detail: [Modules And Features](../modules-and-features.md)

Feature area slug: `billing-payment-and-usage`

## Feature Intent

Give a residential customer, enterprise admin, care agent, and partner-facing support user a governed self-care view of bills, balances, due dates, payment history, usage, prepay balance, payment methods, one-time payment, auto-pay, top-up, bill download, bill explanation, failed payment recovery, and usage alerts. Customer Self-Care owns the digital bill/payment/usage experience, alerts, and draft payment intent; Billing, Payment, Prepay, Usage, Tax, and external payment providers remain masters for bill, payment, payment method token, prepay balance, usage consumption, and gateway authorization records.

The Billing Payment And Usage feature participates in Suite 05 digital lifecycle coverage for lead-to-order, order-to-activate, trouble-to-resolve, usage-to-cash, and govern-to-comply journeys by turning customer intent into API-backed drafts, source-system handoffs, customer-visible status, and auditable evidence. The feature must never become a shadow master for customer, product, service, resource, bill, payment, usage, appointment, shipment, or trouble-ticket data.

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
| Residential customer | Use the customer bill view during view and download bill, make one-time payment, manage auto-pay with role-aware data, clear next actions, and source-system status. | The residential customer can complete or recover the customer bill view lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Enterprise admin | Use the customer bill view during view and download bill, make one-time payment, manage auto-pay with role-aware data, clear next actions, and source-system status. | The enterprise admin can complete or recover the customer bill view lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Care agent | Use the customer bill view during view and download bill, make one-time payment, manage auto-pay with role-aware data, clear next actions, and source-system status. | The care agent can complete or recover the customer bill view lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Digital product owner | Use the customer bill view during view and download bill, make one-time payment, manage auto-pay with role-aware data, clear next actions, and source-system status. | The digital product owner can complete or recover the customer bill view lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Accessibility/localization owner | Use the customer bill view during view and download bill, make one-time payment, manage auto-pay with role-aware data, clear next actions, and source-system status. | The accessibility/localization owner can complete or recover the customer bill view lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Security and privacy officer | Use the customer bill view during view and download bill, make one-time payment, manage auto-pay with role-aware data, clear next actions, and source-system status. | The security and privacy officer can complete or recover the customer bill view lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |

## Core Workflows

| Workflow | Trigger | Validation and decision rights | Orchestration, exception, and completion evidence |
| --- | --- | --- | --- |
| 1. View and download bill | Customer, enterprise admin, care agent, or event trigger starts the view and download bill workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the view and download bill journey. | The app stores the self-care draft for view and download bill, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 2. Make one-time payment | Customer, enterprise admin, care agent, or event trigger starts the make one-time payment workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the make one-time payment journey. | The app stores the self-care draft for make one-time payment, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 3. Manage auto-pay | Customer, enterprise admin, care agent, or event trigger starts the manage auto-pay workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the manage auto-pay journey. | The app stores the self-care draft for manage auto-pay, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 4. Top up prepay balance | Customer, enterprise admin, care agent, or event trigger starts the top up prepay balance workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the top up prepay balance journey. | The app stores the self-care draft for top up prepay balance, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 5. Review usage and alerts | Customer, enterprise admin, care agent, or event trigger starts the review usage and alerts workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the review usage and alerts journey. | The app stores the self-care draft for review usage and alerts, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |

## Detailed Feature Backlog

| Feature ID | Feature | Priority guidance | Backlog outcome |
| --- | --- | --- | --- |
| F-billing-payment-and-usage-01 | Bill presentment and explanation | Critical: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | show current bill, previous bills, charges, taxes, credits, device finance, usage-derived charges, and downloadable invoice evidence. |
| F-billing-payment-and-usage-02 | Payment and payment method self-service | Critical: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | support one-time payment, auto-pay enrollment, payment method add/remove, tokenized wallet redirects, failed payment recovery, and refund visibility. |
| F-billing-payment-and-usage-03 | Prepay top-up and balance view | High: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | show balance, expiry, reservations, recharge history, top-up status, and failed voucher or wallet recovery. |
| F-billing-payment-and-usage-04 | Usage consumption and alerts | High: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | show mobile data, voice, SMS, broadband, roaming, IoT, and enterprise usage summaries with threshold and anomaly alerts. |
| F-billing-payment-and-usage-05 | Billing support and vulnerable customer controls | High: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | route hardship, payment arrangement, bill dispute, high-bill shock, and accessibility requests to owning care or billing workflows. |

## Acceptance Criteria

1. **AC-billing-payment-and-usage-01:** Given a customer opens the current bill, when bill details are displayed, then the app shows bill ID, billing account, due date, charges, taxes, adjustments, payment status, downloadable evidence, and source timestamp from billing.
2. **AC-billing-payment-and-usage-02:** Given a customer submits a card payment, when the payment provider returns authorization, then the app records payment intent correlation, masks token details, updates the billing projection, and handles pending allocation status without marking bill paid prematurely.
3. **AC-billing-payment-and-usage-03:** Given an enterprise admin exports usage for a cost center, when the admin selects the reporting period, then the app validates delegated billing and usage rights, applies masking rules, and exports only authorized product and account usage summaries.
4. **AC-billing-payment-and-usage-04:** Given a roaming usage spike triggers bill shock risk, when usage data crosses the threshold, then the app sends a preference-aware alert, shows remaining allowance, and offers add-on, cap, or care handoff actions.
5. **AC-billing-payment-and-usage-05:** Given a payment fails because the gateway is unavailable, when the customer returns to the payment page, then the app preserves non-sensitive payment context, avoids duplicate captures, and shows retry, alternate method, or assisted-care options.
6. **AC-billing-payment-and-usage-06:** Given a vulnerable customer flag applies to collections treatment, when the customer opens the balance page, then the app shows approved payment support options and suppresses incompatible dunning or restriction actions.

## Negative Scenarios

Negative scenarios for this feature include permission denial, missing source data, stale dependency state, policy failure, duplicate or replayed request, downstream timeout, reconciliation mismatch, and any feature-specific negative scenario additions listed in the suite gap-review closure addendum.

## Edge Cases

| Scenario | Expected behavior |
| --- | --- |
| Chargeback or reversal after successful payment | The app updates payment status from the payment master, shows reversal reason where allowed, and links refund, dispute, or care actions without changing bill records directly. |
| Usage records arrive late after bill presentment | The app distinguishes unbilled, billed, adjusted, and disputed usage and links rerating or bill correction to the owning usage/billing apps. |
| Payment method token expires | The app blocks auto-pay confirmation, prompts a secure token refresh, and records notification evidence before the next due date. |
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
| Critical | Cross-feature self-care journey orchestration and resume state. | Add concrete happy path, negative path, edge-case, API/event/data control, reporting, and test evidence for this feature area. |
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

Related APIs and API areas: [TMF678](../../../../../references/tmforum-open-apis/openapi-specs/TMF678_CustomerBill), [TMF676](../../../../../references/tmforum-open-apis/openapi-specs/TMF676_PaymentManagement), [TMF670](../../../../../references/tmforum-open-apis/openapi-specs/TMF670_PaymentMethods), [TMF654](../../../../../references/tmforum-open-apis/openapi-specs/TMF654_PrepayBalanceManagement), [TMF677](../../../../../references/tmforum-open-apis/openapi-specs/TMF677_UsageConsumption)

TMF and extension fit:

- Non-TMF extension APIs are required for customer-facing bill explanation, payment UX session, card-wallet redirect state, usage alert preference overlay, and vulnerable-customer payment assistance routing.
- The Billing Payment And Usage feature must use TMF-aligned APIs as source-domain contracts and must store only self-care drafts, customer-facing projection metadata, notification choices, journey telemetry, and evidence references owned by Customer Self-Care.
- The Billing Payment And Usage feature must publish self-care events for draft created, validation failed, submitted to source app, source state changed, customer notified, exception raised, exception resolved, and journey completed with idempotency key and correlation ID.
- The Billing Payment And Usage feature must expose query APIs for customer-visible status, timeline, saved draft, allowed next action, accessibility/localization content, and audit retrieval without exposing private source app databases.

## Integrations And Handoffs

- Billing, Payments, Account Operations, Usage/Charging, and external payment gateways for bill presentment, payment authorization, allocation, payment method token, prepay balance, usage summaries, and tax evidence.
- Customer 360, Credit/Fraud/Collections, Notification/Preference, and Data Platform for communication consent, vulnerable customer handling, fraud alerts, dunning restrictions, and bill journey analytics.
- BSS customer and party management for customer, party, account, delegated access, consent, interaction, and care-case source records.
- BSS sales, cart, product order, billing, payment, prepay, and usage apps for commercial transactions and customer-facing financial state.
- OSS inventory, fulfillment, appointment, shipment, assurance, service test, incident, and service problem apps for service, device, activation, field, and trouble state.
- IAM, fraud, consent, notification/preference, eventing/API gateway, data platform, and audit services for access, policy, communications, telemetry, and evidence.

## Non-Functional Requirements

- Billing, payment, and usage self-care must support bill-cycle spikes, payment-provider latency, usage ingestion bursts, and high-cardinality enterprise usage filters while keeping payment screens resilient and PCI-sensitive data outside the self-care database.
- The Billing Payment And Usage API and UI path must support idempotent submit, retry, resume, and cancel behavior for long-running customer actions, with back-pressure and customer-safe messaging during downstream outages.
- The Billing Payment And Usage journey must meet accessibility, localization, and mobile performance expectations for residential customers and large enterprise admins, including keyboard navigation, screen-reader labels, locale-aware dates/currency, and clear error recovery.
- The Billing Payment And Usage telemetry model must retain channel, tenant, product family, source app, API latency, exception reason, and completion quality so digital product owners can tune the journey without reading source app databases.

## Compliance Security Privacy Controls

- The Billing Payment And Usage feature must enforce OAuth scopes, delegated enterprise roles, consent purpose, tenant isolation, data masking, retention, legal hold, and regional data residency before displaying or submitting any customer bill view.
- The Billing Payment And Usage feature must treat payment tokens, identity secrets, fraud signals, vulnerable customer flags, device identifiers, and customer documents as restricted data with purpose-limited display and audit evidence.
- The Billing Payment And Usage feature must record actor, role, source channel, policy decision, reason, old and new values where applicable, source API response, and notification evidence for regulated customer actions.

## Observability And Operations

- Track bill view success rate for the Billing Payment And Usage journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track payment authorization latency for the Billing Payment And Usage journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track failed payment recovery for the Billing Payment And Usage journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track usage alert delivery for the Billing Payment And Usage journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track billing dispute handoff volume for the Billing Payment And Usage journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Alert the Customer Self-Care owner when Billing Payment And Usage submissions fail, source projections go stale, event publishing lags, notification delivery fails, or exception queues breach SLA/OLA.
- Provide dashboards for Billing Payment And Usage draft volume, completion rate, source-app latency, abandonment, assisted recovery, policy overrides, accessibility defects, and customer-impact severity.

## Test Approach

| Test layer | Required coverage |
| --- | --- |
| Journey tests | Cover happy path, assisted recovery, abandoned draft, source-app timeout, duplicate submit, cancellation, rollback or compensation, and customer notification for Billing Payment And Usage. |
| API and event contract tests | Validate TMF-aligned request/response payloads, extension API contracts, idempotency, correlation ID, version compatibility, event ordering, and DLQ replay for Billing Payment And Usage. |
| Security and privacy tests | Validate OAuth scopes, delegated roles, masking, consent, legal hold, retention, tenant isolation, fraud step-up, and audit evidence for Billing Payment And Usage. |
| NFR and operations tests | Validate scale, latency, queue back-pressure, mobile/browser resilience, accessibility, localization, dashboard accuracy, and alert thresholds for Billing Payment And Usage. |

## Out Of Scope And Dependencies

- The Billing Payment And Usage feature does not write directly to BSS, OSS, IAM, payment, fraud, inventory, assurance, fulfillment, shipping, billing, usage, or customer master databases.
- The Billing Payment And Usage feature depends on source apps to provide documented APIs, events, lifecycle states, policy decisions, and correction paths for the source records it projects.
- The Billing Payment And Usage feature may store customer-entered drafts, projection metadata, evidence links, notification choices, and journey telemetry in the Customer Self-Care logical database only.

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

This refinement converts the feature review material for Billing Payment And Usage into delivery slices that can become epics, stories, API contracts, migrations, and test cases. Treat Customer Self-Care App as the owning application for this feature within Suite Digital, Partner, And Ecosystem and schema `customer_self_care`.

| Workstream | Build-ready delivery guidance |
| --- | --- |
| UX and workflow | Build the Billing Payment And Usage workbench for Residential customer, Enterprise admin, Care agent, Digital product owner, Accessibility/localization owner, Security and privacy officer. Include search or intake, guided validation, detail view, lifecycle timeline, decision panel, evidence drawer, exception queue, bulk or replay controls where relevant, saved filters, SLA/OLA aging, empty/error states, and role-aware masking. The UI must expose create, validate, approve, correct, close, and audit billing payment and usage state and block closure when required evidence, approval, reconciliation, or downstream acknowledgement is missing. |
| API and events | Implement command and query APIs around billing-payment-and-usage using TMF678, TMF676, TMF670, TMF654, TMF677. Command APIs for Billing Payment And Usage should cover create/initiate, validate, update, approve/reject, hold/release, retry, correct, cancel or compensate, and close where those states apply. The Billing Payment And Usage feature must expose query APIs for customer-visible status, timeline, saved draft, allowed next action, accessibility/localization content, and audit retrieval without exposing private... The Billing Payment And Usage feature must publish self-care events for draft created, validation failed, submitted to source app, source state changed, customer notified, exception raised, exception resolved, and... Non-TMF extension APIs are required for customer-facing bill explanation, payment UX session, card-wallet redirect state, usage alert preference overlay, and vulnerable-customer payment assistance routing. Every command, query, and event must carry tenant/brand/market where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, lifecycle state, and version metadata. |
| Data and controls | Persist billing payment and usage record inside `customer_self_care` with typed lifecycle, owner, status reason, timestamps, policy decision, source freshness, confidence, old/new value, evidence, and reconciliation fields. Customer Self-Care App owns the app-local lifecycle and evidence records for Billing Payment And Usage; consumers must use APIs, events, projections, workflow tasks, or certified data products. Keep TMF payloads, extension characteristics, imported evidence, and low-stability metadata in JSONB while promoting operationally searched lifecycle fields to typed columns. |
| Integration and handoff | Exchange not yet specified with Billing, Payments, Account Operations, Usage/Charging, and external payment gateways for bill presentment, payment authorization, allocation, payment method token, prepay balance, usage summaries, and tax evidence., Customer 360... only through APIs, events, workflow tasks, governed projections, adapters, evidence packages, or certified data products. Show source owner, freshness, confidence, dependency state, retry status, blocked consumer, and completion evidence so the app does not create shadow mastership or direct cross-schema coupling. |
| Security, privacy, and compliance | Enforce RBAC/ABAC, tenant and residency boundaries, least privilege, separation of duties, masking, purpose limitation, retention, legal hold, export control, manual override expiry, immutable audit, and evidence chain of custody for Billing Payment And Usage. Sensitive customer, revenue, partner, security, network, credential, or regulatory evidence must be masked unless the persona has explicit operational purpose. |
| Tests and operations | Create unit, API contract, event replay/idempotency, workflow, integration, migration, data reconciliation, security/privacy, accessibility/localization, performance, dashboard, alert, and runbook tests for Billing Payment And Usage. Cover happy path, assisted path, automated path, exception path, bulk/project path, stale or duplicate input, downstream outage, policy denial, manual override, and reconciliation mismatch. Use the existing review scope - cross-feature journey resume, customer trust center, assisted digital handoff, source freshness, accessibility, privacy, and payment/support recovery. - as mandatory backlog and test evidence. |

Implementation notes:

- Treat Customer Self-Care App as the lifecycle owner for billing payment and usage record; referenced data such as not yet specified must remain references, snapshots, projections, evidence packages, or consumer acknowledgements unless the source file explicitly gives this app mastership.
- Make TMF alignment visible in every story: use named TMF resources where they fit, document non-TMF extension APIs with OpenAPI, and keep extension payloads compatible with TMF-style identifiers, lifecycle state, related entities, pagination, errors, and event envelopes.
- Build UI and API behavior around decision evidence, not only CRUD: surface the permitted next actions, policy decision, state reason, owner, SLA/OLA timer, blocked dependency, retry or compensation path, and closure proof.
- Add development tasks for route/page/component work, command/query handlers, DTO validation, entity/repository/migration changes, outbox/event contracts, projection refresh, privacy/security checks, and operational dashboards.
- Definition-of-done evidence must show downstream consumers can use published state through APIs, events, projections, workflow tasks, or certified data products without direct database reads or manual spreadsheet reconciliation.

## Definition Of Done

1. Product owner confirms the Billing Payment And Usage feature supports the named customer, enterprise admin, care agent, digital product owner, accessibility/localization owner, and security/privacy officer jobs.
2. Architecture owner confirms the Billing Payment And Usage feature uses TMF-aligned source APIs, documented extension APIs, private self-care storage, events, idempotency, and ODA component boundaries.
3. QA owner confirms acceptance criteria, negative scenarios, telecom edge cases, contract tests, accessibility/localization tests, and resilience tests are automated or explicitly evidenced.
4. Operations owner confirms dashboards, alerts, runbooks, retry/DLQ handling, exception queues, and ownership handoffs are live for Billing Payment And Usage.
5. Data steward confirms source-app mastership, projection lineage, retention, consent, legal hold, and data residency controls for Billing Payment And Usage.
6. Compliance and security owners confirm audit evidence, masking, OAuth scopes, delegated access, fraud/privacy controls, and regulated customer communications for Billing Payment And Usage.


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
- Historical path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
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

- AC1 (AC-billing-payment-and-usage-01): Given a customer opens the current bill, when bill details are displayed, then the app shows bill ID, billing account, due date, charges, taxes, adjustments, payment status, downloadable evidence, and source timestamp from billing.
- AC2 (AC-billing-payment-and-usage-02): Given a customer submits a card payment, when the payment provider returns authorization, then the app records payment intent correlation, masks token details, updates the billing projection, and handles pending allocation status without marking bill paid prematurely.
- AC3 (AC-billing-payment-and-usage-03): Given an enterprise admin exports usage for a cost center, when the admin selects the reporting period, then the app validates delegated billing and usage rights, applies masking rules, and exports only authorized product and account usage summaries.
- AC4 (AC-billing-payment-and-usage-04): Given a roaming usage spike triggers bill shock risk, when usage data crosses the threshold, then the app sends a preference-aware alert, shows remaining allowance, and offers add-on, cap, or care handoff actions.
- AC5 (AC-billing-payment-and-usage-05): Given a payment fails because the gateway is unavailable, when the customer returns to the payment page, then the app preserves non-sensitive payment context, avoids duplicate captures, and shows retry, alternate method, or assisted-care options.
- AC6 (AC-billing-payment-and-usage-06): Given a vulnerable customer flag applies to collections treatment, when the customer opens the balance page, then the app shows approved payment support options and suppresses incompatible dunning or restriction actions.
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
