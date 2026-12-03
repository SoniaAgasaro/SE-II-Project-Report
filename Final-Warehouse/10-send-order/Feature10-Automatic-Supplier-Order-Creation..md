# Feature: Create and Send Supplier Orders

**Feature ID:** 10
**Branch pattern:** `feature/10-create-send-supplier-orders`
**Status:** Final
**Created:** 2026-10-13
**Updated:** 2026-12-02
**Input:** Automatically create draft supplier orders when projected stock falls below the minimum, then let an Office Employee approve and send them.

Creating the draft does not require an employee to choose Create Order. Approving and sending remain separate employee actions.

## User Stories

### US-10.1: Monitor inventory against minimum and maximum levels
**As an** Office Employee
**I want** the system to compare projected inventory with the minimum and maximum for each item and warehouse
**So that** replenishment is based on the stocking levels I maintain.

**Priority:** P1
**Independent test:** Set minimum 20 and maximum 50, set projected inventory to 15, run the scheduled evaluation, and confirm the item is selected with a replenishment quantity of 35.

### US-10.2: Create draft supplier orders automatically
**As an** Office Employee
**I want** the system to create a draft supplier order, grouped by supplier and warehouse, without a Create Order action
**So that** an order exists before I review it.

**Priority:** P1
**Independent test:** With no open draft for the preferred supplier and warehouse, run the evaluation and confirm one Draft order of origin Automatic exists and no employee invoked a create-order command.

### US-10.3: Avoid duplicate replenishment orders
**As an** Office Employee
**I want** the system to keep a single automatic draft per supplier and warehouse and to count stock already on order
**So that** the same need is not ordered twice.

**Priority:** P1
**Independent test:** Run the evaluation twice with no other stock change and confirm the same draft order and the same line quantity remain, with no second draft.

### US-10.4: Review exceptions
**As an** Office Employee
**I want to** see items that need replenishment but have no usable supplier
**So that** I can fix the supplier setup instead of missing the shortage.

**Priority:** P1
**Independent test:** Remove the preferred supplier, drop projected inventory below the minimum, run the evaluation, and confirm a NoSupplier exception exists and no order line is created.

### US-10.5: Approve and send an order
**As an** Office Employee
**I want to** approve a draft and then send it to the supplier
**So that** nothing is transmitted before I accept it.

**Priority:** P1
**Independent test:** Approve a draft and confirm the status is Approved and no email has been recorded. Then send it and confirm the status is Sent and `sent_at` is set.

## Functional Requirements

- **FR-001**: The system MUST store minimum and maximum quantity on ItemWarehousePolicy, one row per item and warehouse.
- **FR-002**: `minimum_quantity` MUST be zero or greater, and `maximum_quantity` MUST be greater than or equal to the minimum. The save MUST be rejected when the minimum is greater than the maximum.
- **FR-003**: An Office Employee MUST maintain the policy, including `primary_location_id` and `preferred_supplier_id`. The system MUST NOT calculate minimum or maximum from sales history.
- **FR-004**: A scheduled system job MUST evaluate active item-warehouse policies. The job MUST run without an employee selecting Create Order.
- **FR-005**: Projected quantity MUST equal on-hand minus reserved, across all locations in that warehouse, plus outstanding quantity on supplier-order lines in status Approved, Sent, or Partially Received. Outstanding quantity is ordered minus received. Draft quantity MUST NOT be included in projected quantity.
- **FR-006**: When projected quantity is below the minimum, the replenishment quantity MUST be maximum minus projected. The quantity MUST be an integer greater than zero.
- **FR-007**: The job MUST place that line on one Draft order with origin Automatic for the preferred supplier and the warehouse. It MUST add the line to the existing automatic draft for that supplier and warehouse instead of creating a second draft.
- **FR-008**: The job MUST update an existing draft line only when `system_calculated` is true. It MUST NOT change a line an Office Employee has edited.
- **FR-009**: The job MUST NOT create a second line for an item already on that draft order.
- **FR-010**: When the preferred supplier is missing or inactive, or no SupplierItem cost exists, the job MUST write a ReplenishmentException and MUST NOT create an order line.
- **FR-011**: When a manually edited draft line leaves projected stock below the minimum, the job MUST write a `ManualDraftBelowMinimum` exception and MUST NOT create a second line or a second draft.
- **FR-012**: An Office Employee MUST explicitly approve a Draft before it can be sent. Approval sets status to Approved and records `approved_by_employee_id`. Approval MUST NOT send the order.
- **FR-013**: Send MUST be available only from Approved. **Design decision:** send emails the supplier a PDF of the order at the supplier email address. On success, status becomes Sent and `sent_at` is stored. On failure, status stays Approved and the screen shows the failure.
- **FR-014**: The PO number for an automatic order MUST be generated and unique.
- **FR-015**: The job MUST NOT approve or send an order.
- **FR-016**: A Manager MAY read policies, drafts, and exceptions. A Warehouse Worker MUST NOT run approval or send.

## Assumptions

- Minimum and maximum are per item per warehouse. They are not per location. Location capacity is a put-away rule in Feature 12.
- **Design decision:** The scheduled job is the automatic creation mechanism. There is no Create Order button on the replenishment screen.
- **Design decision:** Email with a PDF attachment is the transmission method. No other carrier or EDI method is required.
- **Design decision:** Office Employees type minimum and maximum. Those values are intended to reflect how quickly the item sells, and the system does not derive them.
- Manual orders created in Feature 9 use the same approval and send actions.

## Edge Cases

- Projected quantity is below the minimum and an Approved or Sent order already covers part of the gap. The new draft quantity is only the remaining gap.
- The preferred supplier is inactive.
- The item is inactive. The job skips it.
- Minimum is greater than maximum. The policy save is rejected.
- The supplier email is blank at send time. Send fails and the order stays Approved.
- The same evaluation overlaps itself. The unique draft rule and the line uniqueness rule keep a single draft and a single line.

## Success Criteria

- For projected 15, minimum 20, and maximum 50, the draft line quantity is 35.
- Two evaluations without a stock change produce one automatic draft, not two.
- An order with outstanding quantity 10 and projected quantity including that 10 at or above the minimum produces no additional draft line.
- A missing supplier produces an exception and zero new order lines.
- After approval and before send, status is Approved and `sent_at` is empty. After a successful send, status is Sent and `sent_at` is set.
- No replenishment screen control creates an order by itself. The draft exists because the job ran.

## Key Entities

- **ItemWarehousePolicy**
- **SupplierOrder**
- **SupplierOrderLine**
- **ReplenishmentException**
- **InventoryBalance**
- **Supplier**
- **SupplierItem**

## Initial Data Model

- ItemWarehousePolicy: `item_warehouse_policy_id`, `item_id`, `warehouse_id`, `minimum_quantity`, `maximum_quantity`, `primary_location_id`, `preferred_supplier_id`.
- Unique: (`item_id`, `warehouse_id`).
- At most one Draft SupplierOrder with origin Automatic for a supplier and warehouse.
- ReplenishmentException: `replenishment_exception_id`, `item_id`, `warehouse_id`, `reason`, `created_at`, `resolved_at`.
- Reasons: `NoSupplier`, `InactiveSupplier`, `NoSupplierItemCost`, `ManualDraftBelowMinimum`, `MinimumAboveMaximum`.

## Gherkin AC

### US-10.1 — Monitor inventory against minimum and maximum levels

#### Scenario: An item below the minimum is selected
**Given** an item at a warehouse has minimum 20 and maximum 50
**And** projected inventory for that item and warehouse is 15
**When** the scheduled replenishment evaluation runs
**Then** the system selects the item for replenishment
**And** the replenishment quantity is 35

#### Scenario: Minimum greater than maximum is rejected
**Given** an Office Employee is editing an item-warehouse policy
**When** the employee saves a minimum greater than the maximum
**Then** the system rejects the policy
**And** the previous minimum and maximum remain unchanged

### US-10.2 — Create draft supplier orders automatically

#### Scenario: A draft is created without a create-order action
**Given** projected inventory is below the minimum
**And** the item has an active preferred supplier and a supplier item cost
**And** that supplier and warehouse have no automatic draft
**When** the scheduled evaluation runs
**Then** the system creates one Draft supplier order with origin Automatic
**And** the order contains a line for the replenishment quantity
**And** no employee selected Create Order

#### Scenario: Lines for the same supplier and warehouse share one draft
**Given** two items at the same warehouse use the same preferred supplier
**And** both are below their minimums
**When** the scheduled evaluation runs
**Then** the system stores both lines on one Draft order for that supplier and warehouse

### US-10.3 — Avoid duplicate replenishment orders

#### Scenario: A second evaluation does not create a second draft
**Given** an automatic draft line already contains the current replenishment quantity
**And** projected inventory has not changed
**When** the scheduled evaluation runs again
**Then** the system keeps the same draft order
**And** the system does not create another draft for that supplier and warehouse

#### Scenario: Outstanding supplier quantity reduces the new order
**Given** minimum is 20 and maximum is 50
**And** on-hand minus reserved is 10
**And** a Sent order still has 10 units outstanding
**When** the scheduled evaluation runs
**Then** projected inventory is 20
**And** the system does not add another replenishment line

### US-10.4 — Review exceptions

#### Scenario: A missing supplier creates an exception
**Given** projected inventory is below the minimum
**And** the item-warehouse policy has no preferred supplier
**When** the scheduled evaluation runs
**Then** the system records a NoSupplier exception
**And** the system does not create a supplier-order line for that item

### US-10.5 — Approve and send an order

#### Scenario: Approval does not send the order
**Given** an automatic supplier order is Draft
**When** an Office Employee approves it
**Then** the system sets the status to Approved
**And** the system records the approving employee
**And** the system does not record a sent time

#### Scenario: A successful send records transmission
**Given** an Approved supplier order has a supplier email address
**When** an Office Employee chooses Send
**Then** the system emails the order PDF to that supplier
**And** the system sets the status to Sent
**And** the system records the sent time

#### Scenario: A failed send leaves the order approved
**Given** an Approved supplier order has no supplier email address
**When** an Office Employee chooses Send
**Then** the system does not set the status to Sent
**And** the order remains Approved
**And** the screen shows that the order was not sent

## Data Ownership

- ItemWarehousePolicy is owned by purchasing and is maintained by an Office Employee.
- The scheduled job may create and update automatic Draft lines that are still system calculated. It MUST NOT approve, send, or edit manual quantities.
- Approval and send are Office Employee actions.
- Supplier order documents remain the SupplierOrder records owned with Feature 9.

## API Requirements

- `GET /item-warehouse-policies?warehouse_id={id}` — list policies. Roles: Office Employee, Manager.
- `PUT /item-warehouse-policies/{item_id}/{warehouse_id}` — create or update minimum, maximum, primary location, and preferred supplier. Role: Office Employee.
- `GET /replenishment/drafts` — list automatic and manual drafts waiting for approval. Roles: Office Employee, Manager.
- `GET /replenishment/exceptions` — list unresolved exceptions. Roles: Office Employee, Manager.
- `POST /supplier-orders/{id}/approve` — Draft to Approved. Role: Office Employee.
- `POST /supplier-orders/{id}/send` — Approved to Sent after successful email. Role: Office Employee.
- There is no user-facing create-order endpoint on this feature. Manual create remains `POST /supplier-orders` in Feature 9. The scheduled job is internal and is not a button.
- HTTP 400 validation, HTTP 401 no session, HTTP 403 role denied, HTTP 404 not found, HTTP 409 when the status does not allow approve or send, or when a second automatic draft would be created.

## Screen Requirements

- **Stock Policy screen**: for one item and warehouse, edit minimum, maximum, primary location, and preferred supplier.
- **Replenishment Review screen**: drafts created by the job or entered manually, showing supplier, warehouse, item, projected quantity, minimum, maximum, and draft quantity. Actions are Approve and Send. There is no Create Order action.
- **Exception list**: item, warehouse, and reason. The Office Employee corrects the supplier or policy from the supplier and policy screens.
- **Image status:** no screen image is stored for this feature. The review screen is specified and is not claimed to be drawn.

## Definition of Done

- Automatic creation, duplicate prevention, approval, and send are separate and each has a scenario.
- Projected quantity matches `docs/data-model.md`.
- The email PDF transmission is labeled as a design decision.
- No reference points outside `Final-Warehouse/`.

## Out of Scope

- Calculating minimum and maximum from sales history.
- Sending an order without an Office Employee approval.
- EDI and supplier portals.
- Creating the draft only after an employee presses Create Order.
