# 🗄️ SQL & PL/SQL Lab Solutions

### Relational Queries, Constraints, Joins & Procedural Programs

A structured collection of SQL queries and PL/SQL programs covering DDL constraints, DML operations, aggregate functions, grouping, subqueries, joins, and procedural programming concepts.

## 📌 Problem Statement

Working with relational databases requires writing accurate SQL queries, enforcing data integrity constraints, and retrieving information from multiple tables efficiently.

This project focuses on implementing well-structured SQL and PL/SQL solutions to demonstrate database creation, data manipulation, filtering, aggregation, nested queries, multi-table joins, and procedural control structures.

## 🎯 Project Objectives

- Define and modify relational database tables using DDL commands.
- Enforce data integrity using PRIMARY KEY, FOREIGN KEY, NOT NULL, UNIQUE, CHECK, and DEFAULT constraints.
- Manipulate database records using INSERT, UPDATE, DELETE, and SELECT statements.
- Perform data analysis using aggregate functions, GROUP BY, and HAVING clauses.
- Retrieve information using single-row, multi-row, and correlated subqueries.
- Combine records from multiple tables using INNER JOIN and LEFT JOIN.
- Develop PL/SQL programs using variables, conditional statements, and loops.

## 🧠 System Description

This repository contains SQL and PL/SQL solutions organized into six lab modules.

The exercises cover:

- Table creation, modification, and integrity constraints.
- Record insertion, updating, deletion, and conditional filtering.
- Aggregate calculations and grouped data analysis.
- Nested queries and correlated subqueries.
- Retrieving related records through multiple table joins.
- PL/SQL programming using variables, conditional statements, and loops.

## 📂 Dataset & Schema Description

### Data Sources

- Primary Source: Lab problem statements and database schemas provided in the SQL and PL/SQL lab exercises.
- Secondary Source: Sample relational datasets covering multiple domains.

### Tables & Entities Covered

| Domain | Tables |
|---|---|
| Commerce & Sales | Companies, Products, Orders, Customer, Salesman, Suppliers, SALES |
| HR & Employees | Employee, EmployeeInfo, Departments, emp, customer1 |
| Healthcare | Patients, Doctors, Surgeries, Test_Results, MedicalRecords |
| Academics & Calculations | GRADES, Student_details, Calculations, company, item |

## ⚙️ Technologies Used

- **Query Language:** SQL
- **Procedural Language:** PL/SQL
- **Database Concepts:** DDL, DML, DQL, Constraints, Joins, Subqueries
- **SQL Functions:** COUNT, MIN, MAX, SUM, AVG
- **SQL Clauses:** GROUP BY, HAVING, ORDER BY, WHERE
- **Conditional Expressions:** CASE WHEN, IF, ELSIF, ELSE
- **Output Handling:** DBMS_OUTPUT.PUT_LINE

## 🖥️ Modules & Features Covered

### 🏗️ Module 1: DDL Commands & Constraints

- Creating relational database tables.
- Renaming existing columns and adding new columns such as mobilenumber, DOB, designation, and net_salary.
- Implementing PRIMARY KEY and FOREIGN KEY constraints.
- Applying NOT NULL, UNIQUE, CHECK, and DEFAULT constraints.
- Using ON UPDATE CASCADE and ON DELETE CASCADE.
- Inserting sample records into Employee and Student_details tables.

### ✏️ Module 2: DML Commands

- Updating supplier addresses.
- Modifying product availability and calculating total selling prices.
- Deleting records based on grade, doctor specialization, and first_name.
- Using CASE WHEN to identify even and odd values.
- Filtering employees hired in 2022.
- Counting employees belonging to the HR department.
- Sorting products based on discounted prices.

### 📊 Module 3: Aggregate Functions, GROUP BY & HAVING

- Counting unique salespeople using COUNT(DISTINCT salesman_id).
- Finding the shortest email lengths.
- Grouping doctors based on specialty and gender.
- Counting patient email domains.
- Grouping records based on age and five-year age intervals.
- Applying HAVING conditions to filter grouped results.
- Identifying the most common diagnosis.
- Filtering product categories based on minimum prices below 10.

### 🔍 Module 4: Subqueries & Views

- Finding maximum and minimum grades for each subject using correlated subqueries.
- Comparing order amounts with the average order amount on 2012-10-10.
- Filtering departments based on average department name length.
- Retrieving customers based on city, age, and address conditions.
- Filtering records using calculated salesman_id values.

### 🔗 Module 5: Joins

- Joining salesman, customer, and orders tables.
- Implementing INNER JOIN and LEFT JOIN operations.
- Filtering customers based on names, grades, and purchase amounts.
- Retrieving orders within specified date and amount ranges.
- Joining patients, doctors, surgeries, and test_results tables.
- Filtering healthcare records using surgery dates, normal X-Ray results, and NULL discharge values.

### ⚙️ Module 6: PL/SQL – Variables, Control Structures & Loops

- Finding the greatest of two numbers using IF statements.
- Calculating the sum of the first N natural numbers using loops.
- Generating Fibonacci sequences using iterative logic.
- Reversing a number using modulo and division operations.
- Finding the largest of three numbers using IF-ELSIF-ELSE.

**Example Outputs:**

| Program | Input | Expected Output |
|---|---|---|
| Greatest of Two Numbers | 10, 20 | 20 |
| Sum of Natural Numbers | 10 | 55 |
| Fibonacci Series | 7 terms | 0, 1, 1, 2, 3, 5, 8 |
| Reverse a Number | 1535 | 5351 |
| Largest of Three Numbers | 10, 25, 15 | 25 |

## 🔄 Execution Workflow

1. Create the required database tables using the DDL commands.
2. Apply the necessary constraints to maintain data integrity.
3. Insert sample records into the corresponding tables.
4. Execute DML statements to perform insert, update, delete, and select operations.
5. Run aggregate functions, subqueries, and join queries.
6. Enable PL/SQL output using `SET SERVEROUTPUT ON`.
7. Execute the PL/SQL blocks and verify the results using `DBMS_OUTPUT.PUT_LINE`.

## 📚 Learning Outcomes

Through these exercises, I gained practical experience in:

- Designing and modifying relational database structures.
- Writing SQL queries for real-world data retrieval and manipulation.
- Maintaining data consistency through database constraints.
- Analyzing data using aggregate functions and subqueries.
- Retrieving related information using different types of joins.
- Developing procedural database programs using PL/SQL.
- Understanding the practical application of relational database concepts.

---

**Repository Focus:** SQL | PL/SQL | DBMS | Relational Database Management Systems
