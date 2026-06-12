# Simple Banking System (Console Application)

---

## Project Overview

Build a console-based **Banking System** that allows users to create accounts and perform basic banking operations.

The main goal of this project is to practice **Object-Oriented Programming (OOP)** using core C# concepts. Students will also complete optional tasks using **LINQ (C# equivalent of Streams)**.

Database integration (SQL Server using ADO.NET or Entity Framework Core) is optional for extension.

---

# 🎯 Main Learning Focus: OOP Fundamentals

This project must clearly demonstrate:

- Classes and Objects  
- Encapsulation (private fields + properties)  
- Constructors  
- Method overloading  
- Inheritance  
- Polymorphism  
- Interfaces  
- Clean class design and separation of concerns  

---

## Functional Requirements

### 1. Account Management

The system must allow a user to:

- Create a new bank account  
- View account details  
- Deposit money  
- Withdraw money  
- Transfer money between accounts  
- View all accounts  

Each Account must contain:

- Account Number  
- Account Holder Name  
- Balance  
- Account Type (Savings / Current)  

---

### 2. Transaction Tracking

The system must:

- Record every deposit, withdrawal, and transfer  
- Store transactions per account  
- Display transaction history  

Each Transaction must contain:

- Transaction ID  
- Type (Deposit / Withdrawal / Transfer)  
- Amount  
- Date  

---

## Required OOP Structure (Suggested)

src/
├── Models/
│ ├── Account.cs (abstract class)
│ ├── SavingsAccount.cs
│ ├── CurrentAccount.cs
│ ├── Transaction.cs
│ └── ITransferable.cs (interface)
│
├── Services/
│ ├── BankService.cs
│
└── Program.cs

---

## OOP Design Requirements

### 1. Inheritance
- `Account` must be an abstract class  
- `SavingsAccount` and `CurrentAccount` must inherit from `Account`  

---

### 2. Interface
- Create an `ITransferable` interface  
- Accounts should implement `ITransferable`  

---

### 3. Polymorphism
- Store different account types using `Account` references  
- Override at least one method (e.g. `CalculateFees()` or `ProcessMonthEnd()`)  

---

## Business Rules

- Withdrawal should not be allowed if balance is insufficient  
- SavingsAccount may enforce a minimum balance rule  
- CurrentAccount may allow overdraft (optional)  

---

## Collections Requirement

- Use `List<Account>` to store accounts  
- Use `List<Transaction>` to store transactions  

---

## LINQ (Streams Equivalent) Tasks (Optional Bonus)

Students may implement the following using **LINQ expressions**:

1. Display all accounts sorted by balance  
2. Find accounts with balance greater than a given amount  
3. Calculate total money stored in the bank  
4. Count how many transactions are withdrawals  
5. Display the top 3 highest-value transactions  

### If NOT Using LINQ

Students can complete tasks using:

- `foreach` loops  
- `List.Sort()` with `IComparer`  
- Manual filtering using `if` statements  
- Accumulator variables for totals  
- Nested loops where required  

---

## Exception Handling

You must:

- Handle invalid menu input  
- Prevent withdrawing more than available balance  
- Create at least one custom exception (e.g. `InsufficientFundsException`)  

---

## Optional: Database Integration (Bonus)

For extra challenge:

- Store accounts and transactions in a SQL Server database  
- Use ADO.NET or Entity Framework Core  
- Use parameterised queries / ORM methods  
- Handle database exceptions properly  

---

## Optional: Advanced Extensions

### 1. Interest Calculation (Savings Account)
- Add an interest rate field  
- Calculate monthly interest  
- Add a "Monthly Processing" feature  

---

### 2. Monthly Account Processing
- Deduct maintenance fees for CurrentAccount  
- Record fees as transactions  
- Use polymorphism via `ProcessMonthEnd()`  

---

### 3. Overdraft Feature
- Allow overdraft limit for CurrentAccount  
- Prevent exceeding overdraft  
- Track overdraft usage  

---

### 4. Transaction Limits
- Limit withdrawals per month  
- Throw custom exception if exceeded  

---

### 5. Advanced LINQ Reports
- Group transactions by type  
- Calculate average transaction amount  
- Find most active account  

---