# Feature: Company Maintenance

**Feature ID:** 1
**Branch pattern:** `feature/1-company-maintenance`
**Status:** Final
**Created:** 2026-10-13
**Updated:** 2026-12-02
**Input:** Maintain the single company record used on warehouse documents.

## User Stories

### US-1.1: Add company information
**As an** Office Employee
**I want to** enter the company's name, address, phone, and email
**So that** shipment documents can show the business that operates the warehouses.

**Priority:** P1
**Independent test:** Save a complete company record when none exists, then read it back and confirm the name, address, phone, and email match the saved values.

### US-1.2: Update company information
**As an** Office Employee
**I want to** correct the company name, address, phone, or email
**So that** later documents use the current business information.

**Priority:** P1
**Independent test:** Change the phone number on the existing company record, save, and confirm a second session reads the new phone number.

## Functional Requirements

- **FR-001**: The system MUST allow an Office Employee to create the company record only when no company record exists.
- **FR-002**: The system MUST allow an Office Employee to update the company name, address, phone, and email.
- **FR-003**: The system MUST assign an immutable `company_id`.
- **FR-004**: The system MUST require company name, business address, phone, and email, and MUST reject an invalid phone or email before saving.
- **FR-005**: The system MUST store exactly one company. The unique `singleton_key` is always `1`.
- **FR-006**: The system MUST make the current company name and address available to the outbound bill of lading.
- **FR-007**: The system MUST NOT delete the company record.
- **FR-008**: A Manager MAY read the company record. A Warehouse Worker and a Driver MUST NOT change it.
- **FR-009**: When two Office Employees save the same company record, the system MUST keep the last committed values and MUST return HTTP 409 to the save that used a stale version.

## Assumptions

- The operating business is one company. This is a confirmed scope decision: the system is not multi-company.
- Company information changes rarely and is maintained by an Office Employee.
- **Design decision:** Last committed update wins for this single record, and the other editor is told to reload. Inventory documents do not use this rule. Inventory uses the locking rules in `docs/data-model.md`.

## Edge Cases

- A required field is blank.
- The phone or email format is invalid.
- A second company record is submitted.
- Two Office Employees save at the same time.
- Any user attempts to delete the company.

## Success Criteria

- A valid company record is stored and returned with the same name, address, phone, and email.
- A missing required field or an invalid phone or email is rejected with a field-level message, and the previous record remains unchanged.
- A second create request is rejected and the original `company_id` remains the only company.
- After an update, a later read returns the new values.
- A delete request does not remove the company record.

## Key Entities

- **Company**: the single business that operates the warehouses. Defined in `docs/data-model.md`.

## Initial Data Model

Authoritative definition: `docs/data-model.md`.

- Company: `company_id`, `singleton_key`, `company_name`, `business_address`, `phone`, `email`.
- `company_id` is the primary key.
- `singleton_key` is unique and always `1`.

## Gherkin AC

### US-1.1 — Add company information

#### Scenario: Company information is added
**Given** an Office Employee is signed in
**And** no company record exists
**When** the employee enters a valid company name, address, phone, and email and saves
**Then** the system stores one company record
**And** a later read returns those same values

#### Scenario: Required company information is missing
**Given** an Office Employee is entering the company record
**When** the employee attempts to save with a required field blank
**Then** the system identifies the missing field
**And** the system does not save a company record

#### Scenario: Invalid contact format is rejected
**Given** an Office Employee is entering the company record
**When** the employee saves an invalid email or phone value
**Then** the system rejects the value
**And** the message states the expected format

### US-1.2 — Update company information

#### Scenario: Company information is updated
**Given** a company record already exists
**And** an Office Employee is signed in
**When** the employee changes a company field and saves
**Then** the system stores the updated value
**And** a later read returns the updated value

#### Scenario: A second company record is rejected
**Given** a company record already exists
**When** an Office Employee submits another company record
**Then** the system rejects the create
**And** the original company record remains the only company

#### Scenario: Concurrent update is detected
**Given** two Office Employees have opened the same company record
**When** both save different changes
**Then** the system keeps the first committed values
**And** the second save receives a conflict response telling that employee to reload

## Data Ownership

- **Company** is owned by office administration.
- An Office Employee may create it once and may update it.
- A Manager may read it.
- Shipping may read the name and address for the bill of lading and MUST NOT update the company record.

## API Requirements

- `GET /company` — read the company record. Roles: Office Employee, Manager. Also readable by the shipment document service for bill-of-lading generation.
- `POST /company` — create the company record. Role: Office Employee. Rejected with HTTP 409 when a company already exists.
- `PUT /company` — update the company record. Role: Office Employee. Requires the current version. HTTP 409 when the version is stale.
- The request and response use JSON. The server validates required fields and phone and email formats.
- HTTP 400 for validation errors, HTTP 401 when no session is present, HTTP 403 when the role is not allowed, HTTP 404 when the record does not exist yet, and HTTP 409 for a duplicate create or a stale update.
- The company record cannot be deleted. No delete endpoint is provided.

## Screen Requirements

- **Company Maintenance screen**: shows company name, address, phone, and email, with Save and Cancel. The `company_id` is read-only. Required fields are marked. Validation messages appear beside the field that failed. A successful save shows a confirmation.
- **Image status:** no screen image is stored for this feature. The screen is specified here and is not claimed to be drawn.

## Definition of Done

- The functional requirements and Gherkin scenarios are specified and consistent with `docs/data-model.md`.
- The specification uses the role name Office Employee and does not describe a second company.
- API authorization and validation errors are stated.
- No requirement points at a folder outside `Final-Warehouse/`.
- The missing screen image is listed rather than described as complete.

## Out of Scope

- A second company, a tenant, or a company switcher.
- Company logo and branding.
- Creating employee accounts. Employee authentication is specified in Feature 7.
