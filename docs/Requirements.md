# Salary Management System Requirements

## Project Goal

Build a web-based Employee Salary Management System that replaces spreadsheet-based salary management for HR.

## Users

### HR Manager

Primary user. Can:

- Login
- Manage Employees
- View Dashboard
- Ask Salary Questions
- Export Reports (may be later)

### Employee

Can:

- Login
- View Own Profile
- View Own Salary Information

Cannot:

- Modify Salary
- View Other Employees

## Functional Requirements

### Authentication

- Secure Login
- JWT Authentication
- Role Based Authorization

### Employee Management

HR should be able to:

- Create Employee
- Update Employee
- Delete Employee
- Search Employees
- View Employee Details

### Employee Listing

Supports:

Search:

- Employee Name
- Employee ID

Filtering:

- Country
- Department
- Designation
- Salary Range

Sorting:

- Name
- Salary
- Country

Pagination

### Dashboard

Show:

- Total Employees
- Average Salary
- Highest Salary
- Lowest Salary

### Salary Analytics

Generate:

- Average Salary by Country
- Average Salary by Designation
- Top Paid Employees
- Lowest Paid Employees

### Seeding

Generate 10,000 realistic employees.

Fields:

- Name
- Employee ID
- Country
- Department
- Designation
- Salary
- Phone
- Address

## Non Functional Requirements

- Fast search
- Pagination
- Maintainable architecture
- Testable services
- Clear API design
- Modular code
- Production-ready project structure

## Out of Scope

The following are intentionally excluded due to assessment scope:

- Payroll Processing
- Income Tax
- Attendance
- Leave Management
- Recruitment
- Performance Reviews
- Salary Revision Workflow
- Approval Workflow
- Notifications
- Audit History
- Multi Currency Conversion
- Excel Import
- AI Assistant

## Success Criteria

- Fully working application
- 10,000 seeded employees
- Responsive UI
- Tested business logic
- Clean architecture
- Easy to extend
