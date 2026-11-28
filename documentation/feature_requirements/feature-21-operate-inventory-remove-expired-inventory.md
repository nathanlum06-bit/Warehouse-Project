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
