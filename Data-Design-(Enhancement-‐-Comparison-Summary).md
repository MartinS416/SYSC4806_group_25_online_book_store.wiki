# Table of Contents
- [Overview](#overview)
- [Database (DB) Schema](#database-db-schema)
- [Entity-Relationship Diagram (ERD)](#entity-relationship-diagram-erd)
- [Table Definitions](#table-definitions)
- [Relationships and Integrity Constraints](#relationships-and-integrity-constraints)
- [Data Flow and Access Patterns](#data-flow-and-access-patterns)
- [Migration and Versioning Considerations](#migration-and-versioning-considerations)
- [Security and Compliance](#security-and-compliance)
- [Additional Enhancements](#additional-enhancements)

# Overview
This page compares **three alternative schema designs** to enhance **scalability** and **role-based** access beyond the _normalized 3NF baseline_.

| Option | Summary | Link |
|--------|---------|------|
| **Roles** in `Customer` | Adds `role` column to `Customer` for unified auth | [Data Design (Enhancement - Roles in Customer)](link) |
| **Separate** `MerchantUser` | Creates dedicated `MerchantUser` table for store owners | [Data Design (Enhancement - Separate MerchantUser)](link) |
| **Hybrid** | **Combines roles** in `Customer` with `Merchant`/`Shop` tables | [Data Design (Enhancement - Hybrid)](link) |

---

# Database (DB) Schema
| Option | Auth Model | Merchant Support | Complexity | Additional Tables | Code Changes |
|--------|-----------|------------------|-----------|-------------------|-------------|
| **Roles** in `Customer` | Single table | Basic | Low | None | Minimal |
| **Separate** `MerchantUser` | Separate tables | Full | Medium | MerchantUser | New service layer |
| **Hybrid** | Mixed | Full | High | `MerchantUser` + `Shop` | **Service** + **DAO** updates |
## Detailed Schemas
- [Enhancement - **Roles** in `Customer`](link)
- [Enhancement - **Separate** `MerchantUser`](link)
- [Enhancement - Hybrid](link)

---

# Entity-Relationship Diagram (ERD)
*(Placeholder for comparison diagram – individual ERDs in child wikis)*

---

# Table Definitions
| Option | Key Additions |
|--------|---------------|
| **Roles** in `Customer` | `role ENUM('CUSTOMER','MERCHANT','ADMIN')` in `Customer` |
| **Separate** `MerchantUser` | New `MerchantUser` table |
| **Hybrid** | `role` in `Customer` + `Merchant`/`Shop` tables |

---

# Relationships and Integrity Constraints
| Option | Impact |
|--------|--------|
| **Roles** in `Customer` | No major Foreign Key (FK) changes |
| **Separate** `MerchantUser` | New Foreign Key (FK) for `MerchantUser` → `Shop` |
| **Hybrid** | Additional Foreign Key (FK) for `MerchantUser` and `Shop` |

---

# Data Flow and Access Patterns
| Option | Impact on Services |
|--------|---------------------|
| **Roles** in `Customer` | Minimal changes to auth |
| **Separate** `MerchantUser` | Requires separate login flow |
| **Hybrid** | Complex role resolution logic |

---

# Migration and Versioning Considerations
## Migration Complexity Matrix
| Option | Migration Steps | Complexity | Estimated Time |
|--------|-----------------|-----------|---------------|
| **Roles** in `Customer` | Add column to `Customer` | Low | ~1 day |
| **Separate** `MerchantUser` | Create new table, update auth | Medium | ~3–4 days |
| **Hybrid** | Add column + new tables + refactor services | High | ~1 week |

---

# Security and Compliance
**All** options **maintain**:
- Password hashing (BCrypt).
- HTTPS for sensitive data.
- Role-based access control (RBAC) adjustments per option.

---

# Additional Enhancements
## Recommendation Engine
Introduce `Recommendations` table for personalization:
```sql
CREATE TABLE Recommendations (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    customer_id BIGINT NOT NULL,
    book_id BIGINT NOT NULL,
    algorithm VARCHAR(100),
    score DECIMAL(5,2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (customer_id) REFERENCES Customer(id),
    FOREIGN KEY (book_id) REFERENCES Book(id)
);
```
## Indexing Strategy
- Composite indexes for `BookAuthor`, `BookCategory`.
- **Role-based** query optimization for _merchant dashboards_.