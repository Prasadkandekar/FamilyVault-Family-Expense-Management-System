# 💰 FamWallet — Family Expense Management System

### **Project Summary**

**FamWallet** is a digital wallet platform designed for families to manage shared expenses, track spending, and maintain budgets. One member acts as the **admin**, managing permissions and setting budgets, while other members can log expenses. The system ensures financial transparency and goal-oriented budgeting through detailed analytics.

---

## 🚀 Tech Stack

**Frontend:** React, Axios, Recharts, Tailwind CSS
**Backend:** Core Java (with Java HTTPServer / SparkJava), JDBC
**Database:** NeonDB (PostgreSQL Cloud DB)
**Version Control:** Git & GitHub
**Deployment (Optional):** Render / Vercel

---

## 🏗️ Architecture Overview

```
React (Frontend)
   ↓ (Axios calls)
Core Java Backend (REST simulation)
   ↓ (JDBC)
NeonDB (PostgreSQL)
```

* **React** handles UI rendering, data visualization, and API interaction.
* **Core Java** implements business logic, REST-like endpoints, and DB connectivity.
* **NeonDB** stores users, wallets, transactions, and budgets.

---

## 🧩 Core Modules

| Module                       | Description                                          |
| ---------------------------- | ---------------------------------------------------- |
| **User Management**          | Register/login family members; one acts as admin.    |
| **Wallet Management**        | Create wallet, set family budget, define categories. |
| **Transaction Tracking**     | Log transactions, view by category/date/member.      |
| **Analytics Dashboard**      | Display charts (monthly expenses, remaining budget). |
| **Admin Controls**           | Restrict access, approve/reject expenses.            |
| **Notifications (optional)** | Alert users when nearing budget limits.              |

---

## 🛠️ Phase-wise Roadmap

### **Phase 1: Core Java Simulation (Offline)**

**Goal:** Build logic without DB or UI.

* Create classes: `Wallet`, `FamilyMember`, `Transaction`, `Budget`.
* Add methods:

  * `addMember()`, `addTransaction()`, `getSummary()`
  * `calculateRemainingBudget()`
* Simulate input/output via console.

**Output:** Working simulation of family wallet flow.

---

### **Phase 2: Database Integration (NeonDB)**

**Goal:** Persist and fetch data from PostgreSQL.

* Set up NeonDB and get credentials.
* Create tables:

  * `members(id, name, role, email)`
  * `wallets(id, admin_id, budget, created_at)`
  * `transactions(id, member_id, category, amount, date, description)`
* Connect via JDBC:

```java
Connection conn = DriverManager.getConnection(
  "jdbc:postgresql://<neon-host>/<db_name>", "<user>", "<password>");
```

* Implement CRUD operations.

**Output:** Backend now saves and retrieves data from NeonDB.

---

### **Phase 3: REST API Creation (Core Java)**

**Goal:** Expose endpoints for frontend.

* Use Java’s built-in HTTPServer or SparkJava.
* Define endpoints:

  * `POST /api/members` → Add member
  * `POST /api/transactions` → Add transaction
  * `GET /api/transactions/:walletId` → Fetch wallet transactions
  * `GET /api/summary/:walletId` → Fetch analytics summary
* Return JSON responses using manual string formatting or `org.json`.

**Output:** REST-like API layer for React to consume.

---

### **Phase 4: React Frontend Integration**

**Goal:** Build dashboard for wallet visualization.

* **Components:**

  * `LoginPage` — basic login simulation
  * `Dashboard` — show total, spent, remaining budget
  * `Transactions` — add/view expenses
  * `FamilyMembers` — show members list
* **Libraries:**

  * `Axios` → connect to backend
  * `Recharts` → bar/pie charts for insights
  * `Tailwind/MUI` → clean, responsive UI

**Output:** Fully functional frontend connected to Java backend.

---

### **Phase 5: Enhancement & Polish**

**Optional features:**

* Add JWT or token-based login simulation.
* Category-based expense analysis (food, bills, education, etc.).
* Budget alerts (email or UI pop-up).
* Export to CSV.

---

## 🧾 Example Folder Structure

```
FamWallet/
├── backend-java/
│   ├── src/
│   │   ├── models/
│   │   │   ├── Wallet.java
│   │   │   ├── FamilyMember.java
│   │   │   └── Transaction.java
│   │   ├── services/
│   │   │   ├── WalletService.java
│   │   │   └── TransactionService.java
│   │   └── MainServer.java
│   ├── db/
│   │   └── DbConnection.java
│   └── pom.xml (if using Maven)
│
└── frontend-react/
    ├── src/
    │   ├── components/
    │   ├── pages/
    │   ├── services/api.js
    │   └── App.jsx
    ├── package.json
    └── tailwind.config.js
```

---

## 🎯 Final Deliverables

* **Java Backend:** REST APIs connected to NeonDB.
* **React Frontend:** Interactive dashboard.
* **Readme Documentation:** Setup instructions + features.
* **GitHub Repository:** Clean commits with logical feature branches.

---

## 🧠 Resume Summary Example

> **FamWallet — Family Expense Tracker (Java + React + NeonDB)**
>
> * Developed a full-stack wallet system where families track and manage shared expenses.
> * Built backend logic in Core Java with JDBC integration to NeonDB.
> * Designed a React dashboard with data visualization and dynamic budgeting.
> * Focused on clean OOP architecture, modular design, and financial insights.

---

## 🧭 Future Scope

* Mobile app version with React Native.
* AI-based budget recommendations.
* Integration with payment APIs (e.g., Razorpay Sandbox).
* Voice assistant for adding expenses.

---

### 🏁 Goal

By completing this project, you’ll demonstrate **OOP design**, **database integration**, **RESTful logic**, and **frontend visualization** — a solid full-stack foundation for EdgeVerve Finacle PDA or similar product roles.
