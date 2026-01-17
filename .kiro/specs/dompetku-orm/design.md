# Design Document: DompetKu-ORM

## Overview

DompetKu-ORM is a Laravel-based personal expense tracker designed to demonstrate Eloquent ORM best practices and relationships. The application follows an API-first architecture using Laravel Sanctum for authentication, providing JSON responses for all operations to enable future frontend flexibility.

The system manages three core entities: Users, Categories, and Transactions, with clear ownership boundaries ensuring data isolation between users. The design emphasizes learning objectives around Eloquent relationships, query optimization, and Laravel API development patterns.

## Technical Requirements

**Framework and Language**
- Laravel 12 (latest version released February 2025)
- PHP 8.4 for optimal performance and modern features
- MySQL 8.0+ for robust relational database support

**Key Dependencies**
- Laravel Sanctum for API authentication
- Eloquent ORM for database relationships
- Laravel's built-in validation and form requests
- PHPUnit 11+ for unit testing
- Property-based testing framework for correctness validation

**Development Environment**
- Compatible with Laravel Herd for local development
- Composer for dependency management
- Artisan CLI for Laravel commands
- Database migrations and seeders for schema management

## Architecture

### High-Level Architecture

```mermaid
graph TB
    Client[API Client] --> Router[Laravel Router]
    Router --> Auth[Sanctum Middleware]
    Auth --> Controller[API Controllers]
    Controller --> Request[Form Requests]
    Controller --> Resource[API Resources]
    Controller --> Service[Service Layer]
    Service --> Model[Eloquent Models]
    Model --> DB[(MySQL Database)]
    
    subgraph "Laravel Application"
        Router
        Auth
        Controller
        Request
        Resource
        Service
        Model
    end
```

### Database Schema Design

```mermaid
erDiagram
    users {
        id bigint PK
        name varchar
        email varchar UK
        email_verified_at timestamp
        password varchar
        created_at timestamp
        updated_at timestamp
    }
    
    categories {
        id bigint PK
        user_id bigint FK
        name varchar
        description text
        created_at timestamp
        updated_at timestamp
    }
    
    transactions {
        id bigint PK
        user_id bigint FK
        category_id bigint FK
        amount decimal
        type enum
        description text
        transaction_date date
        created_at timestamp
        updated_at timestamp
    }
    
    personal_access_tokens {
        id bigint PK
        tokenable_type varchar
        tokenable_id bigint
        name varchar
        token varchar UK
        abilities text
        last_used_at timestamp
        expires_at timestamp
        created_at timestamp
        updated_at timestamp
    }
    
    users ||--o{ categories : owns
    users ||--o{ transactions : owns
    categories ||--o{ transactions : categorizes
    users ||--o{ personal_access_tokens : authenticates
```

## Components and Interfaces

### Authentication Layer

**Sanctum Configuration**
- Token-based authentication for API access
- Personal access tokens with configurable expiration
- Middleware protection for all authenticated routes
- Token abilities for future permission granularity

**Authentication Flow**
1. User registration creates account and returns token
2. User login validates credentials and issues token
3. All API requests include Bearer token in Authorization header
4. Middleware validates token and sets authenticated user context

### API Controllers

**Base API Controller**
```php
abstract class BaseApiController extends Controller
{
    protected function successResponse($data, $message = 'Success', $code = 200)
    {
        return response()->json([
            'success' => true,
            'message' => $message,
            'data' => $data
        ], $code);
    }
    
    protected function errorResponse($message, $code = 400, $errors = null)
    {
        return response()->json([
            'success' => false,
            'message' => $message,
            'errors' => $errors
        ], $code);
    }
}
```

**Resource Controllers**
- `AuthController`: Registration, login, logout, profile management
- `CategoryController`: CRUD operations for user categories
- `TransactionController`: CRUD operations for user transactions
- `DashboardController`: Analytics and summary data
- `ReportController`: Filtering, search, and export functionality

### Form Request Validation

**Validation Classes**
- `RegisterRequest`: User registration validation
- `LoginRequest`: User login validation
- `CategoryRequest`: Category creation/update validation
- `TransactionRequest`: Transaction creation/update validation
- `FilterRequest`: Transaction filtering validation

**Validation Features**
- Custom validation rules for business logic
- Consistent error message formatting
- Automatic JSON response for validation failures
- Sanitization of user input

### API Resources

**Resource Classes**
- `UserResource`: User profile data transformation
- `CategoryResource`: Category data with transaction counts
- `TransactionResource`: Transaction data with category information
- `DashboardResource`: Aggregated dashboard data
- `TransactionCollection`: Paginated transaction lists

**Resource Benefits**
- Consistent JSON response structure
- Data transformation and formatting
- Conditional field inclusion
- Relationship loading control

### Service Layer

**Service Classes**
- `AuthService`: Authentication logic and token management
- `CategoryService`: Category business logic
- `TransactionService`: Transaction operations and calculations
- `DashboardService`: Analytics and reporting logic
- `ExportService`: Data export functionality

**Service Responsibilities**
- Business logic implementation
- Database transaction management
- Complex query operations
- Data aggregation and calculations

## Data Models

### User Model

**Eloquent Relationships**
```php
class User extends Authenticatable
{
    use HasApiTokens, HasFactory, Notifiable;
    
    public function categories()
    {
        return $this->hasMany(Category::class);
    }
    
    public function transactions()
    {
        return $this->hasMany(Transaction::class);
    }
    
    public function incomeTransactions()
    {
        return $this->hasMany(Transaction::class)->where('type', 'income');
    }
    
    public function expenseTransactions()
    {
        return $this->hasMany(Transaction::class)->where('type', 'expense');
    }
}
```

**Model Features**
- Sanctum token authentication
- Password hashing with mutators
- Email verification support
- Soft deletes for data retention

### Category Model

**Eloquent Relationships**
```php
class Category extends Model
{
    use HasFactory, SoftDeletes;
    
    public function user()
    {
        return $this->belongsTo(User::class);
    }
    
    public function transactions()
    {
        return $this->hasMany(Transaction::class);
    }
    
    public function scopeForUser($query, $userId)
    {
        return $query->where('user_id', $userId);
    }
}
```

**Model Features**
- User ownership validation
- Unique category names per user
- Soft deletes to preserve transaction history
- Query scopes for common patterns

### Transaction Model

**Eloquent Relationships**
```php
class Transaction extends Model
{
    use HasFactory, SoftDeletes;
    
    protected $casts = [
        'amount' => 'decimal:2',
        'transaction_date' => 'date',
        'type' => TransactionType::class,
    ];
    
    public function user()
    {
        return $this->belongsTo(User::class);
    }
    
    public function category()
    {
        return $this->belongsTo(Category::class);
    }
    
    public function scopeForUser($query, $userId)
    {
        return $query->where('user_id', $userId);
    }
    
    public function scopeIncome($query)
    {
        return $query->where('type', TransactionType::INCOME);
    }
    
    public function scopeExpense($query)
    {
        return $query->where('type', TransactionType::EXPENSE);
    }
    
    public function scopeInDateRange($query, $startDate, $endDate)
    {
        return $query->whereBetween('transaction_date', [$startDate, $endDate]);
    }
}
```

**Model Features**
- Enum casting for transaction types
- Decimal casting for precise amount handling
- Date casting for transaction dates
- Query scopes for filtering patterns
- Soft deletes for audit trail

### Enum Classes

**TransactionType Enum**
```php
enum TransactionType: string
{
    case INCOME = 'income';
    case EXPENSE = 'expense';
    
    public function label(): string
    {
        return match($this) {
            self::INCOME => 'Income',
            self::EXPENSE => 'Expense',
        };
    }
}
```
## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system-essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Authentication Token Management
*For any* valid user registration or login request, the system should create/validate the user and return a valid authentication token that can be used for subsequent API requests.
**Validates: Requirements 1.1, 1.2**

### Property 2: Data Isolation Enforcement  
*For any* authenticated user requesting their financial data (categories, transactions), the system should return only data belonging to that user and never expose data from other users.
**Validates: Requirements 1.4, 3.2, 4.2**

### Property 3: Authorization Boundary Protection
*For any* attempt to access or modify resources owned by another user, the system should deny access and return appropriate authorization errors.
**Validates: Requirements 1.5, 3.3, 4.3**

### Property 4: Profile Management Consistency
*For any* user profile update with valid data, the system should save the changes and return the updated profile, while rejecting invalid updates with proper validation errors.
**Validates: Requirements 2.1, 2.2, 2.3**

### Property 5: Email Uniqueness Constraint
*For any* user registration or profile update, the system should enforce email uniqueness across all users and reject duplicate email addresses.
**Validates: Requirements 2.4**

### Property 6: Category Ownership and Uniqueness
*For any* category operations, the system should enforce user ownership, prevent duplicate category names within a user's categories, and handle category deletion with proper transaction management.
**Validates: Requirements 3.1, 3.4, 3.5, 3.6**

### Property 7: Transaction Data Integrity
*For any* transaction creation or modification, the system should validate positive amounts, require valid categories, distinguish transaction types, and maintain proper user ownership.
**Validates: Requirements 4.1, 4.4, 4.5, 4.6, 4.7**

### Property 8: Balance Calculation Consistency
*For any* sequence of transaction operations (create, update, delete), the user's balance should always equal the difference between total income and total expenses, updating in real-time.
**Validates: Requirements 5.1, 5.2, 5.3, 5.4, 5.5**

### Property 9: Dashboard Data Completeness
*For any* dashboard request, the system should return current balance, monthly summaries grouped by month, recent transactions in chronological order with category information, and monthly income vs expense comparisons.
**Validates: Requirements 6.1, 6.2, 6.3, 6.4, 6.5**

### Property 10: Transaction Filtering Accuracy
*For any* combination of filter criteria (date range, category, type, description search), the system should return only transactions matching all specified criteria in chronological order.
**Validates: Requirements 7.1, 7.2, 7.3, 7.4, 7.5, 7.6**

### Property 11: Data Export Completeness
*For any* export request with optional date range filtering, the system should generate CSV reports containing all required transaction fields and summary totals for the specified period.
**Validates: Requirements 8.1, 8.2, 8.3, 8.4, 8.5**

### Property 12: Validation and Error Handling
*For any* invalid input or system error, the system should return structured error responses with appropriate HTTP status codes without exposing sensitive information.
**Validates: Requirements 9.1, 9.2, 9.3, 9.4, 9.5, 9.6**

### Property 13: Query Optimization and Performance
*For any* database operations involving relationships, the system should use eager loading, database-level calculations, proper foreign key constraints, Eloquent scopes, and efficient bulk operations.
**Validates: Requirements 10.1, 10.2, 10.3, 10.4, 10.5, 10.6**
## Error Handling

### API Error Response Structure

All API endpoints return consistent JSON error responses:

```json
{
    "success": false,
    "message": "Human-readable error message",
    "errors": {
        "field_name": ["Specific validation error messages"]
    }
}
```

### Error Categories

**Validation Errors (422)**
- Form request validation failures
- Business rule violations
- Data type mismatches
- Required field violations

**Authentication Errors (401)**
- Missing or invalid authentication tokens
- Expired tokens
- Malformed authorization headers

**Authorization Errors (403)**
- Attempting to access resources owned by other users
- Insufficient permissions for requested operations

**Resource Not Found (404)**
- Requesting non-existent categories, transactions, or users
- Invalid route endpoints

**Server Errors (500)**
- Database connection failures
- Unexpected application errors
- Third-party service failures

### Exception Handling Strategy

**Custom Exception Handler**
- Catches all exceptions and formats consistent JSON responses
- Logs errors for debugging without exposing sensitive information
- Maps Laravel exceptions to appropriate HTTP status codes
- Sanitizes error messages for security

**Validation Exception Handling**
- Automatically converts Laravel validation failures to JSON
- Preserves field-specific error messages
- Maintains consistent response structure

## Testing Strategy

### Dual Testing Approach

The application uses both unit testing and property-based testing for comprehensive coverage:

**Unit Tests**
- Test specific examples and edge cases
- Verify integration points between components
- Test error conditions and exception handling
- Focus on concrete scenarios and boundary conditions

**Property-Based Tests**
- Verify universal properties across all inputs
- Test with randomized data to catch edge cases
- Validate business rules hold for all valid inputs
- Ensure system behavior is consistent across scenarios

### Property-Based Testing Configuration

**Testing Library**: Laravel 12's built-in testing with PHPUnit 11+ and custom property test helpers
- Minimum 100 iterations per property test
- Each property test references its design document property
- Tag format: **Feature: dompetku-orm, Property {number}: {property_text}**

**Test Categories**
- Authentication and authorization properties
- Data isolation and ownership validation
- Business logic consistency (balance calculations)
- API response format and error handling
- Database relationship integrity
- Query performance and optimization

### Testing Implementation

**Database Testing**
- Use in-memory SQLite for fast test execution
- Database transactions for test isolation
- Factory classes for generating test data
- Seeders for consistent test scenarios

**API Testing**
- JSON response validation
- HTTP status code verification
- Authentication token testing
- Request/response cycle testing

**Performance Testing**
- Query count monitoring for N+1 detection
- Response time validation
- Memory usage monitoring
- Database index effectiveness

### Test Data Management

**Model Factories**
- `UserFactory`: Generate test users with various attributes
- `CategoryFactory`: Create categories with user associations
- `TransactionFactory`: Generate transactions with amounts, dates, and types

**Test Scenarios**
- Single user with multiple categories and transactions
- Multiple users with isolated data
- Edge cases: empty data, boundary values, invalid inputs
- Performance scenarios: large datasets, complex queries