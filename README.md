**The answers are on the `Assignment` branch.** `main` holds the project scaffolding only;
the pull request from `Assignment` into `Dev` is where the review happens.

# Library Management System — Database 01 (ERD)

## Source

`Library Management System.docx` in the course Drive, Database 01 > Session 01 [ERD] > Data > Case Study.

## Business rules captured

1. A copy can be borrowed only when its status is available.
2. A borrow transaction always names one copy and one member.
3. A late return produces a fine calculated from the number of delayed days, linked to that transaction.
4. Fines carry an amount, an issue date and a payment status.

The City Library network operates multiple branches across the city. This repository holds the
database design for the system described in the Database 01 sheet: the requirement text, the
entities and their attributes, and the entity-relationship diagram. There is no code in this
assignment; the deliverable is the design.

## Requirement (from the sheet)

Each library branch has a unique branch ID, name, address, phone number, and opening hours. Some
branches are larger and hold more books, while smaller ones focus on specific categories such as
children's books or research materials. Each branch is managed by one librarian, who oversees daily
operations. Each librarian has a unique identifier, full name, phone number, hire date and salary.

Every book in the system is uniquely identified by an ISBN number. For each book the system stores
its title, publication year, edition, and category. Since many books may exist in multiple copies,
each physical copy is tracked separately through a book copy: each copy has a unique copy ID,
condition, and current status (available, borrowed, damaged, or reserved). A book copy belongs to a
specific branch.

Books are written by one or more authors, each with an author ID, full name, nationality, and date
of birth. A book can have multiple authors, and each author can write many books.

Library members are individuals registered to borrow books. Each member has a membership ID, full
name, date of birth, email, phone number, and membership date. A member can borrow multiple books
at different times, and each borrowing is recorded separately.

Every borrowing is stored in a borrow transaction: each transaction has a transaction ID, borrow
date, due date, and return date. A borrow transaction involves one book copy and one member. When a
member returns a book late, the system calculates a fine based on the number of delayed days. Fines
have a fine ID, amount, issue date, and payment status, and are linked to the corresponding
transaction.

## Entities

| Entity | Key | Attributes |
| --- | --- | --- |
| Branch | BranchID | Name, Address, Phone, OpeningHours |
| Librarian | LibrarianID | FullName, Phone, HireDate, Salary, BranchID (FK, one librarian per branch) |
| Book | ISBN | Title, PublicationYear, Edition, Category |
| BookCopy | CopyID | ISBN (FK), BranchID (FK), Condition, Status (Available / Borrowed / Damaged / Reserved) |
| Author | AuthorID | FullName, Nationality, DateOfBirth |
| BookAuthor | ISBN + AuthorID | (resolves the many-to-many between books and authors) |
| Member | MembershipID | FullName, DateOfBirth, Email, Phone, MembershipDate |
| BorrowTransaction | TransactionID | CopyID (FK), MembershipID (FK), BorrowDate, DueDate, ReturnDate |
| Fine | FineID | TransactionID (FK), Amount, IssueDate, PaymentStatus |

## Relationships

- A **Branch** has one **Librarian** managing it (1:1), and holds many **BookCopies** (1:N).
- A **Book** has many physical **BookCopies**; each copy belongs to exactly one branch (1:N).
- A **Book** can have many **Authors** and an author many books (M:N), resolved by **BookAuthor**.
- A **Member** makes many **BorrowTransactions**; each transaction covers exactly one **BookCopy**
  and one member (1:N from both sides).
- A **BorrowTransaction** can produce a **Fine**; each fine belongs to one transaction (1:1 in
  practice, modelled as 1:N so a transaction can carry more than one fine line if the rules change).

## ERD

```mermaid
erDiagram
    LIBRARIAN ||--|| BRANCH : "manages"
    BRANCH ||--o{ BOOK_COPY : "shelves"
    BOOK ||--o{ BOOK_COPY : "has copies"
    BOOK ||--o{ BOOK_AUTHOR : "written by"
    AUTHOR ||--o{ BOOK_AUTHOR : "writes"
    MEMBER ||--o{ BORROW_TRANSACTION : "borrows"
    BOOK_COPY ||--o{ BORROW_TRANSACTION : "is lent in"
    BORROW_TRANSACTION ||--o{ FINE : "incurs"

    LIBRARIAN {
        int LibrarianID PK
        string FullName
        string Phone
        date HireDate
        decimal Salary
        int BranchID FK
    }
    BRANCH {
        int BranchID PK
        string Name
        string Address
        string Phone
        string OpeningHours
    }
    BOOK {
        string ISBN PK
        string Title
        int PublicationYear
        string Edition
        string Category
    }
    BOOK_COPY {
        int CopyID PK
        string ISBN FK
        int BranchID FK
        string Condition
        string Status
    }
    AUTHOR {
        int AuthorID PK
        string FullName
        string Nationality
        date DateOfBirth
    }
    BOOK_AUTHOR {
        string ISBN PK, FK
        int AuthorID PK, FK
    }
    MEMBER {
        int MembershipID PK
        string FullName
        date DateOfBirth
        string Email
        string Phone
        date MembershipDate
    }
    BORROW_TRANSACTION {
        int TransactionID PK
        int CopyID FK
        int MembershipID FK
        date BorrowDate
        date DueDate
        date ReturnDate
    }
    FINE {
        int FineID PK
        int TransactionID FK
        decimal Amount
        date IssueDate
        string PaymentStatus
    }
```

## Design notes

- **Book and BookCopy are separate entities.** The ISBN identifies the title; the copy ID identifies
  the physical object a member actually borrows, and only the copy carries condition, status and a
  branch.
- **Borrowing points at a copy, never at a book.** Two members can hold two copies of the same title
  at once, which only works if the transaction references BookCopy.
- **BookAuthor resolves the many-to-many** between books and authors, as the sheet describes.
- **Fines hang off the transaction.** The delayed days are derived from DueDate and ReturnDate, so
  the fine row stores the money and the status rather than recomputing the reason.
