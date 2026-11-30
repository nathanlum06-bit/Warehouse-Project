# Feature: Move Products 

**Feature ID:** 13
**Branch pattern:** `feature-13-operate-inventory-move-inventory`  
**Status:** Draft  
**Created:** 2026-11-03  
**Input:** Process of warehouse employees moving products within a warehouse
**Related:** feature-4-maintain-product, feature-11-operate-supplier-put-away-products, feature-12-operate-inventory-find-empty-slot

---

## User Stories

### US-13.1: Move Products to a Bin Location

**As a** Warehouse Employee  
**I want to** move product cases to an available bin location  
**So that** inventory is stored in the appropriate location.

### US-13.2: Transfer Products Between Bin Locations

**As a** Warehouse Employee  
**I want to** transfer product cases from one bin location to another  
**So that** I can reorganize inventory within the warehouse.

### US-13.3: Update Inventory Records

**As a** Warehouse Employee  
**I want to** have inventory records updated when products are moved  
**So that** the system accurately reflects product quantities and storage locations. 

---

## Functional Requirements

- **FR-001:** System MUST allow warehouse employees to select a product for relocation.
- **FR-002:** System MUST display the product's current warehouse location and quantity.
- **FR-003:** System MUST allow warehouse employees to select a new bin location.
- **FR-004:** System MUST verify that the destination bin location has enough remaining capacity (cases).
- **FR-005:** System MUST prevent employees from moving more product cases than are available at the new location.
- **FR-006:** System MUST update the product's quantity at the new location after a successful transfer.
- **FR-007:** System MUST update the product's quantity at the destination location after a successful transfer.
- **FR-008:** System MUST record the date and time of the inventory location update.
- **FR-009:** System MUST prevent inventory transfers between different warehouses.
- **FR-010:** System MUST notify warehouse employees when an inventory transfer cannot be completed.

---

## Key Entities

- **Product:** Represents the products managed and stored within the warehouse. 
- **ProductLocation:** Tracks the quantity of each product stored at a particular warehouse location. 
- **WarehouseLocation:** Represents a physical storage location within a warehouse, including its aisle, shelf, bin, slot, and storage capacity. 

---

## Initial Data Model

### (Some) Data From Feature 4 — Product

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Product | ProductID | Integer | Primary Key, Unique Identifier, Required |
| Product | ProductName | String | Required |
| Product | CaseUPC | String | Required, Unique Barcode Identifier for the product case |

### (Some) Data From Feature 11 — Put Away Products

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| ProductLocation | ProductLocationID | Integer | Primary Key, Unique Identifier, Required |
| ProductLocation | ProductID | Integer | Foreign Key, Required, References Product |
| ProductLocation | LocationID | Integer | Foreign Key, Required, References WarehouseLocation |
| ProductLocation | Quantity | Integer | Required, Number of product cases stored at the location, Must be 0 or greater |
| ProductLocation | LastUpdated | DateTime | Records the last location update |

### Combined Data From Features 11 and 12 — WarehouseLocation

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| WarehouseLocation | LocationID | Integer | Primary Key, Unique Identifier, Required |
| WarehouseLocation | WarehouseID | Integer | Foreign Key, Required, References Warehouse |
| WarehouseLocation | Aisle | String | Required, Identifies the warehouse aisle |
| WarehouseLocation | Shelf | String | Optional, Identifies the shelf |
| WarehouseLocation | Bin | String | Required, Identifies the general storage area |
| WarehouseLocation | Slot | String | Required, Identifies the specific storage position |
| WarehouseLocation | Capacity | Integer | Required, Maximum quantity of cases the location can hold, Must be greater than 0 |


---

## Gherkin AC

### US-13.1: Move Products to a Bin Location

#### Scenario: Successfully move products to an available bin location (happy path)

- **Given** a product needs to be stored in the warehouse
- **And** an available bin location has sufficient capacity
- **When** a warehouse employee assigns the product cases to the bin location
- **Then** the system stores the product at the selected bin location
- **And** the system records the quantity of product cases stored there

#### Scenario: Destination bin location does not have capacity (failure / edge case)

- **Given** a product needs to be stored in the warehouse
- **And** the selected bin location does not have enough capacity
- **When** a warehouse employee attempts to assign the product cases to that location
- **Then** the system prevents the assignment
- **And** the system throws an error to the employee that the bin location does not have sufficient capacity

### US-13.2: Transfer Products Between Bin Locations

#### Scenario: Successfully transfer products between bin locations (happy path)

- **Given** product cases are stored at a source bin location
- **And** the destination bin location has sufficient capacity
- **When** a warehouse employee transfers a specified quantity of product cases
- **Then** the system subtracts the transferred quantity from the source bin location
- **And** the system adds the transferred quantity to the destination bin location

#### Scenario: Attempt to transfer more cases than are available (failure / edge case)

- **Given** product cases are stored at a source bin location
- **When** a warehouse employee attempts to transfer more cases than are available
- **Then** the system prevents the transfer
- **And** the system throws an error to the employee that there is insufficient inventory at the new location

### US-13.3: Update Inventory Records

#### Scenario: Successfully update inventory records after a transfer (happy path)

- **Given** a product transfer between bin locations has been completed
- **When** the system updates the inventory records
- **Then** the system reflects the updated product quantities at both locations
- **And** the system records the date and time of the update

#### Scenario: Inventory records cannot be updated (failure / edge case)

- **Given** a product transfer has been initiated
- **When** the system fails to update the inventory records
- **Then** the system cancels the transfer
- **And** the system keeps the original inventory quantities at both locations
- **And** the system throws an error to the employee that the transfer could not be completed

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Authorized Warehouse Employees can view product locations and inventory quantities within their assigned warehouse. |
| **Write scope** | Authorized Warehouse Employees can initiate product moves and transfers between locations within their assigned warehouse. |
| **Create scope** | Authorized Warehouse Employees can create a ProductLocation record when moving products to a destination location that does not already have a record for that product. |
| **Access restrictions** | Employees can only move products within warehouses they are authorized to access. The system MUST prevent transfers between different warehouses, transfers exceeding available source quantities, and transfers exceeding destination capacity. |
| **UI scope** | Employees can view the selected product, its current storage locations, available quantities, destination locations, and destination capacity. |
| **Implementation** | Warehouse authorization, quantity validation, capacity validation, and inventory updates MUST be enforced by the backend API. Source and destination inventory records MUST be updated within a single database transaction to prevent incomplete transfers. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| GET | `/api/products/search` | Yes | Search for products by ProductID, ProductName, or CaseUPC. |
| GET | `/api/products/:productId/locations` | Yes | Retrieve the product's current storage locations and quantities within the employee's authorized warehouse. |
| GET | `/api/warehouses/:warehouseId/locations/available` | Yes | Retrieve destination locations with sufficient remaining capacity for the requested quantity. |
| POST | `/api/inventory/moves` | Yes | Move product cases to a destination location or transfer cases between existing locations. |

**Request Parameters:**

For searching available destination locations:

```text
GET /api/warehouses/1/locations/available?productId=25&quantity=10
```

- `productId`: Product being moved.
- `quantity`: Number of product cases to be stored.
- `bin`: Optional bin filter.
- `slot`: Optional slot filter.

**Request Body:**

```json
{
  "productId": 25,
  "sourceLocationId": 10,
  "destinationLocationId": 15,
  "quantity": 10
}
```

- `productId`: Product being moved.
- `sourceLocationId`: Current location of the product. Optional when initially assigning products that have not yet been assigned to a location.
- `destinationLocationId`: New location receiving the product cases.
- `quantity`: Number of product cases being moved. Must be greater than zero.

**Response:**

```json
{
  "message": "Product transfer completed successfully.",
  "productId": 25,
  "sourceLocationId": 10,
  "destinationLocationId": 15,
  "quantityMoved": 10,
  "sourceRemainingQuantity": 20,
  "destinationUpdatedQuantity": 40,
  "lastUpdated": "2026-11-28T21:00:00"
}
```

**Processing Rules:**

- The system MUST verify that the product and both locations exist.
- The system MUST verify that the source and destination locations belong to the same warehouse.
- The system MUST verify that the source location contains enough product cases to complete the transfer.
- The system MUST verify that the destination location has enough remaining capacity.
- The system MUST subtract the transferred quantity from the source ProductLocation record.
- The system MUST add the transferred quantity to the destination ProductLocation record.
- If the source quantity reaches zero, the system MAY retain the record with a quantity of zero.
- The system MUST update the LastUpdated timestamp for affected ProductLocation records.
- Both inventory updates MUST succeed together. If either update fails, the system MUST roll back the entire transaction.
- The system MUST prevent transfers where the source and destination locations are identical.

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Invalid product, location, or transfer quantity. |
| 401 | User is unauthenticated. |
| 403 | User is not authorized to access the selected warehouse. |
| 404 | Product, source location, or destination location cannot be found. |
| 409 | Insufficient source quantity, insufficient destination capacity, locations belong to different warehouses, or transfer cannot be completed. |

## Screen Requirements

### [View: Move Products] — Route: `/inventory/move`

- **Purpose:** Allows authorized Warehouse Employees to move product cases into a storage location or transfer existing product cases between locations within the same warehouse.
- **Display:**
  - Product ID
  - Product Name
  - Case UPC
  - Warehouse ID
  - Current Location ID
  - Current Aisle, Shelf, Bin, and Slot
  - Available Product Quantity
  - Destination Location ID
  - Destination Aisle, Shelf, Bin, and Slot
  - Destination Maximum Capacity
  - Destination Remaining Capacity
- **Primary actions:**
  - Search Products
  - View Current Locations
  - Select Source Location
  - Select Destination Location
  - Check Destination Capacity
  - Move Products
  - Confirm Transfer
- **Input fields:**
  - Product search
  - Source location selection
  - Destination location selection
  - Quantity of product cases to move
  - Optional bin and slot filters
- **Dialogs:**
  - Confirmation dialog before completing a product transfer.
  - Warning when the requested quantity exceeds the available source quantity.
  - Warning when the destination location does not have sufficient remaining capacity.
  - Notification when a transfer cannot be completed.
  - Notification when a transfer is completed successfully.
- **Empty state:** "No product locations or suitable destination locations are available."
- **Loading state:** Display a loading indicator while retrieving product locations, checking destination capacity, and processing transfers.
- **Error state:** Display an error message identifying invalid transfer information, insufficient inventory, insufficient destination capacity, unauthorized warehouse access, or an unsuccessful transfer. Allow employees to correct the information and try again.

## Definition of Done

- [ ] Authorized Warehouse Employees can search for and select products.
- [ ] The system displays the selected product's current warehouse locations and quantities.
- [ ] Employees can select a destination location within their authorized warehouse.
- [ ] The system verifies that the destination location has sufficient remaining capacity.
- [ ] The system prevents employees from moving more product cases than are available at the source location.
- [ ] The system prevents transfers between different warehouses.
- [ ] The system prevents transfers to the same location from which the product is being moved.
- [ ] The system subtracts transferred quantities from the source ProductLocation record.
- [ ] The system adds transferred quantities to the destination ProductLocation record.
- [ ] The system creates a destination ProductLocation record when one does not already exist.
- [ ] The system updates the LastUpdated timestamp for affected inventory location records.
- [ ] The system updates source and destination inventory records within a single database transaction.
- [ ] The system rolls back the transfer if either inventory update fails.
- [ ] The system notifies employees when a transfer cannot be completed.
- [ ] The system prevents unauthorized access to locations outside an employee's assigned warehouse.
- [ ] API endpoints are implemented and tested.
- [ ] Screen requirements are implemented.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Validation and error handling are implemented.
- [ ] Relevant automated tests pass.

## Out of Scope

- Creating, editing, or deleting product information (Feature 4).
- Creating, editing, or deleting warehouse information (Feature 2).
- Maintaining general inventory information, minimum quantities, maximum quantities, and ordering information (Feature 3).
- Receiving supplier orders and recording damaged products (Feature 10).
- Assigning newly received products to their initial storage locations and recording put-away confirmations (Feature 11).
- Searching for empty bin locations and determining available bin capacity (Feature 12).
- Creating or submitting supplier orders (Features 7 and 9).
- Managing customer orders or customer information.
- Managing suppliers or supplier information.
- Managing delivery routes, trucks, or drivers.
- Automatically rearranging products or optimizing warehouse layouts.
- Transferring products between different warehouses.
- Managing employee accounts and permissions outside of warehouse access authorization.