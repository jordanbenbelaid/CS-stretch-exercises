# Garage Task

Build a C# application that demonstrates core OOP principles by creating a base Vehicle class, extending it with subclasses, managing them in a Garage, and applying concepts like encapsulation, inheritance, polymorphism, abstraction, interfaces, and exception handling.

---

## 1. Encapsulation

Create a class called `Vehicle`.

Your class should include:
- At least **three general attributes** of a vehicle, plus an **Id** (`int`)
- A **constructor with all attributes as parameters**
- A **parameterless constructor** *(you may include additional constructors if you wish)*
- **Properties (getters and setters)** for all attributes
- At least **two generic methods** relevant to a vehicle
- An overridden **`ToString()` method** *(format this clearly and neatly)*

In your **Main method**, create **four instances** of `Vehicle`.

---

## 2. Inheritance & Polymorphism

- Create **three subclasses** that inherit from `Vehicle`
- Each subclass should include **1–2 unique attributes** *(different from those in `Vehicle`)*
- Implement a **constructor that includes all attributes** *(both parent and child)*
- Add **properties** for the new attributes
- **Override** the generic vehicle methods in each subclass
- Override **`ToString()`** in each subclass, including both parent and child attributes

---

## 3. Garage Class

Create a new class called `Garage`:

- Add a `List<Vehicle>` *(initially empty)*
- Implement a method to **add a vehicle** to the list
- Implement a method:

```csharp
FindVehicleById(int id)
```

### Stretch Task:
Add a method:

```csharp
FindVehicleByType(string type)
```

---

## 4. Exceptions

- Create a custom exception:

```csharp
VehicleNotFoundException
```

- Use this exception in the `FindVehicleById` method within the `Garage` class

---

## 5. Abstraction

- Make the `Vehicle` class **abstract**
- Add an abstract method:

```csharp
public abstract decimal CalcBill();
```

- Implement this method in each subclass, defining how the bill is calculated for that vehicle type

In the `Garage` class:

Create a method:

```csharp
CalculateTotalBill()
```

This should:
- Loop through all vehicles
- Call `CalcBill()` on each
- Return the total cost

### Stretch Tasks:
- Calculate bill **by vehicle ID**
- Add a method to **remove a vehicle by ID**
- Add a method to **calculate bill by vehicle type**
- Add any additional features to improve your `Garage` class

---

## 6. Interfaces

- Create one or more **interfaces** (e.g. `IDrivable`, `IServiceable`)
- Implement them in your `Vehicle` class and/or subclasses
- Use these to define **shared behaviours** across vehicle types

---

## Submission Expectations

- Code should be **well-structured and readable**
- Use **appropriate naming conventions** (PascalCase for classes and methods)
- Include **comments where necessary**

Demonstrate clear understanding of:
- Encapsulation
- Inheritance
- Polymorphism
- Abstraction
- Exception handling
- Interfaces
