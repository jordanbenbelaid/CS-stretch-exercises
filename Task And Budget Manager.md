# Smart Task & Budget Manager (Console Application)

---

## Project Overview

You are required to build a **console-based C# application** that helps users manage their daily tasks and track simple budgets. The system should demonstrate strong understanding of **core C# and object-oriented programming principles**.

The application must be modular, scalable, and written using clean coding practices.

---

## Learning Objectives

This project is designed to assess the following Core C# topics:

- Object-Oriented Programming (Encapsulation, Abstraction, Inheritance, Polymorphism)
- Classes and Objects
- Constructors
- Access Modifiers
- Collections (List<T>, Dictionary<TKey,TValue>)
- Exception Handling (try-catch, custom exceptions)
- Data Persistence (File handling or Database integration via ADO.NET / EF Core)
- C# 8+ Features (optional: LINQ, lambda expressions)
- Interfaces and Abstract Classes
- Enums
- Console Input Handling

---

## Functional Requirements

### 1. User Management

- User can register  
- User can login  
- Store user data using **database (recommended: SQL Server using ADO.NET or Entity Framework Core)**  
- Validate login credentials  

---

### 2. Task Management Module

> All task data must be stored and retrieved from a database.

Each user should be able to:

- Add a new task  
- Update a task  
- Delete a task  
- Mark task as completed  
- View all tasks  
- Filter tasks by:
  - Status (Completed / Pending)  
  - Priority (High / Medium / Low)  

Each task must contain:

- Task ID  
- Title  
- Description  
- Due Date  
- Priority (Enum)  
- Status (Enum)  

---

### 3. Budget Management Module

> All transaction data must be stored and retrieved from a database.

Each user should be able to:

- Add income  
- Add expense  
- View transaction history  
- View total income  
- View total expenses  
- View remaining balance  

Each transaction must contain:

- Transaction ID  
- Type (Income / Expense)  
- Amount  
- Category  
- Date  

---

## Technical Requirements

---

### 1. Core C# Concepts That MUST Be Used

#### OOP Principles
- Proper encapsulation (private fields + properties)
- At least one abstract class or interface
- Demonstrate inheritance
- Demonstrate polymorphism

---

#### Collections
- Use `List<T>` for storing tasks  
- Use `Dictionary<TKey, TValue>` for user sessions or categorisation  

---

#### Exception Handling
- Handle invalid inputs  
- Handle missing data scenarios  
- Create at least one custom exception  

---

#### Data Access (C# Equivalent of JDBC)
- Connect to a relational database (SQL Server recommended)
- Use **ADO.NET or Entity Framework Core**
- Use parameterised queries or ORM for security
- Implement proper connection management
- Handle database exceptions appropriately
- Data must persist after program restart

---

### Required Database Tables:
- Users  
- Tasks  
- Transactions  

---

## Non-Functional Requirements

- Follow clean code principles  
- Use meaningful class and method names  
- Proper indentation and formatting  
- Avoid code duplication  
- Use comments where necessary  

---

## Bonus Features (Optional)

- Implement search functionality  
- Use LINQ for filtering and queries  
- Add password hashing  
- Implement simple logging system  
- Add export to CSV functionality  
- Add unit testing (NUnit or MSTest)  

---