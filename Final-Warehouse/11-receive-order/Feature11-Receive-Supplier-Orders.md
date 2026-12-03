# Feature: Receive Supplier Orders

**Feature ID:** 11
**Branch pattern:** `feature/11-receive-supplier-orders`
**Status:** Final
**Created:** 2026-10-13
**Updated:** 2026-12-02
**Input:** Record what arrives against a supplier order and increase on-hand quantity at the receiving location exactly once per finalized receipt.

## User Stories

### US-11.1: Start receiving a supplier shipment
**As a** Warehouse Worker
**I want to** open a supplier order by its PO number
**So that** I record the delivery against the order that was sent.

**Priority:** P1
**Independent test:** Enter a PO number for a Sent order in the worker's warehouse and confirm the screen shows the supplier and each ordered quantity.

### US-11.2: Record received items
**As a** Warehouse Worker
**I want to** identify each item and enter the quantity that arrived
**So that** the receipt shows what physically arrived, including a shortage or overage.

**Priority:** P1
**Independent test:** Enter 8 against an ordered quantity of 10 and confirm the line is stored as quantity received 8 with discrepancy Short before finalizing.

### US-11.3: Record who received the shipment and where
**As a** Warehouse Worker
**I want to** record my identity and the receiving location
**So that** the receipt can be traced to a person and a door.

**Priority:** P1
**Independent test:** Finalize a receipt and confirm it stores the signed-in worker and the warehouse receiving location.

### US-11.4: Finalize a receipt once
**As a** Warehouse Worker
**I want** the system to increase receiving-location inventory only when I finalize, and only once
**So that** a repeated confirm cannot receive the same units twice.

**Priority:** P1
**Independent test:** Finalize a receipt for 8 units, submit the same idempotency key again, and confirm on-hand increased by 8 once and the second response does not add another transaction.

## Functional Requirements

- **FR-001**: A Warehouse Worker MUST identify a supplier order by `po_number` and MUST see the supplier, warehouse, and remaining quantities.
- **FR-002**: The worker MUST be assigned to the order's warehouse. An order for another warehouse MUST be rejected with HTTP 403.
- **FR-003**: Receiving MUST be allowed for status Sent or Partially Received. Draft, Approved, Cancelled, and Received orders MUST be rejected for a new receipt.
- **FR-004**: The worker MUST identify an item by SKU or UPC. An item that is not on the order MUST be rejected and MUST NOT increase inventory.
- **FR-005**: The worker MUST enter an integer quantity received of zero or greater for each line being recorded.
- **FR-006**: The system MUST compare quantity received with quantity still open on the order line. A lower quantity is `Short`. A higher quantity is `Over`. The difference MUST be stored and MUST NOT block finalizing.
- **FR-007**: The receipt MUST store the signed-in employee, the warehouse Receiving location, the time, and the optional inbound carrier reference.
- **FR-008**: The inbound reference is not an outbound BillOfLading. The outbound document is created in Feature 15.
- **FR-009**: Finalizing an Open receipt MUST, in one database transaction, set the receipt to Finalized, increase each order line's `quantity_received`, increase `quantity_on_hand` at the Receiving location, insert a Receipt inventory transaction for each positive quantity, and create put-away work for Feature 12.
- **FR-010**: A second finalize of the same receipt, including a replay of the same idempotency key, MUST NOT insert another inventory transaction and MUST NOT increase on-hand again.
- **FR-011**: Lines MUST NOT be added to a Finalized receipt. A later physical delivery of the same purchase order MUST be a new receipt.
- **FR-012**: Finalizing MUST set the supplier order to Partially Received when any line is still short of quantity ordered, or to Received when every line's received quantity is at least the ordered quantity.
- **FR-013**: Receiving MUST NOT put stock into a primary or reserve location and MUST NOT change reserved quantity.
- **FR-014**: Damaged units that are not accepted MUST be omitted from quantity received. **Design decision:** A separate damage code is not stored. Units that are kept, including overages, are the received quantity.

## Assumptions

- Scanners type the PO number, SKU, or UPC and then Enter, as decided in ADR-006.
- Partial deliveries are additional receipts, not edits to a finalized receipt.
- The signed-in Warehouse Worker is the receiving employee. The worker does not type another person's identity.
- **Design decision:** Overage is allowed and is visible to the Manager in Feature 18. It is not a second purchase order.

## Edge Cases

- The PO number does not exist, or the order is already Received.
- The same receipt is finalized twice.
- The scanner reads an item that is not on the order.
- The worker is assigned to a different warehouse.
- The connection drops after the server commits. The client retries the same idempotency key and inventory does not increase again.
- Two workers open the same order. They may create two Open receipts, but each unit is posted only when that receipt is finalized. They cannot finalize one receipt twice.

## Success Criteria

- A finalized receipt for 8 units increases receiving-location on-hand by 8 and writes one Receipt transaction for that line.
- The same finalize request submitted again leaves on-hand unchanged.
- A shortage remains visible as ordered quantity minus received quantity, and the order status becomes Partially Received.
- An overage increases on-hand by the full received quantity and sets discrepancy Over.
- An item that is not on the order does not change any balance.
- Put-away has not yet moved the units. They remain at the Receiving location until Feature 12.

## Key Entities

- **Receipt**
- **ReceiptLine**
- **SupplierOrder**
- **SupplierOrderLine**
- **InventoryBalance**
- **InventoryTransaction**
- **Location**
- **Employee**

## Initial Data Model

- Receipt: `receipt_id`, `supplier_order_id`, `warehouse_id`, `receiving_location_id`, `receiving_employee_id`, `inbound_reference`, `status`, `idempotency_key`, `finalized_at`.
- ReceiptLine: `receipt_line_id`, `receipt_id`, `supplier_order_line_id`, `item_id`, `quantity_received`, `quantity_put_away`, `discrepancy_status`.
- `quantity_put_away` is zero at finalize.
- Status moves from Open to Finalized only.

## Gherkin AC

### US-11.1 — Start receiving a supplier shipment

#### Scenario: A PO number opens the expected order
**Given** a Warehouse Worker is signed in and assigned to the order's warehouse
**And** a supplier order in status Sent has PO number PO-100
**When** the worker enters PO-100
**Then** the system shows that order, its supplier, and the open item quantities

#### Scenario: A received order is not opened for another receipt
**Given** a supplier order is Received
**When** a Warehouse Worker enters its PO number to start a receipt
**Then** the system rejects the new receipt
**And** no inventory quantity changes

### US-11.2 — Record received items

#### Scenario: A shortage is recorded
**Given** an Open receipt is started for a line with 10 units still open
**When** the worker identifies that item and enters quantity 8
**Then** the system stores quantity received 8
**And** the line discrepancy is Short
**And** inventory is not increased until finalize

#### Scenario: An item that is not on the order is rejected
**Given** an Open receipt is started
**When** the worker scans an item that is not on the supplier order
**Then** the system rejects the scan
**And** no receipt line and no inventory transaction are created for that item

### US-11.3 — Record who received the shipment and where

#### Scenario: The worker and receiving location are stored
**Given** a Warehouse Worker has entered received quantities on an Open receipt
**When** the worker finalizes the receipt
**Then** the system stores that worker as the receiving employee
**And** the system stores the warehouse Receiving location

### US-11.4 — Finalize a receipt once

#### Scenario: Finalize increases receiving inventory once
**Given** an Open receipt has a line for 8 units of an item
**When** the worker finalizes it with an idempotency key
**Then** the receipt status becomes Finalized
**And** on-hand at the Receiving location increases by 8
**And** the supplier-order line quantity received increases by 8
**And** one Receipt inventory transaction is stored

#### Scenario: A repeated finalize does not receive the units again
**Given** a receipt was finalized with an idempotency key
**When** the client submits that finalize again with the same key
**Then** the system returns the original finalized receipt
**And** on-hand does not increase a second time

## Data Ownership

- Receipt and ReceiptLine are owned by warehouse operations.
- A Warehouse Worker assigned to the warehouse may create and finalize them.
- Finalizing is the only receiving action that changes InventoryBalance.
- Feature 12 owns the later move out of the receiving location and updates `quantity_put_away`.

## API Requirements

- `GET /supplier-orders/by-po/{po_number}` — read an order for receiving. Role: Warehouse Worker assigned to that warehouse. Office Employee and Manager may read.
- `POST /receipts` — open a receipt. Role: Warehouse Worker in that warehouse. Body: supplier order, inbound reference, idempotency key.
- `POST /receipts/{id}/lines` — add or replace quantities while status is Open. Role: the same worker scope.
- `POST /receipts/{id}/finalize` — finalize. Role: Warehouse Worker in that warehouse. Body includes the idempotency key.
- The finalize transaction locks the receipt and the receiving-location balance rows.
- HTTP 400 validation, HTTP 401 no session, HTTP 403 role or warehouse denied, HTTP 404 unknown PO or receipt, HTTP 409 when the order status or receipt status does not allow the action. A repeated finalize key returns the original result.

## Screen Requirements

![Receive Supplier Order](ReceivingOrder.png)

- **Receiving screen**: PO entry, supplier, item, ordered or still-open quantity, received quantity, and the shortage or overage. The signed-in worker name is visible. The receiving location is shown before finalize. Confirm posts the finalize request.
- The stored image shows PO entry, supplier, ordered quantity, received quantity, and a shortage message. It does not show the signed-in worker or the receiving-location field required by this specification. Those fields are specified and are not claimed to be present in the image.

## Definition of Done

- Finalize is the single inventory increase for receiving, and the repeated finalize scenario is specified.
- Put-away and shipping are not performed in this feature.
- The existing image is linked, and the fields it does not show are stated.
- No reference points outside `Final-Warehouse/`.

## Out of Scope

- Quality inspection workflows and damage reason codes.
- Carrier tracking APIs.
- Moving stock to primary or reserve locations.
- Changing reserved quantity.
