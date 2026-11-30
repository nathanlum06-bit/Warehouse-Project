# Feature: Product Maintenance

**Feature ID:** 4

**Branch pattern:** `feature/feature-4-maintain-product`

**Status:** Draft

**Created:** 2026-09-26

**Input:** Maintain specific information on an individual product - Add, Update, Delete - including Product ID, Product Name, SKU, Product UPC, Case UPC, Price, Supplier ID, Description

**Depends On:** feature-5-maintain-supplier
**Related:** feature-3-maintain-inventory, feature-6-maintain-customer

---

## User Stories

### US-4.1: Add Product

**As a** Company Admin

**I want to** add a new product that the company wants to sell

**So that** the company can sell the product to its customers

### US-4.2: Update Product Information

**As a** Company Admin

**I want to** update information about a product

**So that** the company can maintain accurate information about its products

### US-4.3: Delete Product

**As a** Company Admin

**I want to** delete a product that is no longer needed

**So that** the company can maintain accurate information about its products

---

## Functional Requirements (Rules)

- **FR-001:** System MUST maintain information for each specific product
- **FR-002:** System MUST allow an authorized admin to add, update, delete information about each product
- **FR-003:** Product MUST include Product ID, Product Name, SKU, Product UPC, Case UPC, Price, Supplier ID, Description, ExpirationDate
- **FR-004:** System MUST save information about each product
- **FR-005:** System MUST display product information
- **FR-006:** System MUST check that the information is correct and acceptable before allowing it to be saved (Validation)
- **FR-007:** System MUST only allow authorized users to maintain product information 
- **FR-008:** System MUST display error messages if required input fields are invalid or empty 
- **FR-009:** System MUST prevent a product from being deleted while an inventory record is tied to it
- **FR-010:** System MUST provide confirmation before deleting a product
---

## Key Entities

- **Inventory Record:** Represents the quantity and storage information for a specific product at a specific warehouse.

- **Product:** Represents a specific product that the company sells. Includes Product ID, Product Name, SKU, Product UPC, Case UPC, Price, Supplier ID, and Description
  - **SKU:** A company-assigned identifier used to track and manage a specific product internally
  - **Product UPC:** A standardized barcode identifier for an individual product
  - **Case UPC:** A standardized barcode identifier for a case containing the product

- **Supplier:** Represents a company or business that provides the product to our warehouse company.

---

## Initial Data Model

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Product | ProductID | Integer | Primary Key, Unique Identifier, Required |
| Product | ProductName | String | Required |
| Product | SKU | String | Required, Unique Identifier |
| Product | ProductUPC | String | Required, Unique Barcode Identifier |
| Product | CaseUPC | String | Required, Unique Barcode Identifier for the product case |
| Product | Price | Decimal | Required, Must be 0 or greater |
| Product | SupplierID | Integer | Foreign Key, Required |
| Product | Description | String | Optional |
| Product | ExpirationDate | Date | Required, Date the product expires |

### Associations

- **Product &rarr; Inventory:** A product can have multiple inventory records, and each inventory record tracks the product's quantity, storage location, and inventory levels at each warehouse.

- **Supplier &rarr; Product**: A supplier can provide multiple products, and each product is associated with a supplier through Supplier ID
---
## Gherkin Acceptance Criteria

### US-4.1: Add Product

#### Scenario: Add new product information (happy path)

- **Given** a product is now being sold by the company
- **And** the user is an authorized Company Admin
- **When** the Admin enters the new product information
- **And** submits the new product information
- **Then** the system validates the information
- **And** the system saves the product information
- **And** the system displays the new product  information

#### Scenario: Add invalid product information (failure / edge)

- **Given** a product is now being sold by the company
- **And** the user is an authorized Company Admin
- **When** the Admin enters invalid product information
- **And** submits the invalid product information
- **Then** the system displays an error message
- **And** the invalid information is not saved
- **And** the system requires the user to correct the invalid information before submitting again


### US-4.2: Update Product

#### Scenario: Update product information (happy path)

- **Given** existing product information is outdated or needs to be changed
- **And** the user is an authorized Company Admin
- **When** the Admin changes the existing product information
- **And** submits the changes
- **Then** the system validates the information
- **And** the system saves the updated product information
- **And** the system displays the updated product information

#### Scenario: Update product with invalid information (failure / edge)

- **Given** existing product information is outdated or needs to be changed
- **And** the user is an authorized Company Admin
- **When** the Admin enters invalid product information
- **And** submits the changes
- **Then** the system displays an error message
- **And** the invalid information is not saved
- **And** the system requires the user to correct the invalid information before submitting again

### US-4.3: Deleting Product 

#### Scenario: Delete Product Information (happy path)

- **Given** a product has no inventory record and is no longer needed
- **And** the user is an authorized Company Admin
- **When** the Admin selects the product to delete
- **And** confirms the deletion
- **Then** the system deletes the product
- **And** the product is no longer displayed in the system

#### Scenario: Cannot delete product with inventory record (failure / edge)

- **Given** an product has a inventory record
- **And** the user is an authorized Company Admin
- **When** the Admin attempts to delete the product
- **Then** the system displays an error message
- **And** the product is not deleted

--- 

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Authorized Company Admins can view product information for the company. |
| **Write scope** | Authorized Company Admins can update existing product information. |
| **Create scope** | Authorized Company Admins can create new product records for the company. |
| **Access restrictions** | Only authenticated and authorized Company Admins can create, update, or delete product information. Product records must be associated with a valid Supplier ID. |
| **UI scope** | Company Admins can view and maintain all product information defined by FR-003, including Product ID, Product Name, SKU, Product UPC, Case UPC, Price, Supplier ID, and Description. |
| **Implementation** | Authorization must be enforced by the backend/API before allowing product information to be created, updated, or deleted. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/products` | Yes | Retrieve product information for the company. |
| `GET` | `/api/products/:id` | Yes | Retrieve information for a specific product. |
| `POST` | `/api/products` | Yes | Create a new product. |
| `PUT` | `/api/products/:id` | Yes | Update an existing product. |
| `DELETE` | `/api/products/:id` | Yes | Delete a product when no inventory record is tied to it. |

**Request Body:**

```json
{
  "productName": "Kettle Chips",
  "sku": "SKU-234",
  "productUPC": "012345678901",
  "caseUPC": "012345678902",
  "price": 3.99,
  "supplierId": 123,
  "description": "Kettle Cooked Potato Chips"
}

**Response:**

```json
{
  "productId": 1,
  "productName": "Kettle Chips",
  "sku": "SKU-234",
  "productUPC": "012345678901",
  "caseUPC": "012345678902",
  "price": 3.99,
  "supplierId": 123,
  "description": "Kettle Cooked Potato Chips"
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Required information is missing or product information is invalid. |
| 401 | User is not authenticated. |
| 403 | User is authenticated but is not authorized as a Company Admin. |
| 404 | Product or supplier does not exist. |
| 409 | Product cannot be deleted because an inventory record is tied to it. |

## Screen Requirements

### [View: Product Maintenance] — Route: `/products`

- **Purpose:** Allows an authorized Company Admin to view, create, update, and delete product information.
- **Display:** Product ID, Product Name, SKU, Product UPC, Case UPC, Price, Supplier ID, and Description.
- **Primary actions:** **Add Product**, **Edit Product**, and **Delete Product**.
- **Input fields:** Product Name, SKU, Product UPC, Case UPC, Price, Supplier ID, and Description.
- **Dialogs:** Confirmation dialog before deleting a product.
- **Empty state:** "No products have been added."
- **Loading state:** Display a loading indicator while product information is being retrieved, saved, or deleted.
- **Error state:** Display an error message when product information is invalid, cannot be saved, or cannot be deleted because an inventory record is tied to the product.

## Definition of Done

- [ ] Authorized Company Admin can create a new product.
- [ ] Authorized Company Admin can view product information.
- [ ] Authorized Company Admin can update existing product information.
- [ ] Authorized Company Admin can delete a product when no inventory record is tied to it.
- [ ] Product deletion is prevented when an inventory record is tied to the product.
- [ ] Delete confirmation is required before deleting a product.
- [ ] Required product fields are validated before saving.
- [ ] Price cannot be negative.
- [ ] SKU is unique.
- [ ] Product UPC is unique.
- [ ] Case UPC is unique.
- [ ] Supplier ID must reference a valid supplier.
- [ ] Invalid product information is not saved.
- [ ] Appropriate error messages are displayed for invalid or empty required fields.
- [ ] Unauthorized users cannot create, update, or delete product information.
- [ ] API endpoints are implemented and tested.
- [ ] Product Maintenance screen is implemented.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Relevant automated tests pass.

## Out of Scope

- Managing supplier information.
- Managing inventory records or inventory quantities.
- Managing warehouse information.
- Managing customer information.
- Managing purchase orders.
- Managing product receiving.
- Managing product transfers between warehouses.
- Managing delivery routes or trucks.
- Managing employees or user accounts.
- Automatically changing product information based on inventory changes.
- Automatically creating products from supplier information.