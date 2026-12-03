# Feature: Find Items and Warehouse Locations

**Feature ID:** 17  
**Branch pattern:** `feature/17-find-items-and-locations`  
**Status:** Final  
**Created:** 2026-10-13  
**Updated:** 2026-12-02  
**Input:** Help Warehouse Workers locate items, view inventory quantities, and identify available storage locations.

## User Stories

### US-17.1: Find an item

**As a** Warehouse Worker  
**I want to** search for an item by SKU, UPC, or description  
**So that** I can locate products quickly.

**Priority:** P1  
**Independent test:** Search using a valid SKU and verify that the correct item is displayed.

### US-17.2: Find an item's location

**As a** Warehouse Worker  
**I want to** view an item's storage locations and quantities  
**So that** I know where the item is stored.

**Priority:** P1  
**Independent test:** Search for an item stored in two locations and verify that both locations and their quantities are displayed.

### US-17.3: Find an available storage location

**As a** Warehouse Worker  
**I want to** identify empty or available storage locations  
**So that** I can find suitable destinations for inventory.

**Priority:** P1  
**Independent test:** Search for empty locations and verify that locations containing inventory are excluded.

## Functional Requirements

- **FR-001**: The system MUST support item searches by SKU, UPC, or description.
- **FR-002**: Description searches MUST support partial and case-insensitive matches.
- **FR-003**: Search results MUST display the item, warehouse, location code, physical quantity, reserved quantity, and available quantity.
- **FR-004**: The system MUST distinguish Receiving, Primary, Reserve, and Shipping Staging locations.
- **FR-005**: Location details MUST display aisle, rack, shelf, and bin information where applicable.
- **FR-006**: The system MUST allow workers to search for empty or available storage locations.
- **FR-007**: A location MUST NOT be identified as empty when it contains positive physical inventory.
- **FR-008**: Available storage recommendations MUST consider location capacity, active status, and item compatibility.
- **FR-009**: Search results MUST reflect the latest committed inventory balances.
- **FR-010**: Workers MUST only access inventory and locations within their assigned warehouses.
- **FR-011**: The system MUST display a clear message when no matching item or suitable location is found.
- **FR-012**: Searching MUST NOT modify inventory balances or reserve storage capacity.

## Assumptions

- Warehouse Workers use mobile devices or handheld scanners.
- An item may be stored in multiple locations.
- Available quantity is physical on-hand quantity minus reserved quantity.
- An available location may contain inventory if sufficient capacity remains.
- Storage recommendations are candidates and must be revalidated during put-away confirmation in Feature 12.

## Edge Cases

- Multiple items match a partial description.
- An item exists but has zero inventory.
- A scanned barcode does not exist.
- A location is physically occupied but recorded as empty.
- A location becomes full after appearing in search results.
- A worker attempts to search an unauthorized warehouse.

## Success Criteria

- Valid SKU and UPC searches return the correct item.
- Search results display accurate location and quantity information.
- Occupied locations are not incorrectly identified as empty.
- Item searches return results within one second under normal operating conditions.
- Unauthorized warehouse information is not disclosed.
- Search operations do not modify inventory.

## Key Entities

- **Item**: Product being searched for.
- **InventoryBalance**: Physical and reserved quantities at each location.
- **Location**: Warehouse storage or operational location.
- **Warehouse**: Facility containing inventory locations.
- **Employee**: Authorized user performing the search.

## Initial Data Model

See the [Integrated Data Model](../docs/data-model.md).

- Item: `item_id`, SKU, UPC, description, `active_status`.
- InventoryBalance: item identifier, location identifier, `quantity_on_hand`, `quantity_reserved`.
- Location: `location_id`, `warehouse_id`, `location_code`, `location_type`, capacity, location directions, and `active_status`.

Search results are derived from existing records. No separate search entity is required.

## Gherkin AC

### US-17.1 — Find an item

#### Scenario: Item is found by SKU

**Given** an active item has a known SKU  
**When** the worker searches using that SKU  
**Then** the system displays the matching item.

#### Scenario: No matching item exists

**Given** a search term does not match any accessible item  
**When** the worker performs the search  
**Then** the system displays a no-results message.

### US-17.2 — Find an item's location

#### Scenario: Item exists in multiple locations

**Given** an item is stored in a primary and a reserve location  
**When** the worker views the item details  
**Then** the system displays both locations  
**And** shows their physical, reserved, and available quantities.

### US-17.3 — Find an available storage location

#### Scenario: Empty storage locations are displayed

**Given** a warehouse contains occupied and empty storage locations  
**When** the worker searches for empty locations  
**Then** the system displays eligible locations with zero physical inventory  
**And** excludes occupied and inactive locations.

#### Scenario: Unauthorized warehouse search

**Given** a worker is assigned only to Warehouse A  
**When** the worker requests locations in Warehouse B  
**Then** the system denies access.

## Data Ownership

- Item and Location records are maintained by their respective maintenance features.
- InventoryBalance is maintained through authorized inventory transactions.
- Feature 17 provides read-only access.
- Warehouse Workers and Managers may search within their authorized warehouses.

## API Requirements

- `GET /search/items?q={query}` — search items by SKU, UPC, or description.
- `GET /search/items/{id}/locations` — retrieve item locations and quantities.
- `GET /search/locations?status=empty` — retrieve eligible empty locations.
- `GET /search/locations?status=available&item_id={id}` — retrieve suitable storage candidates.

All requests MUST validate authentication and warehouse permissions.

HTTP responses: 400 for invalid input, 401 for missing authentication, 403 for unauthorized access, and 404 for missing records.

## Screen Requirements

### Item and Location Search Screen

- Search field supporting text and barcode input.
- Warehouse filter.
- Item SKU and description.
- Location code and storage directions.
- Physical, reserved, and available quantities.
- Primary or reserve location indicator.
- Find Empty Location action.
- Find Available Location action.
- Clear search and validation messages.

The existing Dashboard.png provides general navigation but does not represent the required item search screen. A dedicated search mockup must be added and linked.

## Definition of Done

- Item and location search requirements are documented.
- All user stories have corresponding Gherkin acceptance criteria.
- Empty and available storage rules are defined.
- Warehouse permissions and read-only access are specified.
- Search results are consistent with the integrated data model.
- The final search screen mockup is added and linked.

## Out of Scope

- Indoor GPS navigation.
- Predictive search recommendations.
- Direct inventory modifications.
- Automatic storage allocation through search.
- Inter-warehouse inventory transfers.