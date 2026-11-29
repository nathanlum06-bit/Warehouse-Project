# Feature: Recieve Supplier Order

**Feature ID:** 10  
**Branch pattern:** `feature-10-operate-supplier-receive-order`  
**Status:** Draft  
**Created:** 2026-11-03 
**Input:** Receive an order from the supplier 
**Related:** feature-7-maintain-supplier-order-form

---

## User Stories

### US-10.1: Receive Supplier Order

**As a** Warehouse Employee 
**I want to** compare the received products and quantities against the supplier order
**So that** I can identify missing, incorrect, or damaged products.

### US-10.2: Verify Received Products

**As a** Warehouse Employee 
**I want to** compare the received products and quantities against the supplier order 
**So that** I can identify missing, incorrect, or damaged products.

### US-10.3: Update Inventory

**As a** Warehouse Employee 
**I want to** update inventory quantities after receiving a supplier order  
**So that** the warehouse inventory reflects the products physically received.


---

## Functional Requirements

**FR-001:** System MUST allow authorized warehouse employees to search for and retrieve an existing supplier order using its OrderID or PONumber.
**FR-002:** System MUST display supplier order information, including the supplier, company, warehouse, order date, purchase order number, Bill of Lading, and order total.
**FR-003:** System MUST display all product lines associated with the selected supplier order, including SKU, description, expected cases, price, and product total.
**FR-004:** System MUST allow authorized warehouse employees to enter the number of cases received for each supplier order line.
**FR-005:** System MUST allow authorized warehouse employees to record the number of damaged cases received for each supplier order line.
**FR-006:** System MUST validate that received quantities and damaged quantities are not negative and that damaged quantities do not exceed total received quantities.
**FR-007:** System MUST prevent the number of cases received from exceeding the number of cases originally ordered unless an authorized exception is permitted.
**FR-008:** System MUST update the supplier order's receiving status based on the quantities received (Pending, Partially Received, or Fully Received).
**FR-009:** System MUST record the date the supplier order is received.
**FR-010:** System MUST allow authorized warehouse employees to confirm and save the supplier order receiving information.

---

## Key Entities

- **Supplier Order:** the entire order placed by the warehouse company with a supplier. Contains information that applies to the overall order, such as Order ID, supplier, order date, P.O. number, authorized person, and receiving warehouse.

- **Supplier Order Line:** one product within a supplier order. Contains the product's SKU, description, number of cases, price, and product total. An order can contain multiple supplier order lines.

- **Supplier:** Represents a company or business that provides products to our warehouse company.

- **Product:** Represents a specific product that the company sells. Includes Product ID, Product Name, SKU, Product UPC, Case UPC, Price, Supplier ID, and Description
  - **SKU:** A company-assigned identifier used to track and manage a specific product internally

- **Bill of Lading:** A document that records the shipment of products being transported from a supplier to the warehouse or from the warehouse to a customer. It includes shipment details and identifies the products and quantities being transported

- **Given Company Number:** Represents a sequence of numbers or identification that a supplier gives to the company. 

---

## Initial Data Model

### Data From Feature 7 — Supplier Order

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| SupplierOrder | OrderID | Integer | Primary Key, Unique Identifier, Required |
| SupplierOrder | CompanyID | Integer | Foreign Key, Required, Identifies the company placing the order |
| SupplierOrder | SupplierID | Integer | Foreign Key, Required, Identifies the supplier receiving the order |
| SupplierOrder | GivenCompanyNumber | Integer | Foreign Key, Required, Identifies the company's customer/account number with the supplier |
| SupplierOrder | OrderDate | Date | Required |
| SupplierOrder | PONumber | String | Required, Unique Identifier |
| SupplierOrder | AuthorizedBy | String | Required, Identifies the person who authorized the order |
| SupplierOrder | OrderTotal | Decimal | Required, Calculated from the total of all ProductTotal values |
| SupplierOrder | WarehouseID | Integer | Foreign Key, Required, Identifies the warehouse receiving the order |
| SupplierOrder | BOL | String | Required, References Bill of Lading |
| SupplierOrderLine | OrderID | Integer | Foreign Key, Required |
| SupplierOrderLine | SKU | String | Foreign Key, Required, References Product SKU |
| SupplierOrderLine | Description | String | Required, Describes the product |
| SupplierOrderLine | Cases | Integer | Required, Must be greater than 0 |
| SupplierOrderLine | Price | Decimal | Required, Price for the order line, Must be 0 or greater |
| SupplierOrderLine | ProductTotal | Decimal | Required, Calculated from Cases × Price |

### Data - Receiving Supplier Order

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|

| SupplierOrder | ReceivedDate | Date | Date the shipment was received |
| SupplierOrder | ReceivingStatus | String | Pending, Partially Received, or Fully Received |
| SupplierOrderLine | CasesReceived | Integer | Required, Must be 0 or greater |
| SupplierOrderLine | CasesDamaged | Integer | Required, Must be 0 or greater |

---

## Gherkin AC

### US-10.1: Receive Supplier Order

#### Scenario: Recieve Order Successfully (happy path)

- **Given** a supplier order exists in the system
- **When** a warehouse employee searches for the order using the OrderID, PONumber, BOL
- **Then** the system displays the matching supplier order
- **And** the system allows the warehouse employee to begin receiving the order

#### Scenario: Order Cannot Be Found (Failure / Edge Case)

- **Given** a supplier order does NOT exist in the system
- **When** a warehouse employee searches for the order using the OrderID, PONumber, BOL
- **Then** the system displays an error informing the employee that the order could not be found
- **And** the system allows the warehouse employee to correct the search information or contact the appropriate personnel to resolve the discrepancy

### US-10.2: Verify Received Products

#### Scenario: Comparison of Products (Happy Path)

- **Given** a supplier order is in the process of being received
- **When** products are transported into the warehouse
- **Then** the system allows the employee to enter the quantities received and the number of damaged cases
- **And** the system records the receiving information
- **And** the employee can report discrepancies to management for further action

#### Scenario: Incorrect Comparison of Products (Failure / Edge Case)

- **Given** a supplier order is in the process of being received
- **When** an employee enters incorrect or invalid product quantities
- **Then** the system validates the entered quantities
- **And** the system displays an error identifying the invalid input
- **And** the system allows the employee to correct the entered information before saving

### US-10.3: Update Inventory

#### Scenario: Inventory Updated Successfully (Happy Path)

- **Given** a supplier order has been received and verified
- **When** the warehouse employee confirms the received quantities
- **Then** the system updates the warehouse inventory with the accepted quantities
- **And** the updated inventory reflects the products physically received, excluding damaged cases

#### Scenario: Inventory Cannot Be Updated (Failure / Edge Case)

- **Given** a supplier order has been received but contains invalid or incomplete receiving information
- **When** the warehouse employee attempts to update inventory
- **Then** the system prevents the inventory update
- **And** the system displays an error explaining the invalid or missing information
- **And** the system allows the employee to correct the receiving information before trying again

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Authorized Warehouse Employees can view supplier orders associated with their assigned warehouse. |
| **Write scope** | Authorized Warehouse Employees can enter and update receiving information for supplier orders associated with their assigned warehouse. |
| **Create scope** | Authorized Warehouse Employees can create and save receiving information for existing supplier orders. |
| **Access restrictions** | Employees cannot access or modify supplier orders belonging to warehouses they are not authorized to access. Receiving quantities must be nonnegative, damaged quantities cannot exceed received quantities, and received cases cannot exceed ordered cases unless an authorized exception is permitted. |
| **UI scope** | Employees can view supplier order information and product lines for warehouses they are authorized to access. |
| **Implementation** | Access rules MUST be enforced by the backend API. The system MUST verify the employee's warehouse authorization before retrieving or modifying supplier order receiving information. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| GET | `/api/supplier-orders/receiving` | Yes | Search for existing supplier orders using OrderID, PONumber, or BOL. |
| GET | `/api/supplier-orders/:id/receiving` | Yes | Retrieve supplier order information, product lines, and existing receiving information. |
| PUT | `/api/supplier-orders/:id/receiving` | Yes | Save receiving quantities, damaged quantities, receiving date, and receiving status. |

**Request Body:**

```json
{
  "receivedDate": "2026-11-22",
  "orderLines": [
    {
      "sku": "SKU-001",
      "casesReceived": 10,
      "casesDamaged": 2
    },
    {
      "sku": "SKU-002",
      "casesReceived": 5,
      "casesDamaged": 0
    }
  ]
}
```

**Response:**

```json
{
  "orderId": 1,
  "poNumber": "PO-1001",
  "bol": "BOL-1001",
  "receivedDate": "2026-11-22",
  "receivingStatus": "Partially Received",
  "orderLines": [
    {
      "sku": "SKU-001",
      "description": "Example Product",
      "casesOrdered": 12,
      "casesReceived": 10,
      "casesDamaged": 2,
      "acceptedCases": 8
    },
    {
      "sku": "SKU-002",
      "description": "Another Product",
      "casesOrdered": 5,
      "casesReceived": 5,
      "casesDamaged": 0,
      "acceptedCases": 5
    }
  ]
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Invalid receiving quantities, negative values, damaged cases exceeding received cases, or received cases exceeding the ordered amount without an authorized exception. |
| 401 | User is unauthenticated. |
| 403 | User is not authorized to access the warehouse or receive the supplier order. |
| 404 | Supplier order, product line, or associated inventory record cannot be found. |
| 409 | Receiving information conflicts with the current order or inventory state. |

**Implementation Notes:**

- Receiving status MUST be determined by comparing the total cases received against the cases ordered for each supplier order line.
- Accepted cases MUST be calculated as `CasesReceived - CasesDamaged`.
- Inventory MUST only increase by the accepted quantity. The accepted cases MUST be converted into inventory units using the associated inventory record's case quantity.
- The system MUST prevent duplicate inventory updates when previously saved receiving information is edited or submitted again.

## Screen Requirements

### [View: Receive Supplier Order] — Route: `/supplier-orders/receive`

- **Purpose:** Allows authorized Warehouse Employees to search for supplier orders, verify received products, record received and damaged cases, and update warehouse inventory.
- **Display:**
  - Supplier Order ID
  - Supplier Name
  - Company
  - Warehouse
  - Order Date
  - P.O. Number
  - Bill of Lading
  - Order Total
  - Receiving Status
  - Received Date
  - Product line information, including SKU, Description, Expected Cases, Price, and Product Total
  - Cases Received, Cases Damaged, and Accepted Cases for each product line
- **Primary actions:**
  - Search Supplier Order
  - View Order
  - Enter Receiving Information
  - Confirm Receiving
  - Save Receiving Information
- **Input fields:**
  - Order ID, P.O. Number, or Bill of Lading search field
  - Received Date
  - Cases Received for each supplier order line
  - Cases Damaged for each supplier order line
- **Dialogs:**
  - Confirmation dialog before saving receiving information and updating inventory.
  - Error dialog when receiving information is invalid or the supplier order cannot be found.
- **Empty state:** "No supplier orders found. Check the search information and try again."
- **Loading state:** Display a loading indicator while searching for supplier orders or retrieving order details.
- **Error state:** Display an error message identifying invalid quantities, unauthorized access, missing records, or unsuccessful inventory updates. Allow employees to correct receiving information before saving again.

## Definition of Done

- [ ] Authorized Warehouse Employees can search for supplier orders using OrderID, PONumber, or BOL.
- [ ] The system displays supplier order information and all associated product lines.
- [ ] Employees can enter the number of cases received for each supplier order line.
- [ ] Employees can enter the number of damaged cases for each supplier order line.
- [ ] Received quantities and damaged quantities cannot be negative.
- [ ] Damaged quantities cannot exceed total received quantities.
- [ ] Received cases cannot exceed ordered cases unless an authorized exception is permitted.
- [ ] The system determines the receiving status as Pending, Partially Received, or Fully Received.
- [ ] The system records the date the supplier order is received.
- [ ] Employees can review and confirm receiving information before saving.
- [ ] Inventory quantities are updated using accepted cases only, excluding damaged cases.
- [ ] Inventory updates correctly reflect the received products and quantities.
- [ ] Receiving information and inventory updates are saved consistently.
- [ ] Invalid or incomplete receiving information prevents inventory updates.
- [ ] Unauthorized users cannot retrieve or modify receiving information.
- [ ] API endpoints are implemented and tested.
- [ ] Screen requirements are implemented.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Relevant automated tests pass.

## Out of Scope

- Creating, editing, or deleting supplier information.
- Creating or maintaining supplier order forms (Feature 7).
- Creating and submitting supplier orders (Feature 9).
- Maintaining product information.
- Maintaining warehouse information.
- Maintaining inventory records outside of receiving-related inventory updates (Feature 3).
- Managing customer orders or customer information.
- Managing supplier payments, invoices, or contracts.
- Automatically sending receiving reports to suppliers.
- Managing delivery routes, trucks, or drivers.
- Managing employee accounts and permissions outside of receiving authorization.