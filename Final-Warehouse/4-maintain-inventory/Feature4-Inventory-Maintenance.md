# Feature: Inventory Maintenance and Counting

**Feature ID:** 4
**Branch pattern:** `feature/4-inventory-maintenance-counting`
**Status:** Final
**Created:** 2026-10-13
**Updated:** 2026-12-02
**Input:** View stock by location, record physical counts, post approved adjustments, and move unreserved stock inside a warehouse.

## User Stories

### US-4.1: View inventory by location
**As a** Warehouse Worker
**I want to** see on-hand, reserved, and available quantities for an item at a location
**So that** I can find stock without changing it.

**Priority:** P1
**Independent test:** Given a balance with on-hand 10 and reserved 4, the lookup shows on-hand 10, reserved 4, and available 6.

### US-4.2: Count inventory
**As a** Warehouse Worker
**I want to** record the quantity I physically count at a location
**So that** a manager can compare it with the recorded on-hand quantity.

**Priority:** P1
**Independent test:** Enter a counted quantity of 8 where on-hand is 10 and confirm the count stores 8, 10, and a difference of 2 without changing the balance.

### US-4.3: Adjust inventory
**As a** Manager
**I want to** post an approved adjustment that matches a count difference
**So that** the recorded on-hand quantity becomes correct and the change stays in history.

**Priority:** P1
**Independent test:** Approve a decrease of 2 against on-hand 10 and confirm on-hand becomes 8 and one Adjustment transaction exists.

### US-4.4: Move inventory
**As a** Warehouse Worker
**I want to** move unreserved quantity from one location to another in the same warehouse
**So that** both locations show the stock where it now sits.

**Priority:** P1
**Independent test:** Move 3 units from a location with available quantity 5 and confirm the source decreases by 3, the destination increases by 3, and reserved quantities are unchanged.

## Functional Requirements

- **FR-001**: The system MUST track each balance by `item_id` and `location_id` with `quantity_on_hand`, `quantity_reserved`, and `version`.
- **FR-002**: Available quantity MUST be calculated as on-hand minus reserved. It MUST NOT be edited on the screen.
- **FR-003**: A Warehouse Worker MUST be able to read balances only for warehouses assigned to that worker. An Office Employee or Manager MAY read every warehouse.
- **FR-004**: A Warehouse Worker MUST be able to record an InventoryCount. The count MUST store the counted quantity, the on-hand quantity at that moment, the worker, and the time. The count MUST NOT change InventoryBalance.
- **FR-005**: A counted quantity MUST be an integer greater than or equal to zero.
- **FR-006**: A Manager or Office Employee MUST post an adjustment as an `Adjustment` inventory transaction. A Warehouse Worker MUST NOT post an adjustment.
- **FR-007**: An adjustment MUST be rejected when it would make on-hand negative or less than reserved.
- **FR-008**: A Warehouse Worker MUST be able to record a manual move of unreserved quantity between two active locations in the same warehouse.
- **FR-009**: A manual move MUST decrease source on-hand and increase destination on-hand by the same quantity in one transaction, and it MUST NOT change reserved quantity.
- **FR-010**: A manual move MUST be rejected when the quantity is greater than available quantity at the source.
- **FR-011**: The system MUST NOT accept a direct edit of a balance. Receiving, put-away, allocation, picking, and shipping change balances only through the transactions in `docs/data-model.md`.
- **FR-012**: Every adjustment and manual move MUST insert an immutable InventoryTransaction with the employee and the idempotency key. Replaying the key MUST NOT insert a second transaction.
- **FR-013**: A cross-warehouse move MUST be rejected.

## Assumptions

- Counts are informational until a Manager or Office Employee posts an adjustment.
- **Design decision:** Only unreserved quantity can be moved manually. Reserved quantity stays with the customer order that allocated it.
- The worker's warehouse assignment comes from Feature 7.

## Edge Cases

- A count is entered where no balance row exists. The recorded quantity is zero, and the count is stored.
- A move quantity is greater than available quantity.
- An adjustment would drop on-hand below reserved quantity.
- Two workers move the same source balance at the same time. One commit wins and the other receives HTTP 409.
- A worker scans a location in a warehouse they are not assigned to.

## Success Criteria

- Lookup displays on-hand, reserved, and available, and available equals on-hand minus reserved on every tested balance.
- Saving a count changes no balance quantity.
- A valid adjustment changes on-hand by the approved amount and writes exactly one Adjustment transaction.
- A valid move changes the two on-hand quantities by equal and opposite amounts and leaves reserved quantities unchanged.
- An over-move, a negative result, and a second submit of the same idempotency key do not create a second change.

## Key Entities

- **InventoryBalance**
- **InventoryCount**
- **InventoryTransaction**
- **Location**
- **Item**
- **Employee**

## Initial Data Model

- InventoryBalance: `inventory_balance_id`, `item_id`, `location_id`, `quantity_on_hand`, `quantity_reserved`, `version`. Unique on (`item_id`, `location_id`).
- InventoryCount: `inventory_count_id`, `item_id`, `location_id`, `counted_quantity`, `recorded_quantity`, `employee_id`, `counted_at`, `adjustment_transaction_id`.
- InventoryTransaction type `Adjustment` or `ManualMove`, with `idempotency_key` unique.
- Balance rules in `docs/data-model.md` apply.

## Gherkin AC

### US-4.1 — View inventory by location

#### Scenario: On-hand and reserved quantities are shown
**Given** a Warehouse Worker is signed in and assigned to the warehouse
**And** an item at a location has on-hand 10 and reserved 4
**When** the worker looks up that item and location
**Then** the system shows on-hand 10, reserved 4, and available 6
**And** the balance quantities are unchanged

### US-4.2 — Count inventory

#### Scenario: A physical count does not change the balance
**Given** an item at a location has on-hand 10
**When** a Warehouse Worker records a counted quantity of 8
**Then** the system stores counted quantity 8 and recorded quantity 10
**And** the on-hand quantity remains 10

#### Scenario: A negative count is rejected
**Given** a Warehouse Worker is entering a count
**When** the worker submits a counted quantity below zero
**Then** the system rejects the count
**And** no count row is stored

### US-4.3 — Adjust inventory

#### Scenario: An approved adjustment is posted
**Given** a count shows two units fewer than on-hand
**And** a Manager is signed in
**When** the manager posts an adjustment of minus 2 with an idempotency key
**Then** the system decreases on-hand by 2
**And** the system writes one Adjustment transaction naming that manager

#### Scenario: An adjustment below reserved quantity is rejected
**Given** a location has on-hand 10 and reserved 8
**When** a Manager submits an adjustment that would reduce on-hand below 8
**Then** the system rejects the adjustment
**And** the balance and transaction history are unchanged

### US-4.4 — Move inventory

#### Scenario: Unreserved inventory is moved
**Given** a source location has on-hand 10 and reserved 4
**And** the destination is an active location in the same warehouse
**When** a Warehouse Worker moves 3 units
**Then** the source on-hand decreases by 3
**And** the destination on-hand increases by 3
**And** both reserved quantities stay the same

#### Scenario: A move larger than available quantity is rejected
**Given** a source location has available quantity 6
**When** a Warehouse Worker submits a move of 7
**Then** the system rejects the move
**And** both balances are unchanged

## Data Ownership

- InventoryBalance, InventoryCount, and InventoryTransaction are operational data.
- Warehouse Workers may read balances, record counts, and move unreserved stock in assigned warehouses.
- Managers and Office Employees may post adjustments.
- No role may type a new on-hand quantity directly into the balance.

## API Requirements

- `GET /inventory?item_id={id}&location_id={id}` — read one balance. Roles: Warehouse Worker in the location's warehouse, Office Employee, Manager.
- `POST /inventory/counts` — record a count. Role: Warehouse Worker in that warehouse. Body: item, location, counted quantity.
- `POST /inventory/adjustments` — post an adjustment. Roles: Manager, Office Employee. Body: item, location, signed quantity, count id when used, idempotency key.
- `POST /inventory/movements` — manual move. Role: Warehouse Worker in that warehouse. Body: item, source location, destination location, quantity, idempotency key.
- The server locks the balance rows, checks the rules, and commits the transaction and balance together.
- HTTP 400 validation, HTTP 401 no session, HTTP 403 role or warehouse denied, HTTP 404 unknown item or location, HTTP 409 stale version or a move conflict. A repeated idempotency key returns the original result with no second transaction.

## Screen Requirements

- **Inventory Lookup screen**: item and location search; on-hand, reserved, and available.
- **Count screen**: counted quantity, recorded on-hand, and the difference. Save does not change the balance.
- **Adjustment screen**: difference, reason, and confirm. Visible to Manager and Office Employee.
- **Move screen**: source, destination, and quantity, with the available quantity shown before confirm.
- **Image status:** no screen image is stored for this feature. These screens are specified and are not claimed to be drawn.

## Definition of Done

- Count, adjustment, and move each have a matching Gherkin scenario.
- The specification does not decrement stock for picking or shipping. Those steps are Features 14 and 15.
- Authorization, warehouse scope, and idempotency are stated.
- No reference points outside `Final-Warehouse/`.

## Out of Scope

- Cycle-count scheduling.
- RFID.
- Moving reserved quantity or moving stock to another warehouse.
- Receiving, put-away, allocation, picking, and shipment deductions.
