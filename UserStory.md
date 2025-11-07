# BudgetWise API - User Stories & Project Documentation

## 📋 Project Overview

**BudgetWise** is a smart expense tracking and budgeting RESTful Web API built with ASP.NET Core 9.0. It helps users manage their income, expenses, and budgets efficiently through individual and group-based tracking systems. The application follows Clean Architecture principles with CQRS pattern using MediatR.

---

## 🏗️ Architecture & Design Patterns

### **Architecture Layers**

1. **WebApiBudget (Presentation Layer)**
   - ASP.NET Core 9.0 Web API
   - Controllers for handling HTTP requests
   - JWT Authentication & Authorization
   - CORS configuration for cross-origin requests
   - Background services for keep-alive functionality

2. **Budget.Application (Application Layer)**
   - MediatR implementation for CQRS pattern
   - Command and Query handlers
   - Business logic orchestration
   - Input validation using FluentValidation
   - DTOs and Models

3. **WebApiBudget.DomainOrCore (Domain Layer)**
   - Domain entities (Users, Groups, Expenses, Deposits, Categories)
   - Repository interfaces
   - Service interfaces
   - Domain models and enums
   - Business rules and domain logic

4. **WebApiBudget.Infrastructure (Infrastructure Layer)**
   - Entity Framework Core implementation
   - SQL Server database integration
   - Repository implementations
   - Email service (SMTP via Gmail)
   - OTP service (cache-based)
   - JWT token management
   - Token blacklist for logout

### **Design Patterns Used**
- **CQRS (Command Query Responsibility Segregation)**: Separation of read and write operations
- **Repository Pattern**: Data access abstraction
- **Dependency Injection**: IoC container for loose coupling
- **Mediator Pattern**: Decoupled request/response handling
- **Unit of Work**: Database transaction management

---

## 👥 User Stories

### **Epic 1: Authentication & Authorization**

#### **User Story 1.1: User Registration**
**As a** new user  
**I want to** create an account  
**So that** I can start tracking my expenses and income  

**Acceptance Criteria:**
- User can register with Name, Username, Email, Password, and Phone
- Email must be unique and valid format
- Password must be at least 6 characters
- Default role is "User"
- Account is created with IsActive = true
- Registration timestamp is recorded

**Technical Implementation:**
- Endpoint: `POST /api/User/AddUser`
- Command: `AddUserCommand`
- No authentication required (AllowAnonymous)

---

#### **User Story 1.2: Email Verification**
**As a** registered user  
**I want to** verify my email address  
**So that** I can ensure my account security and receive notifications  

**Acceptance Criteria:**
- User receives a 6-digit OTP code via email
- OTP expires after 15 minutes
- User can verify email by entering correct OTP
- Failed verification attempts are tracked
- Success message confirms verification

**Technical Implementation:**
- Endpoints:
  - `POST /api/Auth/send-email-verification`
  - `POST /api/Auth/verify-email`
- Commands: `SendEmailVerificationCommand`, `VerifyEmailCommand`
- Cache-based OTP storage (no database persistence)

---

#### **User Story 1.3: User Login**
**As a** registered user  
**I want to** login to my account  
**So that** I can access my expense tracking data  

**Acceptance Criteria:**
- User can login with Username and Password
- System validates credentials
- Returns JWT token upon successful authentication
- Token includes user ID, name, username, role, and email claims
- Token is valid for 60 minutes (configurable)
- Invalid credentials return Unauthorized response

**Technical Implementation:**
- Endpoint: `POST /api/Auth/login`
- Command: `LoginCommand`
- Returns: `AuthResponse` with JWT token

---

#### **User Story 1.4: User Logout**
**As a** logged-in user  
**I want to** logout from my account  
**So that** I can secure my session and prevent unauthorized access  

**Acceptance Criteria:**
- User can logout while authenticated
- JWT token is blacklisted after logout
- Blacklisted tokens cannot be reused
- Logout confirmation is returned
- User ID is validated from token claims

**Technical Implementation:**
- Endpoint: `POST /api/Auth/logout`
- Command: `LogoutCommand`
- Requires: Authorization header with valid JWT
- Token blacklist stored in database

---

#### **User Story 1.5: Password Reset**
**As a** user who forgot password  
**I want to** reset my password via email  
**So that** I can regain access to my account  

**Acceptance Criteria:**
- User requests password reset by providing email
- System sends OTP code to registered email
- User enters OTP and new password
- OTP expires after 15 minutes
- Password is updated securely (hashed)
- Invalid/expired OTP returns error message

**Technical Implementation:**
- Endpoints:
  - `POST /api/Auth/send-password-reset`
  - `POST /api/Auth/reset-password`
- Commands: `SendPasswordResetCommand`, `ResetPasswordCommand`

---

#### **User Story 1.6: Change Password**
**As a** logged-in user  
**I want to** change my password  
**So that** I can maintain account security  

**Acceptance Criteria:**
- User must provide current password and new password
- Current password is validated before change
- New password must be different from current password
- New password must be at least 6 characters
- Success confirmation returned
- User remains logged in after password change

**Technical Implementation:**
- Endpoint: `POST /api/Auth/change-password`
- Command: `ChangePasswordCommand`
- Requires: Authentication (Authorize attribute)

---

### **Epic 2: User Profile Management**

#### **User Story 2.1: View My Profile**
**As a** logged-in user  
**I want to** view my profile information  
**So that** I can see my account details  

**Acceptance Criteria:**
- User can view their own profile without admin privileges
- Profile includes: Name, Username, Email, Phone, Role, Groups
- User ID extracted from JWT token
- Personal information is returned as DTO

**Technical Implementation:**
- Endpoint: `GET /api/User/me`
- Query: `GetUserByIdQuery`
- Policy: RequireAuthentication

---

#### **User Story 2.2: Update My Profile**
**As a** logged-in user  
**I want to** update my profile information  
**So that** I can keep my details current  

**Acceptance Criteria:**
- User can update Name, Email, Phone
- User ID is validated from JWT token
- Updated timestamp is recorded
- Returns updated user information
- Email validation is enforced

**Technical Implementation:**
- Endpoint: `POST /api/User/UpdateUser/{UserId}`
- Command: `UpdateUserCommand`
- Policy: RequireUserRole (User or Admin)

---

#### **User Story 2.3: Admin View All Users**
**As an** admin  
**I want to** view all registered users  
**So that** I can manage the user base  

**Acceptance Criteria:**
- Only admin users can access this endpoint
- Returns list of all users with complete information
- Includes user groups and relationships
- Returns DTOs (Data Transfer Objects)

**Technical Implementation:**
- Endpoint: `GET /api/User/GetAllUsers`
- Query: `GetAllUsersQuery`
- Policy: RequireAdminRole

---

#### **User Story 2.4: Admin Delete User**
**As an** admin  
**I want to** delete user accounts  
**So that** I can manage inactive or problematic users  

**Acceptance Criteria:**
- Only admin can delete users
- User is soft-deleted or removed from database
- Associated data handling is managed
- Returns success/failure status

**Technical Implementation:**
- Endpoint: `DELETE /api/User/DeleteUser/{id}`
- Command: `DeleteUserCommand`
- Policy: RequireAdminRole

---

### **Epic 3: Group Management**

#### **User Story 3.1: Create Group**
**As a** user  
**I want to** create a group  
**So that** I can share expenses with family, friends, or roommates  

**Acceptance Criteria:**
- User can create a group with Name, Description, and Password
- System generates unique GroupCode automatically
- Creator is added as first group member
- Group creation timestamp recorded
- Group is active by default

**Technical Implementation:**
- Endpoint: `POST /api/Group/AddGroup`
- Command: `AddGroupCommand`
- Requires: Authentication

---

#### **User Story 3.2: Join Group**
**As a** user  
**I want to** join an existing group using GroupCode and Password  
**So that** I can participate in shared expense tracking  

**Acceptance Criteria:**
- User provides GroupCode and Password
- System validates group exists and password is correct
- User is not already a member
- User is added to group members list
- Confirmation message with group details returned

**Technical Implementation:**
- Endpoint: `POST /api/Group/JoinGroup`
- Command: (Custom implementation needed)
- Validation: GroupCode and Password match

---

#### **User Story 3.3: View Group Members**
**As a** group member  
**I want to** view all members in my group  
**So that** I know who I'm sharing expenses with  

**Acceptance Criteria:**
- Returns list of all users in specified group
- Shows user details (Name, Email, etc.)
- Only authenticated users can access
- Group must exist

**Technical Implementation:**
- Endpoint: `GET /api/Group/GetGroupUsers/{groupId}`
- Query: `GetGroupByIdQuery`
- Returns: List of UserDTOs

---

#### **User Story 3.4: View Group User Count**
**As a** user  
**I want to** see how many members are in a group  
**So that** I can understand the group size  

**Acceptance Criteria:**
- Returns total number of users in group
- Includes GroupId and count in response
- Returns error if group doesn't exist

**Technical Implementation:**
- Endpoint: `GET /api/Group/GetGroupUserCount/{groupId}`
- Query: `GetGroupUserCountQuery`

---

#### **User Story 3.5: Switch to Group Context**
**As a** user in multiple groups  
**I want to** switch to a specific group  
**So that** my expenses/deposits are tracked under that group  

**Acceptance Criteria:**
- User can switch active group by GroupId
- New JWT token is issued with group claims
- Token includes "SwitchToGroup" = true and "GroupId"
- Subsequent operations are group-scoped
- User must be member of the group

**Technical Implementation:**
- Endpoint: `POST /api/Auth/switchTogroup/{groupId}`
- Command: `SwitchToGroupCommand`
- Returns: New AuthResponse with updated token

---

#### **User Story 3.6: Update Group Information**
**As a** group member  
**I want to** update group details  
**So that** I can keep group information current  

**Acceptance Criteria:**
- User can update GroupName, Description, Password
- GroupId must match
- Update timestamp recorded
- Returns updated group information

**Technical Implementation:**
- Endpoint: `POST /api/Group/UpdateGroup/{GroupId}`
- Command: `UpdateGroupCommand`

---

#### **User Story 3.7: Delete Group**
**As a** group admin or member  
**I want to** delete a group  
**So that** I can remove groups that are no longer needed  

**Acceptance Criteria:**
- Group can be deleted by ID
- Associated data handling (expenses, deposits)
- Success/failure message returned
- Returns 404 if group not found

**Technical Implementation:**
- Endpoint: `POST /api/Group/DeleteGroup/{id}`
- Command: `DeleteGroupCommand`

---

#### **User Story 3.8: Leave Group**
**As a** group member  
**I want to** leave a group  
**So that** I'm no longer associated with shared expenses  

**Acceptance Criteria:**
- User can remove themselves from a group
- User ID and Group ID must be provided
- User is removed from group members
- Returns updated user information

**Technical Implementation:**
- Endpoint: `POST /api/User/RemoveUserGroup/{userId}/{groupId}`
- Command: `RemoveUserGroupCommand`
- Policy: RequireUserRole

---

### **Epic 4: Expense Management**

#### **User Story 4.1: Add Personal Expense**
**As a** user  
**I want to** record a personal expense  
**So that** I can track my individual spending  

**Acceptance Criteria:**
- User can add expense with Amount, Title, Description, and Category
- Amount must be greater than 0
- Description max 500 characters, Title max 500 characters
- Expense is linked to user ID from JWT token
- IsGroupRelated = false for personal expenses
- Created timestamp recorded
- Default category is "Miscellaneous" (ID: 15)

**Technical Implementation:**
- Endpoint: `POST /api/ExpenseRecords/AddExpenseRecord`
- Command: `CreateExpenseRecordCommand`
- Auto-populated: AddedByUserId, CreatedAt

---

#### **User Story 4.2: Add Group Expense**
**As a** group member  
**I want to** record a group expense  
**So that** all group members can see shared spending  

**Acceptance Criteria:**
- When user has switched to group context (SwitchToGroup = true)
- Expense is automatically marked as group-related
- GroupId is extracted from JWT claims
- All group members can view this expense
- Expense appears in group expense reports

**Technical Implementation:**
- Endpoint: `POST /api/ExpenseRecords/AddExpenseRecord`
- Command: `CreateExpenseRecordCommand`
- Auto-populated: IsGroupRelated = true, GroupId from token

---

#### **User Story 4.3: View All My Expenses**
**As a** user  
**I want to** view my expense history  
**So that** I can review my spending patterns  

**Acceptance Criteria:**
- Returns all personal expenses if not in group context
- Returns group expenses if in group context
- Includes expense details: Amount, Title, Description, Category, Date
- Shows who added the expense (for groups)
- Excludes deleted expenses

**Technical Implementation:**
- Endpoint: `GET /api/ExpenseRecords/GetAllRelatedExpenseRecord`
- Query: `GetAllRelatedExpenseRecordsQuery`
- Parameters: UserId, GroupId (optional)

---

#### **User Story 4.4: View Specific Expense**
**As a** user  
**I want to** view details of a specific expense  
**So that** I can see complete information about a transaction  

**Acceptance Criteria:**
- Returns expense by ExpenseId
- Includes all fields and related data
- Returns 404 if expense not found

**Technical Implementation:**
- Endpoint: `GET /api/ExpenseRecords/GetExpenseRecord/{id}`
- Query: `GetExpenseRecordByIdQuery`

---

#### **User Story 4.5: Update Expense**
**As a** user  
**I want to** edit an expense record  
**So that** I can correct mistakes or update information  

**Acceptance Criteria:**
- User can update Amount, Title, Description, Category
- ExpenseId must match route parameter
- Amount must be greater than 0
- Description max 500 characters
- UpdatedAt timestamp is recorded
- Returns updated expense

**Technical Implementation:**
- Endpoint: `POST /api/ExpenseRecords/UpdateexpenseRecord/{id}`
- Command: `UpdateExpenseRecordCommand`

---

#### **User Story 4.6: Delete Expense**
**As a** user  
**I want to** delete an expense record  
**So that** I can remove incorrect or unwanted entries  

**Acceptance Criteria:**
- Expense is soft-deleted (IsDeleted = true)
- Deleted expenses don't appear in lists
- Returns success/failure status
- Expense can still be retrieved for audit purposes

**Technical Implementation:**
- Endpoint: `DELETE /api/ExpenseRecords/DeleteExpenseRecord/{id}`
- Command: `DeleteExpenseRecordCommand`

---

#### **User Story 4.7: High Usage Alert**
**As a** user  
**I want to** receive alerts when my spending is high  
**So that** I can manage my budget better  

**Acceptance Criteria:**
- System tracks monthly expense totals
- Alert triggered when expenses exceed threshold (default: $1000)
- Calculation includes only current month expenses
- Excludes deleted expenses
- Background job runs asynchronously

**Technical Implementation:**
- Service: `UsageTrackingService.CheckHighUsageAsync()`
- Triggered: After adding expense
- Default threshold: $1000 (configurable)

---

### **Epic 5: Deposit/Income Management**

#### **User Story 5.1: Add Personal Deposit**
**As a** user  
**I want to** record my income/deposit  
**So that** I can track my total available funds  

**Acceptance Criteria:**
- User can add deposit with Amount, Title, Description
- Amount must be greater than 0
- Description max 500 characters, Title max 500 characters
- Deposit is linked to user ID
- IsGroupRelated = false for personal deposits
- Created timestamp recorded

**Technical Implementation:**
- Endpoint: `POST /api/Deposit/AddDeposit`
- Command: `CreateDepositCommand`

---

#### **User Story 5.2: Add Group Deposit**
**As a** group member  
**I want to** record group income  
**So that** we can track shared funds  

**Acceptance Criteria:**
- When in group context, deposit is marked as group-related
- GroupId automatically populated from JWT
- All group members can view
- Shows who added the deposit

**Technical Implementation:**
- Endpoint: `POST /api/Deposit/AddDeposit`
- Command: `CreateDepositCommand`
- Auto-populated: IsGroupRelated = true, GroupId

---

#### **User Story 5.3: View All My Deposits**
**As a** user  
**I want to** view my deposit history  
**So that** I can review my income sources  

**Acceptance Criteria:**
- Returns personal deposits or group deposits based on context
- Includes: Amount, Title, Description, Date, Added By
- Excludes deleted deposits
- Sorted by creation date

**Technical Implementation:**
- Endpoint: `GET /api/Deposit/GetAllRelatedDeposit`
- Query: `GetAllRelatedDepositsQuery`

---

#### **User Story 5.4: Update Deposit**
**As a** user  
**I want to** edit a deposit record  
**So that** I can correct information  

**Acceptance Criteria:**
- User can update Amount, Title, Description
- DepositId must match
- Amount > 0 validation
- UpdatedAt timestamp recorded
- Returns updated deposit

**Technical Implementation:**
- Endpoint: `POST /api/Deposit/UpdateDeposit/{id}`
- Command: `UpdateDepositCommand`

---

#### **User Story 5.5: Delete Deposit**
**As a** user  
**I want to** delete a deposit record  
**So that** I can remove incorrect entries  

**Acceptance Criteria:**
- Deposit is soft-deleted (IsDeleted = true)
- Returns success status
- Deleted deposits excluded from queries

**Technical Implementation:**
- Endpoint: `DELETE /api/Deposit/DeleteDeposit/{id}`
- Command: `DeleteDepositCommand`

---

### **Epic 6: Expense Categories**

#### **User Story 6.1: View Expense Categories**
**As a** user  
**I want to** see available expense categories  
**So that** I can categorize my expenses properly  

**Acceptance Criteria:**
- Returns list of all active categories
- Includes category ID and name
- Available to all authenticated users

**Technical Implementation:**
- Endpoint: `GET /api/ExpenseCategory`
- Query: `GetAllExpenseCategoriesQuery`

---

#### **User Story 6.2: View Category Details**
**As a** user  
**I want to** view details of a specific category  
**So that** I can understand category purpose  

**Acceptance Criteria:**
- Returns category by ID
- Shows complete category information
- Returns 404 if not found

**Technical Implementation:**
- Endpoint: `GET /api/ExpenseCategory/{id}`
- Query: `GetExpenseCategoryByIdQuery`

---

#### **User Story 6.3: Admin Create Category**
**As an** admin  
**I want to** create new expense categories  
**So that** users have more categorization options  

**Acceptance Criteria:**
- Only admins can create categories
- Category name is required
- Returns created category with ID

**Technical Implementation:**
- Endpoint: `POST /api/ExpenseCategory`
- Command: `CreateExpenseCategoryCommand`
- Policy: RequireAdminRole

---

#### **User Story 6.4: Admin Update Category**
**As an** admin  
**I want to** update category information  
**So that** I can maintain accurate category data  

**Acceptance Criteria:**
- Only admins can update
- Returns updated category
- CategoryId must exist

**Technical Implementation:**
- Endpoint: `PUT /api/ExpenseCategory`
- Command: `UpdateExpenseCategoryCommand`
- Policy: RequireAdminRole

---

#### **User Story 6.5: Admin Delete Category**
**As an** admin  
**I want to** delete categories  
**So that** I can remove unused categories  

**Acceptance Criteria:**
- Only admins can delete
- Returns 204 No Content on success
- Returns 404 if not found
- Handle existing expenses with this category

**Technical Implementation:**
- Endpoint: `DELETE /api/ExpenseCategory/{id}`
- Command: `DeleteExpenseCategoryCommand`
- Policy: RequireAdminRole

---

### **Epic 7: System & Administration**

#### **User Story 7.1: API Keep-Alive**
**As a** system administrator  
**I want to** keep the API active  
**So that** it doesn't go idle on free hosting platforms  

**Acceptance Criteria:**
- Background service pings API every 10 minutes (configurable)
- Uses `/api/ping` endpoint
- Logs successful and failed pings
- Continues running even if individual pings fail
- Configurable base URL and interval

**Technical Implementation:**
- Service: `KeepAliveService` (IHostedService)
- Configuration: `KeepAlive:BaseUrl`, `KeepAlive:IntervalMinutes`
- Endpoint: `GET /api/ping`

---

#### **User Story 7.2: Email Testing**
**As a** developer or admin  
**I want to** test email configuration  
**So that** I can verify email service is working  

**Acceptance Criteria:**
- Endpoint accepts email address
- Sends test email via configured SMTP
- Returns success/failure status
- Includes error details in logs
- No authentication required (AllowAnonymous)

**Technical Implementation:**
- Endpoint: `POST /api/Auth/test-email`
- Service: `EmailService.SendEmailAsync()`
- SMTP: Gmail (smtp.gmail.com:587)

---

#### **User Story 7.3: Role-Based Access Control**
**As a** system  
**I want to** enforce role-based permissions  
**So that** only authorized users can perform certain actions  

**Acceptance Criteria:**
- Two roles: User (0) and Admin (1)
- Admin can: Manage users, Manage categories
- User can: Manage own data, Join groups, Add expenses/deposits
- JWT token includes role claim
- Authorization policies enforced at endpoint level

**Technical Implementation:**
- Policies: `RequireAdminRole`, `RequireUserRole`
- Role claim in JWT
- Attribute: `[Authorize(Policy = "RequireAdminRole")]`

---

## 🔧 Technical Specifications

### **Database Entities**

#### **UsersEntity**
```
- UserId (Guid, Primary Key)
- Name (string)
- UserName (string)
- Email (string, EmailAddress)
- Password (string, hashed)
- Phone (string)
- Role (int, 0=User, 1=Admin)
- CreatedAt (DateTime)
- UpdatedAt (DateTime)
- IsActive (bool)
- Groups (List<GroupEntity>)
```

#### **GroupEntity**
```
- Id (Guid, Primary Key)
- GroupName (string)
- Description (string)
- GroupCode (string, unique)
- Password (string)
- CreatedAt (DateTime)
- UpdatedAt (DateTime)
- IsActive (bool)
- Users (List<UsersEntity>)
```

#### **ExpenseRecordsEntity**
```
- ExpenseId (int, Primary Key)
- Amount (decimal)
- Description (string, max 500)
- Tittle (string, max 500)
- AddedByUserId (Guid, Foreign Key)
- IsGroupRelated (bool)
- GroupId (Guid?, Foreign Key)
- ExpenseCategoryID (int, Foreign Key, default 15)
- CreatedAt (DateTime)
- UpdatedAt (DateTime?)
- IsDeleted (bool)
```

#### **DepositEntity**
```
- DepositId (int, Primary Key)
- Amount (decimal)
- Description (string, max 500)
- Tittle (string, max 500)
- AddedByUserId (Guid, Foreign Key)
- IsGroupRelated (bool)
- GroupId (Guid?, Foreign Key)
- CreatedAt (DateTime)
- UpdatedAt (DateTime?)
- IsDeleted (bool)
```

#### **ExpenseCategoryEntity**
```
- ExpenseCategoryID (int, Primary Key)
- CategoryName (string)
- ... (other properties)
```

#### **OtpEntity**
```
- Id (Guid, Primary Key)
- Email (string)
- OtpCode (string)
- Purpose (EmailVerification/PasswordReset)
- CreatedAt (DateTime)
- ExpiresAt (DateTime)
- IsUsed (bool)
```

#### **BlacklistedTokenEntity**
```
- Id (Guid, Primary Key)
- Token (string)
- UserId (Guid)
- BlacklistedAt (DateTime)
- ExpiresAt (DateTime)
```

---

### **Authentication & Security**

#### **JWT Configuration**
```json
{
  "JwtSettings": {
    "SecretKey": "your_super_secret_key_with_at_least_32_characters",
    "Issuer": "WebApiBudget",
    "Audience": "WebApiBudgetClient",
    "DurationInMinutes": 60
  }
}
```

#### **JWT Claims**
- NameIdentifier: UserId (Guid)
- Name: User's full name
- Email: User's email
- Role: "User" or "Admin"
- SwitchToGroup: "true" or "false" (when in group context)
- GroupId: Active group ID (when switched)

#### **Authorization Policies**
- **RequireAdminRole**: For admin-only operations
- **RequireUserRole**: For authenticated users (User or Admin)
- **AllowAnonymous**: For public endpoints (login, register)

---

### **Email Configuration**

```json
{
  "EmailSettings": {
    "SmtpServer": "smtp.gmail.com",
    "SmtpPort": 587,
    "SmtpUsername": "budgetwise10@gmail.com",
    "SmtpPassword": "app-specific-password",
    "FromEmail": "budgetwise10@gmail.com",
    "FromName": "Budget App",
    "EnableSsl": true,
    "OtpExpirationMinutes": 15
  }
}
```

**Email Features:**
- Email verification with OTP
- Password reset via email
- Test email functionality
- Template-based HTML emails

---

### **Database Configuration**

**Connection String:**
```
Data Source=SQL1004.site4now.net;
Initial Catalog=db_abb671_budgetwisedb;
User Id=db_abb671_budgetwisedb_admin;
Password=Pass@word1
```

**Database Provider:** SQL Server (Entity Framework Core)

**Features:**
- Enable retry on failure
- Multiple active result sets
- Connection pooling

---

### **API Endpoints Summary**

#### **Authentication**
- `POST /api/Auth/login` - User login
- `POST /api/Auth/logout` - User logout
- `POST /api/Auth/switchTogroup/{groupId}` - Switch to group
- `POST /api/Auth/send-email-verification` - Send verification email
- `POST /api/Auth/verify-email` - Verify email with OTP
- `POST /api/Auth/send-password-reset` - Send password reset email
- `POST /api/Auth/reset-password` - Reset password with OTP
- `POST /api/Auth/change-password` - Change password
- `POST /api/Auth/test-email` - Test email configuration

#### **Users**
- `POST /api/User/AddUser` - Register new user
- `GET /api/User/GetAllUsers` - Get all users (Admin)
- `GET /api/User/GetUser/{id}` - Get user by ID (Admin)
- `GET /api/User/me` - Get current user profile
- `POST /api/User/UpdateUser/{UserId}` - Update user
- `DELETE /api/User/DeleteUser/{id}` - Delete user (Admin)
- `POST /api/User/UpdateUserGroups` - Join group
- `POST /api/User/RemoveUserGroup/{userId}/{groupId}` - Leave group

#### **Groups**
- `POST /api/Group/AddGroup` - Create group
- `GET /api/Group/GetAllGroups` - Get all groups
- `GET /api/Group/GetGroup/{id}` - Get group by ID
- `GET /api/Group/GetGroupUsers/{groupId}` - Get group members
- `GET /api/Group/GetGroupUserCount/{groupId}` - Get member count
- `POST /api/Group/UpdateGroup/{GroupId}` - Update group
- `POST /api/Group/DeleteGroup/{id}` - Delete group
- `POST /api/Group/JoinGroup` - Join group with code

#### **Expense Records**
- `POST /api/ExpenseRecords/AddExpenseRecord` - Add expense
- `GET /api/ExpenseRecords/GetAllExpenseRecord` - Get all expenses
- `GET /api/ExpenseRecords/GetAllRelatedExpenseRecord` - Get user/group expenses
- `GET /api/ExpenseRecords/GetExpenseRecord/{id}` - Get expense by ID
- `POST /api/ExpenseRecords/UpdateexpenseRecord/{id}` - Update expense
- `DELETE /api/ExpenseRecords/DeleteExpenseRecord/{id}` - Delete expense

#### **Deposits**
- `POST /api/Deposit/AddDeposit` - Add deposit
- `GET /api/Deposit/GetAllDeposit` - Get all deposits
- `GET /api/Deposit/GetAllRelatedDeposit` - Get user/group deposits
- `GET /api/Deposit/GetDeposit/{id}` - Get deposit by ID
- `POST /api/Deposit/UpdateDeposit/{id}` - Update deposit
- `DELETE /api/Deposit/DeleteDeposit/{id}` - Delete deposit

#### **Expense Categories**
- `GET /api/ExpenseCategory` - Get all categories
- `GET /api/ExpenseCategory/{id}` - Get category by ID
- `POST /api/ExpenseCategory` - Create category (Admin)
- `PUT /api/ExpenseCategory` - Update category (Admin)
- `DELETE /api/ExpenseCategory/{id}` - Delete category (Admin)

#### **System**
- `GET /api/ping` - Health check / keep-alive

---

## 🎯 Key Features

### **1. Individual Expense Tracking**
- Personal expense and income management
- Categorized expenses
- Soft delete for audit trail
- Expense history and reporting

### **2. Group Expense Sharing**
- Create and manage groups
- Share expenses among group members
- Group-specific deposits and expenses
- Password-protected groups
- Unique group codes for easy joining

### **3. Multi-Context Operation**
- Switch between personal and group contexts
- Context preserved in JWT token
- Automatic scoping of operations

### **4. Security Features**
- JWT-based authentication
- Password hashing
- Token blacklisting for logout
- Email verification
- OTP-based password reset
- Role-based access control

### **5. Email Notifications**
- Email verification
- Password reset emails
- HTML template emails
- SMTP integration with Gmail

### **6. Usage Tracking**
- Monthly expense monitoring
- High usage alerts (configurable threshold)
- Group spending analytics
- Background processing

### **7. System Reliability**
- Keep-alive service for hosting
- Connection retry on failure
- Background services
- Comprehensive logging

---

## 🔄 CQRS Implementation

### **Commands (Write Operations)**
- `AddUserCommand`
- `UpdateUserCommand`
- `DeleteUserCommand`
- `LoginCommand`
- `LogoutCommand`
- `SwitchToGroupCommand`
- `SendEmailVerificationCommand`
- `VerifyEmailCommand`
- `SendPasswordResetCommand`
- `ResetPasswordCommand`
- `ChangePasswordCommand`
- `CreateExpenseRecordCommand`
- `UpdateExpenseRecordCommand`
- `DeleteExpenseRecordCommand`
- `CreateDepositCommand`
- `UpdateDepositCommand`
- `DeleteDepositCommand`
- `AddGroupCommand`
- `UpdateGroupCommand`
- `DeleteGroupCommand`

### **Queries (Read Operations)**
- `GetAllUsersQuery`
- `GetUserByIdQuery`
- `GetAllExpenseRecordsQuery`
- `GetAllRelatedExpenseRecordsQuery`
- `GetExpenseRecordByIdQuery`
- `GetAllDepositsQuery`
- `GetAllRelatedDepositsQuery`
- `GetDepositByIdQuery`
- `GetAllGroupsQuery`
- `GetGroupByIdQuery`
- `GetGroupUserCountQuery`
- `GetAllExpenseCategoriesQuery`
- `GetExpenseCategoryByIdQuery`

---

## 📊 Data Flow Example

### **Adding a Group Expense:**

1. **User Request:**
   - User has switched to group context (`POST /api/Auth/switchTogroup/{groupId}`)
   - Receives new JWT with `SwitchToGroup=true` and `GroupId` claims

2. **Add Expense:**
   - `POST /api/ExpenseRecords/AddExpenseRecord`
   - Request body: `{ "Amount": 50.00, "Tittle": "Groceries", "Description": "Weekly groceries" }`

3. **Controller Processing:**
   - Validates amount > 0
   - Validates description length
   - Extracts UserId from JWT `NameIdentifier` claim
   - Checks `SwitchToGroup` claim
   - Extracts `GroupId` from JWT
   - Sets `IsGroupRelated = true`

4. **Command Handling:**
   - `CreateExpenseRecordCommand` sent via MediatR
   - Handler executes business logic
   - Repository saves to database

5. **Post-Processing:**
   - Usage tracking triggered asynchronously
   - Checks if monthly expenses exceed threshold
   - (Future: Send notifications to group members)

6. **Response:**
   - Returns created expense record
   - Status 200 OK

---

## 🛠️ Technologies & Packages

### **Frameworks & Libraries**
- **ASP.NET Core 9.0** - Web API framework
- **Entity Framework Core 9.0.6** - ORM
- **MediatR 12.5.0** - Mediator pattern implementation
- **SQL Server** - Database

### **Authentication & Security**
- **Microsoft.AspNetCore.Authentication.JwtBearer 9.0.6**
- **System.IdentityModel.Tokens.Jwt 8.12.0**
- **Microsoft.IdentityModel.Tokens**

### **Email**
- **System.Net.Mail** - SMTP client
- **MailKit** (recommended for production)

### **Caching**
- **Microsoft.Extensions.Caching.Memory** - In-memory cache for OTP

### **Development Tools**
- **Microsoft.EntityFrameworkCore.Design 9.0.6** - EF Core migrations
- **Microsoft.AspNetCore.OpenApi 9.0.2** - API documentation

---

## 🚀 Deployment

### **Hosting Configuration**
- **Platform:** site4now.net (mentioned in connection string)
- **Keep-Alive URL:** `https://budgetwiseapi-001-site1.rtempurl.com`
- **Keep-Alive Interval:** 10 minutes

### **Environment Configuration**
- **Development:** LocalDB (commented out)
- **Production:** SQL Server on site4now.net
- **CORS:** Enabled for all origins (development configuration)

---

## 📝 Future Enhancements

Based on code analysis, here are potential improvements:

1. **Notification System:**
   - Push notifications for group activities
   - Email notifications for high usage
   - Group expense notifications (code stubs present)

2. **Reporting & Analytics:**
   - Monthly expense reports
   - Category-wise spending analysis
   - Group expense breakdown
   - Budget vs actual comparison

3. **Advanced Group Features:**
   - Group admin roles
   - Expense approval workflow
   - Split expenses among members
   - Settlement tracking

4. **Budget Management:**
   - Set monthly budgets
   - Category-wise budgets
   - Budget alerts and warnings

5. **Data Export:**
   - Export to CSV/Excel
   - PDF reports
   - Transaction history download

6. **Audit & Logging:**
   - Complete audit trail
   - User activity logs
   - Change history

---

## 📖 Developer Notes

### **Code Organization**
- Clean Architecture with clear separation of concerns
- CQRS pattern for scalability
- Repository pattern for data access
- Dependency Injection throughout

### **Best Practices Implemented**
- DTOs for API responses
- Async/await for all I/O operations
- Validation at controller level
- Soft deletes for data integrity
- UTC timestamps
- Token-based authentication

### **Validation Rules**
- Amount > 0 for expenses and deposits
- Description max 500 characters
- Email format validation
- Password minimum 6 characters
- Unique email addresses
- Unique group codes

---

## 📞 Contact & Support

**Email Service:** budgetwise10@gmail.com  
**Project Type:** Budget Management Web API  
**Architecture:** Clean Architecture with CQRS  
**Version:** .NET 9.0

---

**Last Updated:** November 7, 2025  
**Generated By:** Project Analysis & Documentation

---

*This document provides a comprehensive overview of the BudgetWise API project, including all user stories, technical specifications, and implementation details. It serves as a reference for developers, stakeholders, and future maintenance.*
