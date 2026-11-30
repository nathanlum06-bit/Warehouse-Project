# Feature: Pick Customer Order

**Feature ID:** 16 
**Branch pattern:** `feature-16-operate-customer-pick-order`  
**Status:** Draft  
**Created:** 2026-11-03  
**Input:** Picking products once they are found when fulfilling a customer's order
**Related:** feature-6-maintain-customer, feature-8-maintain-customer-order-form, feature-14-operate-customer-receive-order, feature-15-operate-customer-find-product


---

## User Stories

### US-16.1: Pick Products

**As a** Warehouse Employee
**I want to** pick the products and quantities requested in a customer order
**So that** I can fulfill the customer's order.

### US-16.2: Gather Products

**As a** Warehouse Employee
**I want to** gather all picked products for a customer order
**So that** I can organize the products for packaging.

### US-16.3: Package Products

**As a** Warehouse Employee
**I want to** package the gathered products
**So that** I can prepare the customer's order for shipment.

---

## Functional Requirements

- **FR-001:** System MUST allow warehouse employees to view customer orders and their requested products.
- **FR-002:** System MUST display the product name, SKU, and requested case quantity for each customer order line.
- **FR-003:** System MUST display the warehouse location, including the bin and slot, where each product is stored.
- **FR-004:** System MUST display the current inventory quantity of each product.
- **FR-005:** System MUST allow warehouse employees to pick products according to the quantities requested in a customer order.
- **FR-006:** System MUST prevent warehouse employees from picking more product cases than are available in inventory.
- **FR-007:** System MUST allow warehouse employees to gather the picked products associated with a customer order.
- **FR-008:** System MUST allow warehouse employees to prepare gathered products for packaging.
- **FR-009:** System MUST allow warehouse employees to package products associated with a customer order.

---

## Key Entities

- **Product:** Represents products stored and managed by the warehouse. Contains identifying information such as ProductID, ProductName, SKU, ProductUPC, and CaseUPC.

- **Inventory:** Tracks the current quantity / stock of each product stored in the warehouse, including its bin and slot location.

- **CustomerOrderLine:** One product within a customer order. Contains the product's SKU, description, cases, price, and product total. An order can contain multiple customer order lines.

- **Warehouse:** Represents a physical warehouse operated by the company. Includes Warehouse ID, Company ID, Warehouse Name, Address, Phone Number, Email, Operating Hours, Aisles, Capacity, and Forklift Count.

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

### (Some) Data From Feature 4 — Product

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| Product | ProductID | Integer | Primary Key, Unique Identifier, Required |
| Product | ProductName | String | Required |
| Product | SKU | String | Required, Unique Identifier |

### (Some) Data From Feature 8 — Customer Order Form

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| CustomerOrder | OrderID | Integer | Primary Key, Unique Identifier, Required |
| CustomerOrderLine | OrderID | Integer | Foreign Key, Required, References CustomerOrder |
| CustomerOrderLine | SKU | String | Foreign Key, Required, References Product SKU |
| CustomerOrderLine | Cases | Integer | Required, Number of cases ordered, Must be greater than 0 |

### (Some) Data From Feature 11 — Put-Away Products

| Entity | Attribute | Type | Constraints / Notes |
|---|---|---|---|
| WarehouseLocation | LocationID | Integer | Primary Key, Unique Identifier, Required |
| WarehouseLocation | WarehouseID | Integer | Foreign Key, Required, Identifies the warehouse |
| WarehouseLocation | Bin | String | Required, Identifies the general storage area |
| WarehouseLocation | Slot | String | Required, Identifies the specific storage position |
| WarehouseLocation | Capacity | Integer | Required, Maximum quantity the location can hold, Must be greater than 0 |

---

## Gherkin AC

### US-16.1: Pick Products

#### Scenario: Successfully pick products for a customer order

- **Given** a customer order contains requested products and quantities
- **When** a warehouse employee picks the requested products
- **Then** the system MUST display the products and quantities being picked
- **And** the employee can identify the warehouse location of each product
- **And** the picked products are available to be gathered for the order

#### Scenario: Product is unavailable for picking

- **Given** a customer order contains a product that is unavailable in the warehouse
- **When** a warehouse employee attempts to pick the product
- **Then** the system throws an error to the employee that the product is unavailable
- **And** the product will not be included among the gathered products

### US-16.2: Gather Products

#### Scenario: Successfully gather picked products

- **Given** products have been picked for a customer order
- **When** a warehouse employee gathers the picked products
- **Then** the system identifies the products associated with the customer order
- **And** the employee can organize the products together for packaging

#### Scenario: No products have been picked

- **Given** no products have been picked for a customer order
- **When** a warehouse employee attempts to gather products
- **Then** the system throw an error to the employee that there are no picked products to gather

### US-16.3: Package Products

#### Scenario: Successfully package gathered products

- **Given** all products for a customer order have been gathered
- **When** a warehouse employee packages the gathered products
- **Then** the system allows the employee to prepare the products for shipment
- **And** the packaged products remain associated with the customer order

#### Scenario: Attempt to package products that have not been gathered

- **Given** the products for a customer order have not been gathered
- **When** a warehouse employee attempts to package the products
- **Then** the system throws an error to the employee that the products must be gathered before packaging
- **And** the products will not be marked as packaged

---

## Data Ownership & Isolation

| Rule | Requirement |
|---|---|
| **Read scope** | Authorized Warehouse Employees can view customer orders, product information, and inventory assigned to their warehouse. |
| **Write scope** | Authorized Warehouse Employees can update inventory quantities as products are picked and perform the picking, gathering, and packaging workflow. |
| **Create scope** | None |
| **Access restrictions** | Employees can only access customer orders and inventory associated with their assigned warehouse. |
| **UI scope** | Employees can view customer order details, requested products, product locations, inventory quantities, and the progress of gathering and packaging products. |
| **Implementation** | Backend authorization and warehouse access checks enforce these restrictions. |

## API Requirements

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| GET | `/api/customer-orders` | Yes | Retrieve customer orders assigned to the employee's warehouse. |
| GET | `/api/customer-orders/:orderId/picking` | Yes | Retrieve customer order lines, product details, inventory quantities, and warehouse locations. |
| PUT | `/api/customer-orders/:orderId/picking` | Yes | Process picking of products according to the requested order quantities and available inventory. |
| PUT | `/api/customer-orders/:orderId/gather` | Yes | Gather picked products associated with the customer order. |
| PUT | `/api/customer-orders/:orderId/package` | Yes | Prepare and package gathered products for shipment. |

**Request Body:**

Example picking request:

```json
{
  "productId": 1,
  "quantity": 5
}
```

**Response:**

Example picking response:

```json
{
  "orderId": 1,
  "productId": 67,
  "productName": "Diet Dr. Pepper",
  "sku": "SKU067",
  "pickedQuantity": 5,
  "availableQuantity": 20
}
```

**Error Responses:**

| Status Code | Condition |
|---|---|
| 400 | Invalid request, insufficient inventory, no products available to gather, or products have not been gathered before packaging. |
| 401 | Unauthenticated. |
| 403 | Employee does not have access to the requested warehouse or order. |
| 404 | Customer order, product, or inventory record not found. |

## Screen Requirements

### [View: Customer Order Picking] — Route: `/customer-orders/picking`

- **Purpose:** Allows authorized Warehouse Employees to pick products, gather them for a customer order, and package the gathered products for shipment.
- **Display:** Customer order information, product name, SKU, requested case quantity, current inventory quantity, bin, and slot.
- **Primary actions:** View Customer Order, Pick Products, Gather Products, and Package Products.
- **Input fields:** Product and quantity being picked.
- **Dialogs:** Confirmation dialog when completing the gathering and packaging steps.
- **Empty state:** "No customer orders available."
- **Loading state:** Display a loading indicator while customer orders, product information, and inventory locations are retrieved.
- **Error state:** Display an error message when a product is unavailable, inventory is insufficient, or an action cannot be completed.
- **Gathering state:** Display products associated with the customer order that have been picked and are ready to be gathered.
- **Packaging state:** Allow packaging only after the products have been gathered.

## Definition of Done

- [ ] Warehouse Employees can view customer orders and their requested products.
- [ ] Product name, SKU, and requested case quantity are displayed for each order line.
- [ ] Warehouse locations, including bin and slot, are displayed for each product.
- [ ] Current inventory quantities are displayed.
- [ ] Employees can pick products according to the quantities requested in a customer order.
- [ ] The system prevents employees from picking more product cases than are available in inventory.
- [ ] Unavailable products are not included among the gathered products.
- [ ] Employees can gather picked products associated with a customer order.
- [ ] The system prevents gathering when no products have been picked.
- [ ] Employees can prepare gathered products for packaging.
- [ ] Employees can package products associated with a customer order.
- [ ] The system prevents packaging products that have not been gathered.
- [ ] Packaged products remain associated with their customer order.
- [ ] Data ownership and authorization are enforced.
- [ ] API endpoints are implemented and tested.
- [ ] Screen requirements are implemented.
- [ ] Validation and error handling are implemented.
- [ ] Gherkin acceptance criteria are tested.
- [ ] Relevant automated tests pass.

## Out of Scope

- Creating, editing, or deleting customer records.
- Creating, editing, or deleting customer orders.
- Product maintenance.
- Inventory maintenance.
- Finding and reporting inventory exceptions beyond identifying unavailable products during picking.
- Moving products between warehouse locations.
- Assigning products to storage locations.
- Delivery route planning and shipment tracking.
- Customer notifications or external communication.