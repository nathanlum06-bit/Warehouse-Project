# Feature: Put Away Products 

**Feature ID:** 11 
**Branch pattern:** `feature-11-operate-supplier-put-away-products`  
**Status:** Draft  
**Created:** 2026-11-03
**Input:** After you recieve an order from a supplier, put away products in their respective spot
**Related:** feature-4-maintain-product

---

## User Stories

### US-11.1: Assign Products to Storage Locations

**As a** Warehouse Employee  
**I want to** put away products in their designated storage locations  
**So that** the warehouse remains organized and products can be easily picked.

### US-11.2: Verify Storage Location

**As a** Warehouse Employee  
**I want to** confirm where a product is being stored  
**So that** the system maintains accurate product location information.

### US-11.3: Update Storage Location of Product

**As a** Warehouse Employee  
**I want to** update a product's assigned storage location  
**So that** the system reflects the product's current location.

---

## Functional Requirements

- **FR-001:** System MUST allow authorized warehouse employees to search for products using ProductID, SKU, ProductUPC, or CaseUPC.
- **FR-002:** System MUST display product information, including ProductName, SKU, ProductUPC, CaseUPC, and Description.
- **FR-003:** System MUST allow warehouse employees to view available storage locations within a warehouse.
- **FR-004:** System MUST display storage location information, including WarehouseID, Aisle, Shelf, and Bin.
- **FR-005:** System MUST allow warehouse employees to assign a product to a designated storage location.
- **FR-006:** System MUST allow warehouse employees to record the quantity of products placed in a storage location.
- **FR-007:** System MUST record the date and time when a product's storage location is assigned or updated.
- **FR-008:** System MUST allow warehouse employees to confirm that a product has been placed in its assigned storage location.
- **FR-009:** System MUST allow warehouse employees to update a product's assigned storage location when the product is moved.
- **FR-010:** System MUST maintain accurate product quantities and storage locations when products are assigned or moved.
- **FR-011:** System MUST validate that product quantities are not negative.
- **FR-012:** System MUST ensure that assigned storage locations belong to the selected warehouse.

---

## Key Entities

- **Product:** Represents the product being stored. Contains identifying information such as ProductID, ProductName, SKU, ProductUPC, and CaseUPC. |
- **ProductLocation:** Connects a product to a storage location and tracks the quantity stored there. |
- **WarehouseLocation:** Represents a physical storage location within a warehouse, identified by WarehouseID, Aisle, Shelf, and Bin. |
- **Warehouse:** Represents the warehouse where products are stored and identifies which warehouse a storage location belongs to. |

---

## Initial Data Model

### (Some) Data From Feature 4 — Product 

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Product | ProductID | Integer | Primary Key, Unique Identifier, Required |
| Product | ProductName | String | Required |
| Product | SKU | String | Required, Unique Identifier |
| Product | ProductUPC | String | Required, Unique Barcode Identifier |
| Product | CaseUPC | String | Required, Unique Barcode Identifier for the product case |
| Product | Description | String | Optional |

## New Data — Put-Away Products

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| ProductLocation | ProductLocationID | Integer | Primary Key, Unique Identifier, Required |
| ProductLocation | ProductID | Integer | Foreign Key, Required, References Product |
| ProductLocation | LocationID | Integer | Foreign Key, Required, References WarehouseLocation |
| ProductLocation | Quantity | Integer | Required, Must be 0 or greater |
| ProductLocation | LastUpdated | DateTime | Records the last location update |
| WarehouseLocation | LocationID | Integer | Primary Key, Unique Identifier, Required |
| WarehouseLocation | WarehouseID | Integer | Foreign Key, Required, References Warehouse |
| WarehouseLocation | Aisle | String | Required, Identifies the warehouse aisle |
| WarehouseLocation | Shelf | String | Optional, Identifies the shelf |
| WarehouseLocation | Bin | String | Optional, Identifies the storage bin |

---

## Gherkin AC

### US-11.1: Assign Products to Storage Locations

#### Scenario: Put Away Product Successfully (Happy Path)

- **Given** a product has been received from a supplier
- **When** a warehouse employee assigns the product to a storage location
- **Then** the system requires the employee to record the product's assigned location and quantity
- **And** the system records the date and time of the location assignment
- **And** the product's location can be retrieved when needed for picking

#### Scenario: Put Away Product with Invalid Entries (Bad Path)

- **Given** a product has been received from a supplier
- **When** a warehouse employee assigns the product to a storage location
- **And** the employee enters an invalid location or quantity
- **Then** the system displays an error message explaining the invalid entry
- **And** the system prevents the changes from being saved
- **And** the system allows the employee to correct the information and try again

### US-11.2: Verify Storage Location

#### Scenario: Confirmation After Put Away (Happy Path)

- **Given** a product has been assigned to a storage location
- **When** a warehouse employee confirms the product's storage location
- **Then** the system records the confirmation
- **And** the system records the date and time of the location confirmation
- **And** the product's assigned location can be retrieved when needed for picking

#### Scenario: Confirmation Error After Put Away (Bad Path)

- **Given** a product has been assigned to a storage location
- **When** a warehouse employee attempts to confirm the product's storage location
- **And** the product's location information is missing or invalid
- **Then** the system displays an error message explaining the invalid issue
- **And** the system prevents the changes from being saved
- **And** the system allows the employee to correct the information and try again

### US-11.3: Update Storage Location of Product

#### Scenario: Moving a Product's Location (Happy Path)

- **Given** a product needs to be moved to a different storage location
- **When** a warehouse employee assigns the product to a new storage location
- **Then** the system requires the employee to record and confirm the product's new location
- **And** the system updates the product's assigned storage location
- **And** the system records the date and time of the location update
- **And** the product's new location can be retrieved when needed for picking

#### Scenario: Moving a Product's Location (Bad Path)

- **Given** a product needs to be moved to a different storage location
- **When** a warehouse employee attempts to assign the product to a storage location that does not exist
- **Then** the system displays an error message explaining the invalid location
- **And** the system prevents the changes from being saved
- **And** the system allows the employee to correct the information and try again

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
