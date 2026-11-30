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
**I want to** know when an error occurs during a customer delivery  
**So that** I can investigate and troubleshoot the issue.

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
- **FR-006:** System MUST record customer delivery errors when they occur.
- **FR-007:** System MUST associate each delivery error with its corresponding shipment and delivery, when available.
- **FR-008:** System MUST display relevant shipment and delivery information associated with each reported error.
- **FR-009:** System MUST allow Company Admins to view recorded customer delivery errors.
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

### DeliveryException

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| DeliveryException | DeliveryExceptionID | Integer | Primary Key, Unique Identifier, Required |
| DeliveryException | ShipmentID | Integer | Foreign Key, Required, References Shipment |
| DeliveryException | DeliveryID | Integer | Foreign Key, Nullable, References Delivery |
| DeliveryException | ErrorDescription | String | Required, Describes the delivery error |
| DeliveryException | ErrorDate | DateTime | Required, Records when the error occurred |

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

#### Scenario: Record Delivery Error (happy path)

- **Given** that an error occurs during a customer delivery
- **When** the delivery workflow records the error
- **Then** the system records the delivery error
- **And** the system records when the error occurred
- **And** the system associates the error with the corresponding shipment and delivery when available

#### Scenario: No Delivery Exceptions (failure / edge case)

- **Given** that no customer delivery errors have been recorded
- **When** a Company Admin views the delivery exception report
- **Then** the system indicates that there are no recorded delivery errors
- **And** the delivery records must be double-checked by a human on a case by case basis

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
| **Read scope** | Company Admins can view exception reports and monthly product quantity reports for their company. |
| **Write scope** | None |
| **Create scope** | None |
| **Access restrictions** | Only authenticated Company Admins can access these reports. Reports must be restricted to the authorized company. |
| **UI scope** | Company Admins can view out-of-stock products, supplier exceptions, delivery errors, supply exceptions, and monthly product quantities. |
| **Implementation** | Enforce authorization and company-level access on the backend. Generate reports using the existing inventory, product, supplier, supplier order, shipment, delivery, and customer order data. Retrieve recorded delivery errors for the delivery exception report. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| GET | `/api/reports/inventory-exceptions` | Yes | Retrieve products with zero current inventory. |
| GET | `/api/reports/supplier-exceptions` | Yes | Retrieve products whose supplier information indicates that the supplier no longer provides them. |
| GET | `/api/reports/delivery-exceptions` | Yes | Retrieve recorded customer delivery errors. |
| GET | `/api/reports/supply-exceptions` | Yes | Retrieve supplier orders where received quantities do not match ordered quantities. |
| GET | `/api/reports/product-quantity?month=2026-11` | Yes | Retrieve product quantities shipped during the selected month. |

**Response — Inventory Exceptions:**

```json
{
  "exceptions": [
    {
      "productId": 21,
      "productName": "Twinkies",
      "sku": "TWK-001",
      "currentQuantity": 0
    }
  ]
}
```

**Response — Supplier Exceptions:**

```json
{
  "exceptions": [
    {
      "productId": 21,
      "productName": "Twinkies",
      "sku": "TWK-001",
      "supplierId": 7,
      "supplierName": "Example Supplier"
    }
  ]
}
```

**Response — Delivery Exceptions:**

```json
{
  "exceptions": [
    {
      "deliveryExceptionId": 1,
      "shipmentId": 15,
      "deliveryId": 22,
      "errorDescription": "Delivery confirmation could not be recorded.",
      "errorDate": "2026-11-20T14:30:00"
    }
  ]
}
```

**Response — Supply Exceptions:**

```json
{
  "exceptions": [
    {
      "orderId": 34,
      "supplierId": 7,
      "supplierName": "Example Supplier",
      "lines": [
        {
          "sku": "TWK-001",
          "quantityOrdered": 10,
          "quantityReceived": 8
        }
      ]
    }
  ]
}
```

**Response — Product Quantity:**

```json
{
  "month": "2026-11",
  "products": [
    {
      "productName": "Twinkies",
      "sku": "TWK-001",
      "quantityShipped": 125
    }
  ]
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Invalid report parameters, such as an invalid month. |
| 401 | User is unauthenticated. |
| 403 | User is not authorized to access the reports. |
| 500 | Report cannot be generated. |

## Screen Requirements

### [View: Exception Reports] — Route: `/reports/exceptions`

- **Purpose:** Allow Company Admins to view inventory, supplier, delivery, and supply exceptions.
- **Display:** 
  - Out-of-stock products: product name, SKU, and current quantity.
  - Supplier exceptions: supplier and associated product information.
  - Delivery exceptions: error description, error date, shipment information, and delivery information when available.
  - Supply exceptions: supplier order information, products, quantities ordered, and quantities received.
- **Primary actions:** View and refresh exception reports.
- **Input fields:** None.
- **Dialogs:** None.
- **Empty state:** Display a message indicating that no exceptions were found for the selected report. Remind the Company Admin that the results should be double-checked by a human on a case-by-case basis.
- **Loading state:** Display a loading indicator while reports are generated.
- **Error state:** Display an error message when an exception report cannot be generated.

### [View: Product Quantity Report] — Route: `/reports/product-quantity`

- **Purpose:** Allow Company Admins to view product quantities shipped during a selected month.
- **Display:** Product name, SKU, and quantity shipped during the selected month.
- **Primary actions:** Select a month and view the report.
- **Input fields:** Month.
- **Dialogs:** None.
- **Empty state:** "No products were shipped during the selected month." Remind the Company Admin that the results should be double-checked by a human on a case-by-case basis.
- **Loading state:** Display a loading indicator while the report is generated.
- **Error state:** Display an error message when the report cannot be generated.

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

- Modifying inventory quantities or inventory records.
- Creating or modifying supplier records.
- Creating or modifying supplier orders.
- Creating or modifying customer orders.
- Creating or modifying shipments and deliveries.
- Resolving reported exceptions.
- Automatically reordering out-of-stock products.
- Finding replacement suppliers.
- Correcting supplier delivery discrepancies.
- Modifying product quantities based on monthly reports.
- Recording delivery errors within Feature 22; this is handled by Feature 18.
- Reports for users other than Company Admins.