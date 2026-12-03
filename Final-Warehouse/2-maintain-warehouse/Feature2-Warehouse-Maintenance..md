# Feature: Warehouse Maintenance

**Feature ID:** 2
**Branch pattern:** `feature/2-warehouse-maintenance`
**Status:** Final
**Created:** 2026-10-13
**Updated:** 2026-12-02
**Input:** Maintain the warehouses and the storage locations inside them.

## User Stories

### US-2.1: Add a warehouse
**As an** Office Employee
**I want to** add a warehouse name, address, and contact information
**So that** inventory and orders can be recorded at the correct building.

**Priority:** P1
**Independent test:** Create a warehouse, read it by its identifier, and confirm the name and address match what was saved.

### US-2.2: Update a warehouse
**As an** Office Employee
**I want to** correct a warehouse name, address, or contact information
**So that** employees and documents use the current location information.

**Priority:** P1
**Independent test:** Change a warehouse address, save, and confirm a later read returns the new address.

### US-2.3: Deactivate a warehouse
**As an** Office Employee
**I want to** mark a warehouse inactive when the company no longer uses it
**So that** historical inventory and orders remain available without allowing new work there.

**Priority:** P1
**Independent test:** Deactivate a warehouse that has inventory history and confirm the history is still readable and the warehouse is absent from new-operation lists.

### US-2.4: Maintain locations
**As an** Office Employee
**I want to** add and update locations with a type, walk sequence, and aisle, rack, shelf, and bin labels
**So that** receiving, put-away, and picking can direct workers to a specific place.

**Priority:** P1
**Independent test:** Add a primary location with sequence 10 and aisle, rack, shelf, and bin values, then confirm put-away and picking can read those direction fields.

## Functional Requirements

- **FR-001**: The system MUST allow an Office Employee to add, update, and deactivate a warehouse.
- **FR-002**: The system MUST assign an immutable `warehouse_id` and MUST tie the warehouse to the single company.
- **FR-003**: The system MUST require warehouse name and address and MUST reject a duplicate warehouse name.
- **FR-004**: The system MUST allow an Office Employee to add and update locations for an active warehouse.
- **FR-005**: Each location MUST belong to one warehouse and MUST have a `location_code` unique in that warehouse, a location type, and a `sequence_number` unique among active locations in that warehouse.
- **FR-006**: Location type MUST be `Receiving`, `Primary`, `Reserve`, or `ShippingStaging`.
- **FR-007**: The system MUST allow aisle, rack, shelf, and bin values on a location. Directed put-away and picking show each value that is present.
- **FR-008**: Each warehouse MUST have exactly one active Receiving location and exactly one active Shipping Staging location before receiving, put-away, or shipping is used there.
- **FR-009**: An optional `capacity_quantity` MUST be stored when the office sets a maximum on-hand quantity for a location. Empty capacity means the location has no configured limit.
- **FR-010**: The system MUST NOT delete a warehouse or location that has inventory, orders, or transactions. Deactivation is used instead.
- **FR-011**: An inactive warehouse MUST NOT be selected for a new supplier order, receipt, customer order, put-away, or pick.
- **FR-012**: A Warehouse Worker or Driver MUST see only warehouses assigned in Feature 7. An Office Employee or Manager MAY see every warehouse.

## Assumptions

- A warehouse is a building. Slots inside it are locations.
- Walk order is the numeric `sequence_number`. It is not GPS and it is not an optimized route.
- **Design decision:** Aisle, rack, shelf, and bin are optional labels. When a label is empty, the direction shows the location code and the labels that are present.

## Edge Cases

- The warehouse name is already used.
- The address is blank.
- A second Receiving or Shipping Staging location is added to the same warehouse.
- Two active locations in one warehouse are given the same sequence number.
- Deactivation is attempted while inventory is still stored there.
- A location is deactivated while a pick or put-away task still recommends it.

## Success Criteria

- A created warehouse can be retrieved by `warehouse_id` with the saved name and address.
- A location stores its type, sequence, and any aisle, rack, shelf, and bin values exactly as entered.
- An inactive warehouse does not appear in selectors for new operational work, and its historical rows remain readable.
- A duplicate receiving location or a duplicate sequence number is rejected and no second row is stored.
- A Warehouse Worker assigned to one warehouse cannot read another warehouse's locations.

## Key Entities

- **Warehouse**
- **Location**
- **Company**

Definitions and keys are in `docs/data-model.md`.

## Initial Data Model

- Warehouse: `warehouse_id`, `company_id`, `warehouse_name`, `address`, `phone`, `email`, `active_status`.
- Location: `location_id`, `warehouse_id`, `location_code`, `location_type`, `aisle`, `rack`, `shelf`, `bin`, `sequence_number`, `capacity_quantity`, `active_status`.
- Unique: warehouse name within the company; location code within the warehouse; active sequence number within the warehouse.

## Gherkin AC

### US-2.1 — Add a warehouse

#### Scenario: Warehouse is added
**Given** an Office Employee is signed in
**And** the employee has a warehouse name and address that are not already used
**When** the employee saves the warehouse
**Then** the system stores the warehouse under the single company
**And** the system assigns a stable `warehouse_id`

### US-2.2 — Update a warehouse

#### Scenario: Warehouse address is updated
**Given** an active warehouse exists
**When** an Office Employee changes the address and saves
**Then** the system stores the new address
**And** a later read returns the new address

### US-2.3 — Deactivate a warehouse

#### Scenario: Warehouse is deactivated with history
**Given** a warehouse has inventory transactions or orders
**When** an Office Employee deactivates it
**Then** the system marks the warehouse inactive
**And** the historical records remain readable
**And** the warehouse is not offered for a new receipt, order, put-away, or pick

### US-2.4 — Maintain locations

#### Scenario: A directed location is stored
**Given** an active warehouse exists
**When** an Office Employee saves a Primary location with a location code, sequence number, aisle, rack, shelf, and bin
**Then** the system stores those direction fields
**And** picking and put-away can read them for that location

#### Scenario: A second receiving location is rejected
**Given** a warehouse already has an active Receiving location
**When** an Office Employee saves another active Receiving location for that warehouse
**Then** the system rejects the location
**And** the original Receiving location remains the only active receiving location

## Data Ownership

- Warehouse and Location are owned by office administration.
- An Office Employee may create, update, and deactivate them.
- A Manager may read them.
- Receiving, put-away, picking, and shipping may read locations and MUST NOT change warehouse or location attributes.

## API Requirements

- `GET /warehouses` — list warehouses. Office Employee and Manager receive all. Warehouse Worker and Driver receive assigned warehouses only. Query `active=true|false`.
- `GET /warehouses/{id}` — read one warehouse. Same warehouse scope as the list.
- `POST /warehouses` — create. Role: Office Employee.
- `PUT /warehouses/{id}` — update. Role: Office Employee.
- `PATCH /warehouses/{id}/deactivate` — deactivate. Role: Office Employee.
- `GET /warehouses/{id}/locations` — list locations. Same warehouse scope.
- `POST /warehouses/{id}/locations` — create a location. Role: Office Employee.
- `PUT /locations/{id}` — update a location. Role: Office Employee.
- JSON bodies. The server checks required fields, uniqueness, location type, and the single Receiving and Shipping Staging rules.
- HTTP 400 validation, HTTP 401 no session, HTTP 403 role or warehouse denied, HTTP 404 not found, HTTP 409 duplicate name, code, sequence, or location type.

## Screen Requirements

- **Warehouse Maintenance screen**: a list with an active filter, and an add or edit form for name, address, phone, and email. Deactivate asks for confirmation.
- **Location Maintenance screen**: locations for the selected warehouse, showing code, type, sequence, aisle, rack, shelf, bin, capacity, and active status.
- **Image status:** no screen image is stored for this feature. The screens are specified here and are not claimed to be drawn.

## Definition of Done

- Warehouse and location fields match `docs/data-model.md`.
- Deactivation, uniqueness, and warehouse-scoped read access are specified.
- Gherkin scenarios match the user stories above.
- No reference points outside `Final-Warehouse/`.

## Out of Scope

- Choosing the warehouse for an order automatically. The order features record the warehouse explicitly.
- Slotting optimization, travel-path calculation, and floor-plan drawing.
- GPS or indoor positioning.
