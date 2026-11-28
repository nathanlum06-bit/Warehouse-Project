# Feature: Deliever Customer Order

**Feature ID:** N  
**Branch pattern:** `feature-18-operate-customer-deliver-order`  
**Status:** Draft  
**Created:** 2026-11-03  
**Input:** Once a customer's order is shipped, a warehouse truck delivers the order according a set schedule.
**Related:** feature-6-maintain-customer, feature-8-maintain-customer-order-form, feature-14-operate-customer-receive-order, feature-15-operate-customer-find-product, feature-16-operate-customer-pick-order, feature-17-operate-customer-ship-order

---

## User Stories

### US-18.1: Deliver Customer Order

**As a** Truck Driver
**I want to** deliver a customer order
**So that** the customer can receive their order.

### US-18.2: Confirm Customer Delivery

**As a** Truck Driver
**I want to** confirm that a customer order has been delivered
**So that** the customer and warehouse have confirmation of the delivery.

### US-18.3: Record Customer Delivery

**As a** Truck Driver
**I want to** record the shipment date and associated customer order
**So that** the warehouse can maintain a delivery record.

---

## Functional Requirements

- **FR-001:** System MUST allow truck drivers to view shipments assigned for delivery.
- **FR-002:** System MUST display the customer information associated with a shipment, including the store name, delivery address, and contact information.
- **FR-003:** System MUST display the customer order associated with the shipment, including the products and quantities being delivered.
- **FR-004:** System MUST allow truck drivers to initiate the delivery of a customer order.
- **FR-005:** System MUST create a delivery record associated with the corresponding shipment.
- **FR-006:** System MUST maintain the delivery status of a customer order.
- **FR-007:** System MUST allow truck drivers to confirm when a customer order has been delivered.
- **FR-008:** System MUST record the date and time when a customer order is delivered.
- **FR-009:** System MUST record the truck driver who confirmed the delivery.
- **FR-010:** System MUST record the date and time when the delivery is confirmed.
- **FR-011:** System MUST allow truck drivers to record the name of the customer representative who received the order.
- **FR-012:** System MUST allow truck drivers to record a delivery tracking number when available.
- **FR-013:** System MUST make delivery confirmation information available to the warehouse.
- **FR-014:** System MUST notify warehouse employees when a delivery cannot be recorded or confirmed.
- **FR-015:** System MUST prevent duplicate delivery records from being created for the same shipment.
- **FR-016:** System MUST schedule customer deliveries according to the delivery route assigned to each customer.
---

## Key Entities

- **Customer:** Represents a store or business that purchases products from the warehouse. Contains identifying information such as CustomerID, StoreName, Address, PhoneNumber, Email, and ContactName.

- **CustomerOrderLine:** Represents an individual product within a customer order. Contains the product's SKU, description, cases, price, and product total. An order can contain multiple customer order lines.

- **Shipment:** Represents a customer order that has been shipped from the warehouse and is awaiting delivery or has been delivered.

- **Delivery:** Represents the transportation of a shipped customer order from the warehouse to the customer's delivery location using a semi-truck.

- **Route:** Represents the delivery route assigned to a customer. For simplicity, route information is stored directly as part of the Customer information rather than being maintained as a separate feature.

    - **Route Includes:** RouteID, RouteName/Number, DeliverySchedule, DeliveryDay, StartTime, EndTime, AssignedDriver, AssignedTruck, NumberOfStops.

- **Warehouse:** Represents a physical warehouse operated by the company. Includes WarehouseID, CompanyID, WarehouseName, Address, PhoneNumber, Email, OperatingHours, Aisles, Capacity, and ForkliftCount.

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

### New Data From Feature 18 — Delivery Tracking

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Delivery | DeliveryID | Integer | Primary Key, Unique Identifier, Required |
| Delivery | ShipmentID | Integer | Foreign Key, Required, References Shipment |
| Delivery | DeliveryStatus | String | Required, Indicates the delivery status (Pending, Delivered, Confirmed) |
| Delivery | DeliveryDate | DateTime | Nullable until the order is delivered; records when delivery occurs |
| Delivery | ConfirmedBy | String | Nullable, Identifies the truck driver who confirmed the delivery |
| Delivery | ConfirmationDate | DateTime | Nullable, Records when the delivery was confirmed |
| Delivery | ReceivedBy | String | Nullable, Identifies the customer representative who received the order |
| Delivery | TrackingNumber | String | Optional, Identifies the delivery using the carrier's tracking number |

---

## Gherkin AC

### US-18.1: Ship Customer Order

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

### US-18.2: Confirm Customer Shipment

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

### US-18.3: Record Customer Shipment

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
