# Employee Salary Management System

A web-based salary management system for HR to manage employee salary information for 10,000+ employees.

This project was built as part of an engineering assessment focused on product thinking, software architecture, engineering quality.

---

## Problem

HR currently manages employee salary data across multiple countries using spreadsheets.

As the organization grows (~10,000 employees), Excel becomes difficult for:

- Managing employee records
- Searching employees
- Salary sorting, filter
- Answering compensation-related questions

This application replaces spreadsheets with a centralized web application.

---

## Features

### Authentication

- JWT Authentication
- Role Based Access
  - HR
  - Employee

---

### Employee Management

- Create Employee
- Update Employee
- Delete Employee
- View Employee
- View Employee Details

---

### Search & Filtering

- Search by Employee ID
- Search by Name

Filters

- Country
- Department
- Designation
- Salary Range

Sorting

- Name
- Salary
- Country
- Joining Date

Pagination

---

### Dashboard

Displays important HR metrics

- Total Employees
- Average Salary
- Highest Salary
- Lowest Salary

Charts for later

- Employees by Country
- Employees by Designation
- Salary Distribution

---

### Salary Analytics for later

- Average Salary per Country
- Average Salary per Designation
- Top Paid Employees
- Lowest Paid Employees
- Salary Distribution

---

### Data Seeding

Generates

- 10,000 Employees
- Multiple Countries
- Multiple Departments
- Multiple Designations

---

## Tech Stack

### Frontend

- ReactJs
- TypeScript
- NextJs

### Backend

- NodeJs
- NestJs
- TypeScript
- Prisma ORM
- SQLite

### Testing

- Jest
- Supertest

---

## Architecture

Client

↓

REST API

↓

Service Layer

↓

Repository

↓

SQLite

---

## Project Structure

backend/

frontend/

docs/

---

## Running

### Backend

```bash
npm install
npm run prisma:migrate
npm run seed
npm run dev
```

### Frontend

```bash
npm install
npm run dev
```

---

## Testing

### Backend

```bash
npm test
```

---

## AI Usage

AI was intentionally used to accelerate development while all generated code was reviewed and modified before inclusion.

Examples:

- Boilerplate generation
- Seed generation
- Test scaffolding
- API documentation
- UI scaffolding

Business logic, architecture, and final decisions were manually verified.

---

## Future Improvements

- Payroll Processing
- Salary Revision History
- Audit Logs
- Import Excel
- Export PDF
- Notifications
- Multi-tenant Support
- Currency Conversion
- AI Salary Assistant
