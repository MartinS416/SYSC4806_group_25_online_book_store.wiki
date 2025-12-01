# SYSC4806 Group 25 – Online Bookstore Test Strategy & Plan

**Version**: `3.2` (Updated for Package-Based Architecture & Proper Heading Structure)  
**Date**: `2025-12-01`  
**Repository**: [https://github.com/MartinS416/SYSC4806_group_25_online_book_store](https://github.com/MartinS416/SYSC4806_group_25_online_book_store)  
**Standards**: ISO/IEC/IEEE 29119-3:2021, IEEE 1012-2024, ISTQB CTFL v4.0  
**Architecture**: Package-based MVC (`security/`, `pos/`, `inventory/`, `common/`)

---

## Table of Contents

1. [Introduction & Scope](#1-introduction--scope)
   - [1.1. Package Architecture](#11-package-architecture)
   - [1.2. Scope by Package](#12-scope-by-package)
   - [1.3. Exclusions](#13-exclusions)
2. [Test Strategy](#2-test-strategy)
   - [2.1. Test Levels](#21-test-levels)
   - [2.2. Test Techniques](#22-test-techniques)
   - [2.3. Automation & Tools](#23-automation--tools)
3. [Test Items by Package](#3-test-items-by-package)
   - [3.1. security/ Package](#31-security-package)
   - [3.2. inventory/ Package](#32-inventory-package)
   - [3.3. pos/ Package](#33-pos-package)
   - [3.4. common/ Package](#34-common-package)
4. [Entry/Exit Criteria](#4-entryexit-criteria)
   - [4.1. Entry Criteria](#41-entry-criteria)
   - [4.2. Exit Criteria](#42-exit-criteria)
5. [Test Environment & Tools](#5-test-environment--tools)
   - [5.1. Infrastructure](#51-infrastructure)
   - [5.2. Maven Plugins](#52-maven-plugins)
   - [5.3. Test Execution Commands](#53-test-execution-commands)
6. [Roles & Responsibilities](#6-roles--responsibilities)
7. [Risks & Mitigation](#7-risks--mitigation)
8. [Approvals](#8-approvals)
9. [References](#9-references)

---

## 1. Introduction & Scope

This document defines the testing strategy and plan for the SYSC4806 Group 25 Online Bookstore application, a Spring Boot–based e-commerce platform organized into four primary packages.

### 1.1. Package Architecture

```
src/main/java/com/bookstore/
├── security/      # Authentication, registration, access control
├── pos/           # Point-of-sale: cart, orders, payments, reviews
├── inventory/     # Book catalog, search, stock management
└── common/        # Shared exceptions, DTOs, utilities
```

### 1.2. Scope by Package

#### 1.2.1. security/ Package

- User registration and email validation
- Password complexity enforcement
- Login/logout and session management
- Role-based access control (`user` vs. `admin`)

#### 1.2.2. inventory/ Package

- Book search by `title`, `author`, `ISBN`
- Filtering by `genre`, `price`, `availability`
- Stock availability display
- Admin CRUD operations (`add`, `edit`, `delete` books)

#### 1.2.3. pos/ Package

- Shopping cart management (`add`, `remove`, `clear`)
- Price calculation (`subtotal`, `tax`, `discounts`)
- Order creation and persistence
- Payment validation (`Luhn` algorithm)
- Review submission and rating validation

#### 1.2.4. common/ Package

- Custom exceptions (`ResourceNotFoundException`, `InvalidInputException`)
- DTOs and validation annotations
- Shared utility functions

### 1.3. Exclusions

- Performance/load testing
- Security penetration testing
- Mobile/native applications
- Third-party payment gateway integration (mocked)

---

## 2. Test Strategy

### 2.1. Test Levels

| Level | Scope | Dependencies | Tools | Target Coverage |
|-------|-------|--------------|-------|-----------------|
| **Unit** | Individual classes/methods | Mocked (`Mockito`) | `JUnit 5`, `Mockito`, `AssertJ` | ≥ `80%` |
| **Integration** | Service-Repository interaction; Spring context | Test DB (`H2`) | `Spring Boot Test`, `H2` | ≥ `70%` |
| **System** | Complete user workflows; HTTP requests | Full application | `MockMvc`, `Thymeleaf` | Major paths |

Per ISO/IEC/IEEE 29119-3:2021, each level has distinct entry/exit criteria and objectives.

### 2.2. Test Techniques

- **Equivalence Partitioning (EP)**: Partition inputs into valid/invalid classes
- **Boundary Value Analysis (BVA)**: Test edge cases (`min/max` lengths, limits)
- **Decision Tables**: Multi-condition scenarios (order validation, payment)
- **State Transition Testing**: Order status, user lifecycle

ISTQB CTFL v4.0 emphasizes all four techniques for comprehensive coverage.

### 2.3. Automation & Tools

- **Build Tool**: `Maven 3.9+`
- **Test Framework**: `JUnit 5 (Jupiter)`
- **Mocking**: `Mockito 5.3+`
- **Assertions**: `AssertJ 3.24+`
- **Integration Testing**: `Spring Boot Test + H2`
- **Coverage Measurement**: `JaCoCo 0.8.10+`
- **CI/CD**: `GitHub Actions`

---

## 3. Test Items by Package

### 3.1. security/ Package

| Layer | Test Items |
|-------|------------|
| **model/** | `User` entity constraints, `Role` enum |
| **service/** | `PasswordValidator` (complexity rules), `EmailValidator` (format), `UserService` (duplicate check) |
| **repository/** | `UserRepository` (CRUD, unique constraint) |
| **controller/** | Registration endpoint, Login/logout endpoints |
| **config/** | `SecurityConfig` (access control, protected routes) |

### 3.2. inventory/ Package

| Layer | Test Items |
|-------|------------|
| **model/** | `Book` entity constraints, `ISBN` validation |
| **service/** | `SearchService` (query parsing), `InventoryService` (stock logic) |
| **repository/** | `BookRepository` (search queries, filtering, pagination) |
| **controller/** | `BookController` (search endpoint), `AdminInventoryController` (CRUD) |

### 3.3. pos/ Package

| Layer | Test Items |
|-------|------------|
| **model/** | `Cart`, `CartItem`, `Order`, `OrderLine`, `Review` entities |
| **service/** | `CartService` (add/remove), `PriceCalculator` (tax, discounts), `PaymentValidator` (`Luhn`), `ReviewValidator` (rating `1-5`) |
| **repository/** | `OrderRepository` (persistence), `ReviewRepository` (aggregation) |
| **controller/** | `CartController`, `CheckoutController`, `ReviewController` |

### 3.4. common/ Package

| Layer | Test Items |
|-------|------------|
| **exception/** | `ResourceNotFoundException`, `InvalidInputException`, `GlobalExceptionHandler` |
| **dto/** | `UserDTO`, `BookDTO`, `OrderDTO` (validation, serialization) |
| **util/** | Shared utility functions |

---

## 4. Entry/Exit Criteria

### 4.1. Entry Criteria

- Source code committed to feature branch
- Code compiles without errors (`mvn clean compile`)
- Pull request submitted with test code
- Dependencies declared in `pom.xml`

### 4.2. Exit Criteria

#### 4.2.1. Unit Tests

- ≥ `80%` line coverage (`JaCoCo`)
- 100% of unit tests passing
- No `TODO`/`FIXME` in test code

#### 4.2.2. Integration Tests

- ≥ `70%` line coverage (`JaCoCo`)
- 100% of integration tests passing
- Database transactions validated

#### 4.2.3. System Tests

- All critical user workflows pass
- No `P0`/`P1` (critical) defects open
- Acceptance by QA lead

Per IEEE 1012-2024, these criteria define V&V completion for each level.

---

## 5. Test Environment & Tools

### 5.1. Infrastructure

- **OS**: `Linux/Mac/Windows`
- **Java**: `JDK 21`
- **Maven**: `3.9.0+`
- **Test Database**: `H2` in-memory
- **CI Platform**: `GitHub Actions`

### 5.2. Maven Plugins

- **Surefire 3.0.0**: Unit tests (`mvn test`)
- **Failsafe 3.0.0**: Integration/system tests (`mvn verify`)
- **JaCoCo 0.8.10**: Coverage reports

### 5.3. Test Execution Commands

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

## 6. Roles & Responsibilities

| Role | Responsibility | Deliverable |
|------|----------------|-------------|
| **Project Lead** | Approve test plan, resolve blockers | Sign-off |
| **QA Lead** | Review coverage, manage defects | V&V report |
| **Developers** | Write unit & integration tests | Test code |
| **DevOps/CI** | `GitHub Actions`, coverage reports | CI pipeline |

---

## 7. Risks & Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| Flaky tests | Low confidence | Use `H2`, avoid `Thread.sleep()`, use `@Transactional` |
| Low coverage | Verification gaps | Enforce coverage gates in CI |
| Time constraints | Incomplete testing | Prioritize critical paths first |
| Cross-package dependencies | Complex integration | Test packages independently first |

---

## 8. Approvals

| Name | Role | Signature | Date |
|------|------|-----------|------|
| [@TheRNB](https://github.com/TheRNB) | QA Lead | | |
| [@esfandia](https://github.com/esfandia) | Course Instructor | | |

---

## 9. References

- [ISO/IEC/IEEE 29119-3:2021](https://www.iso.org/standard/79429.html) – Test Documentation
- [IEEE 1012-2024](https://ieeexplore.ieee.org/document/11134780) – Verification and Validation
- [ISTQB Foundation Level Syllabus v4.0](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf)
- [Spring Boot Testing Guide](https://spring.io/guides/gs/testing-web/)