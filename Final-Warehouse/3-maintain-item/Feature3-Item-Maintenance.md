# Feature: Item Maintenance

**Feature ID:** 3
**Branch pattern:** `feature/3-item-maintenance`
**Status:** Final
**Created:** 2026-10-13
**Updated:** 2026-12-02
**Input:** Maintain the catalog of products the warehouse buys, stores, and sells.

## User Stories

### US-3.1: Add an item
**As an** Office Employee
**I want to** add an item with its description, SKU, UPC, and selling price
**So that** the item can be ordered, received, and sold.

**Priority:** P1
**Independent test:** Save an item with a new SKU and confirm a search by that SKU returns the description and selling price.

### US-3.2: Update an item
**As an** Office Employee
**I want to** correct an item's description, UPC, or selling price
**So that** new orders use the current product information.

**Priority:** P1
**Independent test:** Change the selling price, save, and confirm a new customer-order line copies the new price while an older order line keeps its original price.

### US-3.3: Deactivate an item
**As an** Office Employee
**I want to** deactivate an item that is no longer carried
**So that** employees cannot add it to new orders while history stays intact.

**Priority:** P1
**Independent test:** Deactivate an item that appears on an old order and confirm the old order still shows the item and a new order rejects it.

## Functional Requirements

- **FR-001**: The system MUST allow an Office Employee to add, update, and deactivate an item.
- **FR-002**: The system MUST store `description`, `sku`, optional `upc`, `selling_price`, and `active_status`.
- **FR-003**: The system MUST assign an immutable `item_id`.
- **FR-004**: `sku` MUST be unique. `upc` MUST be unique when it is present.
- **FR-005**: `selling_price` MUST be greater than zero.
- **FR-006**: The system MUST NOT delete an item referenced by an order, receipt, balance, or transaction. Deactivation is used instead.
- **FR-007**: An inactive item MUST NOT be added to a new supplier order, customer order, or replenishment line.
- **FR-008**: Changing `selling_price` MUST affect only customer-order lines created after the change. Existing lines keep `unit_price`.
- **FR-009**: Supplier cost is not stored on Item. It is stored on SupplierItem in Feature 5. The primary location and min/max are stored on ItemWarehousePolicy in Features 10 and 12.

## Assumptions

- SKU is the business item code employees search and scan when no UPC is printed.
- UPC is optional because some products do not have one.
- **Design decision:** The catalog does not keep a price-history table. The order line is the historical price.

## Edge Cases

- A duplicate SKU or UPC is entered.
- The selling price is zero or negative.
- An item on an open order is deactivated.
- The UPC is blank on one item and filled on another.
- Two Office Employees update the same item. The stale version receives HTTP 409.

## Success Criteria

- An item can be created and read back with the same SKU, description, UPC, and price.
- A duplicate SKU is rejected and only one item has that SKU.
- A zero or negative price is rejected and the item is unchanged.
- After deactivation, the item remains on historical orders and is rejected on a new order.
- A customer-order line created before a price change still shows the old `unit_price`.

## Key Entities

- **Item**
- **SupplierItem**, owned by Feature 5
- **ItemWarehousePolicy**, owned by Features 10 and 12

## Initial Data Model

- Item: `item_id`, `sku`, `upc`, `description`, `selling_price`, `active_status`.
- Unique: `sku`; `upc` when not null.
- `selling_price` is greater than zero.

## Gherkin AC

### US-3.1 — Add an item

#### Scenario: Item is added
**Given** an Office Employee is signed in
**And** the SKU is not already used
**When** the employee saves a description, SKU, optional UPC, and a selling price greater than zero
**Then** the system stores the item
**And** the item can be selected on a new order

#### Scenario: Duplicate SKU is rejected
**Given** an item already uses a SKU
**When** an Office Employee saves a different item with that SKU
**Then** the system reports the duplicate SKU
**And** the system does not create a second item

### US-3.2 — Update an item

#### Scenario: Selling price is updated for future orders
**Given** an item has a selling price
**And** a customer-order line already stored the current price
**When** an Office Employee saves a new selling price greater than zero
**Then** the system stores the new price on the item
**And** the existing order line keeps its original unit price

#### Scenario: A non-positive price is rejected
**Given** an Office Employee is editing an item
**When** the employee saves a selling price of zero or less
**Then** the system rejects the price
**And** the stored selling price is unchanged

### US-3.3 — Deactivate an item

#### Scenario: A referenced item is deactivated
**Given** an item is referenced by an order or an inventory transaction
**When** an Office Employee deactivates the item
**Then** the system marks the item inactive
**And** the historical references remain
**And** the item is not offered on a new supplier order or customer order

## Data Ownership

- Item is owned by office administration.
- An Office Employee may create, update, and deactivate items.
- A Manager may read items.
- Inventory, receiving, picking, and shipping may read items and MUST NOT change item attributes.

## API Requirements

- `GET /items` — list or search by `active`, `sku`, `upc`, or `description`. Roles: Office Employee, Manager, and Warehouse Worker in the course of warehouse work.
- `GET /items/{id}` — read one item. Same roles as the list.
- `POST /items` — create. Role: Office Employee.
- `PUT /items/{id}` — update. Role: Office Employee. Stale version returns HTTP 409.
- `PATCH /items/{id}/deactivate` — deactivate. Role: Office Employee.
- JSON bodies. The server checks SKU and UPC uniqueness and a price greater than zero.
- HTTP 400 validation, HTTP 401 no session, HTTP 403 role denied, HTTP 404 not found, HTTP 409 duplicate SKU, duplicate UPC, or stale version.

## Screen Requirements

![Item Maintenance](ItemMaintenance.png)

- **Item Maintenance screen**: search by SKU, UPC, or description; an add or edit form with description, SKU, UPC, selling price, and active status; field-level validation; deactivate with confirmation.
- The stored image shows the item form for SKU, description, UPC, price, and active status. It does not show the search list. The list remains a specified part of this screen and is not claimed to be present in the image.

## Definition of Done

- Item fields match `docs/data-model.md`.
- Duplicate SKU, price validation, and deactivation are covered by Gherkin scenarios under the matching user stories.
- The existing image is linked, and the part it does not show is stated.
- No reference points outside `Final-Warehouse/`.

## Out of Scope

- Bulk item import.
- Item photographs.
- A separate price-history table.
- Supplier cost and warehouse min/max. Those belong to SupplierItem and ItemWarehousePolicy.
