# 🎓 Student Management System

[![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white)](https://www.java.com/)
[![MySQL](https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Apache NetBeans](https://img.shields.io/badge/Apache_NetBeans-1B6AC6?style=for-the-badge&logo=apache&logoColor=white)](https://netbeans.apache.org/)

A robust, desktop-based GUI application designed to streamline the administration of student records. Built with Advanced Java (Swing) and integrated with a MySQL database via JDBC, this project demonstrates core Object-Oriented Programming (OOP) principles, database connectivity, and user interface design.

## ✨ Key Features
*   **CRUD Operations:** Seamlessly add, view, update, and delete student records directly from the database.
*   **Graphical User Interface (GUI):** Intuitive desktop interface built using Java Swing for easy data entry and navigation.
*   **Database Integration:** Persistent data storage using MySQL with secure, modular connection handling.
*   **State Management:** Real-time reflection of database changes on the application dashboard.

## 🛠️ Tech Stack
*   **Language:** Java (JDK)
*   **GUI Framework:** Java Swing / AWT
*   **Database:** MySQL Server
*   **Database Connectivity:** JDBC (Java Database Connectivity)
*   **IDE:** Apache NetBeans

## 🚀 Local Setup & Installation

Follow these steps to run the application locally on your machine.

### 1. Prerequisites
*   Java Development Kit (JDK) 8 or higher installed.
*   MySQL Server installed and running.
*   Apache NetBeans IDE installed.
*   MySQL JDBC Driver (`mysql-connector-java.jar`).

### 2. Database Configuration
1. Open your MySQL client (e.g., MySQL Workbench or CLI).
2. Create a new database for the project (e.g., `student_management`).
3. Create the necessary `students` table (ensure columns match the fields in the Java application).
4. Update the database credentials inside the codebase. Navigate to `src/db/MyConnection.java` and ensure the database URL, username, and password match your local MySQL configuration.

### 3. Running the Application
1. Clone the repository:
   ```bash
   git clone https://github.com/kumarhimanshu3132/Student-Management-System.git
   ```
Open Apache NetBeans.

Go to File > Open Project and select the cloned StudentManagement folder.

Right-click the project folder in the NetBeans project explorer, select Properties > Libraries, and add the MySQL JDBC Driver .jar file to the Compile/Run classpath.

Locate Home.java in the src/student/ package.

Right-click Home.java and select Run File (or press Shift+F6).

📂 Project Architecture
src/db/MyConnection.java: Manages the JDBC connection strings and database authentication.

src/student/: Contains the core application logic, models, and Swing UI components (Home.form / Home.java).
