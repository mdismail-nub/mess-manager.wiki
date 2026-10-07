# 🏢 Mess Manager — System Architecture

> 📘 **Single source of truth** for the architecture of Mess Manager, a C++17 / Qt 6 desktop Mess Management System built by a five-developer university team.

### 🎨 Legend

| Icon | Meaning |
|---|---|
| 🔵 | Presentation layer (Qt GUI) |
| 🟢 | Service layer (business logic) |
| 🟠 | Repository layer (data access) |
| 🟣 | Database (SQLite) |
| 🟡 | Core / shared utilities |
| 🔴 | Rule that must NOT be broken |
| ✅ / 🗓️ | **Current** (exists in repo) / **Planned** (target design) |

> ⚠️ **Documentation status:** this document describes the **target (planned) architecture**. I could not inspect the repository's file tree when writing it, so nothing here claims that any class or file already exists. Before merging, mark each component ✅ or 🗓️ in [§17](#17-project-directory-architecture) and [§3](#3-core-modules) according to the real repo state.

---

## 📑 Contents

1. [Architecture Overview](#1-architecture-overview) · 2. [Layers](#2-architectural-layers) · 3. [Core Modules](#3-core-modules) · 4. [Component Architecture](#4-component-architecture) · 5. [Data Flow](#5-data-flow) · 6. [Database](#6-database-architecture) · 7. [Domain Models](#7-domain-models) · 8. [Bill Calculation](#8-bill-calculation-architecture) · 9. [Transactions](#9-database-transaction-strategy) · 10. [Security](#10-authentication--security-architecture) · 11. [Errors](#11-error-handling) · 12. [Models/DTOs](#12-model--dto--value-object-strategy) · 13. [Dependency Rules](#13-dependency-rules) · 14. [DI](#14-dependency-injection-strategy) · 15. [Startup](#15-application-startup-architecture) · 16. [Navigation](#16-ui-navigation-architecture) · 17. [Directories](#17-project-directory-architecture) · 18. [Testing](#18-testing-architecture) · 19. [Team](#19-team-architecture--ownership) · 20. [Git](#20-git-development-architecture) · 21. [NFRs](#21-non-functional-requirements) · 22. [Decisions](#22-design-decisions) · 23. [Extensions](#23-future-extension-points) · 24. [Summary](#24-architecture-summary)

---

## 1. 🏛️ Architecture Overview

Mess Manager manages the operations and finances of a residential mess: users, members, daily meals, expenses, member ledgers, monthly bills, dashboard statistics, and reports, all stored in a local SQLite database.

### 🎯 Architectural goals

- **Separation of concerns:** each class has one reason to change.
- **Parallel work:** five developers own different modules without stepping on each other.
- **Correct money handling:** calculations live in one place and are testable without a GUI.
- **Simplicity:** no frameworks, no networking, nothing beyond what a student team can implement.

### ⬇️ Dependency direction

**UI → Service → Repository → Database.** Dependencies only point downward. 🔴 The GUI never executes SQL.

```mermaid
flowchart TD
    UI["🔵 Presentation Layer - Qt GUI"]
    Service["🟢 Service Layer - Business Logic"]
    Repo["🟠 Repository Layer - Data Access"]
    DB[("🟣 SQLite Database")]

    UI --> Service
    Service --> Repo
    Repo --> DB

    style UI fill:#dbeafe,stroke:#2563eb,color:#000
    style Service fill:#dcfce7,stroke:#16a34a,color:#000
    style Repo fill:#ffedd5,stroke:#ea580c,color:#000
    style DB fill:#ede9fe,stroke:#7c3aed,color:#000
```

### 🤔 Why this fits the project

- Meal rates and bills are financial rules, so they must be isolated and unit-testable.
- A layered design maps naturally onto five modules and five developers.
- SQLite plus Qt SQL needs no server, which keeps setup trivial for students.
- Swapping or mocking a layer (for tests, or a future backend) only touches one layer.

---

## 2. 🧱 Architectural Layers

### 2.1 🔵 Presentation Layer

| | |
|---|---|
| **Responsibilities** | UI rendering, user input, navigation, dialogs, tables, forms, signals/slots, displaying validation and errors |
| **Technologies** | `QWidget`, `QMainWindow`, `QDialog`, `QTableView`, Qt layouts, signals/slots |
| **Rules** | 🔴 No SQL · 🔴 No direct database access · 🔴 No business calculations · 🔴 Widgets receive services, they do not create repositories |

### 2.2 🟢 Service Layer

| | |
|---|---|
| **Responsibilities** | Business logic, validation, calculations, application rules, coordinating repositories, transactions where required |
| **Classes** | `AuthService`, `MemberService`, `MealService`, `ExpenseService`, `LedgerService`, `BillCalculationService`, `ReportService` (plus `DashboardService`) |
| **Rules** | 🔴 No `QWidget` or other UI types · 🔴 No raw SQL · 🔴 No UI manipulation |

### 2.3 🟠 Repository Layer

| | |
|---|---|
| **Responsibilities** | CRUD, SQL queries, prepared statements, mapping rows to C++ models, database transactions, low-level error handling |
| **Classes** | `UserRepository`, `MemberRepository`, `MealRepository`, `ExpenseRepository`, `LedgerRepository`, `BillRepository` |
| **Rules** | 🔴 No business calculations · 🔴 No UI logic · 🔴 No UI validation |

### 2.4 🟣 Database Layer

SQLite provides persistent local storage with ACID transactions.

- **Foreign keys** are disabled by default in SQLite, so the app must run `PRAGMA foreign_keys = ON;` on **every connection** at startup.
- **Constraints** (`NOT NULL`, `CHECK`, `UNIQUE`, `FOREIGN KEY`) are the last line of defence for data integrity.
- **Transactions** make multi-step writes atomic.
- **Referential integrity** uses `ON DELETE RESTRICT`, so a member with history cannot be deleted (deactivate instead).
- 🔴 No business logic in triggers. Rules live in the service layer where they are testable.

---

## 3. 📦 Core Modules

> Status column: ✅ current / 🗓️ planned. All set to 🗓️ until verified against the repo.

| # | Module | UI 🔵 | Service 🟢 | Repository 🟠 | Model | Tables 🟣 | Status |
|---|---|---|---|---|---|---|---|
| 1 | 🔑 Authentication | `LoginDialog` | `AuthService` | `UserRepository` | `User` | `users` | 🗓️ |
| 2 | 👥 Member Management | `MemberWidget`, `MemberFormDialog` | `MemberService` | `MemberRepository` | `Member` | `members` | 🗓️ |
| 3 | 🍱 Meal Management | `MealWidget` | `MealService` | `MealRepository` | `Meal` | `meals` | 🗓️ |
| 4 | 💸 Expense Management | `ExpenseWidget` | `ExpenseService` | `ExpenseRepository` | `Expense` | `expenses` | 🗓️ |
| 5 | 💳 Individual Ledger | `LedgerWidget` | `LedgerService` | `LedgerRepository` | `LedgerTransaction` | `ledger_transactions` | 🗓️ |
| 6 | 🧮 Bill Calculation | `BillWidget` | `BillCalculationService` | `BillRepository` | `Bill` | `bills` | 🗓️ |
| 7 | 📊 Dashboard | `DashboardWidget` | `DashboardService` | *(reuses others)* | `DashboardMetrics` | read-only | 🗓️ |
| 8 | 📑 Monthly Reports | `ReportWidget` | `ReportService` | `ReportRepository` | `MonthlyReportData` | read-only | 🗓️ |

### 🔑 Authentication
- **Purpose:** verify identity and control access.
- **Responsibilities:** credential checking, password change, user creation, session state.
- **Dependencies:** `UserRepository`, `SecurityUtils`.
- **Operations:** `authenticate`, `changePassword`, `createUser`, `logout`.

### 👥 Member Management
- **Purpose:** manage the lifecycle of mess members.
- **Responsibilities:** add/update, search, activate/deactivate, contact and room data.
- **Dependencies:** `MemberRepository`.
- **Operations:** `registerMember`, `updateMember`, `setActive`, `search`, `getActiveMembers`.

### 🍱 Meal Management
- **Purpose:** record breakfast, lunch, and dinner per member per day.
- **Responsibilities:** daily bulk entry, validation against active members, monthly totals.
- **Dependencies:** `MealRepository`, `MemberRepository` (validation).
- **Operations:** `recordDailyMeals`, `getMealsForDate`, `getMonthlyTotalForMember`, `getTotalMealsForMonth`.

### 💸 Expense Management
- **Purpose:** log mess expenses.
- **Responsibilities:** categories, descriptions, date-range search, monthly aggregation.
- **Dependencies:** `ExpenseRepository`; current user ID comes from the session.
- **Operations:** `addExpense`, `updateExpense`, `getTotalForMonth`, `getByCategory`.

### 💳 Individual Ledger
- **Purpose:** per-member financial history.
- **Responsibilities:** payments, deposits, adjustments, bill charges, balance, history.
- **Dependencies:** `LedgerRepository`, `MemberRepository`.
- **Operations:** `recordPayment`, `recordAdjustment`, `getBalance`, `getHistory`.

### 🧮 Bill Calculation
- **Purpose:** turn meals and expenses into monthly bills.
- **Dependencies:** `MemberRepository`, `MealRepository`, `ExpenseRepository`, `LedgerRepository`, `BillRepository`, `DatabaseManager` (transactions).
- **Operations:** `calculatePreview`, `finalizeMonthlyBill`, `getBills`.
- See [§8](#8-bill-calculation-architecture) and [§9](#9-database-transaction-strategy).

### 📊 Dashboard
- **Purpose:** live summary (active members, today's meals, month expenses, meal-rate preview, recent activity).
- **Rule:** `DashboardService` **reuses** other services; it never re-implements a calculation. For example, the meal-rate preview comes from `BillCalculationService::calculatePreview`.

### 📑 Monthly Reports
- **Purpose:** monthly summaries and member statements.
- **Technologies (potential):** `QTextDocument` + `QPrinter` for PDF, plain `QFile` / `QTextStream` for CSV.
- **Operations:** `generateMonthlyReportData`, `exportToPdf`, `exportToCsv`.
- **Note:** `ReportRepository` may hold read-only aggregate queries; all reads of finalized data, no writes.

---

## 4. 🧩 Component Architecture

```mermaid
flowchart TD
    subgraph UI["🔵 Presentation"]
        Login[LoginDialog]
        Main[MainWindow]
        Widgets["Module Widgets<br/>Member, Meal, Expense,<br/>Ledger, Bill, Report, Dashboard"]
    end

    subgraph SVC["🟢 Services"]
        Auth[AuthService]
        MemS[MemberService]
        MealS[MealService]
        ExpS[ExpenseService]
        LedS[LedgerService]
        BillS[BillCalculationService]
        RepS[ReportService]
        DashS[DashboardService]
    end

    subgraph REPO["🟠 Repositories"]
        UserR[UserRepository]
        MemR[MemberRepository]
        MealR[MealRepository]
        ExpR[ExpenseRepository]
        LedR[LedgerRepository]
        BillR[BillRepository]
    end

    Models["🟡 Models<br/>User, Member, Meal, Expense,<br/>LedgerTransaction, Bill"]
    DBM["🟡 DatabaseManager"]
    SQLite[("🟣 SQLite")]

    Login --> Auth
    Main --> Widgets
    Widgets --> MemS
    Widgets --> MealS
    Widgets --> ExpS
    Widgets --> LedS
    Widgets --> BillS
    Widgets --> RepS
    Widgets --> DashS

    DashS --> BillS
    DashS --> MealS
    DashS --> ExpS
    DashS --> MemS
    RepS --> BillS

    Auth --> UserR
    MemS --> MemR
    MealS --> MealR
    MealS --> MemR
    ExpS --> ExpR
    LedS --> LedR
    BillS --> MemR
    BillS --> MealR
    BillS --> ExpR
    BillS --> LedR
    BillS --> BillR
    BillS --> DBM

    UserR --> DBM
    MemR --> DBM
    MealR --> DBM
    ExpR --> DBM
    LedR --> DBM
    BillR --> DBM
    DBM --> SQLite

    SVC -.uses.-> Models
    REPO -.maps rows to.-> Models
    UI -.displays.-> Models
```

**Reading the diagram:** services depend on repositories (never on other services' repositories' internals); only `DashboardService` and `ReportService` depend on other services, and only for read-only data. `BillCalculationService` talks to **repositories**, not to `MealService` / `ExpenseService`, to avoid service-to-service chains.

---

## 5. 🔄 Data Flow

**Typical lifecycle:**

```text
User action → Widget (🔵) → Service (🟢) validates → Repository (🟠) runs prepared SQL
→ SQLite (🟣) → Repository maps rows to models → Service returns result → UI updates
```

### 5.1 🔐 Login

```mermaid
sequenceDiagram
    actor U as User
    participant L as LoginDialog
    participant A as AuthService
    participant R as UserRepository
    participant S as SecurityUtils
    participant DB as SQLite

    U->>L: Enter credentials, click Login
    L->>A: authenticate(username, password)
    A->>R: findByUsername(username)
    R->>DB: SELECT ... WHERE username = ?
    DB-->>R: row
    R-->>A: optional<User>
    A->>S: verify(password, hash, salt)
    S-->>A: true / false
    A-->>L: session or auth failure
    L->>L: open MainWindow or show error
```

### 5.2 🍱 Recording meals

```mermaid
sequenceDiagram
    actor U as User
    participant W as MealWidget
    participant S as MealService
    participant MR as MemberRepository
    participant R as MealRepository
    participant DB as SQLite

    U->>W: Fill meal grid, click Save
    W->>S: recordDailyMeals(date, meals)
    S->>S: validate values (no negatives)
    S->>MR: check members exist and are active
    MR-->>S: valid
    S->>R: saveBulk(meals)
    R->>DB: BEGIN, upsert rows, COMMIT
    DB-->>R: OK
    R-->>S: success
    S-->>W: result
    W->>W: refresh grid, show feedback
```

### 5.3 💸 Recording an expense

```mermaid
sequenceDiagram
    actor U as User
    participant W as ExpenseWidget
    participant S as ExpenseService
    participant R as ExpenseRepository
    participant DB as SQLite

    U->>W: Fill expense form, click Add
    W->>S: addExpense(expense)
    S->>S: validate amount > 0, category, date
    S->>S: set loggedByUserId from session
    S->>R: insert(expense)
    R->>DB: INSERT INTO expenses ... VALUES (?, ...)
    DB-->>R: OK
    R-->>S: success
    S-->>W: result
    W->>W: refresh table
```

### 5.4 🧮 Calculating the monthly bill

```mermaid
sequenceDiagram
    actor U as User
    participant W as BillWidget
    participant S as BillCalculationService
    participant MR as MealRepository
    participant ER as ExpenseRepository
    participant LR as LedgerRepository
    participant BR as BillRepository

    U->>W: Select month and year, click Calculate
    W->>S: calculatePreview(month, year)
    S->>BR: any finalized bills for this month?
    S->>ER: total shared expenses
    S->>MR: meal totals per active member
    S->>S: meal rate and per-member bills
    S-->>W: preview (nothing saved)
    U->>W: Click Finalize
    W->>S: finalizeMonthlyBill(month, year)
    Note over S,BR: Single database transaction
    S->>BR: save bills
    S->>LR: add BILL_CHARGE per member
    S-->>W: success or rollback error
```

---

## 6. 🗄️ Database Architecture

```mermaid
erDiagram
    users ||--o{ expenses : "logs"
    members ||--o{ meals : "eats"
    members ||--o{ ledger_transactions : "has"
    members ||--o{ bills : "billed"

    users {
        int id PK
        text username UK
        text password_hash
        text salt
        text role
        text created_at
    }
    members {
        int id PK
        text name
        text email
        text phone
        text room_no
        text status
        text join_date
    }
    meals {
        int id PK
        int member_id FK
        text meal_date
        real breakfast
        real lunch
        real dinner
    }
    expenses {
        int id PK
        text category
        real amount
        text description
        text expense_date
        int logged_by_user_id FK
    }
    ledger_transactions {
        int id PK
        int member_id FK
        real amount
        text transaction_type
        text description
        text created_at
    }
    bills {
        int id PK
        int member_id FK
        int month
        int year
        real total_meals
        real meal_rate
        real meal_cost
        real fixed_cost
        real total_bill_amount
        real net_balance
        int is_finalized
        text created_at
    }
```

### 🔗 Relationships

| Relationship | Meaning | Delete rule |
|---|---|---|
| `users` → `expenses` | who logged the expense | `RESTRICT` |
| `members` → `meals` | one row per member per day | `RESTRICT` |
| `members` → `ledger_transactions` | all money movements of a member | `RESTRICT` |
| `members` → `bills` | one bill per member per month | `RESTRICT` |

### 🔒 Important constraints

| Table | Constraint | Purpose |
|---|---|---|
| `users` | `username UNIQUE`, `role IN ('ADMIN','MANAGER')` | no duplicate logins, valid roles |
| `members` | `status IN ('ACTIVE','INACTIVE')` | valid state |
| `meals` | `UNIQUE(member_id, meal_date)`, counts `>= 0` | one row per member/day, no negatives |
| `expenses` | `amount > 0` | no zero or negative expenses |
| `ledger_transactions` | `transaction_type IN ('PAYMENT','BILL_CHARGE','DEPOSIT','ADJUSTMENT')` | known types |
| `bills` | `UNIQUE(member_id, month, year)`, `month BETWEEN 1 AND 12` | no duplicate monthly bill |

> 🟡 **Open design decisions to settle early (Developer 1 + 3 + 4):**
> 1. **Money type.** The schema uses `REAL`. Floating point can drift; either store amounts as integer minor units, or round to 2 decimals at one agreed point and test it.
> 2. **Fixed costs.** No table holds them yet. Decide whether they come from expenses in a "fixed" category, or from a future settings table.
> 3. **Bill ↔ ledger link.** Consider storing the `bill_id` (or a reference in `description`) on the `BILL_CHARGE` row so charges are traceable.

---

## 7. 🧱 Domain Models

Models are plain structs: data only, no SQL, no Qt widgets.

| Model | Purpose | Important fields | Relationships | Business meaning |
|---|---|---|---|---|
| `User` | app account | `username`, `passwordHash`, `salt`, `role` | logs `Expense` | who may use the system |
| `Member` | mess member | `name`, `phone`, `roomNo`, `isActive`, `joinDate` | has `Meal`, `LedgerTransaction`, `Bill` | a person who eats and pays |
| `Meal` | daily meals | `memberId`, `date`, `breakfast`, `lunch`, `dinner` | belongs to `Member` | meal units consumed on a day |
| `Expense` | shared cost | `category`, `amount`, `date`, `loggedByUserId` | logged by `User` | money spent for the mess |
| `LedgerTransaction` | money movement | `memberId`, `amount`, `transactionType` | belongs to `Member` | positive = credit, negative = charge |
| `Bill` | monthly bill | `memberId`, `month`, `year`, `totalMeals`, `mealRate`, `mealCost`, `fixedCost`, `totalBillAmount`, `isFinalized` | belongs to `Member` | what a member owes for a month |

```cpp
struct Meal {
    int id{0};
    int memberId{0};
    QDate date;
    double breakfast{0.0};
    double lunch{0.0};
    double dinner{0.0};
    double total() const { return breakfast + lunch + dinner; }
};
```

> 🔎 The `Member` model uses `bool isActive` while the table uses `status TEXT`. The repository is responsible for converting between them.

---

## 8. 🧮 Bill Calculation Architecture

### 🔢 Flow

```mermaid
flowchart TD
    A["Total Mess Meals"] --> C["Meal Rate"]
    B["Total Shared Expenses"] --> C
    C --> D["Individual Meal Cost"]
    M["Member Total Meals"] --> D
    D --> F["+ Fixed Cost"]
    F --> G["Final Bill"]
    G --> H["Ledger Settlement"]

    style C fill:#dcfce7,stroke:#16a34a,color:#000
    style G fill:#fef9c3,stroke:#ca8a04,color:#000
    style H fill:#ffedd5,stroke:#ea580c,color:#000
```

### 📐 Formulas

```text
Meal Rate            = Total Shared Expenses / Total Mess Meals
Individual Meal Cost = Member Total Meals × Meal Rate
Final Bill           = Individual Meal Cost + Fixed Cost
Net Balance          = Ledger balance (payments, deposits, adjustments) − Final Bill
```

> 🟡 "Total Shared Expenses" must be defined precisely: whether fixed costs are inside or outside it must be decided once, or they will be counted twice. Document the choice in the code and tests.

### ⚠️ Edge cases

| Case | Required behaviour |
|---|---|
| 🔴 **Zero total meals** | Never divide. Return a business error (or a meal rate of 0 with a clear "no meals recorded" status). |
| **Inactive members** | Included only if they have meals in the month; excluded from equal fixed-cost splits unless policy says otherwise. Decide and test. |
| **Missing expense data** | Preview allowed with a warning; finalization blocked or confirmed explicitly. |
| **Duplicate monthly bill** | `UNIQUE(member_id, month, year)` is the safety net; the service checks first and returns a clear error. |
| **Already finalized** | Reject recalculation and re-finalization; finalized bills are immutable (corrections go through ledger adjustments). |
| **Invalid member** | Reject unknown member IDs. |
| **Negative / invalid values** | Reject negative meals or expenses and invalid month/year before any calculation. |

---

## 9. 🔁 Database Transaction Strategy

**Atomicity: either all related operations succeed, or none are committed.**

| Operation | Why a transaction is needed |
|---|---|
| 🧮 Finalize monthly bills | bills for all members must exist together |
| 💳 Create bill + ledger charge | a bill without its charge (or vice versa) corrupts balances |
| 🍱 Bulk daily meal save | the whole grid saves or nothing does |
| Any multi-step financial write | partial writes cause wrong balances |

```mermaid
flowchart TD
    S([finalizeMonthlyBill]) --> V{Validation passes?}
    V -- No --> E1[Return business error]
    V -- Yes --> B["BEGIN"]
    B --> W1["Insert bills (finalized)"]
    W1 --> W2["Insert BILL_CHARGE ledger rows"]
    W2 --> OK{All writes OK?}
    OK -- Yes --> C["COMMIT"]
    OK -- No --> R["ROLLBACK"]
    C --> Done([Success])
    R --> E2([Failure, nothing saved])

    style C fill:#dcfce7,stroke:#16a34a,color:#000
    style R fill:#fee2e2,stroke:#dc2626,color:#000
```

**Ownership:** the service decides *what* must be atomic; `DatabaseManager::executeInTransaction(work)` performs it. Repositories used inside a transaction must share the same connection and must **not** open their own nested transaction.

---

## 10. 🔐 Authentication & Security Architecture

### 📋 Architectural requirements (what must be true)

- Passwords are **never stored in plain text**; only a salted hash is stored.
- Each user has a **unique random salt**.
- Roles (`ADMIN`, `MANAGER`) restrict what a user can do; checks happen in the **service layer**, not only by hiding buttons.
- A single **session object** (`userId`, `username`, `role`) lives in memory after login and is cleared on logout.
- All SQL uses `QSqlQuery::prepare()` + `bindValue()`; never string concatenation.
- All input is validated in services before it reaches repositories.

### 🛠️ Implementation decisions (to confirm in code)

| Decision | Status |
|---|---|
| Hash algorithm | 🗓️ **Not decided/verified.** The earlier design proposed salted SHA-256. A single salted SHA-256 is fast to brute-force; if time allows, prefer a slow key-derivation function (Qt offers PBKDF2 via `QPasswordDigestor`). Record the final choice here. |
| Session storage | 🗓️ in-memory object passed to services that need it |
| Role matrix | 🗓️ define which role may finalize bills, manage users, etc. |

---

## 11. ⚠️ Error Handling

```text
Repository error (QSqlError)
        ↓  logged / converted
Service translates to a domain result or exception
        ↓
UI receives failure message
        ↓
QMessageBox or inline feedback
```

| Error kind | Raised in | Handled by | UI response |
|---|---|---|---|
| 🗄️ Database error | Repository | Service wraps into a generic failure (details logged) | "Could not save data" |
| ✏️ Validation error | Service | returned to UI with field/message | inline message |
| 🔐 Authentication error | `AuthService` | returned as a failed result | "Invalid username or password" (no hint which part) |
| 📏 Business-rule violation | Service | domain error | explanatory message (e.g. "Bill already finalized") |
| ⌨️ Invalid input format | UI (basic) + Service (authoritative) | — | highlight field |

🔴 Never show raw `QSqlError` text to users and never let repository exceptions escape into widgets.

---

## 12. 📨 Model / DTO / Value Object Strategy

Keep it simple for undergraduates:

- **Domain models** (`Member`, `Meal`, …) are the only data carriers between layers. No separate DTO classes unless a form genuinely needs one.
- **`std::optional<T>`** for "may not exist" lookups (`findById`, `findByUsername`).
- **`bool`** from repositories for write success.
- **Result pattern** from services: a small struct such as:

```cpp
template <typename T>
struct Result {
    bool ok{false};
    QString error;     // user-safe message
    T value{};
};
```

- **Value objects** (`DateRange`, optionally `Money`) only where they remove confusion (e.g. month/year pairs).
- Dashboard and reports use read-only aggregate structs (`DashboardMetrics`, `MonthlyReportData`).

---

## 13. 📏 Dependency Rules

| Layer | ✅ Can depend on | 🔴 Must NOT depend on |
|---|---|---|
| 🔵 UI | Services, Models, UI helpers | `QSqlQuery`, repositories, `DatabaseManager` |
| 🟢 Services | Repositories, Models, Utils | `QWidget`/`QMessageBox`, raw SQL |
| 🟠 Repositories | `DatabaseManager`, Models, Qt SQL | UI classes, services |
| 🟣 Database | SQLite / Qt SQL driver | business logic |
| 🟡 Models | Qt value types (`QString`, `QDate`) | everything else |

### 🔍 Code-review checklist

- [ ] No `#include <QSql...>` in `ui/` or `services/`
- [ ] No `#include <QWidget>`, `<QMessageBox>` in `services/` or `repositories/`
- [ ] No string-concatenated SQL anywhere
- [ ] No calculations (rates, totals, balances) in repositories or widgets
- [ ] Widgets get services via constructor, never `new XRepository`
- [ ] Multi-write financial operations use `executeInTransaction`

Quick grep checks: `grep -rn "QSql" src/ui src/services` and `grep -rn "QMessageBox\|QWidget" src/services src/repositories` should return nothing.

---

## 14. 💉 Dependency Injection Strategy

Plain **constructor injection**, no framework. Dependencies are passed by reference and owned by `main`/the application bootstrap.

```cpp
class BillCalculationService {
public:
    BillCalculationService(MemberRepository& members,
                           MealRepository& meals,
                           ExpenseRepository& expenses,
                           LedgerRepository& ledger,
                           BillRepository& bills,
                           DatabaseManager& db);
    // ...
};
```

| Benefit | Why |
|---|---|
| 🧪 Testability | tests pass fake or in-memory repositories |
| 🔧 Maintainability | dependencies are visible in the constructor |
| 🧱 Separation of concerns | a class cannot quietly reach into singletons |

Optional later step: give repositories abstract interfaces (`IMealRepository`) so tests can mock them. Not required for the first version.

---

## 15. 🚀 Application Startup Architecture

```mermaid
flowchart TD
    M["main.cpp"] --> Q["QApplication"]
    Q --> D["DatabaseManager.initialize(path)<br/>enable foreign keys, create schema"]
    D --> R["Create Repositories"]
    R --> S["Create Services (inject repositories)"]
    S --> L["Show LoginDialog"]
    L -- success --> W["Create MainWindow (inject services)"]
    L -- cancel --> X([Exit])
```

**Initialization order:** application object → database (fail fast with a clear message if it cannot open) → repositories → services → login → main window. Objects are created once and live until `QApplication::exec()` returns.

---

## 16. 🧭 UI Navigation Architecture

```text
Login
  ↓
Main Window
  ├── 📊 Dashboard
  ├── 👥 Members
  ├── 🍱 Meals
  ├── 💸 Expenses
  ├── 💳 Ledger
  ├── 🧮 Bills
  └── 📑 Reports
```

**Recommendation:** `QMainWindow` with a **sidebar list (`QListWidget`) + `QStackedWidget`**. Each module is one page widget; selecting a sidebar item switches the page.

| Option | Verdict |
|---|---|
| `QStackedWidget` + sidebar | ✅ recommended: clean, easy to add modules, each page owned by one developer |
| `QTabWidget` | acceptable for few pages, gets crowded with 7 |
| Multiple windows | ❌ harder state management |

Role-based visibility (hiding pages a role cannot use) is a UI convenience only; services enforce the real rules.

---

## 17. 📂 Project Directory Architecture

> 🗓️ **Target / planned structure.** Do not treat as existing unless verified in the repository; create folders only as modules are implemented.

```text
mess_manager/
├── CMakeLists.txt
├── README.md
├── src/
│   ├── main.cpp
│   ├── core/          🟡 DatabaseManager, exceptions
│   ├── models/        🟡 plain data structs
│   ├── repositories/  🟠 SQL access
│   ├── services/      🟢 business logic
│   ├── ui/            🔵 Qt widgets and dialogs
│   └── utils/         🟡 security, date, formatting helpers
├── assets/            icons, stylesheets
└── tests/             🗓️ test sources
```

---

## 18. 🧪 Testing Architecture

**Priority: business logic first, GUI last.** Framework suggestion: **Qt Test** (ships with Qt, integrates with CMake/CTest). 🗓️ Nothing here is implemented yet.

| Level | Targets | Examples | Priority |
|---|---|---|---|
| 🟢 Service unit tests | validation and rules | `MealServiceTest`, `LedgerServiceTest`, `AuthServiceTest` | ⭐⭐⭐ |
| 🧮 Bill calculation tests | formulas and edge cases | `BillCalculationServiceTest`: zero meals, inactive member, duplicate, finalized, rounding | ⭐⭐⭐ |
| 🟠 Repository tests | SQL correctness | run against an **in-memory SQLite** (`:memory:`) with the real schema | ⭐⭐ |
| 🔗 Integration tests | service + repository + DB | record meals and expenses → finalize → check ledger | ⭐⭐ |
| 🔵 UI tests | minimal smoke tests | login dialog opens, main window shows | ⭐ |

Rule of thumb: every bug found in calculations gets a test before the fix.

---

## 19. 👥 Team Architecture & Ownership

| Developer | Modules owned |
|---|---|
| 🔷 **Developer 1** | Architecture, Authentication, Dashboard, Database/Core |
| 🟩 **Developer 2** | Member Management, Meal Management |
| 🟧 **Developer 3** | Expense Management, Individual Ledger |
| 🟥 **Developer 4** | Bill Calculation |
| 🟪 **Developer 5** | Monthly Reports, UI/UX Integration |

> 🤝 **Ownership means responsibility, not exclusivity.** Everyone follows the shared layers, rules, and review checklist in [§13](#13-dependency-rules). Changes to shared code (`core/`, `models/`, schema) need Developer 1's review. Dependencies between owners:
> Dev 4 depends on Dev 2 and Dev 3 (meals, expenses, ledger); Dev 5 depends on Dev 4; Dev 1's dashboard depends on everyone's services.

---

## 20. 🌿 Git Development Architecture

```text
main
 ↓
dev/<developer>
 ↓
feature/<task>
```

| Step | Rule |
|---|---|
| 1 | Work only on `feature/<task>` branches |
| 2 | Never commit directly to `main` or develop directly on `dev/*` |
| 3 | Merge finished features into your `dev/<developer>` branch via Pull Request |
| 4 | Open a Pull Request into `main` for integration |
| 5 | **Code review** against the checklist in §13 before merging |
| 6 | Build and run available tests before requesting review |
| 7 | Keep `main` stable; enable branch protection (require PR + review) in GitHub settings |

---

## 21. 📈 Non-Functional Requirements

| Area | Requirements |
|---|---|
| ⚡ **Performance** | responsive UI; indexed/efficient SQL; avoid long operations on the GUI thread (reports and bulk work are small, so keep it simple and only add threading if needed) |
| 🔐 **Security** | password hashing with salt; prepared SQL; input validation; role checks in services |
| 🛡️ **Reliability** | transactions; DB constraints; consistent error handling; foreign keys on |
| 🔧 **Maintainability** | layered architecture; small classes; clear interfaces; consistent naming |
| 🎨 **Usability** | clear navigation; validation feedback; consistent look |

---

## 22. 📝 Design Decisions

| Decision | Choice | Reason |
|---|---|---|
| Language | C++17 | course requirement; `std::optional`, structured bindings |
| GUI toolkit | Qt 6 (Widgets) | mature desktop toolkit with built-in SQL and printing |
| Database | SQLite | zero-install, file-based, ACID |
| Architecture | Layered | simple, familiar, fits team split |
| Data access | Repository pattern | isolates SQL, easy to test and swap |
| Business logic | Service layer | rules testable without GUI |
| Wiring | Constructor DI | no framework, explicit dependencies |
| Build | CMake | standard for Qt 6 |
| Collaboration | GitHub Pull Requests | review and stable `main` |

---

## 23. 🔮 Future Extension Points

> Not to be implemented now; the design simply avoids blocking them.

| Future feature | How the architecture supports it |
|---|---|
| 🏢 Multiple messes | add a `mess_id` column to member/meal/expense/ledger/bill tables; services filter by current mess |
| ☁️ Cloud sync / remote database | repository interfaces can get a remote implementation |
| 🗄️ Different DB backend | only repositories and `DatabaseManager` change |
| 🔔 Notifications | a `NotificationService` triggered after bill finalization |
| 📊 Advanced analytics | new read-only services reusing existing repositories |
| 👤 More roles | extend the role check in the service layer and the `users.role` constraint |

---

## 24. ✅ Architecture Summary

- 🔵 **UI** shows data and collects input; 🟢 **services** hold every rule and calculation; 🟠 **repositories** run prepared SQL and map rows to models; 🟣 **SQLite** stores the data safely with constraints and transactions.
- **Data flows down as requests and up as models/results**; the GUI never touches SQL.
- **Maintainable** because each class has one job, dependencies are explicit, and the riskiest logic (billing) is isolated and testable.
- **Team-friendly**: five owners, shared rules, review checklist, and a protected `main`.
- **Evolvable**: new modules, backends, or features slot in by adding services/repositories, not by rewriting existing layers.

---

### 🔎 Consistency check (self-review)

| # | Check | Result |
|---|---|---|
| 1 | Every module follows UI → Service → Repository → DB | ✅ (Dashboard/Report reuse services read-only) |
| 2 | No UI component accesses SQL | ✅ |
| 3 | Business logic outside the UI | ✅ |
| 4 | Repositories contain no calculations | ✅ |
| 5 | Bill calculation depends on members, meals, expenses, ledger | ✅ |
| 6 | Multi-write financial operations use transactions | ✅ |
| 7 | DB relationships match models | ✅ (note `status` ↔ `isActive` mapping) |
| 8 | Ownership matches the five-person structure | ✅ |
| 9 | Diagrams match the text | ✅ |
| 10 | No nonexistent implementation claimed as done | ✅ everything marked planned; repo not inspected |
