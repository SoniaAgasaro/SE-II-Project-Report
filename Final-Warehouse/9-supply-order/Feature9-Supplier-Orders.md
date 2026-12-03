# Feature: Supplier Order Maintenance

**Feature ID:** 9
**Branch pattern:** `feature/9-supplier-order-maintenance`
**Status:** Final
**Created:** 2026-10-13
**Updated:** 2026-12-02
**Input:** Create and correct supplier orders by hand, and cancel an order that has not been received.

Automatic creation of draft orders is specified in Feature 10. This feature maintains the supplier-order document those drafts use.

## User Stories

### US-9.1: Add a supplier order
**As an** Office Employee
**I want to** create a supplier order for one supplier and one warehouse
**So that** the warehouse has a purchase order to receive against.

**Priority:** P1
**Independent test:** Save a manual order with one line and confirm the status is Draft, the origin is Manual, and the line stores the supplier's current unit cost.

### US-9.2: Update a supplier order
**As an** Office Employee
**I want to** change lines on a draft or approved order before it is sent
**So that** the supplier is asked for the corrected quantity.

**Priority:** P1
**Independent test:** Change a draft line quantity from 10 to 12, save, and confirm the read returns 12 and `system_calculated` is false.

### US-9.3: Cancel an unreceived supplier order
**As an** Office Employee
**I want to** cancel an order that has no finalized receipt
**So that** the warehouse does not receive against an order that is no longer wanted.

**Priority:** P1
**Independent test:** Cancel a sent order with no receipt and confirm the status is Cancelled and the order remains readable.

## Functional Requirements

- **FR-001**: The system MUST allow an Office Employee to create a manual supplier order in status `Draft` with origin `Manual`.
- **FR-002**: Each supplier order MUST belong to one active supplier and one active warehouse.
- **FR-003**: `po_number` MUST be unique. The Office Employee enters it for a manual order. Feature 10 generates it for an automatic order.
- **FR-004**: Each line MUST reference one active item, a `quantity_ordered` greater than zero, and a `unit_cost` copied from the current SupplierItem.
- **FR-005**: An item MUST appear at most once on one supplier order.
- **FR-006**: Lines MAY be added, changed, or removed only while status is `Draft` or `Approved` and no receipt has been finalized.
- **FR-007**: An Office Employee edit of a line quantity MUST set `system_calculated` to false so the replenishment job does not overwrite that quantity.
- **FR-008**: The system MUST NOT change `quantity_received`. Feature 11 increases it when a receipt is finalized.
- **FR-009**: Cancel is allowed from `Draft`, `Approved`, or `Sent` only when no receipt for that order is `Finalized`. Status becomes `Cancelled` and the order remains stored.
- **FR-010**: An order with a finalized receipt MUST NOT be deleted or cancelled. Further receipts continue until the order is `Received` or the remaining quantity is left recorded as a shortage on the receipt.
- **FR-011**: A Warehouse Worker MUST NOT create or edit a supplier order. A Warehouse Worker MAY read an order in an assigned warehouse during receiving. A Manager MAY read supplier orders.

## Assumptions

- One supplier order is for one warehouse. A second warehouse requires a second order.
- **Design decision:** Manual orders start as Draft and still require approval and sending in Feature 10 before the supplier is notified. This keeps one approval path for manual and automatic orders.
- Status names and allowed transitions are defined in `docs/data-model.md`.

## Edge Cases

- The quantity is zero or negative.
- The item or supplier is inactive.
- No SupplierItem cost exists for the supplier and item.
- The PO number already exists.
- An employee edits an order after a receipt is finalized.
- An employee cancels an order that is `PartiallyReceived`.

## Success Criteria

- A manual save creates one Draft order and one line whose unit cost equals the SupplierItem cost.
- An edit of a sent or partially received order does not change ordered quantity.
- Cancel of an unreceived order leaves the order readable with status Cancelled.
- Cancel of an order with a finalized receipt is rejected and the receipt totals are unchanged.
- A repeated item on the same order is rejected.

## Key Entities

- **SupplierOrder**
- **SupplierOrderLine**
- **Supplier**
- **SupplierItem**
- **Warehouse**
- **Item**

## Initial Data Model

- SupplierOrder: `supplier_order_id`, `supplier_id`, `warehouse_id`, `po_number`, `order_date`, `status`, `origin`, `created_by_employee_id`, `approved_by_employee_id`, `sent_at`.
- SupplierOrderLine: `supplier_order_line_id`, `supplier_order_id`, `item_id`, `quantity_ordered`, `quantity_received`, `unit_cost`, `system_calculated`.
- Unique: `po_number`; (`supplier_order_id`, `item_id`).
- `quantity_received` starts at zero on create.

## Gherkin AC

### US-9.1 — Add a supplier order

#### Scenario: A manual supplier order is created
**Given** an active supplier, an active warehouse, and an active item with a SupplierItem cost of 4.50
**When** an Office Employee saves a new order with PO number PO-100 and a quantity of 10
**Then** the system stores a Draft order with origin Manual
**And** the line stores quantity ordered 10, quantity received 0, and unit cost 4.50

#### Scenario: A zero quantity is rejected
**Given** an Office Employee is entering a supplier-order line
**When** the employee saves a quantity of zero or less
**Then** the system rejects the line
**And** the order is not stored with that line

### US-9.2 — Update a supplier order

#### Scenario: A draft quantity is corrected
**Given** a Draft supplier-order line has quantity 10
**When** an Office Employee changes the quantity to 12 and saves
**Then** the system stores quantity ordered 12
**And** the line is marked not system calculated

#### Scenario: A received order cannot be edited
**Given** a supplier order has a finalized receipt
**When** an Office Employee changes an ordered quantity
**Then** the system rejects the change
**And** the ordered and received quantities stay as they were

### US-9.3 — Cancel an unreceived supplier order

#### Scenario: An unreceived order is cancelled
**Given** a Sent supplier order has no finalized receipt
**When** an Office Employee cancels the order
**Then** the system sets the status to Cancelled
**And** the order remains readable

#### Scenario: An order with receipt history is not cancelled
**Given** a supplier order has a finalized receipt
**When** an Office Employee attempts to cancel or delete the order
**Then** the system rejects the request
**And** the order and the receipt remain stored

## Data Ownership

- SupplierOrder and SupplierOrderLine are owned by purchasing.
- An Office Employee may create manual orders, edit Draft and Approved orders, and cancel orders that have no finalized receipt.
- The Feature 10 job may insert or update automatic draft lines that are still system calculated.
- Feature 11 may update `quantity_received` only by finalizing a receipt.

## API Requirements

- `GET /supplier-orders` — list. Query `status`, `supplier_id`, and `warehouse_id`. Roles: Office Employee and Manager for every warehouse. Warehouse Worker for an assigned warehouse.
- `GET /supplier-orders/{id}` — read the order and lines. Same scope as the list.
- `POST /supplier-orders` — create a manual Draft. Role: Office Employee. Body: supplier, warehouse, PO number, and lines.
- `PUT /supplier-orders/{id}` — replace lines on a Draft or Approved order with no finalized receipt. Role: Office Employee.
- `PATCH /supplier-orders/{id}/cancel` — cancel when no receipt is finalized. Role: Office Employee.
- Approval and sending are Feature 10 endpoints. They are not repeated here.
- HTTP 400 validation, HTTP 401 no session, HTTP 403 role or warehouse denied, HTTP 404 not found, HTTP 409 duplicate PO number, duplicate item, or a change that violates status rules.

## Screen Requirements

- **Supplier Order screen**: supplier, warehouse, PO number, order date, origin, and status. The line grid shows item, quantity ordered, quantity received, and unit cost. Add, change, and remove lines are available only in Draft or Approved before any finalized receipt.
- Status values shown are Draft, Approved, Sent, Partially Received, Received, and Cancelled.
- **Image status:** no screen image is stored for this feature.

## Definition of Done

- Status transitions match `docs/data-model.md`.
- Manual maintenance is distinguished from automatic creation in Feature 10.
- Each user story has a matching scenario.
- No reference points outside `Final-Warehouse/`.

## Out of Scope

- The scheduled creation of draft orders, approval, and email transmission. Those are Feature 10.
- Receiving quantities. Those are Feature 11.
- Currency conversion.
