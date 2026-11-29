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
- **FR-006:** System MUST maintain the delivery status of a customer delivery record.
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

### US-18.1: Deliver Customer Order

#### Scenario: Successfully deliver a customer order

- **Given** a shipment is assigned to a truck driver for delivery
- **When** the truck driver initiates the delivery
- **Then** the system creates a delivery record associated with the correct shipment
- **And** allows the truck driver to proceed with the delivery

#### Scenario: View customer order for delivery

- **Given** a shipment is assigned to a truck driver
- **When** the truck driver views the shipment
- **Then** the system displays the customer store name, delivery address, and contact information
- **And** displays the associated customer order, products, and quantities

### US-18.2: Confirm Customer Delivery

#### Scenario: Successfully confirm a customer delivery

- **Given** a customer order has been delivered
- **When** the truck driver confirms the delivery
- **Then** the system updates the delivery status to Confirmed
- **And** records the truck driver who confirmed the delivery
- **And** records the delivery date and time
- **And** records the confirmation date and time
- **And** records the name of the customer representative who received the order
- **And** makes the delivery confirmation information available to the warehouse

#### Scenario: Attempt to confirm a delivery that has not occurred

- **Given** a customer order has not been delivered
- **When** the truck driver attempts to confirm the delivery
- **Then** the system prevents the confirmation
- **And** displays an error indicating that the order has not been delivered

### US-18.3: Record Customer Delivery

#### Scenario: Successfully record a customer delivery

- **Given** a shipment is ready for delivery
- **When** the system creates a delivery record
- **Then** the system associates the delivery record with the correct shipment
- **And** sets the delivery status to Pending
- **And** leaves the delivery date null until the order is delivered

#### Scenario: Successfully record delivery date and time

- **Given** a delivery record exists with a Pending status
- **When** the truck driver marks the customer order as delivered
- **Then** the system updates the delivery status to Delivered
- **And** records the date and time when the order was delivered

#### Scenario: Failed delivery record

- **Given** a shipment is ready for delivery
- **When** the system fails to save the delivery record
- **Then** the system notifies the truck driver that the delivery could not be recorded
- **And** notifies warehouse employees of the failure
- **And** allows the truck driver to retry recording the delivery

#### Scenario: Prevent duplicate delivery records

- **Given** a shipment already has an associated delivery record
- **When** the truck driver attempts to create another delivery record for the same shipment
- **Then** the system prevents the duplicate delivery record
- **And** displays an error indicating that a delivery record already exists

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Truck Drivers can view shipments assigned to them for delivery. Warehouse Employees can view delivery records and confirmation information. |
| **Write scope** | Truck Drivers can update delivery information and confirm deliveries assigned to them. |
| **Create scope** | Truck Drivers can create delivery records associated with shipments assigned to them. |
| **Access restrictions** | Truck Drivers cannot access or modify deliveries assigned to other drivers. A shipment cannot have more than one delivery record. |
| **UI scope** | Truck Drivers see their assigned deliveries, customer information, delivery address, order products, quantities, and delivery status. Warehouse Employees can view delivery and confirmation information. |
| **Implementation** | Enforce authentication, driver assignment, and warehouse access permissions through backend API authorization. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| GET | `/api/deliveries/assigned` | Yes | Retrieve shipments assigned to the authenticated truck driver, organized according to the customer's assigned delivery route and schedule. |
| GET | `/api/deliveries/:deliveryId` | Yes | Retrieve delivery details, customer information, shipment information, and associated order products. |
| POST | `/api/deliveries` | Yes | Create a delivery record associated with an existing shipment. |
| PUT | `/api/deliveries/:deliveryId/deliver` | Yes | Record that the customer order has been delivered and update its delivery status and date. |
| PUT | `/api/deliveries/:deliveryId/confirm` | Yes | Confirm delivery and record the truck driver, confirmation date/time, and customer representative who received the order. |

**Request Body:**

Create delivery:

```json
{
  "shipmentId": 1,
  "trackingNumber": "TRACK123456" //Optional)
}
```

Record delivery confirmation:

```json
{
  "receivedBy": "Jason Hull"
}
```

**Response:**

```json
{
  "deliveryId": 1,
  "shipmentId": 1,
  "deliveryStatus": "Confirmed",
  "deliveryDate": "2026-11-22T14:30:00",
  "confirmedBy": "Driver Name",
  "confirmationDate": "2026-11-22T14:35:00",
  "receivedBy": "Jason Hull",
  "trackingNumber": "TRACK123456"
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Invalid delivery information or invalid delivery status transition. |
| 401 | Unauthenticated. |
| 403 | Truck Driver is not assigned to the shipment or delivery. |
| 404 | Shipment or delivery record not found. |
| 409 | A delivery record already exists for the shipment, or delivery confirmation is not allowed in the current status. |
| 500 | Delivery record could not be saved or confirmed. |

## Screen Requirements

### [View: Customer Deliveries] — Route: `/deliveries`

- **Purpose:** Allows Truck Drivers to view their assigned shipments and record customer deliveries according to their assigned delivery route and schedule.
- **Display:** Customer store name, delivery address, contact information, assigned delivery route, delivery schedule, associated shipment, customer order, ordered products, product SKUs, case quantities, delivery status, delivery date, and tracking number when available.
- **Primary actions:** View Delivery, Initiate Delivery, Mark Delivered, and Confirm Delivery.
- **Input fields:** Customer Representative Name and Tracking Number when available.
- **Dialogs:** Confirmation dialog before marking an order delivered or confirming delivery.
- **Empty state:** "No deliveries are currently assigned to you."
- **Loading state:** Display a loading indicator while assigned deliveries and delivery details are retrieved or updated.
- **Error state:** Display an error when delivery information cannot be retrieved, a delivery cannot be recorded or confirmed, or the driver is not authorized to access the delivery. Notify warehouse employees when a delivery cannot be recorded or confirmed.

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

- Creating, updating, or deleting customer information.
- Creating, updating, or deleting customer orders.
- Finding, picking, gathering, or packaging customer order products.
- Shipping customer orders and maintaining shipment records (Feature 17).
- Maintaining delivery routes, trucks, or driver assignments.
- Modifying customer delivery schedules or route assignments.
- Collecting customer payments.
- Tracking the truck's live GPS location.