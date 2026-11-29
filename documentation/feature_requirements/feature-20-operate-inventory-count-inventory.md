# Feature: Count Inventory

**Feature ID:** 20  
**Branch pattern:** `feature-20-operate-inventory-count-inventory`  
**Status:** Draft  
**Created:** 2026-11-03  
**Input:** Count inventory by physically counting the current stock of each product in the warehouse and comparing the counted quantities against recorded inventory levels.
**Related:** feature-3-maintain-inventory, feature-4-maintain-product, feature-11-operate-supplier-put-away-products, feature-19-operate-inventory-initial-check-for-expected-inventory


---

## User Stories

### US-20.1: Count Inventory

**As a** Warehouse Employee  
**I want to** count the inventory of a warehouse  
**So that** I know the actual stock and can report any discrepancies.

---

## Functional Requirements


- **FR-001:** System MUST allow warehouse employees to begin an inventory count for a warehouse.
- **FR-002:** System MUST display the products and warehouse locations included in the inventory count.
- **FR-003:** System MUST display the recorded quantity for each product location.
- **FR-004:** System MUST allow warehouse employees to enter the actual quantity physically counted for each product location.
- **FR-005:** System MUST record the date and time of the inventory count.
- **FR-006:** System MUST record the warehouse employee who performed the inventory count.
- **FR-007:** System MUST calculate the discrepancy between the counted quantity and the recorded quantity.
- **FR-008:** System MUST identify inventory counts where the counted quantity differs from the recorded quantity.
- **FR-009:** System MUST allow warehouse employees to add notes to an inventory count.
- **FR-010:** System MUST save the inventory count and its associated information.
- **FR-011:** System MUST throw an error to the warehouse employee if an inventory count cannot be recorded.

---

## Key Entities

- **Estimated Inventory:** Represents the calculated estimated range of inventory based on the quantity of products stored in the warehouse, measured in cases.
- **Recorded Inventory:** Represents the actual qauntity of inventory based on what the warehouse employee actually counted, measured in cases.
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

### New Data Feature 20 — Inventory Count

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| InventoryCount | InventoryCountID | Integer | Primary Key, Unique Identifier, Required |
| InventoryCount | ProductLocationID | Integer | Foreign Key, Required, References ProductLocation |
| InventoryCount | CountedQuantity | Integer | Required, Actual number of product cases physically counted, Must be 0 or greater |
| InventoryCount | RecordedQuantity | Integer | Required, Quantity recorded in ProductLocation at the time of the count |
| InventoryCount | Discrepancy | Integer | Required, Difference between CountedQuantity and RecordedQuantity |
| InventoryCount | CountDate | DateTime | Required, Records when the inventory was counted |
| InventoryCount | CountedBy | Integer | Foreign Key, Required, Identifies the warehouse employee who performed the count |
| InventoryCount | Notes | String | Optional, Additional information about the inventory count or discrepancy |

---

## Gherkin AC

### US-20.1: Count Inventory

#### Scenario: Successful Count (happy path)

- **Given** that inventory needs to be counted
- **When** a warehouse employee physically counts the inventory
- **Then** the system allows the employee to enter the counted quantity
- **And** the system compares the counted quantity to the recorded quantity
- **And** the system calculates and displays any inventory discrepancy

#### Scenario: Cannot Count (failure / edge case)

- **Given** that inventory needs to be counted
- **When** a warehouse employee attempts to enter the counted quantity
- **Then** the system prevents the count from being recorded
- **And** the system displays an error explaining why the count cannot be recorded and how to proceed

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Warehouse Employees can view inventory count information for their assigned warehouse. |
| **Write scope** | Warehouse Employees can enter counted quantities, notes, and associated inventory count information for their assigned warehouse. |
| **Create scope** | Warehouse Employees can create inventory count records for ProductLocations within their assigned warehouse. |
| **Access restrictions** | Warehouse Employees can only count ProductLocations belonging to their assigned warehouse. ProductLocations from other warehouses must not be included. |
| **UI scope** | Warehouse Employees can view products, warehouse locations, recorded quantities, counted quantities, discrepancies, count information, and notes for inventory counts within their assigned warehouse. |
| **Implementation** | Enforce warehouse access through backend API authorization and verify that each ProductLocation belongs to the employee's assigned warehouse through its associated WarehouseLocation. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| GET | `/api/warehouses/:warehouseId/inventory-count` | Yes | Retrieve products, warehouse locations, and recorded inventory quantities included in the inventory count for the selected warehouse. |
| POST | `/api/inventory-counts` | Yes | Create and save an inventory count for a ProductLocation, including the counted quantity, recorded quantity, discrepancy, count date, employee, and notes. |

**Request Body:**

```json
{
  "productLocationId": 1,
  "countedQuantity": 45,
  "notes": "Everythings good bruh"
}
```

**Response:**

```json
{
  "inventoryCountId": 1,
  "productLocationId": 1,
  "countedQuantity": 45,
  "recordedQuantity": 50,
  "discrepancy": -5,
  "countDate": "2026-11-28T14:30:00",
  "countedBy": 12,
  "notes": "Everythings good bruh."
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Invalid counted quantity or inventory count information. |
| 401 | Unauthenticated. |
| 403 | Warehouse Employee is not authorized to count inventory for the selected warehouse. |
| 404 | ProductLocation or warehouse not found. |
| 500 | Inventory count could not be recorded. |

## Screen Requirements

### [View: Inventory Count] — Route: `/inventory/count`

- **Purpose:** Allows Warehouse Employees to physically count inventory and compare counted quantities against recorded quantities.
- **Display:** Product name, warehouse location, recorded quantity, counted quantity, discrepancy, count date, employee, and notes.
- **Primary actions:** Begin Inventory Count, Enter Counted Quantity, Add Notes, and Save Inventory Count.
- **Input fields:** Counted Quantity and Notes.
- **Dialogs:** Confirmation dialog before saving an inventory count.
- **Empty state:** "No inventory locations are available to count."
- **Loading state:** Display a loading indicator while inventory locations and recorded quantities are retrieved or while a count is being saved.
- **Error state:** Display an error when inventory information cannot be retrieved or an inventory count cannot be recorded.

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

- Modifying the recorded `ProductLocation.Quantity` directly.
- Creating or updating products.
- Creating or updating warehouse locations.
- Estimating inventory ranges (Feature 19).
- Putting away products.
- Moving products between locations.
- Receiving supplier orders.
- Automatically reconciling inventory discrepancies.