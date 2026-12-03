# Feature: Ship Customer Orders

**Feature ID:** 15  
**Branch pattern:** `feature/15-ship-customer-orders`  
**Status:** Final  
**Created:** 2026-10-13  
**Updated:** 2026-12-02  
**Input:** Verify picked customer orders, record packages and shipped quantities, prepare shipment documentation, and make confirmed shipments available for delivery.

## User Stories

### US-15.1: Verify a picked order

**As a** Warehouse Worker  
**I want to** verify picked items and quantities before shipment  
**So that** the correct products are sent to the customer.

**Priority:** P1  
**Independent test:** Open a picked order and verify that the system displays the ordered, picked, and actual shipping quantities.

### US-15.2: Record packages

**As a** Warehouse Worker  
**I want to** record the number of packages prepared  
**So that** the shipment contents are accurately documented.

**Priority:** P1  
**Independent test:** Enter a package count of 5 and verify that it is saved with the shipment.

### US-15.3: Create a Bill of Lading

**As a** Warehouse Worker  
**I want to** generate shipment documentation  
**So that** the driver and customer have an accurate record of the shipment.

**Priority:** P1  
**Independent test:** Generate a Bill of Lading and verify that it contains the customer, warehouse, item, quantity, price, and shipment information.

### US-15.4: Confirm shipment

**As a** Warehouse Worker  
**I want to** confirm the actual shipped quantities  
**So that** inventory is updated and the shipment becomes available for delivery.

**Priority:** P1  
**Independent test:** Confirm shipment of 10 units and verify that physical and reserved inventory decrease by 10 exactly once.

## Functional Requirements

- **FR-001**: The system MUST display customer orders in Picked status within the worker's assigned warehouse.
- **FR-002**: The worker MUST verify the picked items and quantities before confirming shipment.
- **FR-003**: The system MUST retain ordered, picked, and shipped quantities separately for each customer order line.
- **FR-004**: Shipped quantities MUST NOT exceed picked quantities or the reserved inventory associated with the order at Shipping Staging.
- **FR-005**: Differences between picked and shipped quantities MUST be recorded with a reason.
- **FR-006**: The system MUST allow the worker to record the number of packages prepared.
- **FR-007**: Each shipment MUST have a unique identifier and reference its customer order, customer, and warehouse.
- **FR-008**: The system MUST support assigning an active employee with the Driver role to a shipment.
- **FR-009**: The system MUST generate an outbound Bill of Lading containing ship-from and ship-to information, customer number, PO number, shipment date, driver, item SKU, description, quantity, unit price, and total.
- **FR-010**: Delivery date and received-by information MUST be recorded through Feature 16 and associated with the Bill of Lading.
- **FR-011**: Confirming shipment MUST decrease physical and reserved inventory at Shipping Staging by the actual shipped quantity.
- **FR-012**: Shipment confirmation MUST update inventory balances, shipment status, customer order status, and InventoryTransaction records within one database transaction.
- **FR-013**: The system MUST prevent negative inventory, duplicate shipment confirmation, and concurrent shipment of the same reserved units.
- **FR-014**: Repeating a shipment confirmation with the same idempotency key MUST NOT deduct inventory again.
- **FR-015**: Picked inventory that is not shipped MUST remain recorded at Shipping Staging until an authorized return-to-storage movement or inventory adjustment is completed.
- **FR-016**: Confirmed shipments MUST become available to delivery operations. A driver assignment is required before appearing on a driver's delivery list.
- **FR-017**: Confirmed shipment quantities and historical shipment records MUST NOT be directly modified or deleted.

## Assumptions

- Shipping takes place after picking is completed in Feature 14.
- Picked inventory remains physically present and reserved at Shipping Staging until shipment confirmation.
- The Bill of Lading is available as an electronic or printable document.
- **Design decision:** Partial fulfillment is permitted when actual shipped quantities are less than ordered quantities.
- A shipment must contain at least one positive shipped quantity before confirmation.
- Driver assignment may occur before or after shipment confirmation.
- Unshipped or damaged stock requires an authorized inventory movement or adjustment.

## Edge Cases

- Actual shipped quantity exceeds picked quantity.
- Items are damaged during packaging.
- A shipment has no driver assigned.
- An invalid package count is entered.
- Two workers attempt to confirm the same shipment.
- A network interruption occurs after shipment confirmation.
- A worker attempts to modify a confirmed shipment.
- A worker attempts to ship an order from an unauthorized warehouse.

## Success Criteria

- Shipment records accurately reflect the products leaving the warehouse.
- The Bill of Lading matches the recorded shipment quantities and prices.
- Confirming shipment of 10 units decreases physical and reserved inventory by 10.
- Duplicate confirmation does not deduct inventory again.
- Differences between picked and shipped quantities remain visible.
- Confirmed shipments are available for delivery operations.

## Key Entities

- **Shipment**: Record of products shipped for a customer order.
- **ShipmentLine**: Actual shipped quantity for a customer order line.
- **BillOfLading**: Outbound shipment documentation.
- **CustomerOrder**: Order associated with the shipment.
- **CustomerOrderLine**: Ordered and fulfilled item quantities.
- **InventoryBalance**: Physical and reserved inventory at Shipping Staging.
- **InventoryTransaction**: Immutable shipment inventory history.
- **Employee**: Warehouse Worker or Driver associated with the shipment.

## Initial Data Model

See the [Integrated Data Model](../docs/data-model.md) for authoritative entity definitions.

- Shipment: `shipment_id`, `customer_order_id`, `warehouse_id`, `shipped_date`, `driver_employee_id`, `package_count`, `status`.
- ShipmentLine: `shipment_line_id`, `shipment_id`, `customer_order_line_id`, `item_id`, `quantity_shipped`, `unit_price`.
- BillOfLading: `bill_of_lading_id`, `shipment_id`, `ship_from`, `ship_to`, PO number, delivery date, and received-by information.
- InventoryBalance: item identifier, location identifier, `quantity_on_hand`, `quantity_reserved`.
- InventoryTransaction: transaction identifier, shipment reference, item, source location, quantity, employee, timestamp, and idempotency information.

Shipment confirmation is the point at which physical inventory leaves the warehouse.

## Gherkin AC

### US-15.1 — Verify a picked order

#### Scenario: Picked order is verified

**Given** a customer order has status Picked  
**When** the Warehouse Worker opens the order for shipping  
**Then** the system displays the ordered and picked quantities  
**And** allows the worker to record actual shipped quantities.

#### Scenario: Invalid shipped quantity is rejected

**Given** an order line has 10 picked units  
**When** the worker attempts to ship 12 units  
**Then** the system rejects the quantity  
**And** no inventory changes occur.

### US-15.2 — Record packages

#### Scenario: Package count is recorded

**Given** a picked order is being prepared for shipment  
**When** the worker enters a package count of 5  
**Then** the system stores the package count with the shipment.

### US-15.3 — Create a Bill of Lading

#### Scenario: Shipment documentation is generated

**Given** a shipment contains verified customer and item information  
**When** the worker generates the Bill of Lading  
**Then** the document displays the shipment origin, destination, PO number, items, quantities, prices, and totals  
**And** includes the assigned driver when available.

### US-15.4 — Confirm shipment

#### Scenario: Shipment is successfully confirmed

**Given** 10 picked units are reserved at Shipping Staging  
**When** the worker confirms shipment of all 10 units  
**Then** physical inventory decreases by 10  
**And** reserved inventory decreases by 10  
**And** an InventoryTransaction is recorded  
**And** the customer order status becomes Shipped  
**And** the shipment becomes available for delivery operations.

#### Scenario: Duplicate shipment confirmation

**Given** a shipment has already been confirmed using an idempotency key  
**When** the same confirmation request is submitted again  
**Then** the system returns the original shipment result  
**And** inventory is not deducted again.

#### Scenario: Shipped quantity differs from picked quantity

**Given** an order contains 10 picked units  
**When** the worker confirms shipment of 8 units and records the reason for the difference  
**Then** the system records 8 shipped units  
**And** deducts only 8 units from physical and reserved inventory  
**And** retains the remaining 2 units at Shipping Staging for authorized resolution.

## Data Ownership

- Shipment, ShipmentLine, and outbound BillOfLading are owned by warehouse operations.
- Warehouse Workers may prepare and confirm shipments within their assigned warehouses.
- Managers may review shipment discrepancies and authorize inventory corrections.
- Feature 15 updates shipped quantities, inventory balances, and customer order status.
- Drivers may view shipments assigned to them.
- Feature 16 records delivery confirmation without deducting warehouse inventory again.
- Historical shipment and InventoryTransaction records MUST NOT be deleted.

## API Requirements

- `GET /shipments/worklist` — retrieve picked orders ready for shipping.
- `GET /shipments/{id}` — retrieve shipment details.
- `POST /shipments` — create a shipment from a picked customer order.
- `PUT /shipments/{id}` — update shipment quantities and packages before confirmation.
- `POST /shipments/{id}/assign-driver` — assign an authorized driver.
- `POST /shipments/{id}/confirm` — confirm shipment using an idempotency key.
- `GET /shipments/{id}/bill-of-lading` — generate or retrieve shipment documentation.

The server MUST validate employee permissions, warehouse access, shipment status, and inventory quantities. Shipment confirmation MUST lock and revalidate the affected records.

HTTP responses: 400 for invalid input, 401 for missing authentication, 403 for unauthorized access, 404 for missing records, and 409 for shipment or inventory conflicts.

## Screen Requirements

### Shipping Verification Screen

- Customer order number and customer information.
- Assigned warehouse.
- Item SKU and description.
- Ordered, picked, and actual shipped quantities.
- Discrepancy reason field.
- Package count.
- Driver selection.
- Confirm Shipment button.
- Print Bill of Lading button.
- Shipment status and validation messages.

### Bill of Lading Screen

- Shipment identifier and shipment date.
- Ship-from and ship-to information.
- Customer number and PO number.
- Driver information.
- Item descriptions, quantities, unit prices, and totals.
- Delivery date and received-by information when available.
- Print or download action.

The final UI mockups must be stored in `Final-Warehouse/docs/UI/` and linked from this section.

## Definition of Done

- Shipment verification and documentation requirements are defined.
- All user stories have corresponding Gherkin acceptance criteria.
- Physical inventory is deducted only during shipment confirmation.
- Duplicate shipment prevention and transactional inventory updates are specified.
- Shipment discrepancies and warehouse permissions are addressed.
- Shipping requirements are consistent with Features 14 and 16.
- Final UI mockups are added and linked before submission.

## Out of Scope

- External shipping carrier integrations.
- Freight charges and shipping cost calculations.
- Customer invoicing and payment processing.
- Real-time vehicle tracking.
- Customer delivery confirmation, which is handled in Feature 16.