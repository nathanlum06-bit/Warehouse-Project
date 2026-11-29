# Feature: Customer Maintenance

**Feature ID:** 6

**Branch pattern:** `feature/feature-6-maintain-customer`

**Status:** Draft

**Created:** 2026-09-26

**Input:** Maintain customer information - Add, Update, Delete - including Customer ID, Customer Number Store Name, Address, Phone Number, Email, Contact Name, Business Hours, Route 

**Depends On:** 

**Related:** feature-8-maintain-customer-orderForm
---

## User Stories

### US-6.1: Create Customer Information

**As a** Company Admin

**I want to** add a customer's information

**So that** the company knows who to receive orders from

### US-6.2: Update Customer Information

**As a** Company Admin

**I want to** update information about our customers

**So that** the customer's information remains accurate and up to date

### US-6.3: Delete Customer Information

**As a** Company Admin

**I want to** delete customers that the company no longer supplies products to

**So that** the customer's information remains accurate and up to date

---

## Functional Requirements (Rules)

- **FR-001:** System MUST maintain information for each customer
- **FR-002:** System MUST allow an authorized admin to add, update, delete information about each customer
- **FR-003:** Customer MUST include: Customer ID, Store Name, Address, Phone Number, Email, Contact Name, Business Hours, Route 
- **FR-004:** System MUST save information about the customer
- **FR-005:** System MUST display customer information
- **FR-006:** System MUST check that the information is correct and acceptable before allowing it to be saved (Validation)
- **FR-007:** System MUST only allow authorized users to maintain customer information 
- **FR-008:** System MUST display error messages if required input fields are invalid or empty 
- **FR-009:** System MUST prevent a customer from being deleted while orders are associated with it
- **FR-010:** System MUST provide confirmation before deleting a customer
---

## Key Entities

- **Customer:** Represents a business or convenience store that orders products from our warehouse company. Includes Customer ID, Customer Number, Store Name, Address, Phone Number, Email, Contact Name, Business Hours, and Route

   - **Route:** Represents the delivery route assigned to a customer. (For complexity sake, the route is stored directly as part of the Customer information rather than being maintained as a separate feature.) 

      - **Route Includes:** Route ID, Route Name/Number, Delivery Schedule, Delivery Day, Start Time, End Time, Assigned Driver, Assigned Truck, Number of Stops

- **Product:** Represents a product supplied by a supplier and sold by our company to customers

- **Order:** Represents an order placed by a customer for products from our warehouse company.
---

## Initial Data Model

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Customer | CustomerID | Integer | Primary Key, Unique Identifier, Required |
| Customer | StoreName | String | Required |
| Customer | Address | String | Required |
| Customer | PhoneNumber | String | Required |
| Customer | Email | String | Required, Valid Email Format |
| Customer | ContactName | String | Required |
| Customer | BusinessHours | String | Required |
| Customer | Route | Object | Required, Identifies the customer's delivery route |


### Associations

- **Customer &rarr; Order:** A customer can place multiple orders, and each order is associated with one customer.

---
## Gherkin Acceptance Criteria

### US-6.1: Add Customer

#### Scenario: Add new customer information (happy path)

- **Given** a customer is now ordering products from our company
- **And** the user is an authorized Company Admin
- **When** the Admin enters the new customer information
- **And** submits the new customer information
- **Then** the system validates the information
- **And** the system saves the customer information
- **And** the system displays the new customer  information

#### Scenario: Add invalid customer information (failure / edge)

- **Given** a customer is now ordering products from our company
- **And** the user is an authorized Company Admin
- **When** the Admin enters invalid customer information
- **And** submits the invalid customer information
- **Then** the system displays an error message
- **And** the invalid information is not saved
- **And** the system requires the user to correct the invalid information before submitting again


### US-6.2: Update Customer

#### Scenario: Update customer information (happy path)

- **Given** existing customer information is outdated or needs to be changed
- **And** the user is an authorized Company Admin
- **When** the Admin changes the existing customer information
- **And** submits the changes
- **Then** the system validates the information
- **And** the system saves the updated customer information
- **And** the system displays the updated customer information

#### Scenario: Update customer with invalid information (failure / edge)

- **Given** existing customer information is outdated or needs to be changed
- **And** the user is an authorized Company Admin
- **When** the Admin enters invalid customer information
- **And** submits the changes
- **Then** the system displays an error message
- **And** the invalid information is not saved
- **And** the system requires the user to correct the invalid information before submitting again

### US-6.3: Deleting Customer 

#### Scenario: Delete customer information (happy path)

- **Given** a customer no longer orders products from our company 
- **And** has no associated orders
- **And** the user is an authorized Company Admin
- **When** the Admin selects the customer to delete
- **And** confirms the deletion
- **Then** the system deletes the customer
- **And** the customer is no longer displayed in the system

#### Scenario: Cannot delete customer with orders associated (failure / edge)

- **Given** a customer has orders associated with it
- **And** the user is an authorized Company Admin
- **When** the Admin attempts to delete the customer
- **Then** the system displays an error message
- **And** the customer is not deleted

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Authorized Company Admins can view customer information for the company. |
| **Write scope** | Authorized Company Admins can update existing customer information. |
| **Create scope** | Authorized Company Admins can create new customer records for the company. |
| **Access restrictions** | Only authenticated and authorized Company Admins can create, update, or delete customer information. |
| **UI scope** | Company Admins can view and maintain all customer information defined by FR-003, including Customer ID, Store Name, Address, Phone Number, Email, Contact Name, Business Hours, and Route. |
| **Implementation** | Authorization must be enforced by the backend/API before allowing customer information to be created, updated, or deleted. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/customers` | Yes | Retrieve customer information for the company. |
| `GET` | `/api/customers/:id` | Yes | Retrieve information for a specific customer. |
| `POST` | `/api/customers` | Yes | Create a new customer. |
| `PUT` | `/api/customers/:id` | Yes | Update an existing customer. |
| `DELETE` | `/api/customers/:id` | Yes | Delete a customer when no orders are associated with it. |

**Request Body:**

```json
{
  "storeName": "H Mart ",
  "address": "123 Main Street",
  "phoneNumber": "405-555-1234",
  "email": "contact@Hmart.com",
  "contactName": "Billy Bob",
  "businessHours": "Monday-Sunday 8:00 AM-10:00 PM",
  "route": {
    "routeId": 1,
    "routeName": "Route A",
    "deliverySchedule": "Weekly",
    "deliveryDay": "Monday",
    "startTime": "08:00 AM",
    "endTime": "04:00 PM",
    "assignedDriver": "Driver Name",
    "assignedTruck": "Truck 1",
    "numberOfStops": 8
  }
}

**Response:**

```json
{
  "customerId": 1,
  "storeName": "H Mart ",
  "address": "123 Main Street",
  "phoneNumber": "405-555-1234",
  "email": "contact@Hmart.com",
  "contactName": "Billy Bob",
  "businessHours": "Monday-Sunday 8:00 AM-10:00 PM",
  "route": {
    "routeId": 1,
    "routeName": "Route A",
    "deliverySchedule": "Weekly",
    "deliveryDay": "Monday",
    "startTime": "08:00 AM",
    "endTime": "04:00 PM",
    "assignedDriver": "Driver Name",
    "assignedTruck": "Truck 1",
    "numberOfStops": 8
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Required information is missing or customer information is invalid. |
| 401 | User is not authenticated. |
| 403 | User is authenticated but is not authorized as a Company Admin. |
| 404 | Customer does not exist. |
| 409 | Customer cannot be deleted because one or more orders are associated with it. |

## Screen Requirements

### [View: Customer Maintenance] — Route: `/customers`

- **Purpose:** Allows an authorized Company Admin to view, create, update, and delete customer information.
- **Display:** Customer ID, Store Name, Address, Phone Number, Email, Contact Name, Business Hours, and Route information.
- **Primary actions:** **Add Customer**, **Edit Customer**, and **Delete Customer**.
- **Input fields:** Store Name, Address, Phone Number, Email, Contact Name, Business Hours, and Route information.
- **Dialogs:** Confirmation dialog before deleting a customer.
- **Empty state:** "No customers have been added."
- **Loading state:** Display a loading indicator while customer information is being retrieved, saved, or deleted.
- **Error state:** Display an error message when customer information is invalid, cannot be saved, or cannot be deleted because orders are associated with the customer.

## Definition of Done

- [ ] Authorized Company Admin can create a new customer.
- [ ] Authorized Company Admin can view customer information.
- [ ] Authorized Company Admin can update existing customer information.
- [ ] Authorized Company Admin can delete a customer when no orders are associated with it.
- [ ] Customer deletion is prevented when orders are associated with the customer.
- [ ] Delete confirmation is required before deleting a customer.
- [ ] Required customer fields are validated before saving.
- [ ] Email must use a valid email format.
- [ ] Invalid customer information is not saved.
- [ ] Appropriate error messages are displayed for invalid or empty required fields.
- [ ] Unauthorized users cannot create, update, or delete customer information.
- [ ] API endpoints are implemented and tested.
- [ ] Customer Maintenance screen is implemented.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Relevant automated tests pass.

## Out of Scope

- Managing customer orders.
- Managing products.
- Managing suppliers.
- Managing inventory records or inventory quantities.
- Managing warehouse information.
- Managing employees or user accounts.
- Managing delivery routes as a separate feature.
- Automatically assigning customers to routes.
- Automatically assigning drivers or trucks to routes.
- Managing customer payment information.
- Managing customer contracts.