# Feature: Delivered Quantity Reporting

**Feature ID:** 19  
**Branch pattern:** `feature/19-delivered-quantity-reporting`  
**Status:** Final  
**Created:** 2026-10-13  
**Updated:** 2026-12-02  
**Input:** Provide detailed reports comparing quantities shipped with quantities actually received by customers.

## User Stories

### US-19.1: Review delivered quantities

**As a** Manager  
**I want to** view delivered quantities by customer, order, and item  
**So that** I can monitor what customers actually received.

**Priority:** P1  
**Independent test:** Open the report for a completed delivery and verify that its customer, order, item, and delivered quantities are displayed.

### US-19.2: Compare shipped and delivered quantities

**As a** Manager  
**I want to** compare shipped and delivered quantities  
**So that** I can identify differences requiring follow-up.

**Priority:** P1  
**Independent test:** Compare a shipment of 20 units with a confirmed delivery of 18 units and verify that the difference is 2.

### US-19.3: Filter and export delivery information

**As a** Manager  
**I want to** filter and export delivered quantity information  
**So that** I can review specific customers and delivery periods.

**Priority:** P2  
**Independent test:** Filter the report by customer and date range and verify that the exported results match the displayed records.

## Functional Requirements

- **FR-001**: The system MUST provide delivered quantity information by customer, customer order, shipment, and item.
- **FR-002**: The report MUST display shipped quantities and confirmed delivered quantities separately.
- **FR-003**: The system MUST calculate quantity differences as shipped quantity minus confirmed delivered quantity.
- **FR-004**: Missing delivered quantities MUST be displayed as Unconfirmed rather than assumed to equal shipped quantities.
- **FR-005**: Failed or refused deliveries with confirmed zero delivered quantities MUST display the full shipment quantity as the difference.
- **FR-006**: The system MUST distinguish Delivered, Partial, Failed, and Pending delivery information.
- **FR-007**: Reports MUST support filtering by warehouse, customer, item, delivery status, and date range.
- **FR-008**: Report results MUST link to their original customer order, shipment, and delivery records.
- **FR-009**: The system MUST prevent duplicate quantity totals when a shipment has multiple delivery attempts.
- **FR-010**: The system MUST support CSV export of filtered results.
- **FR-011**: Managers MUST only access delivery information within their authorized warehouses.
- **FR-012**: Reporting MUST NOT modify delivery records or inventory balances.

## Assumptions

- Shipment quantities originate from Feature 15.
- Delivered quantities originate from confirmed delivery records in Feature 16.
- Feature 18 provides general delivery exception summaries, while Feature 19 provides detailed customer-level comparisons.
- Pending or unconfirmed deliveries are displayed separately from confirmed discrepancies.
- **Design decision:** CSV is the standard export format.
- Confirmed delivery quantities are counted once per shipment line, regardless of synchronization retries or repeated delivery attempts.

## Edge Cases

- A shipment has not yet been delivered.
- Delivered quantities are missing or unconfirmed.
- A customer refuses the entire shipment.
- A customer receives only part of the shipment.
- A shipment has multiple delivery attempts.
- No records match the selected filters.
- A Manager requests information from an unauthorized warehouse.

## Success Criteria

- Delivered quantities match confirmed delivery records.
- Differences between shipped and delivered quantities are calculated correctly.
- Missing quantities are clearly distinguished from confirmed zero quantities.
- Repeated delivery records do not inflate report totals.
- Managers can trace report results to their source records.
- Exported results match the selected filters.
- Reporting does not modify operational data.

## Key Entities

- **Customer**: Recipient of the shipment.
- **CustomerOrder**: Original customer order.
- **Shipment**: Confirmed shipment.
- **ShipmentLine**: Actual shipped item quantities.
- **Delivery**: Recorded delivery outcome.
- **DeliveryLine**: Confirmed delivered item quantities.
- **Warehouse**: Facility responsible for the shipment.

## Initial Data Model

See the [Integrated Data Model](../docs/data-model.md).

- ShipmentLine: `shipment_line_id`, `shipment_id`, `item_id`, `quantity_shipped`.
- DeliveryLine: `delivery_line_id`, `delivery_id`, `shipment_line_id`, `quantity_delivered`.
- Delivery: `delivery_id`, `shipment_id`, `delivery_date`, `delivery_status`, `received_by`.
- Report result: customer, customer order, shipment, item, shipped quantity, confirmed delivered quantity, difference, delivery date, and delivery status.

Report results are derived from shipment and delivery records without creating duplicate stored quantities.

## Gherkin AC

### US-19.1 — Review delivered quantities

#### Scenario: Confirmed delivered quantities are displayed

**Given** a customer shipment has confirmed delivery records  
**When** the Manager opens the delivered quantity report  
**Then** the system displays the customer, order, item, and delivered quantity  
**And** links the result to its shipment and delivery records.

### US-19.2 — Compare shipped and delivered quantities

#### Scenario: Quantity difference is calculated

**Given** a shipment contains 20 units  
**And** the customer confirms receipt of 18 units  
**When** the Manager views the quantity comparison  
**Then** the system displays 20 shipped units  
**And** displays 18 delivered units  
**And** identifies a difference of 2 units.

#### Scenario: Delivered quantity is unconfirmed

**Given** a shipment has no confirmed delivered quantity  
**When** the Manager opens the report  
**Then** the system displays the delivered quantity as Unconfirmed  
**And** does not calculate a confirmed quantity difference.

#### Scenario: Customer refuses the shipment

**Given** a shipment contains 10 units  
**And** the customer refuses all 10 units  
**When** the Manager views the confirmed delivery outcome  
**Then** the system displays zero delivered units  
**And** identifies a difference of 10 units.

### US-19.3 — Filter and export delivery information

#### Scenario: Filtered results are exported

**Given** the Manager has selected a customer and date range  
**When** the Manager exports the delivered quantity report  
**Then** the system generates a CSV file containing the matching records  
**And** excludes records outside the selected filters and authorized warehouses.

## Data Ownership

- Delivered quantity reporting is owned by the management function.
- Shipment and ShipmentLine are owned by warehouse operations.
- Delivery and DeliveryLine are owned by delivery operations.
- Managers have read-only access within their authorized warehouses.
- Feature 19 MUST NOT modify source records or inventory balances.

## API Requirements

- `GET /reports/delivered-vs-shipped` — retrieve detailed quantity comparisons.
- `GET /reports/delivered-vs-shipped/export` — export filtered results as CSV.

Supported filters include `warehouse_id`, `customer_id`, `item_id`, `start_date`, `end_date`, and delivery status.

The server MUST validate authentication, Manager permissions, and warehouse access.

HTTP responses: 400 for invalid filters, 401 for missing authentication, and 403 for unauthorized access.

## Screen Requirements

### Delivered Quantity Report Screen

- Customer name and number.
- Customer order and PO number.
- Shipment identifier.
- Item SKU and description.
- Shipped quantity.
- Confirmed delivered quantity.
- Quantity difference.
- Delivery date and status.
- Visible discrepancy and unconfirmed quantity indicators.
- Warehouse, customer, item, and date filters.
- View Shipment and View Delivery actions.
- Export CSV button.

The final UI mockup must be stored in `Final-Warehouse/docs/UI/` and linked from this section.

## Definition of Done

- Delivered quantity comparison requirements are documented.
- All user stories have corresponding Gherkin acceptance criteria.
- Confirmed, zero, and unconfirmed quantities are clearly distinguished.
- Duplicate quantity counting is prevented.
- Filtering, export, and historical traceability are specified.
- Manager permissions and read-only access are defined.
- The final report mockup is added and linked.

## Out of Scope

- Customer refunds and financial credits.
- Returns and reverse logistics.
- Direct modification of delivered quantities.
- Predictive delivery analytics.
- General warehouse exception reporting covered in Feature 18.