# Smart Inventory & Order Management System (Console Application)

---

## Project Overview

You are required to build a **console-based Inventory & Order Management System** in C#.

This system simulates a simplified backend for a retail store where:
- Products are managed in inventory
- Customers can place orders
- Stock levels update dynamically
- Sales history is tracked

The focus is on **advanced OOP design, collections, LINQ, and clean architecture principles**.

---

## Learning Objectives

This project assesses:

- Advanced Object-Oriented Programming
- SOLID principles (basic understanding)
- Interfaces and abstraction
- Dependency management between classes
- LINQ queries and data transformation
- Exception handling and validation
- Collection manipulation (`List<T>`, `Dictionary<TKey,TValue>`)
- Clean architecture thinking (separation of concerns)

---

## Functional Requirements

---

## 1. Product Management

Each product must contain:

- Product ID
- Name
- Category (Enum)
- Price
- Stock Quantity

### Features:
- Add new product
- Update product details
- Remove product
- View all products
- Search product by name or category

---

## 2. Customer Management

Each customer must contain:

- Customer ID
- Name
- Email
- Order history (List of Orders)

### Features:
- Add new customer
- View customer details
- View customer order history

---

## 3. Order Management System

Each order must contain:

- Order ID
- Customer
- List of Order Items
- Total Price
- Order Date
- Status (Enum: Pending, Completed, Cancelled)

Each Order Item must contain:
- Product
- Quantity
- Subtotal

### Features:
- Create new order
- Add/remove items from order
- Calculate total price dynamically
- Mark order as completed
- Cancel order

---

## 4. Inventory Management Rules

- Stock must reduce when an order is placed
- Stock must increase when an order is cancelled
- Prevent ordering if stock is insufficient
- Throw custom exception when stock is invalid

---

## 5. Reporting System (LINQ Required)

Implement the following reports using **LINQ**:

- Total revenue generated
- Best-selling products
- Most active customers
- Orders filtered by status
- Products below stock threshold
- Revenue grouped by category

---

## 6. Architecture Requirements

Your project must be separated into layers:

Models/
Services/
Repositories/
Program.cs

---


### Responsibilities:

- **Models** → Data structures only
- **Services** → Business logic
- **Repositories** → Data storage (in-memory lists)

---

## 7. Interfaces (Mandatory)

Create and use interfaces such as:

- `IProductService`
- `IOrderService`
- `ICustomerService`
- `IRepository<T>`

---

## 8. Exception Handling

You must implement:

- ProductNotFoundException
- InsufficientStockException
- OrderNotFoundException

All exceptions must be properly handled in `Program.cs`.

---

## 9. Data Storage

Use:

- `List<T>` for collections
- `Dictionary<TKey, TValue>` for fast lookups (e.g. products by ID)

No database required (in-memory system only).

---

## Extension Challenges (Advanced)

### 1. Discount System
- Apply discount rules:
  - 10% off for orders above a threshold
  - Category-based discounts

---

### 2. Role-Based Access (Simulation)
- Admin can manage products
- Customer can only place orders
- Simulate login roles

---

### 3. Audit Logging System
- Log every action (add product, order placed, etc.)
- Store logs in a list
- Display logs on request

---

### 4. Advanced LINQ
- Top 5 highest-value orders
- Monthly revenue breakdown
- Customers with no orders
- Product turnover rate

---

### 5. Design Pattern Challenge (Hard)
- Implement **Singleton** for system manager OR logger
- Implement **Factory Pattern** for creating products or orders

---

## Final Expectations

- Clean OOP structure
- No logic inside `Program.cs` (only calls)
- Proper naming conventions
- Modular design
- Demonstration of real-world thinking

---