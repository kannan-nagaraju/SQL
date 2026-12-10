# 🗄️ SQL & PL/SQL Lab Solutions
### Relational Queries, Constraints, Joins & Procedural Programs
A structured set of SQL queries and PL/SQL programs covering DDL constraints, DML manipulation, aggregate functions with grouping, subqueries, joins, and procedural loops from the uploaded lab files.

---

## 📌 Problem Statement
Working with relational databases requires writing accurate queries, enforcing data integrity rules, and combining multi-table records without introducing anomalies or logic errors.

There is a practical need for well-structured SQL and PL/SQL solutions that demonstrate schema constraints, data manipulation, filtered aggregations, nested subqueries, multi-table joins, and procedural control structures.

---

## 🎯 Project Objectives
* To define and alter relational tables and enforce integrity constraints using DDL statements
* To manipulate and query table records using `INSERT`, `UPDATE`, `DELETE`, and `SELECT`
* To summarize grouped data using aggregate functions, `GROUP BY`, and `HAVING`
* To retrieve data using single-row, multi-row, and correlated subqueries
* To combine related tables using `INNER JOIN` and `LEFT JOIN` queries
* To write PL/SQL blocks using variables, conditional statements, and loops

---

## 🧠 System Description
This collection organizes the uploaded SQL and PL/SQL exercises across six lab modules. It covers:
* Table creation, column alterations, and constraints (`PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE`, `CHECK`, `DEFAULT`)
* Record updates, deletions, conditional `CASE WHEN` expressions, pattern matching, and discount calculations
* Aggregate summaries (`COUNT`, `MIN`, `MAX`, `SUM`, `AVG`), age intervals, email domain extraction, and `HAVING` filters
* Subqueries for subject-wise min/max grades, average comparisons, and customer/salesperson filtering
* Joins across `salesman`, `customer`, `orders`, `patients`, `doctors`, `surgeries`, and `test_results`
* PL/SQL blocks (`DECLARE`, `BEGIN`, `EXCEPTION`, `END`) with `IF-ELSIF-ELSE` and loops

---

## 📂 Dataset & Schema Description
### Data Source
* **Primary Source:** Lab problem sets and schemas contained in the uploaded markdown/SQL lab files
* **Secondary Source:** Multi-domain relational tables used across the exercises

### Tables & Entities Covered
* **Commerce & Sales:** `Companies`, `Products`, `Orders`, `Customer`, `Salesman`, `Suppliers`, `SALES`
* **HR & Employees:** `Employee`, `EmployeeInfo`, `Departments`, `emp`, `customer1`
* **Healthcare:** `Patients`, `Doctors`, `Surgeries`, `Test_Results`, `MedicalRecords`
* **Academics & Calculations:** `GRADES`, `Student_details`, `Calculations`, `company`, `item`

---

## ⚙️ Technologies Used
* **Query Language:** SQL (DDL, DML, DQL)
* **Procedural Language:** PL/SQL
* **Key Clauses & Constructs:** `CREATE`, `ALTER`, `INSERT`, `UPDATE`, `DELETE`, `SELECT`, `JOIN`, `GROUP BY`, `HAVING`, `CASE WHEN`, `DBMS_OUTPUT.PUT_LINE`

---

## 🖥️ Modules & Features Covered

### 🏗️ 1: DDL Commands & Constraints
* Renaming columns, adding columns (`mobilenumber`, `DOB`, `designation`, `net_salary`), and creating tables
* Enforcing `PRIMARY KEY`, `FOREIGN KEY` (`ON UPDATE CASCADE`, `ON DELETE CASCADE`), `NOT NULL`, `UNIQUE`, and `CHECK` constraints
* Inserting sample rows into `Employee` and `Student_details`

### ✏️ 2: DML Commands
* Updating supplier addresses, doubling product availability, and calculating `total_sell_price`
* Deleting records based on `GRADE` or doctor `specialization` and `first_name`
* Labeling `Even` and `Odd` rows with `CASE WHEN`, filtering `2022` hires, counting `HR` employees, and sorting discounted prices

### 📊 3: Aggregate Functions, `GROUP BY` & `HAVING`
* Counting unique salespeople (`COUNT(DISTINCT salesman_id)`) and shortest email lengths
* Grouping doctors by `Specialty` and `Gender`, and counting patient email domains
* Grouping by `age` and `(age/5)*5` intervals with `HAVING` conditions, finding most common diagnosis, and filtering minimum category prices under `10`

### 🔍 4: Subqueries & Views
* Finding maximum and minimum grades per subject using correlated subqueries
* Comparing order amounts against the `2012-10-10` average and filtering department name lengths above average
* Filtering customers by city, age, address, and calculated `salesman_id - 2001`

### 🔗 5: Joins
* Joining `salesman`, `customer`, and `orders` using `LEFT JOIN` and `JOIN` with filters on customer name, grade, purchase amount, and order range
* Joining `patients`, `doctors`, `surgeries`, and `test_results` using `INNER JOIN` with date, `X-Ray` normal result, and `IS NULL` discharge filters

### ⚙️ 6: PL/SQL – Variables, Control Structures & Loops
* Greatest of two numbers using `IF`
* Sum of first `n` natural numbers (e.g., `10` -> `55`) using a loop
* Fibonacci sequence generation (e.g., `n = 7` -> `0, 1, 1, 2, 3, 5, 8`)
* Reversing a number (e.g., `1535` -> `5351`) using modulo and loop logic
* Largest of three numbers using `IF-ELSIF-ELSE`

---

## 🔄 Execution Workflow
1. Create required tables and constraints from the DDL section.
2. Insert test records into the corresponding tables.
3. Run DML, aggregation, subquery, and join queries for each question.
4. Enable output (`SET SERVEROUTPUT ON`) and run PL/SQL blocks to view `DBMS_OUTPUT.PUT_LINE` results.
5. Verify returned rows or printed values against expected outputs.

---
