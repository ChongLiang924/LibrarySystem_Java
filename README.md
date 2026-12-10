# Library Management System (Java)

A console-based Library Management System built with Java using Object-Oriented Programming (OOP) principles to manage library items, user accounts, borrowing limits, and overdue fine processing.

## Features
- **User & Role Management (`BaseUser`, `AdminLibrary`)**: Supports different user roles and administrative controls for managing library operations.
- **Library Inventory & Borrowing (`BibiLibrary`, `LibraryItem`, `BorrowLimit`)**: Manages library items, enforces user borrowing limits, and tracks book check-out/return activities.
- **Comprehensive Fine Management (`FineBalance`, `FineMenu`, `FineRate`, `FineReceipt`, `FineReport`)**:
  - Calculates overdue fines dynamically based on configured fine rates.
  - Tracks individual user fine balances and payment histories (`FineRecord`).
  - Generates itemized fine payment receipts and summary fine reports.
- **Modular OOP Architecture**: Separates user roles, inventory logic, and billing/fine modules into clean, maintainable classes.

## Tech Stack
- **Language:** Java
- **Core Concepts:** Object-Oriented Programming (Inheritance, Encapsulation, Polymorphism), Modular System Design

## How to Run
1. Clone or download this repository.
2. Open the project in any Java IDE (e.g., IntelliJ IDEA, Eclipse, NetBeans) or open a terminal in the project directory.
3. Compile the Java source files:
   ```bash
   javac *.java
   ```
4. Run the main class to start the system.
