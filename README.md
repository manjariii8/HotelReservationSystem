# 🏨 Hotel Reservation System

A **Java Console-Based Hotel Reservation System** that allows users to manage hotel room reservations using **JDBC** and **MySQL**. The application provides a simple command-line interface for performing CRUD (Create, Read, Update, Delete) operations on hotel reservations.

---

## 📌 Features

* Reserve a hotel room
* View all reservations
* Search room number using Reservation ID and Guest Name
* Update an existing reservation
* Delete a reservation
* MySQL database integration using JDBC
* Interactive console-based menu

---

## 🛠️ Tech Stack

* **Language:** Java
* **Database:** MySQL
* **Connectivity:** JDBC (Java Database Connectivity)
* **IDE:** IntelliJ IDEA / Eclipse / VS Code

---

## 📂 Project Structure

```
HotelReservationSystem/
│
├── HotelReservationSystem.java
├── README.md
└── hotel_db (MySQL Database)
```

---

## 🗄️ Database Setup

### Create Database

```sql
CREATE DATABASE hotel_db;
USE hotel_db;
```

### Create Table

```sql
CREATE TABLE reservations (
    reservation_id INT PRIMARY KEY AUTO_INCREMENT,
    guest_name VARCHAR(100) NOT NULL,
    room_number INT NOT NULL,
    contact_number VARCHAR(20) NOT NULL,
    reservation_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## ⚙️ Configure Database

Update the following credentials in the Java file according to your MySQL configuration:

```java
private static final String url = "jdbc:mysql://localhost:3306/hotel_db";
private static final String username = "root";
private static final String password = "your_password";
```

---

## 📦 JDBC Driver

Make sure the **MySQL Connector/J** JAR is added to your project.

Example:

```
mysql-connector-j-9.x.x.jar
```

If you're using Maven:

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>9.0.0</version>
</dependency>
```

---

## ▶️ How to Run

1. Clone the repository.

```bash
git clone https://github.com/manjariii8/HotelReservationSystem.git
```

2. Open the project in your preferred Java IDE.

3. Add the MySQL JDBC Driver.

4. Create the database and table using the SQL script above.

5. Update your database username and password.

6. Run:

```
HotelReservationSystem.java
```

---

## 📋 Menu

```
Hotel Management System

1. Reserve a Room
2. View Reservations
3. Get Room Number
4. Update Reservation
5. Delete Reservation
0. Exit
```

---

## 📸 Sample Output

```
Hotel Management System

1. Reserve a Room
2. View Reservations
3. Get Room Number
4. Update Reservation
5. Delete Reservation
0. Exit

Choose an option: 1

Enter guest name: John
Enter room number: 101
Enter contact number: 9876543210

Reservation successful!
```

---

## 🚀 Future Improvements

* Use PreparedStatement instead of Statement to prevent SQL Injection.
* Add room availability checking.
* Implement customer login and admin login.
* Validate user input.
* Add payment module.
* Store passwords securely using hashing.
* Generate reservation receipts.
* Export reservation reports.
* Build a GUI using Java Swing or JavaFX.
* Develop a web version using Spring Boot.

---

## 🔒 Security Note

This project currently uses SQL queries with `Statement`, which makes it vulnerable to SQL Injection. For production-level applications, it is recommended to replace all SQL statements with `PreparedStatement`.

---

## 👩‍💻 Author

**Manjari Tripathi**

Backend & Java Developer

* Java
* JDBC
* MySQL
* SQL
* Object-Oriented Programming

---

## 📄 License

This project is intended for learning and educational purposes.
