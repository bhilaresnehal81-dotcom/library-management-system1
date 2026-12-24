# library-management-system1

## 1.project overview
The library management system is a software application used to manage library activities such as book management, user registration, book searching ,issuing,and returning book 
## 2.Stakeholders
| Sr. No. |  Stakeholder |  Responsibility |
|---|---|---|
| 1 | Admin | Manages users and system settings. |
| 2 | Librarian | Adds, updates, issues and returns books. |
| 3 | Student | Searches, borrows and returns books. |
| 4 | Faculty | Searches and borrows books. |
| 5 | Library Manager | Monitors library activities and reports.|
| 6 | System | Calculates fines and manages notifications. |

## 3. User Stories and Acceptance Criteria 

###  US01 - User Registration 

**As a ** Student ,
**I want ** to register in the library system,
**So that** I can access library services.

** Acceptance Criteria :**

Given the student is on the registration  page.
When the student enters valid details and clicks register.
Then the system should create a new account.
And display a registration success message.

### US02 - User Login 

**As a ** Registered User,
**I want ** to log in using my email and password,
**So that** I can access my library account. 

** Acceptance Criteria :**

Given the student has registered account.
When the user enters valid email and password.
And clicks the Login button.
Then the system should open the user dashboard.

### US03 - Add and Manage Books 
**As a ** Librarian,
**I want ** to add, update, and delete books details ,
**So that** I can maintain  accuarte library records.

** Acceptance Criteria :**

Given the libararian is logged into the system
When the librarian enters valid book details 
And clicks Add Book
Then the system should save the book details 
And display a success message . 

### US04 - Search Books
**As a ** Student,
**I want ** to search books by title, author or category, 
**So that** I can easily find required books .

** Acceptance Criteria :**

Given the student is on the book search page 
When the student enters a valid book title
Then the system should display matching books 
And show their availability status 

Scenerio: Search unavailable book 

Given a book is not available in the library
When the student searches for that book
Then the system should display its unavailable status

Scenerio: Book not found 

Given the entered keyword does not match any book
When the student performs a search 
Then the system should display No Books Found 

## Defination of Ready (DoR)

1. User story is clearly defined.
2. Acceptance criteria are prepared.
3. Requirements are understood.
4. Priority is assigned.
5. Dependancies are identified.

## Defination of Done (DoD)

1. All acceptance criteria are satisfied .
2. Functionality is implemented.
3. Code is reviewed.
4. Testing is completed.
5. Code is merged into the main branch.
