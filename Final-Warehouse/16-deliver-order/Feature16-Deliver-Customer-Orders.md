# Feature: Deliver Customer Orders

**Feature ID:** 16  
**Branch pattern:** `feature/16-deliver-customer-orders`  
**Status:** Final  
**Created:** 2026-10-13  
**Updated:** 2026-12-02  
**Input:** Record customer deliveries, actual delivered quantities, customer confirmation, and discrepancies between shipped and delivered quantities.

## User Stories

### US-16.1: View assigned deliveries

**As a** Driver  
**I want to** view my assigned shipments and delivery locations  
**So that** I know which customer orders must be delivered.

**Priority:** P1  
**Independent test:** Sign in as a Driver and verify that only assigned shipments appear in the delivery list.

### US-16.2: Record delivery outcome

**As a** Driver  
**I want to** record the delivery date and outcome  
**So that** the delivery status remains accurate.

**Priority:** P1  
**Independent test:** Confirm a successful delivery and verify that the delivery date and status are saved.

### US-16.3: Confirm delivered quantities

**As a** Driver  
**I want to** record the quantities received by the customer and the receiving person's name  
**So that** delivery discrepancies can be identified.

**Priority:** P1  
**Independent test:** Record 8 delivered units against 10 shipped units and verify that the discrepancy of 2 units is retained.

### US-16.4: Record deliveries without an internet connection

**As a** Driver  
**I want to** temporarily save delivery information when the network is unavailable  
**So that** delivery confirmation is not lost.

**Priority:** P1  
**Independent test:** Record a delivery while offline, reconnect, and verify that the information synchronizes exactly once.

## Functional Requirements

- **FR-001**: The system MUST make confirmed shipments from Feature 15 available to delivery operations.
- **FR-002**: Drivers MUST only access shipments assigned to them.
- **FR-003**: The system MUST display the customer name, delivery address, shipment details, and assigned route sequence when available.
- **FR-004**: Each delivery MUST reference its shipment, customer order, and assigned Driver.
- **FR-005**: The system MUST record the delivery date, actual delivered quantities, receiving person's name when applicable, and delivery outcome.
- **FR-006**: Delivery outcomes MUST include Delivered, Partial, and Failed.
- **FR-007**: Delivered quantities MUST be non-negative integers and MUST NOT exceed the corresponding shipped quantities.
- **FR-008**: The system MUST compare shipped and delivered quantities and retain any discrepancies.
- **FR-009**: Partial or failed deliveries MUST include an explanation.
- **FR-010**: Successful delivery confirmation MUST update the shipment status to Completed and the customer order status to Delivered when fulfillment is complete.
- **FR-011**: Partial or failed deliveries MUST remain visible for Office Employee or Manager follow-up.
- **FR-012**: Delivery confirmation MUST update the delivery date and received-by information associated with the Bill of Lading.
- **FR-013**: Delivery confirmation MUST NOT deduct warehouse inventory because inventory was already deducted during shipment confirmation.
- **FR-014**: The system MUST support temporarily storing delivery information offline and synchronizing it when connectivity returns.
- **FR-015**: Synchronization and repeated confirmation requests MUST NOT create duplicate delivery records.
- **FR-016**: Confirmed delivery records and discrepancies MUST be retained for reporting in Features 18 and 19.
- **FR-017**: Missing delivered quantities MUST be identified as unconfirmed rather than automatically assumed to equal shipped quantities.

## Assumptions

- Drivers use mobile devices or tablets.
- Deliveries are organized using routes maintained in Feature 8.
- Customer confirmation is recorded using the receiving person's name.
- **Design decision:** Offline delivery records remain pending until successfully synchronized with the server.
- **Design decision:** Partial and failed deliveries require management follow-up before the shipment is considered complete.
- Returned products require a separate authorized inventory adjustment.

## Edge Cases

- The customer refuses the delivery.
- Delivered quantities differ from shipped quantities.
- The customer is unavailable at the delivery address.
- The Driver loses internet connectivity.
- The same delivery confirmation is submitted more than once.
- A Driver attempts to access another Driver's shipment.
- The customer receives damaged or missing products.
- Delivered quantities have not been confirmed.

## Success Criteria

- Drivers can view only their assigned deliveries.
- Delivery outcomes, dates, and receiving-person information are accurately recorded.
- Differences between shipped and delivered quantities are visible to authorized employees.
- Successful deliveries update the appropriate shipment and order statuses.
- Offline records synchronize without creating duplicates.
- Delivery confirmation does not change warehouse inventory balances.
- Historical delivery information remains available for reporting.

## Key Entities

- **Delivery**: Delivery event associated with a shipment.
- **DeliveryLine**: Actual quantity delivered for a shipment line.
- **Shipment**: Confirmed shipment assigned for delivery.
- **ShipmentLine**: Item and quantity originally shipped.
- **CustomerOrder**: Customer order associated with the shipment.
- **BillOfLading**: Shipment documentation containing delivery confirmation.
- **Route**: Assigned delivery route and stop sequence.
- **Employee**: Driver responsible for the delivery.

## Initial Data Model

See the [Integrated Data Model](../docs/data-model.md) for authoritative entity definitions.

- Delivery: `delivery_id`, `shipment_id`, `driver_employee_id`, `delivery_date`, `delivery_status`, `received_by`, confirmation details, discrepancy reason, and idempotency information.
- DeliveryLine: `delivery_line_id`, `delivery_id`, `shipment_line_id`, `item_id`, `quantity_delivered`.
- Shipment: `shipment_id`, `customer_order_id`, `driver_employee_id`, `status`.
- ShipmentLine: `shipment_line_id`, `shipment_id`, `item_id`, `quantity_shipped`.
- Delivery discrepancy = quantity shipped − confirmed quantity delivered.

Delivery records reference existing shipment information without creating additional inventory deductions.

## Gherkin AC

### US-16.1 — View assigned deliveries

#### Scenario: Driver views assigned shipments

**Given** a Driver is authenticated  
**And** shipments have been assigned to that Driver  
**When** the Driver opens the delivery list  
**Then** the system displays the assigned shipments, customer addresses, and route sequence  
**And** excludes shipments assigned to other Drivers.

### US-16.2 — Record delivery outcome

#### Scenario: Successful delivery is confirmed

**Given** a shipment has been assigned to a Driver  
**And** the customer receives all shipped items  
**When** the Driver records the delivery date and receiving person's name  
**And** confirms the delivery  
**Then** the system records the delivery status as Delivered  
**And** updates the shipment status to Completed  
**And** updates the customer order to Delivered when fulfillment is complete  
**And** warehouse inventory remains unchanged.

#### Scenario: Customer refuses delivery

**Given** a Driver arrives at the customer's delivery location  
**When** the customer refuses the shipment  
**And** the Driver records the reason  
**Then** the system records the delivery status as Failed  
**And** makes the failed delivery available for management follow-up.

### US-16.3 — Confirm delivered quantities

#### Scenario: Delivery discrepancy is recorded

**Given** a shipment contains 10 units of an item  
**When** the Driver confirms that the customer received 8 units  
**And** records the discrepancy reason  
**Then** the system records 8 delivered units  
**And** identifies a discrepancy of 2 units  
**And** records the delivery outcome as Partial.

#### Scenario: Invalid delivered quantity is rejected

**Given** a shipment contains 10 units of an item  
**When** the Driver attempts to record 12 delivered units  
**Then** the system rejects the quantity  
**And** preserves the original shipment information.

### US-16.4 — Record deliveries without an internet connection

#### Scenario: Offline delivery is synchronized

**Given** the Driver has no internet connection  
**When** the Driver records delivery confirmation  
**Then** the system temporarily stores the delivery information  
**And** displays its synchronization status as Pending.

**When** the internet connection becomes available  
**Then** the system synchronizes the delivery information  
**And** marks the record as synchronized.

#### Scenario: Duplicate delivery confirmation is prevented

**Given** a delivery has already been confirmed using an idempotency key  
**When** the same confirmation request is submitted again  
**Then** the system returns the original confirmation result  
**And** does not create another delivery record.

## Data Ownership

- Delivery and DeliveryLine are owned by delivery operations.
- Drivers may record delivery information only for their assigned shipments.
- Office Employees and Managers may review delivery outcomes and discrepancies within their authorized warehouses.
- Feature 16 updates delivery information associated with Shipment, CustomerOrder, and BillOfLading.
- Features 18 and 19 have read-only access to delivery records for reporting.
- Confirmed delivery history MUST NOT be deleted.
- Delivery operations MUST NOT directly modify InventoryBalance.

## API Requirements

- `GET /deliveries/assigned` — retrieve shipments assigned to the authenticated Driver.
- `GET /deliveries/{id}` — retrieve delivery details.
- `POST /deliveries/{id}/confirm` — record delivered quantities, receiving person, outcome, and discrepancy reason.
- `POST /deliveries/sync` — synchronize pending offline delivery records.

The server MUST validate Driver identity, shipment assignment, delivered quantities, and delivery status. Confirmation and synchronization requests MUST include an idempotency key.

HTTP responses: 400 for invalid input, 401 for missing authentication, 403 for unauthorized access, 404 for missing records, and 409 for conflicting delivery updates.

## Screen Requirements

### Driver Delivery List

- Assigned shipments and customer names.
- Delivery addresses and route sequence.
- Shipment and delivery status.
- View Delivery action.

### Delivery Confirmation Screen

- Shipment and customer order identifiers.
- Item SKU and description.
- Shipped and actual delivered quantities.
- Receiving person's name.
- Delivery date and outcome.
- Discrepancy reason.
- Confirm Delivery button.
- Offline and synchronization status.
- Validation and confirmation messages.

The final UI mockups must be stored in `Final-Warehouse/docs/UI/` and linked from this section.

## Definition of Done

- Assigned delivery access and Driver permissions are specified.
- All user stories have corresponding Gherkin acceptance criteria.
- Successful, partial, and failed delivery outcomes are defined.
- Delivery discrepancies are retained for reporting.
- Offline synchronization and duplicate confirmation prevention are documented.
- Delivery confirmation does not deduct inventory again.
- Final UI mockups are added and linked before submission.

## Out of Scope

- Real-time GPS tracking and turn-by-turn navigation.
- Automated route optimization.
- Signature capture hardware integration.
- Customer refunds and financial adjustments.
- Returns and reverse logistics.
- External carrier tracking systems.