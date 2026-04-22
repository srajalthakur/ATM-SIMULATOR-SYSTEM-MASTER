# 🏧 ATM Simulator System

A Java-based desktop application that simulates the working of an Automated Teller Machine (ATM). This project demonstrates core banking functionalities with a graphical user interface built using Java Swing and database connectivity via JDBC.

---

## 📌 Features

* 🔐 User Authentication (Login with PIN)
* 📝 Multi-step Account Registration
* 💰 Deposit Money
* 💸 Withdraw Money
* ⚡ Fast Cash Withdrawal
* 📊 Balance Enquiry
* 📄 Mini Statement (Transaction History)
* 🔄 PIN Change

---

## 🛠️ Technologies Used

* **Java** (Core + Swing for GUI)
* **JDBC** (Java Database Connectivity)
* **MySQL** (or any relational database)
* **JCalendar Library** (for date selection in forms)

---

## 📁 Project Structure

```
ASimulatorSystem/
│
├── Login.java              # User login screen
├── Signup.java             # Signup step 1
├── Signup2.java            # Signup step 2
├── Signup3.java            # Signup step 3
├── Transactions.java       # Main ATM menu
├── Deposit.java            # Deposit functionality
├── Withdrawl.java          # Withdraw money
├── FastCash.java           # Quick withdrawal
├── BalanceEnquiry.java     # Check balance
├── MiniStatement.java      # Transaction history
├── Pin.java                # Change PIN
├── conn.java               # Database connection
```

---

## 🚀 Getting Started

### Prerequisites

* Java JDK (8 or above)
* MySQL (or any database)
* IDE (NetBeans / IntelliJ IDEA / Eclipse)

---

### ⚙️ Setup Instructions

1. **Clone the repository**

   ```bash
   git clone https://github.com/your-username/atm-simulator-system.git
   ```

2. **Open the project in your IDE**

3. **Configure Database**

   * Open `conn.java`
   * Update:

     ```java
     String url = "jdbc:mysql://localhost:3306/your_db";
     String username = "your_username";
     String password = "your_password";
     ```

4. **Create Required Tables (Example)**

   ```sql
   CREATE TABLE signup (
       formno VARCHAR(20),
       name VARCHAR(50),
       dob VARCHAR(20),
       address VARCHAR(100)
   );

   CREATE TABLE bank (
       pin VARCHAR(10),
       date VARCHAR(50),
       type VARCHAR(20),
       amount VARCHAR(20)
   );
   ```

5. **Run the Application**

   * Start from `Login.java`

---

## 📚 Learning Outcomes

This project helps understand:

* Java Swing GUI development
* Event handling
* JDBC and database integration
* Object-oriented programming concepts

---

## 👨‍💻 Author

Srajal Singh

GitHub: https://github.com/srajalthakur

---
