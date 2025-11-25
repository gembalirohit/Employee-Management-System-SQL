# **Employee Payroll Management Database**

A structured SQL project designed to manage employee information, job departments, payroll processing, salary bonuses, employee leaves, and qualifications. The system is modeled using a fully normalized relational schema and supported by sample datasets and an ER diagram.

---

## **Overview**

This project provides a complete database design suitable for HR, payroll, or employee-management use cases. It includes:

* A well-defined **Entity–Relationship (ER) Diagram**
* SQL script for **table creation**, **constraints**, and **relationships**
* Sample **CSV datasets**
* Ready-to-use structure for analytics, reporting, and application integration

---

## **Repository Structure**

```
├── Employee.csv
├── JobDepartment.csv
├── Leaves.csv
├── Qualification.csv
├── Salary_Bonus.csv
├── SQL_project.sql
└── Employees ER-Diagram.png
```

---

## **Database Entities**

### 1. Employee

Stores core employee information such as name, age, contact, email, and assigned job role.

### 2. JobDepartment

Defines departments, job names, descriptions, and salary ranges.

### 3. Payroll

Captures payroll records including employee, job, salary, leave impact, and total payable amount.

### 4. SalaryBonus

Includes base salary, annual amount, and bonus details for each job role.

### 5. Leaves

Tracks employee leave dates and reasons.

### 6. Qualification

Maintains qualifications linked to each employee.

---

## **Getting Started**

### 1. Create a new database

```sql
CREATE DATABASE employee_management;
USE employee_management;
```

### 2. Run the SQL script

```bash
mysql -u root -p employee_management < SQL_project.sql
```

### 3. (Optional) Import CSV data manually

Example:

```sql
LOAD DATA LOCAL INFILE 'Employee.csv'
INTO TABLE employee
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
IGNORE 1 ROWS;
```

---

## **Example Query**

Retrieve employee details with their assigned departments:

```sql
SELECT 
    e.emp_ID,
    e.firstname,
    e.lastname,
    j.name AS department
FROM employee e
JOIN jobdepartment j 
    ON e.Job_ID = j.Job_ID;
```

---

## **Use Cases**

This database is suitable for:

* Employee and HR management systems
* Payroll automation applications
* Reporting and analytics
* Academic SQL/database projects
* Backend systems requiring structured employee data

---

## **ER Diagram**

The project includes a complete ER diagram that outlines all tables and relationships.

**File:** `Employees ER-Diagram.png`

---
