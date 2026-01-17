# Requirements Document

## Introduction

DompetKu-ORM is a personal expense tracker application built with Laravel and Eloquent ORM. This is the first project in a three-part learning series designed to compare different database approaches in Laravel (ORM → QueryBuilder → NoSQL). The application follows an API-first approach to enable future frontend flexibility while focusing on mastering Eloquent relationships and Laravel best practices.

## Glossary

- **User**: An authenticated individual who can manage their personal financial data
- **Transaction**: A financial record representing either income or expense with amount, date, and description
- **Category**: A classification system for organizing transactions (e.g., Food, Transport, Salary)
- **Balance**: The calculated difference between total income and total expenses for a user
- **Dashboard**: The main interface displaying financial overview and recent activity
- **API**: Application Programming Interface providing JSON responses for all operations
- **Sanctum**: Laravel's authentication system for API token management

## Requirements

### Requirement 1: User Authentication and Authorization

**User Story:** As a user, I want to register and login to the system, so that I can securely manage my personal financial data.

#### Acceptance Criteria

1. WHEN a user provides valid registration details, THE System SHALL create a new user account and return an authentication token
2. WHEN a user provides valid login credentials, THE System SHALL authenticate the user and return an access token
3. WHEN a user accesses any financial data endpoint, THE System SHALL verify the user's authentication token
4. WHEN a user requests their own data, THE System SHALL return only data belonging to that authenticated user
5. WHEN a user attempts to access another user's data, THE System SHALL deny access and return an authorization error

### Requirement 2: User Profile Management

**User Story:** As a user, I want to manage my profile information, so that I can keep my account details current.

#### Acceptance Criteria

1. WHEN a user requests their profile, THE System SHALL return the user's current profile information
2. WHEN a user updates their profile with valid data, THE System SHALL save the changes and return the updated profile
3. WHEN a user provides invalid profile data, THE System SHALL reject the update and return validation errors
4. THE System SHALL validate email uniqueness across all users
5. THE System SHALL require password confirmation for sensitive profile changes

### Requirement 3: Category Management

**User Story:** As a user, I want to create and manage expense categories, so that I can organize my transactions effectively.

#### Acceptance Criteria

1. WHEN a user creates a category with valid data, THE System SHALL save the category and associate it with the user
2. WHEN a user requests their categories, THE System SHALL return only categories belonging to that user
3. WHEN a user updates a category, THE System SHALL modify only categories they own
4. WHEN a user deletes a category, THE System SHALL remove the category and handle associated transactions appropriately
5. THE System SHALL prevent duplicate category names within a user's categories
6. WHEN a user attempts to delete a category with existing transactions, THE System SHALL either prevent deletion or handle transaction reassignment

### Requirement 4: Transaction Management

**User Story:** As a user, I want to record and manage my financial transactions, so that I can track my income and expenses.

#### Acceptance Criteria

1. WHEN a user creates a transaction with valid data, THE System SHALL save the transaction with amount, date, type, description, and category
2. WHEN a user requests their transactions, THE System SHALL return only transactions belonging to that user
3. WHEN a user updates a transaction, THE System SHALL modify only transactions they own
4. WHEN a user deletes a transaction, THE System SHALL remove the transaction and update related calculations
5. THE System SHALL validate that transaction amounts are positive numbers
6. THE System SHALL require a valid category for each transaction
7. THE System SHALL distinguish between income and expense transaction types

### Requirement 5: Balance Calculation

**User Story:** As a user, I want to see my current balance, so that I can understand my financial position.

#### Acceptance Criteria

1. WHEN a user requests their balance, THE System SHALL calculate the difference between total income and total expenses
2. WHEN a transaction is added, THE System SHALL update the user's balance calculation
3. WHEN a transaction is modified, THE System SHALL recalculate the user's balance
4. WHEN a transaction is deleted, THE System SHALL adjust the user's balance accordingly
5. THE System SHALL return accurate balance information in real-time

### Requirement 6: Dashboard Analytics

**User Story:** As a user, I want to see a dashboard with financial insights, so that I can quickly understand my spending patterns.

#### Acceptance Criteria

1. WHEN a user accesses the dashboard, THE System SHALL display current balance, monthly summary, and recent transactions
2. WHEN calculating monthly summaries, THE System SHALL group income and expenses by month
3. WHEN displaying recent transactions, THE System SHALL show the last 10 transactions in chronological order
4. THE System SHALL include category information with each transaction display
5. THE System SHALL calculate and display monthly income vs expense comparisons

### Requirement 7: Transaction Filtering and Search

**User Story:** As a user, I want to filter and search my transactions, so that I can find specific financial records quickly.

#### Acceptance Criteria

1. WHEN a user filters by date range, THE System SHALL return transactions within the specified period
2. WHEN a user filters by category, THE System SHALL return transactions belonging to the selected category
3. WHEN a user filters by transaction type, THE System SHALL return either income or expense transactions
4. WHEN a user searches by description, THE System SHALL return transactions containing the search term
5. THE System SHALL support combining multiple filter criteria
6. THE System SHALL return filtered results in chronological order

### Requirement 8: Data Export and Reporting

**User Story:** As a user, I want to export my transaction data, so that I can analyze it externally or keep records.

#### Acceptance Criteria

1. WHEN a user requests a data export, THE System SHALL generate a report containing their transaction history
2. WHEN exporting data, THE System SHALL include transaction date, amount, type, description, and category
3. WHEN a user specifies a date range for export, THE System SHALL include only transactions within that period
4. THE System SHALL support CSV format for data export
5. THE System SHALL include summary totals in exported reports

### Requirement 9: Data Validation and Error Handling

**User Story:** As a developer, I want comprehensive validation and error handling, so that the API provides clear feedback and maintains data integrity.

#### Acceptance Criteria

1. WHEN invalid data is submitted, THE System SHALL return structured validation error messages
2. WHEN a database error occurs, THE System SHALL return appropriate error responses without exposing sensitive information
3. WHEN a user attempts unauthorized actions, THE System SHALL return 403 Forbidden responses
4. WHEN requested resources don't exist, THE System SHALL return 404 Not Found responses
5. THE System SHALL validate all input data according to defined business rules
6. THE System SHALL sanitize user input to prevent security vulnerabilities

### Requirement 10: Database Relationships and Performance

**User Story:** As a developer, I want efficient database queries using Eloquent ORM, so that the application performs well and demonstrates ORM best practices.

#### Acceptance Criteria

1. WHEN loading transactions with categories, THE System SHALL use eager loading to prevent N+1 query problems
2. WHEN calculating aggregates, THE System SHALL use database-level calculations rather than application-level loops
3. THE System SHALL implement proper foreign key relationships between users, categories, and transactions
4. THE System SHALL use Eloquent scopes for common query patterns
5. THE System SHALL implement database indexes for frequently queried fields
6. WHEN performing bulk operations, THE System SHALL use efficient query methods