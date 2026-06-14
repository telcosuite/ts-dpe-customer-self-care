# Customer Self-Care TMF API To DDL Review

Reviewed: 2026-06-14

Status: Complete for baseline app implementation. Endpoint-specific contract tests and final story-level field promotion still happen during build.

## Scope

This review covers `customer_self_care` in suite database `ts_digital_partner_ecosystem`. It uses the local TMF Open API reference set, the suite data model, the API-to-DDL traceability matrix, and the V001 starter DDL.

The review confirms that the app can move into implementation with a V002 typed DDL baseline while preserving full TMF payload compatibility through validated `tmf_payload`, typed common TMF columns, and normalized support tables.

## TMF API Baseline Selection

| TMF API | Local baseline spec | Resources/path roots reviewed | V001 table groups |
| --- | --- | --- | --- |
| TMF629 | `references/tmforum-open-apis/openapi-specs/TMF629_CustomerManagement/TMF629-Customer_Management-v5.0.1.oas.yaml` | `customer` | customer; segment and customer-impact snapshots |
| TMF632 | `references/tmforum-open-apis/openapi-specs/TMF632_PartyManagement/TMF632-Party_Management-v5.0.0.oas.yaml` | `individual`, `organization` | party; partner_profile_extension references |
| TMF720 | `references/tmforum-open-apis/openapi-specs/TMF720_DigitalIdentity/TMF720_Digital_Identity_Management_API_v4.0.0_swagger.json` | `digitalIdentity` | platform_user; customer_identity_link; developer_organization; developer_application |
| TMF644 | `references/tmforum-open-apis/openapi-specs/TMF644_Privacy/TMF644-Privacy-v5.0.0.oas.yaml` | `partyPrivacyAgreement`, `partyPrivacyProfile`, `partyPrivacyProfileSpecification` | consent; privacy_preference; retention_policy references in platform |
| TMF672 | `references/tmforum-open-apis/openapi-specs/TMF672_UserRolesPermissions/TMF672-User_Role_Permission_Management_API-v5.1.0.oas.yaml` | `checkPermission`, `permissionSet`, `permissionSpecification`, `permissionSpecificationSet` | tenant; environment; platform_user; platform_role; platform_permission; developer_application references |
| TMF637 | `references/tmforum-open-apis/openapi-specs/TMF637_ProductInventory/TMF637-ProductInventory-v5.0.0.oas.yaml` | `product` | installed_product_inventory; migration_decommissioning_state |
| TMF638 | `references/tmforum-open-apis/openapi-specs/TMF638_ServiceInventory/TMF638-Service_Inventory_Management-v5.0.0.oas.yaml` | `service` | service_inventory; topology_edge; topology_node; discovered_resource_staging |
| TMF620 | `references/tmforum-open-apis/openapi-specs/TMF620_ProductCatalog/TMF620-Product_Catalog_Management-v5.0.0.oas.yaml` | `category`, `exportJob`, `importJob`, `productCatalog`, `productOffering`, `productOfferingPrice`, `productSpecification` | product_specification; product_offering; product_bundle; marketplace_listing; partner_catalog_submission |
| TMF679 | `references/tmforum-open-apis/openapi-specs/TMF679_ProductOfferingQualification/TMF679-Product_Offering_Qualification-v5.0.0.oas.yaml` | `checkProductOfferingQualification`, `queryProductOfferingQualification` | offering_qualification; serviceability_decision references |
| TMF645 | `references/tmforum-open-apis/openapi-specs/TMF645_ServiceQualification/TMF645-Service_Qualification_Management-v5.0.0.oas.yaml` | `checkServiceQualification`, `queryServiceQualification` | serviceability_rule; serviceability_decision; offering_qualification references |
| TMF680 | `references/tmforum-open-apis/openapi-specs/TMF680_Recommendation/TMF680_Recommendation_Management_API_v4.0.0_swagger.json` | `queryProductRecommendation` | journey_definition; journey_state; treatment_decision; recommendation_usage; ai_model_governance references |
| TMF648 | `references/tmforum-open-apis/openapi-specs/TMF648_QuoteManagement/TMF648_Quote_Management_API_v4.0.0_swagger.json` | `quote` | quote; quote_item_snapshot |
| TMF663 | `references/tmforum-open-apis/openapi-specs/TMF663_ShoppingCart/TMF663-Shopping_Cart-v5.0.0.oas.yaml` | `shoppingCart` | shopping_cart; cart_item_snapshot; customer_draft_action references |
| TMF622 | `references/tmforum-open-apis/openapi-specs/TMF622_ProductOrder/TMF622-ProductOrdering-v5.0.0.oas.yaml` | `cancelProductOrder`, `productOrder` | product_order; product_order_item; order_decomposition_plan; customer_draft_action references |
| TMF646 | `references/tmforum-open-apis/openapi-specs/TMF646_AppointmentManagement/TMF646_Appointment_Management_API_v4.0.0_swagger.json` | `appointment`, `searchTimeSlot` | appointment; dispatch_plan |
| TMF700 | `references/tmforum-open-apis/openapi-specs/TMF700_ShippingOrder/TMF700-ShippingOrder-v4.0.0.swagger.json` | `shippingOrder` | shipping_order; vendor_work_package references |
| TMF684 | `references/tmforum-open-apis/openapi-specs/TMF684_ShipmentTracking/shipmentTracking_v10_Jan18_SwaggerValidatorPassed.json` | `TMF684` | tracking_event; shipping_order references |
| TMF681 | `references/tmforum-open-apis/openapi-specs/TMF681_Communication/TMF681_Communication_Management_API_v4.0.0_swagger.json` | `communicationMessage` | communication_record; notification_template; notification_delivery_attempt references |
| TMF678 | `references/tmforum-open-apis/openapi-specs/TMF678_CustomerBill/TMF678-CustomerBill-v5.0.0.oas.yaml` | `appliedCustomerBillingRate`, `billCycle`, `customerBill`, `customerBillOnDemand` | customer_bill; bill_item; billing_adjustment; revenue_margin_scenario references |
| TMF676 | `references/tmforum-open-apis/openapi-specs/TMF676_PaymentManagement/TMF676_Payment_Management_API_v4.0.0_swagger.json` | `payment`, `refund` | payment; payment_allocation; billing_adjustment references |
| TMF670 | `references/tmforum-open-apis/openapi-specs/TMF670_PaymentMethods/TMF670_Payment_Method_Management_API_v4.0.0_swagger.json` | `paymentMethod` | payment_method_reference |
| TMF654 | `references/tmforum-open-apis/openapi-specs/TMF654_PrepayBalanceManagement/TMF654_Prepay_Balance_Management_API_v4.0.0_swagger.json` | `accumulatedBalance`, `adjustBalance`, `balanceActionHistory`, `bucket`, `reserveBalance`, `topupBalance`, `transferBalance` | prepay_balance |
| TMF677 | `references/tmforum-open-apis/openapi-specs/TMF677_UsageConsumption/TMF677-Usage_Consumption-v5.1.0.oas.yaml` | `queryUsageConsumption`, `usageConsumptionReport` | consumption_summary; demand_signal_snapshot references |
| TMF621 | `references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket/TMF621-Trouble_Ticket-v5.0.1.oas.yaml` | `troubleTicket`, `troubleTicketSpecification` | trouble_ticket; service_problem; operational_incident; care_case references in BSS |
| TMF653 | `references/tmforum-open-apis/openapi-specs/TMF653_ServiceTestManagement/TMF653_Service_Test_Management_API_v4.2.0_swagger.json` | `serviceTest`, `serviceTestSpecification` | service_test_request; service_test_result |
| TMF656 | `references/tmforum-open-apis/openapi-specs/TMF656_ServiceProblemManagement/TMF656-Service_Problem_Management-v5.0.0.oas.yaml` | `problemAcknowledgement`, `problemGroup`, `problemUnacknowledgement`, `problemUngroup`, `serviceProblem`, `serviceProblemEventRecord` | service_problem; known_error |
| TMF724 | `references/tmforum-open-apis/openapi-specs/TMF724_IncidentManagement/TMF724_Incident_Management_API_v4.0.0_swagger.json` | `diagnoseIncident`, `incident`, `resolveIncident` | operational_incident; operational_command_center_session references |

## Current DDL Coverage

Current starter DDL is in `database/postgres/suites/ts_digital_partner_ecosystem/V001__create_app_schemas_and_starter_tables.sql` under schema `customer_self_care`.

| Current table | TMF purpose | V002 decision |
| --- | --- | --- |
| `customer_self_care.digital_session` | Starter table for Customer Self-Care; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_digital_partner_ecosystem/V003__refine_customer_self_care_tmf_core.sql` |
| `customer_self_care.selfcare_experience_state` | Starter table for Customer Self-Care; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_digital_partner_ecosystem/V003__refine_customer_self_care_tmf_core.sql` |
| `customer_self_care.customer_draft_action` | Starter table for Customer Self-Care; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_digital_partner_ecosystem/V003__refine_customer_self_care_tmf_core.sql` |
| `customer_self_care.submitted_action_reference` | Starter table for Customer Self-Care; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_digital_partner_ecosystem/V003__refine_customer_self_care_tmf_core.sql` |
| `customer_self_care.interaction_telemetry` | Starter table for Customer Self-Care; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_digital_partner_ecosystem/V003__refine_customer_self_care_tmf_core.sql` |
| `customer_self_care.portal_projection_cache` | Starter table for Customer Self-Care; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_digital_partner_ecosystem/V003__refine_customer_self_care_tmf_core.sql` |
| `customer_self_care.event_outbox` | App outbox for domain and TMF notification events. | Keep and refine through `database/postgres/suites/ts_digital_partner_ecosystem/V003__refine_customer_self_care_tmf_core.sql` |

## Resource To Table Decisions

| TMF API/resource | Master or anchor table | Path coverage | Promoted field candidates | Field handling strategy |
| --- | --- | --- | --- | --- |
| TMF629 `customer` | `customer_self_care.customer_draft_action` | `/customer`, `/customer/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF632 `individual` | `customer_self_care.digital_session` | `/individual`, `/individual/{id}` | `title`, `aristocraticTitle`, `generation`, `givenName`, `preferredGivenName`, `familyNamePrefix`, `familyName`, `legalName` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF632 `organization` | `customer_self_care.digital_session` | `/organization`, `/organization/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF720 `digitalIdentity` | `customer_self_care.digital_session` | `/digitalIdentity`, `/digitalIdentity/{id}` | `id`, `href`, `creationDate`, `lastUpdate`, `nickname`, `status`, `attachment`, `contactMedium` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF644 `partyPrivacyAgreement` | `customer_self_care.customer_draft_action` | `/partyPrivacyAgreement`, `/partyPrivacyAgreement/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF644 `partyPrivacyProfile` | `customer_self_care.customer_draft_action` | `/partyPrivacyProfile`, `/partyPrivacyProfile/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF644 `partyPrivacyProfileSpecification` | `customer_self_care.customer_draft_action` | `/partyPrivacyProfileSpecification`, `/partyPrivacyProfileSpecification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF672 `checkPermission` | `customer_self_care.digital_session` | `/checkPermission`, `/checkPermission/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF672 `permissionSet` | `customer_self_care.digital_session` | `/permissionSet`, `/permissionSet/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF672 `permissionSpecification` | `customer_self_care.digital_session` | `/permissionSpecification`, `/permissionSpecification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF672 `permissionSpecificationSet` | `customer_self_care.digital_session` | `/permissionSpecificationSet`, `/permissionSpecificationSet/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF637 `product` | `customer_self_care.digital_session` | `/product`, `/product/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF638 `service` | `customer_self_care.digital_session` | `/service`, `/service/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF620 `category` | `customer_self_care.digital_session` | `/category`, `/category/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF620 `exportJob` | `customer_self_care.digital_session` | `/exportJob`, `/exportJob/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF620 `importJob` | `customer_self_care.digital_session` | `/importJob`, `/importJob/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF620 `productCatalog` | `customer_self_care.digital_session` | `/productCatalog`, `/productCatalog/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF620 `productOffering` | `customer_self_care.digital_session` | `/productOffering`, `/productOffering/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF620 `productOfferingPrice` | `customer_self_care.digital_session` | `/productOfferingPrice`, `/productOfferingPrice/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF620 `productSpecification` | `customer_self_care.digital_session` | `/productSpecification`, `/productSpecification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF679 `checkProductOfferingQualification` | `customer_self_care.digital_session` | `/checkProductOfferingQualification`, `/checkProductOfferingQualification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF679 `queryProductOfferingQualification` | `customer_self_care.digital_session` | `/queryProductOfferingQualification`, `/queryProductOfferingQualification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF645 `checkServiceQualification` | `customer_self_care.digital_session` | `/checkServiceQualification`, `/checkServiceQualification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF645 `queryServiceQualification` | `customer_self_care.digital_session` | `/queryServiceQualification`, `/queryServiceQualification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF680 `queryProductRecommendation` | `customer_self_care.digital_session` | `/queryProductRecommendation`, `/queryProductRecommendation/{id}` | `id`, `href`, `description`, `instantSyncRecommendation`, `name`, `recommendationType`, `category`, `channel` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF648 `quote` | `customer_self_care.digital_session` | `/quote`, `/quote/{id}` | `id`, `href`, `category`, `description`, `effectiveQuoteCompletionDate`, `expectedFulfillmentStartDate`, `expectedQuoteCompletionDate`, `externalId` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF663 `shoppingCart` | `customer_self_care.customer_draft_action` | `/shoppingCart`, `/shoppingCart/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF622 `cancelProductOrder` | `customer_self_care.customer_draft_action` | `/cancelProductOrder`, `/cancelProductOrder/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF622 `productOrder` | `customer_self_care.customer_draft_action` | `/productOrder`, `/productOrder/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF646 `appointment` | `customer_self_care.digital_session` | `/appointment`, `/appointment/{id}` | `id`, `href`, `category`, `creationDate`, `description`, `externalId`, `lastUpdate`, `attachment` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF646 `searchTimeSlot` | `customer_self_care.digital_session` | `/searchTimeSlot`, `/searchTimeSlot/{id}` | `id`, `href`, `searchDate`, `searchResult`, `availableTimeSlot`, `relatedEntity`, `relatedParty`, `relatedPlace` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF700 `shippingOrder` | `customer_self_care.digital_session` | `/shippingOrder`, `/shippingOrder/{id}` | `id`, `href`, `creationDate`, `lastUpdateDate`, `status`, `note`, `placeFrom`, `placeTo` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF684 `TMF684` | `customer_self_care.digital_session` | Component/schema-level resource | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF681 `communicationMessage` | `customer_self_care.digital_session` | `/communicationMessage`, `/communicationMessage/{id}` | `id`, `href`, `content`, `description`, `logFlag`, `messageType`, `priority`, `scheduledSendTime` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF678 `appliedCustomerBillingRate` | `customer_self_care.customer_draft_action` | `/appliedCustomerBillingRate`, `/appliedCustomerBillingRate/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF678 `billCycle` | `customer_self_care.digital_session` | `/billCycle`, `/billCycle/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF678 `customerBill` | `customer_self_care.customer_draft_action` | `/customerBill`, `/customerBill/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF678 `customerBillOnDemand` | `customer_self_care.customer_draft_action` | `/customerBillOnDemand`, `/customerBillOnDemand/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF676 `payment` | `customer_self_care.digital_session` | `/payment`, `/payment/{id}` | `id`, `href`, `authorizationCode`, `correlatorId`, `description`, `name`, `paymentDate`, `status` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF676 `refund` | `customer_self_care.digital_session` | `/refund`, `/refund/{id}` | `id`, `href`, `authorizationCode`, `correlatorId`, `description`, `name`, `refundDate`, `status` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF670 `paymentMethod` | `customer_self_care.digital_session` | `/paymentMethod`, `/paymentMethod/{id}` | `name`, `description`, `isPreferred`, `authorizationCode`, `status`, `statusDate`, `statusReason`, `validFor` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF654 `accumulatedBalance` | `customer_self_care.digital_session` | `/accumulatedBalance`, `/accumulatedBalance/{id}` | `id`, `href`, `description`, `name`, `bucket`, `logicalResource`, `partyAccount`, `product` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF654 `adjustBalance` | `customer_self_care.digital_session` | `/adjustBalance`, `/adjustBalance/{id}` | `id`, `href`, `confirmationDate`, `description`, `reason`, `requestedDate`, `adjustType`, `amount` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF654 `balanceActionHistory` | `customer_self_care.customer_draft_action` | `/balanceActionHistory`, `/balanceActionHistory/{id}` | `id`, `href`, `confirmationDate`, `description`, `isAutoTopup`, `numberOfPeriods`, `reason`, `requestedDate` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF654 `bucket` | `customer_self_care.digital_session` | `/bucket`, `/bucket/{id}` | `id`, `href`, `confirmationDate`, `description`, `isShared`, `name`, `remainingValueName`, `requestedDate` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF654 `reserveBalance` | `customer_self_care.digital_session` | `/reserveBalance`, `/reserveBalance/{id}` | `id`, `href`, `confirmationDate`, `description`, `reason`, `requestedDate`, `amount`, `bucket` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF654 `topupBalance` | `customer_self_care.digital_session` | `/topupBalance`, `/topupBalance/{id}` | `id`, `href`, `confirmationDate`, `description`, `isAutoTopup`, `numberOfPeriods`, `reason`, `requestedDate` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF654 `transferBalance` | `customer_self_care.digital_session` | `/transferBalance`, `/transferBalance/{id}` | `id`, `href`, `confirmationDate`, `description`, `reason`, `requestedDate`, `amount`, `bucket` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF677 `queryUsageConsumption` | `customer_self_care.digital_session` | `/queryUsageConsumption`, `/queryUsageConsumption/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF677 `usageConsumptionReport` | `customer_self_care.digital_session` | `/usageConsumptionReport`, `/usageConsumptionReport/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF621 `troubleTicket` | `customer_self_care.digital_session` | `/troubleTicket`, `/troubleTicket/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF621 `troubleTicketSpecification` | `customer_self_care.digital_session` | `/troubleTicketSpecification`, `/troubleTicketSpecification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF653 `serviceTest` | `customer_self_care.digital_session` | `/serviceTest`, `/serviceTest/{id}` | `id`, `href`, `description`, `endDateTime`, `mode`, `name`, `startDateTime`, `state` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF653 `serviceTestSpecification` | `customer_self_care.digital_session` | `/serviceTestSpecification`, `/serviceTestSpecification/{id}` | `id`, `href`, `description`, `isBundle`, `lastUpdate`, `lifecycleStatus`, `name`, `version` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF656 `problemAcknowledgement` | `customer_self_care.digital_session` | `/problemAcknowledgement`, `/problemAcknowledgement/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF656 `problemGroup` | `customer_self_care.digital_session` | `/problemGroup`, `/problemGroup/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF656 `problemUnacknowledgement` | `customer_self_care.digital_session` | `/problemUnacknowledgement`, `/problemUnacknowledgement/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF656 `problemUngroup` | `customer_self_care.digital_session` | `/problemUngroup`, `/problemUngroup/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF656 `serviceProblem` | `customer_self_care.digital_session` | `/serviceProblem`, `/serviceProblem/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF656 `serviceProblemEventRecord` | `customer_self_care.event_outbox` | `/serviceProblemEventRecord`, `/serviceProblemEventRecord/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF724 `diagnoseIncident` | `customer_self_care.digital_session` | `/diagnoseIncident`, `/diagnoseIncident/{id}` | `id`, `href`, `ackTime`, `category`, `clearTime`, `domain`, `incidentDetail`, `incidentResolutionSuggestion` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF724 `incident` | `customer_self_care.digital_session` | `/incident`, `/incident/{id}` | `id`, `href`, `ackTime`, `category`, `clearTime`, `domain`, `incidentDetail`, `incidentResolutionSuggestion` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF724 `resolveIncident` | `customer_self_care.digital_session` | `/resolveIncident`, `/resolveIncident/{id}` | `id`, `href`, `ackTime`, `category`, `clearTime`, `domain`, `incidentDetail`, `incidentResolutionSuggestion` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |

## V002 DDL Refinement

Migration: `database/postgres/suites/ts_digital_partner_ecosystem/V003__refine_customer_self_care_tmf_core.sql`

The migration adds this implementation baseline for the app:

| Area | Decision |
| --- | --- |
| Common TMF fields | Add reusable typed columns such as `tmf_id`, `tmf_href`, `tmf_type`, `tmf_base_type`, `tmf_schema_location`, `tmf_referred_type`, `tmf_name`, `tmf_description`, `tmf_lifecycle_status`, `tmf_state`, dates, priority, and external ID to every V001 app table. |
| Full TMF compatibility | Keep the V001 `tmf_payload` column as the complete validated TMF resource snapshot for fields that are not yet promoted to typed columns. |
| Characteristics and references | Add normalized `tmf_characteristic`, `tmf_resource_reference`, `tmf_external_identifier`, `tmf_related_party`, `tmf_note`, `tmf_attachment`, and `tmf_relationship` support tables. |
| API/resource map | Add `tmf_api_resource_map` rows for the selected local TMF APIs and resource roots. |
| Event contracts | Add baseline event contract rows for create, update, state-change, and delete events per reviewed API resource. |
| Privacy and audit | Add table-level privacy, retention, legal-hold, residency, masking, and audit policy rows. |
| High-volume candidates | `customer_self_care.interaction_telemetry`, `customer_self_care.event_outbox` |

## Event Contract Baseline

Events are registered in `customer_self_care.event_contract` using `customer_self_care.event_outbox` as the publication basis. Consumers must be added when integrations are designed; no app should directly write another app schema.

## Privacy, Retention, And Audit Baseline

| Table | Data classification | Retention class | Audit level |
| --- | --- | --- | --- |
| `customer_self_care.digital_session` | restricted | regulated_lifecycle | high |
| `customer_self_care.selfcare_experience_state` | restricted | regulated_lifecycle | high |
| `customer_self_care.customer_draft_action` | restricted | regulated_lifecycle | high |
| `customer_self_care.submitted_action_reference` | restricted | regulated_lifecycle | high |
| `customer_self_care.interaction_telemetry` | restricted | regulated_lifecycle | high |
| `customer_self_care.portal_projection_cache` | restricted | regulated_lifecycle | high |
| `customer_self_care.event_outbox` | restricted | regulated_lifecycle | high |

## Build Gate Result

| Gate item | Result |
| --- | --- |
| API/resource review | Complete for baseline implementation |
| V002 typed DDL | Complete: `database/postgres/suites/ts_digital_partner_ecosystem/V003__refine_customer_self_care_tmf_core.sql` |
| Event contract register | Baseline complete |
| Privacy/retention/audit classification | Baseline complete |
| Remaining implementation control | Validate exact endpoint operations and contract tests as Angular/Spring Boot features are built |
