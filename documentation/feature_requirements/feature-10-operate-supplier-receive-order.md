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
