# Feature: Receive Customer Orders

**Feature ID:** 13  
**Branch pattern:** `feature/13-receive-customer-orders`  
**Status:** Final  
**Created:** 2026-10-13  
**Updated:** 2026-12-02  
**Input:** Record customer orders, customer purchase-order information, requested items, quantities, and prices, and allocate available warehouse inventory for order fulfillment.

## User Stories

### US-13.1: Enter a customer order

**As a** Office Employee  
**I want to** record a customer's order and purchase-order information  
**So that** I can initiate the order fulfillment process.

**Priority:** P1  
**Independent test:** Create a customer order containing two active items with valid quantities and prices. Verify that the order and its lines are saved with a unique order identifier.

### US-13.2: Update an unfulfilled customer order

**As a** Office Employee  
**I want to** correct customer order information before picking begins  
**So that** the warehouse fulfills the customer's correct requirements.

**Priority:** P1  
**Independent test:** Change an ordered quantity from 10 to 15 while the order is in Entered status. Verify that the updated quantity is saved. Attempt the same modification after picking begins and verify that it is rejected.

### US-13.3: Allocate inventory to a customer order

**As a** Office Employee  
**I want to** allocate available inventory to a verified customer order  
**So that** the required stock is reserved and cannot be allocated to another customer order.

**Priority:** P1  
**Independent test:** Allocate 20 units from a location containing 50 physical units with no existing reservations. Verify that reserved inventory becomes 20, available inventory becomes 30, and physical inventory remains 50.

### US-13.4: Make an order available for picking

**As a** Warehouse Worker  
**I want to** view customer orders that are ready for picking in my assigned warehouse  
**So that** I know which orders require fulfillment.

**Priority:** P1  
**Independent test:** Release a verified customer order with allocated inventory and confirm that it appears in the picking worklist for the correct warehouse.

### US-13.5: Handle insufficient inventory

**As a** Office Employee  
**I want to** identify customer order quantities that cannot be fulfilled from available stock  
**So that** shortages are recorded and the customer order can be managed appropriately.

**Priority:** P1  
**Independent test:** Create an order for 30 units when only 20 units are available. Verify that no more than 20 units are reserved and that the remaining shortage of 10 units is recorded.

### US-13.6: Cancel an unfulfilled customer order

**As a** Office Employee  
**I want to** cancel a customer order before physical fulfillment begins  
**So that** unnecessary reservations are released and the inventory becomes available for other orders.

**Priority:** P1  
**Independent test:** Cancel an order with 10 reserved units and no picking activity. Verify that the reservation is released, physical inventory remains unchanged, and the cancelled order is retained in the system.

## Functional Requirements

- **FR-001**: The system MUST allow an authorized Office Employee to create customer orders.
- **FR-002**: Each customer order MUST have a unique customer order identifier.
- **FR-003**: Each customer order MUST be associated with an active customer and an assigned warehouse.
- **FR-004**: The system MUST record the order date, customer purchase-order number when provided, and the employee who created the order.
- **FR-005**: Each customer order MUST contain at least one valid order line before being released for picking.
- **FR-006**: Each order line MUST identify the item, quantity ordered, unit price, and associated customer order.
- **FR-007**: The system MUST reject inactive items when creating new customer order lines.
- **FR-008**: Ordered quantities MUST be positive integers.
- **FR-009**: Unit prices MUST be non-negative and MUST be retained as historical values on the order line.
- **FR-010**: The system MUST calculate each order line total as quantity ordered multiplied by unit price.
- **FR-011**: The system MUST calculate the customer order total from its order lines.
- **FR-012**: Newly created customer orders MUST have the status Entered.
- **FR-013**: Office Employees MUST be able to modify customer order information while the order remains in Entered status.
- **FR-014**: Before releasing an order for picking, the system MUST validate the customer, warehouse, order lines, quantities, and inventory availability.
- **FR-015**: The system MUST calculate available inventory as physical on-hand inventory minus reserved inventory.
- **FR-016**: Inventory allocation MUST use eligible primary and reserve storage locations within the assigned warehouse.
- **FR-017**: Inventory awaiting put-away at a Receiving location MUST NOT be allocated for picking.
- **FR-018**: Inventory already assigned to another customer order MUST NOT be allocated again.
- **FR-019**: The system MUST reserve available inventory against the appropriate customer order lines and storage locations.
- **FR-020**: Reserving inventory MUST increase the reserved quantity without decreasing physical on-hand inventory.
- **FR-021**: The system MUST NOT reserve more inventory than is available at a location.
- **FR-022**: Inventory allocation and reservation updates MUST occur within a database transaction.
- **FR-023**: The system MUST prevent concurrent customer orders from reserving the same available units.
- **FR-024**: When insufficient inventory exists, the system MUST record the unallocated quantity as an outstanding shortage.
- **FR-025**: The system MUST retain the original ordered quantity even when the allocated quantity is lower.
- **FR-026**: An Office Employee MUST review any allocation shortage before releasing a partially allocated order for picking.
- **FR-027**: A verified order containing allocated inventory MUST transition to Ready for Picking when released.
- **FR-028**: Ready for Picking orders MUST appear in the Feature 14 picking worklist for the assigned warehouse.
- **FR-029**: Warehouse Workers MUST NOT view or claim customer orders belonging to unauthorized warehouses.
- **FR-030**: Once picking begins, the original customer order quantities, prices, and customer information MUST NOT be directly modified.
- **FR-031**: An authorized Office Employee MAY cancel an order before picking begins.
- **FR-032**: Cancelling an allocated order MUST release its outstanding reservations within one database transaction.
- **FR-033**: Releasing reservations MUST NOT increase or decrease physical on-hand inventory.
- **FR-034**: Cancelling an order MUST preserve the original customer order, order lines, cancellation reason, employee, and cancellation time.
- **FR-035**: Orders with recorded picking or shipping activity MUST NOT be cancelled through the ordinary order cancellation operation.
- **FR-036**: Repeated allocation, release, or cancellation requests using the same idempotency key MUST NOT create duplicate inventory changes.
- **FR-037**: The system MUST maintain an auditable history of customer order status changes and inventory reservation transactions.
- **FR-038**: Customer order allocation MUST contribute to the projected inventory calculations used by Feature 10 for automatic supplier order creation.

## Assumptions

- Customer orders are entered manually by authorized Office Employees.
- Customers do not directly access the warehouse management system.
- Each customer order is fulfilled from one assigned warehouse.
- The current selling price of an item is used as the default unit price when creating an order line.
- Historical order prices remain unchanged when an item's current selling price changes.
- **Design decision:** Primary picking locations are preferred when allocating inventory. Reserve locations may supply the remaining quantity when primary stock is insufficient.
- **Design decision:** Inventory at Receiving and Shipping Staging locations is excluded from new customer order allocations.
- **Design decision:** Partial allocation is permitted after an Office Employee reviews the shortage. Orders with no allocated inventory remain Entered until inventory becomes available.
- **Design decision:** Customer order status values are standardized as Entered, Ready for Picking, Picking, Picked, Shipped, Delivered, and Cancelled, subject to the authoritative integrated data model.
- Physical inventory is deducted only when shipment is confirmed in Feature 15.
- Outstanding shortages may contribute to replenishment requirements, but the automatic supplier ordering calculation MUST avoid counting the same demand twice.

## Edge Cases

- An Office Employee attempts to create an order for an inactive customer.
- An inactive item is added to a new order.
- An order contains zero or negative quantities.
- A customer purchase-order number is missing.
- An order contains no order lines.
- The requested quantity exceeds available warehouse inventory.
- Two Office Employees simultaneously allocate the same item to different customer orders.
- Inventory exists at the receiving location but has not been put away.
- An item is stored in multiple eligible locations.
- An employee attempts to modify an order after picking has begun.
- An employee attempts to access an order belonging to another warehouse.
- An allocated order is cancelled before picking.
- An employee attempts to cancel an order after picking has begun.
- A network interruption occurs after an allocation or cancellation has been committed.
- An item's selling price changes after the customer order has been created.

## Success Criteria

- Every valid customer order is saved with a unique identifier, customer, warehouse, order date, and valid order lines.
- Invalid customers, items, and quantities are rejected without creating incomplete order records.
- Customer order totals match the sum of their order line totals.
- Historical order prices remain unchanged after subsequent item price updates.
- Reserving 20 units from 50 available units leaves 50 physical units, 20 reserved units, and 30 available units.
- Concurrent allocation requests cannot reserve more than the available inventory.
- Orders containing insufficient inventory retain their original ordered quantities and display the outstanding shortage.
- Released orders appear in the correct warehouse's picking worklist.
- Orders cannot be directly modified after picking begins.
- Cancelling an eligible order releases its reservations without changing physical inventory.
- Duplicate allocation and cancellation requests do not create duplicate transactions.
- All order status changes and reservation activities can be traced to their responsible employees.

## Key Entities

- **CustomerOrder**: Customer order header containing customer, warehouse, date, and fulfillment status.
- **CustomerOrderLine**: Item, ordered quantity, allocated quantity, picked quantity, and historical selling price.
- **Customer**: Business or individual placing the order.
- **Item**: Product requested by the customer.
- **Warehouse**: Warehouse responsible for fulfilling the order.
- **Location**: Primary or reserve storage location from which inventory is allocated.
- **InventoryBalance**: Physical and reserved inventory quantities for an item at a location.
- **InventoryTransaction**: Immutable record of inventory reservation and release activity.
- **PickTask**: Work generated from allocated customer order quantities for Feature 14.
- **Employee**: Authorized employee responsible for customer order operations.

## Initial Data Model

The authoritative entity definitions and relationships are maintained in [Integrated Data Model](../docs/data-model.md).

- CustomerOrder: `customer_order_id`, `customer_id`, `warehouse_id`, `customer_po_number`, `order_date`, `status`, and responsible employee information.
- CustomerOrderLine: `customer_order_line_id`, `customer_order_id`, `item_id`, `quantity_ordered`, `quantity_allocated`, `quantity_picked`, and `unit_price`.
- Customer: `customer_id`, customer number, name, address, and `active_status`.
- Item: `item_id`, SKU, UPC, description, selling price, and `active_status`.
- InventoryBalance: item identifier, location identifier, `quantity_on_hand`, and `quantity_reserved`.
- PickTask: customer order line reference, item, source location, allocated quantity, assigned employee when claimed, and task status.
- InventoryTransaction: transaction identifier, transaction type, item, location, quantity, customer order line reference, employee, transaction time, and idempotency information.

### Quantity Rules

- Available inventory = physical on-hand inventory − reserved inventory.
- Outstanding allocation shortage = ordered quantity − allocated quantity.
- Order line total = ordered quantity × unit price.
- Customer order total = sum of order line totals.
- Reserved inventory MUST NOT exceed physical on-hand inventory.
- Allocated quantity MUST NOT exceed ordered quantity.

### Entity Relationships

- One Customer may have many CustomerOrders.
- One Warehouse may fulfill many CustomerOrders.
- One CustomerOrder contains one or more CustomerOrderLines.
- Each CustomerOrderLine references one Item.
- One CustomerOrderLine may generate multiple PickTasks when inventory is allocated from multiple locations.
- Inventory reservation transactions reference the corresponding customer order line and storage location.

## Gherkin AC

### US-13.1 — Enter a customer order

#### Scenario: Customer order is successfully created

**Given** an Office Employee is authenticated and authorized for the warehouse  
**And** an active customer and two active items exist  
**When** the employee enters the customer information, purchase-order number, items, quantities, and prices  
**And** saves the customer order  
**Then** the system creates a unique customer order identifier  
**And** stores the customer order and its order lines  
**And** sets the order status to Entered.

#### Scenario: Invalid item is rejected

**Given** an Office Employee is creating a customer order  
**And** the selected item is inactive  
**When** the employee attempts to add the item  
**Then** the system rejects the item  
**And** displays a validation message  
**And** does not create an invalid order line.

### US-13.2 — Update an unfulfilled customer order

#### Scenario: An entered order is updated

**Given** a customer order has status Entered  
**And** an order line contains 10 units  
**When** the Office Employee changes the ordered quantity to 15  
**Then** the system saves the new quantity  
**And** recalculates the order line total and customer order total.

#### Scenario: Modification after picking begins is rejected

**Given** a customer order has status Picking  
**When** an Office Employee attempts to modify the original ordered quantity  
**Then** the system rejects the modification  
**And** preserves the original order information and fulfillment history.

### US-13.3 — Allocate inventory to a customer order

#### Scenario: Available inventory is reserved

**Given** an item has 50 units of physical inventory  
**And** none of those units are currently reserved  
**And** a customer order requests 20 units  
**When** the Office Employee allocates inventory to the order  
**Then** the system reserves 20 units  
**And** the available quantity becomes 30  
**And** the physical on-hand quantity remains 50  
**And** an inventory reservation transaction is recorded.

#### Scenario: Concurrent allocation is prevented

**Given** an item has 10 available units  
**And** two customer orders each request 10 units  
**When** two Office Employees attempt to allocate inventory simultaneously  
**Then** the combined allocated quantity does not exceed 10 units  
**And** the order that cannot receive the full allocation displays an outstanding shortage  
**And** inventory does not become negative.

#### Scenario: Receiving inventory is excluded

**Given** an item has 20 units at the Receiving location  
**And** no available units exist at eligible storage locations  
**When** an Office Employee attempts to allocate the item  
**Then** the system does not reserve the receiving inventory  
**And** records the outstanding allocation shortage.

### US-13.4 — Make an order available for picking

#### Scenario: A verified order is released

**Given** a valid customer order has allocated inventory  
**And** an Office Employee has reviewed any allocation shortages  
**When** the employee releases the order for picking  
**Then** the order status becomes Ready for Picking  
**And** the system creates or makes available the corresponding picking tasks  
**And** the order appears in the assigned warehouse's picking worklist.

#### Scenario: Unauthorized warehouse access is rejected

**Given** a customer order belongs to Warehouse A  
**And** a Warehouse Worker is assigned only to Warehouse B  
**When** the worker requests the customer order  
**Then** the system denies access  
**And** does not disclose the order's fulfillment information.

### US-13.5 — Handle insufficient inventory

#### Scenario: Partial allocation is recorded

**Given** a customer order requests 30 units  
**And** only 20 units are available  
**When** the Office Employee allocates inventory  
**Then** the system reserves 20 units  
**And** records an outstanding shortage of 10 units  
**And** retains the original ordered quantity of 30 units  
**And** requires shortage review before releasing the order.

#### Scenario: No inventory is available

**Given** a customer order requests an item  
**And** no eligible inventory is available  
**When** the employee attempts to allocate the order  
**Then** the system records the outstanding shortage  
**And** leaves the order in Entered status  
**And** does not create a picking task with zero allocated quantity.

### US-13.6 — Cancel an unfulfilled customer order

#### Scenario: Cancellation releases reserved inventory

**Given** a customer order has 10 reserved units  
**And** no picking activity has been recorded  
**When** an authorized Office Employee cancels the order and provides a reason  
**Then** the system releases the 10 reserved units  
**And** changes the order status to Cancelled  
**And** leaves physical on-hand inventory unchanged  
**And** retains the order and cancellation history.

#### Scenario: Cancellation after picking begins is rejected

**Given** a customer order has recorded picking activity  
**When** an Office Employee attempts to cancel the order  
**Then** the system rejects the ordinary cancellation request  
**And** preserves all recorded picking and inventory transactions.

#### Scenario: Duplicate cancellation request

**Given** a customer order has already been cancelled using an idempotency key  
**When** the client repeats the cancellation request using the same key  
**Then** the system returns the original cancellation result  
**And** does not release inventory a second time.

## Data Ownership

- CustomerOrder and CustomerOrderLine are owned by the office operations function.
- Office Employees may create, edit, allocate, release, and cancel eligible customer orders within their authorized warehouses.
- Customer and Item information is referenced from the corresponding maintenance features.
- Warehouse Workers may view released customer orders and perform authorized picking operations through Feature 14.
- Managers may review customer orders, shortages, reservations, and fulfillment history within their authorized warehouses.
- Drivers do not have permission to create, modify, allocate, or cancel customer orders.
- InventoryBalance is maintained through the shared inventory transaction rules.
- Feature 13 creates inventory reservations.
- Feature 14 transfers allocated inventory during picking.
- Feature 15 deducts physical inventory when shipment is confirmed.
- Feature 16 records delivery outcomes without deducting warehouse inventory again.
- Historical customer orders and inventory transactions MUST NOT be hard-deleted after fulfillment or reservation activity has been recorded.

## API Requirements

- `GET /customer-orders` — retrieve customer orders with optional customer, warehouse, date, and status filters.
- `GET /customer-orders/{id}` — retrieve customer order details and order lines.
- `POST /customer-orders` — create a customer order.
- `PUT /customer-orders/{id}` — update an order while its status is Entered.
- `GET /customer-orders/{id}/availability` — retrieve available inventory and outstanding allocation requirements.
- `POST /customer-orders/{id}/allocate` — reserve available inventory for customer order lines.
- `POST /customer-orders/{id}/release` — release a verified order to the picking worklist.
- `POST /customer-orders/{id}/cancel` — cancel an eligible order and release outstanding reservations.

### Request Validation

- Customer and item identifiers MUST reference active records when creating new orders.
- The employee MUST have access to the assigned warehouse.
- Ordered quantities MUST be positive integers.
- Unit prices MUST be valid non-negative monetary values.
- Allocation requests MUST revalidate available inventory.
- Release requests MUST validate the order status and allocated quantities.
- Cancellation requests MUST include a cancellation reason.
- Allocation, release, and cancellation requests MUST include idempotency information.
- Employee identity MUST be obtained from the authenticated session.

### Authorization

- Office Employee: Create, update, allocate, release, and cancel eligible customer orders.
- Warehouse Worker: Read released customer orders within assigned warehouses.
- Manager: Review orders, allocation shortages, and fulfillment history.
- Driver: No customer order maintenance access.

### Transaction and Concurrency Requirements

- Allocation MUST lock and revalidate the affected inventory balance records.
- Order status changes MUST be validated against the current stored status.
- Cancellation MUST lock the order and its outstanding reservations before releasing inventory.
- The system MUST prevent concurrent release and cancellation operations from producing inconsistent results.
- Failed transactions MUST leave the original order and inventory balances unchanged.

### HTTP Responses

- `200 OK` — successful retrieval, update, or previously completed idempotent request.
- `201 Created` — customer order successfully created.
- `400 Bad Request` — invalid customer, item, quantity, price, or request data.
- `401 Unauthorized` — authentication required.
- `403 Forbidden` — insufficient role or warehouse permissions.
- `404 Not Found` — requested customer order or related record does not exist.
- `409 Conflict` — invalid order status, concurrent modification, or inventory availability conflict.

## Screen Requirements

### Customer Order List Screen

- Customer order identifier.
- Customer name.
- Customer purchase-order number.
- Assigned warehouse.
- Order date.
- Order status.
- Total order amount.
- Search and filter controls.
- Create Order button.
- View Order action.
- Edit action for eligible orders.

### Customer Order Entry Screen

- Customer selection.
- Customer purchase-order number.
- Order date.
- Warehouse selection.
- Item search or selection.
- Item SKU and description.
- Ordered quantity.
- Unit price.
- Calculated order line total.
- Add Item and Remove Item actions.
- Calculated customer order total.
- Save Order button.
- Cancel Entry button.

### Inventory Allocation and Order Review Screen

- Customer order identifier.
- Customer and warehouse information.
- Item SKU and description.
- Ordered quantity.
- Available quantity.
- Allocated quantity.
- Outstanding shortage.
- Primary and reserve allocation locations.
- Allocation status.
- Allocate Inventory button.
- Shortage warning and review confirmation.
- Release for Picking button.
- Cancel Order button for eligible orders.

The screen MUST clearly distinguish physical inventory, reserved inventory, and available inventory.

Orders with insufficient inventory MUST display a visible shortage warning before release.

The final UI mockups must be stored inside `Final-Warehouse/docs/UI/` and linked from this section. The mockups are pending and are not claimed to be completed.

## Definition of Done

- Customer order creation and editing requirements are documented.
- Inventory allocation and reservation rules are clearly defined.
- All six user stories have corresponding Gherkin acceptance criteria.
- Customer order status transitions and editing restrictions are specified.
- Insufficient inventory and partial allocation behavior are documented.
- Warehouse-specific authorization is specified.
- Concurrent allocation and duplicate request prevention are addressed.
- Cancellation releases reservations without changing physical inventory.
- Customer order requirements are consistent with automatic supplier ordering, picking, shipping, and delivery.
- The specification references the authoritative integrated data model.
- Final customer order UI mockups must be added and linked before submission.

## Out of Scope

- Customer-facing online ordering portals.
- Electronic Data Interchange (EDI) integration.
- Credit card processing and payment gateways.
- Customer credit approval and financial accounting.
- Automated customer invoicing.
- Customer refunds and payment adjustments.
- Inter-warehouse order fulfillment.
- Automatic cancellation of orders with physical fulfillment activity.