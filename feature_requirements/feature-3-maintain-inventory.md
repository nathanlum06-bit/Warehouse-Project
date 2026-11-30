# Feature: Inventory Maintenance

**Feature ID:** 3

**Branch pattern:** `feature/feature-3-maintain-inventory`

**Status:** Draft

**Created:** 2026-09-26

**Input:** Maintain specific information on inventory - Add, Update, Delete - including Inventory ID, Warehouse ID, Product ID, Bin, Slot, Case Quantity, Quantity, Minimum Inventory, Maximum Inventory, On Order, and Order Case

**Depends On:** feature-2-maintain-warehouse, feature-4-maintain-product

**Related:** 

---

## User Stories

### US-3.1: Add Information

**As a** Company Admin

**I want to** add new inventory records

**So that** the company can maintain accurate information about the products and quantities stored in its warehouses


### US-3.2: Update Information

**As a** Company Admin

**I want to** update information about each inventory record

**So that** the company can maintain accurate information about the products and quantities stored in its warehouses

### US-3.3: Delete Information

**As a** Company Admin

**I want to** delete inventory records that are no longer needed

**So that** the company can maintain accurate information about the products and quantities stored in its warehouses

---

## Functional Requirements (Rules)

- **FR-001:** System MUST maintain information for each inventory record
- **FR-002:** System MUST allow an authorized admin to add, update, delete information about each inventory record
- **FR-003:** Inventory MUST include: Inventory ID, Warehouse ID, Product ID, Bin, Slot, Case Quantity, Quantity, Minimum Inventory, Maximum Inventory, On Order, and Order Case
- **FR-004:** System MUST save information about each inventory record
- **FR-005:** System MUST display inventory record information
- **FR-006:** System MUST check that the information is correct and acceptable before allowing it to be saved (Validation)
- **FR-007:** System MUST only allow authorized users to maintain inventory record information 
- **FR-008:** System MUST display error messages if required input fields are invalid or empty 
- **FR-009:** System MUST prevent an inventory record from being deleted while its quantity or On Order amount is greater than 0.
- **FR-010:** System MUST provide confirmation before deleting an inventory record
---

## Key Entities

- **Inventory:** Represents the amount and location of a specific product stored at a specific warehouse. Includes Inventory ID, Warehouse ID, Product ID, Bin, Slot, Case Quantity, Quantity, Minimum Inventory, Maximum Inventory, On Order, and Order Case.

  - **Bin:** Identifies the general storage area where the product is located

  - **Slot:** Identifies the specific position within the bin where the product is stored

  - **Case Quantity:** Identifies how many individual units of the product are contained in one case

  - **Quantity:** Represents the current amount of the product in inventory

  - **Minimum Inventory:** Represents the minimum amount of the product that should normally be kept in inventory

  - **Maximum Inventory:** Represents the maximum amount of the product that should normally be kept in inventory

  - **On Order:** Represents the quantity of the product that has already been ordered from a supplier but has not yet been received
  
  - **Order Case:** Represents the number of cases normally ordered when restocking the product

- **Inventory Record:** Represents the quantity and storage information for a specific product at a specific warehouse.
---

## Initial Data Model

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Inventory | InventoryID | Integer | Primary Key, Unique Identifier, Required |
| Inventory | WarehouseID | Integer | Foreign Key, Required, Identifies the warehouse storing the inventory |
| Inventory | ProductID | Integer | Foreign Key, Required, Identifies the product being stored |
| Inventory | Bin | String | Required, Identifies the general storage area |
| Inventory | Slot | String | Required, Identifies the specific storage position |
| Inventory | CaseQuantity | Integer | Required, Number of individual units contained in one case, Must be 0 or greater |
| Inventory | Quantity | Integer | Required, Current inventory quantity, Must be 0 or greater|
| Inventory | MinimumInventory | Integer | Required, Minimum desired inventory level, Must be 0 or greater |
| Inventory | MaximumInventory | Integer | Required, Maximum desired inventory level, Must be 0 or greater |
| Inventory | OnOrder | Integer | Required, Quantity ordered from a supplier but not yet received, Must be 0 or greater |
| Inventory | OrderCase | Integer | Required, Number of cases normally ordered when restocking, Must be 0 or greater |

### Associations

- **Warehouse &rarr; Inventory:** A warehouse can have multiple inventory records, and each inventory record belongs to one warehouse

 - **Product &rarr; Inventory:** A product can have multiple inventory records, and each inventory record tracks the product's quantity, storage location, minimum inventory, maximum inventory, and ordering information at each warehouse.

---

## Gherkin Acceptance Criteria

### US-3.1: Add Inventory Record

#### Scenario: Add new inventory record (happy path)

- **Given** a product is available to be stored in a warehouse
- **And** the user is an authorized Company Admin
- **When** the Admin enters the new inventory record information
- **And** submits the new inventory record
- **Then** the system validates the information
- **And** the system saves the inventory record
- **And** the system displays the new inventory record information

#### Scenario: Add invalid inventory record (failure / edge)

- **Given** a product is available to be stored in a warehouse
- **And** the user is an authorized Company Admin
- **When** the Admin enters invalid inventory record information
- **And** submits the new inventory record
- **Then** the system displays an error message
- **And** the invalid information is not saved
- **And** the system requires the user to correct the invalid information before submitting again


### US-3.2: Update Inventory Record

#### Scenario: Update Inventory Record (happy path)

- **Given** inventory record information is outdated or needs to be changed
- **And** the user is an authorized Company Admin
- **When** the Admin changes the existing inventory record information
- **And** submits the changes
- **Then** the system validates the information
- **And** the system saves the updated inventory record information
- **And** the system displays the updated inventory record information

#### Scenario: Update Inventory Record with Invalid Information (failure / edge)

- **Given** inventory record information is outdated or needs to be changed
- **And** the user is an authorized Company Admin
- **When** the Admin enters invalid inventory record information
- **And** submits the changes
- **Then** the system displays an error message
- **And** the invalid information is not saved
- **And** the system requires the user to correct the invalid information before submitting again

### US-3.3: Deleting Inventory Record Information

#### Scenario: Delete Inventory Record Information (happy path)

- **Given** an inventory record has a quantity of 0 and is no longer needed
- **And** the user is an authorized Company Admin
- **When** the Admin selects the inventory record to delete
- **And** confirms the deletion
- **Then** the system deletes the inventory record
- **And** the inventory record is no longer displayed in the system

#### Scenario: Cannot delete inventory record with remaining stock (failure / edge)

- **Given** an inventory record has a quantity or on order greater than 0
- **And** the user is an authorized Company Admin
- **When** the Admin attempts to delete the inventory record
- **Then** the system displays an error message
- **And** the inventory record is not deleted

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Authorized Company Admins can view inventory records for the company's warehouses. |
| **Write scope** | Authorized Company Admins can update existing inventory records. |
| **Create scope** | Authorized Company Admins can create new inventory records for the company's warehouses. |
| **Access restrictions** | Only authenticated and authorized Company Admins can create, update, or delete inventory records. Inventory records must be associated with a warehouse belonging to the company identified by Company ID. |
| **UI scope** | Company Admins can view and maintain all inventory information defined by FR-003, including Inventory ID, Warehouse ID, Product ID, Bin, Slot, Case Quantity, Quantity, Minimum Inventory, Maximum Inventory, On Order, and Order Case. |
| **Implementation** | Authorization must be enforced by the backend/API before allowing inventory information to be created, updated, or deleted. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/inventory` | Yes | Retrieve inventory records for the company's warehouses. |
| `GET` | `/api/inventory/:id` | Yes | Retrieve information for a specific inventory record. |
| `POST` | `/api/inventory` | Yes | Create a new inventory record. |
| `PUT` | `/api/inventory/:id` | Yes | Update an existing inventory record. |
| `DELETE` | `/api/inventory/:id` | Yes | Delete an inventory record when its Quantity and On Order values are both 0. |

**Request Body:**

```json
{
  "warehouseId": 1,
  "productId": 1,
  "bin": "A01",
  "slot": "01",
  "caseQuantity": 12,
  "quantity": 100,
  "minimumInventory": 25,
  "maximumInventory": 200,
  "onOrder": 0,
  "orderCase": 10
}

**Response:**

```json
{
  "inventoryId": 1,
  "warehouseId": 1,
  "productId": 1,
  "bin": "A01",
  "slot": "01",
  "caseQuantity": 12,
  "quantity": 100,
  "minimumInventory": 25,
  "maximumInventory": 200,
  "onOrder": 0,
  "orderCase": 10
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Required information is missing or inventory information is invalid. |
| 401 | User is not authenticated. |
| 403 | User is authenticated but is not authorized as a Company Admin. |
| 404 | Inventory record, warehouse, or product does not exist. |
| 409 | Inventory record cannot be deleted because Quantity or On Order is greater than 0. |

## Screen Requirements

### [View: Inventory Maintenance] — Route: `/inventory`

- **Purpose:** Allows an authorized Company Admin to view, create, update, and delete inventory records.
- **Display:** Inventory ID, Warehouse ID, Product ID, Bin, Slot, Case Quantity, Quantity, Minimum Inventory, Maximum Inventory, On Order, and Order Case.
- **Primary actions:** **Add Inventory**, **Edit Inventory**, and **Delete Inventory**.
- **Input fields:** Warehouse ID, Product ID, Bin, Slot, Case Quantity, Quantity, Minimum Inventory, Maximum Inventory, On Order, and Order Case.
- **Dialogs:** Confirmation dialog before deleting an inventory record.
- **Empty state:** "No inventory records have been added."
- **Loading state:** Display a loading indicator while inventory information is being retrieved, saved, or deleted.
- **Error state:** Display an error message when inventory information is invalid, cannot be saved, or cannot be deleted because Quantity or On Order is greater than 0.

## Definition of Done

- [ ] Authorized Company Admin can create a new inventory record.
- [ ] Authorized Company Admin can view inventory information.
- [ ] Authorized Company Admin can update existing inventory information.
- [ ] Authorized Company Admin can delete an inventory record when Quantity and On Order are both 0.
- [ ] Inventory record deletion is prevented when Quantity or On Order is greater than 0.
- [ ] Delete confirmation is required before deleting an inventory record.
- [ ] Required fields are validated before saving.
- [ ] Case Quantity, Quantity, Minimum Inventory, Maximum Inventory, On Order, and Order Case cannot be negative.
- [ ] Invalid inventory information is not saved.
- [ ] Appropriate error messages are displayed for invalid input.
- [ ] Unauthorized users cannot create, update, or delete inventory information.
- [ ] API endpoints are implemented and tested.
- [ ] Inventory Maintenance screen is implemented.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Relevant automated tests pass.

## Out of Scope

- Managing warehouse information.
- Managing product information.
- Managing suppliers.
- Managing purchase orders.
- Managing inventory receiving.
- Managing inventory transfers between warehouses.
- Managing delivery routes or trucks.
- Managing employees or user accounts.
- Automatically changing inventory quantities based on future orders or deliveries.
- Automatically generating restocking orders based on Minimum Inventory or Maximum Inventory.