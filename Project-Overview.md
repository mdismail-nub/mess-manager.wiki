<div align="center">

# 🏠 Mess Manager

### A C++ & Qt Desktop Application for Smart Mess Management

<br>

<img src="https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white">
<img src="https://img.shields.io/badge/GUI-Qt-41CD52?style=for-the-badge&logo=qt&logoColor=white">
<img src="https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white">
<img src="https://img.shields.io/badge/Build-CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white">

<br><br>

<img src="https://img.shields.io/badge/Status-In%20Development-orange?style=flat-square">
<img src="https://img.shields.io/badge/Version-MVP%20v1.0-blue?style=flat-square">
<img src="https://img.shields.io/badge/Platform-Desktop-lightgrey?style=flat-square">

</div>

---

## 🎯 What is Mess Manager?

**Mess Manager** is a desktop application designed to digitize and simplify the management of a shared mess.

Instead of maintaining meal sheets, expense notebooks, calculators, and individual balances separately, the system brings everything into **one centralized application**.

> **Record → Calculate → Track → Report**

---

## 🚀 Project Goals

| Goal | Description |
|---|---|
| 👥 **Member Management** | Maintain member information and status |
| 🍽️ **Meal Tracking** | Record and monitor daily meal consumption |
| 💰 **Expense Tracking** | Manage shared and individual mess expenses |
| 📒 **Individual Ledger** | Track each member's financial transactions |
| 🧮 **Automatic Calculation** | Calculate meal rates and monthly bills |
| 📊 **Reports** | Generate useful monthly summaries |
| 🖥️ **Desktop GUI** | Provide a clean and practical Qt interface |
| 🗄️ **Data Management** | Store application data reliably using SQLite |

---

## 🧩 Core Modules

<table>
<tr>
<td width="50%">

### 🔐 Authentication
User login, access control, and session management.

### 👥 Member Management
Add, update, remove, and view mess members.

### 🍽️ Meal Management
Record daily meals and maintain meal history.

### 💳 Expense Management
Record and categorize mess expenses.

</td>

<td width="50%">

### 📒 Individual Ledger
Track individual transactions and balances.

### 🧮 Bill Calculation
Calculate meal rates, monthly bills, and settlements.

### 📊 Dashboard
Display important mess statistics and summaries.

### 📑 Monthly Reports
Generate monthly financial and meal reports.

</td>
</tr>
</table>

---

## 🏗️ Technical Foundation

<table>
<tr>
<th>Technology</th>
<th>Purpose</th>
</tr>

<tr>
<td><b>⚙️ C++</b></td>
<td>Core application logic</td>
</tr>

<tr>
<td><b>🎨 Qt</b></td>
<td>Desktop GUI development</td>
</tr>

<tr>
<td><b>🗄️ SQLite</b></td>
<td>Local data storage</td>
</tr>

<tr>
<td><b>🔨 CMake</b></td>
<td>Build configuration and project management</td>
</tr>

<tr>
<td><b>🔀 Git & GitHub</b></td>
<td>Version control and team collaboration</td>
</tr>
</table>

---

## 🧱 Architecture Philosophy

The application will follow a **layered architecture** to keep the code modular and maintainable.

```text
┌───────────────────────────────┐
│          Qt GUI Layer         │
│     Windows • Forms • UI      │
└───────────────┬───────────────┘
                ↓
┌───────────────────────────────┐
│        Service Layer          │
│       Business Logic          │
└───────────────┬───────────────┘
                ↓
┌───────────────────────────────┐
│      Repository Layer         │
│       Data Operations         │
└───────────────┬───────────────┘
                ↓
┌───────────────────────────────┐
│        SQLite Database        │
│          Data Storage         │
└───────────────────────────────┘