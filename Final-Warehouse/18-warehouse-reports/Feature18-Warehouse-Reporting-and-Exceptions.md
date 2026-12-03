# Feature: Warehouse Reporting and Exceptions

**Feature ID:** 18  
**Branch pattern:** `feature/18-warehouse-reporting-exceptions`  
**Status:** Final  
**Created:** 2026-10-13  
**Updated:** 2026-12-02  
**Input:** Provide Managers with reports on out-of-stock items, supplier discrepancies, delivery discrepancies, and monthly shipped quantities.

## User Stories

### US-18.1: Report out-of-stock items

**As a** Manager  
**I want to** view items that are or have been out of stock  
**So that** I can identify inventory risks.

**Priority:** P1  
**Independent test:** Set an active item's available picking quantity to zero and verify that it appears in the report.

### US-18.2: Report supplier discrepancies

**As a** Manager  
**I want to** compare ordered and received supplier quantities  
**So that** I can identify supplier fulfillment problems.

**Priority:** P1  
**Independent test:** Record a receipt of 8 units against 10 ordered units and verify that the shortage appears in the report.

### US-18.3: Report delivery discrepancies

**As a** Manager  
**I want to** identify differences between shipped and delivered quantities  
**So that** I can investigate delivery problems.

**Priority:** P1  
**Independent test:** Record 8 delivered units against 10 shipped units and verify that the discrepancy is displayed.

### US-18.4: Review monthly shipped quantities

**As a** Manager  
**I want to** view shipped quantities grouped by item and month  
**So that** I can understand warehouse shipment volume.

**Priority:** P1  
**Independent test:** Confirm shipments of 10 and 15 units of the same item within one month and verify that the monthly total is 25.

## Functional Requirements

- **FR-001**: The system MUST provide an out-of-stock report based on available picking inventory.
- **FR-002**: Historical out-of-stock information MUST be derived from retained inventory transaction history.
- **FR-003**: The supplier discrepancy report MUST display ordered quantities, received quantities, outstanding quantities, and recorded shortages or overages.
- **FR-004**: Outstanding partial receipts MUST be distinguished from completed supplier discrepancies.
- **FR-005**: The delivery discrepancy report MUST identify partial, failed, and unconfirmed deliveries.
- **FR-006**: The system MUST provide monthly shipped quantities grouped by item and warehouse.
- **FR-007**: Monthly shipment totals MUST include only confirmed shipment quantities.
- **FR-008**: Reports MUST support applicable warehouse, item, date range, supplier, and customer filters.
- **FR-009**: Report results MUST link to their related inventory, order, receipt, shipment, or delivery records.
- **FR-010**: Historical discrepancies MUST remain available even after they have been reviewed or resolved.
- **FR-011**: Managers MUST only access reports for their authorized warehouses.
- **FR-012**: Reports MUST support CSV export using the selected filters.
- **FR-013**: Reporting operations MUST NOT modify source records.
- **FR-014**: Reports MUST satisfy the performance requirements defined in the NFR documentation.

## Assumptions

- Reports use committed inventory and transaction records.
- **Design decision:** Out-of-stock means zero available inventory at eligible picking locations.
- Inactive items are excluded from current stock reports by default but remain available in historical reports.
- Feature 18 provides general operational summaries and exception reports.
- Feature 19 provides detailed customer-level delivered quantity comparisons.
- CSV is the selected export format.

## Edge Cases

- No shipments occurred during the selected month.
- A supplier order has multiple partial receipts.
- A previously reported discrepancy has been resolved.
- An item has been deactivated.
- Delivered quantities are unconfirmed.
- A report returns no matching records.
- A large date range affects report performance.

## Success Criteria

- Out-of-stock items are correctly identified.
- Supplier and delivery discrepancies match their source records.
- Partial receipts are not incorrectly treated as completed orders.
- Monthly shipped quantities match confirmed shipment totals.
- Managers can navigate from report results to related records.
- Exported data matches the selected report filters.
- Unauthorized warehouse data is excluded.

## Key Entities

- **Item**: Product included in inventory reports.
- **InventoryBalance**: Current inventory quantities.
- **InventoryTransaction**: Historical inventory activity.
- **SupplierOrderLine**: Ordered and received supplier quantities.
- **ReceiptLine**: Actual quantities received.
- **ShipmentLine**: Confirmed shipped quantities.
- **DeliveryLine**: Actual delivered quantities.
- **Warehouse**: Facility associated with report results.

## Initial Data Model

See the [Integrated Data Model](../docs/data-model.md).

Report results are derived from existing entities:

- Out-of-stock result: item, warehouse, available quantity, and reporting date.
- Supplier discrepancy: supplier order line, item, ordered quantity, received quantity, difference, and order status.
- Delivery discrepancy: shipment line, delivery reference, shipped quantity, delivered quantity, difference, and delivery status.
- Monthly shipment summary: month, warehouse, item, and total confirmed shipped quantity.

Reports do not require duplicate transaction tables.

## Gherkin AC

### US-18.1 — Report out-of-stock items

#### Scenario: Out-of-stock item appears

**Given** an active item has zero available picking inventory  
**When** the Manager opens the out-of-stock report  
**Then** the system displays the item, warehouse, and available quantity.

### US-18.2 — Report supplier discrepancies

#### Scenario: Supplier shortage is displayed

**Given** a supplier order requests 10 units  
**And** a finalized receipt records 8 units  
**When** the Manager opens the supplier discrepancy report  
**Then** the system displays the ordered and received quantities  
**And** identifies the outstanding difference of 2 units  
**And** displays the current supplier order status.

### US-18.3 — Report delivery discrepancies

#### Scenario: Partial delivery appears in the report

**Given** a shipment contains 10 units  
**And** the confirmed delivery contains 8 units  
**When** the Manager opens the delivery discrepancy report  
**Then** the system displays the difference of 2 units  
**And** links the result to the related shipment and delivery.

### US-18.4 — Review monthly shipped quantities

#### Scenario: Monthly quantities are summarized

**Given** two confirmed shipments contain 10 and 15 units of the same item within one month  
**When** the Manager requests the monthly shipment report  
**Then** the system displays a total shipped quantity of 25 units for that item and month.

#### Scenario: Report is exported

**Given** the Manager has applied warehouse and date filters  
**When** the Manager exports the report  
**Then** the CSV file contains the matching report results  
**And** excludes unauthorized warehouse information.

## Data Ownership

- Warehouse reporting is owned by the management function.
- Managers have read-only access to report information within authorized warehouses.
- Source records remain owned by their respective operational features.
- Reporting MUST NOT modify inventory, orders, receipts, shipments, or deliveries.

## API Requirements

- `GET /reports/out-of-stock` — retrieve current or historical out-of-stock information.
- `GET /reports/supplier-discrepancies` — retrieve supplier quantity differences.
- `GET /reports/delivery-discrepancies` — retrieve delivery exceptions.
- `GET /reports/shipped-quantities?month={YYYY-MM}` — retrieve monthly shipment totals.

Endpoints MUST support applicable filters and CSV export.

All requests MUST validate authentication, Manager permissions, and warehouse access.

HTTP responses: 400 for invalid filters, 401 for missing authentication, and 403 for unauthorized access.

## Screen Requirements

### Manager Reporting Dashboard

- Out-of-Stock report.
- Supplier Discrepancy report.
- Delivery Discrepancy report.
- Monthly Shipped Quantity report.
- Warehouse and date range filters.
- Applicable supplier, customer, and item filters.
- Sortable report results.
- Discrepancy and status indicators.
- View Related Record action.
- Export CSV button.

The existing ManagerReports.png mockup should be reviewed, updated where necessary, and linked from this section.

## Definition of Done

- All four warehouse reports are specified.
- All user stories have corresponding Gherkin acceptance criteria.
- Report calculations and data sources are defined.
- Filtering, historical traceability, and export requirements are documented.
- Manager permissions and warehouse restrictions are specified.
- The reporting mockup is reviewed and linked.

## Out of Scope

- Financial reporting and profit calculations.
- Predictive analytics and AI forecasting.
- Automatic supplier performance ratings.
- Direct modification of operational records.
- Detailed customer-level delivered quantity reporting, which is covered in Feature 19.