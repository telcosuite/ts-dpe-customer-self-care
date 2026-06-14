# Customer Self-Care App Feature Specifications

Reviewed: 2026-06-07

This folder contains detailed feature specifications for Customer Self-Care digital lifecycle capabilities. The specs make the self-care app responsible for customer-facing session state, drafts, projections, telemetry, status explanations, and recovery evidence while BSS, OSS, IAM, billing, usage, payment, inventory, fulfillment, assurance, and compliance apps retain their mastership boundaries.

Parent app: [Customer Self-Care App](../README.md)

## Feature Specification Index

| Feature specification | Intent | Core handoffs | Priority |
| --- | --- | --- | --- |
| [Customer Profile And Access](customer-profile-and-access.md) | Give a residential customer, enterprise admin, care agent, and security officer a governed self-care access surface for customer profile, contact preference, digital identity link, delegated account role, and privacy consent context. | TMF629, TMF632, TMF720, TMF644 plus Customer Self-Care draft, event, notification, and telemetry handoffs. | High |
| [Product And Service View](product-and-service-view.md) | Give a residential customer, enterprise admin, care agent, and digital product owner a reliable self-care projection of installed products, active services, add-ons, devices, contracts, lifecycle states, service health, and allowed self-service actions. | TMF637, TMF638, TMF620 plus Customer Self-Care draft, event, notification, and telemetry handoffs. | Critical |
| [Digital Sales And Change](digital-sales-and-change.md) | Give a residential customer, enterprise admin, digital product owner, and care agent a self-care lead-to-order path for browsing offers, checking product and service qualification, receiving recommendations, configuring quote options, building a shopping cart, selecting appointment or delivery choices, and submitting a product order. | TMF679, TMF645, TMF680, TMF648 plus Customer Self-Care draft, event, notification, and telemetry handoffs. | Critical |
| [Order And Appointment Tracking](order-and-appointment-tracking.md) | Give a residential customer, enterprise admin, care agent, and digital product owner a transparent self-care projection of product order milestones, service/resource execution status, field appointments, shipment state, customer actions required, jeopardy, delay, activation, and completion evidence. | TMF622, TMF646, TMF700, TMF684 plus Customer Self-Care draft, event, notification, and telemetry handoffs. | Critical |
| [Billing Payment And Usage](billing-payment-and-usage.md) | Give a residential customer, enterprise admin, care agent, and partner-facing support user a governed self-care view of bills, balances, due dates, payment history, usage, prepay balance, payment methods, one-time payment, auto-pay, top-up, bill download, bill explanation, failed payment recovery, and usage alerts. | TMF678, TMF676, TMF670, TMF654 plus Customer Self-Care draft, event, notification, and telemetry handoffs. | Critical |
| [Support And Trouble Ticket](support-and-trouble-ticket.md) | Give a residential customer, enterprise admin, care agent, component operator, and digital product owner a self-care trouble-to-resolve path for guided diagnostics, service tests, outage awareness, ticket creation, ticket updates, appointment scheduling, escalation, and closure confirmation. | TMF621, TMF653, TMF656, TMF724 plus Customer Self-Care draft, event, notification, and telemetry handoffs. | Critical |
| [MACD Self-Service And Order Change](macd-self-service-and-order-change.md) | Give a residential customer, enterprise admin, care agent, billing specialist, and fulfillment operator a governed self-care path for move, add, change, upgrade, downgrade, suspend, resume, disconnect, cancel, and revise product orders. | TMF679, TMF645, TMF648, TMF663 plus Customer Self-Care draft, event, notification, and telemetry handoffs. | Critical |
| [Device SIM eSIM Return And Warranty Self-Service](device-sim-esim-return-and-warranty-self-service.md) | Give a residential customer, enterprise admin, care agent, fraud analyst, and logistics operator a self-care lifecycle for SIM/eSIM swap, eSIM recovery, lost/stolen device, device unlock, warranty claim, RMA, replacement shipment, return, refurbishment evidence, and cooling-off cancellation. | TMF637, TMF638, TMF639, TMF640 plus Customer Self-Care draft, event, notification, and telemetry handoffs. | Critical |
| [Outage Maintenance Compensation And Privacy Center](outage-maintenance-compensation-and-privacy-center.md) | Give a residential customer, enterprise admin, care agent, compliance officer, and digital product owner a self-care center for outage status, planned maintenance, restoration ETA, impact evidence, compensation claim, SLA credit handoff, notification preferences, consent, data subject request, and privacy request tracking. | TMF724, TMF655, TMF657, TMF681 plus Customer Self-Care draft, event, notification, and telemetry handoffs. | Critical |
| [Enterprise Admin Identity Recovery And Fraud Alert](enterprise-admin-identity-recovery-and-fraud-alert.md) | Give an enterprise admin, security officer, care agent, fraud analyst, and compliance officer a self-care and assisted recovery path for delegated administrator recovery, suspicious activity alerts, fraud lock, account takeover response, step-up verification, and secure access restoration. | TMF720, TMF672, TMF629, TMF632 plus Customer Self-Care draft, event, notification, and telemetry handoffs. | Critical |

## How To Use These Feature Specs

- Use the Customer Self-Care feature specs as the delivery source for digital self-service epics, API contracts, event contracts, telemetry, journey recovery, accessibility, and compliance controls.
- Confirm every customer-facing action has a source-domain owner, a self-care draft or projection owner, a correlation ID, a retry path, notification behavior, and audit evidence before implementation starts.
- Keep Customer Self-Care writes inside its private logical database for sessions, drafts, projection metadata, evidence links, preference overlays, and telemetry; submit domain changes only through owning BSS/OSS/platform APIs.

## Feature Detail Review Alignment (2026-06-14)

Source: [Suite Feature Detail Review](../../feature-detail-review.md) and [Critical Feature Review Enhancements](../modules-and-features.md#critical-feature-review-enhancements-2026-06-14).

The 2026-06-14 review upgrades this app feature set with required scope: cross-feature journey resume, customer trust center, assisted digital handoff, source freshness, accessibility, privacy, and payment/support recovery.

Apply this scope when refining the feature specifications in this folder:

- Add or update epics, stories, UI workbenches, APIs, events, app-owned data fields, DDL gaps, test cases, observability, runbooks, and definition-of-done evidence for the review scope.
- Preserve the app data ownership boundary. Cross-app access must use APIs, events, workflow tasks, governed projections, or certified data products rather than direct database sharing.
- If this scope needs technology beyond Angular, Spring Boot, PostgreSQL, and PrimeNG, offer open-source options with pros, cons, and a recommendation before implementation.
