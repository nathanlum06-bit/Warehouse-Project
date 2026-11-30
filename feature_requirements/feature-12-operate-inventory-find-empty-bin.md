# Feature: Find an Empty Slot for Products

**Feature ID:** 12
**Branch pattern:** `feature-12-operate-inventory-find-empty-slot`  
**Status:** Draft  
**Created:** 2026-11-03  
**Input:** When putting away products, the warehouse employee must find an empty slot.
**Related:** feature-4-maintain-product, feature-11-operate-supplier-put-away-products

---

## User Stories

### US-12.1: Find an empty bin location

**As a** Warehouse Employee  
**I want to** find an empty bin location  
**So that** I can appropriately put away products.

### US-12.2: Check bin capacity

**As a** Warehouse Employee  
**I want to** check the available capacity of a bin location  
**So that** I can ensure products will fit.

### US-12.3: Identify unavailable storage

**As a** Warehouse Employee  
**I want to** know when no appropriate bin locations are available  
**So that** I can find an alternative storage location.

---

## Functional Requirements

- **FR-001:** System MUST allow warehouse employees to view bin locations within their warehouse.
- **FR-002:** System MUST identify available bin locations that are not currently assigned to inventory.
- **FR-003:** System MUST display the maximum storage capacity of each bin location.
- **FR-004:** System MUST determine whether a bin location has sufficient remaining capacity to accommodate a product quantity.
- **FR-005:** System MUST allow warehouse employees to filter bin locations by warehouse, bin, and slot.
- **FR-006:** System MUST notify warehouse employees when no suitable bin locations are available.

---

## Key Entities

- **Warehouse → Inventory:** A warehouse can have multiple inventory records, and each inventory record belongs to one warehouse.

- **Product → Inventory:** A product can have multiple inventory records, and each inventory record tracks the product's quantity, storage location, minimum inventory, maximum inventory, and ordering information at each warehouse.

- **Inventory:** Represents the products currently stored in the warehouse, including their quantities and assigned bin locations.

- **BinLocation:** Represents an easy-access bin or slot within a warehouse that helps employees locate products. It includes identifying information (Bin and Slot) and a maximum storage capacity. BinLocation is used to identify available space for products during the put-away process.

- **ProductLocation (Feature 11):** Represents the actual physical storage location where a product's stock is stored. It tracks which product is stored at each location and the quantity stored there. ProductLocation is separate from BinLocation: BinLocation helps employees find an accessible bin or slot, while ProductLocation records where the stock is actually stored.

- **Capacity:** Represents the maximum number of product cases that can be stored in a BinLocation.

---

## Initial Data Model

### (Some) Data From Feature 3 — Inventory 

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Inventory | InventoryID | Integer | Primary Key, Unique Identifier, Required |
| Inventory | WarehouseID | Integer | Foreign Key, Required, Identifies the warehouse |
| Inventory | ProductID | Integer | Foreign Key, Required, Identifies the stored product |
| Inventory | Bin | String | Required, Identifies the general storage area |
| Inventory | Slot | String | Required, Identifies the specific storage position |
| Inventory | Quantity | Integer | Required, Current inventory quantity, Must be 0 or greater |

### Data From Feature 4 — Product 
| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Product | ProductID | Integer | Primary Key, Unique Identifier, Required |
| Product | ProductName | String | Required |

### New Data — BinLocation

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| BinLocation | BinLocationID | Integer | Primary Key, Unique Identifier, Required |
| BinLocation | WarehouseID | Integer | Foreign Key, Required, Identifies the warehouse |
| BinLocation | Bin | String | Required, Identifies the general storage area |
| BinLocation | Slot | String | Required, Identifies the specific storage position |
| BinLocation | Capacity | Integer | Required, Maximum quantity the location can hold, Must be greater than 0 |

---

## Gherkin AC

### US-12.1: Find an Empty Bin

#### Scenario: Find an available bin location (happy path)

- **Given** a product needs to be stored in the warehouse
- **When** a warehouse employee searches for an available bin location
- **Then** the system identifies an appropriate available bin location
- **And** the system displays the bin location to the employee
- **And** the system allows the employee to select the available bin location

#### Scenario: No available bin locations (failure / edge case)

- **Given** a product needs to be stored in the warehouse
- **When** a warehouse employee searches for an available bin location
- **Then** the system cannot find an appropriate available bin location
- **And** the system notifies the employee that no suitable storage locations are available

### US-12.2: Check Bin Location Capacity

#### Scenario: Check the capacity of an available bin (happy path)

- **Given** a bin location exists within the warehouse
- **When** a warehouse employee checks the bin location's capacity
- **Then** the system displays the maximum capacity of the bin location
- **And** the system displays the remaining available capacity
- **And** the system allows the employee to determine whether additional products can be stored there

#### Scenario: Check the capacity of a bin that does not exist (failure / edge case)

- **Given** a warehouse employee wants to check a bin location
- **When** the employee searches for a bin location that does not exist
- **Then** the system notifies the employee that the bin location could not be found
- **And** the system allows the employee to search again

### US-12.3: Identify Unavailable Storage

#### Scenario: Identify a bin location at maximum capacity (happy path)

- **Given** a bin location exists within the warehouse
- **When** a warehouse employee checks a bin location that has reached its maximum capacity
- **Then** the system notifies the employee that the bin location is full
- **And** the system prevents additional products from being assigned to that bin location
- **And** the employee can search for an alternative bin location

#### Scenario: Check a bin location that does not exist (failure / edge case)

- **Given** a warehouse employee wants to check a bin location
- **When** the employee searches for a bin location that does not exist
- **Then** the system notifies the employee that the bin location could not be found
- **And** the system allows the employee to search again

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Authorized Warehouse Employees can view bin locations and inventory storage information within their assigned warehouse. |
| **Write scope** | None |
| **Create scope** | None |
| **Access restrictions** | Employees can only search bin locations within warehouses they are authorized to access. The system MUST prevent employees from selecting locations that are full or do not have sufficient remaining capacity. |
| **UI scope** | Employees can view available bin locations, maximum capacity, current occupied capacity, and remaining capacity for their authorized warehouse. |
| **Implementation** | Warehouse access restrictions and capacity calculations MUST be enforced by the backend API. The system MUST retrieve current inventory information when determining available bin locations. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| GET | `/api/warehouses/:warehouseId/bin-locations` | Yes | Retrieve bin locations within a warehouse, including their capacity and current inventory quantities. |
| GET | `/api/warehouses/:warehouseId/bin-locations/available` | Yes | Identify empty or available bin locations that have sufficient capacity for a specified product quantity. |
| GET | `/api/bin-locations/:id/capacity` | Yes | Retrieve the maximum capacity, occupied capacity, and remaining capacity of a specific bin location. |

**Request Parameters:**

For searching available bin locations:

```text
GET /api/warehouses/1/bin-locations/available?
```

- `quantity`: Number of product cases that need to be stored.
- `bin`: Optional bin filter.
- `slot`: Optional slot filter.

**Response:**

```json
{
  "warehouseId": 1,
  "binLocations": [
    {
      "binLocationId": 10,
      "bin": "A",
      "slot": "01",
      "capacity": 100,
      "occupiedCapacity": 60,
      "remainingCapacity": 40,
      "available": true
    },
    {
      "binLocationId": 11,
      "bin": "A",
      "slot": "02",
      "capacity": 100,
      "occupiedCapacity": 100,
      "remainingCapacity": 0,
      "available": false
    }
  ]
}
```

**Capacity Response:**

```json
{
  "binLocationId": 10,
  "warehouseId": 1,
  "bin": "A",
  "slot": "01",
  "capacity": 100,
  "occupiedCapacity": 60,
  "remainingCapacity": 40
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Invalid warehouse, quantity, bin, or slot search parameters. |
| 401 | User is unauthenticated. |
| 403 | User is not authorized to access the selected warehouse. |
| 404 | Warehouse or bin location cannot be found. |
| 409 | No suitable bin locations have sufficient remaining capacity. |

## Screen Requirements

### [View: Find Empty Slot] — Route: `/inventory/find-slot`

- **Purpose:** Allows authorized Warehouse Employees to search for empty or available bin locations and check whether a bin has enough remaining capacity for products being put away.
- **Display:**
  - Warehouse ID
  - Bin Location ID
  - Bin
  - Slot
  - Maximum Capacity
  - Current Occupied Capacity
  - Remaining Capacity
  - Availability Status
- **Primary actions:**
  - Search Bin Locations
  - Check Capacity
  - Filter Locations
  - Select Available Location
  - Continue to Put Away Products
- **Input fields:**
  - Warehouse selection
  - Product quantity to be stored
  - Bin filter
  - Slot filter
- **Dialogs:**
  - Notification when no suitable bin locations are available.
  - Warning when a selected bin location does not have sufficient remaining capacity.
- **Empty state:** "No suitable bin locations are available for the requested quantity."
- **Loading state:** Display a loading indicator while retrieving bin locations and calculating available capacity.
- **Error state:** Display an error message identifying invalid search information, unavailable bin locations, or unauthorized warehouse access. Allow employees to correct the search information and try again.

## Definition of Done

- [ ] Authorized Warehouse Employees can view bin locations within their authorized warehouse.
- [ ] The system identifies available bin locations that are not currently assigned to inventory.
- [ ] The system displays the maximum storage capacity of each bin location.
- [ ] The system calculates the current occupied capacity of each bin location using associated inventory records.
- [ ] The system calculates the remaining available capacity of each bin location.
- [ ] Employees can determine whether a bin location has sufficient remaining capacity for a requested product quantity.
- [ ] Employees can filter bin locations by warehouse, bin, and slot.
- [ ] The system identifies bin locations that have reached maximum capacity.
- [ ] The system prevents employees from selecting locations that cannot accommodate the requested quantity.
- [ ] The system notifies employees when no suitable bin locations are available.
- [ ] The system prevents unauthorized access to bin locations outside an employee's assigned warehouse.
- [ ] API endpoints are implemented and tested.
- [ ] Screen requirements are implemented.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Validation and error handling are implemented.
- [ ] Relevant automated tests pass.

## Out of Scope

- Creating, editing, or deleting product information (Feature 4).
- Creating, editing, or deleting warehouse information (Feature 2).
- Maintaining inventory records and quantities (Feature 3).
- Assigning products to storage locations and recording put-away confirmations (Feature 11).
- Receiving supplier orders and recording damaged products (Feature 10).
- Creating or submitting supplier orders (Features 7 and 9).
- Managing customer orders or customer information.
- Managing suppliers or supplier information.
- Managing delivery routes, trucks, or drivers.
- Automatically rearranging products or optimizing warehouse layouts.
- Automatically reserving bin locations for products.
- Managing employee accounts and permissions outside of warehouse access authorization.