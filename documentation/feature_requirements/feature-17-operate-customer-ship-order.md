# Feature: Ship Customer Order

**Feature ID:** 17
**Branch pattern:** `feature-17-operate-customer-ship-order`  
**Status:** Draft  
**Created:** 2026-11-03  
**Input:** Once products have been found and picked, the warehouse company ships the order to the customer
**Related:** feature-6-maintain-customer, feature-8-maintain-customer-order-form, feature-14-operate-customer-receive-order, feature-15-operate-customer-find-product, feature-16-operate-customer-pick-order
---

## User Stories

### US-17.1: Ship Customer Order

**As a** Warehouse Employee
**I want to** ship a packaged customer order
**So that** the customer can receive their order.

### US-17.2: Confirm Customer Shipment

**As a** Warehouse Employee
**I want to** confirm that a customer order has been shipped
**So that** the customer and warehouse have confirmation of the shipment.

### US-17.3: Record Customer Shipment

**As a** Warehouse Employee
**I want to** record the shipment date and associated customer order
**So that** the warehouse can maintain a shipment record.

---

## Functional Requirements

- **FR-001:** System MUST allow warehouse employees to select customer orders that are ready for shipment.
- **FR-002:** System MUST display the customer order details, including the customer name, shipping address, and products included in the order.
- **FR-003:** System MUST prevent warehouse employees from shipping customer orders that have not been picked and packaged.
- **FR-004:** System MUST allow warehouse employees to initiate the shipment of a packaged customer order.
- **FR-005:** System MUST create a shipment record associated with the corresponding customer order.
- **FR-006:** System MUST update the shipment status when a customer order is shipped.
- **FR-007:** System MUST record the date and time when a customer order is shipped.
- **FR-008:** System MUST allow warehouse employees to confirm that a customer order has been shipped.
- **FR-009:** System MUST record the employee who confirmed the shipment and the date and time of confirmation.
- **FR-010:** System MUST make shipment confirmation available to the warehouse.
- **FR-011:** System MUST allow shipment confirmation to be sent to the customer.
- **FR-012:** System MUST record when shipment confirmation is sent to the customer.
- **FR-013:** System MUST allow warehouse employees to record or retrieve a shipment tracking number when available.
- **FR-014:** System MUST prevent duplicate shipment records from being created for the same shipment.
- **FR-015:** System MUST tell the warehouse employees when a shipment cannot be recorded or confirmed.

---

## Key Entities

- **Product:** Represents products stored and managed by the warehouse. Contains identifying information such as ProductID, ProductName, SKU, ProductUPC, and CaseUPC.

- **Inventory:** Tracks the current quantity / stock of each product stored in the warehouse, including its bin and slot location.

- **CustomerOrderLine:** One product within a customer order. Contains the product's SKU, description, cases, price, and product total. An order can contain multiple customer order lines.

- **Warehouse:** Represents a physical warehouse operated by the company. Includes Warehouse ID, Company ID, Warehouse Name, Address, Phone Number, Email, Operating Hours, Aisles, Capacity, and Forklift Count.

---

## Initial Data Model

### Data From Feature 4 — Customer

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

### New Data From Feature 17 — Shipment Tracking

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Shipment | ShipmentID | Integer | Primary Key, Unique Identifier, Required |
| Shipment | OrderID | Integer | Foreign Key, Required, References CustomerOrder |
| Shipment | ShipmentStatus | String | Required, Indicates the shipment status (Pending, Shipped, Confirmed) |
| Shipment | ShipmentDate | DateTime | Nullable until the order is shipped; records when shipment occurs |
| Shipment | ConfirmedBy | String | Nullable, Identifies the warehouse employee who confirmed the shipment |
| Shipment | ConfirmationDate | DateTime | Nullable, Records when the shipment was confirmed |
| Shipment | CustomerNotificationDate | DateTime | Nullable, Records when shipment confirmation was sent to the customer |
| Shipment | TrackingNumber | String | Required, Identifies the shipment using the carrier's tracking number |

---

## Gherkin AC

### US-17.1: Ship Customer Order

#### Scenario: Successfully ship a customer order

- **Given** a customer order has been picked and packaged
- **When** a warehouse employee initiates the shipment
- **Then** the system allows the customer order to be shipped
- **And** connect the shipment with the correct customer order

#### Scenario: Attempt to ship an order that is not ready

- **Given** a customer order has not been picked and packaged
- **When** a warehouse employee attempts to ship the order
- **Then** the system prevents the shipment
- **And** throws an error to the employee that the order is not ready for shipment

### US-17.2: Confirm Customer Shipment

#### Scenario: Successfully confirm a customer shipment

- **Given** a customer order has been shipped
- **When** a warehouse employee confirms the shipment
- **Then** the system updates the shipment status to Confirmed
- **And** record the employee who confirmed the shipment
- **And** record the date and time of confirmation
- **And** make the shipment confirmation available to the customer and warehouse

#### Scenario: Attempt to confirm a shipment that has not occurred

- **Given** a customer order has not been shipped
- **When** a warehouse employee attempts to confirm the shipment
- **Then** the system prevents the confirmation
- **And** throws an error to employee that the order has not been shipped

### US-17.3: Record Customer Shipment

#### Scenario: Successfully record a customer shipment

- **Given** a customer order has been shipped
- **When** the system records the shipment
- **Then** the system creates a shipment record associated with the correct customer order
- **And** record the shipment date and time

#### Scenario: Failed shipment record

- **Given** a customer order has been shipped
- **When** the system fails to save the shipment record
- **Then** the system MUST tell the warehouse employee that the shipment could not be recorded
- **And** allow the employee to retry recording the shipment manually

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
