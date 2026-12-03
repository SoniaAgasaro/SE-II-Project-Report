# Non-Functional Requirements (NFRs)

These requirements apply across the warehouse system. The authoritative entities and inventory rules are in `docs/data-model.md`. Role names are Office Employee, Warehouse Worker, Driver, and Manager.

## 1. Performance and scalability

- **NFR-PERF-01**: API response time for standard create and update operations, such as saving an item or a customer, MUST be under 500 milliseconds under normal load.
- **NFR-PERF-02**: The system MUST support up to 50 concurrent warehouse workers scanning items simultaneously without degradation in performance.
- **NFR-PERF-03**: A barcode scan on receiving, put-away, or picking MUST return visible success or failure feedback within 200 milliseconds.
- **NFR-PERF-04**: The replenishment job MUST evaluate item-warehouse policies for all active items without blocking receiving, put-away, or picking transactions.
- **NFR-PERF-05**: Item and location searches MUST return results within one second under normal operating conditions.
- **NFR-PERF-06**: Standard warehouse and delivered quantity reports MUST return results within five seconds under normal operating conditions.
- **NFR-PERF-07**: Performance testing MUST include at least 50 concurrent warehouse workers performing scanning and inventory operations.

## 2. Availability and reliability

- **NFR-AVAIL-01**: The system MUST have 99.9 percent uptime during business hours, 6:00 AM to 10:00 PM local time.
- **NFR-AVAIL-02**: Each inventory change MUST run in one database transaction. A failed receipt, put-away, allocation, pick, ship, adjustment, or manual move MUST leave both balances and documents unchanged.
- **NFR-AVAIL-03**: The driver delivery screen MUST retain pending delivery confirmations during network interruptions and synchronize them when connectivity returns. Synchronization MUST validate authentication, driver assignment, and delivery status. Repeated requests MUST NOT create duplicate delivery records.
- **NFR-AVAIL-04**: Repeating an idempotency key for a finalized receipt, put-away confirmation, pick confirmation, shipment confirmation, or delivery confirmation MUST return the original result and MUST NOT post a second inventory transaction.
- **NFR-AVAIL-05**: Concurrent inventory operations MUST prevent duplicate receiving, picking, shipping, and negative inventory. Conflicting requests MUST return HTTP 409 and allow the user to reload current information.
- **NFR-AVAIL-06**: The system MUST support database recovery from daily backups. The maximum acceptable data loss is 24 hours, and the target recovery time is four hours.

## 3. Security

- **NFR-SEC-01**: All web and API traffic MUST be encrypted with TLS 1.3.
- **NFR-SEC-02**: Passwords MUST be hashed using bcrypt with a work factor of at least 12 or Argon2id with appropriately configured security parameters. The API MUST NOT return password hashes. New passwords MUST contain at least 12 characters.
- **NFR-SEC-03**: The API MUST enforce role permissions on every endpoint. The roles are Office Employee, Warehouse Worker, Driver, and Manager. A caller without a valid session receives HTTP 401. A caller whose role or warehouse assignment does not allow the action receives HTTP 403.
- **NFR-SEC-04**: An office session MUST end after 15 minutes without activity. A scanner session and a driver-device session MUST end after 8 hours. Logout MUST revoke the session immediately.
- **NFR-SEC-05**: Deactivating an employee MUST revoke that employee's open sessions and MUST prevent a new login.
- **NFR-SEC-06**: Warehouse Workers and Drivers MUST be limited to their assigned warehouses. Office Employees and Managers may access every warehouse of the single company. Employees with multiple roles receive the combined permissions of their assigned roles, as defined in ADR-004.
- **NFR-SEC-07**: Scanner sign-in MUST require the employee number and password. Scanning the employee number may fill the identifier. A barcode without a password MUST NOT create a session.
- **NFR-SEC-08**: The system stores one company. Authorization MUST NOT include a tenant or company switcher.
- **NFR-SEC-09**: The system MUST use parameterized database queries and server-side input validation to reduce SQL injection risks.
- **NFR-SEC-10**: Employee authentication, authorization failures, inventory adjustments, order approvals, and shipment confirmations MUST be recorded in audit logs.
- **NFR-SEC-11**: Offline delivery information MUST be securely stored on the device and removed after successful synchronization when no longer needed.

## 4. Usability and accessibility

- **NFR-USE-01**: Receiving, put-away, and picking screens MUST be usable on a handheld scanner or tablet. Buttons and scan fields MUST have a touch target of at least 44 by 44 pixels.
- **NFR-USE-02**: A successful scan MUST show a clear success state. A failed scan MUST show a clear error state and MUST state what to scan next.
- **NFR-USE-03**: Error messages MUST name the field or scan that failed and the correction, for example "Wrong location. Scan location A-01-02."
- **NFR-USE-04**: Put-away and picking MUST show the next task before asking for a quantity. The worker must be able to read the item, the quantity, and the location without leaving the task screen.
- **NFR-USE-05**: Success, warning, and error messages MUST use readable text and MUST NOT rely on color alone.
- **NFR-USE-06**: Office and management screens MUST support keyboard navigation and clearly labeled input fields.
- **NFR-USE-07**: Driver delivery screens MUST be usable on mobile devices and display the current synchronization status.

## 5. Maintainability and data integrity

- **NFR-MAINT-01**: Automated tests MUST cover replenishment quantity, receipt finalizing, put-away, allocation, picking, shipment confirmation, and the rejection of a second confirmation.
- **NFR-MAINT-02**: Database backups MUST run daily and MUST be retained for 30 days.
- **NFR-MAINT-03**: `InventoryTransaction` records MUST be append-only. Finalized operational documents MUST retain their historical information and may only receive authorized lifecycle updates. Referenced master data MUST be deactivated rather than deleted.
- **NFR-MAINT-04**: On-hand and reserved quantities MUST stay within the balance rules in `docs/data-model.md`. The database constraints and the transaction checks MUST both reject a violation.
- **NFR-MAINT-05**: Automated tests MUST verify concurrent inventory operations, duplicate confirmation prevention, role permissions, warehouse restrictions, and offline delivery synchronization.
- **NFR-MAINT-06**: Database backup restoration MUST be tested at least once every 30 days.
- **NFR-MAINT-07**: API endpoints MUST be documented using OpenAPI, including request parameters, responses, permissions, and error codes.
- **NFR-MAINT-08**: Feature specifications, database definitions, ADRs, and architecture diagrams MUST remain consistent with the authoritative integrated data model.

## 6. Interoperability and hardware

- **NFR-INT-01**: Receiving, put-away, picking, and item search MUST accept USB and Bluetooth scanners that type characters and then send Enter. No scanner-vendor driver is required.
- **NFR-INT-02**: The outbound bill of lading MUST be printable as a PDF.
- **NFR-INT-03**: **Design decision:** An approved supplier order is sent as an email to the supplier's email address with a PDF of the order attached. The system records success or failure. This transmission choice is a project decision, not a separate professor requirement.
- **NFR-INT-04**: Carrier-label integration with external parcel services is out of scope. The API MUST NOT require a carrier account for shipment confirmation.

## 7. Requirements Traceability

The following table connects system quality requirements to the relevant feature specifications and architecture decisions.

| Quality Attribute | NFR Reference | Related Features | Related ADRs |
|---|---|---|---|
| Performance and scalability | NFR-PERF-01–07 | Features 1–19 | ADR-001, ADR-002, ADR-003 |
| Automatic replenishment | NFR-PERF-04, NFR-MAINT-01 | Features 9, 10 | ADR-010 |
| Availability and reliability | NFR-AVAIL-01–06 | Features 4, 11–16 | ADR-001, ADR-008 |
| Authentication and authorization | NFR-SEC-01–11 | Features 1–19, especially Feature 7 | ADR-002, ADR-004, ADR-009 |
| Usability and accessibility | NFR-USE-01–07 | Features 11, 12, 14, 16, 17 | ADR-006, ADR-011 |
| Maintainability and data integrity | NFR-MAINT-01–08 | Features 1–19 | ADR-003, ADR-005, ADR-008 |
| Barcode scanning | NFR-INT-01 | Features 11, 12, 14, 17 | ADR-006 |
| Supplier order transmission | NFR-INT-03 | Features 9, 10 | ADR-002, ADR-010 |
| Shipment documentation | NFR-INT-02, NFR-INT-04 | Features 15, 16 | ADR-001, ADR-002 |
| Discrepancy handling and reporting | NFR-MAINT-03, NFR-MAINT-04 | Features 11, 15, 16, 18, 19 | ADR-005, ADR-007, ADR-008 |

All requirements MUST be verified through functional testing, performance testing, security testing, or documentation review before implementation is considered complete.