# Employee Payroll Management System

A console-based Java application for managing employee records, calculating salaries across different employment types, and generating individual payslips and payroll summaries.

## Features

* **Add Employees:** Supports three distinct employee categories with custom salary calculations:
  * **Full-Time Employee:** Calculates gross salary from basic pay plus allowances.
  * **Part-Time Employee:** Calculates gross salary based on hourly rate and hours worked.
  * **Contract Employee:** Uses a fixed contract amount for gross pay.
* **Input Validation:** Prevents duplicate employee IDs, negative or zero salary inputs, and deductions exceeding gross pay.
* **View & Search:** Display all stored employee records or look up a specific employee by their ID (case-insensitive).
* **Payslip Generation:** Outputs a formatted payslip showing gross salary, deductions, and net pay for any employee.
* **Payroll Summary:** Aggregates total employee count, total gross pay, total deductions, and total net payout across the organization.

## Project Structure

* `PayrollManagementSystem.java` — Contains the main menu loop, user input validation helpers, the abstract `Employee` base class, subclasses (`FullTimeEmployee`, `PartTimeEmployee`, `ContractEmployee`), and the `PayrollManager` controller.

## Prerequisites

* **Java Development Kit (JDK):** Version 8 or higher installed on your machine.

## How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd Employee_Payroll_Management_System
   ```

2. **Compile the Java file:**
   ```bash
   javac PayrollManagementSystem.java
   ```

3. **Run the application:**
   ```bash
   java PayrollManagementSystem
   ```

## Example Usage

```text
===== EMPLOYEE PAYROLL MANAGEMENT SYSTEM =====
1. Add Employee
2. View All Employees
3. Search Employee by ID
4. Generate Payslip
5. Payroll Summary
6. Exit
Enter your choice: 1
```
