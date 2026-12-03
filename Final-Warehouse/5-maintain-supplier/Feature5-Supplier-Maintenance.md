# Feature: Supplier Maintenance

**Feature ID:** 5
**Branch pattern:** `feature/5-supplier-maintenance`
**Status:** Final
**Created:** 2026-10-13
**Updated:** 2026-12-02
**Input:** Maintain suppliers and the cost each supplier charges for an item.

## User Stories

### US-5.1: Add a supplier
**As an** Office Employee
**I want to** add a supplier and its contact information
**So that** supplier orders can be addressed to that supplier.

**Priority:** P1
**Independent test:** Save a supplier with name, address, phone, and email, then retrieve it and confirm those four values.

### US-5.2: Update supplier details
**As an** Office Employee
**I want to** update a supplier's contact information, terms, shipping time, and rating
**So that** later orders and the replenishment email use the current supplier information.

**Priority:** P1
**Independent test:** Change the supplier email, save, and confirm the next read returns the new email.

### US-5.3: Deactivate a supplier
**As an** Office Employee
**I want to** deactivate a supplier that is no longer used
**So that** new orders are not sent to that supplier and old orders remain.

**Priority:** P1
**Independent test:** Deactivate a supplier that has a received order and confirm the order is still readable and a new order cannot select the supplier.

### US-5.4: Maintain supplier item cost
**As an** Office Employee
**I want to** record the cost a supplier charges for an item
**So that** a supplier-order line can copy that cost when the line is created.

**Priority:** P1
**Independent test:** Record a cost for one supplier and item, create a supplier-order line, and confirm the line stores that cost.

## Functional Requirements

- **FR-001**: The system MUST allow an Office Employee to add, update, and deactivate suppliers.
- **FR-002**: The system MUST require supplier name, address, phone, and email.
- **FR-003**: The system MUST store optional account number, terms, shipping time in days, and rating.
- **FR-004**: The system MUST NOT calculate supplier rating. An Office Employee enters it when the business uses it.
- **FR-005**: The system MUST allow an Office Employee to create or update one SupplierItem for a supplier and item, including `unit_cost` and `effective_date`.
- **FR-006**: A supplier and item pair MUST have at most one SupplierItem row.
- **FR-007**: `unit_cost` MUST be zero or greater.
- **FR-008**: The system MUST NOT delete a supplier referenced by a supplier order or a preferred-supplier policy. Deactivation is used instead.
- **FR-009**: An inactive supplier MUST NOT be selected for a new manual order or for automatic replenishment.
- **FR-010**: A Warehouse Worker and a Driver MUST NOT change supplier data. A Manager MAY read it.

## Assumptions

- Purchasing is done by the Office Employee role. There is no separate inventory-clerk role.
- One item may have costs from several suppliers. The preferred supplier for replenishment is stored on ItemWarehousePolicy, not on SupplierItem.
- **Design decision:** The cost on a supplier-order line is a copy. Later cost changes do not rewrite old lines.

## Edge Cases

- The email or phone is invalid.
- A cost is entered for an inactive supplier or an inactive item.
- The same supplier and item are submitted twice.
- A supplier is deactivated while a draft order still names that supplier. The draft cannot be approved until the supplier is active or the order is cancelled.
- The cost is negative.

## Success Criteria

- A supplier can be saved and read back with the same contact fields.
- An inactive supplier does not appear in the new-order supplier list and still appears on historical orders.
- Saving a cost twice for the same supplier and item updates that one SupplierItem rather than creating a second row.
- A negative cost is rejected and the previous cost is unchanged.
- A supplier-order line created after the cost change stores the new cost, and an older line keeps the old cost.

## Key Entities

- **Supplier**
- **SupplierItem**
- **Item**

## Initial Data Model

- Supplier: `supplier_id`, `supplier_name`, `address`, `phone`, `email`, `supplier_account_number`, `terms`, `shipping_time_days`, `rating`, `active_status`.
- SupplierItem: `supplier_item_id`, `supplier_id`, `item_id`, `unit_cost`, `effective_date`.
- Unique: (`supplier_id`, `item_id`).

## Gherkin AC

### US-5.1 — Add a supplier

#### Scenario: Supplier is added
**Given** an Office Employee has a supplier name, address, phone, and email
**When** the employee saves the supplier
**Then** the system stores the supplier as active
**And** the supplier can be selected on a supplier order

### US-5.2 — Update supplier details

#### Scenario: Supplier email is updated
**Given** a supplier record exists
**When** an Office Employee changes the email and saves
**Then** the system stores the new email
**And** a later read returns the new email

### US-5.3 — Deactivate a supplier

#### Scenario: Supplier with order history is deactivated
**Given** a supplier has a supplier order
**When** an Office Employee deactivates the supplier
**Then** the system marks the supplier inactive
**And** the existing order remains readable
**And** the supplier is not offered for a new supplier order

### US-5.4 — Maintain supplier item cost

#### Scenario: Supplier item cost is stored
**Given** an active supplier and an active item exist
**When** an Office Employee records a unit cost of 4.50 with an effective date
**Then** the system associates that cost with that supplier and item
**And** a new supplier-order line for that pair copies 4.50

#### Scenario: A second cost row is not created
**Given** a SupplierItem already exists for a supplier and item
**When** an Office Employee saves a new unit cost for the same pair
**Then** the system updates the existing SupplierItem
**And** only one SupplierItem remains for that pair

## Data Ownership

- Supplier and SupplierItem are owned by purchasing, which is performed by an Office Employee.
- A Manager may read them.
- Receiving and reporting may read them and MUST NOT change them.

## API Requirements

- `GET /suppliers` — list suppliers. Query `active`. Roles: Office Employee, Manager.
- `GET /suppliers/{id}` — read one supplier and its item costs. Roles: Office Employee, Manager.
- `POST /suppliers` — create. Role: Office Employee.
- `PUT /suppliers/{id}` — update. Role: Office Employee.
- `PATCH /suppliers/{id}/deactivate` — deactivate. Role: Office Employee.
- `PUT /suppliers/{id}/items/{item_id}` — create or update the SupplierItem cost and effective date. Role: Office Employee.
- JSON bodies. The server checks required contact fields, email format, non-negative cost, and active item and supplier on a new cost.
- HTTP 400 validation, HTTP 401 no session, HTTP 403 role denied, HTTP 404 not found, HTTP 409 duplicate supplier-item pair submitted as a second insert.

## Screen Requirements

- **Supplier Maintenance screen**: search, and a form for name, address, phone, email, account number, terms, shipping time, rating, and active status. Deactivate asks for confirmation.
- **Supplier Items screen**: items and unit costs for the selected supplier, with effective date.
- **Image status:** no screen image is stored for this feature.

## Definition of Done

- Supplier and SupplierItem names match `docs/data-model.md`.
- The role is Office Employee on every story, requirement, and scenario.
- Each user story has a matching Gherkin scenario.
- No reference points outside `Final-Warehouse/`.

## Out of Scope

- Automatic calculation of a supplier score.
- Electronic price catalogs and EDI.
- Choosing the preferred supplier. That setting is ItemWarehousePolicy in Feature 10.
