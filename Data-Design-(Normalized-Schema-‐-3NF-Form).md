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
- **Normalization**: **Third Normal Form (3NF)** for minimal redundancy and strong referential integrity.
- **Purpose**: Ensure transactional integrity and **3NF** for data consistency.
- **Core Entities**:
  - `Customer`: User _credentials_ and _profile_.
  - `Address`: Shipping addresses _linked to customers_.
  - `Cart` &amp; `CartItem`: Shopping cart and items.
  - `Book`: Catalog of books.
  - `Author` &amp; `Category`: Normalized for scalability.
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

## Key Relationships
- `Customer` → `Address`: **One-to-many** (a customer can have multiple addresses).
- `Customer` → `Cart`: **One-to-one** (each customer has one active cart).
- `Cart` → `CartItem` → `Book`: Cart contains **multiple items**; each **linked to a book**.
- `Book` ↔ `Author`: **Many-to-many** via `BookAuthor`.
- `Book` ↔ `Category`: **Many-to-many** via `BookCategory`.
- `Customer` → `Orders` → `OrderLine` → `Book`: `Customer` places **orders**, which contain **line items** referencing **books**.
- `Orders` → `Payment`: **One-to-one** (each `order` has **one `payment` record**).
- `Orders` → `OrderStatus`: Tracks **order lifecycle**.
- `Payment` → `PaymentMethod` & `PaymentStatus`: Tracks `payment` **details** and `state`.


---

# Table Definitions
| Table Name       | Column Name       | Data Type       | Constraint       | Description |
|-------------------|-------------------|-----------------|-----------------|-------------|
| `Customer`        | `id`             | `BIGINT`        | `PK`            | Unique ID |
|                   | `name`           | `VARCHAR(255)`  | `NOT NULL`      | Customer name |
|                   | `email`          | `VARCHAR(255)`  | `UNIQUE`        | Login email |
|                   | `password`       | `VARCHAR(255)`  | `NOT NULL`      | Hashed password |
| `Address`         | `id`             | `BIGINT`        | `PK`            | Unique ID |
|                   | `customer_id`    | `BIGINT`        | `FK → Customer.id` | Linked customer |
|                   | `street`, `city`, `postal_code` | `VARCHAR` | `NOT NULL` | Address details |
| `Cart`            | `id`             | `BIGINT`        | `PK`            | Unique ID |
|                   | `customer_id`    | `BIGINT`        | `FK → Customer.id` | Owner |
| `CartItem`        | `id`             | `BIGINT`        | `PK`            | Unique ID |
|                   | `cart_id`        | `BIGINT`        | `FK → Cart.id`  | Linked cart |
|                   | `book_id`        | `BIGINT`        | `FK → Book.id`  | Linked book |
|                   | `quantity`       | `INT`           | `NOT NULL`      | Item quantity |
| `Book`            | `id`             | `BIGINT`        | `PK`            | Unique ID |
|                   | `title`          | `VARCHAR(255)`  | `NOT NULL`      | Book title |
|                   | `list_price`     | `DECIMAL(10,2)` | `NOT NULL`      | Price |
|                   | `stock`          | `INT`           | `NOT NULL`      | Inventory |
| `Author`          | `id`             | `BIGINT`        | `PK`            | Unique ID |
|                   | `name`           | `VARCHAR(255)`  | `NOT NULL`      | Author name |
| `Category`        | `id`             | `BIGINT`        | `PK`            | Unique ID |
|                   | `name`           | `VARCHAR(100)`  | `NOT NULL`      | Category name |
| `BookAuthor`      | `book_id`        | `BIGINT`        | `FK → Book.id`  | Composite PK |
|                   | `author_id`      | `BIGINT`        | `FK → Author.id`| Composite PK |
| `BookCategory`    | `book_id`        | `BIGINT`        | `FK → Book.id`  | Composite PK |
|                   | `category_id`    | `BIGINT`        | `FK → Category.id` | Composite PK |
| `Orders`          | `id`             | `BIGINT`        | `PK`            | Unique ID |
|                   | `customer_id`    | `BIGINT`        | `FK → Customer.id` | Linked customer |
|                   | `address_id`     | `BIGINT`        | `FK → Address.id` | Shipping address |
|                   | `status_id`      | `INT`           | `FK → OrderStatus.id` | Order status |
|                   | `total_amount`   | `DECIMAL(12,2)` | `DEFAULT 0.00`  | Total |
|                   | `created_at`     | `TIMESTAMP`     | `DEFAULT CURRENT_TIMESTAMP` | Timestamp |
| `OrderLine`       | `id`             | `BIGINT`        | `PK`            | Unique ID |
|                   | `order_id`       | `BIGINT`        | `FK → Orders.id`| Linked order |
|                   | `book_id`        | `BIGINT`        | `FK → Book.id`  | Linked book |
|                   | `quantity`       | `INT`           | `NOT NULL`      | Quantity |
|                   | `unit_price`     | `DECIMAL(10,2)` | `NOT NULL`      | Price per unit |
|                   | `line_total`     | `DECIMAL(12,2)` | `NOT NULL`      | Line total |
| `Payment`         | `id`             | `BIGINT`        | `PK`            | Unique ID |
|                   | `order_id`       | `BIGINT`        | `FK → Orders.id`| Linked order |
|                   | `amount`         | `DECIMAL(12,2)` | `DEFAULT 0.00`  | Payment amount |
|                   | `method_id`      | `INT`           | `FK → PaymentMethod.id` | Payment method |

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
- `Orders.customer_id` → `Customer.id`
- `Orders.address_id` → `Address.id`
- `Orders.status_id` → `OrderStatus.id`
- `OrderLine.order_id` → `Orders.id`
- `OrderLine.book_id` → `Book.id`
- `Payment.order_id` → `Orders.id`
- `Payment.method_id` → `PaymentMethod.id`
- `Payment.status_id` → `PaymentStatus.id`
## Integrity
- Cascading deletes for `Cart` → `CartItem`.
- Orders retain historical snapshots of `Customer` and `Address` info.
- Composite keys for many-to-many tables (`BookAuthor`, `BookCategory`).

 ---

# Data Flow and Access Patterns
## CRUD (`create`, `read`, `update`, `delete`)
- `Customer` registers/logs in.
- `Book` queried with `Author` and `Category`.
- `Cart` operations: `add`/`remove` `CartItem`.
- `Orders` created from `Cart`.
- `Payment` processed per `Order`.

## Indexing
- Foreign keys indexed for joins.
- Unique indexes on `Customer.email`, `Author.name`, and `Category.name`.

---

# Migration and Versioning Considerations
- Schema version: `v2.1` (Normalized `3Nf`).
## Future migrations
- Add `UserRole` table for roles (`admin`, `merchant`).
- Introduce `recommendatio`n tables.
- Support multi-currency pricing.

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
CREATE TABLE Customer (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL
);

CREATE TABLE Address (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    customer_id BIGINT NOT NULL,
    street VARCHAR(255) NOT NULL,
    city VARCHAR(100) NOT NULL,
    postal_code VARCHAR(20) NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES Customer(id)
);

CREATE TABLE Cart (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    customer_id BIGINT NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES Customer(id)
);

CREATE TABLE CartItem (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    cart_id BIGINT NOT NULL,
    book_id BIGINT NOT NULL,
    quantity INT NOT NULL,
    FOREIGN KEY (cart_id) REFERENCES Cart(id),
    FOREIGN KEY (book_id) REFERENCES Book(id)
);

CREATE TABLE Book (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(255) NOT NULL,
    list_price DECIMAL(10,2) NOT NULL,
    stock INT NOT NULL
);

CREATE TABLE Author (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL UNIQUE
);

CREATE TABLE Category (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL UNIQUE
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

CREATE TABLE OrderLine (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_id BIGINT NOT NULL,
    book_id BIGINT NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,
    line_total DECIMAL(12,2) NOT NULL,
    FOREIGN KEY (order_id) REFERENCES Orders(id),
    FOREIGN KEY (book_id) REFERENCES Book(id)
);

CREATE TABLE Payment (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_id BIGINT NOT NULL UNIQUE,
    amount DECIMAL(12,2) DEFAULT 0.00,
    method_id INT NOT NULL,
    status_id INT NOT NULL,
    FOREIGN KEY (order_id) REFERENCES Orders(id),
    FOREIGN KEY (method_id) REFERENCES PaymentMethod(id),
    FOREIGN KEY (status_id) REFERENCES PaymentStatus(id)
);