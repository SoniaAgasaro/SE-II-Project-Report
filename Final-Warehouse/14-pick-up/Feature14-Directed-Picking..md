# Feature: Pick Customer Orders

**Feature ID:** 14  
**Branch pattern:** `feature/14-pick-customer-orders`  
**Status:** Final  
**Created:** 2026-10-13  
**Updated:** 2026-12-02  
**Input:** Guide Warehouse Workers through picking the correct items, from the correct locations, in the required quantities for customer orders.

## User Stories

### US-14.1: View directed picking instructions

**As a** Warehouse Worker  
**I want to** receive ordered picking instructions with item quantities and storage locations  
**So that** I can complete customer orders efficiently.

**Priority:** P1  
**Independent test:** Open a released customer order and verify that the system displays an ordered list of picking locations, items, and quantities.

### US-14.2: Verify the item and location

**As a** Warehouse Worker  
**I want to** scan the location and item barcodes  
**So that** I can avoid picking incorrect products.

**Priority:** P1  
**Independent test:** Scan an incorrect item or location and verify that the system rejects the scan.

### US-14.3: Record picked quantities

**As a** Warehouse Worker  
**I want to** confirm the actual quantity picked  
**So that** inventory and shipment preparation remain accurate.

**Priority:** P1  
**Independent test:** Pick 10 reserved units and verify that they are transferred to Shipping Staging without reducing total warehouse inventory.

### US-14.4: Record picking shortages

**As a** Warehouse Worker  
**I want to** report unavailable or insufficient stock  
**So that** shortages are identified before shipment.

**Priority:** P1  
**Independent test:** Attempt to pick 10 units when only 7 are physically available and verify that the shortage of 3 is recorded.

## Functional Requirements

- **FR-001**: The system MUST display customer orders in Ready for Picking status within the worker's assigned warehouse.
- **FR-002**: A Warehouse Worker MUST claim an order before picking begins. Another worker MUST NOT claim the same active order.
- **FR-003**: Claiming an order MUST change its status to Picking.
- **FR-004**: The system MUST generate ordered picking instructions based on allocated inventory and the configured warehouse location sequence.
- **FR-005**: Each instruction MUST display the item SKU, description, required quantity, and storage location, including aisle, rack, shelf, and bin where applicable.
- **FR-006**: The system MUST prioritize primary picking locations and use eligible reserve locations when additional stock is required.
- **FR-007**: The worker MUST verify the location barcode and item SKU or UPC before confirming a pick.
- **FR-008**: Incorrect item or location scans MUST be rejected without changing inventory.
- **FR-009**: The system MUST record actual picked quantities and display the remaining quantity and next picking location.
- **FR-010**: Picked quantities MUST NOT exceed the allocated quantity or physical stock available at the source location.
- **FR-011**: The system MUST allow partial picking and record shortages when the required quantity cannot be found.
- **FR-012**: When a shortage occurs, the system MUST suggest an eligible alternative location when available. Any reallocation MUST follow the inventory reservation rules.
- **FR-013**: Confirming a pick MUST transfer physical and associated reserved inventory from the source location to Shipping Staging.
- **FR-014**: Picking MUST NOT reduce total warehouse on-hand inventory. Physical inventory is deducted during shipment confirmation in Feature 15.
- **FR-015**: Inventory transfers, picked quantities, and InventoryTransaction records MUST be updated within one database transaction.
- **FR-016**: The system MUST prevent duplicate picking, negative inventory, and concurrent updates to the same picking task.
- **FR-017**: Repeating a confirmation with the same idempotency key MUST NOT create another inventory movement.
- **FR-018**: When all picking tasks are completed or shortages are recorded, the system MUST release unused reservations, retain outstanding shortages, and make the order available for shipping with status Picked.
- **FR-019**: The system MUST retain the employee, item, location, quantity, and timestamp for each confirmed pick.

## Assumptions

- Warehouse Workers use handheld scanners or mobile devices.
- Customer orders are allocated and released through Feature 13.
- **Design decision:** Picking directions follow the configured warehouse location sequence rather than advanced route optimization.
- Partial picking is permitted when shortages occur.
- Managers may reassign unfinished picking work without removing recorded picking history.
- Picked inventory remains reserved at Shipping Staging until shipment confirmation.

## Edge Cases

- Incorrect item or location barcode is scanned.
- Physical stock is less than the recorded inventory quantity.
- A primary picking location is inaccessible.
- Two workers attempt to claim the same customer order.
- A worker attempts to pick more than the allocated quantity.
- A network interruption occurs during confirmation.
- A completed picking request is submitted again.
- A worker cannot complete an assigned order.

## Success Criteria

- Every picking task displays the item, quantity, location, and next destination.
- Incorrect barcode scans do not change inventory.
- Picking 10 units decreases the source balance by 10 and increases the staging balance by 10.
- Total warehouse on-hand inventory remains unchanged during picking.
- Shortages and actual picked quantities are retained.
- Concurrent and duplicate requests do not create additional inventory movements.
- Completed orders appear in the shipping worklist.

## Key Entities

- **CustomerOrder**: Customer order being fulfilled.
- **CustomerOrderLine**: Ordered, allocated, and picked quantities.
- **PickTask**: Assigned picking instructions and progress.
- **InventoryBalance**: Physical and reserved inventory at each location.
- **InventoryTransaction**: Immutable picking movement history.
- **Location**: Primary, reserve, or Shipping Staging location.
- **Employee**: Warehouse Worker performing the pick.

## Initial Data Model

See the [Integrated Data Model](../docs/data-model.md) for authoritative entity definitions.

- CustomerOrder: `customer_order_id`, `warehouse_id`, `status`.
- CustomerOrderLine: `customer_order_line_id`, `customer_order_id`, `item_id`, `quantity_ordered`, `quantity_allocated`, `quantity_picked`.
- PickTask: task identifier, customer order line reference, source location, allocated quantity, picked quantity, assigned employee, sequence, and status.
- InventoryBalance: item identifier, location identifier, `quantity_on_hand`, `quantity_reserved`.
- InventoryTransaction: transaction identifier, item, source location, destination location, quantity, employee, customer order line reference, timestamp, and idempotency information.

Picking transfers inventory between locations without changing the total warehouse quantity.

## Gherkin AC

### US-14.1 — View directed picking instructions

#### Scenario: Worker receives picking directions

**Given** a customer order is Ready for Picking  
**And** inventory has been allocated to its order lines  
**When** the Warehouse Worker claims the order  
**Then** the order status becomes Picking  
**And** the system displays ordered picking instructions with items, quantities, and location directions.

#### Scenario: Another worker attempts to claim the order

**Given** a customer order is already claimed by a Warehouse Worker  
**When** another worker attempts to claim the same order  
**Then** the system rejects the request  
**And** preserves the existing assignment.

### US-14.2 — Verify the item and location

#### Scenario: Incorrect barcode is scanned

**Given** a picking task specifies an item and storage location  
**When** the worker scans an incorrect item or location barcode  
**Then** the system displays a validation message  
**And** prevents picking confirmation  
**And** inventory remains unchanged.

### US-14.3 — Record picked quantities

#### Scenario: Picking is confirmed successfully

**Given** 10 units are reserved at a primary location  
**And** the worker verifies the correct item and location  
**When** the worker confirms picking 10 units  
**Then** the source physical and reserved quantities decrease by 10  
**And** the Shipping Staging physical and reserved quantities increase by 10  
**And** an InventoryTransaction is recorded  
**And** total warehouse on-hand inventory remains unchanged.

#### Scenario: Duplicate picking confirmation

**Given** a picking task has been confirmed with an idempotency key  
**When** the same confirmation request is submitted again  
**Then** the system returns the original result  
**And** does not transfer inventory again.

#### Scenario: Picking is completed

**Given** all picking tasks are completed or have recorded shortages  
**When** the worker completes the order  
**Then** unused reservations are released  
**And** the order status becomes Picked  
**And** the order becomes available for shipping.

### US-14.4 — Record picking shortages

#### Scenario: Insufficient stock is found

**Given** a picking task requires 10 units  
**And** only 7 units are physically available  
**When** the worker confirms 7 units and reports the shortage  
**Then** the system records the actual picked quantity of 7  
**And** identifies the remaining shortage of 3  
**And** suggests an eligible alternative location when available.

## Data Ownership

- PickTask and picking activity are owned by warehouse operations.
- Warehouse Workers may claim and complete picking tasks within their assigned warehouses.
- Managers may review and reassign picking work.
- Feature 14 updates picked quantities and transfers inventory to Shipping Staging.
- Feature 15 is responsible for deducting shipped inventory.
- InventoryTransaction records MUST NOT be edited or deleted.

## API Requirements

- `GET /picking/worklist` — retrieve orders ready for picking.
- `GET /picking/orders/{id}` — retrieve ordered picking instructions.
- `POST /picking/orders/{id}/claim` — claim a customer order.
- `POST /picking/activities` — confirm a pick using verified item, location, quantity, and idempotency key.
- `POST /picking/tasks/{id}/shortage` — record a shortage and request alternative stock.
- `POST /picking/orders/{id}/complete` — complete picking and release the order for shipping.

The server MUST validate warehouse permissions, task ownership, scanned barcodes, allocated quantities, and available stock. Inventory records MUST be locked and revalidated during confirmation.

HTTP responses: 400 for invalid input, 401 for missing authentication, 403 for unauthorized access, 404 for missing records, and 409 for inventory or assignment conflicts.

## Screen Requirements

![Picking Order](PickingOrder.png)

- **Picking Worklist:** Customer order number, customer, order status, and Claim Order action.
- **Directed Picking Screen:** Current item, SKU, required quantity, picked quantity, remaining quantity, and next location.
- Display aisle, rack, shelf, and bin directions prominently.
- Provide location and item barcode scan fields.
- Include Confirm Pick, Report Shortage, and Complete Picking actions.
- Display task progress and validation messages.

Example instruction: Aisle 04 → Rack B → Shelf 02 → Bin 03 → Pick 10 units.

The existing mockup shows item quantities and picking locations. It must be updated to include directed picking instructions, location verification, and task progress.

## Definition of Done

- Directed picking instructions and location sequencing are specified.
- All user stories have corresponding Gherkin acceptance criteria.
- Barcode verification and shortage handling are defined.
- Inventory transfers are consistent with Features 13 and 15.
- Concurrent and duplicate picking prevention is documented.
- Warehouse-specific authorization is specified.
- The picking screen mockup is updated and linked before submission.

## Out of Scope

- Automated picking robotics.
- Voice-directed picking.
- GPS-based indoor navigation.
- Advanced warehouse route optimization.
- Shipment confirmation and delivery processing.