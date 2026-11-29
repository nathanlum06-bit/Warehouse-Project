# Feature: Company Maintenance

**Feature ID:** 1

**Branch pattern:** `feature/feature-1-maintain-company`

**Status:** Draft

**Created:** 2026-09-23

**Input:** Maintain company information - Create / Update - including Company ID, Company Name, Address, Phone Number, Email, Website, Business Hours

**Depends On:**

**Related:** feature-2-maintain-warehouse

---

## User Stories

### US-1.1: Create Company Information

**As a** Company Admin

**I want to** create the company's initial information

**So that** the system reflects the company's baseline information


### US-1.2: Update Information

**As a** Company Admin

**I want to** update information about the company

**So that** the company's information remains accurate and up to date


---

## Functional Requirements (Rules)

- **FR-001:** System MUST maintain information for one company.
- **FR-002:** System MUST allow an authorized admin to create and update information about the company
- **FR-003:** Company MUST include: Company ID, Company Name, Address, Phone Number, Email, Website, Business Hours
- **FR-004:** System MUST save information about the company
- **FR-005:** System MUST display company information
- **FR-006:** System MUST check that the information is correct and acceptable before allowing it to be saved (Validation)
- **FR-007:** System MUST only allow authorized users to maintain company information 
- **FR-008:** System MUST display error messages if required input fields are invalid or empty 
---

## Key Entities

- **Company**: Buys products in bulk from suppliers and sells to convenience stores. Includes: Company ID, Company Name, Address, Phone Number, Email, Website, Business Hours

- **Warehouse:** Represents a warehouse associated with the company

---

## Initial Data Model

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Company | CompanyID | Integer | Primary Key, Unique Identifier, Required |
| Company | CompanyName | String | Required |
| Company | Address | String | Required |
| Company | PhoneNumber | String | Required |
| Company | Email | String | Required, Valid Email Format |
| Company | Website | String | Optional, Valid URL Format |
| Company | BusinessHours | String | Required |

### Associations

- **Company &rarr; Warehouse :** One company can have multiple warehouses, and each warehouse refers to the company using Company ID

---

## Gherkin Acceptance Criteria

### US-1.1: Create Company

#### Scenario: Create company information (happy path)

- **Given** no company has been initialized in the system
- **And** the user is an authorized Company Admin
- **When** the Admin enters the company information
- **And** submits the information
- **Then** the system validates the information
- **And** the system saves the company information
- **And** the system displays the company information

#### Scenario: Create company with invalid information (failure / edge)

- **Given** no company has been initialized in the system
- **And** the user is an authorized Company Admin
- **When** the Admin enters invalid company information
- **And** submits the information
- **Then** the system displays an error message
- **And** the invalid information is not saved
- **And** the system requires the user to correct the invalid information before submitting again

### US-1.2: Update Company Information

#### Scenario: Update Company Information (happy path)

- **Given** some company information is outdated or needs to be changed 
- **And** the user is an authorized Company Admin
- **When** the Admin changes existing company information
- **And** submits the changes
- **Then** the system validates the information
- **And** the system saves the company information
- **And** the system displays the updated company information

#### Scenario: Update Company Information with Invalid Information (failure / edge)

- **Given** some company information is outdated or needs to be changed 
- **And** the user is an authorized Company Admin
- **When** the Admin enters invalid information for existing company information 
- **And** submits the changes
- **Then** the system displays an error message
- **And** the invalid information is not saved
- **And** the system requires the user to correct the invalid information before submitting again

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Warehouse Company Owners and authorized Company Admins can view the warehouse company's information. |
| **Write scope** | Warehouse Company Owners and authorized Company Admins can update the warehouse company's information. |
| **Create scope** | Warehouse Company Owners and authorized Company Admins can create the warehouse company's information. |
| **Access restrictions** | Only authenticated and authorized Warehouse Company Owners and Company Admins can create or update company information. Some company information may be publicly accessible. |
| **UI scope** | Warehouse Company Owners and Company Admins can view and maintain all company information defined by FR-003, such as Company ID, Company Name, Address, Phone Number, Email, Website, and Business Hours. |
| **Implementation** | Authorization must be enforced by the backend/API. Users must authenticate using their Admin ID and password before being allowed to create or update company information. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/company` | Yes | Retrieve the company's information. |
| `POST` | `/api/company` | Yes | Create the company's initial information when no company exists. |
| `PUT` | `/api/company` | Yes | Update the existing company's information. |

**Request Body:**

```json
{
  "companyName": "Eagle Warehouse Company",
  "address": "123 Main Street",
  "phoneNumber": "405-123-4567",
  "email": "EagleWarehouseCompany@gmail.com",
  "website": "https://EagleWarehouseCompany.com",
  "businessHours": "Monday-Friday 8:00 AM-5:00 PM"
}
```

**Response:**

```json
{
  "companyId": 1,
  "companyName": "Eagle Warehouse Company",
  "address": "123 Main Street",
  "phoneNumber": "405-123-4567",
  "email": "EagleWarehouseCompany@gmail.com",
  "website": "https://EagleWarehouseCompany.com",
  "businessHours": "Monday-Friday 8:00 AM-5:00 PM"
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Required information is missing or company information is invalid. |
| 401 | User is not authenticated. |
| 403 | User is authenticated but is not authorized as a Warehouse Company Owner or Company Admin. |
| 404 | Company information does not exist when attempting to retrieve or update it. |

## Screen Requirements

### [View: Company Maintenance] — Route: `/company`

- **Purpose:** Allows an authorized Warehouse Company Owner or Company Admin to view, create, and update company information.
- **Display:** Company ID, Company Name, Address, Phone Number, Email, Website, and Business Hours.
- **Primary actions:** **Create Company** when no company exists; **Save Changes** when updating existing company information.
- **Input fields:** Company Name, Address, Phone Number, Email, Website, and Business Hours.
- **Dialogs:** Confirmation dialog before saving company information, if required by the application design.
- **Empty state:** "No company information has been initialized."
- **Loading state:** Display a loading indicator while company information is being retrieved or saved.
- **Error state:** Display an error message when company information is invalid or cannot be saved.

## Definition of Done

- [ ] Warehouse Company Owner can create the initial company information.
- [ ] Authorized Company Admin can create the initial company information.
- [ ] Warehouse Company Owner can view company information.
- [ ] Authorized Company Admin can view company information.
- [ ] Warehouse Company Owner can update company information.
- [ ] Authorized Company Admin can update company information.
- [ ] Required fields are validated before saving.
- [ ] Invalid company information is not saved.
- [ ] Appropriate error messages are displayed for invalid input.
- [ ] Unauthorized users cannot create or update company information.
- [ ] API endpoints are implemented and tested.
- [ ] Company Maintenance screen is implemented.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Relevant automated tests pass.

## Out of Scope

- Managing warehouse information.
- Managing suppliers.
- Managing products or inventory.
- Managing employees or user accounts.
- Managing customer/convenience store information.
- Managing orders or deliveries.
- Managing multiple companies.
- Company deletion.
