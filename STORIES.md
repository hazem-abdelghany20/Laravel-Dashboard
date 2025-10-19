# Stories & Tasks - Laravel eCommerce Admin Dashboard

**Project:** Laravel eCommerce Admin Dashboard (MVP)
**Version:** 1.0

This file tracks all development stories and tasks for the project. Mark items as completed with `[x]` as you finish them.

---

## Story 1: Project Setup & Foundation
**Goal:** Set up the Laravel application with authentication and basic structure

### Tasks
- [x] Initialize Laravel project structure in example-app/
- [x] Set up authentication using Laravel Breeze (Owner role only)
- [ ] Configure database (MySQL) and test connection
- [ ] Set up local file storage configuration for product images
- [ ] Create initial migrations for core tables (products, customers, orders, order_items)
- [ ] Run migrations and verify database schema
- [ ] Set up Tailwind CSS for admin UI
- [ ] Create basic admin layout with navigation

---

## Story 2: Product Management (CRUD)
**Goal:** Build complete product management functionality

### Tasks
- [ ] Create Product model with fields: name, description, price, image_path, stock, is_active
- [ ] Create products migration
- [ ] Build ProductController with CRUD methods
- [ ] Create product index view (list all products)
- [ ] Create product create/edit form view
- [ ] Implement image upload functionality (single image to /storage/app/public/products)
- [ ] Add form validation for product creation/editing
- [ ] Create product routes in web.php
- [ ] Add product seeder with 10 sample products
- [ ] Write feature tests for product CRUD operations

---

## Story 3: Customer Management (CRUD)
**Goal:** Build customer management functionality

### Tasks
- [ ] Create Customer model with fields: name, email, phone, address
- [ ] Create customers migration
- [ ] Build CustomerController with CRUD methods
- [ ] Create customer index view (list all customers)
- [ ] Create customer create/edit form view
- [ ] Add form validation for customer data
- [ ] Create customer routes in web.php
- [ ] Add customer seeder with 5 sample customers
- [ ] Write feature tests for customer CRUD operations

---

## Story 4: Order Management (CRUD)
**Goal:** Build order management with order items and mock payment

### Tasks
- [ ] Create Order model with fields: customer_id, total_price, shipping_cost, status, is_paid
- [ ] Create OrderItem model with fields: order_id, product_id, quantity, unit_price
- [ ] Create orders and order_items migrations
- [ ] Build OrderController with CRUD methods
- [ ] Create order index view (list all orders)
- [ ] Create order create form (select customer, add products with quantities)
- [ ] Implement automatic shipping cost calculation (flat rate: 50 EGP)
- [ ] Implement automatic total price calculation
- [ ] Add order status management (pending, paid, refunded)
- [ ] Implement mock payment functionality (mark as paid)
- [ ] Implement full refund functionality (status=refunded, is_paid=false)
- [ ] Create order detail view showing items and totals
- [ ] Add form validation for order creation
- [ ] Create order routes in web.php
- [ ] Write feature tests for order CRUD and payment operations

---

## Story 5: Admin Dashboard & UI Polish
**Goal:** Create main dashboard and polish the UI

### Tasks
- [ ] Create main dashboard view at /admin with summary cards
- [ ] Display total products, orders, customers counts
- [ ] Display recent orders list on dashboard
- [ ] Improve navigation menu structure
- [ ] Add proper page titles and breadcrumbs
- [ ] Implement flash messages for success/error feedback
- [ ] Add confirmation dialogs for delete actions
- [ ] Ensure responsive design for all views
- [ ] Add proper image preview for product images
- [ ] Polish forms with better styling and UX

---

## Story 6: Testing & Quality Assurance
**Goal:** Ensure code quality and test coverage

### Tasks
- [ ] Write/complete feature tests for Products module
- [ ] Write/complete feature tests for Customers module
- [ ] Write/complete feature tests for Orders module
- [ ] Write unit tests for order calculation logic
- [ ] Test image upload functionality
- [ ] Test refund functionality
- [ ] Test with 10k records for performance
- [ ] Run Laravel Pint for code formatting
- [ ] Fix any code quality issues
- [ ] Update README with setup instructions

---

## Story 7: Seeders & Sample Data
**Goal:** Provide comprehensive seed data for testing

### Tasks
- [ ] Create/enhance ProductSeeder (10 products with images)
- [ ] Create/enhance CustomerSeeder (5 customers)
- [ ] Create OrderSeeder (sample orders with items)
- [ ] Create DatabaseSeeder to run all seeders in order
- [ ] Test fresh migration + seed workflow
- [ ] Document seeding process in README

---

## Story 8: Final MVP Deliverables
**Goal:** Package and deliver the MVP

### Tasks
- [ ] Verify all routes are working: /admin/products, /admin/orders, /admin/customers
- [ ] Verify authentication works (Owner login)
- [ ] Verify all CRUD operations work correctly
- [ ] Verify image uploads work
- [ ] Verify mock payment and refund work
- [ ] Run all tests and ensure they pass
- [ ] Create comprehensive README documentation
- [ ] Document environment setup steps
- [ ] Document deployment considerations
- [ ] Create .env.example with all required variables
- [ ] Final code cleanup and optimization

---

## Future Extensions (Post-MVP)
These are planned for future iterations:

- [ ] Payment gateway integrations (Paymob, Fawry)
- [ ] Multi-store support
- [ ] Role-based permission system (beyond Owner)
- [ ] Order analytics and reporting
- [ ] Multi-image support per product
- [ ] Stock tracking per variant/SKU
- [ ] Customer login portal
- [ ] Discount and promotion system
- [ ] Email notifications
- [ ] Export functionality (CSV, PDF)

---

## Notes
- Check off tasks with `[x]` as you complete them
- Keep this file updated throughout development
- Refer to PRD.md for detailed requirements
- Each story should be completed in order for best results
