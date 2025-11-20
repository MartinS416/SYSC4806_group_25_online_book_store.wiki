# Table of Contents
- [Overview](#overview)
- [Database (DB) Schema](#database-db-schema)
- [Entity-Relationship Diagram (ERD)](#entity-relationship-diagram-erd)
- [Table Definitions](#table-definitions)
- [Relationships and Integrity Constraints](relationship-and-integrity-constraints)
- [Data Flow and Access Patterns](#data-flow-and-access-patterns)
- [Migration and Versioning Considerations](#migration-and-versioning-considerations)
- [Security and Compliance](#security-and-compliance)
- [Appendices](#appendices)

---

# Overview
This page documents the **normalized database schema** for the Online Bookstore project in **Third Normal Form (3NF)**.  
It addresses redundancy and scalability by introducing lookup tables and many-to-many relationships for authors and categories.

---

# Database (DB) Schema
- **Type**: Relational (MySQL)
- **Purpose**: Ensure transactional integrity and **3NF** for data consistency.
- **Main Entities**:
  - `Customer`: User _credentials_ and _profile_.
  - `Address`: Shipping addresses _linked to customers_.
  - `Cart` &amp; `CartItem`: Shopping cart and items.
  - `Book`: Catalog of books.
  - `Author` &amp; `Category`: Normalized entities for scalability.
  - `Orders` &amp; `OrderLine`: Orders and line items.
  - `Payment`: Payment details.
  - Lookup tables for `OrderStatus`, `PaymentMethod`, and `PaymentStatus`.

---

# Entity-Relationship Diagram (ERD)
```mermaid
erDiagram

    CUSTOMER {
        int id PK
        string name
        string email
        string password
    }

    ADDRESS {
        int id PK
        int customer_id FK
        string street
        string city
        string postal_code
    }

    CART {
        int id PK
        int customer_id FK
    }

    CARTITEM {
        int id PK
        int cart_id FK
        int book_id FK
        int quantity
    }

    BOOK {
        int id PK
        string title
        decimal list_price
        int stock
    }

    AUTHOR {
        int id PK
        string name
    }

    CATEGORY {
        int id PK
        string name
    }

    BOOKAUTHOR {
        int book_id FK
        int author_id FK
    }

    BOOKCATEGORY {
        int book_id FK
        int category_id FK
    }

    ORDERS {
        int id PK
        int customer_id FK
        int address_id FK
        int status_id FK
        decimal total_amount
        datetime created_at
    }

    ORDERLINE {
        int id PK
        int order_id FK
        int book_id FK
        int quantity
        decimal unit_price
        decimal line_total
    }

    PAYMENT {
        int id PK
        int order_id FK
        decimal amount
        int method_id FK
        int status_id FK
    }

    ORDERSTATUS {
        int id PK
        string name
    }

    PAYMENTMETHOD {
        int id PK
        string name
    }

    PAYMENTSTATUS {
        int id PK
        string name
    }


    CUSTOMER ||--o{ ADDRESS : "has"
    CUSTOMER ||--o{ CART : "owns"
    CART ||--o{ CARTITEM : "contains"
    CARTITEM }o--|| BOOK : "refers"

    BOOK ||--o{ BOOKAUTHOR : "linked"
    AUTHOR ||--o{ BOOKAUTHOR : "linked"

    BOOK ||--o{ BOOKCATEGORY : "linked"
    CATEGORY ||--o{ BOOKCATEGORY : "linked"

    CUSTOMER ||--o{ ORDERS : "places"
    ORDERS ||--o{ ORDERLINE : "contains"
    ORDERLINE }o--|| BOOK : "refers"

    ORDERS }o--|| ORDERSTATUS : "status"
    PAYMENT }o--|| PAYMENTMETHOD : "method"
    PAYMENT }o--|| PAYMENTSTATUS : "status"

    ORDERS ||--|| PAYMENT : "paid by"
```
### Key relationships
- `Customer` → `Address`, `Cart`, `Orders`
- `Cart` → `CartItem` → `Book`
- `Book` ↔ `Author` (**Many-to-Many** via `BookAuthor`)
- `Book` ↔ `Category` (**Many-to-Many** via `BookCategory`)
- `Orders` → `OrderLine` → `Book`
- `Orders` → `Payment`
- Lookup tables for statuses and methods.

---

# Table Definitions
| Table Name       | Column Name    | Data Type    | Constraint | Description            |
|-------------------|---------------|-------------|-----------|------------------------|
| `Customer`        | `id`          | `BIGINT`    | PK        | Unique ID             |
| `Book`            | `id`          | `BIGINT`    | PK        | Unique ID             |
| `Author`          | `id`          | `BIGINT`    | PK        | Unique ID             |
| `Category`        | `id`          | `BIGINT`    | PK        | Unique ID             |
| `OrderStatus`     | `id`          | `INT`       | PK        | Lookup for statuses   |
| `PaymentMethod`   | `id`          | `INT`       | PK        | Lookup for methods    |

*(Full table definitions are included in [Appendices](#appendices))*

---

# Relationships and Integrity Constraints
## Foreign Keys
- `Address.customer_id` → `Customer.id`
- `Cart.customer_id` → `Customer.id`
- `CartItem.cart_id` → `Cart.id`
- `CartItem.book_id` → `Book.id`
- `BookAuthor.book_id` → `Book.id`
- `BookAuthor.author_id` → `Author.id`
- `BookCategory.book_id` → `Book.id`
- `BookCategory.category_id` → `Category.id`
- `Orders.status_id` → `OrderStatus.id`
- `Payment.method_id` → `PaymentMethod.id`
- `Payment.status_id` → `PaymentStatus.id`
## Integrity
- Cascading deletes for `Cart` → `CartItem`.
- Orders retain historical snapshots of customer info.

---

# Data Flow and Access Patterns
## CRUD (`create`, `read`, `update`, `delete`)
- **Customers** `register`/`login`.
- **Books** queried with `authors` and `categories`.
- `Cart` operations (`add`/`remove` items).
- **Orders** created from _carts_.
- **Payments** processed per `order`.
## Indexing
- Foreign keys indexed for joins.
- Unique indexes on `email` and `username`.

---

# Migration and Versioning Considerations
- Schema version: `v2.1` (Normalized).
## Future migrations
- Add **roles** or **merchant-user** separation.
- Introduce `recommendation` tables.

---

# Security and Compliance
- Passwords hashed with BCrypt.
- Access controlled via _Spring Security_.
- Sensitive data (`email, payment`) protected by HTTPS and DB constraints.

---

# Appendices
<details>
<summary>DDL Scripts</summary>

```sql
CREATE TABLE Author (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL UNIQUE
);

CREATE TABLE Category (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE Book (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(255) NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    stock INT NOT NULL,
    shop_id BIGINT,
    FOREIGN KEY (shop_id) REFERENCES Shop(id)
);

CREATE TABLE BookAuthor (
    book_id BIGINT NOT NULL,
    author_id BIGINT NOT NULL,
    PRIMARY KEY (book_id, author_id),
    FOREIGN KEY (book_id) REFERENCES Book(id),
    FOREIGN KEY (author_id) REFERENCES Author(id)
);

CREATE TABLE BookCategory (
    book_id BIGINT NOT NULL,
    category_id BIGINT NOT NULL,
    PRIMARY KEY (book_id, category_id),
    FOREIGN KEY (book_id) REFERENCES Book(id),
    FOREIGN KEY (category_id) REFERENCES Category(id)
);

CREATE TABLE OrderStatus (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE PaymentMethod (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE PaymentStatus (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE Orders (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    customer_id BIGINT NOT NULL,
    address_id BIGINT NOT NULL,
    status_id INT NOT NULL,
    total_amount DECIMAL(12,2) DEFAULT 0.00,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (customer_id) REFERENCES Customer(id),
    FOREIGN KEY (address_id) REFERENCES Address(id),
    FOREIGN KEY (status_id) REFERENCES OrderStatus(id)
);

CREATE TABLE Payment (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_id BIGINT NOT NULL UNIQUE,
    amount DECIMAL(12,2) DEFAULT 0.00,
    method_id INT NOT NULL,
    status_id INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (order_id) REFERENCES Orders(id),
    FOREIGN KEY (method_id) REFERENCES PaymentMethod(id),
    FOREIGN KEY (status_id) REFERENCES PaymentStatus(id)
);