# 👥 Team Responsibilities & Developer Information

> Official source of truth for **who is responsible for what** in Mess Manager. For how the software works, see the **System Architecture** page.

---

## 1. Team Overview

Mess Manager is a university project built by a **five-person team** using **C++17** and **Qt 6**. Each developer has **primary ownership** of specific modules. Ownership does **not** mean working in isolation: modules depend on each other, so developers must communicate whenever shared models or interfaces are affected.

| # | Developer | Primary Responsibility | Difficulty |
|---|---|---|---|
| 1 | Raian Islam Eash | Authentication + Member Management | 🟢 Easy |
| 2 | Akash | Meal Management + Basic Dashboard UI | 🟢 Easy |
| 3 | Fahim Ahmed | Expense + Individual Ledger | 🟡 Medium |
| 4 | Joy Debnath | Bill Calculation | 🔴 Hard |
| 5 | Md Ismail | Reports + UI/UX + Integration | 🔴 Medium/Hard |

> 📌 **Architecture rule for everyone:** `UI → Service → Repository → Database`. See [§9](#9-shared-development-rules).

---

## 2. Team Architecture

```mermaid
flowchart TD
    MM["🏢 Mess Manager"]

    MM --> R["Raian Islam Eash"]
    MM --> A["Akash"]
    MM --> F["Fahim Ahmed"]
    MM --> J["Joy Debnath"]
    MM --> I["Md Ismail"]

    R --> R1["Authentication"]
    R --> R2["Member Management"]

    A --> A1["Meal Management"]
    A --> A2["Basic Dashboard UI"]

    F --> F1["Expense Management"]
    F --> F2["Individual Ledger"]

    J --> J1["Bill Calculation"]

    I --> I1["Monthly Reports"]
    I --> I2["UI/UX"]
    I --> I3["Integration"]

    style MM fill:#e0e7ff,stroke:#4f46e5,color:#000
    style R fill:#dcfce7,stroke:#16a34a,color:#000
    style A fill:#dcfce7,stroke:#16a34a,color:#000
    style F fill:#fef9c3,stroke:#ca8a04,color:#000
    style J fill:#fee2e2,stroke:#dc2626,color:#000
    style I fill:#fee2e2,stroke:#dc2626,color:#000
```

---

## 3. Developer Responsibilities

### 🟢 Developer 1 — Raian Islam Eash

**Primary Role:** Authentication and basic Member Management

**Assigned Modules:** Authentication · Member Management

**Main Responsibilities**
- Login UI
- User authentication, login/logout
- Basic user validation
- Add, edit, delete/deactivate, and search members
- Member information forms
- Basic input validation

**Expected Deliverables**
- Working login and logout flow
- Member add / edit / deactivate / search screens
- Validation for login and member forms

**Dependencies:** provides member and authentication functionality that Meal Management, Bill Calculation, and reports build on.

**Difficulty:** 🟢 Easy

> ℹ️ Not responsible for overall system architecture, database architecture, complex dashboard logic, or financial calculations.

---

### 🟢 Developer 2 — Akash

**Primary Role:** Meal Management and basic Dashboard UI

**Assigned Modules:** Meal Management · Basic Dashboard UI

**Main Responsibilities**
- Daily meal entry
- Breakfast, lunch, and dinner tracking
- Edit meal entries
- Daily and monthly meal display
- Basic dashboard cards
- Simple UI integration

**Expected Deliverables**
- Daily meal entry and edit screen
- Daily and monthly meal views
- Basic dashboard cards

**Dependencies:** uses members from Member Management; provides meal data to Bill Calculation.

**Difficulty:** 🟢 Easy

> ℹ️ Not responsible for bill calculation, complex financial logic, database architecture, or major cross-module integration.

---

### 🟡 Developer 3 — Fahim Ahmed

**Primary Role:** Expense Management and Individual Ledger

**Assigned Modules:** Expense Management · Individual Ledger

**Main Responsibilities**
- Add, edit, and delete expenses
- Expense categories, validation, and history
- Monthly expense totals
- Member payments, deposits, bill charges, and adjustments
- Member balances
- Ledger transaction history

**Expected Deliverables**
- Expense entry, edit, and history screens with monthly totals
- Ledger screens for payments, deposits, adjustments, balances, and history

**Dependencies:** uses members; provides expense totals and ledger data to Bill Calculation and reports.

**Difficulty:** 🟡 Medium

---

### 🔴 Developer 4 — Joy Debnath

**Primary Role:** Bill Calculation Engine

**Assigned Modules:** Bill Calculation

**Main Responsibilities**
- Monthly bill calculation
- Meal-rate calculation and individual meal cost
- Fixed costs
- Bill preview and bill finalization
- Financial validation
- Duplicate bill prevention
- Zero-meal handling
- Ledger settlement integration
- Bill calculation testing

**Expected Deliverables**
- Bill preview and finalization
- Tested calculation logic, including zero-meal and duplicate-bill cases
- Ledger settlement on finalization

**Dependencies:** consumes members, meals, expenses, and ledger data from the other developers.

**Difficulty:** 🔴 Hard

---

### 🔴 Developer 5 — Md Ismail

**Primary Role:** Reports, UI/UX, and cross-module integration

**Assigned Modules:** Monthly Reports · UI/UX Integration · Cross-module Integration

**Main Responsibilities**
- Monthly reports, member statements, meal summaries, and expense summaries
- PDF/CSV export where implemented
- Report UI
- Main navigation and UI consistency
- Cross-module integration and integration testing
- Final UI/UX refinement

**Expected Deliverables**
- Report screens and exports
- Main navigation connecting all modules
- Integration testing and final UI polish

**Dependencies:** consumes finalized data from Bill Calculation, Meals, Expenses, Ledger, and Members; depends on every module reaching a working state for integration.

**Difficulty:** 🔴 Medium/Hard

---

## 4. Module Ownership Matrix

| Module | Primary Owner | Supporting Developers |
|---|---|---|
| Authentication | Raian Islam Eash | — |
| Member Management | Raian Islam Eash | Md Ismail |
| Meal Management | Akash | Joy Debnath |
| Dashboard UI | Akash | Raian Islam Eash |
| Expense Management | Fahim Ahmed | Joy Debnath |
| Individual Ledger | Fahim Ahmed | Joy Debnath |
| Bill Calculation | Joy Debnath | Fahim Ahmed, Akash |
| Monthly Reports | Md Ismail | Joy Debnath |
| UI/UX Integration | Md Ismail | All |
| Cross-module Integration | Md Ismail | Raian Islam Eash |

> The **primary owner** is responsible for implementation and maintenance. **Supporting developers** assist when their module is affected by a change.

---

## 5. Dependency & Collaboration Map

```mermaid
flowchart TD
    M["Member Management<br/>(Raian)"] --> ML["Meal Management<br/>(Akash)"]
    ML --> B["Bill Calculation<br/>(Joy)"]
    E["Expense Management<br/>(Fahim)"] --> B
    L["Individual Ledger<br/>(Fahim)"] <--> B
    B --> R["Monthly Reports<br/>(Md Ismail)"]
    L --> R
```

| Developer | Contribution to the flow |
|---|---|
| Raian | Provides member and authentication functionality |
| Akash | Provides meal information |
| Fahim | Provides expenses and ledger data |
| Joy | Consumes financial and meal data for bill calculation, and posts bill charges to the ledger |
| Md Ismail | Consumes finalized data for reports and integrates the UI |

All developers coordinate when shared models or interfaces change.

---

## 6. Responsibility Boundaries

| Developer | Responsible for | Coordinate before… |
|---|---|---|
| **Raian Islam Eash** | Authentication, Member management | changing shared database models · changing authentication interfaces · changing member schema |
| **Akash** | Meal management, Basic dashboard UI | changing meal data structures · changing dashboard data contracts · changing meal-related database schema |
| **Fahim Ahmed** | Expenses, Ledger | changing financial transaction structures · changing ledger semantics · changing expense schema |
| **Joy Debnath** | Bill calculation | changing bill formulas · changing bill schema · changing finalization behavior · changing financial rules |
| **Md Ismail** | Reports, UI/UX integration, Cross-module integration | changing shared UI components · changing navigation · changing report data contracts · making cross-module changes |

---

## 7. Git Branch Ownership

```text
main
 ↓
dev/<developer>
 ↓
feature/<task>
```

Each developer works primarily through their own `dev/<developer>` branch and creates a `feature/<task>` branch for each individual task. Do not develop directly on `main`.

**Example feature branches** (not mandatory; follow the repository's convention if it differs):

```text
feature/authentication
feature/member-management
feature/meal-entry
feature/expense-management
feature/ledger
feature/bill-calculation
feature/monthly-reports
feature/dashboard-ui
```

---

## 8. Pull Request Responsibilities

Every developer must:

1. Create a feature branch.
2. Implement the assigned task.
3. Test locally.
4. Commit logically.
5. Push the feature branch.
6. Create a Pull Request.
7. Explain what changed.
8. Mention affected modules.
9. Resolve review comments.
10. Ensure the branch is safe to merge.

> 🔔 Pull Requests matter most when a change affects **another developer's module**. Mention that owner in the PR so they can review it.

---

## 9. Shared Development Rules

### Code
- C++17 and Qt 6 conventions
- Meaningful naming
- Small, focused classes and functions
- No unnecessary duplication

### Architecture
- `UI → Service → Repository → Database`
- No direct SQL from UI
- No business logic in UI
- No UI logic in repositories
- Models stay independent and reusable
- Shared interfaces and models are discussed **before** breaking changes

### Database
- Prepared statements
- Foreign keys
- Validation
- Transactions for multi-step financial operations

### Git
- Feature branches
- Meaningful commits
- Pull Requests
- No unnecessary direct changes to `main`

---

## 10. Definition of Done

A task is complete only when:

- [ ] Implementation is finished
- [ ] Code compiles
- [ ] Required validation exists
- [ ] Errors are handled
- [ ] Architecture rules are followed
- [ ] Relevant tests are completed
- [ ] UI is integrated where required
- [ ] Documentation is updated where necessary
- [ ] Pull Request is created
- [ ] Review comments are resolved
- [ ] Feature has been tested

---

## 11. Cross-Module Communication Rules

Module ownership does **not** mean isolated development. Inform affected owners when you change shared code:

| If this changes… | …inform | Because |
|---|---|---|
| **Meal** model (Akash) | Joy | bill calculation uses meals |
| **LedgerTransaction** (Fahim) | Joy | bills interact with the ledger |
| **Member** (Raian) | Akash, Joy | meals and bills depend on members |
| **Bill** (Joy) | Fahim, Md Ismail | ledger and reports depend on bills |
| Shared UI / navigation (Md Ismail) | affected module owners | their screens are embedded in it |

---

## 12. Team Development Flow

```mermaid
flowchart TD
    A([Issue]) --> B[Assign Developer]
    B --> C[Feature Branch]
    C --> D[Implementation]
    D --> E[Local Testing]
    E --> F[Pull Request]
    F --> G[Code Review]
    G --> H[Integration Testing]
    H --> I[Merge]
    I --> J([Main])
```

---

## 13. Final Responsibility Summary

### 🟢 Raian Islam Eash
Authentication + Member Management

### 🟢 Akash
Meal Management + Basic Dashboard UI

### 🟡 Fahim Ahmed
Expense Management + Individual Ledger

### 🔴 Joy Debnath
Bill Calculation Engine

### 🔴 Md Ismail
Monthly Reports + UI/UX + Cross-module Integration

> **Every developer owns their assigned modules, but the entire team shares responsibility for code quality, testing, documentation, and successful integration of the final application.**
