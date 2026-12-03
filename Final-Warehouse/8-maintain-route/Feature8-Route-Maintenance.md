# Feature: Route Maintenance

**Feature ID:** 8
**Branch pattern:** `feature/8-route-maintenance`
**Status:** Final
**Created:** 2026-10-13
**Updated:** 2026-12-02
**Input:** Maintain delivery routes and the ordered list of customers on each route.

## User Stories

### US-8.1: Add a route
**As an** Office Employee
**I want to** create a route and assign customers in stop order
**So that** deliveries can be grouped for drivers.

**Priority:** P1
**Independent test:** Create a route with two customers at sequences 1 and 2, then read the route and confirm both customers and both sequence numbers.

### US-8.2: Update a route
**As an** Office Employee
**I want to** change the route name or the customer sequence
**So that** the stop list matches the current delivery plan.

**Priority:** P1
**Independent test:** Swap two sequence numbers, save, and confirm the read returns the new order.

### US-8.3: Deactivate a route
**As an** Office Employee
**I want to** deactivate a route that is no longer driven
**So that** new deliveries do not use it and completed deliveries still show it.

**Priority:** P1
**Independent test:** Deactivate a route that appears on a completed delivery and confirm the delivery still names the route and a new delivery assignment cannot select it.

## Functional Requirements

- **FR-001**: The system MUST allow an Office Employee to add, update, and deactivate routes.
- **FR-002**: A route MUST have a unique `route_code`, a `route_name`, and an active status.
- **FR-003**: The system MUST store each customer on a route as a RouteStop with a `sequence_number`.
- **FR-004**: A customer MUST appear at most once on a given route. Sequence numbers on one route MUST be unique.
- **FR-005**: Only an active customer MAY be added to a route.
- **FR-006**: An inactive route MUST NOT be selected for a new delivery assignment.
- **FR-007**: The system MUST NOT delete a route referenced by a delivery. Deactivation is used instead.
- **FR-008**: A Driver MAY read an active route attached to that driver's assigned delivery. The driver MUST NOT change the route.
- **FR-009**: Route sequence is the customer stop order. It is not the warehouse location sequence used for picking and put-away, and it is not GPS.

## Assumptions

- A customer may belong to more than one route, for example a different route on a different day.
- **Design decision:** Assigning a driver to a route is not automatic. Feature 16 assigns the driver on the delivery.
- A route may be saved before any customer is added. It cannot be selected for delivery until it has at least one stop.

## Edge Cases

- A customer is added twice to the same route.
- Two stops are given the same sequence number.
- An inactive customer is added.
- A route with a delivery that is still `Assigned` is deactivated. The existing assignment remains readable, and no new delivery may select the route.
- The stop list is reordered.

## Success Criteria

- A route read after save returns the same code, name, customers, and sequence numbers.
- A duplicate customer or duplicate sequence on one route is rejected and the previous stops remain.
- An inactive route does not appear in the new-delivery route list.
- A completed delivery still shows a route that was later deactivated.

## Key Entities

- **Route**
- **RouteStop**
- **Customer**

## Initial Data Model

- Route: `route_id`, `route_code`, `route_name`, `active_status`.
- RouteStop: `route_stop_id`, `route_id`, `customer_id`, `sequence_number`.
- Unique: `route_code`; (`route_id`, `customer_id`); (`route_id`, `sequence_number`).

## Gherkin AC

### US-8.1 — Add a route

#### Scenario: Route is created with customers
**Given** two active customers exist
**When** an Office Employee creates a route and assigns those customers at sequence 1 and sequence 2
**Then** the system stores the route and both stops
**And** a later read returns the customers in sequence order

#### Scenario: The same customer is added twice
**Given** a route already includes a customer
**When** an Office Employee adds that customer to the same route again
**Then** the system rejects the duplicate stop
**And** the original stop remains

### US-8.2 — Update a route

#### Scenario: Stop sequence is changed
**Given** a route has customers at sequence 1 and sequence 2
**When** an Office Employee reverses those sequence numbers and saves
**Then** the system stores the new sequence numbers
**And** a later read returns the customers in the new order

### US-8.3 — Deactivate a route

#### Scenario: An inactive route is not offered for a new delivery
**Given** a route is inactive
**When** an Office Employee or driver starts a new delivery assignment
**Then** the inactive route is not offered
**And** a delivery that already used the route still shows it

## Data Ownership

- Route and RouteStop are owned by office administration.
- An Office Employee may create, update, and deactivate them.
- A Manager may read them.
- Delivery may read a route and MUST NOT change its stops.

## API Requirements

- `GET /routes` — list routes. Query `active`. Roles: Office Employee, Manager. A Driver may list the route on an assigned delivery.
- `GET /routes/{id}` — read a route and its stops in sequence order. Same roles as the list.
- `POST /routes` — create. Role: Office Employee.
- `PUT /routes/{id}` — update code, name, and replace the stop list. Role: Office Employee.
- `PATCH /routes/{id}/deactivate` — deactivate. Role: Office Employee.
- JSON bodies. The server checks unique code, unique customer per route, unique sequence per route, and active customers.
- HTTP 400 validation, HTTP 401 no session, HTTP 403 role denied, HTTP 404 not found, HTTP 409 duplicate code, customer, or sequence.

## Screen Requirements

- **Route Maintenance screen**: search, route code, route name, and active status.
- **Route Stops screen**: add or remove customers and edit sequence numbers. The list displays in sequence order.
- **Image status:** no screen image is stored for this feature.

## Definition of Done

- Route fields match `docs/data-model.md`.
- Route sequence is distinguished from warehouse location sequence.
- Each user story has a matching scenario.
- No reference points outside `Final-Warehouse/`.

## Out of Scope

- GPS, maps, and turn-by-turn navigation.
- Automatic assignment of a route to a driver.
- Warehouse aisle sequence. That sequence is on Location.
