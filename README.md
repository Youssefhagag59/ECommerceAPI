# 🛒 E-Commerce Application

A **production-oriented web application** designed to manage the full online shopping lifecycle. Built with clean architecture principles, the application ensures scalability, maintainability, and robust security.

---

## 🚀 Overview

The E-Commerce Application provides a **structured platform** for managing customers, products, orders, payments, cancellations, refunds, and user feedback. It emphasizes data integrity, business rules enforcement, and operational transparency.

### 🎯 Goals

* Centralized management of customers, products, and categories
* Streamlined order and payment processing
* Accurate stock management and financial tracking
* Enforcing secure transactions and domain rules
* Collecting actionable customer feedback

---

## ✨ Features

### 👤 Customer and Address Management

* **Registration:** Secure account creation with validated personal information
* **Authentication:** Login using hashed passwords (BCrypt)
* **Profile Management:** View, update, and delete profiles
* **Multiple Addresses:** Support for billing and shipping addresses per customer
* **Data Integrity & Security:** Email uniqueness and validation rules

### 📦 Product and Category Management

* **Category CRUD:** Manage product categories and relationships with products
* **Product CRUD:** Add, update, delete, manage stock, discounts, and images

### 🛒 Shopping Cart

* **Add to Cart:** From product listings or detail pages
* **View Cart:** Display items, quantities, prices, totals
* **Update Cart Items:** Modify quantities with stock validation
* **Remove Items / Clear Cart:** Flexible item management
* **Persistence:** Retain cart across sessions for both authenticated and guest users

### 📝 Order Management

* **Order Creation:** Place orders with automated total calculation including discounts and shipping
* **Status Tracking:** Manage Pending, Processing, Shipped, Delivered, and Canceled statuses
* **Financial Tracking:** Track base amounts, discounts, shipping, totals
* **Order Item Management:** Quantity, unit price, discounts, total price with automatic stock updates

### 💳 Payment Management

* **Processing:** Integrates with Stripe, PayPal, or Cash on Delivery
* **Payment Records:** Detailed transaction tracking
* **Order Integration:** Link payments to orders, update statuses
* **Transaction Tracking:** Track IDs, statuses, and refunds

### ❌ Cancellation Module

* **Cancellation Requests:** Handle eligible order cancellations
* **Status Management:** Mark orders as "Canceled"
* **Stock Restoration:** Return canceled items to inventory
* **Notifications:** Inform stakeholders

### 💰 Refund Module

* **Refund Requests:** Process refunds for canceled or returned orders
* **Payment Integration:** Secure refund transactions via existing gateways
* **Financial Tracking:** Maintain accurate refund records
* **Notifications:** Notify customers about refund status

### ✍️ User Feedback Module

* **Feedback Submission:** Customers can rate and review purchased products
* **Validation:** Only verified buyers can leave feedback
* **Update/Delete Feedback:** Manage entries efficiently
* **Average Rating Calculation:** Compute and display product ratings
* **Feedback Listings:** Show customer names, ratings, comments, and dates

---

## 🧰 Technologies Used

| Category                      | Technologies                                                                                                     |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Backend & Architecture**    | .NET Core, EF Core, LINQ, Repository Pattern, Unit of Work, Onion Architecture, Service Layer for Business Logic |
| **Security & Authentication** | JWT                                                                                                              |
| **Mapping & DTOs**            | AutoMapper                                                                                                       |
| **Clean Code & Design**       | Interface-driven design, SOLID principles, maintainable architecture                                             |

---

*This refined version emphasizes production-readiness and technical credibility for tech interviews. It highlights clean architecture, business rule enforcement, and scalability without exaggeration, demonstrating a professional engineering approach.*
