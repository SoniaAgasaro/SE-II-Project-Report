# Feature: Put Away Received Items

**Feature ID:** 12  
**Branch pattern:** `feature/12-put-away-received-items`  
**Status:** Final  
**Created:** 2026-10-13  
**Updated:** 2026-12-02  
**Input:** Guide Warehouse Workers through moving received items from the receiving location to appropriate primary picking or reserve storage locations while maintaining accurate inventory balances.

## User Stories

### US-12.1: View directed put-away instructions

**As a** Warehouse Worker  
**I want to** receive instructions identifying the item, quantity, source, and destination location  
**So that** I can store received products without searching for an appropriate location manually.

**Priority:** P1  
**Independent test:** Open a finalized receipt containing 20 units and verify that the system displays the item, receiving location, recommended destination, quantity, and location directions.

### US-12.2: Replenish a primary picking location

**As a** Warehouse Worker  
**I want to** place received stock in its primary picking location when replenishment is required  
**So that** sufficient inventory is available for customer order picking.

**Priority:** P1  
**Independent test:** Configure a primary location with a target quantity of 50 units and a current quantity of 30 units. Verify that the system recommends moving up to 20 units, subject to available stock and location capacity.

### US-12.3: Use reserve storage

**As a** Warehouse Worker  
**I want to** receive directions to an appropriate reserve location when the primary location is full or sufficiently stocked  
**So that** remaining products are stored safely and efficiently.

**Priority:** P1  
**Independent test:** Set the primary location to its target quantity and verify that the system recommends an eligible reserve location with sufficient capacity.

### US-12.4: Confirm put-away movements

**As a** Warehouse Worker  
**I want to** verify the item and destination using barcode scanning and confirm the quantity moved  
**So that** inventory records accurately reflect the physical movement.

**Priority:** P1  
**Independent test:** Confirm a movement of 10 units and verify that the receiving balance decreases by 10, the destination balance increases by 10, and the receipt line's quantity put away increases by 10.

### US-12.5: Handle put-away exceptions

**As a** Warehouse Worker  
**I want to** report unavailable locations, incorrect scans, and insufficient storage capacity  
**So that** I can complete put-away without creating inaccurate inventory records.

**Priority:** P1  
**Independent test:** Report a recommended destination as unavailable and verify that the system recommends another eligible location without changing inventory.

## Functional Requirements

- **FR-001**: The system MUST display outstanding put-away work generated from finalized receipts in Feature 11.
- **FR-002**: Put-away MUST only be performed by an authorized Warehouse Worker assigned to the relevant warehouse.
- **FR-003**: The system MUST display the receipt reference, item SKU, item description, receiving location, received quantity, quantity already put away, and remaining quantity.
- **FR-004**: The system MUST calculate the remaining quantity as `quantity_received - quantity_put_away`.
- **FR-005**: The system MUST distinguish Receiving, Primary, Reserve, and Shipping Staging locations.
- **FR-006**: The system MUST recommend the item's configured primary location when its physical stock is below its configured primary target and capacity is available.
- **FR-007**: The recommended primary quantity MUST NOT exceed the remaining received quantity, the primary replenishment requirement, or the available destination capacity.
- **FR-008**: When the primary location reaches its target quantity or available capacity, the system MUST recommend an eligible reserve location for the remaining stock.
- **FR-009**: The system MUST exclude inactive, blocked, incompatible, or full locations from destination recommendations.
- **FR-010**: When multiple eligible locations exist, the system MUST use the configured warehouse location sequence and location code to determine the recommended destination.
- **FR-011**: The system MUST provide directions identifying the destination warehouse, aisle, rack, shelf, and bin where applicable.
- **FR-012**: The system MUST display ordered put-away instructions identifying the current task and the next destination.
- **FR-013**: The system MUST require verification of the item SKU or UPC and destination location barcode before confirming a movement.
- **FR-014**: The system MUST reject an incorrect item or destination scan without changing inventory.
- **FR-015**: The system MUST allow partial put-away when only part of the received quantity can be stored at the recommended destination.
- **FR-016**: The system MUST validate that the movement quantity is a positive integer and does not exceed the outstanding receipt quantity or available receiving-location inventory.
- **FR-017**: Confirming put-away MUST decrease physical inventory at the receiving location and increase physical inventory at the destination by the same quantity.
- **FR-018**: Put-away MUST NOT increase or decrease total warehouse on-hand inventory.
- **FR-019**: Put-away MUST NOT change reserved inventory quantities.
- **FR-020**: The system MUST update `ReceiptLine.quantity_put_away` and record an immutable InventoryTransaction for the movement.
- **FR-021**: The inventory movement and receipt-line update MUST occur within one database transaction.
- **FR-022**: The system MUST prevent concurrent workers from moving the same outstanding received units by locking and revalidating the relevant receipt and inventory records.
- **FR-023**: Repeating a confirmed movement request with the same idempotency key MUST return the original result without recording another movement.
- **FR-024**: The system MUST allow the worker to report an unavailable destination and request another eligible location.
- **FR-025**: If no suitable destination exists, the system MUST leave the remaining inventory at the receiving location and notify the worker that manager assistance is required.
- **FR-026**: Put-away work MUST be marked complete when the entire accepted received quantity has been moved.

## Assumptions

- Receiving inventory is created only when a receipt is finalized in Feature 11.
- Warehouse Workers use handheld scanners or mobile devices.
- Locations have unique location codes within their warehouse.
- Primary locations are used for routine picking, while reserve locations hold additional stock.
- **Design decision:** The primary replenishment target is configured for the item and its primary location. It is separate from the warehouse-level minimum and maximum quantities used for automatic supplier replenishment.
- **Design decision:** Location capacity is expressed in compatible storage units. A destination must have sufficient remaining capacity for the quantity being moved.
- **Design decision:** Put-away directions use configured warehouse location identifiers and location sequences rather than GPS navigation.
- A worker may request an alternative destination, but the alternative must satisfy the same validation rules.

## Edge Cases

- A worker attempts to move more units than remain on the receipt line.
- A recommended primary location becomes full before confirmation.
- A worker scans an incorrect item barcode.
- A worker scans an incorrect destination location.
- Two workers attempt to put away the same received quantity simultaneously.
- A network interruption occurs after the movement is committed.
- The item does not have a configured primary location.
- No eligible reserve location has sufficient capacity.
- A recommended location is blocked or physically inaccessible.
- The worker attempts to move inventory to another warehouse.
- A finalized receipt contains zero accepted units.

## Success Criteria

- Every outstanding put-away task displays the item, quantity, source, and recommended destination.
- A primary location receives only the quantity needed to reach its target, subject to available capacity.
- Remaining received stock is directed to eligible reserve storage.
- Moving 10 units decreases the source balance by 10 and increases the destination balance by 10.
- Total warehouse on-hand inventory remains unchanged after put-away.
- The receipt line's quantity put away never exceeds its received quantity.
- Repeated confirmation requests do not create duplicate movements.
- Incorrect barcode scans do not modify inventory.
- Concurrent put-away operations cannot create negative inventory or exceed destination capacity.
- Completed receipt lines no longer appear as outstanding put-away work.

## Key Entities

- **Receipt**: Finalized record of a supplier delivery.
- **ReceiptLine**: Received item, accepted quantity, and quantity already put away.
- **Item**: Product being moved.
- **Location**: Receiving, primary, reserve, or shipping staging location.
- **ItemLocationPolicy**: Configured primary location and replenishment target.
- **InventoryBalance**: Physical and reserved inventory quantities at a location.
- **InventoryTransaction**: Immutable record of inventory movement.
- **Warehouse**: Warehouse where the movement occurs.
- **Employee**: Authorized Warehouse Worker performing the movement.

## Initial Data Model

The authoritative entity definitions and inventory rules are maintained in [Integrated Data Model](../docs/data-model.md).

- Receipt: `receipt_id`, `supplier_order_id`, `warehouse_id`, `receiving_location_id`, `status`, `finalized_at`.
- ReceiptLine: `receipt_line_id`, `receipt_id`, `item_id`, `quantity_received`, `quantity_put_away`.
- Location: `location_id`, `warehouse_id`, `location_code`, `location_type`, `active_status`, capacity and location sequence information.
- ItemLocationPolicy: item, warehouse, primary location, and primary replenishment target.
- InventoryBalance: item, location, `quantity_on_hand`, `quantity_reserved`.
- InventoryTransaction: transaction identifier, transaction type, item, source location, destination location, quantity, employee, receipt-line reference, transaction time, and idempotency information.

Put-away work is derived from finalized receipt lines where `quantity_put_away` is less than `quantity_received`.

Inventory movements use the shared InventoryTransaction entity rather than a separate duplicate movement history.

## Gherkin AC

### US-12.1 — View directed put-away instructions

#### Scenario: Worker receives put-away directions

**Given** a finalized receipt contains 20 units awaiting put-away  
**And** the item has an eligible storage location  
**When** the Warehouse Worker opens the put-away worklist  
**Then** the system displays the item SKU and description  
**And** displays the receiving location and recommended destination  
**And** displays the quantity to move and applicable aisle, rack, shelf, and bin directions.

### US-12.2 — Replenish a primary picking location

#### Scenario: Primary location requires replenishment

**Given** an item has a primary target quantity of 50 units  
**And** the primary location contains 30 units  
**And** 25 received units are awaiting put-away  
**And** the primary location has capacity for at least 20 additional units  
**When** the system generates put-away instructions  
**Then** it recommends moving 20 units to the primary location  
**And** recommends reserve storage for the remaining 5 units when available.

### US-12.3 — Use reserve storage

#### Scenario: Primary location is sufficiently stocked

**Given** the primary location has reached its configured target  
**And** an eligible reserve location has sufficient capacity  
**When** the worker requests a put-away destination  
**Then** the system recommends the reserve location  
**And** displays the quantity and directions to that location.

### US-12.4 — Confirm put-away movements

#### Scenario: Successful inventory transfer

**Given** 20 units are awaiting put-away at the receiving location  
**And** the destination contains 5 units  
**When** the worker verifies the item and destination and confirms a movement of 10 units  
**Then** the receiving-location quantity decreases by 10  
**And** the destination quantity becomes 15  
**And** the receipt line's quantity put away increases by 10  
**And** an immutable inventory transaction is recorded  
**And** total warehouse inventory remains unchanged.

#### Scenario: Incorrect destination barcode

**Given** the worker has an assigned put-away destination  
**When** the worker scans a different location barcode  
**Then** the system rejects the scan  
**And** displays the expected destination  
**And** no inventory quantities change.

#### Scenario: Duplicate movement confirmation

**Given** a put-away movement has already been confirmed with an idempotency key  
**When** the client repeats the same confirmation request  
**Then** the system returns the original movement result  
**And** inventory is not moved a second time.

#### Scenario: Concurrent put-away requests

**Given** a receipt line has 10 units remaining for put-away  
**When** two workers simultaneously attempt to confirm movements of 10 units each  
**Then** only one movement succeeds  
**And** the other request receives a conflict response  
**And** the receipt quantity put away does not exceed the received quantity.

### US-12.5 — Handle put-away exceptions

#### Scenario: Recommended location is unavailable

**Given** the system has recommended a primary location  
**When** the worker reports that the location is inaccessible  
**Then** the system searches for another eligible location  
**And** displays updated put-away directions when one is available  
**And** does not change inventory until a movement is confirmed.

#### Scenario: No suitable storage location exists

**Given** received stock is awaiting put-away  
**And** no eligible storage location has sufficient capacity  
**When** the worker requests a destination  
**Then** the system displays a storage capacity warning  
**And** leaves the remaining inventory at the receiving location  
**And** indicates that manager assistance is required.

## Data Ownership

- Warehouse Operations owns the put-away process.
- Receipt and ReceiptLine are created and finalized by Feature 11.
- Feature 12 is authorized to update `ReceiptLine.quantity_put_away`.
- InventoryBalance and InventoryTransaction follow the shared inventory rules established in Feature 4 and the integrated data model.
- Only Warehouse Workers assigned to the relevant warehouse may confirm put-away movements.
- Managers may review outstanding work and inventory movement history.
- Historical inventory transactions MUST NOT be edited or deleted.
- Corrections must use an authorized inventory adjustment or compensating transaction.

## API Requirements

- `GET /put-away/worklist` — retrieve outstanding put-away work for the assigned warehouse.
- `GET /put-away/suggestions?receipt_line_id={id}` — retrieve eligible destinations, recommended quantities, and location directions.
- `POST /put-away/movements` — confirm a put-away movement.
- `POST /put-away/suggestions/alternative` — request an alternative destination when the recommended location is unavailable.

Movement requests must include the receipt-line identifier, item identifier, source location, destination location, quantity, barcode verification information, and idempotency key.

The server MUST obtain the employee identity from the authenticated session.

The movement transaction MUST lock and revalidate the receipt line, source inventory balance, destination inventory balance, and applicable destination capacity.

Authorization:

- Warehouse Worker: Read and execute put-away tasks within assigned warehouses.
- Manager: Read put-away work and movement history within authorized warehouses.
- Driver: No put-away access.

HTTP responses:

- `200 OK` — successful retrieval or previously completed idempotent request.
- `201 Created` — movement successfully recorded.
- `400 Bad Request` — invalid quantity, item, or destination.
- `401 Unauthorized` — authentication required.
- `403 Forbidden` — role or warehouse access denied.
- `404 Not Found` — receipt line, item, or location not found.
- `409 Conflict` — insufficient stock, insufficient capacity, or concurrent modification.

## Screen Requirements

### Put-Away Worklist Screen

- Warehouse and signed-in employee.
- Receipt or PO reference.
- Item SKU and description.
- Received quantity.
- Quantity already put away.
- Remaining quantity.
- Current task status.
- Start Put-Away action.

### Directed Put-Away Screen

- Current item and barcode.
- Source receiving location.
- Recommended destination displayed prominently.
- Aisle, rack, shelf, and bin directions.
- Primary or reserve location indicator.
- Recommended movement quantity.
- Available destination capacity.
- Item barcode scan field.
- Destination barcode scan field.
- Actual movement quantity.
- Confirm Movement button.
- Request Alternative Location button.
- Progress indicator and next task.

Example directions:

Receiving Dock 01 → Aisle 03 → Rack B → Shelf 02 → Bin 04.

The screen must display clear validation messages for incorrect scans, insufficient quantities, unavailable destinations, and successful movement confirmation.

The final UI mockup must be stored inside `Final-Warehouse/docs/UI/` and linked from this section. The mockup is pending and is not claimed to be completed.

## Definition of Done

- Directed put-away requirements are documented.
- Primary and reserve destination selection rules are defined.
- All five user stories have corresponding Gherkin acceptance criteria.
- Receiving and put-away inventory effects are consistent with Feature 11.
- Partial movements, concurrency, and duplicate confirmation are addressed.
- Warehouse authorization and API validation are specified.
- The specification references the authoritative integrated data model.
- The final put-away UI mockup must be added and linked before submission.

## Out of Scope

- Automated conveyor belt routing.
- Forklift telematics integration.
- Robotic storage and retrieval systems.
- GPS-based indoor navigation.
- Automatic physical relocation of inventory.
- Inter-warehouse inventory transfers.