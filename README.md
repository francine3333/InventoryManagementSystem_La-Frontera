# Inventory Management System – La Frontera Restaurant

A web-based **Inventory Management System** developed for **La Frontera Restaurant (UST)** using **PHP, HTML, CSS, and MySQL**. The system streamlines restaurant operations by managing inventory, products, orders, and reports through an easy-to-use interface.

## Overview

The Inventory Management System was built to help restaurant staff efficiently monitor stock levels, manage products, process customer orders, and generate operational reports. By replacing manual inventory tracking, the system improves accuracy, reduces stock management errors, and supports day-to-day restaurant operations.

---

## Features

### User Authentication

* User registration
* Secure login and logout
* Forgot password functionality
* User profile management

### Inventory Management

* Add inventory items
* Edit inventory records
* Delete inventory items
* Monitor available stock

### Product Management

* Add new menu products
* Edit existing products
* Delete products
* View product catalog

### Order Management

* Create customer orders
* Process orders
* Complete orders
* Cancel orders
* View ordered products

### Reports

* Generate inventory reports
* Monitor restaurant inventory status
* View operational summaries

---

## Technologies Used

* **Frontend**

  * HTML5
  * CSS3

* **Backend**

  * PHP

* **Database**

  * MySQL

---

## Project Structure

```text
├── config.php
├── login.php
├── signup.php
├── logout.php
├── forget_password.php
├── profile.php
│
├── InventoryPage.php
├── ProductPage.php
├── OrderPage.php
├── MenuPage.php
├── reports.php
│
├── add_inventory.php
├── edit_inventory.php
├── delete_inventory.php
│
├── add_product.php
├── edit_product.php
├── delete_product.php
│
├── add_order.php
├── order_process.php
├── order_products.php
├── complete_order.php
├── cancel_order.php
│
├── style.css
├── user_database.sql
└── la_frontera_image.jpg
```

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/francine3333/InventoryManagementSystem_La-Frontera.git
```

### 2. Move the project

Copy the project folder into your web server directory.

Example for XAMPP:

```text
xampp/htdocs/
```

### 3. Import the database

* Open **phpMyAdmin**
* Create a new database
* Import the provided:

```text
user_database.sql
```

### 4. Configure the database

Update the database credentials in:

```php
config.php
```

Example:

```php
$host = "localhost";
$username = "root";
$password = "";
$database = "your_database_name";
```

### 5. Run the application

Start:

* Apache
* MySQL

Then visit:

```text
http://localhost/InventoryManagementSystem_La-Frontera/
```

---

## System Modules

* User Authentication
* Inventory Management
* Product Management
* Order Processing
* Reports Dashboard

---

## Project Objectives

* Digitize restaurant inventory management
* Reduce manual stock tracking
* Improve inventory accuracy
* Simplify order processing
* Provide real-time operational reports

---

## Developer

**Rischa Francine C. Lastimosa**

GitHub: https://github.com/francine3333

---

## 📄 License

This project was developed for educational purposes as part of an academic software development project. Feel free to explore and learn from the source code.
