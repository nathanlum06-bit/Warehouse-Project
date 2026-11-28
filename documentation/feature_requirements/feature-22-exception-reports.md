# Feature: Report Exceptions

**Feature ID:** 22
**Branch pattern:** `feature-22-exception-reports`  
**Status:** Draft  
**Created:** 2026-11-03  
**Input:** Report the various exceptions that the owner or company admin would want to know.
**Related:** feature-3-maintain-inventory, feature-5-maintain-supplier, feature-7-maintain-supplier-orderForm, feature-9-operate-supplier-createOrder, feature-10-operate-supplier-receive-order, feature-17-operate-customer-ship-order, feature-18-operate-customer-deliver-order

---

## User Stories

### US-22.1: Out of Stock Exception

**As a** Company Admin  
**I want to** know which products are out of stock  
**So that** I can know which products need to be ordered.

### US-22.2: Supplier Exception

**As a** Company Admin  
**I want to** know which suppliers no longer provide the products we sell  
**So that** I can find new suppliers that provide those products.

### US-22.3: Delivery Exception

**As a** Company Admin  
**I want to** know which customer deliveries do not match what was shipped  
**So that** I can troubleshoot the discrepancy.

### US-22.4: Supply Exception

**As a** Company Admin  
**I want to** know which supplier deliveries do not match what was ordered  
**So that** I can troubleshoot the discrepancy.

### US-22.5: Product Quantity Report

**As a** Company Admin  
**I want to** know how many products we have shipped each month  
**So that** I can identify product demand and act accordingly.

---

## Functional Requirements

- **FR-001:** System MUST allow Company Admins to view reports of inventory exceptions.
- **FR-002:** System MUST identify products that are currently out of stock based on the current inventory quantity.
- **FR-003:** System MUST display the product name, SKU, and current inventory quantity for products identified as out of stock.
- **FR-004:** System MUST identify the supplier associated with a product when reporting a supplier exception.
- **FR-005:** System MUST allow Company Admins to view supplier exceptions for products whose supplier information indicates that the supplier is no longer providing the product.
- **FR-006:** System MUST identify customer delivery exceptions by comparing the products and quantities shipped with the products and quantities delivered.
- **FR-007:** System MUST identify discrepancies between the products and quantities shipped and the products and quantities delivered.
- **FR-008:** System MUST display the shipment and delivery information associated with a customer delivery exception.
- **FR-009:** System MUST compare the quantity of products ordered from a supplier with the quantity of products received.
- **FR-010:** System MUST identify supplier deliveries where the quantity received does not match the quantity ordered.
- **FR-011:** System MUST display the supplier order information associated with a supply exception.
- **FR-012:** System MUST allow Company Admins to view the quantities of products shipped during a specified month.
- **FR-013:** System MUST identify the products and quantities shipped during the selected month.
- **FR-014:** System MUST allow Company Admins to view the relevant information for each reported exception.
- **FR-015:** System MUST notify the Company Admin when an exception report cannot be generated.

---

## Key Entities

- **Inventory:** Represents the current inventory of a product at a warehouse, including its current quantity, minimum inventory level, maximum inventory level, and quantity on order.
- **Product:** Represents a product sold by the warehouse, including its SKU and associated supplier.
- **SupplierOrder:** Represents an order placed with a supplier, including its status and supplier information.
- **SupplierOrderLine:** Represents an individual product within a supplier order, including the quantity ordered and quantity received.
- **Shipment:** Represents a customer order that has been shipped from the warehouse, including its shipment status and shipment date.
- **Delivery:** Represents the delivery of a customer shipment, including its delivery status and delivery date.

---

## Initial Data Model

### (Some) Data From Feature 3 — Inventory
| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Inventory | InventoryID | Integer | Primary Key, Unique Identifier, Required |
| Inventory | WarehouseID | Integer | Foreign Key, Required, Identifies the warehouse storing the inventory |
| Inventory | ProductID | Integer | Foreign Key, Required, Identifies the product being stored |
| Inventory | CaseQuantity | Integer | Required, Number of individual units contained in one case, Must be 0 or greater |
| Inventory | Quantity | Integer | Required, Current inventory quantity, Must be 0 or greater|
| Inventory | MinimumInventory | Integer | Required, Minimum desired inventory level, Must be 0 or greater |
| Inventory | MaximumInventory | Integer | Required, Maximum desired inventory level, Must be 0 or greater |
| Inventory | OnOrder | Integer | Required, Quantity ordered from a supplier but not yet received, Must be 0 or greater |
| Inventory | OrderCase | Integer | Required, Number of cases normally ordered when restocking, Must be 0 or greater |

### (Some) Data From Feature 4 — Product
| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Product | ProductID | Integer | Primary Key, Unique Identifier, Required |
| Product | ProductName | String | Required |
| Product | SKU | String | Required, Unique Identifier |
| Product | SupplierID | Integer | Foreign Key, Required |

### (Some) Data From Feature 7 — Supplier Order Form
| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| SupplierOrder | OrderID | Integer | Primary Key, Unique Identifier, Required |
| SupplierOrder | CompanyID | Integer | Foreign Key, Required, Identifies the company placing the order |
| SupplierOrder | SupplierID | Integer | Foreign Key, Required, Identifies the supplier receiving the order |
| SupplierOrder | GivenCompanyNumber | Integer | Foreign Key, Required, Identifies the company's customer/account number with the supplier |
| SupplierOrder | Status | String | Required, Indicates the current status of the supplier order |
| SupplierOrderLine | OrderID | Integer | Foreign Key, Required |
| SupplierOrderLine | SKU | String | Foreign Key, Required, References Product SKU |
| SupplierOrderLine | QuantityOrdered | Integer | Required, Quantity of product ordered |
| SupplierOrderLine | QuantityReceived | Integer | Required, Quantity of product actually received |

### (Some) Data From Feature 17 — Customer Ship Order
| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Shipment | ShipmentID | Integer | Primary Key, Unique Identifier, Required |
| Shipment | OrderID | Integer | Foreign Key, Required, References CustomerOrder |
| Shipment | ShipmentStatus | String | Required, Indicates the shipment status (Pending, Shipped, Confirmed) |
| Shipment | ShipmentDate | DateTime | Nullable until the order is shipped; records when shipment occurs |

### (Some) Data From Feature 18 - Customer Deliver Order
| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Delivery | DeliveryID | Integer | Primary Key, Unique Identifier, Required |
| Delivery | ShipmentID | Integer | Foreign Key, Required, References Shipment |
| Delivery | DeliveryStatus | String | Required, Indicates the delivery status (Pending, Delivered, Confirmed) |
| Delivery | DeliveryDate | DateTime | Nullable until the order is delivered; records when delivery occurs |

---

## Gherkin AC

### US-22.1: Out of Stock Exception

#### Scenario: Identify Out of Stock Products (happy path)

- **Given** that a product has a current inventory quantity of zero
- **When** a Company Admin views the inventory exception report
- **Then** the system identifies the product as out of stock
- **And** the system displays the product name, SKU, and current inventory quantity

#### Scenario: No Out of Stock Products (failure / edge case)

- **Given** that all products have a current inventory quantity greater than zero
- **When** a Company Admin views the inventory exception report
- **Then** the system indicates that there are no out of stock products
- **And** the quantities must be double-checked by a human on case by case basis

### US-22.2: Supplier Exception

#### Scenario: Identify Supplier Exception (happy path)

- **Given** that a supplier no longer provides a product sold by the company
- **When** a Company Admin views the supplier exception report
- **Then** the system identifies the supplier exception
- **And** the system displays the supplier and associated product information

#### Scenario: No Supplier Exceptions (failure / edge case)

- **Given** that all suppliers currently provide the products associated with them
- **When** a Company Admin views the supplier exception report
- **Then** the system indicates that there are no supplier exceptions
- **And** the supplier's status must be double-checked by a human on case by case basis

### US-22.3: Delivery Exception

#### Scenario: Identify Delivery Exception (happy path)

- **Given** that a customer delivery does not match what was shipped
- **When** a Company Admin views the delivery exception report
- **Then** the system identifies the delivery exception
- **And** the system displays the shipment and delivery information associated with the exception

#### Scenario: No Delivery Exceptions (failure / edge case)

- **Given** that all customer deliveries match what was shipped
- **When** a Company Admin views the delivery exception report
- **Then** the system indicates that there are no delivery exceptions
- **And** the delivery quality must be double-checked by a human on case by case basis

### US-22.4: Supply Exception

#### Scenario: Identify Supply Exception (happy path)

- **Given** that a supplier delivery does not match the quantity ordered
- **When** a Company Admin views the supply exception report
- **Then** the system identifies the supply exception
- **And** the system displays the supplier order information associated with the exception

#### Scenario: No Supply Exceptions (failure / edge case)

- **Given** that all supplier deliveries match the quantities ordered
- **When** a Company Admin views the supply exception report
- **Then** the system indicates that there are no supply exceptions
- **And** the supplier's delivery quality must be double-checked by a human on case by case basis

### US-22.5: Product Quantity Report

#### Scenario: View Monthly Product Quantity (happy path)

- **Given** that products were shipped during the selected month
- **When** a Company Admin views the product quantity report
- **Then** the system displays the products shipped during the selected month
- **And** the system displays the quantity shipped for each product

#### Scenario: No Products Shipped During Selected Month (failure / edge case)

- **Given** that no products were shipped during the selected month
- **When** a Company Admin views the product quantity report
- **Then** the system indicates that no products were shipped during the selected month
- **And** the products shipped must be double-checked by a human on case by case basis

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
