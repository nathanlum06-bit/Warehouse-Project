# Feature: Customer Receiving an Order

**Feature ID:** 14
**Branch pattern:** `feature-14-operate-customer-receive-order`  
**Status:** Draft  
**Created:** 2026-11-03  
**Input:** Customer receiving an order from our warehouse company.
**Related:** feature-6-maintain-customer, feature-8-maintain-customer-order-form

---

## User Stories

### US-14.1: Receive Customer Order

**As a** Warehouse Employee
**I want to** recieve a customer's submitted order
**So that** I can review the requested products and quantities before fulfillment.

### US-14.2: Fulfill Customer Order

**As a** Warehouse Employee
**I want to** pick and prepare the products and quantities requested in a customer's order
**So that** the order is ready for shipment and delivery. 

### US-14.3: Update Inventory

**As a** Warehouse Employee
**I want to** update inventory quantities after picking a customer order
**So that** the warehouse inventory reflects the products physically removed from storage.

---

## Functional Requirements

## Functional Requirements

- **FR-001:** System MUST allow warehouse employees to view customer orders assigned to their warehouse.
- **FR-002:** System MUST display the customer order details, including customer information, order date, purchase order number, and ordered products.
- **FR-003:** System MUST display the requested product SKUs and case quantities for each customer order.
- **FR-004:** System MUST allow warehouse employees to record the number of product cases picked for each order line.
- **FR-005:** System MUST verify that the quantity of cases picked does not exceed the quantity ordered.
- **FR-006:** System MUST verify that sufficient inventory is available before allowing warehouse employees to pick product cases.
- **FR-007:** System MUST update inventory quantities after product cases have been picked.
- **FR-008:** System MUST prevent an order from being marked as fulfilled until all required product cases have been picked.
- **FR-009:** System MUST update the customer order status after fulfillment is completed.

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

### (Some) Data From Feature 6 — Customer

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Customer | CustomerID | Integer | Primary Key, Unique Identifier, Required |
| Customer | StoreName | String | Required |

### Data From Feature 8 — Customer Order Form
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

---

## Gherkin AC

### US-14.1: Receive Customer Order

#### Scenario: Successfully access a customer order (happy path)

- **Given** a customer has submitted an order
- **When** a warehouse employee searches for the customer order
- **Then** the system displays the customer order
- **And** the system displays the requested products and case quantities
- **And** the employee can review the order before fulfillment

#### Scenario: Customer order cannot be found (failure / edge case)

- **Given** a warehouse employee wants to review a customer order
- **When** the employee searches for an order that does not exist
- **Then** the system notifies the employee that the order could not be found
- **And** the system allows the employee to search again

### US-14.2: Fulfill Customer Order

#### Scenario: Successfully pick products for a customer order (happy path)

- **Given** a customer order has been submitted and is ready for fulfillment
- **And** thers enough inventory available for the requested products
- **When** a warehouse employee picks the requested product cases
- **Then** the system records the quantities picked for each order line
- **And** the system identifies the order as ready for shipment and delivery

#### Scenario: Not enough inventory to fulfill an order (failure / edge case)

- **Given** a customer order is ready for fulfillment
- **And** there is not enough inventory available for a requested product
- **When** a warehouse employee attempts to pick the requested quantity
- **Then** the system prevents the employee from picking more cases than are available
- **And** the system notifies the employee of the insufficient inventory

### US-14.3: Update Inventory

#### Scenario: Successfully update inventory after picking products (happy path)

- **Given** product cases have been picked for a customer order
- **When** the system updates the inventory records
- **Then** the system subtracts the picked quantities from the available inventory
- **And** the system reflects the updated inventory quantities

#### Scenario: Inventory cannot be updated (failure / edge case)

- **Given** product cases have been picked for a customer order
- **When** the system fails to update the inventory records
- **Then** the system notifies the warehouse employee that the inventory update failed
- **And** the system prevents the order from being marked as fulfilled 
- **And** the system preserves the original inventory quantities

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | [Who can view this feature's data?] |
| **Write scope** | [Who can modify existing data?] |
| **Create scope** | [Who can create records?] |
| **Access restrictions** | [What prevents unauthorized access?] |
| **UI scope** | [What data should each authorized role see?] |
| **Implementation** | [Where are access rules enforced?] |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| GET | `/api/...` | Yes | [Purpose] |
| POST | `/api/...` | Yes | [Purpose] |
| PUT | `/api/.../:id` | Yes | [Purpose] |

**Request Body:**

```json
{
  "field": "example"
}
```

**Response:**

```json
{
  "id": 1,
  "field": "example"
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Invalid request |
| 401 | Unauthenticated |
| 404 | Record not found |

## Screen Requirements

### [View: Screen Name] — Route: `/route`

- **Purpose:** [What the screen does]
- **Display:** [Information displayed]
- **Primary actions:** [Buttons/actions]
- **Input fields:** [Fields users interact with]
- **Dialogs:** [Confirmation or input dialogs]
- **Empty state:** "[Exact message]"
- **Loading state:** [Loading behavior]
- **Error state:** [Error behavior]

## Definition of Done

- [ ] Functional requirements are implemented.
- [ ] Success criteria are satisfied.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Data ownership and authorization are enforced.
- [ ] API endpoints are implemented and tested.
- [ ] Screen requirements are implemented.
- [ ] Validation and error handling are implemented.
- [ ] Relevant automated tests pass.

## Out of Scope

- [Functionality excluded from this feature]
- [Functionality handled by another feature]
- [Future enhancements not included]
