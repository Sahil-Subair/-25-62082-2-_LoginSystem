# -25-62082-2-_LoginSystem

## Project Environment & Configuration
This application is a standard C# WinForms desktop system connected to a SQL Server database, designed to replace a flawed legacy codebase with secure ADO.NET access patterns.

* **Development Environment**: Microsoft Visual Studio 2022
* **Target Framework**: .NET Framework 4.7.2 / .NET 8 WinForms
* **Database Engine**: Microsoft SQL Server (LocalDB / Express Edition)
* **Configuration Management**: Centralized inside App.config under the connection strings element. Form classes retrieve connection settings dynamically using the configuration manager, completely eliminating hardcoded connection strings.

---

## How I Created the Database and Table

To set up the storage for this project, I created the database and schema using SQL Server Object Explorer inside Visual Studio and verified it in SSMS. I wrote out a dedicated SQL script rather than relying on GUI table designers to ensure the setup is clean, repeatable, and easy to grade.

### 1. Initializing the Database
I created a fresh database named 25-62082-2_LoginDB on my local server instance (MSSQLLocalDB). This keeps all user records isolated in a dedicated container rather than using default system databases.

### 2. Designing the User Table Structure (dbo.Users)
When creating the dbo.Users table, I focused on data integrity and security constraints right at the database layer:
* **Auto-Incrementing ID (UserID)**: Configured as an integer primary key with identity auto-incrementation, ensuring every registered user gets a unique numerical ID.
* **Unique Username Constraint (Username)**: Set as non-null with a strict UNIQUE key constraint so SQL Server automatically blocks duplicate account registrations.
* **Secure Password Column (PasswordHash)**: Allocated a wide string column specifically formatted to hold 64-character hexadecimal SHA-256 hash digests instead of raw passwords.
* **Profile Fields (Email & FullName)**: Defined standard non-null fields to store user information for personalized greetings and contact details.
* **Automatic Timestamps (CreatedAt)**: Applied a default database function constraint (GETDATE()) to automatically record the exact date and time an account is created without needing C# code to pass it manually.

### 3. Saving the Script (Schema.sql)
Once the structure was verified, I saved the creation commands into a single file named Schema.sql in the project root directory. This allows anyone running the project to recreate the exact database environment with one click.


### Schema.sql


CREATE DATABASE [25-62082-2_LoginDB];
GO

USE [25-62082-2_LoginDB];
GO

CREATE TABLE [dbo].[Users]
(
    [UserID] INT IDENTITY(1,1) NOT NULL PRIMARY KEY,
    [Username] NVARCHAR(50) NOT NULL,
    [PasswordHash] NVARCHAR(200) NOT NULL,
    [Email] NVARCHAR(100) NOT NULL,
    [FullName] NVARCHAR(100) NOT NULL,
    [CreatedAt] DATETIME NOT NULL DEFAULT GETDATE(),

  CONSTRAINT UQ_Users_Username UNIQUE ([Username])
);
GO


## Application Architecture & Workflow

I built this system with a clean separation of concerns to keep database interactions, security logic, and UI forms organized across dedicated classes. All database operations are routed through `DatabaseHelper.cs`, which dynamically pulls our connection string from `App.config` to prevent hardcoded credentials. For security, I built `SecurityHelper.cs`, which receives any raw password string and converts it into a 64-character SHA-256 cryptographic hash digest before it ever touches the database layer.

When a user registers on `RegistrationForm`, my code first validates that no fields are blank, passwords match and meet the 6-character length requirement, and the email format is valid. Before saving anything, `btnRegister_Click` executes a parameterized query using `ExecuteScalar()` to check if the username is already taken in `dbo.Users`. If the handle is available, the method hashes the password using `SecurityHelper` and inserts the new user profile using a parameterized `ExecuteNonQuery()` statement.

During login on `LoginForm`, `btnLogin_Click` hashes the entered password and executes a parameterized `@Username` lookup query. The database reader retrieves the stored hash digest and compares it directly against the newly computed hash. If they match, the attempt counter resets and `HomeForm` opens with a personalized welcome greeting displaying the user's full name. If authentication fails three consecutive times, the system alerts the user and sets `btnLogin.Enabled = false` to block further brute-force attempts.

To handle logout cleanly without leaving orphan processes running in background memory, I passed a reference of the master `LoginForm` into `HomeForm` during initialization. When the user clicks logout, `btnLogout_Click` invokes a custom `ClearAndShow()` method on the parent form—which empties the input fields and resets focus back to the username box—and immediately executes `this.Close()` on `HomeForm` for a safe session exit.


## Password Hashing & Security Rationale

To secure user credentials, I implemented cryptographic password hashing using the SHA-256 algorithm inside `SecurityHelper.cs`. Whenever a user submits a password during registration or login, my code takes the raw string, converts it to UTF-8 bytes, and runs it through the hashing function to generate a unique 64-character hexadecimal string. This hash digest is the only value stored in the database or used during login verification. The plain-text password is processed in memory and discarded immediately, ensuring that raw passwords are never saved anywhere in our system.

Storing plain-text passwords in a database is unacceptable because it creates a massive, unnecessary security risk. If a database is ever compromised, leaked, or accessed by unauthorized personnel, plain-text passwords expose every single user account immediately. Since many people reuse passwords across different platforms, a breach on one database can compromise their email, banking, or social accounts. By storing irreversible SHA-256 hashes instead, an attacker who gains access to our database table only sees meaningless hash strings, keeping real user passwords completely protected.


## SQL Injection Demonstration & Security Fix

To demonstrate how dangerous dynamic queries are and how to properly secure them, I analyzed the SQL injection flaw in the legacy setup and updated my project to use parameterized queries to completely block the vulnerability.

### 1. The Vulnerable Dynamic Approach
In the legacy implementation, input text from the username and password textboxes was concatenated directly into a dynamic SQL command string. This allowed user input to directly alter the underlying structure of the SQL command sent to the database.

### 2. The Exploit Input Payload
* **Username Field**: `admin`
* **Password Field**: `' OR '1'='1`

### 3. How the Exploit Bypasses Security
When the input is concatenated directly into the query, the single quote in the password field breaks out of the intended SQL string boundary. SQL Server interprets `OR '1'='1` as active boolean command logic rather than literal text. Because `'1'='1'` is always true, the database evaluates the entire lookup clause as true and returns the user record, allowing an attacker to log in without knowing the actual password.

### 4. The Fixed Parameterized Approach
In my solution, I removed string concatenation entirely and implemented parameterized query execution. Instead of embedding user inputs into the command string, the query uses named parameter placeholders, and input values are attached separately through the command object's parameter collection.

### 5. Why Parameters Stop SQL Injection
Parameterized queries prevent injection because SQL Server separates the execution command logic from user data. The database engine compiles the SQL query structure **before** inserting parameter values. When a payload containing single quotes or SQL keywords is passed through a parameter, the database engine treats the entire string strictly as a literal text value rather than executable SQL syntax. Control characters lose their structural meaning, causing the attack payload to fail safely as an incorrect password attempt.

## Screenshots

<img width="689" height="555" alt="1" src="https://github.com/user-attachments/assets/5172a773-ecbe-409b-80d6-b8c2efc8a78f" />


<img width="354" height="246" alt="2" src="https://github.com/user-attachments/assets/db4cd3db-b22a-4848-9316-b797eb639e6d" />


<img width="318" height="319" alt="3" src="https://github.com/user-attachments/assets/11146cf9-b801-494f-9378-bcd111b959b2" />


<img width="376" height="395" alt="4" src="https://github.com/user-attachments/assets/6c011c06-b925-43aa-9004-174aaef172b0" />


<img width="266" height="246" alt="5" src="https://github.com/user-attachments/assets/48d2cdb5-8e85-478f-b424-e4852a1104d0" />


<img width="801" height="482" alt="6" src="https://github.com/user-attachments/assets/e54c0c67-d03b-4222-800e-625196d61fb2" />


<img width="350" height="391" alt="7" src="https://github.com/user-attachments/assets/c5927991-5741-4a2a-8228-c44a3d360f3d" />


## Problems I Hit & How I Solved Them

Building this project wasn't completely smooth sailing, and I ran into a couple of frustrating technical roadblocks while wiring up the form events and database bindings. Here is how I debugged and resolved them:

### 1. DataGridView Was Completely Blank
* **The Issue**: After writing my data adapter and data table logic to display registered users on the grid view, the window opened up completely empty with no data rows showing. I double-checked my SQL Server database and verified that user records existed, but I couldn't figure out why the grid view wasn't rendering anything on screen.
* **How I Solved It**: I couldn't figure out why the GridView wasn't showing anything, so I took help from Gemini to debug my form lifecycle. Gemini pointed out that Visual Studio Designer had automatically generated a duplicate, empty event handler in the background designer file, which caused my actual data loading method to be skipped entirely on startup. Following Gemini's advice, I called the user fetching method directly inside the form's constructor so data loads immediately whenever the window is initialized.

### 2. Orphan Background Processes on Logout
* **The Issue**: Originally, clicking the logout button created a brand-new instance of the login form while hiding the home screen. This caused hidden form instances to linger in system memory, keeping the application running in the background even after closing the main window.
* **How I Solved It**: I refactored the form navigation to pass a reference of the original login form into the home screen when opening it. On logout, the home screen calls a custom reset method on that original parent reference—clearing inputs and setting keyboard focus back to the username field—and then immediately closes itself to ensure a clean, memory-safe session exit.
