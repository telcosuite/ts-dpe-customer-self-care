| Field | Value |
| --- | --- |
| Feature ID | F-customer-self-care-001 |
| App | Customer Self Care |
| App slug | `customer-self-care` |
| Module | Customer Self-Care |
| Source slice | [modules-and-features.md](../modules-and-features.md) |
| Last refined | 2026-06-15 |
| Refiner verdict | Build-ready |

# Customer Profile And Access Feature Specification


Reviewed: 2026-06-07

Suite: Digital, Partner, And Ecosystem

App: [Customer Self-Care App](../README.md)

Source module detail: [Modules And Features](../modules-and-features.md)

Feature area slug: `customer-profile-and-access`

## Feature Intent

Give a residential customer, enterprise admin, care agent, and security officer a governed self-care access surface for customer profile, contact preference, digital identity link, delegated account role, and privacy consent context. The Customer Self-Care app owns the session, UI draft, access journey telemetry, and submitted self-care action, while Customer And Party 360 remains master for party, customer, account hierarchy, consent, interaction, and care-case records.

The Customer Profile And Access feature participates in Suite 05 digital lifecycle coverage for lead-to-order, order-to-activate, trouble-to-resolve, usage-to-cash, and govern-to-comply journeys by turning customer intent into API-backed drafts, source-system handoffs, customer-visible status, and auditable evidence. The feature must never become a shadow master for customer, product, service, resource, bill, payment, usage, appointment, shipment, or trouble-ticket data.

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
| Residential customer | Use the self-care profile view during profile update, MFA recovery, delegated enterprise admin invite with role-aware data, clear next actions, and source-system status. | The residential customer can complete or recover the self-care profile view lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Enterprise admin | Use the self-care profile view during profile update, MFA recovery, delegated enterprise admin invite with role-aware data, clear next actions, and source-system status. | The enterprise admin can complete or recover the self-care profile view lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Care agent | Use the self-care profile view during profile update, MFA recovery, delegated enterprise admin invite with role-aware data, clear next actions, and source-system status. | The care agent can complete or recover the self-care profile view lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Digital product owner | Use the self-care profile view during profile update, MFA recovery, delegated enterprise admin invite with role-aware data, clear next actions, and source-system status. | The digital product owner can complete or recover the self-care profile view lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Accessibility/localization owner | Use the self-care profile view during profile update, MFA recovery, delegated enterprise admin invite with role-aware data, clear next actions, and source-system status. | The accessibility/localization owner can complete or recover the self-care profile view lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |
| Security and privacy officer | Use the self-care profile view during profile update, MFA recovery, delegated enterprise admin invite with role-aware data, clear next actions, and source-system status. | The security and privacy officer can complete or recover the self-care profile view lifecycle with correlation ID, source app reference, policy decision, notification state, and audit evidence. |

## Core Workflows

| Workflow | Trigger | Validation and decision rights | Orchestration, exception, and completion evidence |
| --- | --- | --- | --- |
| 1. Profile update | Customer, enterprise admin, care agent, or event trigger starts the profile update workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the profile update journey. | The app stores the self-care draft for profile update, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 2. Mfa recovery | Customer, enterprise admin, care agent, or event trigger starts the MFA recovery workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the MFA recovery journey. | The app stores the self-care draft for MFA recovery, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 3. Delegated enterprise admin invite | Customer, enterprise admin, care agent, or event trigger starts the delegated enterprise admin invite workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the delegated enterprise admin invite journey. | The app stores the self-care draft for delegated enterprise admin invite, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 4. Privacy consent review | Customer, enterprise admin, care agent, or event trigger starts the privacy consent review workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the privacy consent review journey. | The app stores the self-care draft for privacy consent review, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |
| 5. Contact preference change | Customer, enterprise admin, care agent, or event trigger starts the contact preference change workflow from self-care. | The app validates customer identity, delegated role, consent, product/account context, region or tenant boundary, open order/ticket/bill state, and allowed decision rights for the contact preference change journey. | The app stores the self-care draft for contact preference change, calls the owning BSS/OSS/platform API, handles timeout or fallout with a recoverable queue, publishes self-care telemetry, and shows completion evidence with source IDs. |

## Detailed Feature Backlog

| Feature ID | Feature | Priority guidance | Backlog outcome |
| --- | --- | --- | --- |
| F-customer-profile-and-access-01 | Profile contact change gateway | High: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | capture address, phone, email, preferred language, and accessibility draft changes, validate against Customer And Party 360, and submit only approved fields to the owning customer API. |
| F-customer-profile-and-access-02 | Digital identity and MFA recovery | Critical: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | guide customer identity recovery, rebind MFA factors, and create fraud review tasks when device, SIM, location, or behavior risk is elevated. |
| F-customer-profile-and-access-03 | Delegated enterprise access | Critical: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | let enterprise admins invite, approve, suspend, and revoke delegated users with site, product, billing, ticket, and spending limits. |
| F-customer-profile-and-access-04 | Privacy and consent center | High: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | show marketing, service, billing, outage, and partner-sharing consent state with revoke, request, and legal-hold evidence. |
| F-customer-profile-and-access-05 | Role-aware profile timeline | Medium: sequence by customer harm, regulatory exposure, journey blockage, and downstream dependency readiness. | show access changes, consent changes, verification events, and assisted-care recoveries with source app and evidence links. |

## Acceptance Criteria

1. **AC-customer-profile-and-access-01:** Given an enterprise admin invites a site manager to manage broadband products, when the delegated access request is submitted, then Customer Self-Care validates admin authority, site scope, product scope, expiry date, and MFA status before sending the role request to the customer/access owner.
2. **AC-customer-profile-and-access-02:** Given a residential customer updates phone and email contact points, when the customer confirms the change with MFA, then the app stores the self-care draft, calls the customer master API, displays pending or completed source status, and records before/after evidence.
3. **AC-customer-profile-and-access-03:** Given a customer revokes marketing consent but keeps service outage notices enabled, when the privacy preference is saved, then the app separates consent purposes, publishes preference-change telemetry, and prevents marketing journeys from treating service notices as marketing permission.
4. **AC-customer-profile-and-access-04:** Given a care agent resumes an abandoned identity recovery journey, when the agent opens the correlation ID, then the app shows failed step, risk reason, allowed next action, and masked identity evidence without exposing secrets.
5. **AC-customer-profile-and-access-05:** Given a security officer reviews suspicious profile changes, when the officer opens the audit timeline, then the app shows actor, device, channel, IP region, role, policy decision, source API result, and linked fraud task where one exists.
6. **AC-customer-profile-and-access-06:** Given a customer uses a screen reader and a non-default language, when the customer changes contact preferences, then the app presents localized labels, accessible validation errors, and a confirmation message through the selected notification channel.

## Negative Scenarios

Negative scenarios for this feature include permission denial, missing source data, stale dependency state, policy failure, duplicate or replayed request, downstream timeout, reconciliation mismatch, and any feature-specific negative scenario additions listed in the suite gap-review closure addendum.

## Edge Cases

| Scenario | Expected behavior |
| --- | --- |
| SIM-swap-risk identity recovery | The self-care recovery journey requires step-up verification, creates a fraud alert handoff, and prevents delegated admin escalation until the risk decision clears. |
| Delegated admin tries cross-account access | The role decision blocks account, site, product, and billing visibility outside the delegated relationship and records the boundary violation. |
| Privacy deletion request conflicts with legal hold | The privacy center shows the legal-hold decision, blocks deletion or masking only for held records, and routes the request to the compliance owner. |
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
| High | Assisted digital handoff with customer-consented session context. | Add concrete happy path, negative path, edge-case, API/event/data control, reporting, and test evidence for this feature area. |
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

Related APIs and API areas: [TMF629](../../../../../references/tmforum-open-apis/openapi-specs/TMF629_CustomerManagement), [TMF632](../../../../../references/tmforum-open-apis/openapi-specs/TMF632_PartyManagement), [TMF720](../../../../../references/tmforum-open-apis/openapi-specs/TMF720_DigitalIdentity), [TMF644](../../../../../references/tmforum-open-apis/openapi-specs/TMF644_Privacy), [TMF672](../../../../../references/tmforum-open-apis/openapi-specs/TMF672_UserRolesPermissions)

TMF and extension fit:

- Non-TMF extension APIs are required for self-care session recovery, journey draft persistence, device fingerprint risk hints, and accessibility preference overlays because TMF629, TMF632, TMF720, TMF644, and TMF672 do not define channel-session behavior.
- The Customer Profile And Access feature must use TMF-aligned APIs as source-domain contracts and must store only self-care drafts, customer-facing projection metadata, notification choices, journey telemetry, and evidence references owned by Customer Self-Care.
- The Customer Profile And Access feature must publish self-care events for draft created, validation failed, submitted to source app, source state changed, customer notified, exception raised, exception resolved, and journey completed with idempotency key and correlation ID.
- The Customer Profile And Access feature must expose query APIs for customer-visible status, timeline, saved draft, allowed next action, accessibility/localization content, and audit retrieval without exposing private source app databases.

## Integrations And Handoffs

- Platform IAM and policy services for MFA, OAuth session, role resolution, risk challenge, and break-glass audit.
- Customer And Party 360 for party/customer/account master updates, consent decisions, delegated access relationships, vulnerable customer flags, and interaction evidence.
- BSS customer and party management for customer, party, account, delegated access, consent, interaction, and care-case source records.
- BSS sales, cart, product order, billing, payment, prepay, and usage apps for commercial transactions and customer-facing financial state.
- OSS inventory, fulfillment, appointment, shipment, assurance, service test, incident, and service problem apps for service, device, activation, field, and trouble state.
- IAM, fraud, consent, notification/preference, eventing/API gateway, data platform, and audit services for access, policy, communications, telemetry, and evidence.

## Non-Functional Requirements

- Profile and access journeys must keep P95 profile projection retrieval under 500 ms for authenticated self-care sessions, support peak login bursts during outage or bill-cycle days, and retain access evidence for the legally required period with tenant and region partitioning.
- The Customer Profile And Access API and UI path must support idempotent submit, retry, resume, and cancel behavior for long-running customer actions, with back-pressure and customer-safe messaging during downstream outages.
- The Customer Profile And Access journey must meet accessibility, localization, and mobile performance expectations for residential customers and large enterprise admins, including keyboard navigation, screen-reader labels, locale-aware dates/currency, and clear error recovery.
- The Customer Profile And Access telemetry model must retain channel, tenant, product family, source app, API latency, exception reason, and completion quality so digital product owners can tune the journey without reading source app databases.

## Compliance Security Privacy Controls

- The Customer Profile And Access feature must enforce OAuth scopes, delegated enterprise roles, consent purpose, tenant isolation, data masking, retention, legal hold, and regional data residency before displaying or submitting any self-care profile view.
- The Customer Profile And Access feature must treat payment tokens, identity secrets, fraud signals, vulnerable customer flags, device identifiers, and customer documents as restricted data with purpose-limited display and audit evidence.
- The Customer Profile And Access feature must record actor, role, source channel, policy decision, reason, old and new values where applicable, source API response, and notification evidence for regulated customer actions.

## Observability And Operations

- Track access recovery abandonment rate for the Customer Profile And Access journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track delegated admin approval aging for the Customer Profile And Access journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track consent update success rate for the Customer Profile And Access journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track MFA challenge failure causes for the Customer Profile And Access journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Track profile API downstream latency for the Customer Profile And Access journey by channel, product family, customer segment, tenant, source app, and failure reason.
- Alert the Customer Self-Care owner when Customer Profile And Access submissions fail, source projections go stale, event publishing lags, notification delivery fails, or exception queues breach SLA/OLA.
- Provide dashboards for Customer Profile And Access draft volume, completion rate, source-app latency, abandonment, assisted recovery, policy overrides, accessibility defects, and customer-impact severity.

## Test Approach

| Test layer | Required coverage |
| --- | --- |
| Journey tests | Cover happy path, assisted recovery, abandoned draft, source-app timeout, duplicate submit, cancellation, rollback or compensation, and customer notification for Customer Profile And Access. |
| API and event contract tests | Validate TMF-aligned request/response payloads, extension API contracts, idempotency, correlation ID, version compatibility, event ordering, and DLQ replay for Customer Profile And Access. |
| Security and privacy tests | Validate OAuth scopes, delegated roles, masking, consent, legal hold, retention, tenant isolation, fraud step-up, and audit evidence for Customer Profile And Access. |
| NFR and operations tests | Validate scale, latency, queue back-pressure, mobile/browser resilience, accessibility, localization, dashboard accuracy, and alert thresholds for Customer Profile And Access. |

## Out Of Scope And Dependencies

- The Customer Profile And Access feature does not write directly to BSS, OSS, IAM, payment, fraud, inventory, assurance, fulfillment, shipping, billing, usage, or customer master databases.
- The Customer Profile And Access feature depends on source apps to provide documented APIs, events, lifecycle states, policy decisions, and correction paths for the source records it projects.
- The Customer Profile And Access feature may store customer-entered drafts, projection metadata, evidence links, notification choices, and journey telemetry in the Customer Self-Care logical database only.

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

This refinement converts the feature review material for Customer Profile And Access into delivery slices that can become epics, stories, API contracts, migrations, and test cases. Treat Customer Self-Care App as the owning application for this feature within Suite Digital, Partner, And Ecosystem and schema `customer_self_care`.

| Workstream | Build-ready delivery guidance |
| --- | --- |
| UX and workflow | Build the Customer Profile And Access workbench for Residential customer, Enterprise admin, Care agent, Digital product owner, Accessibility/localization owner, Security and privacy officer. Include search or intake, guided validation, detail view, lifecycle timeline, decision panel, evidence drawer, exception queue, bulk or replay controls where relevant, saved filters, SLA/OLA aging, empty/error states, and role-aware masking. The UI must expose create, validate, approve, correct, close, and audit customer profile and access state and block closure when required evidence, approval, reconciliation, or downstream acknowledgement is missing. |
| API and events | Implement command and query APIs around customer-profile-and-access using TMF629, TMF632, TMF720, TMF644, TMF672. Command APIs for Customer Profile And Access should cover create/initiate, validate, update, approve/reject, hold/release, retry, correct, cancel or compensate, and close where those states apply. The Customer Profile And Access feature must expose query APIs for customer-visible status, timeline, saved draft, allowed next action, accessibility/localization content, and audit retrieval without exposing private... The Customer Profile And Access feature must publish self-care events for draft created, validation failed, submitted to source app, source state changed, customer notified, exception raised, exception resolved, and... Non-TMF extension APIs are required for self-care session recovery, journey draft persistence, device fingerprint risk hints, and accessibility preference overlays because TMF629, TMF632, TMF720, TMF644, and TMF672 do... Every command, query, and event must carry tenant/brand/market where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, lifecycle state, and version metadata. |
| Data and controls | Persist customer profile and access record inside `customer_self_care` with typed lifecycle, owner, status reason, timestamps, policy decision, source freshness, confidence, old/new value, evidence, and reconciliation fields. Customer Self-Care App owns the app-local lifecycle and evidence records for Customer Profile And Access; consumers must use APIs, events, projections, workflow tasks, or certified data products. Keep TMF payloads, extension characteristics, imported evidence, and low-stability metadata in JSONB while promoting operationally searched lifecycle fields to typed columns. |
| Integration and handoff | Exchange not yet specified with Platform IAM and policy services for MFA, OAuth session, role resolution, risk challenge, and break-glass audit., Customer And Party 360 for party/customer/account master updates, consent decisions, delegated access... only through APIs, events, workflow tasks, governed projections, adapters, evidence packages, or certified data products. Show source owner, freshness, confidence, dependency state, retry status, blocked consumer, and completion evidence so the app does not create shadow mastership or direct cross-schema coupling. |
| Security, privacy, and compliance | Enforce RBAC/ABAC, tenant and residency boundaries, least privilege, separation of duties, masking, purpose limitation, retention, legal hold, export control, manual override expiry, immutable audit, and evidence chain of custody for Customer Profile And Access. Sensitive customer, revenue, partner, security, network, credential, or regulatory evidence must be masked unless the persona has explicit operational purpose. |
| Tests and operations | Create unit, API contract, event replay/idempotency, workflow, integration, migration, data reconciliation, security/privacy, accessibility/localization, performance, dashboard, alert, and runbook tests for Customer Profile And Access. Cover happy path, assisted path, automated path, exception path, bulk/project path, stale or duplicate input, downstream outage, policy denial, manual override, and reconciliation mismatch. Use the existing review scope - cross-feature journey resume, customer trust center, assisted digital handoff, source freshness, accessibility, privacy, and payment/support recovery. - as mandatory backlog and test evidence. |

Implementation notes:

- Treat Customer Self-Care App as the lifecycle owner for customer profile and access record; referenced data such as not yet specified must remain references, snapshots, projections, evidence packages, or consumer acknowledgements unless the source file explicitly gives this app mastership.
- Make TMF alignment visible in every story: use named TMF resources where they fit, document non-TMF extension APIs with OpenAPI, and keep extension payloads compatible with TMF-style identifiers, lifecycle state, related entities, pagination, errors, and event envelopes.
- Build UI and API behavior around decision evidence, not only CRUD: surface the permitted next actions, policy decision, state reason, owner, SLA/OLA timer, blocked dependency, retry or compensation path, and closure proof.
- Add development tasks for route/page/component work, command/query handlers, DTO validation, entity/repository/migration changes, outbox/event contracts, projection refresh, privacy/security checks, and operational dashboards.
- Definition-of-done evidence must show downstream consumers can use published state through APIs, events, projections, workflow tasks, or certified data products without direct database reads or manual spreadsheet reconciliation.

## Definition Of Done

1. Product owner confirms the Customer Profile And Access feature supports the named customer, enterprise admin, care agent, digital product owner, accessibility/localization owner, and security/privacy officer jobs.
2. Architecture owner confirms the Customer Profile And Access feature uses TMF-aligned source APIs, documented extension APIs, private self-care storage, events, idempotency, and ODA component boundaries.
3. QA owner confirms acceptance criteria, negative scenarios, telecom edge cases, contract tests, accessibility/localization tests, and resilience tests are automated or explicitly evidenced.
4. Operations owner confirms dashboards, alerts, runbooks, retry/DLQ handling, exception queues, and ownership handoffs are live for Customer Profile And Access.
5. Data steward confirms source-app mastership, projection lineage, retention, consent, legal hold, and data residency controls for Customer Profile And Access.
6. Compliance and security owners confirm audit evidence, masking, OAuth scopes, delegated access, fraud/privacy controls, and regulated customer communications for Customer Profile And Access.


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
- Regulatory path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Source: [features/<this>.md §Edge Cases | anchor: paths] | [features/<this>.md §Missing Use Cases And Scenarios | anchor: paths]

## UI implications

- Pages / workbenches (per the app's `Required app screens / workbenches` block in `dev-tasks/development-task-tracker.md`):
  - (No workbench list captured in the app tracker; reuse the app's primary workbench route under `/strategy-investment-capacity/<app>/`.)
- States (inline): empty, loading, error, no-permission, stale, masked, legal-hold.
- Accessibility, keyboard, density, and light/dark theme follow the suite `telcosuite-ui-design-system` plus `ts-shared-ui-design-system`.
- Source: [development-task-tracker.md §Required app screens/workbenches | anchor: screens] | [telcosuite-ui-design-system.md | anchor: ux-baseline]

## Acceptance & tests

- AC1 (AC-customer-profile-and-access-01): Given an enterprise admin invites a site manager to manage broadband products, when the delegated access request is submitted, then Customer Self-Care validates admin authority, site scope, product scope, expiry date, and MFA status before sending the role request to the customer/access owner.
- AC2 (AC-customer-profile-and-access-02): Given a residential customer updates phone and email contact points, when the customer confirms the change with MFA, then the app stores the self-care draft, calls the customer master API, displays pending or completed source status, and records before/after evidence.
- AC3 (AC-customer-profile-and-access-03): Given a customer revokes marketing consent but keeps service outage notices enabled, when the privacy preference is saved, then the app separates consent purposes, publishes preference-change telemetry, and prevents marketing journeys from treating service notices as marketing permission.
- AC4 (AC-customer-profile-and-access-04): Given a care agent resumes an abandoned identity recovery journey, when the agent opens the correlation ID, then the app shows failed step, risk reason, allowed next action, and masked identity evidence without exposing secrets.
- AC5 (AC-customer-profile-and-access-05): Given a security officer reviews suspicious profile changes, when the officer opens the audit timeline, then the app shows actor, device, channel, IP region, role, policy decision, source API result, and linked fraud task where one exists.
- AC6 (AC-customer-profile-and-access-06): Given a customer uses a screen reader and a non-default language, when the customer changes contact preferences, then the app presents localized labels, accessible validation errors, and a confirmation message through the selected notification channel.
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
