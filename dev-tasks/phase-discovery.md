# Customer Self-Care Phase Discovery

## App Identity

| Field | Value |
| --- | --- |
| Suite | Digital, Partner, And Ecosystem |
| App | Customer Self-Care |
| App slug | `customer-self-care` |
| Implementation repo | `ts-dpe-customer-self-care` |
| Database | `ts_digital_partner_ecosystem` |
| Schema | `customer_self_care` |
| APIs | TMF629, TMF632, TMF720, TMF644, TMF672, TMF637, TMF638, TMF620, TMF679, TMF645, TMF680, TMF648, TMF663, TMF622, TMF646, TMF700, TMF684, TMF681, TMF678, TMF676, TMF670, TMF654, TMF677, TMF621, TMF653, TMF656, TMF724, TMF639, TMF640, TMF655, TMF657 |
| Generated date | 2026-06-17 |
| Phase/task signature | 6 phases / P01=14, P02=5, P03=3, P04=5, P05=5, P06=7 |

Phase count decision: 6 phases are evidence-derived from the current app-repo state, P01 runtime bootstrap requirements, and 10 build-ready feature files grouped by lifecycle, UI/API/data/event ownership, integration risk, and release gates.

Repeated skeleton audit: Evidence-derived and accepted for this app. Even when another app shares a phase/task-count signature, this discovery file cites this app's feature files, phase files, current repo state, and split/merge decisions; regenerate and split or merge phases if those inputs change.

## Input Evidence Inventory

| Evidence | Link | Status |
| --- | --- | --- |
| App implementation usage | [../implementation-file-usage.md](../implementation-file-usage.md) | Present |
| App README | [../README.md](../README.md) | Present |
| Modules and features | [../modules-and-features.md](../modules-and-features.md) | Present |
| Personas and journeys | [../personas-and-user-journeys.md](../personas-and-user-journeys.md) | Present |
| Suite data model | [../../data-model.md](../../data-model.md) | Present |
| Suite tech/UI guidance | [../../tech-and-ui-guidance.md](../../tech-and-ui-guidance.md) | Present |
| Suite implementation guide | [../../implementation-file-usage-guide.md](../../implementation-file-usage-guide.md) | Present |
| Repository strategy | [../../../../repository-strategy.md](../../../../repository-strategy.md) | Present |
| Feature: Billing Payment And Usage | [../features/billing-payment-and-usage.md](../features/billing-payment-and-usage.md) | Present |
| Feature: Customer Profile And Access | [../features/customer-profile-and-access.md](../features/customer-profile-and-access.md) | Present |
| Feature: Device SIM eSIM Return And Warranty Self-Service | [../features/device-sim-esim-return-and-warranty-self-service.md](../features/device-sim-esim-return-and-warranty-self-service.md) | Present |
| Feature: Digital Sales And Change | [../features/digital-sales-and-change.md](../features/digital-sales-and-change.md) | Present |
| Feature: Enterprise Admin Identity Recovery And Fraud Alert | [../features/enterprise-admin-identity-recovery-and-fraud-alert.md](../features/enterprise-admin-identity-recovery-and-fraud-alert.md) | Present |
| Feature: MACD Self-Service And Order Change | [../features/macd-self-service-and-order-change.md](../features/macd-self-service-and-order-change.md) | Present |
| Feature: Order And Appointment Tracking | [../features/order-and-appointment-tracking.md](../features/order-and-appointment-tracking.md) | Present |
| Feature: Outage Maintenance Compensation And Privacy Center | [../features/outage-maintenance-compensation-and-privacy-center.md](../features/outage-maintenance-compensation-and-privacy-center.md) | Present |
| Feature: Product And Service View | [../features/product-and-service-view.md](../features/product-and-service-view.md) | Present |
| Feature: Support And Trouble Ticket | [../features/support-and-trouble-ticket.md](../features/support-and-trouble-ticket.md) | Present |

## App Repository Current State Inventory

| Marker | Value |
| --- | --- |
| Repo exists | Yes |
| Runnable frontend: | No |
| Runnable backend: | No |
| App-specific migrations: | Yes |
| OpenAPI contract | Yes |
| Event contracts | Yes |
| Deployment skeleton | Yes |
| CI workflow | No |
| Current implementation conclusion: | Keep the zero-to-one foundation explicit until runnable frontend, backend, migrations, contracts, CI, deployment, and proof-slice evidence are all present in `ts-dpe-customer-self-care`. |

## Feature/Module Cluster Analysis

| Feature | Feature ID | Source detail carried into tasks | Implementing task IDs | Phase |
| --- | --- | --- | --- | --- |
| [Billing Payment And Usage](../features/billing-payment-and-usage.md) | F-customer-self-care-001 |  | DT-05-customer-self-care-P05-T003, DT-05-customer-self-care-P05-T004, DT-05-customer-self-care-P05-T005 | P05 - Order Tracking, Billing, And Usage Self-Service |
| [Customer Profile And Access](../features/customer-profile-and-access.md) | F-customer-self-care-001 |  | DT-05-customer-self-care-P02-T001, DT-05-customer-self-care-P02-T002, DT-05-customer-self-care-P02-T005 | P02 - Customer Profile, Access, And Identity Recovery |
| [Device SIM eSIM Return And Warranty Self-Service](../features/device-sim-esim-return-and-warranty-self-service.md) | F-customer-self-care-001 |  | DT-05-customer-self-care-P06-T003, DT-05-customer-self-care-P06-T004, DT-05-customer-self-care-P06-T007 | P06 - Support, Device Lifecycle, Outage, And Privacy Center |
| [Digital Sales And Change](../features/digital-sales-and-change.md) | F-customer-self-care-001 |  | DT-05-customer-self-care-P04-T001, DT-05-customer-self-care-P04-T002, DT-05-customer-self-care-P04-T005 | P04 - Digital Sales, MACD, And Order Lifecycle Self-Service |
| [Enterprise Admin Identity Recovery And Fraud Alert](../features/enterprise-admin-identity-recovery-and-fraud-alert.md) | F-customer-self-care-001 |  | DT-05-customer-self-care-P02-T003, DT-05-customer-self-care-P02-T004, DT-05-customer-self-care-P02-T005 | P02 - Customer Profile, Access, And Identity Recovery |
| [MACD Self-Service And Order Change](../features/macd-self-service-and-order-change.md) | F-customer-self-care-001 |  | DT-05-customer-self-care-P04-T003, DT-05-customer-self-care-P04-T004, DT-05-customer-self-care-P04-T005 | P04 - Digital Sales, MACD, And Order Lifecycle Self-Service |
| [Order And Appointment Tracking](../features/order-and-appointment-tracking.md) | F-customer-self-care-001 |  | DT-05-customer-self-care-P05-T001, DT-05-customer-self-care-P05-T002, DT-05-customer-self-care-P05-T005 | P05 - Order Tracking, Billing, And Usage Self-Service |
| [Outage Maintenance Compensation And Privacy Center](../features/outage-maintenance-compensation-and-privacy-center.md) | F-customer-self-care-001 |  | DT-05-customer-self-care-P06-T005, DT-05-customer-self-care-P06-T006, DT-05-customer-self-care-P06-T007 | P06 - Support, Device Lifecycle, Outage, And Privacy Center |
| [Product And Service View](../features/product-and-service-view.md) | F-customer-self-care-001 |  | DT-05-customer-self-care-P03-T001, DT-05-customer-self-care-P03-T002, DT-05-customer-self-care-P03-T003 | P03 - Product And Service View Self-Care |
| [Support And Trouble Ticket](../features/support-and-trouble-ticket.md) | F-customer-self-care-001 |  | DT-05-customer-self-care-P06-T001, DT-05-customer-self-care-P06-T002, DT-05-customer-self-care-P06-T007 | P06 - Support, Device Lifecycle, Outage, And Privacy Center |

## Phase Decision Matrix

| Phase file | Task count | Evidence basis | Exit gate |
| --- | --- | --- | --- |
| [P01-from-scratch-app-foundation-and-delivery-runtime.md](P01-from-scratch-app-foundation-and-delivery-runtime.md) | 14 | The planning pack and local repo inspection do not prove a complete runnable implementation for `ts-dpe-customer-self-care`; this from-scratch foundation phase creates the app-root runtime, governance, contracts, data, CI, deployment, observability, and proof slice before feature delivery. | A clean checkout of `ts-dpe-customer-self-care` can run Angular and Spring Boot, apply `customer_self_care` migrations, validate contracts/events, run Docker Compose and Helm checks, and prove one UI/API/data/event slice. |
| [P02-customer-profile-access-and-identity-recovery.md](P02-customer-profile-access-and-identity-recovery.md) | 5 | Build the Customer Profile And Access, Enterprise Admin Identity Recovery And Fraud Alert capability cluster for Customer Self-Care, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Customer Self-Care can execute the Customer Profile And Access, Enterprise Admin Identity Recovery And Fraud Alert workflows through UI, API, `customer_self_care` persistence, outbox events, audit evidence, and release tests. |
| [P03-product-and-service-view-self-care.md](P03-product-and-service-view-self-care.md) | 3 | Build the Product And Service View capability cluster for Customer Self-Care, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Customer Self-Care can execute the Product And Service View workflows through UI, API, `customer_self_care` persistence, outbox events, audit evidence, and release tests. |
| [P04-digital-sales-macd-and-order-lifecycle-self-service.md](P04-digital-sales-macd-and-order-lifecycle-self-service.md) | 5 | Build the Digital Sales And Change, MACD Self-Service And Order Change capability cluster for Customer Self-Care, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Customer Self-Care can execute the Digital Sales And Change, MACD Self-Service And Order Change workflows through UI, API, `customer_self_care` persistence, outbox events, audit evidence, and release tests. |
| [P05-order-tracking-billing-and-usage-self-service.md](P05-order-tracking-billing-and-usage-self-service.md) | 5 | Build the Order And Appointment Tracking, Billing Payment And Usage capability cluster for Customer Self-Care, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Customer Self-Care can execute the Order And Appointment Tracking, Billing Payment And Usage workflows through UI, API, `customer_self_care` persistence, outbox events, audit evidence, and release tests. |
| [P06-support-device-lifecycle-outage-and-privacy-center.md](P06-support-device-lifecycle-outage-and-privacy-center.md) | 7 | Build the Support And Trouble Ticket, Device SIM eSIM Return And Warranty Self-Service, Outage Maintenance Compensation And Privacy Center capability cluster for Customer Self-Care, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Customer Self-Care can execute the Support And Trouble Ticket, Device SIM eSIM Return And Warranty Self-Service, Outage Maintenance Compensation And Privacy Center workflows through UI, API, `customer_self_care` persistence, outbox events, audit evidence, and release tests. |

## Split/Merge Decisions

- P01 remains the app-runtime foundation because the local repo inspection does not prove a complete runnable implementation for `ts-dpe-customer-self-care`.
- Feature phases are grouped from source `features/*.md` files by lifecycle ownership, UI workbench/API/data/event coupling, security/privacy controls, observability, and release-test needs.
- Every feature file appears in task `Source evidence`, the tracker coverage matrix, and this discovery artifact; tracker-only feature references are not accepted as coverage.
- Generic phase names from older task packs are retired by this refresh and replaced with feature-derived phase names.

## Validator and Regeneration Notes

- Run `python3 telcosuite-skills/skills/tmf-dev-task-planner/scripts/validate_dev_tasks.py --root ts-planning/planning/suite-details/05-digital-partner-ecosystem/customer-self-care --strict` after refresh.
- Re-run the mirror driver after validation so `ts-dpe-customer-self-care/dev-tasks/` remains byte-identical to the planning source.
- If a source feature changes, refresh this app pack and verify phase count, feature coverage, task detail quality, and mirror parity again.
