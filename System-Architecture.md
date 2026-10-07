<div align="center">

# 🏗️ System Architecture

### Mess Manager — Technical Architecture

![Architecture](https://img.shields.io/badge/Architecture-Layered-blue?style=for-the-badge)
![Language](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Framework](https://img.shields.io/badge/Qt-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![Database](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

</div>

---

## 📌 Overview

Mess Manager follows a **layered architecture** designed to separate the user interface, business logic, data-access operations, and persistent storage.

The primary goal is to keep each layer focused on a specific responsibility and prevent different parts of the application from becoming tightly coupled.

---

# 🧱 Architecture

```text
┌─────────────────────────────────────────────────────┐
│                    PRESENTATION                     │
│                                                     │
│              Qt Widgets / GUI Layer                 │
│                                                     │
│  Login │ Dashboard │ Members │ Meals │ Expenses     │
│         Ledger │ Bills │ Reports │ Settings         │
└──────────────────────────┬──────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────┐
│                     SERVICE                         │
│                                                     │
│                 Business Logic Layer                │
│                                                     │
│ AuthenticationService                              │
│ MemberService                                      │
│ MealService                                        │
│ ExpenseService                                     │
│ LedgerService                                      │
│ BillCalculationService                             │
│ ReportService                                      │
└──────────────────────────┬──────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────┐
│                   REPOSITORY                        │
│                                                     │
│                Data Access Layer                    │
│                                                     │
│ MemberRepository                                   │
│ MealRepository                                     │
│ ExpenseRepository                                  │
│ LedgerRepository                                   │
│ BillRepository                                     │
│ ReportRepository                                   │
└──────────────────────────┬──────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────┐
│                    DATABASE                         │
│                                                     │
│                    SQLite                           │
│                                                     │
│ Members │ Meals │ Expenses │ Ledger │ Bills         │
└─────────────────────────────────────────────────────┘