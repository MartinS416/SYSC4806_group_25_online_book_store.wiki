# SYSC4806 Group 25 – Online Bookstore
**Version**: `3.1` (Updated for Package-Based Architecture)  
**Date**: `2025-11-30`  
**Standards**: ISO/IEC/IEEE 29119-3:2013 Section 8.3  
**Architecture**: Package-based MVC (security/, pos/, inventory/, common/)

---

# 1. Test Cases by Package

## 1.1. Package: `security/`

### 1.1.1. TC-SEC-01: Valid User Registration

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-SEC-01 |
| **Package** | `security/controller/` |
| `**Class Under Test**` | `UserController, UserService` |
| **Type** | Integration |
| **Precondition** | User not in database |
| **Input** | email="user@example.com", password="SecurePass123!" |
| **Expected Result** | `User created, HTTP 201, redirect to dashboard` |
| **Actual Result** | |
| **Status** | ⬜ |

### 1.1.2. TC-SEC-02: Duplicate Email Rejected

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-SEC-02 |
| **Package** | `security/service/` |
| `**Class Under Test**` | `UserService` |
| **Type** | Unit |
| **Precondition** | User with email already exists (mocked) |
| **Input** | email="existing@example.com" |
| **Expected Result** | DuplicateEmailException thrown |
| **Actual Result** | |
| **Status** | ⬜ |

### 1.1.3. TC-SEC-03: Password Complexity Validation

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-SEC-03 |
| **Package** | `security/service/` |
| `**Class Under Test**` | `PasswordValidator` |
| **Type** | Unit |
| **Precondition** | None |
| `**Test Data**` | See boundary values below |
| **Expected Result** | Invalid passwords rejected, valid accepted |
| **Actual Result** | |
| **Status** | ⬜ |

**Boundary Values for TC-SEC-03:**

| Input | Valid? | Reason |
|-------|--------|--------|
| "weak" | ❌ | <8 chars, no uppercase, no number |
| "WeakPass" | ❌ | No number |
| "weakpass1" | ❌ | No uppercase |
| "WEAKPASS1" | ❌ | No lowercase |
| "WeakPas1" | ✅ | Exactly 8 chars, meets all rules |
| "SecurePass123!" | ✅ | Strong password |

### 1.1.4. TC-SEC-04: User Login Flow

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-SEC-04 |
| **Package** | `security/controller/` |
| `**Class Under Test**` | `AuthController, AuthenticationService` |
| **Type** | System |
| **Precondition** | User registered and verified |
| **Steps** | `1. POST /login with credentials 2. Verify session created 3. Access protected endpoint` |
| **Expected Result** | Login successful, session active, dashboard accessible |
| **Actual Result** | |
| **Status** | ⬜ |

### 1.1.5. TC-SEC-05: User Repository Persistence

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-SEC-05 |
| **Package** | `security/repository/` |
| `**Class Under Test**` | `UserRepository` |
| **Type** | Integration |
| **Precondition** | H2 test database initialized |
| **Input** | User entity with valid fields |
| **Expected Result** | User persisted, findByEmail returns user |
| **Actual Result** | |
| **Status** | ⬜ |

### 1.1.6. TC-SEC-06: Security Config Access Control

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-SEC-06 |
| **Package** | `security/config/` |
| `**Class Under Test**` | `SecurityConfig` |
| **Type** | Integration |
| **Precondition** | User not authenticated |
| **Input** | `GET /admin/dashboard (protected endpoint)` |
| **Expected Result** | `HTTP 401 Unauthorized or redirect to login` |
| **Actual Result** | |
| **Status** | ⬜ |

---

## 1.2. Package: `inventory/`

### 1.2.1. TC-INV-01: Book Entity Validation

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-INV-01 |
| **Package** | `inventory/model/` |
| `**Class Under Test**` | `Book, BookValidator` |
| **Type** | Unit |
| **Precondition** | None |
| **Input** | title="", author=null, price=-10 |
| **Expected Result** | Validation errors for each invalid field |
| **Actual Result** | |
| **Status** | ⬜ |

### 1.2.2. TC-INV-02: Book Search – Single Result

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-INV-02 |
| **Package** | `inventory/service/` |
| `**Class Under Test**` | `SearchService` |
| **Type** | Unit |
| **Precondition** | `BookRepository mocked with test data` |
| **Input** | query="Clean Code" |
| **Expected Result** | Exactly 1 book returned with matching title |
| **Actual Result** | |
| **Status** | ⬜ |

### 1.2.3. TC-INV-03: Stock Availability Check

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-INV-03 |
| **Package** | `inventory/service/` |
| `**Class Under Test**` | `InventoryService` |
| **Type** | Unit |
| **Precondition** | Book with stock=0 |
| **Input** | `inventoryService.isAvailable(bookId)` |
| **Expected Result** | Returns false |
| **Actual Result** | |
| **Status** | ⬜ |

**Boundary Values for TC-INV-03:**

| Stock | isAvailable() | Notes |
|-------|---------------|-------|
| -1 | false | Invalid (should not occur) |
| 0 | false | Out of stock |
| 1 | true | Minimum available |
| 100 | true | Normal stock |

### 1.2.4. TC-INV-04: Book Repository Search Query

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-INV-04 |
| **Package** | `inventory/repository/` |
| `**Class Under Test**` | `BookRepository` |
| **Type** | Integration |
| **Precondition** | H2 with 3 test books |
| **Input** | findByTitleContaining("Java") |
| **Expected Result** | Returns 2 books with "Java" in title |
| **Actual Result** | |
| **Status** | ⬜ |

### 1.2.5. TC-INV-05: Book Search Endpoint

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-INV-05 |
| **Package** | `inventory/controller/` |
| `**Class Under Test**` | `BookController` |
| **Type** | System |
| **Precondition** | Application running, test data loaded |
| **Input** | `GET /books/search?q=Design+Patterns` |
| **Expected Result** | `HTTP 200, JSON array with matching books` |
| **Actual Result** | |
| **Status** | ⬜ |

### 1.2.6. TC-INV-06: Admin Add Book

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-INV-06 |
| **Package** | `inventory/controller/` |
| `**Class Under Test**` | `AdminInventoryController` |
| **Type** | System |
| **Precondition** | Admin user authenticated |
| **Input** | `POST /admin/books with valid book JSON` |
| **Expected Result** | `HTTP 201, book created, appears in inventory` |
| **Actual Result** | |
| **Status** | ⬜ |

---

## 1.3. Package: `pos/` (Point-of-Sale)

### 1.3.1. TC-POS-01: Cart Entity & Item Validation

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-POS-01 |
| **Package** | `pos/model/` |
| `**Class Under Test**` | Cart, CartItem, Order, Review |
| **Type** | Unit |
| **Precondition** | None |
| **Input** | CartItem with quantity=0 or negative |
| **Expected Result** | Validation error thrown |
| **Actual Result** | |
| **Status** | ⬜ |

### 1.3.2. TC-POS-02: Add Item to Cart

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-POS-02 |
| **Package** | `pos/service/` |
| `**Class Under Test**` | `CartService` |
| **Type** | Unit |
| **Precondition** | Empty cart, book in stock (mocked) |
| **Input** | `cartService.addItem(bookId=1, quantity=2)` |
| **Expected Result** | Cart contains 1 item, total quantity=2 |
| **Actual Result** | |
| **Status** | ⬜ |

### 1.3.3. TC-POS-03: Cart Total Calculation

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-POS-03 |
| **Package** | `pos/service/` |
| `**Class Under Test**` | PriceCalculator |
| **Type** | Unit |
| **Precondition** | Cart with Book A ($10×2), Book B ($20×1) |
| **Input** | priceCalculator.calculate(cart) |
| **Expected Result** | Subtotal=$40, Tax=$4.00 (10%), Total=$44.00 |
| **Actual Result** | |
| **Status** | ⬜ |

**Boundary Values for TC-POS-03:**

| Scenario | Subtotal | Tax (10%) | Discount | Total |
|----------|----------|-----------|----------|-------|
| Empty cart | $0.00 | $0.00 | $0.00 | $0.00 |
| Single item $10 | $10.00 | $1.00 | $0.00 | $11.00 |
| Multiple items | $40.00 | $4.00 | $0.00 | $44.00 |
| With 10% discount | $40.00 | $4.00 | $4.00 | $40.00 |

### 1.3.4. TC-POS-04: Payment Card Validation (Luhn)

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-POS-04 |
| **Package** | `pos/service/` |
| `**Class Under Test**` | `PaymentValidator` |
| **Type** | Unit |
| **Precondition** | None |
| `**Test Data**` | See Luhn test cases below |
| **Expected Result** | Valid cards accepted, invalid rejected |
| **Actual Result** | |
| **Status** | ⬜ |

**Luhn Algorithm Test Cases:**

| Card Number | Valid? | Notes |
|-------------|--------|-------|
| 4532015112830366 | ✅ | Valid test Visa |
| 5425233430109903 | ✅ | Valid test Mastercard |
| 1234567890123456 | ❌ | Fails Luhn check |
| 0000000000000000 | ❌ | Invalid |
| 4532015112830367 | ❌ | Off by one digit |

### 1.3.5. TC-POS-05: Review Rating Validation

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-POS-05 |
| **Package** | `pos/service/` |
| `**Class Under Test**` | `ReviewValidator` |
| **Type** | Unit |
| **Precondition** | None |
| `**Test Data**` | See boundary values below |
| **Expected Result** | Ratings 1-5 valid, others rejected |
| **Actual Result** | |
| **Status** | ⬜ |

**Boundary Values for TC-POS-05:**

| Rating | Valid? | Notes |
|--------|--------|-------|
| 0 | ❌ | Below minimum |
| 1 | ✅ | Minimum valid |
| 3 | ✅ | Middle value |
| 5 | ✅ | Maximum valid |
| 6 | ❌ | Above maximum |
| -1 | ❌ | Negative |

### 1.3.6. TC-POS-06: Order Persistence

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-POS-06 |
| **Package** | `pos/repository/` |
| `**Class Under Test**` | `OrderRepository` |
| **Type** | Integration |
| **Precondition** | H2 test database, user and cart exist |
| **Input** | Order with 2 line items |
| **Expected Result** | Order persisted, order lines persisted, IDs generated |
| **Actual Result** | |
| **Status** | ⬜ |

### 1.3.7. TC-POS-07: Review Persistence & Aggregation

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-POS-07 |
| **Package** | `pos/repository/` |
| `**Class Under Test**` | `ReviewRepository` |
| **Type** | Integration |
| **Precondition** | Book exists, user purchased book |
| **Input** | Review with rating=4, text="Great book!" |
| **Expected Result** | Review persisted, average rating updated |
| **Actual Result** | |
| **Status** | ⬜ |

### 1.3.8. TC-POS-08: Cart Endpoints

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-POS-08 |
| **Package** | `pos/controller/` |
| `**Class Under Test**` | `CartController` |
| **Type** | System |
| **Precondition** | User authenticated, book available |
| **Steps** | `1. POST /cart/add 2. GET /cart 3. DELETE /cart/item/{id}` |
| **Expected Result** | Item added, cart displayed, item removed |
| **Actual Result** | |
| **Status** | ⬜ |

### 1.3.9. TC-POS-09: Checkout Flow

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-POS-09 |
| **Package** | `pos/controller/` |
| `**Class Under Test**` | `CheckoutController, OrderService, PaymentService` |
| **Type** | System |
| **Precondition** | User logged in, cart has items, valid payment |
| **Steps** | `1. GET /checkout 2. POST /checkout with payment info 3. Verify order created` |
| **Expected Result** | Order created, payment processed, confirmation displayed |
| **Actual Result** | |
| **Status** | ⬜ |

### 1.3.10. TC-POS-10: Review Submission

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-POS-10 |
| **Package** | `pos/controller/` |
| `**Class Under Test**` | `ReviewController` |
| **Type** | System |
| **Precondition** | User purchased book |
| **Input** | `POST /books/{id}/reviews with rating=5, text="Excellent!"` |
| **Expected Result** | Review saved, appears on book page |
| **Actual Result** | |
| **Status** | ⬜ |

---

## 1.4. Package: `common/`

### 1.4.1. TC-COM-01: Custom Exception Handling

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-COM-01 |
| **Package** | `common/exception/` |
| `**Class Under Test**` | ResourceNotFoundException, InvalidInputException, GlobalExceptionHandler |
| **Type** | Unit |
| **Precondition** | None |
| **Input** | Throw ResourceNotFoundException("Book", 999) |
| **Expected Result** | Exception message="Book not found with id: 999" |
| **Actual Result** | |
| **Status** | ⬜ |

### 1.4.2. TC-COM-02: DTO Validation & Serialization

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-COM-02 |
| **Package** | `common/dto/` |
| `**Class Under Test**` | UserDTO, BookDTO, OrderDTO |
| **Type** | Unit |
| **Precondition** | None |
| **Input** | DTO with invalid fields (empty email, negative price) |
| **Expected Result** | Validation annotations trigger errors |
| **Actual Result** | |
| **Status** | ⬜ |

### 1.4.3. TC-COM-03: Exception Mapping in Controllers

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-COM-03 |
| **Package** | `common/exception/` |
| `**Class Under Test**` | GlobalExceptionHandler |
| **Type** | Integration |
| **Precondition** | `Controller throws ResourceNotFoundException` |
| **Input** | `GET /books/99999 (non-existent)` |
| **Expected Result** | `HTTP 404, JSON error body with message` |
| **Actual Result** | |
| **Status** | ⬜ |

---

## 1.5. End-to-End Flows (Cross-Package)

### 1.5.1. TC-E2E-01: Complete Checkout Flow

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-E2E-01 |
| **Packages** | `security/, inventory/, pos/` |
| **Type** | System |
| **Precondition** | Application running, test data loaded |
| **Steps** | `1. Register (security/) 2. Login (security/) 3. Search book (inventory/) 4. Add to cart (pos/) 5. Checkout (pos/) 6. Enter payment (pos/) 7. Confirm order (pos/)` |
| **Expected Result** | Order created, stock decremented, confirmation shown |
| **Actual Result** | |
| **Status** | ⬜ |

### 1.5.2. TC-E2E-02: User Registration & Review Flow

| Field | Value |
|-------|-------|
| `**Test Case ID**` | TC-E2E-02 |
| **Packages** | `security/, pos/` |
| **Type** | System |
| **Precondition** | Application running |
| **Steps** | `1. Register (security/) 2. Login (security/) 3. Complete purchase (pos/) 4. Submit review (pos/)` |
| **Expected Result** | Review visible on book page, rating updated |
| **Actual Result** | |
| **Status** | ⬜ |

---

# 2. Test Data Requirements

## 2.1. Security Package Test Data
```java
// Users
User validUser = User.builder()
    .email("user@example.com")
    .password("SecurePass123!")
    .role(Role.USER)
    .build();

User adminUser = User.builder()
    .email("admin@example.com")
    .password("AdminPass123!")
    .role(Role.ADMIN)
    .build();
```

## 2.2. Inventory Package Test Data
```java
// Books
Book book1 = Book.builder()
    .title("Clean Code")
    .author("Robert Martin")
    .isbn("9780132350884")
    .price(new BigDecimal("45.99"))
    .stock(50)
    .build();

Book book2 = Book.builder()
    .title("Design Patterns")
    .author("Gang of Four")
    .isbn("9780201633610")
    .price(new BigDecimal("49.99"))
    .stock(0) // Out of stock
    .build();
```

## 2.3. POS Package Test Data
```java
// Cart with items
Cart cart = Cart.builder()
    .userId(1L)
    .items(List.of(
        CartItem.of(book1, 2),  // $45.99 × 2
        CartItem.of(book3, 1)   // $55.00 × 1
    ))
    .build();
// Expected: Subtotal=$146.98, Tax=$14.70, Total=$161.68

// Valid payment
Payment payment = Payment.builder()
    .cardNumber("4532015112830366")
    .expiryDate("12/25")
    .cvv("123")
    .amount(new BigDecimal("161.68"))
    .build();
```

---

# 3. Test Procedures

## 3.1. Unit Tests (Per Package)
```bash
# All unit tests
mvn clean test

# Security package unit tests
mvn test -Dtest="com.bookstore.security.**Test"

# POS package unit tests
mvn test -Dtest="com.bookstore.pos.**Test"

# Inventory package unit tests
mvn test -Dtest="com.bookstore.inventory.**Test"
```

## 3.2. Integration Tests (Per Package)
```bash
# All integration tests
mvn clean verify

# Security integration tests
mvn verify -Dtest="com.bookstore.security.**IntegrationTest"

# POS integration tests
mvn verify -Dtest="com.bookstore.pos.**IntegrationTest"
```

## 3.3. System/E2E Tests
```bash
# System tests
mvn verify -Dtest="com.bookstore.**FlowTest"

# Specific flow
mvn verify -Dtest="CheckoutFlowTest"
```

## Coverage Report
```bash
mvn clean verify jacoco:report
# Open: target/site/jacoco/index.html
```

---

# 4. Test Summary by Package

| Package | `Test Cases` | Unit | Integration | System | Coverage Target |
|---------|------------|------|-------------|--------|-----------------|
| `security/` | 6 | 2 | 2 | 2 | ≥ 80% |
| `inventory/` | 6 | 3 | 1 | 2 | ≥ 80% |
| `pos/` | 10 | 4 | 2 | 4 | ≥ 80% |
| `common/` | 3 | 2 | 1 | — | ≥ 80% |
| E2E | 2 | — | — | 2 | `N/A` |
| **Total** | **27** | **11** | **6** | **10** | **≥ 70%** |

---

# 5. Status Legend

| Symbol | Meaning |
|--------|---------|
| ⬜ | Not Started |
| 🟡 | In Progress |
| ✅ | Pass |
| ❌ | Fail |
| ⏭️ | Skipped |

---

# References
- [ISO/IEC/IEEE 29119-3:2021 on IEEE](https://standards.ieee.org/standard/29119-3-2021.html) - Test Documentation
- [IEEE 1012-2024 on IEEE SA](https://standards.ieee.org/ieee/1012/5609/) - Verification and Validation (V&V)
- [ISTQB Foundation Level Syllabus v4.0.1 (2024)](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf)