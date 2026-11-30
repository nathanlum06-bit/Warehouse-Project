# Feature: Customer Order Form Maintenance

**Feature ID:** 8

**Branch pattern:** `feature/feature-8-maintain-customer-orderForm`

**Status:** Draft

**Created:** 2026-09-23

**Input:** Maintain customer order information - Add, Update, Delete - including Ordered By (Customer ID), Ordered From (Company ID), Customer Number, Order Date, P.O Number, SKU, Description, Cases, Price, Product Total, Order Total, Authorized By, Warehouse ID

**Depends On:** feature-1-maintain-company, feature-2-maintain-warehouse, feature-4-maintain-product, feature-6-maintain-customer

**Related:** feature-7-maintain-supplier-orderForm

---

## User Stories

### US-8.1: Add Customer Order

**As a** Company Admin

**I want to** add an order form for a customer

**So that** the company can take orders from customers

### US-8.2: Update Customer Order

**As a** Company Admin

**I want to** update information about a customer's order

**So that** the order's information remains accurate and up to date

### US-8.3: Delete Customer Order

**As a** Company Admin

**I want to** delete an order that the customer no longer needs

**So that** the order's information remains accurate and up to date

---

## Functional Requirements (Rules)

- **FR-001:** System MUST maintain information for each order for a customer
- **FR-002:** System MUST allow an authorized admin to add, update, delete information about each order
- **FR-003:** Customer Order MUST include Order ID, Company ID, Customer ID, Customer Number, Order Date, P.O. Number, Authorized By, Order Total, Warehouse ID
- **FR-004:** Each Customer Order Line MUST include Order ID, SKU, Description, Cases, Price, and Product Total.
- **FR-005:** System MUST save information about the order
- **FR-006:** System MUST display order information
- **FR-007:** System MUST check that the information is correct and acceptable before allowing it to be saved (Validation)
- **FR-008:** System MUST only allow authorized users to maintain order information 
- **FR-009:** System MUST display error messages if required input fields are invalid or empty 
- **FR-010:** System MUST prevent a customer order from being deleted after it has been accepted by the company
- **FR-011:** System MUST provide confirmation before deleting an order
---

## Key Entities

- **Customer Order:** Represents the entire order placed by a customer with our warehouse company. Contains information that applies to the overall order, such as Order ID, customer, order date, P.O. number, authorized person, warehouse fulfilling the order, and order status.

- **Customer Order Line:** one product within a customer order. Contains the product's SKU, description, cases, price, and product total. An order can contain multiple customer order lines

- **Customer:** Represents a company or business that buys products from our warehouse company.

- **Product:** Represents a specific product that the company sells. Includes Product ID, Product Name, SKU, Product UPC, Case UPC, Price, Supplier ID, and Description
  - **SKU:** A company-assigned identifier used to track and manage a specific product internally

- **Bill of Lading:** A document that records the shipment of products being transported from a supplier to the warehouse or from the warehouse to a customer. It includes shipment details and identifies the products and quantities being transported
---

## Initial Data Model

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| CustomerOrder | OrderID | Integer | Primary Key, Unique Identifier, Required |
| CustomerOrder | CompanyID | Integer | Foreign Key, Required, Identifies the company receiving the order |
| CustomerOrder | CustomerID | Integer | Foreign Key, Required, Identifies the customer placing the order |
| CustomerOrder | OrderDate | Date | Required |
| CustomerOrder | PONumber | String | Required, Unique Identifier |
| CustomerOrder | AuthorizedBy | String | Required, Identifies the person who authorized the order |
| CustomerOrder | OrderTotal | Decimal | Required, Calculated from the total of all ProductTotal values |
| CustomerOrder | WarehouseID | Integer | Foreign Key, Required, Identifies the warehouse fulfilling the order |
| CustomerOrder | BOL | String | Required, References Bill of Lading |
| CustomerOrderLine | OrderID | Integer | Foreign Key, Required |
| CustomerOrderLine | SKU | String | Foreign Key, Required, References Product SKU |
| CustomerOrderLine | Description | String | Required, Describes the product |
| CustomerOrderLine | Cases | Integer | Required, Must be greater than 0 |
| CustomerOrderLine | Price | Decimal | Required, Must be greater than or equal to 0, Price for the order line |
| CustomerOrderLine | ProductTotal | Decimal | Required, Calculated from Cases × Price |



### Associations

- **Customer &rarr; Customer Order:** A customer can have multiple customer orders, and each customer order is associated with one customer through customer ID

- **Customer Order &rarr; Customer Order Line:** A customer order can contain multiple customer order lines, and each customer order line is associated with one customer order through Order ID

- **Customer Order Line &rarr; Product:** A customer order line is associated with one product through SKU, and a product can appear on multiple customer order lines

- **Warehouse &rarr; Customer Order:** A warehouse can fulfill multiple customer orders, and each customer order is associated with one fulfilling warehouse through Warehouse ID

---
## Gherkin Acceptance Criteria

### US-8.1: Add Customer Order

#### Scenario: Add Customer Order Form (happy path)

- **Given** a customer wants to order products from our warehouse company
- **And** the user is an authorized Company Admin
- **When** the Admin adds the new order information
- **And** submits the new order information
- **Then** the system validates the information
- **And** the system saves the order information
- **And** the system displays the new order information

#### Scenario: Add Customer Order Form with Invalid Information (failure / edge)

- **Given** a customer wants to order products from our warehouse company
- **And** the user is an authorized Company Admin
- **When** the Admin enters invalid order information
- **And** submits the invalid order information
- **Then** the system displays an error message
- **And** the invalid information is not saved
- **And** the system requires the user to correct the invalid information before submitting again


### US-8.2: Update Order

#### Scenario: Update Order Form (happy path)

- **Given** existing order information is outdated or needs to be changed
- **And** the user is an authorized Company Admin
- **When** the Admin changes the existing order information
- **And** submits the changes
- **Then** the system validates the information
- **And** the system saves the updated order information
- **And** the system displays the updated order information

#### Scenario: Update Order with invalid information (failure / edge)

- **Given** existing order information is outdated or needs to be changed
- **And** the user is an authorized Company Admin
- **When** the Admin enters invalid order information
- **And** submits the changes
- **Then** the system displays an error message
- **And** the invalid information is not saved
- **And** the system requires the user to correct the invalid information before submitting again

### US-8.3: Deleting Order 

#### Scenario: Delete Order Form (happy path)

- **Given** a customer order has not been accepted by the company 
- **And** the user is an authorized Company Admin
- **When** the Admin selects the order to delete
- **And** confirms the deletion
- **Then** the system deletes the order
- **And** the order is no longer displayed in the system

#### Scenario: Cannot delete Order Form If Accepted (failure / edge)

- **Given** a customer order has been accepted already by the company 
- **And** the user is an authorized Company Admin
- **When** the Admin attempts to delete the order
- **Then** the system displays an error message
- **And** the order is not deleted

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Authorized Company Admins can view customer orders created by the company. |
| **Write scope** | Authorized Company Admins can update existing customer orders. |
| **Create scope** | Authorized Company Admins can create new customer orders for the company. |
| **Access restrictions** | Only authenticated and authorized Company Admins can create, update, or delete customer orders. Customer orders must reference a valid Company ID, Customer ID, and Warehouse ID. Each customer order line must reference a valid product SKU. |
| **UI scope** | Company Admins can view and maintain all customer order information defined by FR-003 and FR-004, including order details, customer information, warehouse information, bill of lading, order total, and associated customer order lines. |
| **Implementation** | Authorization must be enforced by the backend/API before allowing customer order information to be created, updated, or deleted. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/customer-orders` | Yes | Retrieve customer orders created by the company. |
| `GET` | `/api/customer-orders/:id` | Yes | Retrieve a specific customer order and its associated order lines. |
| `POST` | `/api/customer-orders` | Yes | Create a new customer order with its associated order lines. |
| `PUT` | `/api/customer-orders/:id` | Yes | Update an existing customer order and its associated order lines. |
| `DELETE` | `/api/customer-orders/:id` | Yes | Delete a customer order that has not been accepted by the company. |

**Request Body:**

```json
{
  "companyId": 1,
  "customerId": 1,
  "orderDate": "2026-11-22",
  "poNumber": "PO-1001",
  "authorizedBy": "Company Admin",
  "warehouseId": 1,
  "billOfLading": "BOL-1001",
  "status": "Pending",
  "orderLines": [
    {
      "sku": "SKU-234",
      "description": "Kettle Cooked Potato Chips",
      "cases": 10,
      "price": 25.00,
      "productTotal": 250.00
    }
  ]
}
```

**Response:**

```json
{
  "orderId": 1,
  "companyId": 1,
  "customerId": 1,
  "orderDate": "2026-11-22",
  "poNumber": "PO-1001",
  "authorizedBy": "Company Admin",
  "orderTotal": 250.00,
  "warehouseId": 1,
  "billOfLading": "BOL-1001",
  "status": "Pending",
  "orderLines": [
    {
      "orderId": 1,
      "sku": "SKU-234",
      "description": "Kettle Cooked Potato Chips",
      "cases": 10,
      "price": 25.00,
      "productTotal": 250.00
    }
  ]
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| `400` | Required information is missing or customer order information is invalid. |
| `401` | User is not authenticated. |
| `403` | User is authenticated but is not authorized as a Company Admin. |
| `404` | Customer order, customer, product, or warehouse does not exist. |
| `409` | Customer order cannot be deleted because it has already been accepted by the company. |

## Screen Requirements

### [View: Customer Order Form Maintenance] — Route: `/customer-orders`

- **Purpose:** Allows an authorized Company Admin to view, create, update, and delete customer orders.
- **Display:** Order ID, Company ID, Customer ID, Customer Number, Order Date, P.O. Number, Authorized By, Order Total, Warehouse ID, Bill of Lading, Status, and associated customer order lines.
- **Customer order line display:** SKU, Description, Cases, Price, and Product Total.
- **Primary actions:** **Add Customer Order**, **Edit Customer Order**, and **Delete Customer Order**.
- **Input fields:** Customer ID, Order Date, P.O. Number, Authorized By, Warehouse ID, Bill of Lading, and customer order line information, including SKU, Description, Cases, and Price.
- **Dialogs:** Confirmation dialog before deleting a customer order.
- **Empty state:** "No customer orders have been created."
- **Loading state:** Display a loading indicator while customer order information is being retrieved, saved, or deleted.
- **Error state:** Display an error message when customer order information is invalid, cannot be saved, or cannot be deleted because the order has already been accepted by the company.

## Definition of Done

- [ ] Authorized Company Admin can create a new customer order.
- [ ] Authorized Company Admin can view customer order information.
- [ ] Authorized Company Admin can update existing customer orders.
- [ ] Authorized Company Admin can delete a customer order that has not been accepted by the company.
- [ ] Customer order deletion is prevented after the order has been accepted by the company.
- [ ] Delete confirmation is required before deleting a customer order.
- [ ] A customer order can contain multiple customer order lines.
- [ ] Each customer order must reference a valid customer and warehouse.
- [ ] Each customer order line must reference a valid product SKU.
- [ ] Required customer order fields are validated before saving.
- [ ] Cases must be greater than 0.
- [ ] Price cannot be negative.
- [ ] Product Total is calculated using Cases multiplied by Price.
- [ ] Order Total is calculated using the sum of all Product Total values.
- [ ] P.O. Number must be unique.
- [ ] Invalid customer order information is not saved.
- [ ] Appropriate error messages are displayed for invalid or empty required fields.
- [ ] Unauthorized users cannot create, update, or delete customer orders.
- [ ] API endpoints are implemented and tested.
- [ ] Customer Order Form Maintenance screen is implemented.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Relevant automated tests pass.

## Out of Scope

- Managing customer information.
- Managing product information.
- Managing supplier information.
- Managing supplier orders.
- Managing warehouse information.
- Managing inventory records or inventory quantities.
- Automatically accepting or rejecting customer orders.
- Automatically generating delivery routes.
- Managing delivery trucks or drivers.
- Processing customer payments.
- Managing customer invoices.
- Automatically updating inventory quantities when orders are created.
- Managing employee or user accounts.