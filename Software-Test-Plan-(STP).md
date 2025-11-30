# SYSC4806 Group 25 – Online Bookstore
**Version**: `3.1` (Updated for Package-Based Architecture)  
**Date**: `2025-11-30`  
**Repository**: [https://github.com/MartinS416/SYSC4806_group_25_online_book_store](https://github.com/MartinS416/SYSC4806_group_25_online_book_store)  
**Standards**: ISO/IEC/IEEE 29119-3:2021, IEEE 1012-2024, ISTQB CTFL v4.0  
**Architecture**: Package-based MVC (`security/`, `pos/`, `inventory/`, `common/`)

---

# 1. Introduction & Scope
This document defines the testing strategy and plan for the SYSC4806 Group 25 Online Bookstore application, a `Spring Boot`–based e-commerce platform organized into four primary packages:

## Package Architecture
```
src/main/java/com/bookstore/
├── security/      # Authentication, registration, access control
├── pos/           # Point-of-sale: cart, orders, payments, reviews
├── inventory/     # Book catalog, search, stock management
└── common/        # Shared exceptions, DTOs, utilities
```

## Scope by Package
### `security/`
- User registration and email validation
- Password complexity enforcement
- Login/logout and session management
- Role-based access control (`user` vs. `admin`)

### `inventory/`
- Book search by `title`, `author`, `ISBN`
- Filtering by `genre`, `price`, `availability`
- Stock availability display
- Admin CRUD operations (`add`, `edit`, `delete` books)

### `pos/`
- Shopping cart management (`add`, `remove`, `clear`)
- Price calculation (`subtotal`, `tax`, `discounts`)
- Order creation and persistence
- Payment validation (`Luhn` algorithm)
- Review submission and rating validation

### `common/`
- Custom exceptions (`ResourceNotFoundException`, `InvalidInputException`)
- DTOs and validation annotations
- Shared utility functions

## Exclusions
- Performance/load testing
- Security penetration testing
- Mobile/native applications
- Third-party payment gateway integration (mocked)

---

# 2. Test Strategy
## 2.1 Test Levels
| Level | Scope | Dependencies | Tools | Target Coverage |
|-------|-------|--------------|-------|-----------------|
| **Unit** | Individual classes/methods | Mocked (`Mockito`) | `JUnit 5`, `Mockito`, `AssertJ` | ≥ `80%` |
| **Integration** | Service-Repository interaction; Spring context | Test DB (`H2`) | `Spring Boot Test`, `H2` | ≥ `70%` |
| **System** | Complete user workflows; HTTP requests | Full application | `MockMvc`, `Thymeleaf` | Major paths |

Per ISO/IEC/IEEE 29119-3:2021, each level has distinct entry/exit criteria and objectives.

## 2.2 Test Techniques
- **Equivalence Partitioning (EP):** Partition inputs into valid/invalid classes
- **Boundary Value Analysis (BVA):** Test edge cases (`min/max` lengths, limits)
- **Decision Tables:** Multi-condition scenarios (order validation, payment)
- **State Transition Testing:** Order status, user lifecycle

ISTQB CTFL v4.0 emphasizes all four techniques for comprehensive coverage.

## 2.3 Automation & Tools
- **Build Tool:** `Maven 3.9+`
- **Test Framework:** `JUnit 5 (Jupiter)`
- **Mocking:** `Mockito 5.3+`
- **Assertions:** `AssertJ 3.24+`
- **Integration Testing:** `Spring Boot Test + H2`
- **Coverage Measurement:** `JaCoCo 0.8.10+`
- **CI/CD:** `GitHub Actions`

---

# 3. Test Items by Package
## 3.1 `security/`
| Layer | Test Items |
|-------|------------|
| **model/** | `User` entity constraints, `Role` enum |
| **service/** | `PasswordValidator` (complexity rules), `EmailValidator` (format), `UserService` (duplicate check) |
| **repository/** | `UserRepository` (CRUD, unique constraint) |
| **controller/** | Registration endpoint, Login/logout endpoints |
| **config/** | `SecurityConfig` (access control, protected routes) |

## 3.2 `inventory/`
| Layer | Test Items |
|-------|------------|
| **model/** | `Book` entity constraints, `ISBN` validation |
| **service/** | `SearchService` (query parsing), `InventoryService` (stock logic) |
| **repository/** | `BookRepository` (search queries, filtering, pagination) |
| **controller/** | `BookController` (search endpoint), `AdminInventoryController` (CRUD) |

## 3.3 `pos/`
| Layer | Test Items |
|-------|------------|
| **model/** | `Cart`, `CartItem`, `Order`, `OrderLine`, `Review` entities |
| **service/** | `CartService` (add/remove), `PriceCalculator` (tax, discounts), `PaymentValidator` (`Luhn`), `ReviewValidator` (rating `1-5`) |
| **repository/** | `OrderRepository` (persistence), `ReviewRepository` (aggregation) |
| **controller/** | `CartController`, `CheckoutController`, `ReviewController` |

## 3.4 `common/`
| Layer | Test Items |
|-------|------------|
| **exception/** | `ResourceNotFoundException`, `InvalidInputException`, `GlobalExceptionHandler` |
| **dto/** | `UserDTO`, `BookDTO`, `OrderDTO` (validation, serialization) |
| **util/** | Shared utility functions |

---

# 4. Entry/Exit Criteria
## Entry Criteria
- Source code committed to feature branch
- Code compiles without errors (`mvn clean compile`)
- Pull request submitted with test code
- Dependencies declared in `pom.xml`

## Exit Criteria (Unit Tests)
- ≥ `80%` line coverage (`JaCoCo`)
- 100% of unit tests passing
- No `TODO`/`FIXME` in test code

## Exit Criteria (Integration Tests)
- ≥ `70%` line coverage (`JaCoCo`)
- 100% of integration tests passing
- Database transactions validated

## Exit Criteria (System Tests)
- All critical user workflows pass
- No `P0`/`P1` (critical) defects open
- Acceptance by QA lead

Per IEEE 1012-2024, these criteria define V&V completion for each level.

---

# 5. Test Environment & Tools
## Infrastructure
- **OS:** `Linux/Mac/Windows`
- **Java:** `JDK 21`
- **Maven:** `3.9.0+`
- **Test Database:** `H2` in-memory
- **CI Platform:** `GitHub Actions`

## Maven Plugins
- **Surefire 3.0.0:** Unit tests (`mvn test`)
- **Failsafe 3.0.0:** Integration/system tests (`mvn verify`)
- **JaCoCo 0.8.10:** Coverage reports

## Test Execution Commands
```bash
# All unit tests
mvn clean test

# Package-specific unit tests
mvn test -Dtest="com.bookstore.security.**Test"
mvn test -Dtest="com.bookstore.pos.**Test"
mvn test -Dtest="com.bookstore.inventory.**Test"

# Integration tests
mvn clean verify

# Coverage report
mvn clean verify jacoco:report
```

---

# 6. Roles & Responsibilities
| Role | Responsibility | Deliverable |
|------|----------------|-------------|
| **Project Lead** | Approve test plan, resolve blockers | Sign-off |
| **QA Lead** | Review coverage, manage defects | V&V report |
| **Developers** | Write unit & integration tests | Test code |
| **DevOps/CI** | `GitHub Actions`, coverage reports | CI pipeline |

---

# 7. Risks & Mitigation
| Risk | Impact | Mitigation |
|------|--------|------------|
| Flaky tests | Low confidence | Use `H2`, avoid `Thread.sleep()`, use `@Transactional` |
| Low coverage | Verification gaps | Enforce coverage gates in CI |
| Time constraints | Incomplete testing | Prioritize critical paths first |
| Cross-package dependencies | Complex integration | Test packages independently first |

---

# 8. Approvals
| Name | Role | Signature | Date |
|------|------|-----------|------|
| [@TheRNB](https://github.com/TheRNB) | QA Lead | | |
| [@esfandia](https://github.com/esfandia) | Course Instructor | | |

---

# References
- [ISO/IEC/IEEE 29119-3:2021](https://www.iso.org/standard/79429.html) – *Test Documentation*
- [IEEE 1012-2024](https://ieeexplore.ieee.org/document/11134780) – *Verification and Validation*
- [ISTQB Foundation Level Syllabus v4.0](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf)
- [Spring Boot Testing Guide](https://spring.io/guides/gs/testing-web/)