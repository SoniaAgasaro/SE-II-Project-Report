# Integrated Data Model

**Status:** Final
**Updated:** 2026-12-02
**Scope:** One company, one or more warehouses.

This document is the authoritative data model for every feature specification in `Final-Warehouse/`. Feature specifications name the entities they use. Attribute names, keys, relationships, status values, and inventory rules in those specifications match this document.

Professor North required automatic supplier-order creation, directed put-away, and directed picking. Those behaviors are specified here as requirements. Choices needed to make those behaviors consistent, such as all-or-nothing order allocation and email transmission of an approved supplier order, are marked **Design decision** so they are not presented as additional professor requirements.

## 1. Scope and naming

- The system stores exactly one `Company`.
- A company operates one or more `Warehouse` records.
- There is no multi-company or multi-tenant data.
- Role names are exactly: **Office Employee**, **Warehouse Worker**, **Driver**, and **Manager**.
- An employee may hold more than one role.
- Office Employees and Managers may work in every warehouse of the company.
- Warehouse Workers and Drivers may act only in warehouses assigned to them.
- If an employee holds Office Employee or Manager together with another role, company-wide access applies.

## 2. Inventory lifecycle

Physical quantity and reserved quantity are stored separately. Available quantity is calculated. It is not stored.

`available = quantity_on_hand - quantity_reserved`

| Step | What changes | What does not change |
|---|---|---|
| Receiving is finalized | `quantity_on_hand` increases at that warehouse's receiving location. | Reserved quantity. Stock in primary, reserve, or shipping staging. |
| Put-away is confirmed | `quantity_on_hand` decreases at the receiving location and increases at the primary or reserve destination by the same quantity. | Reserved quantity. Total on-hand in the warehouse. |
| Customer order allocation | `quantity_reserved` increases at the selected storage location. | `quantity_on_hand`. |
| Picking is confirmed | Reserved stock moves to shipping staging. Source `quantity_on_hand` and `quantity_reserved` decrease. Staging `quantity_on_hand` and `quantity_reserved` increase by the picked quantity. | Warehouse-wide on-hand and warehouse-wide reserved totals. |
| Shipment is confirmed | Staging `quantity_on_hand` and `quantity_reserved` decrease by the shipped quantity. This is the only step that removes physical inventory for a customer order. | Any other location. |
| Delivery is confirmed | Delivery quantities and discrepancies are stored. | Every inventory balance. |

**Design decision:** A customer order is allocated completely or not at all. If available stock cannot cover every line, the order stays `Entered` and no reservation is written. A shortage found during picking is a location problem, not a second allocation.

**Design decision:** Quantity picked but not shipped stays physically at shipping staging. Shipment confirmation clears the reservation for the shipped quantity and also clears the reservation for the unshipped remainder. The unshipped remainder stays on hand at staging so it can be moved back to storage. It is not deducted.

Warehouse min and max levels drive supplier replenishment. They do not choose a put-away bin. Put-away uses the item's primary location and location capacity.

### Balance rules

- `quantity_on_hand` is greater than or equal to zero.
- `quantity_reserved` is greater than or equal to zero.
- `quantity_reserved` is less than or equal to `quantity_on_hand` at the same location.
- A put-away quantity cannot exceed the receipt line's received quantity minus the quantity already put away.
- A pick quantity cannot exceed the remaining allocated quantity on that pick task.
- A ship quantity cannot exceed the quantity of that item sitting reserved at shipping staging for that order.
- A manual move can move only unreserved on-hand quantity.
- An adjustment cannot make on-hand negative or make on-hand less than reserved.
- The same receipt, put-away confirmation, pick confirmation, shipment confirmation, or delivery confirmation cannot post twice. The database unique `idempotency_key` and the document status enforce this. Replaying the same key returns the original result and writes no second transaction.

### Locking and conflicts

Each inventory change locks the affected `InventoryBalance` rows and the controlling document row in one database transaction. The transaction inserts one or more `InventoryTransaction` rows and updates balances together. If any check fails, the transaction rolls back and no partial balance is saved.

`InventoryBalance.version` increments on every successful change. A second worker who read the old version receives HTTP 409. The client reloads and retries. Two workers cannot finalize the same receipt, claim the same customer order, confirm the same pick task, confirm the same shipment, or confirm the same delivery.

### Projected inventory for replenishment

For one item in one warehouse:

`projected = (sum of quantity_on_hand) - (sum of quantity_reserved) + outstanding supplier quantity`

Outstanding supplier quantity is `quantity_ordered - quantity_received` on supplier-order lines for that item and warehouse whose order status is `Approved`, `Sent`, or `PartiallyReceived`.

Draft supplier orders are excluded from `projected`. The replenishment job writes the needed quantity onto the single open draft for that supplier and warehouse instead of counting that draft as supply already on order. This is what prevents a second draft for the same need.

If `projected` is below `ItemWarehousePolicy.minimum_quantity`, the draft line quantity is `maximum_quantity - projected`.

## 3. Status transitions

### Supplier order

`Draft` → `Approved` → `Sent` → `PartiallyReceived` → `Received`

- `Draft` or `Approved` may go to `Cancelled` only when no receipt has been finalized.
- `Sent` may go to `Cancelled` only when no receipt has been finalized.
- `PartiallyReceived` may stay `PartiallyReceived` as more receipts are finalized, or become `Received` when every line's received quantity is at least the ordered quantity.
- `Received` and `Cancelled` are terminal.
- A finalized receipt never returns a line's received quantity to an earlier value.

### Receipt

`Open` → `Finalized`

`Finalized` is terminal. Lines cannot be added after finalizing.

### Put-away task

`Pending` → `InProgress` → `Completed`

A task may remain `InProgress` after a partial confirmation. `Pending` or `InProgress` may go to `Deferred` when the worker cannot reach the location. A deferred task returns to `Pending` at the end of that worker's queue.

### Customer order

`Entered` → `Allocated` → `Picking` → `Picked` → `Shipped` → `Delivered`

- `Entered` or `Allocated` may go to `Cancelled`. Cancellation removes any reservation.
- `Allocated` → `Picking` when one warehouse worker claims the order.
- `Picking` → `Picked` when every pick task is `Completed` or `Short`.
- `Picked` → `Shipped` when the shipment is confirmed.
- `Shipped` → `Delivered` when delivery is confirmed, including a partial delivery or a refusal. Refusal is recorded on the delivery, and the customer order still leaves `Shipped` so the outcome is closed.
- `Picking`, `Picked`, `Shipped`, and `Delivered` cannot return to `Entered`.

### Pick task

`Pending` → `InProgress` → `Completed` or `Short`

### Shipment

`Pending` → `Confirmed`

`Confirmed` is terminal.

### Delivery

`Assigned` → `Delivered`, `Partial`, or `Refused`

Those three outcomes are terminal.

## 4. Entities

### Company

The single business that operates the warehouses.

| Attribute | Rules |
|---|---|
| `company_id` | Primary key. System-generated. Immutable. |
| `singleton_key` | Always `1`. Unique. Guarantees one row. |
| `company_name` | Required. |
| `business_address` | Required. |
| `phone` | Required. Validated format. |
| `email` | Required. Validated format. |

A company row is never deleted.

### Warehouse

A physical building operated by the company.

| Attribute | Rules |
|---|---|
| `warehouse_id` | Primary key. Immutable. |
| `company_id` | Foreign key to Company. Required. |
| `warehouse_name` | Required. Unique within the company. |
| `address` | Required. |
| `phone` | Required. |
| `email` | Required. Validated format. |
| `active_status` | `Active` or `Inactive`. |

### Location

A storage position inside one warehouse. Directed work uses `sequence_number`, aisle, rack, shelf, and bin. This is not a map and it is not GPS.

| Attribute | Rules |
|---|---|
| `location_id` | Primary key. Immutable. |
| `warehouse_id` | Foreign key to Warehouse. Required. |
| `location_code` | Required. Unique within the warehouse. |
| `location_type` | `Receiving`, `Primary`, `Reserve`, or `ShippingStaging`. |
| `aisle` | Optional label, used in directions when present. |
| `rack` | Optional label. |
| `shelf` | Optional label. |
| `bin` | Optional label. |
| `sequence_number` | Required positive integer. Unique among active locations in the warehouse. Lower numbers are visited first. |
| `capacity_quantity` | Optional. Maximum on-hand units. Null means no configured limit. |
| `active_status` | `Active` or `Inactive`. |

Each warehouse has exactly one active `Receiving` location and exactly one active `ShippingStaging` location.

### Item

A product the warehouse buys, stores, and sells.

| Attribute | Rules |
|---|---|
| `item_id` | Primary key. Immutable. |
| `sku` | Required. Unique. |
| `upc` | Optional. Unique when present. |
| `description` | Required. |
| `selling_price` | Required. Greater than zero. |
| `active_status` | `Active` or `Inactive`. |

### ItemWarehousePolicy

Minimum stock, maximum stock, primary pick location, and preferred supplier for one item in one warehouse.

| Attribute | Rules |
|---|---|
| `item_warehouse_policy_id` | Primary key. |
| `item_id` | Foreign key to Item. |
| `warehouse_id` | Foreign key to Warehouse. Unique together with `item_id`. |
| `minimum_quantity` | Required. Greater than or equal to zero. |
| `maximum_quantity` | Required. Greater than or equal to `minimum_quantity`. |
| `primary_location_id` | Foreign key to a `Primary` location in the same warehouse. Required before directed picking or put-away of the item. |
| `preferred_supplier_id` | Foreign key to Supplier. Optional. Required before automatic replenishment can create an order line. |

**Design decision:** Office Employees maintain minimum and maximum. The system does not calculate those two numbers from sales history. The original requirement that the levels reflect how quickly an item sells is met by the values the office enters.

### Supplier

A business that sells products to the warehouse.

| Attribute | Rules |
|---|---|
| `supplier_id` | Primary key. |
| `supplier_name` | Required. |
| `address` | Required. |
| `phone` | Required. |
| `email` | Required. Used when an approved order is sent. |
| `supplier_account_number` | Optional. |
| `terms` | Optional. |
| `shipping_time_days` | Optional. Zero or greater. |
| `rating` | Optional. Maintained by an Office Employee. The system does not calculate it. |
| `active_status` | `Active` or `Inactive`. |

### SupplierItem

The cost a supplier charges for an item.

| Attribute | Rules |
|---|---|
| `supplier_item_id` | Primary key. |
| `supplier_id` | Foreign key to Supplier. |
| `item_id` | Foreign key to Item. Unique together with `supplier_id`. |
| `unit_cost` | Required. Zero or greater. |
| `effective_date` | Required. The order line copies the cost in effect when the line is created. |

### Customer

A store or business that buys from the warehouse.

| Attribute | Rules |
|---|---|
| `customer_id` | Primary key. |
| `customer_number` | Required. Unique. |
| `customer_name` | Required. |
| `address` | Required. This is the delivery address. |
| `phone` | Required. |
| `email` | Required. |
| `active_status` | `Active` or `Inactive`. |

### Employee

A person who works for the company. The employee record is also the login identity. There is no separate user account.

| Attribute | Rules |
|---|---|
| `employee_id` | Primary key. |
| `employee_number` | Required. Unique. Used at office login and scanner login. |
| `employee_name` | Required. |
| `phone` | Optional. |
| `email` | Required. Unique. |
| `password_hash` | Required. Never returned by the API. |
| `active_status` | `Active` or `Inactive`. |

### EmployeeRole

| Attribute | Rules |
|---|---|
| `employee_id` | Foreign key. Part of the primary key. |
| `role_name` | `OfficeEmployee`, `WarehouseWorker`, `Driver`, or `Manager`. Part of the primary key. |

The displayed names are Office Employee, Warehouse Worker, Driver, and Manager.

### EmployeeWarehouse

| Attribute | Rules |
|---|---|
| `employee_id` | Foreign key. Part of the primary key. |
| `warehouse_id` | Foreign key. Part of the primary key. |

Required for every employee whose only roles are Warehouse Worker, Driver, or both. Empty for employees who have Office Employee or Manager access, because those two roles cover every warehouse.

### UserSession

| Attribute | Rules |
|---|---|
| `session_id` | Primary key. |
| `employee_id` | Foreign key. |
| `client_type` | `Office`, `Scanner`, or `DriverDevice`. |
| `issued_at` | Required. |
| `last_activity_at` | Required. |
| `expires_at` | Required. |
| `revoked_at` | Empty until logout, timeout, or deactivation. |

An office session expires after 15 minutes without activity. A scanner or driver-device session expires after 8 hours. Logout and employee deactivation set `revoked_at`. A revoked or expired session cannot call the API.

### Route

A delivery route. The route does not store turn-by-turn directions.

| Attribute | Rules |
|---|---|
| `route_id` | Primary key. |
| `route_code` | Required. Unique. |
| `route_name` | Required. |
| `active_status` | `Active` or `Inactive`. |

### RouteStop

| Attribute | Rules |
|---|---|
| `route_stop_id` | Primary key. |
| `route_id` | Foreign key. |
| `customer_id` | Foreign key. Unique together with `route_id`. |
| `sequence_number` | Required. Unique within the route. |

### SupplierOrder

An order sent to a supplier for one warehouse.

| Attribute | Rules |
|---|---|
| `supplier_order_id` | Primary key. |
| `supplier_id` | Foreign key. |
| `warehouse_id` | Foreign key. |
| `po_number` | Required. Unique. |
| `order_date` | Required. |
| `status` | `Draft`, `Approved`, `Sent`, `PartiallyReceived`, `Received`, or `Cancelled`. |
| `origin` | `Automatic` or `Manual`. |
| `created_by_employee_id` | Empty when the scheduled job creates the order. |
| `approved_by_employee_id` | Set when status becomes `Approved`. |
| `sent_at` | Set when transmission succeeds. |

At most one `Draft` order with `origin = Automatic` may exist for the same supplier and warehouse.

### SupplierOrderLine

| Attribute | Rules |
|---|---|
| `supplier_order_line_id` | Primary key. |
| `supplier_order_id` | Foreign key. |
| `item_id` | Foreign key. Unique together with `supplier_order_id`. |
| `quantity_ordered` | Integer greater than zero. |
| `quantity_received` | Integer. Zero or greater. Never greater than the total finalized received quantity. |
| `unit_cost` | Copied from `SupplierItem` when the line is created. |
| `system_calculated` | True when the replenishment job owns the quantity. An Office Employee edit sets it to false. |

### Receipt

One receiving session against one supplier order. A later physical delivery of the same order is a new receipt. Finalizing the same receipt twice is not allowed.

| Attribute | Rules |
|---|---|
| `receipt_id` | Primary key. |
| `supplier_order_id` | Foreign key. |
| `warehouse_id` | Foreign key. Must match the order warehouse. |
| `receiving_location_id` | Foreign key to that warehouse's `Receiving` location. |
| `receiving_employee_id` | Foreign key to Employee. |
| `inbound_reference` | Optional carrier or inbound bill-of-lading number. This is not the outbound `BillOfLading`. |
| `status` | `Open` or `Finalized`. |
| `idempotency_key` | Required. Unique. |
| `finalized_at` | Set once. |

### ReceiptLine

| Attribute | Rules |
|---|---|
| `receipt_line_id` | Primary key. |
| `receipt_id` | Foreign key. |
| `supplier_order_line_id` | Foreign key. |
| `item_id` | Foreign key. |
| `quantity_received` | Integer. Zero or greater. |
| `quantity_put_away` | Integer. Zero or greater. Cannot exceed `quantity_received`. |
| `discrepancy_status` | `None`, `Short`, or `Over`. |

Overage is stored and reported. It does not block finalizing. The extra units increase on-hand at the receiving location because they physically arrived.

### PutAwayTask

The direction a worker follows for one quantity of one item.

| Attribute | Rules |
|---|---|
| `put_away_task_id` | Primary key. |
| `receipt_line_id` | Foreign key. |
| `item_id` | Foreign key. |
| `warehouse_id` | Foreign key. |
| `source_location_id` | Receiving location. |
| `recommended_location_id` | Primary location, or a reserve location when primary capacity cannot take the quantity. |
| `quantity_to_put_away` | Integer greater than zero. |
| `quantity_completed` | Integer. Zero or greater. Cannot exceed `quantity_to_put_away`. |
| `sequence_number` | Copied from the recommended location so tasks sort in walk order. |
| `status` | `Pending`, `InProgress`, `Deferred`, or `Completed`. |
| `assigned_employee_id` | Warehouse Worker who claimed the task. |
| `idempotency_key` | Unique per confirmation request. |

### ReplenishmentException

A need the scheduled job could not turn into a draft line.

| Attribute | Rules |
|---|---|
| `replenishment_exception_id` | Primary key. |
| `item_id` | Foreign key. |
| `warehouse_id` | Foreign key. |
| `reason` | `NoSupplier`, `InactiveSupplier`, `NoSupplierItemCost`, `ManualDraftBelowMinimum`, or `MinimumAboveMaximum`. |
| `created_at` | Required. |
| `resolved_at` | Empty until an Office Employee corrects the setup or stock. |

### CustomerOrder

| Attribute | Rules |
|---|---|
| `customer_order_id` | Primary key. |
| `customer_id` | Foreign key. |
| `warehouse_id` | Foreign key. The warehouse that will pick and ship the order. |
| `customer_po_number` | Optional. |
| `order_date` | Required. |
| `requested_ship_date` | Optional. |
| `status` | `Entered`, `Allocated`, `Picking`, `Picked`, `Shipped`, `Delivered`, or `Cancelled`. |
| `claimed_by_employee_id` | Set while status is `Picking`. Empty after the pick is finished. |

Only one worker can claim an order. A second claim receives HTTP 409.

### CustomerOrderLine

| Attribute | Rules |
|---|---|
| `customer_order_line_id` | Primary key. |
| `customer_order_id` | Foreign key. |
| `item_id` | Foreign key. Unique together with `customer_order_id`. |
| `quantity_ordered` | Integer greater than zero. |
| `quantity_allocated` | Integer. Zero until allocation, then equal to `quantity_ordered`. |
| `quantity_picked` | Integer. Zero or greater. Cannot exceed `quantity_allocated`. |
| `quantity_shipped` | Integer. Zero or greater. Cannot exceed `quantity_picked`. |
| `unit_price` | Copied from `Item.selling_price` when the line is saved. |

### Allocation

The reservation of one line at one storage location.

| Attribute | Rules |
|---|---|
| `allocation_id` | Primary key. |
| `customer_order_line_id` | Foreign key. |
| `location_id` | Foreign key to a `Primary` or `Reserve` location. |
| `quantity_allocated` | Integer greater than zero. |
| `quantity_picked` | Integer. Zero or greater. Cannot exceed `quantity_allocated`. |

The system fills the primary location first, then other locations that already hold available stock, in `sequence_number` order.

### PickTask

One directed stop for a picker.

| Attribute | Rules |
|---|---|
| `pick_task_id` | Primary key. |
| `customer_order_id` | Foreign key. |
| `customer_order_line_id` | Foreign key. |
| `allocation_id` | Foreign key. |
| `item_id` | Foreign key. |
| `source_location_id` | Location the worker must visit. |
| `staging_location_id` | That warehouse's `ShippingStaging` location. |
| `sequence_number` | From the source location. |
| `quantity_required` | Integer greater than zero. |
| `quantity_picked` | Integer. Zero or greater. Cannot exceed `quantity_required`. |
| `status` | `Pending`, `InProgress`, `Completed`, or `Short`. |
| `idempotency_key` | Unique per confirmation request. |

### Shipment

One shipment for one customer order.

| Attribute | Rules |
|---|---|
| `shipment_id` | Primary key. |
| `customer_order_id` | Foreign key. Unique. One shipment per order. |
| `warehouse_id` | Foreign key. |
| `status` | `Pending` or `Confirmed`. |
| `package_count` | Integer greater than zero when confirmed. |
| `driver_employee_id` | Optional until delivery is assigned. |
| `shipped_at` | Set when confirmed. |
| `confirming_employee_id` | Warehouse Worker who confirmed. |
| `idempotency_key` | Required. Unique. |

### ShipmentLine

| Attribute | Rules |
|---|---|
| `shipment_line_id` | Primary key. |
| `shipment_id` | Foreign key. |
| `customer_order_line_id` | Foreign key. |
| `item_id` | Foreign key. |
| `quantity_shipped` | Integer. Zero or greater. |
| `unit_price` | Copied from the customer-order line. |

### BillOfLading

The outbound shipment document. It is not the inbound carrier reference stored on `Receipt`.

| Attribute | Rules |
|---|---|
| `bill_of_lading_id` | Primary key. |
| `shipment_id` | Foreign key. Unique. |
| `ship_from` | Copied from the shipping warehouse and the company. |
| `ship_to` | Copied from the customer address. |
| `customer_number` | Copied from the customer. |
| `po_number` | Copied from the customer order when present. |
| `driver_name` | Copied when a driver is assigned. |
| `delivery_date` | Empty until delivery is confirmed. |
| `received_by` | Empty until delivery is confirmed. |

### Delivery

| Attribute | Rules |
|---|---|
| `delivery_id` | Primary key. |
| `shipment_id` | Foreign key. Unique. |
| `driver_employee_id` | Foreign key. The assigned Driver. |
| `route_id` | Optional foreign key, used when the customer is on a route. |
| `status` | `Assigned`, `Delivered`, `Partial`, or `Refused`. |
| `delivery_date` | Set on confirmation. |
| `received_by` | Name of the person who received the goods, when known. |
| `confirmation_details` | Optional note. |
| `idempotency_key` | Required. Unique. |

Confirming a delivery does not insert an `InventoryTransaction`.

### DeliveryLine

| Attribute | Rules |
|---|---|
| `delivery_line_id` | Primary key. |
| `delivery_id` | Foreign key. |
| `shipment_line_id` | Foreign key. |
| `item_id` | Foreign key. |
| `quantity_delivered` | Integer. Zero or greater. |

### InventoryBalance

Current quantity of one item at one location.

| Attribute | Rules |
|---|---|
| `inventory_balance_id` | Primary key. |
| `item_id` | Foreign key. Unique together with `location_id`. |
| `location_id` | Foreign key. |
| `quantity_on_hand` | Integer. Zero or greater. |
| `quantity_reserved` | Integer. Zero or greater. Less than or equal to on-hand. |
| `version` | Integer. Incremented on every change. Used for conflict detection. |

### InventoryTransaction

Append-only history. Rows are never updated or deleted.

| Attribute | Rules |
|---|---|
| `inventory_transaction_id` | Primary key. |
| `transaction_type` | `Receipt`, `PutAway`, `Allocate`, `Deallocate`, `Pick`, `Ship`, `Adjustment`, or `ManualMove`. |
| `item_id` | Foreign key. |
| `warehouse_id` | Foreign key. |
| `source_location_id` | Foreign key when stock leaves a location. |
| `destination_location_id` | Foreign key when stock arrives at a location. |
| `quantity` | Integer greater than zero. |
| `employee_id` | Foreign key. Empty only for the scheduled replenishment job, which does not move inventory. |
| `occurred_at` | Required. |
| `source_document_type` | `Receipt`, `PutAwayTask`, `CustomerOrder`, `PickTask`, `Shipment`, `InventoryCount`, or `ManualMove`. |
| `source_document_id` | Identifier of that document. |
| `idempotency_key` | Required. Unique. |

Transaction effects:

- `Receipt`: destination receiving location on-hand increases.
- `PutAway`: source on-hand decreases and destination on-hand increases.
- `Allocate`: destination reserved increases. On-hand does not change.
- `Deallocate`: source reserved decreases. On-hand does not change.
- `Pick`: source on-hand and reserved decrease; staging on-hand and reserved increase.
- `Ship`: staging on-hand and reserved decrease.
- `Adjustment`: on-hand at one location increases or decreases and cannot break the balance rules.
- `ManualMove`: unreserved on-hand moves between two locations in the same warehouse.

### InventoryCount

A physical count. Saving a count does not change `InventoryBalance`. An approved adjustment does.

| Attribute | Rules |
|---|---|
| `inventory_count_id` | Primary key. |
| `item_id` | Foreign key. |
| `location_id` | Foreign key. |
| `counted_quantity` | Integer. Zero or greater. |
| `recorded_quantity` | On-hand at the time of the count. |
| `employee_id` | Warehouse Worker who counted. |
| `counted_at` | Required. |
| `adjustment_transaction_id` | Empty until a Manager or Office Employee posts an adjustment. |

## 5. Relationship cardinalities

- One Company operates one or more Warehouses.
- One Warehouse contains one or more Locations.
- One Item has zero or more ItemWarehousePolicy rows, at most one per warehouse.
- One Item is sold by zero or more Suppliers through SupplierItem. One Supplier supplies zero or more Items.
- One Supplier has zero or more SupplierOrders. One SupplierOrder belongs to one Supplier and one Warehouse and has one or more SupplierOrderLines.
- One SupplierOrder has zero or more Receipts. One Receipt has one or more ReceiptLines. One ReceiptLine has one or more PutAwayTasks when its received quantity is greater than zero.
- One Customer places zero or more CustomerOrders. One CustomerOrder belongs to one Customer and one Warehouse and has one or more CustomerOrderLines.
- One CustomerOrderLine has one or more Allocations when the order is allocated, and those allocations produce PickTasks.
- One CustomerOrder has at most one Shipment. One Shipment has one BillOfLading and at most one Delivery.
- One Route has zero or more RouteStops. One Customer may appear on more than one Route.
- One Employee has one or more EmployeeRole rows and zero or more EmployeeWarehouse rows.
- One InventoryBalance links one Item and one Location. InventoryTransaction records every change.

## 6. Data ownership

| Data | Owner | Who may change it |
|---|---|---|
| Company, Warehouse, Location, Item, Customer, Employee, Route | Office administration | Office Employee. Manager may read. |
| Supplier, SupplierItem, ItemWarehousePolicy, SupplierOrder | Purchasing, performed by Office Employees | Office Employee. The replenishment job may insert or update automatic draft lines that are still `system_calculated`. |
| Receipt, PutAwayTask, InventoryCount, PickTask | Warehouse operations | Warehouse Worker assigned to that warehouse. Manager may read. |
| InventoryBalance and InventoryTransaction | Warehouse operations | Only the transaction that implements the lifecycle above. No screen edits a balance directly. |
| CustomerOrder before `Picking` | Office administration | Office Employee. |
| CustomerOrder from `Picking` through `Picked` | Warehouse operations | The claiming Warehouse Worker, through pick tasks only. |
| Shipment and BillOfLading | Warehouse operations | Warehouse Worker assigned to that warehouse. |
| Delivery | Transportation | The assigned Driver. |
| Reports | Management | Manager read-only. |
