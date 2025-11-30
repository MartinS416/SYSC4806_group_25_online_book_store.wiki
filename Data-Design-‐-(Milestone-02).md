# Table of Contents
- [1. Overview](#overview)
- [2. Database (DB) Schema](#database-db-schema)
- [3. Entity-Relationship Diagram (ERD)](#entity-relationship-diagram-erd)
- [4. Table Definitions](#table-definitions)
- [5. Relationships and Integrity Constraints](#relationships-and-integrity-constraints)
- [6. Data Flow and Access Patterns](#data-flow-and-access-patterns)
- [7. Migration and Versioning Considerations](#migration-and-versioning-considerations)
- [8. Security and Compliance](#security-and-compliance)
- [9. Annexure](#annexure)

---

# 1. Overview
This page documents the **current database schema** for the Online Bookstore project.  
It reflects the initial implementation based on the _'Milestone-02'_ prototype without normalization or role-based changes.

---

# 2. Database (DB) Schema
- **Type**: Relational (MySQL)
- **Rationale**: **ACID** (Atomicity, Consistency, Isolation, Durability) compliance for **transactional integrity**.
- **Main Entities**:
  - `Customer`: User _credentials_ and _profile_.
  - `Address`: Shipping addresses _linked to customers_.
  - `Cart` &amp; `CartItem`: Shopping cart and items.
  - `Book`: `Catalog` of books.
  - and stores_.
  - `Orders` &amp; `OrderLine`: Orders and line items.
  - `Payment`: Payment details.

---

# 3. Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    Customer {
        BIGINT id
        VARCHAR username
        VARCHAR email
        VARCHAR password
        VARCHAR first_name
        VARCHAR last_name
        VARCHAR phone
    }

    Address {
        BIGINT id
        BIGINT customer_id
        VARCHAR street
        VARCHAR city
        VARCHAR region
        VARCHAR postcode
        VARCHAR country
    }

    Cart {
        BIGINT id
        BIGINT customer_id
        BOOLEAN active
        TIMESTAMP created_at
    }

    CartItem {
        BIGINT id
        BIGINT cart_id
        BIGINT book_id
        INT quantity
    }

    Book {
        BIGINT id
        VARCHAR title
        VARCHAR author
        DECIMAL price
        VARCHAR category
        INT stock
        BIGINT shop_id
    }

    Shop {
        BIGINT id
        VARCHAR name
        BIGINT merchant_id
    }

    Merchant {
        BIGINT id
        VARCHAR name
        VARCHAR email
    }

    Orders {
        BIGINT id
        BIGINT customer_id
        BIGINT address_id
        ENUM status
        DECIMAL total_amount
        TIMESTAMP created_at
    }

    OrderLine {
        BIGINT id
        BIGINT order_id
        BIGINT book_id
        INT quantity
        DECIMAL price
    }

    Payment {
        BIGINT id
        BIGINT order_id
        DECIMAL amount
        ENUM method
        ENUM status
    }

    Customer ||--o{ Address : ""
    Customer ||--o{ Cart : ""
    Cart ||--o{ CartItem : ""
    CartItem }o--|| Book : ""
    Customer ||--o{ Orders : ""
    Orders ||--o{ OrderLine : ""
    OrderLine }o--|| Book : ""
    Orders ||--|| Payment : ""
    Merchant ||--o{ Shop : ""
    Shop ||--o{ Book : ""
```

## 3.1. Constraints Reference
- **PK** (Primary Key): `id` in all tables
- **FK** (Foreign Key): `*_id` fields reference parent tables
- **UNIQUE**: `email` (Customer, Merchant), `username` (Customer), `order_id` (Payment)
- **NOT NULL**: Most fields except optional attributes like `phone`, `unit`
 
## 3.2. Key relationships
- `Customer` → `Address`, `Cart`, `Orders`
- `Cart` → `CartItem` → `Book`
- `Orders` → `OrderLine` → `Book`
- `Orders` → `Payment`
- `Merchant` → `Shop` → `Book`

---

# 4. Table Definitions
| Table Name | Column Name | Data Type | Constraint | Description |
|--------------|--------------|-------------|------------|-------------|
| `Customer`   | `id`         | `BIGINT`    | PK         | Unique ID   |
| `Customer`   | `username`   | `VARCHAR`   | UNIQUE     | Login name  |
| `Customer`   | `email`      | `VARCHAR`   | UNIQUE     | Contact     |
| `Book`       | `id`         | `BIGINT`    | PK         | Unique ID   |
| `Book`       | `title`      | `VARCHAR`   | NOT NULL   | Book title  |
|UM`      | DEFAULT NEW| Order state |

*(Full table definitions are included in [Appendices](#appendices))*

---

# 5. Relationships and Integrity Constraints
## 5.1. Foreign Keys
- `Address.customer_id` → `Customer.id`
- `Cart.customer_id` → `Customer.id`
- `CartItem.cart_id` → `Cart.id`
- `CartItem.book_id` → `Book.id`
- `Orders.customer_id` → `Customer.id`
- `Orders.address_id` → `Address.id`
- `OrderLine.order_id` → `Orders.id`
- `OrderLine.book_id` → `Book.id`
- `Payment.order_id` → `Orders.id`

### 5.1.1. Integrity
- Cascading deletes for `Cart` → `CartItem`.
- Orders retain historical snapshots of customer info.

---

# 6. Data Flow and Access Patterns
## 6.1. CRUD (`create`, `read`, `update`, `delete`)
- **Customers** `register`/`login`.
- **Books** queried for catalog.
- `Cart` operations (`add`/`remove` items).
- **Orders** created from _carts_.
- **Payments** processed _per order_.

## 6.2. Indexing
- Foreign keys indexed for joins.
- Unique indexes on `email` and `username`.

---

# 7. Migration and Versioning Considerations
- Initial schema version: `v2.0`.
## 7.1. Future migrations
- **Normalize** `authors`/`categories`.
- Add **roles** or **merchant-user** separation

---

# 8. Security and Compliance
- Passwords hashed with BCrypt.
- Access controlled via Spring Security.
- Sensitive data (`email, payment`) protected by HTTPS and DB constraints.

---

# 9. Annexure
<details>
<summary>9.1. DDL Scripts</summary>

```sql
CREATE TABLE Merchant (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE
);

CREATE TABLE Shop (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    merchant_id BIGINT NOT NULL,
    FOREIGN KEY (merchant_id) REFERENCES Merchant(id)
);

CREATE TABLE Book (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(255) NOT NULL,
    author VARCHAR(255),
    price DECIMAL(10,2) NOT NULL,
    category VARCHAR(100),
    stock INT NOT NULL,
    shop_id BIGINT,
    FOREIGN KEY (shop_id) REFERENCES Shop(id)
);

CREATE TABLE Customer (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(100) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    phone VARCHAR(20)
);

CREATE TABLE Address (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    customer_id BIGINT NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    street VARCHAR(255),
    unit VARCHAR(50),
    city VARCHAR(100),
    region VARCHAR(100),
    postcode VARCHAR(20),
    country VARCHAR(100),
    FOREIGN KEY (customer_id) REFERENCES Customer(id)
);

CREATE TABLE Cart (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    customer_id BIGINT NOT NULL,
    active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (customer_id) REFERENCES Customer(id)
);

CREATE TABLE CartItem (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    cart_id BIGINT NOT NULL,
    book_id BIGINT NOT NULL,
    quantity INT DEFAULT 1,
    FOREIGN KEY (cart_id) REFERENCES Cart(id),
    FOREIGN KEY (book_id) REFERENCES Book(id)
);

CREATE TABLE Orders (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255),
    email VARCHAR(255),
    phone VARCHAR(20),
    customer_id BIGINT NOT NULL,
    address_id BIGINT NOT NULL,
    status ENUM('NEW','PROCESSING','PAID','SHIPPED','DELIVERED','CANCELED') DEFAULT 'NEW',
    total_amount DECIMAL(12,2) DEFAULT 0.00,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (customer_id) REFERENCES Customer(id),
    FOREIGN KEY (address_id) REFERENCES Address(id)
);

CREATE TABLE OrderLine (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_id BIGINT NOT NULL,
    book_id BIGINT NOT NULL,
    quantity INT NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (order_id) REFERENCES Orders(id),
    FOREIGN KEY (book_id) REFERENCES Book(id)
);

CREATE TABLE Payment (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_id BIGINT NOT NULL UNIQUE,
    amount DECIMAL(12,2) DEFAULT 0.00,
    method ENUM('CARD','PAYPAL','APPLE_PAY','GOOGLE_PAY') DEFAULT 'CARD',
    status ENUM('PENDING','AUTHORIZED','CAPTURED','FAILED','REFUNDED','CANCELED') DEFAULT 'PENDING',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (order_id) REFERENCES Orders(id)
);