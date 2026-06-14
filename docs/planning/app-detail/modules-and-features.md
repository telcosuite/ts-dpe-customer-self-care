# Customer Self-Care App Modules And Features

Reviewed: 2026-06-06

This document expands each app module into feature-level planning guidance. It should be used to create epics, stories, API contracts, event contracts, screens, permissions, and test cases.

Source overview: [customer-self-care.md](../customer-self-care.md)

## App-Level Feature Principles

- Every feature must have an owning module and an owning app API.
- UI actions must call app APIs rather than writing directly to shared data stores.
- Cross-app reads should use APIs, subscribed events, governed projections, or data products.
- Each module should expose enough lifecycle state for operations, audit, automation, and customer/partner visibility.
- Feature design must include happy path, exception path, audit path, and reporting path.

## App Data Ownership Context

Owns customer experience state, digital session state, UI configuration, customer-entered draft actions, and self-care telemetry. Core customer, product, order, bill, payment, usage, appointment, shipment, and ticket records are mastered by BSS/OSS apps.

## First Release Context

Deliver secure access, product/service view, order tracking, bills/payments/usage, trouble ticket, and simple buy/change flows. Add business admin depth, personalization, and proactive service recovery later.

## Module 1: Customer Profile And Access

Anchor: `customer-profile-and-access`

### Capability Intent

Manage profile, contacts, preferences, privacy consent, identity, delegated access, business admins, roles, secure access, and links to account/product/order/billing/support functions.

### Primary Personas Supported

- Residential customer: manages personal services, payments, usage, orders, and support.
- Business customer admin: manages users, accounts, products, sites, orders, and tickets for an organization.
- Care deflection owner: designs digital flows that reduce assisted support.
- Digital product owner: manages self-care journeys and experience metrics.
- Accessibility/compliance user: ensures consent, privacy, and communication behavior follows policy.

### Feature Backlog Candidates

- Manage profile.
- Privacy consent.
- Delegated access.
- Business admins.
- Secure access.
- And links to account/product/order/billing/support functions.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for customer profile and access records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate customer profile and access changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for customer profile and access work. |
| API and event behavior | Expose command, query, and event contracts for customer profile and access so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Customer Profile And Access | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate customer profile and access state available through APIs |
| Handle Customer Profile And Access exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Customer Profile And Access performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF629](../../../../references/tmforum-open-apis/openapi-specs/TMF629_CustomerManagement), [TMF632](../../../../references/tmforum-open-apis/openapi-specs/TMF632_PartyManagement), [TMF720](../../../../references/tmforum-open-apis/openapi-specs/TMF720_DigitalIdentity), [TMF644](../../../../references/tmforum-open-apis/openapi-specs/TMF644_Privacy), [TMF672](../../../../references/tmforum-open-apis/openapi-specs/TMF672_UserRolesPermissions)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 2: Product And Service View

Anchor: `product-and-service-view`

### Capability Intent

Show active products, services, add-ons, devices, contracts, lifecycle state, health, and self-service actions such as upgrade, downgrade, add-on, move, suspend, resume, and disconnect.

### Primary Personas Supported

- Residential customer: manages personal services, payments, usage, orders, and support.
- Business customer admin: manages users, accounts, products, sites, orders, and tickets for an organization.
- Care deflection owner: designs digital flows that reduce assisted support.
- Digital product owner: manages self-care journeys and experience metrics.
- Accessibility/compliance user: ensures consent, privacy, and communication behavior follows policy.

### Feature Backlog Candidates

- Show active products.
- Lifecycle state.
- And self-service actions such as upgrade.
- And disconnect.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for product and service view records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate product and service view changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for product and service view work. |
| API and event behavior | Expose command, query, and event contracts for product and service view so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Product And Service View | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate product and service view state available through APIs |
| Handle Product And Service View exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Product And Service View performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF637](../../../../references/tmforum-open-apis/openapi-specs/TMF637_ProductInventory), [TMF638](../../../../references/tmforum-open-apis/openapi-specs/TMF638_ServiceInventory), [TMF620](../../../../references/tmforum-open-apis/openapi-specs/TMF620_ProductCatalog)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 3: Digital Sales And Change

Anchor: `digital-sales-and-change`

### Capability Intent

Provide browse, eligibility, recommendation, configure, quote, cart, checkout, serviceability, installation options, appointment choices, and order estimate flows.

### Primary Personas Supported

- Residential customer: manages personal services, payments, usage, orders, and support.
- Business customer admin: manages users, accounts, products, sites, orders, and tickets for an organization.
- Care deflection owner: designs digital flows that reduce assisted support.
- Digital product owner: manages self-care journeys and experience metrics.
- Accessibility/compliance user: ensures consent, privacy, and communication behavior follows policy.

### Feature Backlog Candidates

- Provide browse.
- Recommendation.
- Serviceability.
- Installation options.
- Appointment choices.
- And order estimate flows.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for digital sales and change records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate digital sales and change changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for digital sales and change work. |
| API and event behavior | Expose command, query, and event contracts for digital sales and change so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Digital Sales And Change | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate digital sales and change state available through APIs |
| Handle Digital Sales And Change exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Digital Sales And Change performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF679](../../../../references/tmforum-open-apis/openapi-specs/TMF679_ProductOfferingQualification), [TMF645](../../../../references/tmforum-open-apis/openapi-specs/TMF645_ServiceQualification), [TMF680](../../../../references/tmforum-open-apis/openapi-specs/TMF680_Recommendation), [TMF648](../../../../references/tmforum-open-apis/openapi-specs/TMF648_QuoteManagement), [TMF663](../../../../references/tmforum-open-apis/openapi-specs/TMF663_ShoppingCart), [TMF622](../../../../references/tmforum-open-apis/openapi-specs/TMF622_ProductOrder)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 4: Order And Appointment Tracking

Anchor: `order-and-appointment-tracking`

### Capability Intent

Show order milestones, due dates, field appointments, shipment state, customer actions required, delay/jeopardy, activation, completion, reschedule, cancellation request, and installation instructions.

### Primary Personas Supported

- Residential customer: manages personal services, payments, usage, orders, and support.
- Business customer admin: manages users, accounts, products, sites, orders, and tickets for an organization.
- Care deflection owner: designs digital flows that reduce assisted support.
- Digital product owner: manages self-care journeys and experience metrics.
- Accessibility/compliance user: ensures consent, privacy, and communication behavior follows policy.

### Feature Backlog Candidates

- Show order milestones.
- Field appointments.
- Shipment state.
- Customer actions required.
- Delay/jeopardy.
- Cancellation request.
- And installation instructions.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for order and appointment tracking records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate order and appointment tracking changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for order and appointment tracking work. |
| API and event behavior | Expose command, query, and event contracts for order and appointment tracking so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Order And Appointment Tracking | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate order and appointment tracking state available through APIs |
| Handle Order And Appointment Tracking exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Order And Appointment Tracking performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF622](../../../../references/tmforum-open-apis/openapi-specs/TMF622_ProductOrder), [TMF646](../../../../references/tmforum-open-apis/openapi-specs/TMF646_AppointmentManagement), [TMF700](../../../../references/tmforum-open-apis/openapi-specs/TMF700_ShippingOrder), [TMF684](../../../../references/tmforum-open-apis/openapi-specs/TMF684_ShipmentTracking), [TMF681](../../../../references/tmforum-open-apis/openapi-specs/TMF681_Communication)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 5: Billing, Payment, And Usage

Anchor: `billing-payment-and-usage`

### Capability Intent

Show bills, balances, due dates, payment history, usage, prepay balance, payment methods, one-time payment, auto-pay, top-up, bill download, bill explanation, failed payment handling, and usage alerts.

### Primary Personas Supported

- Residential customer: manages personal services, payments, usage, orders, and support.
- Business customer admin: manages users, accounts, products, sites, orders, and tickets for an organization.
- Care deflection owner: designs digital flows that reduce assisted support.
- Digital product owner: manages self-care journeys and experience metrics.
- Accessibility/compliance user: ensures consent, privacy, and communication behavior follows policy.

### Feature Backlog Candidates

- Payment history.
- Prepay balance.
- Payment methods.
- One-time payment.
- Bill download.
- Bill explanation.
- Failed payment handling.
- And usage alerts.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for billing, payment, and usage records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate billing, payment, and usage changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for billing, payment, and usage work. |
| API and event behavior | Expose command, query, and event contracts for billing, payment, and usage so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Billing, Payment, And Usage | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate billing, payment, and usage state available through APIs |
| Handle Billing, Payment, And Usage exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Billing, Payment, And Usage performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF678](../../../../references/tmforum-open-apis/openapi-specs/TMF678_CustomerBill), [TMF676](../../../../references/tmforum-open-apis/openapi-specs/TMF676_PaymentManagement), [TMF670](../../../../references/tmforum-open-apis/openapi-specs/TMF670_PaymentMethods), [TMF654](../../../../references/tmforum-open-apis/openapi-specs/TMF654_PrepayBalanceManagement), [TMF677](../../../../references/tmforum-open-apis/openapi-specs/TMF677_UsageConsumption)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 6: Support And Trouble Ticket

Anchor: `support-and-trouble-ticket`

### Capability Intent

Raise, view, update, and close tickets. Provide guided diagnostics, self-tests, outage awareness, service status, appointment scheduling, escalation, communications, and links to products/services/incidents.

### Primary Personas Supported

- Residential customer: manages personal services, payments, usage, orders, and support.
- Business customer admin: manages users, accounts, products, sites, orders, and tickets for an organization.
- Care deflection owner: designs digital flows that reduce assisted support.
- Digital product owner: manages self-care journeys and experience metrics.
- Accessibility/compliance user: ensures consent, privacy, and communication behavior follows policy.

### Feature Backlog Candidates

- And close tickets.
- Provide guided diagnostics.
- Outage awareness.
- Service status.
- Appointment scheduling.
- Communications.
- And links to products/services/incidents.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for support and trouble ticket records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate support and trouble ticket changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for support and trouble ticket work. |
| API and event behavior | Expose command, query, and event contracts for support and trouble ticket so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Support And Trouble Ticket | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate support and trouble ticket state available through APIs |
| Handle Support And Trouble Ticket exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Support And Trouble Ticket performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF621](../../../../references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket), [TMF653](../../../../references/tmforum-open-apis/openapi-specs/TMF653_ServiceTestManagement), [TMF656](../../../../references/tmforum-open-apis/openapi-specs/TMF656_ServiceProblemManagement), [TMF724](../../../../references/tmforum-open-apis/openapi-specs/TMF724_IncidentManagement), [TMF681](../../../../references/tmforum-open-apis/openapi-specs/TMF681_Communication)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.


## Critical Feature Review Enhancements (2026-06-14)

### Critical Assessment

The detailed customer self-care feature specs are strong, but the app-level build guidance must make the complete customer job explicit. This app should not become a shadow master for customer, product, order, billing, inventory, appointment, payment, trouble ticket, incident, privacy, or identity data. It must own digital session state, journey resume state, customer-entered drafts, submitted-action references, source freshness, customer-facing evidence, and experience telemetry.

### Enhancements To Add

- Add cross-feature journey orchestration for sales, order, appointment, activation, billing, payment, usage, support, outage, compensation, privacy, MACD, device/SIM/eSIM, and enterprise admin recovery journeys.
- Add customer trust center views for active sessions, trusted devices, delegated access, consent, privacy requests, fraud locks, notification preferences, and recent sensitive account actions.
- Add source freshness and correction routing to every projected customer view, including source app, source ID, last refresh, confidence, blocked actions, and escalation route.
- Add assisted digital handoff so care agents can receive customer-consented session context, attempted actions, validation failures, screenshots/evidence references, and next-best resolution steps.
- Add idempotent draft and submission controls that prevent duplicate orders, payments, tickets, claims, privacy requests, and MACD actions after timeout, retry, refresh, or channel switch.
- Add accessibility, localization, vulnerable-customer, payment masking, consent, fraud step-up, rate-limit, and delegated-admin controls as acceptance gates for release.

### Required Screens

- Customer home and service summary with products, services, orders, appointments, bills, usage, tickets, outages, maintenance, privacy status, and source freshness.
- Journey resume center showing saved drafts, submitted actions, downstream authoritative IDs, current state, blocked dependencies, and next action.
- Customer trust center with sessions, devices, delegated users, identity recovery, fraud alerts, consent, privacy requests, and notification preferences.
- Assisted handoff view for care with consented context, failed validations, customer-visible messages, evidence links, and recovery actions.
- Self-care operations dashboard with completion rate, fallback-to-care reasons, stale projection counts, accessibility failures, payment recovery, ticket deflection, and outage communication effectiveness.

### Open-Source Decision Points

- Journey orchestration: start with Spring Boot and PostgreSQL draft/submission state; ask before adding a workflow engine.
- Identity/federation: integrate with the platform IAM baseline; ask before adding Keycloak or another open-source identity product at this app layer.
- Search/help content: start with PostgreSQL and app-managed content; ask before adding OpenSearch or CMS tooling.
- Evidence storage: keep metadata in PostgreSQL; ask before adding MinIO for large customer evidence packs.

### API/Event/Data Additions

APIs should cover journey start/resume/complete, draft save/submit/cancel, submitted-action lookup, source-freshness refresh, trust-center query, consented handoff, fraud-step-up challenge, payment retry, compensation claim, and privacy request tracking.

Events should include `SelfCareJourneyStarted`, `SelfCareJourneyResumed`, `SelfCareJourneyCompleted`, `SelfCareDraftSubmitted`, `SubmittedActionLinked`, `SelfCareSourceProjectionStale`, `AssistedDigitalHandoffRequested`, `CustomerTrustEventRecorded`, `PaymentRecoveryStarted`, `CompensationRequested`, and `PrivacyRequestTracked`.

Customer Self-Care masters only digital session, draft, submitted-reference, projection metadata, trust-center experience state, and telemetry records. Authoritative customer, identity, consent, product, order, bill, payment, usage, ticket, outage, incident, appointment, shipment, inventory, and privacy records remain mastered by their owning apps.

### First Release Scope

Include secure access, customer/service summary, journey resume, basic trust center, digital sales/change, order/appointment tracking, billing/payment/usage, trouble ticket, source freshness, idempotent submission, and assisted handoff. Defer advanced personalization, experimentation, and AI guidance until the core self-care operating loop is reliable.
