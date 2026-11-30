# Feature: Remove Expired Inventory

**Feature ID:** 21  
**Branch pattern:** `feature-21-operate-inventory-remove-expired-inventory`  
**Status:** Draft  
**Created:** 2026-11-03  
**Input:** Identify expired products, remove them from available inventory, and record the quantities removed.
**Related:** feature-3-maintain-inventory, feature-4-maintain-product, feature-11-operate-supplier-put-away-products, feature-19-operate-inventory-initial-check-for-expected-inventory, feature-20-operate-inventory-count-inventory

---

## User Stories

### US-21.1: Remove Expired Inventory

**As a** Warehouse Employee  
**I want to** remove expired inventory from the warehouse  
**So that** the warehouse only contains in-date products and can report any discrepancies.


---

## Functional Requirements

- **FR-001:** System MUST allow warehouse employees to identify expired inventory at a warehouse location.
- **FR-002:** System MUST display the product and warehouse location associated with the expired inventory.
- **FR-003:** System MUST display the current quantity of the product stored at the warehouse location.
- **FR-004:** System MUST allow warehouse employees to enter the quantity of expired inventory being removed.
- **FR-005:** System MUST prevent warehouse employees from removing more inventory than the quantity currently recorded at the product location.
- **FR-006:** System MUST update the product location quantity after expired inventory is removed.
- **FR-007:** System MUST record the quantity of expired inventory removed.
- **FR-008:** System MUST record the date and time when the expired inventory was removed.
- **FR-009:** System MUST record the warehouse employee who removed the expired inventory.
- **FR-010:** System MUST allow warehouse employees to add notes about the expired inventory removal.
- **FR-011:** System MUST save the expired inventory removal record.
- **FR-012:** System MUST notify the warehouse employee if the expired inventory removal cannot be recorded.

---

## Key Entities

- **Estimated Inventory:** Represents the calculated estimated range of inventory based on the quantity of products stored in the warehouse, measured in cases.
- **Recorded Inventory:** Represents the actual qauntity of inventory based on what the warehouse employee actually counted, measured in cases.
- **Removed Inventory:** Represents the removed qauntity of inventory that was expired, measured in cases. 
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
| Product | ExpirationDate | Date | Required, Date the product expires |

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

### New Data Feature 21 — Remove Expired Inventory

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| ExpiredInventory | ExpiredInventoryID | Integer | Primary Key, Unique Identifier, Required |
| ExpiredInventory | ProductLocationID | Integer | Foreign Key, Required, References ProductLocation |
| ExpiredInventory | ExpiredQuantity | Integer | Required, Number of expired product cases removed, Must be 0 or greater |
| ExpiredInventory | RemovalDate | DateTime | Required, Records when the expired inventory was removed |
| ExpiredInventory | RemovedBy | Integer | Foreign Key, Required, Identifies the warehouse employee who removed the expired inventory |
| ExpiredInventory | Notes | String | Optional, Additional information about the expired inventory or its removal |

---

## Gherkin AC

### US-21.1: Remove Expired Inventory

#### Scenario: Successful Removal (happy path)

- **Given** that expired inventory is identified at a warehouse location
- **When** a warehouse employee enters the quantity of expired inventory to remove
- **Then** the system allows the employee to record the removal
- **And** the system updates the product location quantity
- **And** the system records the expired inventory removal

#### Scenario: Cannot Remove Expired Inventory (failure / edge case)

- **Given** that expired inventory is identified at a warehouse location
- **When** a warehouse employee attempts to remove more inventory than the recorded quantity
- **Then** the system prevents the removal from being recorded
- **And** the system displays an error explaining why the removal cannot be completed and how to proceed

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Warehouse Employees can view products, product locations, and expired inventory records for their assigned warehouse. |
| **Write scope** | Warehouse Employees can update product location quantities and create expired inventory removal records for their assigned warehouse. |
| **Create scope** | Warehouse Employees can create expired inventory removal records for ProductLocations within their assigned warehouse. |
| **Access restrictions** | Warehouse Employees can only remove expired inventory from ProductLocations belonging to their assigned warehouse. The quantity removed cannot exceed the quantity currently recorded at the ProductLocation. |
| **UI scope** | Warehouse Employees can view the product name, CaseUPC, expiration date, warehouse location, current quantity, expired quantity being removed, removal date, employee, and notes. |
| **Implementation** | Enforce warehouse access through backend API authorization and verify that each ProductLocation belongs to the employee's assigned warehouse through its associated WarehouseLocation. Identify expired products by comparing the Product ExpirationDate with the current date. Update the ProductLocation quantity and save the expired inventory removal record together. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| GET | `/api/warehouses/:warehouseId/expired-inventory` | Yes | Retrieve expired products and their product locations within the selected warehouse. |
| POST | `/api/expired-inventory` | Yes | Record the removal of expired inventory and update the associated ProductLocation quantity. |

**Request Body:**

```json
{
  "productLocationId": 67,
  "expiredQuantity": 5,
  "notes": "Expired product removed from storage."
}
```

**Response:**

```json
{
  "expiredInventoryId": 67,
  "productLocationId": 21,
  "productName": "Twinkies",
  "caseUPC": "012345678901",
  "expirationDate": "2026-11-22",
  "expiredQuantity": 5,
  "remainingQuantity": 45,
  "removalDate": "2026-11-22T15:30:00",
  "removedBy": 12,
  "notes": "Expired product removed from storage."
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Invalid expired quantity or removal information, or removal quantity exceeds the recorded ProductLocation quantity. |
| 401 | Unauthenticated. |
| 403 | Warehouse Employee is not authorized to remove inventory from the selected warehouse. |
| 404 | ProductLocation or warehouse not found. |
| 500 | Expired inventory removal could not be recorded. |

## Screen Requirements

### [View: Remove Expired Inventory] — Route: `/inventory/remove-expired`

- **Purpose:** Allows Warehouse Employees to identify expired inventory and record its removal from a warehouse location.
- **Display:** Product name, CaseUPC, expiration date, warehouse location, current recorded quantity, expired quantity to be removed, removal date, employee, and notes.
- **Primary actions:** Identify Expired Inventory, Enter Removal Quantity, Add Notes, and Remove Expired Inventory.
- **Input fields:** Expired Quantity and Notes.
- **Dialogs:** Confirmation dialog before removing expired inventory.
- **Empty state:** "No expired inventory is currently identified."
- **Loading state:** Display a loading indicator while expired inventory is retrieved or the removal is being saved.
- **Error state:** Display an error when expired inventory cannot be retrieved or the expired inventory removal cannot be recorded.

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

- Creating or updating products.
- Creating or updating warehouse locations.
- Inventory counting (Feature 20).
- Inventory estimation (Feature 19).
- Putting away products.
- Moving products between warehouse locations.
- Receiving supplier orders.
- Customer order fulfillment.
- Modifying product expiration dates.
- Automatically modifying inventory outside of expired inventory removal.