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
| Shipment | TrackingNumber | String | Nullable, Identifies the shipment using the carrier's tracking number |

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
| **Read scope** | Authorized Warehouse Employees can view customer orders ready for shipment and their associated shipment records. |
| **Write scope** | Authorized Warehouse Employees can update shipment information, confirm shipments, and record shipment tracking information. |
| **Create scope** | Authorized Warehouse Employees can create shipment records associated with customer orders. |
| **Access restrictions** | Employees can only access customer orders and shipment records associated with their assigned warehouse. Orders must be picked and packaged before shipment can be initiated. |
| **UI scope** | Employees can view customer order details, customer shipping information, shipment status, shipment date, confirmation information, and tracking number. Customers can receive shipment confirmation information for their orders. |
| **Implementation** | Backend authorization and warehouse access checks enforce these restrictions. Shipment operations must verify that the associated customer order is ready for shipment. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| GET | `/api/customer-orders/ready-for-shipment` | Yes | Retrieve customer orders that have been picked and packaged. |
| GET | `/api/shipments/:shipmentId` | Yes | Retrieve shipment details associated with a customer order. |
| POST | `/api/shipments` | Yes | Create a shipment record for a packaged customer order. |
| PUT | `/api/shipments/:shipmentId/confirm` | Yes | Confirm a shipment and record the confirming employee and confirmation date. |
| PUT | `/api/shipments/:shipmentId/tracking` | Yes | Record or update the shipment tracking number. |
| POST | `/api/shipments/:shipmentId/notify-customer` | Yes | Send shipment confirmation to the customer and record the notification date. |

**Request Body:**

Example shipment creation request:

```json
{
  "orderId": 1,
  "trackingNumber": "TRACK123456"
}
```

Example shipment confirmation request:

```json
{}
```

**Response:**

Example shipment response:

```json
{
  "shipmentId": 1,
  "orderId": 1,
  "shipmentStatus": "Shipped",
  "shipmentDate": "2026-11-22T14:30:00",
  "confirmedBy": null,
  "confirmationDate": null,
  "customerNotificationDate": null,
  "trackingNumber": "TRACK123456"
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Invalid shipment request, order not ready for shipment, or shipment has not occurred before confirmation. |
| 401 | Unauthenticated. |
| 403 | Employee does not have access to the requested warehouse or order. |
| 404 | Customer order or shipment record not found. |
| 409 | Shipment record already exists for the same shipment or duplicate shipment operation attempted. |
| 500 | Shipment record could not be saved or shipment confirmation could not be completed. |

## Screen Requirements

### [View: Customer Order Shipping] — Route: `/customer-orders/ship`

- **Purpose:** Allows authorized Warehouse Employees to ship packaged customer orders, confirm shipments, and record shipment information.
- **Display:** Customer name, shipping address, customer order details, products included in the order, shipment status, shipment date, confirming employee, confirmation date, customer notification date, and tracking number.
- **Primary actions:** Select Customer Order, Ship Order, Confirm Shipment, Record Tracking Number, and Send Customer Confirmation.
- **Input fields:** Customer order selection and shipment tracking number.
- **Dialogs:** Confirmation dialog before initiating shipment and before sending shipment confirmation to the customer.
- **Empty state:** "No customer orders are ready for shipment."
- **Loading state:** Display a loading indicator while customer orders and shipment information are retrieved or shipment actions are processed.
- **Error state:** Display an error message when an order is not ready for shipment, a shipment cannot be recorded, or shipment confirmation cannot be completed.
- **Shipment state:** Display the current shipment status and shipment date.
- **Confirmation state:** Display the employee who confirmed the shipment and the confirmation date.
- **Customer notification state:** Display whether shipment confirmation has been sent and the recorded notification date.

## Definition of Done

- [ ] Warehouse Employees can select customer orders that are ready for shipment.
- [ ] Customer name, shipping address, and products included in the order are displayed.
- [ ] The system prevents shipping orders that have not been picked and packaged.
- [ ] Employees can initiate shipment of a packaged customer order.
- [ ] The system creates a shipment record associated with the correct customer order.
- [ ] The system updates the shipment status when an order is shipped.
- [ ] The shipment date and time are recorded.
- [ ] Employees can confirm that a customer order has been shipped.
- [ ] The system records the employee who confirmed the shipment.
- [ ] The system records the date and time of shipment confirmation.
- [ ] Shipment confirmation is available to the warehouse and customer.
- [ ] Employees can send shipment confirmation to the customer.
- [ ] The system records when shipment confirmation is sent.
- [ ] Employees can record or retrieve a shipment tracking number when available.
- [ ] Duplicate shipment records are prevented.
- [ ] Employees are notified when a shipment cannot be recorded or confirmed.
- [ ] Employees can retry recording a shipment after a failed attempt.
- [ ] Data ownership and authorization are enforced.
- [ ] API endpoints are implemented and tested.
- [ ] Screen requirements are implemented.
- [ ] Validation and error handling are implemented.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Relevant automated tests pass.

## Out of Scope

- Creating, editing, or deleting customer records.
- Creating, editing, or deleting customer orders.
- Finding products and checking inventory availability.
- Picking, gathering, and packaging products.
- Moving products between warehouse locations.
- Delivery route planning and optimization.
- Tracking the physical delivery progress beyond the shipment information and tracking number.
- Recording customer receipt or delivery confirmation.