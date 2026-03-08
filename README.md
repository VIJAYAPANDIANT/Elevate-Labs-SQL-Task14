# SQL Task 14: Stored Procedures and User-Defined Functions (UDFs)

This project demonstrates the use of MySQL stored procedures, user-defined functions (UDFs), and error handling within a database environment.

## Database Schema

### `employees` Table

| Column       | Type          | Description                   |
| :----------- | :------------ | :---------------------------- |
| `emp_id`     | INT           | Primary Key, Auto-incremented |
| `emp_name`   | VARCHAR(100)  | Name of the employee          |
| `department` | VARCHAR(50)   | Department name               |
| `salary`     | DECIMAL(10,2) | Monthly salary                |
| `bonus`      | DECIMAL(10,2) | Performance bonus             |

## Stored Procedures

### `add_employee`

Inserts a new employee record into the database.

- **Parameters:**
  - `p_name` (IN): Employee Name
  - `p_dept` (IN): Department
  - `p_salary` (IN): Salary
  - `p_bonus` (IN): Bonus

### `get_employee_count`

Retrieves the total number of employees.

- **Parameters:**
  - `total` (OUT): Returns the count of employees.

### `safe_insert_employee`

Inserts an employee with built-in error handling for SQL exceptions.

- **Parameters:**
  - `p_name`, `p_dept`, `p_salary` (IN)

## User-Defined Functions (UDFs)

### `calculate_tax`

Calculates a 10% tax on the provided salary.

- **Usage:** `SELECT calculate_tax(salary) FROM employees;`

### `total_income`

Calculates the sum of salary and bonus.

- **Usage:** `SELECT total_income(salary, bonus) FROM employees;`

## How to Run

1. Execute the `task14.sql` script in your MySQL environment.
2. Use `CALL` for procedures and `SELECT` for functions as shown in the script.
