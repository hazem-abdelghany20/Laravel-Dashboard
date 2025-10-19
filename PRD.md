
# 🧭 Product Requirements Document (PRD)

**Project:** Laravel eCommerce Admin Dashboard (MVP)
**Version:** 1.0
**Goal:** Build a minimal eCommerce admin dashboard for managing products, variants/inventory, orders, and customers — ready to scale later.

---

## 1. Overview

The system will be a **single-store** eCommerce admin panel built with **Laravel**.
The MVP focuses on essential CRUD operations for products, inventory (variants optional), orders, and customer management.
It will be local-only (no external APIs, payment gateways mocked, local file storage).

---

## 2. Objectives

* Provide a simple internal dashboard to manage eCommerce data.
* Build a clean and scalable codebase for future expansion (discounts, analytics, shipping APIs, etc.).
* No frontend storefront in MVP — admin only.

---

## 3. Roles & Permissions

| Role         | Description                             | Permissions                                 |
| ------------ | --------------------------------------- | ------------------------------------------- |
| **Owner**    | Full access to all modules              | CRUD on everything                          |
| **Customer** | Represents end-users (managed by admin) | Can be created/edited/deleted only by Owner |

---

## 4. Core Modules

### A. **Products**

* Create, read, update, delete products.
* Fields: `id`, `name`, `description`, `price`, `image_path`, `is_active`, `created_at`, `updated_at`.
* Image upload (single image, local storage `/storage/app/public/products`).
* Variant/Inventory disabled for MVP (can be added later as module).

### B. **Orders**

* CRUD Orders.
* Fields: `id`, `customer_id`, `total_price`, `status`, `shipping_cost`, `created_at`, `updated_at`.
* Flat-rate shipping added to each order automatically (configurable constant, e.g., 50 EGP).
* Mock payment gateway simulation:

  * Status options: `pending`, `paid`, `refunded`.
  * Mock payment recorded via boolean flag `is_paid`.
* Support **total refund** only (no partial refund).

### C. **Customers**

* CRUD customers.
* Fields: `id`, `name`, `email`, `phone`, `address`, `created_at`, `updated_at`.
* Only data stored; no password or login for customers in MVP.

### D. **Inventory/Variants**

* Basic stock shown as text field under product for now (no tracking logic).
* Field: `stock` (integer, optional).
* No warehouse or stock history tracking.

---

## 5. Data Model (simplified ERD)

```
Customer (1) —— (M) Order —— (M) OrderItem —— (1) Product
```

**Tables:**

* `products` (id, name, description, price, image_path, stock)
* `customers` (id, name, email, phone, address)
* `orders` (id, customer_id, total_price, shipping_cost, status, is_paid)
* `order_items` (id, order_id, product_id, quantity, unit_price)

---

## 6. User Stories

| ID    | As a  | I want to                                   | So that                  |
| ----- | ----- | ------------------------------------------- | ------------------------ |
| US-01 | Owner | Add new products                            | Manage the catalog       |
| US-02 | Owner | Edit product details                        | Update pricing or images |
| US-03 | Owner | View orders list                            | Track all incoming sales |
| US-04 | Owner | Create/edit customer info                   | Manage customer base     |
| US-05 | Owner | Issue refunds                               | Handle customer returns  |
| US-06 | Owner | See product and order data in one dashboard | Manage operations easily |

---

## 7. Flows

### Product Flow

1. Owner clicks “Add Product”.
2. Fills fields (name, description, price, stock).
3. Uploads 1 image.
4. Saves → product appears in table.

### Order Flow

1. Owner creates new order → selects existing customer.
2. Adds multiple products + quantities.
3. Flat shipping automatically added.
4. Order total auto-calculated.
5. Owner marks order as “Paid” manually.
6. Owner can click “Refund” → sets `status = refunded`, `is_paid = false`.

### Customer Flow

1. Owner adds customer with basic info.
2. Orders linked by `customer_id`.

---

## 8. Non-Functional Requirements

* **Framework:** Laravel 11 (PHP 8.2+)
* **UI:** Laravel Blade + Tailwind (optional basic layout)
* **Database:** MySQL
* **Storage:** Local (public disk)
* **Security:** Auth via Laravel Breeze (Owner only)
* **Performance:** CRUD for up to 10k records.
* **Testing:** Feature tests for product/order CRUD.
* **Scalability:** Modular architecture to later support: Discounts, Reports, Roles, Multi-store, APIs.

---

## 9. Future Extensions

* Payment gateway integrations (Paymob, Fawry)
* Multi-store support
* Role-based permission system
* Order analytics
* Multi-image support per product
* Stock tracking per variant
* Customer login portal

---

## 10. Deliverables

* Laravel project scaffolding with:

  * Auth (Owner)
  * Migrations + Seeders
  * Basic CRUD UI
  * Mock payment logic
* Admin dashboard pages:

  * `/admin/products`
  * `/admin/orders`
  * `/admin/customers`
* Seed data for 10 products and 5 customers.
