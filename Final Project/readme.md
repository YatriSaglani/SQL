# Student Management System – SQL Project

## 📌 Project Description

**Student Management System** is a relational database project developed using **MySQL**. It demonstrates how student, course, department, instructor, and enrollment information can be stored, managed, and retrieved using SQL.

The project uses five related tables: **Department, Student, Course, Instructor, and Enrollment**. It covers database creation, table creation, data insertion, CRUD operations, table relationships, joins, subqueries, aggregate functions, string and date functions, window functions, and conditional statements.

---

## 🛠️ Technologies Used

* MySQL 8.0.46
* SQL (Structured Query Language)
* Primary Key and Foreign Key Constraints
* DDL Commands (`CREATE`, `ALTER`)
* DML Commands (`INSERT`, `UPDATE`, `DELETE`)
* DQL Command (`SELECT`)
* Joins (`INNER JOIN`, `LEFT JOIN`)
* Subqueries
* Aggregate Functions (`COUNT()`, `AVG()`, `MAX()`)
* String Functions (`CONCAT()`)
* Date Functions (`YEAR()`, `CURDATE()`, `TIMESTAMPDIFF()`)
* Window Functions (`SUM() OVER`)
* `GROUP BY`, `HAVING`, `DISTINCT`, `IN`, and `CASE`

---

## ✨ Features

1. Create and select the `FINAL_PROJECT` database.
2. Store department information.
3. Manage student details, including names, email addresses, birth dates, and enrollment dates.
4. Store course details and their department associations.
5. Maintain instructor information and department associations.
6. Record student course enrollments.
7. Perform Create, Read, Update, and Delete (CRUD) operations.
8. Retrieve records using conditions and filters.
9. Combine related information using SQL joins.
10. Use subqueries and aggregate functions to analyze records.
11. Extract information from dates and combine names using SQL functions.
12. Calculate running totals and classify students using a `CASE` statement.

---

## 📚 Tables

### 1. Department Table

Stores department information, including department ID and department name.

**Columns:**
* `DepartmentID` – Primary key.
* `DepartmentName` – Name of the department.

![Department Output](department.png)

### 2. Student Table

Stores student information, including student ID, first name, last name, email, birth date, and enrollment date.

**Columns:**
* `StudentID` – Primary key.
* `FirstName` – Student's first name.
* `LastName` – Student's last name.
* `Email` – Student's email address.
* `BirthDate` – Student's date of birth.
* `EnrollmentDate` – Student's enrollment date.

![Student Output](student.png)

### 3. Course Table

Stores course information, including course ID, course name, department ID, and credit value.

**Columns:**
* `CourseID` – Primary key.
* `CourseName` – Name of the course.
* `DepartmentID` – Foreign key referencing the Department table.
* `Credits` – Number of course credits.

![Course Output](course.png)

### 4. Instructor Table

Stores instructor information, including instructor ID, first name, last name, email, and department ID.

**Columns:**
* `InstructorID` – Primary key.
* `FirstName` – Instructor's first name.
* `LastName` – Instructor's last name.
* `Email` – Instructor's email address.
* `DepartmentID` – Foreign key referencing the Department table.
* `Salary` – Added later using `ALTER TABLE`.

![Instructor Output](instructore.png)

### 5. Enrollment Table

Stores the relationship between students and courses, along with the enrollment date.

**Columns:**
* `EnrollmentID` – Primary key.
* `StudentID` – Foreign key referencing the Student table.
* `CourseID` – Foreign key referencing the Course table.
* `EnrollmentDate` – Date of enrollment in the course.

![Enrollment Output](enrollment.png)

---

## 🔗 SQL Queries and Concepts Demonstrated

The project includes queries that demonstrate:

* **CRUD Operations:** Insert, retrieve, update, and delete records in the tables.
* **Filtering:** Retrieve records using `WHERE`, `IN`, and date conditions.
* **Joins:** Use `INNER JOIN` and `LEFT JOIN` to combine student, enrollment, course, and department information.
* **Grouping:** Use `GROUP BY` and `HAVING` to group records and apply conditions to grouped results.
* **Aggregate Functions:** Calculate average credits, count students, and retrieve maximum values.
* **Subqueries:** Use nested queries to retrieve records based on results from another query.
* **String Functions:** Use `CONCAT()` to display an instructor's full name.
* **Date Functions:** Use `YEAR()` to extract the enrollment year and `TIMESTAMPDIFF()` with `CURDATE()` to calculate elapsed years.
* **Window Functions:** Use `SUM() OVER (ORDER BY ...)` to calculate a running total of student enrollments by course.
* **Conditional Statements:** Use `CASE` to classify students as Senior or Junior based on the number of years since enrollment.
* **Table Modification:** Use `ALTER TABLE` to add the Salary column to the Instructor table.

---

## 🗃️ Database Relationships

The project uses primary key and foreign key constraints to connect the tables:

* **Department → Course:** `DepartmentID` connects each course to its department.
* **Department → Instructor:** `DepartmentID` connects each instructor to a department.
* **Student → Enrollment:** `StudentID` connects each enrollment record to a student.
* **Course → Enrollment:** `CourseID` connects each enrollment record to a course.

The Enrollment table links students and courses. These relationships help maintain referential integrity and keep related records connected.

---

## 📁 Project Structure

```text
Final Project/
│
├── Final project.txt
├── course.png
├── department.png
├── enrollment.png
├── instructore.png
├── student.png
└── readme.md
```

* **Final project.txt** → Contains the MySQL commands, table creation statements, sample records, SQL queries, and their terminal outputs.
* **README.md** → Contains the project description, technologies, table details, database relationships, and documentation.

---

## ▶️ How to Run the Project

1. Install **MySQL Server 8.0** or a compatible version.
2. Open MySQL Command Line Client or MySQL Workbench.
3. Connect to your MySQL server.
4. Open the `Final project.txt` file.
5. Execute the SQL statements in order, starting with database creation:

```sql
CREATE DATABASE FINAL_PROJECT;
USE FINAL_PROJECT;
```

6. Continue executing the table creation, data insertion, and query statements.

**Note:** Run the statements in the order provided because some tables depend on other tables through foreign key relationships.

---

## 🎯 Learning Outcomes

Through this project, the following concepts are practiced:

* Creating and managing a relational database.
* Designing tables with primary key and foreign key constraints.
* Inserting, retrieving, updating, and deleting records.
* Understanding relationships between students, courses, departments, and instructors.
* Retrieving data from multiple tables using joins.
* Writing subqueries and using aggregate functions.
* Applying string and date functions.
* Using `GROUP BY`, `HAVING`, and `DISTINCT`.
* Calculating running totals with window functions.
* Applying conditional logic using `CASE`.
* Modifying an existing table using `ALTER TABLE`.

---

## 👩‍💻 Conclusion

The **Final Project** project provides practical experience in creating and managing a relational database using MySQL. By working with five connected tables and applying different SQL operations and queries, the project demonstrates how student and academic information can be organized, maintained, and retrieved efficiently.
