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
- **FR-004:** System MUST display storage location information, including LocationID, WarehouseID, Aisle, Shelf, and Bin.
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
| ProductLocation | Quantity | Integer | Required, Must be 0 or greater. Represents the quantity of the product stored at this specific location. |
| ProductLocation | LastUpdated | DateTime | Required, Records the date and time the product's location or quantity was last updated. |
| ProductLocation | Confirmed | Boolean | Required, Indicates whether a Warehouse Employee has confirmed that the product was placed in its assigned location. Defaults to false. |
| ProductLocation | ConfirmedAt | DateTime | Optional, Records the date and time the product's storage location was confirmed. |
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
| **Read scope** | Authorized Warehouse Employees can view products and storage locations within their assigned warehouse. |
| **Write scope** | Authorized Warehouse Employees can update product storage locations, quantities, and location confirmation information within their assigned warehouse. |
| **Create scope** | Authorized Warehouse Employees can create ProductLocation records to assign products to storage locations. |
| **Access restrictions** | Employees cannot assign products to locations belonging to a different warehouse. Product quantities cannot be negative, and assigned products and storage locations must exist. |
| **UI scope** | Employees can view product information, available storage locations, assigned quantities, and current product locations for warehouses they are authorized to access. |
| **Implementation** | Access rules MUST be enforced by the backend API. The system MUST verify warehouse authorization and validate that the selected WarehouseLocation belongs to the selected warehouse before saving changes. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| GET | `/api/products/search` | Yes | Search for products using ProductID, SKU, ProductUPC, or CaseUPC. |
| GET | `/api/warehouses/:warehouseId/locations` | Yes | Retrieve available storage locations within a selected warehouse. |
| GET | `/api/products/:productId/locations` | Yes | Retrieve the storage locations and quantities currently assigned to a product. |
| POST | `/api/product-locations` | Yes | Assign a product to a storage location and record its quantity. |
| PUT | `/api/product-locations/:id` | Yes | Update a product's assigned storage location or quantity. |
| PUT | `/api/product-locations/:id/confirm` | Yes | Confirm that a product has been placed in its assigned storage location. |

**Request Body:**

```json
{
  "productId": 1,
  "locationId": 10,
  "quantity": 50
}
```

**Update Request Body:**

```json
{
  "locationId": 12,
  "quantity": 50
}
```

**Confirmation Request Body:**

```json
{
  "confirmed": true
}
```

**Response:**

```json
{
  "productLocationId": 1,
  "productId": 1,
  "productName": "Chocolate Chip Cookies",
  "sku": "SKU-008",
  "locationId": 10,
  "warehouseId": 1,
  "aisle": "A",
  "shelf": "2",
  "bin": "B-04",
  "quantity": 50,
  "lastUpdated": "2026-11-28T14:30:00",
  "confirmed": true,
  "confirmedAt": "2026-11-28T14:35:00"
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Invalid product, storage location, or negative quantity. |
| 401 | User is unauthenticated. |
| 403 | User is not authorized to access the selected warehouse. |
| 404 | Product, storage location, or ProductLocation record cannot be found. |
| 409 | Storage location does not belong to the selected warehouse or the assignment conflicts with existing data. |

## Screen Requirements

### [View: Put Away Products] — Route: `/inventory/put-away`

- **Purpose:** Allows authorized Warehouse Employees to search for products, view available warehouse storage locations, assign products to locations, confirm placement, and update product locations when products are moved.
- **Display:**
  - Product ID
  - Product Name
  - SKU
  - Product UPC
  - Case UPC
  - Description
  - Warehouse ID
  - Available storage locations
  - Aisle
  - Shelf
  - Bin
  - Current assigned quantity
  - Last updated date and time
  - Confirmation status
- **Primary actions:**
  - Search Product
  - View Product Locations
  - Assign Storage Location
  - Update Storage Location
  - Confirm Product Placement
  - Save Changes
- **Input fields:**
  - Product ID, SKU, Product UPC, or Case UPC search field
  - Warehouse selection
  - Storage Location selection
  - Quantity
- **Dialogs:**
  - Confirmation dialog before saving a new storage location assignment or moving a product.
  - Confirmation dialog when verifying that a product has been placed in its assigned location.
  - Error dialog when a product, storage location, or quantity is invalid.
- **Empty state:** "No products or storage locations found. Check the search information and try again."
- **Loading state:** Display a loading indicator while searching for products or retrieving available storage locations.
- **Error state:** Display an error message identifying invalid product information, unavailable storage locations, unauthorized warehouse access, or invalid quantities. Allow employees to correct the information before trying again.

## Definition of Done

- [ ] Authorized Warehouse Employees can search for products using ProductID, SKU, ProductUPC, or CaseUPC.
- [ ] The system displays the required product information.
- [ ] Employees can view available storage locations within an authorized warehouse.
- [ ] The system displays WarehouseID, Aisle, Shelf, and Bin for each storage location.
- [ ] Employees can assign products to designated storage locations.
- [ ] Employees can record the quantity of products placed in each storage location.
- [ ] The system records the date and time when a product's storage location is assigned or updated.
- [ ] Employees can confirm that a product has been placed in its assigned storage location.
- [ ] The system records the date and time of location confirmation.
- [ ] Employees can update a product's assigned storage location when the product is moved.
- [ ] Product quantities and storage locations remain accurate after assignments and moves.
- [ ] The system prevents negative product quantities.
- [ ] The system verifies that assigned storage locations belong to the selected warehouse.
- [ ] Invalid product or location information prevents changes from being saved.
- [ ] Unauthorized employees cannot access or modify storage locations outside their assigned warehouse.
- [ ] API endpoints are implemented and tested.
- [ ] Screen requirements are implemented.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Relevant automated tests pass.

## Out of Scope

- Creating, editing, or deleting product information (Feature 4).
- Creating, editing, or deleting warehouse information (Feature 2).
- Maintaining inventory records outside of product location and quantity assignments (Feature 3).
- Receiving supplier orders and recording damaged products (Feature 10).
- Creating or submitting supplier orders (Features 7 and 9).
- Managing customer orders or customer information.
- Managing suppliers or supplier information.
- Managing delivery routes, trucks, or drivers.
- Managing employee accounts and permissions outside of warehouse access authorization.
- Automated product picking, packing, or shipment processing.
- Automated warehouse layout optimization or storage location recommendations.