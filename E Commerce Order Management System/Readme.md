# E-Commerce Order Management System – SQL Project

## 📌 Project Description

**E-Commerce Order Management System** is a relational database project developed using **MySQL**. It demonstrates how product, category, customer, order, payment, and shipping information can be stored, managed, and retrieved using SQL.

The project uses seven related tables: **Categories, Products, Customers, Orders, Order_Items, Payments, and Shipping**. It covers database creation, table creation, data insertion, CRUD operations, table relationships, joins, subqueries, aggregate functions, string and date functions, window functions, and conditional statements.

---

## 🛠️ Technologies Used

* MySQL 8.0.46
* SQL (Structured Query Language)
* Primary Key and Foreign Key Constraints
* DDL Commands (`CREATE`)
* DML Commands (`INSERT`, `UPDATE`, `DELETE`)
* DQL Command (`SELECT`)
* Joins (`INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`)
* Subqueries
* Aggregate Functions (`SUM()`, `AVG()`, `MAX()`, `MIN()`, `COUNT()`)
* String Functions (`UPPER()`, `TRIM()`, `REPLACE()`)
* Date Functions (`CURDATE()`, `DATE_SUB()`, `DATEDIFF()`, `DATE_FORMAT()`, `MONTH()`)
* Window Functions (`RANK() OVER`, `SUM() OVER`, `COUNT() OVER`)
* `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`, `IN`, and `CASE`

---

## ✨ Features

1. Create and select the `EXAM` database.
2. Store product category information.
3. Manage product details, including names, category IDs, prices, stock quantities, and added dates.
4. Maintain customer details, including names, email addresses, phone numbers, addresses, and registration dates.
5. Record customer orders, order dates, total amounts, and order statuses.
6. Store order item details, including product IDs, quantities, and subtotals.
7. Maintain payment details and shipping information for orders.
8. Perform Create, Read, Update, and Delete (CRUD) operations.
9. Retrieve records using conditions, filters, sorting, and grouping.
10. Combine related information using SQL joins and subqueries.
11. Analyze sales and orders using aggregate and date functions.
12. Calculate rankings and running totals and classify customers and products using `CASE` statements.

---

## 📚 Tables

### 1. Categories Table

Stores product category information, including category ID and category name.

**Columns:**
* `CATEGORY_ID` – Primary key with auto-increment.
* `CATEGORY_NAME` – Name of the product category.

![Categories Output](categories.png)

### 2. Products Table

Stores product information, including product name, category, price, available stock, and added date.

**Columns:**
* `PRODUCT_ID` – Primary key with auto-increment.
* `NAME` – Product name.
* `CATEGORY_ID` – Foreign key referencing the Categories table.
* `PRICE` – Price of the product.
* `STOCK_QUANTITY` – Available stock quantity.
* `ADDED_DATE` – Date when the product was added.

![Products Output](products.png)

### 3. Customers Table

Stores customer information, including name, email, phone number, address, and registration date.

**Columns:**
* `CUSTOMER_ID` – Primary key with auto-increment.
* `NAME` – Customer's name.
* `EMAIL` – Customer's email address.
* `PHONENUMBER` – Customer's phone number.
* `ADDRESS` – Customer's address.
* `REGISTRATION_DATE` – Customer's registration date.

![Customers Output](customers.png)

### 4. Orders Table

Stores order information, including customer ID, order date, total amount, and order status.

**Columns:**
* `ORDER_ID` – Primary key with auto-increment.
* `CUSTOMER_ID` – Foreign key referencing the Customers table.
* `ORDER_DATE` – Date when the order was placed.
* `TOTAL_AMOUNT` – Total amount of the order.
* `STATUS` – Order status (`PENDING`, `SHIPPED`, `DELIVERED`, or `CANCELLED`).

![Orders Output](orders.png)

### 5. Order_Items Table

Stores the products included in each order, along with their quantities and subtotals.

**Columns:**
* `ORDER_ITEM_ID` – Primary key with auto-increment.
* `ORDER_ID` – Foreign key referencing the Orders table.
* `PRODUCT_ID` – Foreign key referencing the Products table.
* `QUANTITY` – Quantity of the product ordered.
* `SUBTOTAL` – Subtotal amount for the order item.

![Order Items Output](order_items.png)

### 6. Payments Table

Stores payment information for orders, including payment date, method, and status.

**Columns:**
* `PAYMENT_ID` – Primary key with auto-increment.
* `ORDER_ID` – Foreign key referencing the Orders table.
* `PAYMENT_DATE` – Date of payment.
* `PAYMENT_METHOD` – Payment method (`CREDIT CARD`, `PAYPAL`, or `UPI`).
* `PAYMENT_STATUS` – Payment status (`PAID`, `PENDING`, or `FAILED`).

![Payments Output](payments.png)

### 7. Shipping Table

Stores shipping and delivery information for orders.

**Columns:**
* `SHIPPING_ID` – Primary key with auto-increment.
* `ORDER_ID` – Foreign key referencing the Orders table.
* `SHIPPING_DATE` – Date when the order was shipped.
* `DELIVERY_DATE` – Date when the order was delivered.
* `SHIPPIPNG_STATUS` – Shipping status (`DISPATCHED`, `IN TRANSIT`, or `DELIVERED`).

![Shipping Output](shipping.png)

---

## 🔗 SQL Queries and Concepts Demonstrated

The project includes queries that demonstrate:

* **CRUD Operations:** Insert, retrieve, update, and delete records in the tables.
* **Filtering:** Retrieve records using `WHERE`, `AND`, `OR`, `NOT`, and date conditions.
* **Sorting and Grouping:** Use `ORDER BY`, `GROUP BY`, and `HAVING` to sort and group records.
* **Aggregate Functions:** Calculate total revenue, average order value, maximum and minimum values, and record counts using `SUM()`, `AVG()`, `MAX()`, `MIN()`, and `COUNT()`.
* **Joins:** Use `INNER JOIN`, `LEFT JOIN`, and `RIGHT JOIN` to combine customer, order, product, category, payment, and shipping information. MySQL does not directly support `FULL OUTER JOIN`; the equivalent result can be obtained using joins with `UNION` or an appropriate `LEFT JOIN` query for unmatched records.
* **Subqueries:** Use nested queries to retrieve orders, customers, and products based on results from another query.
* **Date Functions:** Use `MONTH()`, `DATE_SUB()`, `DATEDIFF()`, and `DATE_FORMAT()` to filter and format dates and calculate delivery time.
* **String Functions:** Use `UPPER()`, `TRIM()`, and `REPLACE()` to manipulate product names, customer names, and email values.
* **Window Functions:** Use `RANK() OVER`, `SUM() OVER`, and `COUNT() OVER` to calculate customer rankings, cumulative revenue, and running totals.
* **Conditional Statements:** Use `CASE` to assign customer loyalty status and categorize products based on sales.
* **Table Relationships:** Use primary key and foreign key constraints to connect categories, products, customers, orders, order items, payments, and shipping records.

---

## 🗃️ Database Relationships

The project uses primary key and foreign key constraints to connect the tables:

* **Categories → Products:** `CATEGORY_ID` connects each product to its category.
* **Customers → Orders:** `CUSTOMER_ID` connects each order to its customer.
* **Orders → Order_Items:** `ORDER_ID` connects each order item to an order.
* **Products → Order_Items:** `PRODUCT_ID` connects each order item to a product.
* **Orders → Payments:** `ORDER_ID` connects each payment to an order.
* **Orders → Shipping:** `ORDER_ID` connects each shipping record to an order.

The Order_Items table connects products and orders. These relationships help maintain referential integrity and keep related records connected.

---

## 📁 Project Structure

```text
E-Commerce Order Management System/
│
├── E COMMERCE ORDER MANAGEMENT SYSTEM.txt
├── categories.png
├── products.png
├── customers.png
├── orders.png
├── order_items.png
├── payments.png
├── shipping.png
└── Readme.md
```

* **E COMMERCE ORDER MANAGEMENT SYSTEM.txt** → Contains the MySQL commands, table creation statements, sample records, SQL queries, and their terminal outputs.
* **Table screenshots (.png)** → Can contain the output of each table for project documentation.
* **README.md** → Contains the project description, technologies, table details, database relationships, and documentation.

---

## ▶️ How to Run the Project

1. Install **MySQL Server 8.0** or a compatible version.
2. Open MySQL Command Line Client or MySQL Workbench.
3. Connect to your MySQL server.
4. Open the `E COMMERCE ORDER MANAGEMENT SYSTEM.txt` file.
5. Execute the SQL statements in order, starting with database creation:

```sql
CREATE DATABASE EXAM;
USE EXAM;
```

6. Continue executing the table creation, data insertion, and query statements.

**Note:** Run the statements in the order provided because some tables depend on other tables through foreign key relationships. If the database or tables already exist, do not execute the creation and insertion statements again unless you intend to create a fresh copy of the project.

---

## 🎯 Learning Outcomes

Through this project, the following concepts are practiced:

* Creating and managing a relational database.
* Designing tables with primary key and foreign key constraints.
* Inserting, retrieving, updating, and deleting records.
* Understanding relationships between categories, products, customers, orders, payments, and shipping.
* Retrieving data from multiple tables using joins.
* Writing subqueries and using aggregate functions.
* Applying string and date functions.
* Using `GROUP BY`, `HAVING`, `ORDER BY`, and `LIMIT`.
* Calculating rankings and running totals with window functions.
* Applying conditional logic using `CASE`.
* Maintaining referential integrity using foreign key constraints.

---

## 👩‍💻 Conclusion

The **E-Commerce Order Management System** project provides practical experience in creating and managing a relational database using MySQL. By working with seven connected tables and applying different SQL operations and queries, the project demonstrates how product, customer, order, payment, and shipping information can be organized, maintained, and retrieved efficiently.

---
