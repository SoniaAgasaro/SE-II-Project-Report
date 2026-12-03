# Feature: Employee Maintenance

**Feature ID:** 7
**Branch pattern:** `feature/7-employee-maintenance`
**Status:** Final
**Created:** 2026-10-13
**Updated:** 2026-12-02
**Input:** Maintain employees, their roles, their warehouse assignments, and their sign-in sessions.

## User Stories

### US-7.1: Add an employee
**As an** Office Employee
**I want to** add an employee with a number, name, email, password, and at least one role
**So that** the person can be identified on warehouse work and can sign in.

**Priority:** P1
**Independent test:** Create an employee with the Warehouse Worker role and one warehouse assignment, then confirm a login with that employee number and password returns a session.

### US-7.2: Update employee information
**As an** Office Employee
**I want to** update an employee's name, contact information, roles, and warehouse assignments
**So that** access matches the work the employee currently does.

**Priority:** P1
**Independent test:** Add the Driver role to an existing Warehouse Worker and confirm the employee can call a driver endpoint and still call a warehouse-worker endpoint.

### US-7.3: Deactivate an employee
**As an** Office Employee
**I want to** deactivate an employee who no longer works here
**So that** the person cannot sign in and historical actions still show that person's name.

**Priority:** P1
**Independent test:** Deactivate an employee who has an open session and confirm the session is revoked and a new login is rejected.

### US-7.4: Sign in and sign out
**As an** employee
**I want to** sign in with my employee number and password and sign out when I finish
**So that** only my own session can perform work in my role.

**Priority:** P1
**Independent test:** Sign in, call an endpoint allowed for the role, sign out, and confirm the same token then receives HTTP 401.

### US-7.5: Sign in on a scanner
**As a** Warehouse Worker
**I want to** scan my employee number and enter my password on a shared scanner
**So that** the scanner session belongs to me and times out on the scanner schedule.

**Priority:** P1
**Independent test:** Submit a scanner login with employee number and password and confirm the session client type is Scanner and the expiry is 8 hours from issue.

## Functional Requirements

- **FR-001**: The system MUST allow an Office Employee to add, update, and deactivate employees.
- **FR-002**: The system MUST require `employee_number`, `employee_name`, `email`, and a password of at least 12 characters on create.
- **FR-003**: `employee_number` and `email` MUST each be unique.
- **FR-004**: The system MUST store only a bcrypt or Argon2 password hash with a work factor of at least 12. The API MUST NOT return the hash or the password.
- **FR-005**: An employee MUST have one or more roles. The role names MUST be Office Employee, Warehouse Worker, Driver, and Manager.
- **FR-006**: An employee whose roles are only Warehouse Worker, only Driver, or both MUST have at least one warehouse assignment. That employee MUST be rejected on warehouse-scoped actions outside those warehouses.
- **FR-007**: An employee with the Office Employee role or the Manager role MAY access every warehouse of the single company. Warehouse assignment rows are not required for those two roles.
- **FR-008**: Login MUST accept employee number and password and MUST create a UserSession. A wrong password MUST NOT create a session.
- **FR-009**: An office session MUST expire after 15 minutes without activity. A scanner session and a driver-device session MUST expire after 8 hours.
- **FR-010**: Logout MUST set `revoked_at` on that session. A revoked or expired session MUST receive HTTP 401.
- **FR-011**: Scanner login MUST set `client_type` to Scanner. The scanner MAY fill `employee_number` from a barcode. The password MUST still be entered. A barcode alone MUST NOT create a session.
- **FR-012**: Deactivation MUST set the employee inactive, revoke every open session, and reject future logins. Historical receipts, counts, picks, shipments, and deliveries MUST keep the employee identifier.
- **FR-013**: An inactive employee MUST NOT be newly assigned as a receiver, picker, driver, or confirming employee.
- **FR-014**: Every later feature endpoint MUST check the session, the role, and the warehouse scope defined in that feature.

## Assumptions

- The employee record is the only login identity. There is no separate user account.
- **Design decision:** Office and Manager access is company-wide because the system has one company and those jobs cross warehouses. Floor and driver access is warehouse-specific.
- **Design decision:** Password reset by email delivery is not specified. An Office Employee can set a new password on the employee record.
- Session lengths match `docs/NFRS.md` and ADR-009.

## Edge Cases

- An employee is saved with no role.
- A Warehouse Worker is saved with no warehouse.
- The employee number or email already exists.
- A deactivated employee tries to sign in.
- Two people use one scanner. The second person must sign in, which replaces use of the prior session only after that session is logged out or a new login is completed for the second employee. The first session remains valid until logout, timeout, or deactivation, so the screen MUST show the signed-in employee name.
- An Office Employee deactivates the employee who is currently picking an order. The claim remains until a Manager releases it, and the deactivated employee cannot confirm further picks.

## Success Criteria

- A new employee with a valid role can sign in and receives HTTP 403 on an endpoint outside that role.
- A Warehouse Worker assigned only to warehouse A receives HTTP 403 on a receipt for warehouse B.
- After logout, the previous session token receives HTTP 401.
- After deactivation, login fails and open sessions receive HTTP 401.
- A scanner login without a password does not create a session.
- Historical pick and receipt rows still display the deactivated employee's name.

## Key Entities

- **Employee**
- **EmployeeRole**
- **EmployeeWarehouse**
- **UserSession**
- **Warehouse**

## Initial Data Model

- Employee: `employee_id`, `employee_number`, `employee_name`, `phone`, `email`, `password_hash`, `active_status`.
- EmployeeRole: `employee_id`, `role_name`. The pair is unique.
- EmployeeWarehouse: `employee_id`, `warehouse_id`. The pair is unique.
- UserSession: `session_id`, `employee_id`, `client_type`, `issued_at`, `last_activity_at`, `expires_at`, `revoked_at`.
- `client_type` is `Office`, `Scanner`, or `DriverDevice`.

## Gherkin AC

### US-7.1 — Add an employee

#### Scenario: Employee is created with a role and warehouse
**Given** an Office Employee is signed in
**When** the employee saves a worker with a unique employee number, name, email, a password of at least 12 characters, the Warehouse Worker role, and warehouse A
**Then** the system stores the employee and the role
**And** the response does not contain the password or the password hash

### US-7.2 — Update employee information

#### Scenario: A second role is added
**Given** an active employee has the Warehouse Worker role
**When** an Office Employee adds the Driver role and saves
**Then** the system stores both roles
**And** the employee can perform warehouse-worker actions and driver actions that the warehouse assignment allows

### US-7.3 — Deactivate an employee

#### Scenario: Deactivation revokes access and keeps history
**Given** an employee has recorded a receipt and has an open session
**When** an Office Employee deactivates the employee
**Then** the system marks the employee inactive
**And** the open session is revoked
**And** a new login is rejected
**And** the receipt still names that employee

### US-7.4 — Sign in and sign out

#### Scenario: Login and logout control the session
**Given** an active employee has a correct employee number and password
**When** the employee signs in and then signs out
**Then** the system creates a session on login
**And** the session is revoked on logout
**And** a later call with that session receives HTTP 401

#### Scenario: A wrong password is rejected
**Given** an active employee exists
**When** a caller submits that employee number with the wrong password
**Then** the system does not create a session

### US-7.5 — Sign in on a scanner

#### Scenario: Scanner login requires a password
**Given** an active Warehouse Worker is at a shared scanner
**When** the worker scans the employee number and enters the correct password with client type Scanner
**Then** the system creates a Scanner session that expires 8 hours after issue
**And** the session shows that worker's name

#### Scenario: A badge scan without a password is rejected
**Given** a scanner has the employee number from a barcode
**When** the login is submitted without a password
**Then** the system does not create a session

## Data Ownership

- Employee, EmployeeRole, EmployeeWarehouse, and the password hash are owned by office administration.
- An Office Employee may create and update them and may deactivate an employee.
- A Manager may read employee name, number, roles, and assignments, and MUST NOT read or set the password.
- Operational features may store `employee_id` on transactions and MUST NOT change roles or passwords.

## API Requirements

- `POST /sessions` — login. Body: `employee_number`, `password`, `client_type`. No prior session required. HTTP 401 when the credentials are wrong or the employee is inactive.
- `DELETE /sessions/current` — logout. Requires a session. Revokes that session.
- `GET /employees` — list. Query `active` and `role`. Roles: Office Employee, Manager.
- `GET /employees/{id}` — read name, number, contact, roles, and warehouse assignments. The password hash is omitted. Roles: Office Employee, Manager.
- `POST /employees` — create. Role: Office Employee.
- `PUT /employees/{id}` — update name, contact, roles, and warehouse assignments. Role: Office Employee.
- `PUT /employees/{id}/password` — set a new password. Role: Office Employee.
- `PATCH /employees/{id}/deactivate` — deactivate and revoke sessions. Role: Office Employee.
- HTTP 400 validation, HTTP 401 no session or bad credentials, HTTP 403 role denied, HTTP 404 not found, HTTP 409 duplicate employee number or email.
- Warehouse scope for later endpoints is evaluated from EmployeeRole and EmployeeWarehouse. This feature's employee administration endpoints are company-wide for the Office Employee.

## Screen Requirements

- **Employee Maintenance screen**: search by name or employee number, filter by role and active status, and a form for name, number, email, phone, roles, and warehouse assignments. Password is entered on create and on a separate set-password action. It is not displayed afterward. Deactivate asks for confirmation.
- **Sign-in screen**: employee number, password, and client type. The scanner can fill the employee number from a scan. The signed-in name is visible on scanner screens.
- **Image status:** no screen image is stored for this feature.

## Definition of Done

- Roles, warehouse scope, password handling, session timeout, logout, and deactivation match ADR-004, ADR-009, and `docs/NFRS.md`.
- Each user story has a matching scenario.
- The specification does not add a second company or a separate user table.
- No reference points outside `Final-Warehouse/`.

## Out of Scope

- Payroll, benefits, and shift scheduling.
- Email password-reset links.
- Badge-only authentication without a password.
- Multi-company identity providers.
