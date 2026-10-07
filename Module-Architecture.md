# 🏢 Mess Manager — Technical Architecture & Design Document

> 🟦 **Production-Quality C++ / Qt6 Desktop Application Architecture**
> Designed for a **5-developer undergraduate team** executing clean OOP, Layered Architecture, and separation of concerns.

---

## 🎨 Visual Architecture Overview

```text
┌────────────────────────────────────────┐
│ 🔵 Presentation Layer (Qt GUI)         │
│ (QWidgets, QDialogs, Views, Layouts)   │
└───────────────────┬────────────────────┘
                    │ (Calls Service Interface)
                    ▼
┌────────────────────────────────────────┐
│ 🟢 Service Layer (Business Logic)      │
│ (Validation, Calculations, Rules)      │
└───────────────────┬────────────────────┘
                    │ (Calls Repository Interface)
                    ▼
┌────────────────────────────────────────┐
│ 🟠 Repository Layer (Data Access)      │
│ (QSqlQuery, Prepared Statements)       │
└───────────────────┬────────────────────┘
                    │ (Executes SQL)
                    ▼
┌────────────────────────────────────────┐
│ 🟣 SQLite Database Engine              │
│ (Persistent Data)                      │
└────────────────────────────────────────┘
```

> ⬇️ Communication across layers is **strictly unidirectional (downward)**. The GUI layer never communicates directly with the Repository layer or the SQLite database. Transversal data containers (Value Objects / Models) move upward and downward through the layers without carrying business logic or framework-specific UI dependencies.

---

## 🛑 Layer Responsibilities & Strict Boundaries

| Layer | 🟢 Permitted Operations | 🔴 Prohibited Operations | 🧰 Primary C++ / Qt Types |
|---|---|---|---|
| 🔵 **Presentation (GUI)** | Rendering UI elements, capturing user inputs, triggering service calls, binding model data to views (`QTableWidget`), displaying messages via `QMessageBox`. | Executing SQL queries, containing calculation rules (e.g., meal rate logic), directly instantiating repository classes. | `QWidget`, `QMainWindow`, `QDialog`, `QTableView`, `QObject` signals/slots |
| 🟢 **Service (Logic)** | Validating payload state, executing domain calculations, managing multi-repository transactions, throwing domain exceptions. | Directly including `<QSqlQuery>`, returning raw SQL result sets, referencing Qt UI classes (`QWidget`, `QMessageBox`). | Pure C++ classes, `std::vector`, `std::optional`, `QString`, `QDateTime` |
| 🟠 **Repository (Data)** | Executing prepared `QSqlQuery` statements, mapping database records to C++ Model entities, handling database transactions. | Performing business calculations, validating UI logic, emitting UI signals, holding UI state. | `QSqlDatabase`, `QSqlQuery`, `QSqlError`, C++ Model Entities |
| 🟣 **SQLite Database** | Storing persistent relational data, maintaining foreign key constraints, guaranteeing ACID compliance. | Storing unhashed plain text passwords, executing triggers with core business logic. | SQLite 3 engine managed via `QSqlDatabase` (QSQLITE driver) |

---

## 🗺️ Complete Module Map

```text
                      ┌────────────────────────┐
                      │ 🛠️ Shared Utilities    │
                      │ (DatabaseManager, etc) │
                      └───────────▲────────────┘
                                  │
    ┌─────────────────────────────┼─────────────────────────────┐
    │                             │                             │
┌───────┴───────┐           ┌───────┴───────┐           ┌───────┴────────┐
│ 🔑 Auth       │           │ 📊 Dashboard  │           │ 🗄️ Shared Repos│
│    Module     │           │    Module     │           │ (Data Access)  │
└───────▲───────┘           └───────▲───────┘           └───────▲────────┘
        │                           │                           │
        ├───────────────────────────┼───────────────────────────┤
        │                           │                           │
┌───────┴───────┐           ┌───────┴───────┐           ┌───────┴───────┐
│ 👥 Member     │           │ 🍱 Meal       │           │ 💸 Expense    │
│  Management   │           │  Management   │           │  Management   │
└───────────────┘           └───────▲───────┘           └───────▲───────┘
                                    │                           │
                                    └─────────────┬─────────────┘
                                                  │
                                         ┌────────┴────────┐
                                         │ 🧮 Bill Calc    │
                                         │  & Ledger       │
                                         └────────▲────────┘
                                                  │
                                         ┌────────┴────────┐
                                         │ 📑 Monthly      │
                                         │    Reports      │
                                         └─────────────────┘
```

---

## 📦 Module-by-Module Architecture

### 🔑 Module 1: Authentication

- 🎯 **Purpose:** Manages user identity verification, user account creation, and session access control.
- 📋 **Responsibilities:** Verifying user credentials, securely hashing and salting passwords (SHA-256 with salt), managing active user session token/state.
- ✨ **Main Features:** User Login, Logout, Change Password, Create Admin/Manager Account.
- 🧱 **Main Entities:** `User` (id, username, passwordHash, salt, role, createdAt).
- 🖥️ **Main UI Components:** `LoginDialog`, `UserProfileWidget`.
- ⚙️ **Service Classes:** `AuthService`.
- 🗄️ **Repository Classes:** `UserRepository`.
- 🧩 **Important Methods:**
  - `AuthService::authenticate(QString username, QString password) -> std::optional<User>`
  - `AuthService::changePassword(int userId, QString oldPassword, QString newPassword) -> bool`
  - `UserRepository::findByUsername(QString username) -> std::optional<User>`
- 💾 **Database Tables:** `users`
- 🔗 **Dependencies:** Shared Utilities (`DatabaseManager`, `SecurityUtils`).
- 📥 **Input Data:** `LoginCredentials` (username, plain-text password).
- 📤 **Output Data:** `UserSession` instance (userId, username, role).
- 👨‍💻 **Owner:** 🔷 Developer 1

---

### 👥 Module 2: Member Management

- 🎯 **Purpose:** Handles the lifecycle and biographical profile management of mess members.
- 📋 **Responsibilities:** Adding, updating, deactivating, and searching members; storing personal details, contact information, and account status.
- ✨ **Main Features:** Member Directory, Add/Edit Member Form, Deactivate/Activate Member Status, Member Detail Viewer.
- 🧱 **Main Entities:** `Member` (id, name, email, phone, roomNo, status, joinDate).
- 🖥️ **Main UI Components:** `MemberManagementWidget`, `MemberFormDialog`, `MemberTableViewModel`.
- ⚙️ **Service Classes:** `MemberService`.
- 🗄️ **Repository Classes:** `MemberRepository`.
- 🧩 **Important Methods:**
  - `MemberService::registerMember(Member member) -> bool`
  - `MemberService::getActiveMembers() -> std::vector<Member>`
  - `MemberRepository::findById(int memberId) -> std::optional<Member>`
  - `MemberRepository::updateStatus(int memberId, MemberStatus status) -> bool`
- 💾 **Database Tables:** `members`
- 🔗 **Dependencies:** Shared Utilities.
- 📥 **Input Data:** `MemberDTO` (raw UI form inputs).
- 📤 **Output Data:** Persistent `Member` entities.
- 👨‍💻 **Owner:** 🟩 Developer 2

---

### 🍱 Module 3: Meal Management

- 🎯 **Purpose:** Tracks daily meal counts per member across breakfast, lunch, and dinner.
- 📋 **Responsibilities:** Recording daily meal logs, bulk updating daily meal matrices, calculating individual total monthly meals, validating meal entries against active members.
- ✨ **Main Features:** Daily Meal Sheet View (Grid), Bulk Daily Entry, Individual Meal Adjustments, Monthly Total Summary Per Member.
- 🧱 **Main Entities:** `Meal` (id, memberId, date, breakfastCount, lunchCount, dinnerCount, totalDayMeals).
- 🖥️ **Main UI Components:** `MealEntryWidget`, `MealGridTableView`.
- ⚙️ **Service Classes:** `MealService`.
- 🗄️ **Repository Classes:** `MealRepository`.
- 🧩 **Important Methods:**
  - `MealService::recordDailyMeals(QDate date, std::vector<Meal> meals) -> bool`
  - `MealService::getMonthlyMealCountForMember(int memberId, int month, int year) -> double`
  - `MealRepository::getMealsByDateRange(QDate start, QDate end) -> std::vector<Meal>`
- 💾 **Database Tables:** `meals`, `members` (read-only validation).
- 🔗 **Dependencies:** Member Management (to validate active members), Shared Utilities.
- 📥 **Input Data:** Daily meal counts indexed by member ID and date.
- 📤 **Output Data:** Persisted meal entry logs and aggregated meal counts for the calculation engine.
- 👨‍💻 **Owner:** 🟩 Developer 2

---

### 💸 Module 4: Expense Management

- 🎯 **Purpose:** Logs all mess operational expenses (grocery, utility bills, cook salary, shared mess items).
- 📋 **Responsibilities:** Categorizing expenses, storing receipt metadata, tracking manager disbursements, aggregating category totals.
- ✨ **Main Features:** Add/Edit Expense Log, Category Breakdown, Date Range Expense Search.
- 🧱 **Main Entities:** `Expense` (id, category, amount, description, date, loggedByUserId).
- 🖥️ **Main UI Components:** `ExpenseWidget`, `ExpenseFormDialog`.
- ⚙️ **Service Classes:** `ExpenseService`.
- 🗄️ **Repository Classes:** `ExpenseRepository`.
- 🧩 **Important Methods:**
  - `ExpenseService::addExpense(Expense expense) -> bool`
  - `ExpenseService::getTotalExpenseForMonth(int month, int year) -> double`
  - `ExpenseRepository::findByCategory(ExpenseCategory cat, QDate start, QDate end) -> std::vector<Expense>`
- 💾 **Database Tables:** `expenses`
- 🔗 **Dependencies:** Authentication (to record `loggedByUserId`), Shared Utilities.
- 📥 **Input Data:** Expense form payloads (amount, category, description, date).
- 📤 **Output Data:** Operational expense totals for the calculation engine.
- 👨‍💻 **Owner:** 🟧 Developer 3

---

### 💳 Module 5: Individual Ledger

- 🎯 **Purpose:** Maintains a ledger tracking payments, security deposits, adjustments, and running balances for each member.
- 📋 **Responsibilities:** Recording payments made by members, logging debits/credits, computing current balance per member.
- ✨ **Main Features:** Payment Collection Entry, Individual Member Ledger View, Account Adjustment Entry.
- 🧱 **Main Entities:** `LedgerTransaction` (id, memberId, amount, transactionType, description, timestamp).
- 🖥️ **Main UI Components:** `LedgerWidget`, `PaymentEntryDialog`.
- ⚙️ **Service Classes:** `LedgerService`.
- 🗄️ **Repository Classes:** `LedgerRepository`.
- 🧩 **Important Methods:**
  - `LedgerService::recordPayment(int memberId, double amount, QString paymentMethod) -> bool`
  - `LedgerService::getMemberBalance(int memberId) -> double`
  - `LedgerRepository::getTransactionsForMember(int memberId) -> std::vector<LedgerTransaction>`
- 💾 **Database Tables:** `ledger_transactions`, `members`
- 🔗 **Dependencies:** Member Management, Shared Utilities.
- 📥 **Input Data:** Credit/Debit transaction payloads.
- 📤 **Output Data:** Current cash balance and payment records per member.
- 👨‍💻 **Owner:** 🟧 Developer 3

---

### 🧮 Module 6: Bill Calculation Engine

- 🎯 **Purpose:** Computational engine that processes meals, expenses, ledger debits, and fixed shared costs to produce monthly bills.
- 📋 **Responsibilities:** Calculating individual meal rate, calculating per-member total bill, writing final monthly balances to the ledger.
- 🧪 **Core Formula:** `Meal Rate = Total Shared Expenses ÷ Total Mess Meals`
- ✨ **Main Features:** Monthly Calculation Preview, Bill Finalization/Lock, Automatic Ledger Settlement.
- 🧱 **Main Entities:** `Bill` (id, memberId, month, year, totalMeals, mealRate, mealCost, fixedCost, totalBillAmount, netBalance).
- 🖥️ **Main UI Components:** `BillCalculationWidget`, `BillSummaryDialog`.
- ⚙️ **Service Classes:** `BillCalculationService`.
- 🗄️ **Repository Classes:** `BillRepository`.
- 🧩 **Important Methods:**
  - `BillCalculationService::calculatePreview(int month, int year) -> std::vector<Bill>`
  - `BillCalculationService::finalizeMonthlyBill(int month, int year) -> bool`
  - `BillRepository::saveMonthlyBills(std::vector<Bill> bills) -> bool`
- 💾 **Database Tables:** `bills`, `meals`, `expenses`, `ledger_transactions`
- 🔗 **Dependencies:** Meal Management, Expense Management, Individual Ledger, Member Management.
- 📥 **Input Data:** Targeted month and year parameters.
- 📤 **Output Data:** Computed `Bill` records and posting debit entries to `LedgerTransaction`.
- 👨‍💻 **Owner:** 🟥 Developer 4

---

### 📊 Module 7: System Dashboard

- 🎯 **Purpose:** Provides a real-time visual summary of key mess operational metrics.
- 📋 **Responsibilities:** Aggregating high-level metrics (today's total meals, month-to-date total expense, current meal rate preview, active member count).
- ✨ **Main Features:** Metric Summary Cards, Recent Activity Feed, Visual Charts.
- 🧱 **Main Entities:** `DashboardMetrics` (value object).
- 🖥️ **Main UI Components:** `DashboardWidget`, `MetricCardWidget`.
- ⚙️ **Service Classes:** `DashboardService`.
- 🗄️ **Repository Classes:** Uses existing `MealRepository`, `ExpenseRepository`, `MemberRepository`.
- 🧩 **Important Methods:**
  - `DashboardService::getLiveMetrics() -> DashboardMetrics`
- 💾 **Database Tables:** `meals`, `expenses`, `members`, `bills` (read-only queries)
- 🔗 **Dependencies:** Member Management, Meal Management, Expense Management, Bill Calculation.
- 📥 **Input Data:** Trigger read operations.
- 📤 **Output Data:** UI read-only model `DashboardMetrics`.
- 👨‍💻 **Owner:** 🔷 Developer 1

---

### 📑 Module 8: Monthly Reports

- 🎯 **Purpose:** Generates formatted audit-ready documents and exportable reports for monthly mess summaries.
- 📋 **Responsibilities:** Producing member monthly statements, full mess monthly balance sheets, rendering PDF export documents, generating print layouts.
- ✨ **Main Features:** PDF Export (`QPrinter` / `QTextDocument`), CSV Export, Printable Monthly Overview Sheet.
- 🧱 **Main Entities:** `MonthlyReportData` (aggregated model).
- 🖥️ **Main UI Components:** `ReportViewerWidget`, `ReportExportDialog`.
- ⚙️ **Service Classes:** `ReportService`.
- 🗄️ **Repository Classes:** `ReportRepository`.
- 🧩 **Important Methods:**
  - `ReportService::generateMonthlyReportData(int month, int year) -> MonthlyReportData`
  - `ReportService::exportToPdf(MonthlyReportData data, QString filePath) -> bool`
  - `ReportService::exportToCsv(MonthlyReportData data, QString filePath) -> bool`
- 💾 **Database Tables:** Reads from all schema tables.
- 🔗 **Dependencies:** Reads data produced by Bill Calculation, Meal, Expense, and Member modules.
- 📥 **Input Data:** Month, Year, and Target Export Directory Path.
- 📤 **Output Data:** PDF files, CSV exports, formatted printable view documents.
- 👨‍💻 **Owner:** 🟪 Developer 5

---

### 🗄️ Module 9: Database / Data Access Core

- 🎯 **Purpose:** Encapsulates raw database connection lifecycles, schema initialization, and transactional guarantees.
- 📋 **Responsibilities:** Executing DDL migrations on startup, enabling foreign key constraints (`PRAGMA foreign_keys = ON;`), managing global database handle.
- ✨ **Main Features:** Database connection initialization, Schema setup/validation, Transaction execution helper.
- 🧱 **Main Entities:** None.
- 🖥️ **Main UI Components:** None.
- ⚙️ **Service Classes:** None.
- 🗄️ **Repository Classes:** `DatabaseManager` (Singleton / Shared Resource).
- 🧩 **Important Methods:**
  - `DatabaseManager::initialize(QString dbPath) -> bool`
  - `DatabaseManager::executeInTransaction(std::function<bool()> work) -> bool`
- 💾 **Database Tables:** Executes Schema Creation DDL.
- 🔗 **Dependencies:** None.
- 📥 **Input Data:** File system database path string.
- 📤 **Output Data:** Connected `QSqlDatabase` handle.
- 👨‍💻 **Owner:** 🔷 Developer 1

---

### 🛠️ Module 10: Shared Utilities

- 🎯 **Purpose:** Provides reusable cross-cutting utilities and domain primitives.
- 📋 **Responsibilities:** Secure password hashing (SHA-256), DateTime string conversions, currency formatting helpers, custom application exception definitions.
- ✨ **Main Features:** Password Hashing, String Sanitization, Qt Custom Widget Helpers, Date Utilities.
- 🧱 **Main Entities:** Shared Value Objects (`DateRange`, `Money`).
- 🖥️ **Main UI Components:** Custom Qt delegates / base UI styles.
- ⚙️ **Service Classes:** `SecurityUtils`, `DateUtils`, `FormatUtils`.
- 🗄️ **Repository Classes:** None.
- 🧩 **Important Methods:**
  - `SecurityUtils::hashPassword(QString password, QString salt) -> QString`
  - `FormatUtils::formatCurrency(double amount) -> QString`
- 💾 **Database Tables:** None.
- 🔗 **Dependencies:** None.
- 📥 **Input Data:** Various primitives.
- 📤 **Output Data:** Formatted/transformed data primitives.
- 👨‍💻 **Owner:** 🔷 Developer 1

---

## 🔀 Module Dependency Graph

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│ 🔵 PRESENTATION LAYER                                                       │
│ [Dashboard UI]  [Member UI]  [Meal UI]  [Expense UI]  [Report UI]           │
└───────┬──────────────┬─────────────┬─────────────┬──────────────┬───────────┘
        │              │             │             │              │
        ▼              ▼             ▼             ▼              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 🟢 SERVICE LAYER                                                            │
│                                                                             │
│  ┌───────────────────┐   ┌───────────────────┐   ┌───────────────────┐      │
│  │    AuthService    │   │   MemberService   │   │  DashboardService │      │
│  └───────────────────┘   └─────────▲─────────┘   └─────────▲─────────┘      │
│                                    │                       │                │
│  ┌───────────────────┐   ┌─────────┴─────────┐             │                │
│  │    MealService    ├───►   ExpenseService  │             │                │
│  └─────────▲─────────┘   └─────────▲─────────┘             │                │
│            │                       │                       │                │
│            └──────────┬────────────┘                       │                │
│                       │                                    │                │
│              ┌────────┴────────┐                           │                │
│              │ BillCalService  ├───────────────────────────┘                │
│              └────────▲────────┘                                            │
│                       │                                                     │
│              ┌────────┴────────┐                                            │
│              │  ReportService  │                                            │
│              └─────────────────┘                                            │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 🟠 REPOSITORY LAYER                                                         │
│ [UserRepo] [MemberRepo] [MealRepo] [ExpenseRepo] [LedgerRepo] [BillRepo]    │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 🟣 DATABASE / UTILS LAYER                                                   │
│                  [DatabaseManager]      [SecurityUtils]                     │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🔐 Data Ownership Matrix

> To guarantee data integrity and clear operational boundaries, each domain entity is **strictly owned by a single service module**.

| Domain Entity | 👑 Owning Module | ✍️ Allowed Writers | 👁️ Read-Only Consumers |
|---|---|---|---|
| `User` | Authentication | `AuthService` | System Admin View |
| `Member` | Member Management | `MemberService` | Meal, Ledger, Bill, Dashboard, Report |
| `Meal` | Meal Management | `MealService` | BillCalculation, Dashboard, Report |
| `Expense` | Expense Management | `ExpenseService` | BillCalculation, Dashboard, Report |
| `LedgerTransaction` | Individual Ledger | `LedgerService`, `BillCalculationService` | Dashboard, Report |
| `Bill` | Bill Calculation Engine | `BillCalculationService` | Report, Dashboard, Ledger |
| `MonthlyReportData` | Monthly Reports | `ReportService` | Report Viewer (Transient Model) |

---

## 💾 Database Schema & Ownership

> 🟣 SQLite schema — run with `PRAGMA foreign_keys = ON;`

```sql
CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    salt TEXT NOT NULL,
    role TEXT NOT NULL CHECK(role IN ('ADMIN', 'MANAGER')),
    created_at TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE TABLE IF NOT EXISTS members (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    email TEXT,
    phone TEXT NOT NULL,
    room_no TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'ACTIVE' CHECK(status IN ('ACTIVE', 'INACTIVE')),
    join_date TEXT NOT NULL DEFAULT (date('now'))
);

CREATE TABLE IF NOT EXISTS meals (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    member_id INTEGER NOT NULL,
    meal_date TEXT NOT NULL,
    breakfast REAL NOT NULL DEFAULT 0.0 CHECK(breakfast >= 0),
    lunch REAL NOT NULL DEFAULT 0.0 CHECK(lunch >= 0),
    dinner REAL NOT NULL DEFAULT 0.0 CHECK(dinner >= 0),
    FOREIGN KEY (member_id) REFERENCES members(id) ON DELETE RESTRICT,
    UNIQUE(member_id, meal_date)
);

CREATE TABLE IF NOT EXISTS expenses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    category TEXT NOT NULL,
    amount REAL NOT NULL CHECK(amount > 0),
    description TEXT,
    expense_date TEXT NOT NULL,
    logged_by_user_id INTEGER NOT NULL,
    FOREIGN KEY (logged_by_user_id) REFERENCES users(id) ON DELETE RESTRICT
);

CREATE TABLE IF NOT EXISTS ledger_transactions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    member_id INTEGER NOT NULL,
    amount REAL NOT NULL, -- Positive for Credit (Payment), Negative for Debit (Bill Charge)
    transaction_type TEXT NOT NULL CHECK(transaction_type IN ('PAYMENT', 'BILL_CHARGE', 'DEPOSIT', 'ADJUSTMENT')),
    description TEXT,
    created_at TEXT NOT NULL DEFAULT (datetime('now')),
    FOREIGN KEY (member_id) REFERENCES members(id) ON DELETE RESTRICT
);

CREATE TABLE IF NOT EXISTS bills (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    member_id INTEGER NOT NULL,
    month INTEGER NOT NULL CHECK(month BETWEEN 1 AND 12),
    year INTEGER NOT NULL CHECK(year > 2020),
    total_meals REAL NOT NULL DEFAULT 0.0,
    meal_rate REAL NOT NULL DEFAULT 0.0,
    meal_cost REAL NOT NULL DEFAULT 0.0,
    fixed_cost REAL NOT NULL DEFAULT 0.0,
    total_bill_amount REAL NOT NULL DEFAULT 0.0,
    net_balance REAL NOT NULL DEFAULT 0.0,
    is_finalized INTEGER NOT NULL DEFAULT 0 CHECK(is_finalized IN (0, 1)),
    created_at TEXT NOT NULL DEFAULT (datetime('now')),
    FOREIGN KEY (member_id) REFERENCES members(id) ON DELETE RESTRICT,
    UNIQUE(member_id, month, year)
);
```

---

## ⚡ C++ Class Declarations

### 🧱 Domain Models (Value Objects)

```cpp
#pragma once
#include <QString>
#include <QDate>
#include <QDateTime>

struct User {
    int id{0};
    QString username;
    QString passwordHash;
    QString salt;
    QString role;
    QDateTime createdAt;
};

struct Member {
    int id{0};
    QString name;
    QString email;
    QString phone;
    QString roomNo;
    bool isActive{true};
    QDate joinDate;
};

struct Meal {
    int id{0};
    int memberId{0};
    QDate date;
    double breakfast{0.0};
    double lunch{0.0};
    double dinner{0.0};
    double total() const { return breakfast + lunch + dinner; }
};

struct Expense {
    int id{0};
    QString category;
    double amount{0.0};
    QString description;
    QDate date;
    int loggedByUserId{0};
};

struct LedgerTransaction {
    int id{0};
    int memberId{0};
    double amount{0.0}; // Positive = Payment, Negative = Charge
    QString transactionType;
    QString description;
    QDateTime timestamp;
};

struct Bill {
    int id{0};
    int memberId{0};
    int month{0};
    int year{0};
    double totalMeals{0.0};
    double mealRate{0.0};
    double mealCost{0.0};
    double fixedCost{0.0};
    double totalBillAmount{0.0};
    double netBalance{0.0};
    bool isFinalized{false};
};
```

---

## 🔄 Main Application Data Flows

### 🔐 Workflow 1: Login Sequence

```text
User -> LoginDialog: Types credentials & clicks "Login"
LoginDialog -> AuthService: login(username, password)
AuthService -> UserRepository: findByUsername(username)
UserRepository -> SQLite: SELECT * FROM users WHERE username = ?
SQLite --> UserRepository: QSqlQuery result row
UserRepository --> AuthService: std::optional<User>
AuthService -> SecurityUtils: verifyHash(password, user.passwordHash, user.salt)
SecurityUtils --> AuthService: true
AuthService --> LoginDialog: Return Success
LoginDialog -> DashboardWindow: Construct & Show()
```

### 🍱 Workflow 2: Record Daily Meal

```text
User -> MealEntryWidget: Inputs daily meals grid & clicks "Save"
MealEntryWidget -> MealService: submitDailyMealEntry(vector<Meal>)
MealService -> MemberRepository: validateActiveMemberIds()
MemberRepository --> MealService: Valid
MealService -> MealRepository: saveBulk(vector<Meal>)
MealRepository -> DatabaseManager: executeInTransaction()
DatabaseManager -> SQLite: INSERT OR REPLACE INTO meals...
SQLite --> DatabaseManager: OK
MealRepository --> MealService: Success
MealService --> MealEntryWidget: Show Success Toast / Refresh View
```

### 🧮 Workflow 3: Monthly Bill Calculation & Settlement

```text
User -> BillCalculationWidget: Selects Month/Year & clicks "Calculate & Finalize"
BillCalculationWidget -> BillCalculationService: finalizeAndLockMonth(month, year)
BillCalculationService -> ExpenseService: fetchTotalMessExpenses(month, year)
ExpenseService --> BillCalculationService: Total Expenses (e.g., $1500)
BillCalculationService -> MealService: fetchTotalMessMeals(month, year)
MealService --> BillCalculationService: Total Meals (e.g., 500)
BillCalculationService -> BillCalculationService: Compute Meal Rate ($1500 / 500 = $3.00/meal)
loop For each Active Member
    BillCalculationService -> MealRepository: getTotalMealsForMemberInMonth(memberId, month, year)
    BillCalculationService -> LedgerRepository: calculateMemberBalance(memberId)
    BillCalculationService -> BillCalculationService: Compute Individual Bill Amount
    BillCalculationService -> LedgerRepository: saveTransaction(DEBIT_BILL_CHARGE)
end
BillCalculationService -> BillRepository: saveBillsBatch(vector<Bill>)
BillRepository -> SQLite: COMMIT TRANSACTION
BillCalculationService --> BillCalculationWidget: Calculation Complete
```

---

## 👥 Team Ownership Assignment

| Developer | 📦 Primary Domain Modules | 🧰 Concrete Code Assets Owned |
|---|---|---|
| 🔷 **Developer 1** *(Lead / Architect)* | 🔑 Authentication<br>📊 Dashboard<br>🗄️ Database / Shared Core | `AuthService`, `UserRepository`<br>`DashboardService`, `DatabaseManager`<br>App Startup, Main Application |
| 🟩 **Developer 2** | 👥 Member Management<br>🍱 Meal Management | `MemberService`, `MemberRepository`<br>`MealService`, `MealRepository`<br>Member & Meal UI Dialogs/Widgets |
| 🟧 **Developer 3** | 💸 Expense Management<br>💳 Individual Ledger | `ExpenseService`, `ExpenseRepo`<br>`LedgerService`, `LedgerRepo`<br>Expense & Ledger UI Components |
| 🟥 **Developer 4** | 🧮 Bill Calculation Engine | `BillCalculationService`<br>`BillRepository`<br>Calculation View & Preview UI |
| 🟪 **Developer 5** | 📑 Monthly Reports<br>🎨 UI/UX Integration | `ReportService`, `ReportRepository`<br>PDF/CSV Export Engines<br>Main Window Navigation Framework |

---

## 📜 Development Rules & Governance

- 🚫 **Strict Layer Isolation:** Never include `<QSqlQuery>` inside any `QWidget` subclass. UI components must interact strictly with Service interfaces.
- 🛡️ **SQL Injection Prevention:** Never construct raw SQL strings via concatenation (`"SELECT * FROM users WHERE name = '" + input + "'"`). All SQL queries must use `QSqlQuery::prepare()` and `bindValue()`.
- 🧹 **No Direct UI Memory Leaks:** Standardize Qt parent-child ownership (`new QWidget(parent)`). Use `std::unique_ptr` for pure C++ domain objects managed outside the Qt object tree.
- ⚠️ **Error Handling Standard:** Repositories return `std::optional<T>` or `bool`. Services throw custom lightweight exceptions or return structured `Result<T>` objects. UI catches exceptions and displays `QMessageBox::critical`.
- 🌿 **Git Branching Policy:** Developers must work exclusively on feature branches named `feature/<module_name>` (e.g., `feature/meal-management`). No developer may merge directly into `main` without a Pull Request.

---

## 📂 Recommended Repository Structure

```text
mess_manager/
├── CMakeLists.txt
├── README.md
├── src/
│   ├── main.cpp
│   ├── core/
│   │   ├── DatabaseManager.h
│   │   ├── DatabaseManager.cpp
│   │   └── Exceptions.h
│   ├── utils/
│   │   ├── SecurityUtils.h
│   │   ├── SecurityUtils.cpp
│   │   ├── DateUtils.h
│   │   └── FormatUtils.h
│   ├── models/
│   │   ├── User.h
│   │   ├── Member.h
│   │   ├── Meal.h
│   │   ├── Expense.h
│   │   ├── LedgerTransaction.h
│   │   └── Bill.h
│   ├── repositories/
│   │   ├── UserRepository.h / .cpp
│   │   ├── MemberRepository.h / .cpp
│   │   ├── MealRepository.h / .cpp
│   │   ├── ExpenseRepository.h / .cpp
│   │   ├── LedgerRepository.h / .cpp
│   │   └── BillRepository.h / .cpp
│   ├── services/
│   │   ├── AuthService.h / .cpp
│   │   ├── MemberService.h / .cpp
│   │   ├── MealService.h / .cpp
│   │   ├── ExpenseService.h / .cpp
│   │   ├── LedgerService.h / .cpp
│   │   ├── BillCalculationService.h / .cpp
│   │   └── ReportService.h / .cpp
│   └── ui/
│       ├── MainWindow.h / .cpp / .ui
│       ├── LoginDialog.h / .cpp / .ui
│       ├── DashboardWidget.h / .cpp
│       ├── MemberWidget.h / .cpp
│       ├── MealWidget.h / .cpp
│       ├── ExpenseWidget.h / .cpp
│       ├── LedgerWidget.h / .cpp
│       ├── BillWidget.h / .cpp
│       └── ReportWidget.h / .cpp
├── assets/
│   ├── icons/
│   └── styles/
│       └── stylesheet.qss
└── tests/
    ├── test_auth.cpp
    └── test_calculations.cpp
```

---

## ⚙️ Production CMakeLists.txt Blueprint

```cmake
cmake_minimum_required(VERSION 3.16)
project(MessManager VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)

find_package(Qt6 REQUIRED COMPONENTS Widgets Sql PrintSupport)

file(GLOB_RECURSE SOURCES
    "src/*.cpp"
    "src/*.h"
)

add_executable(MessManager ${SOURCES})

target_link_libraries(MessManager PRIVATE
    Qt6::Widgets
    Qt6::Sql
    Qt6::PrintSupport
)

target_include_directories(MessManager PRIVATE src/)
```

---

## 🚀 Future Extension Points

- 🏢 **Multi-Mess Capability:** The database schema uses explicit `member_id` and `logged_by_user_id` foreign keys. A `mess_id` tenant column can be added to tables (`members`, `expenses`, `meals`) to convert this into a multi-tenant application.
- 🌐 **Cloud Synchronization:** Repositories implement interface patterns (`IMemberRepository`). The UI and Service layers can be swapped from a local SQLite repository to a RESTful HTTP Repository (`HttpMemberRepository` using `QNetworkAccessManager`) to sync with a remote backend.
- 🔔 **Automated Notifications:** Adding a `NotificationService` triggered by `BillCalculationService` to automatically dispatch SMS or Email reminders to members with overdue balances.
