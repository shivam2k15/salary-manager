# System Architecture

```text
                   +---------------------+
                   |      React UI       |
                   +---------------------+
                              |
                     REST API (HTTPS)
                              |
                   +---------------------+
                   | NestJs Controllers |
                   +---------------------+
                              |
                   +---------------------+
                   | Service Layer       |
                   | Business Logic      |
                   +---------------------+
                              |
                   +---------------------+
                   | Repository Layer    |
                   +---------------------+
                              |
                        Prisma ORM
                              |
                   +---------------------+
                   | SQLite Database     |
                   +---------------------+
```

## Overview

The system is organized into a layered architecture with a frontend UI, backend API, service layer, repository layer, and SQLite database.

## Components

- Frontend: React-based user interface for HR and employee workflows
- Backend: REST API for authentication, employee management
- Service Layer: Contains business logic and orchestration
- Repository Layer: Encapsulates data-access logic
- Prisma ORM: Provides database access and schema management
- SQLite: Lightweight relational database suitable for assessment purposes
