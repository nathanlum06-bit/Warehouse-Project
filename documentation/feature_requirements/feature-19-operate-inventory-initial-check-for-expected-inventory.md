# Feature: Initial Check for Expected Inventory

**Feature ID:** 19
**Branch pattern:** `feature-19-operate-inventory-initial-check-for-expected-inventory`  
**Status:** Draft  
**Created:** 2026-11-03  
**Input:** Check expected inventory against recorded inventory quantities before beginning a more in depth process 
**Related:** feature-3-maintain-inventory, feature-4-maintain-product, feature-11-operate-supplier-put-away-products

---

## User Stories

### US-19.1: Estimate Inventory

**As a** Warehouse Employee  
**I want to** estimate the inventory of a warehouse  
**So that** I can get a general range of the warehouse's current inventory.

---

## Functional Requirements

- **FR-001:** System MUST allow warehouse employees to request an inventory estimate for a warehouse.
- **FR-002:** System MUST calculate the estimated inventory using the quantities of products stored in the warehouse.
- **FR-003:** System MUST include product quantities from all applicable warehouse locations when calculating the inventory estimate.
- **FR-004:** System MUST exclude warehouse locations that do not belong to the selected warehouse.
- **FR-005:** System MUST display the estimated inventory as a general range rather than an exact inventory count.
- **FR-006:** System MUST throw an error to the warehouse employee if an inventory estimate cannot be calculated.

---

## Key Entities

- **Estimated Inventory:** Represents the calculated estimated range of inventory based on the quantity of products stored in the warehouse, measured in cases.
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

### US-19.1: Estimate Inventory

#### Scenario: Successful Estimate (happy path)

- **Given** that inventory needs to be checked
- **When** a warehouse employee requests an inventory estimate
- **Then** the system calculates the estimated inventory
- **And** the system displays the estimated inventory range to the warehouse employee

#### Scenario: Cannot Estimate (failure / edge case)

- **Given** that inventory needs to be checked
- **When** a warehouse employee requests an inventory estimate
- **Then** the system cannot calculate the estimated inventory
- **And** the system displays an error explaining the issue and how the warehouse employee should respond

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Warehouse Employees can view inventory estimates for products stored in their assigned warehouse. |
| **Write scope** | None |
| **Create scope** | None |
| **Access restrictions** | Warehouse Employees can only request estimates for warehouses they are authorized to access. Product quantities from locations belonging to other warehouses must be excluded. |
| **UI scope** | Warehouse Employees can select an authorized warehouse and view the estimated inventory range for each product stored in that warehouse. |
| **Implementation** | Enforce warehouse access permissions through backend API authorization and include ProductLocation quantities only when their associated WarehouseLocation belongs to the selected warehouse. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| GET | `/api/warehouses/:warehouseId/inventory-estimate` | Yes | Calculate and retrieve estimated inventory ranges for the products stored in the selected warehouse. |

**Request Body:**

None

**Response:**

```json
{
  "warehouseId": 1,
  "products": [
    {
      "productId": 25,
      "productName": "Pringles",
      "estimatedInventory": {
        "minimum": 40,
        "maximum": 50
      }
    },
    {
      "productId": 26,
      "productName": "Cheetos",
      "estimatedInventory": {
        "minimum": 20,
        "maximum": 30
      }
    }
  ]
}
```

The estimated inventory range represents the estimated total stock for each product across all applicable locations within the selected warehouse.

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Invalid warehouse request or inventory estimate cannot be calculated. |
| 401 | Unauthenticated. |
| 403 | Warehouse Employee is not authorized to access the selected warehouse. |
| 404 | Selected warehouse not found. |
| 500 | Inventory estimate could not be calculated. |

## Screen Requirements

### [View: Inventory Estimate] — Route: `/inventory/estimate`

- **Purpose:** Allows Warehouse Employees to request and view estimated inventory ranges for products in an authorized warehouse.
- **Display:** Selected warehouse, product name, and estimated inventory range for each product. The estimate represents the total stock for that product across the warehouse's applicable locations.
- **Primary actions:** Request Inventory Estimate.
- **Input fields:** Warehouse.
- **Dialogs:** None 
- **Empty state:** "No product inventory estimates are currently available."
- **Loading state:** Display a loading indicator while the inventory estimates are being calculated.
- **Error state:** Display an error when the inventory estimates cannot be calculated or the employee is not authorized to access the selected warehouse.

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

- Modifying inventory quantities.
- Creating or updating ProductLocation records.
- Maintaining products or warehouse locations.
- Performing a detailed inventory count.
- Exact inventory counting or reconciliation.
- Moving or putting away products.
- Inventory receiving or fulfillment processes.