# Mess Manager

A desktop Mess Management System built with **C++ and Qt**.

## Overview

Mess Manager is a desktop application designed to simplify the management of shared mess operations, including members, meals, expenses, individual ledgers, bill calculation, and monthly reports.

The project is being developed as a collaborative university project by a team of five Computer Science students.

## Core Modules

- Authentication
- Member Management
- Meal Management
- Expense Management
- Individual Ledger
- Bill Calculation
- Dashboard
- Monthly Reports
- Database Management

## Technology Stack

- **Language:** C++
- **GUI Framework:** Qt
- **Database:** SQLite
- **Build System:** CMake
- **Version Control:** Git & GitHub

## Architecture

The application follows a layered architecture:

```text
Qt GUI
   ↓
Service Layer
   ↓
Repository Layer
   ↓
SQLite Database