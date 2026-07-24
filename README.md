# Bookstore App - OOP Final Project

This repository contains a console-based Bookstore Management Application written in C++14. It was developed as a final laboratory assignment for an Object-Oriented Programming (OOP) course. The project demonstrates a strong understanding of core OOP principles, class design, file I/O, and exception handling.

## 🚀 Features

- **User Authentication:** Registration, login, and password management systems.
- **Inventory Management:** Browse and interact with different types of books.
- **Transactions:** Users can buy or rent available books.
- **Order History:** Tracks expenses and transaction history per user.
- **Reporting:** Contact technical support via an integrated automated email generation system.

## 🧠 Object-Oriented Programming Concepts Demonstrated

This project showcases several fundamental and advanced OOP paradigms rather than focusing on production-level security or dynamic configuration:

### 1. Encapsulation
State is heavily protected inside classes using `private` and `protected` access modifiers. Internal variables like `_email`, `_parola`, `_status`, and `stoc` are hidden from the outside and manipulated exclusively through public methods and getters/setters.

### 2. Inheritance
The project implements a structural hierarchy for the inventory system:
- `carte` is a base class containing shared properties like title, author, base price, and stock levels.
- `carte_fictiune` (Fiction Books) and `carte_normala` (Standard Books) inherit from this base class, adding their own unique attributes like page counts and publication years.

### 3. Polymorphism & Abstraction
- The `carte` base class is formulated as an **Abstract Base Class** using pure virtual functions (`pret()`, `tip()`, `afisare()`, `getCarteStoc()`).
- The application stores all books in a single polymorphic collection (`std::list<carte*>`).
- **Dynamic behavior:** `pret()` is overridden in derived classes to calculate complex dynamic pricing (e.g., standard books decrease in price by their age, while fiction books use their page count).

### 4. Operator Overloading
The postfix decrement operator (`operator--`) is overloaded in the `carte` class to easily and intuitively reduce the book stock levels when an item is bought or rented.

### 5. Exception Handling
Custom `try-catch` blocks handle logical exceptions organically, such as validating unique identifiers (CNP/Email) during registration or restricting weak passwords, throwing standard or primitive types based on the validation failure.

## 🏗️ Class Architecture overview

- **`Meniu`**: The central application controller. Acts as a state machine using defined constants (`ST_PORNIRE`, `ST_CONECTARE`, etc.) to route user input and manage application loops. It aggregates a list of pointers to `utilizator` and `carte`.
- **`carte`, `carte_fictiune`, `carte_normala`**: Handle book data mapping and specific business rules for item instances.
- **`utilizator`**: Manages instance data for application users, including localized authentication logic and user-specific I/O file tracking.
- **`fisier`**: A functional wrapper bridging the standard library's `std::ifstream` and `std::ofstream`. It abstracts file I/O concerns away from business logic classes into repeatable `citire`, `scriere`, and `scriereApp` methods.

## 🛠️ Built With
- **Language**: C++14
- **Core Libraries**: `<iostream>`, `<fstream>`, `<string>`, `<list>`, standard template library containers. 
- **OS APIS**: `<Windows.h>` (for executing CLI curl commands).
