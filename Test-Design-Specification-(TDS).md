# Test Design Specification (TDS)

**SYSC4806 Group 25 – Online Bookstore**

| Field | Value |
|-------|-------|
| **Version** | 3.2 (Aligned to Implemented Test Suite) |
| **Date** | 2025-12-01 |
| **Standards** | ISO/IEC/IEEE 29119-3:2013 Section 8.3 |
| **Architecture** | Package-based MVC (`common/`, `inventory/`, `pos/`, `security/`) – Spring Boot + Thymeleaf |

---

## Table of Contents

1. Test Cases by Package](#1-test-cases-by-package)   
    1.1. [common/](#11-package-common-controllers-services-models-repositories)   
    1.2. [security/](#12-package-security-configuration--authentication)   
    1.3. [inventory/](#13-package-inventory-books-shops-merchants)   
    1.4. [pos/](#14-package-pos-cart-order-payment-review)   
    1.5. [Admin Flows](#15-admin-flows-cross-package)   
    1.6. [E2E / System Tests](#16-end-to-end--system-tests)   
2. [Test Data Requirements](#2-test-data-requirements)   
    2.1. [Security / Common Test Data](#21-security--common-test-data)   
    2.2. [Inventory Test Data](#22-inventory-test-data)   
    2.3. [POS Test Data](#23-pos-test-data)   
3. [Test Procedures](#3-test-procedures)
    3.1. [Unit Tests](#31-unit-tests)   
    3.2. [Integration Tests](#32-integration-tests)   
    3.3. [System / E2E Tests](#33-system--e2e-tests)   
    3.4. [Coverage Report](#34-coverage-report)   
4. [Test Summary by Package](#4-test-summary-by-package)
5. [Test Class to Test Case Mapping](#5-test-class-to-test-case-mapping)
6. [Status Legend](#6-status-legend)
7. [UI Updates](#7-ui-updates)
8. [References](#8-references)

---

## 1. Test Cases by Package

### 1.1. Package: common/ (Controllers, Services, Models, Repositories)

#### 1.1.1. TC-COM-01: Customer Domain Model

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-COM-01 |
| **Package** | `common/model/` |
| **Class Under Test** | `Customer` |
| **Type** | Unit |
| **Precondition** | None |
| **Input** | Constructor args, relationship helpers (`addAddress`, `addCart`, `addOrderInfo`) |
| **Expected Result** | Fields set correctly; collections initialized; helpers maintain bidirectional relations |
| **Implemented By** | `CustomerTest` |
| **Status** | ✅ |

#### 1.1.2. TC-COM-02: Address Domain Model

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-COM-02 |
| **Package** | `common/model/` |
| **Class Under Test** | `Address` |
| **Type** | Unit |
| **Precondition** | None |
| **Input** | Constructor, setters, customer association |
| **Expected Result** | All fields set and retrievable; customer relationship maintained |
| **Implemented By** | `AddressTest` |
| **Status** | ✅ |

#### 1.1.3. TC-COM-03: PasswordResetToken Expiry Logic

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-COM-03 |
| **Package** | `common/model/` |
| **Class Under Test** | `PasswordResetToken` |
| **Type** | Unit |
| **Precondition** | None |
| **Input** | `expiryDate` in past / future |
| **Expected Result** | `isExpired()` returns `true` when past, `false` when future |
| **Implemented By** | `PasswordResetTokenTest` |
| **Status** | ✅ |

**Boundary Values for TC-COM-03:**

| Expiry Date | `isExpired()` | Notes |
|-------------|---------------|-------|
| `now() - 5 min` | `true` | Expired |
| `now() + 5 min` | `false` | Still valid |

#### 1.1.4. TC-COM-04: Customer Service CRUD & Relations

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-COM-04 |
| **Package** | `common/service/` |
| **Class Under Test** | `CustomerService` |
| **Type** | Unit |
| **Precondition** | `CustomerRepository` mocked |
| **Input** | `create()`, `findById()`, `findAll()`, `update()`, `delete()`, `addAddress()`, `addCart()` |
| **Expected Result** | Delegates to repository; throws `IllegalArgumentException` when not found; sets bidirectional relations |
| **Implemented By** | `CustomerServiceTest` |
| **Status** | ✅ |

#### 1.1.5. TC-COM-05: Address Service CRUD

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-COM-05 |
| **Package** | `common/service/` |
| **Class Under Test** | `AddressService` |
| **Type** | Unit |
| **Precondition** | `AddressRepository` mocked |
| **Input** | `save()`, `findById()`, `findAll()`, `update()`, `delete()` |
| **Expected Result** | Delegates to repository; `update()` copies fields and handles customer association |
| **Implemented By** | `AddressServiceTest` |
| **Status** | ✅ |

#### 1.1.6. TC-COM-06: Login Service Registration

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-COM-06 |
| **Package** | `common/service/` |
| **Class Under Test** | `LoginService` |
| **Type** | Unit |
| **Precondition** | `CustomerRepository`, `PasswordEncoder` mocked |
| **Input** | `emailExists()`, `registerUser()` |
| **Expected Result** | `emailExists()` returns true/false based on repo; `registerUser()` throws `IllegalArgumentException` if email exists, otherwise encodes password and saves |
| **Implemented By** | `LoginServiceTest` |
| **Status** | ✅ |

#### 1.1.7. TC-COM-07: Customer Repository Persistence

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-COM-07 |
| **Package** | `common/repository/` |
| **Class Under Test** | `CustomerRepository` |
| **Type** | Integration |
| **Precondition** | H2 test database initialized via `@DataJpaTest` |
| **Input** | `findByEmail()`, `search()` |
| **Expected Result** | `findByEmail()` returns matching customer; `search()` performs case-insensitive keyword match across username, email, first name, last name |
| **Implemented By** | `CustomerRepositoryIT` |
| **Status** | ✅ |

#### 1.1.8. TC-COM-08: Address Repository Persistence

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-COM-08 |
| **Package** | `common/repository/` |
| **Class Under Test** | `AddressRepository` |
| **Type** | Integration |
| **Precondition** | H2 test database initialized via `@DataJpaTest`; customer saved first |
| **Input** | `save()`, `findById()` |
| **Expected Result** | Address persisted with generated ID; customer association intact on retrieval |
| **Implemented By** | `AddressRepositoryIT` |
| **Status** | ✅ |

#### 1.1.9. TC-COM-09: Login Controller – Show Login Page

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-COM-09 |
| **Package** | `common/controller/` |
| **Class Under Test** | `LoginController` |
| **Type** | Unit |
| **Precondition** | None (mocked collaborators) |
| **Input** | `showLoginPage()` |
| **Expected Result** | Returns `"login"` view; model contains empty `Customer` as `"user"` |
| **Implemented By** | `LoginControllerTest` |
| **Status** | ✅ |

#### 1.1.10. TC-COM-10: Login Controller – Registration Flow

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-COM-10 |
| **Package** | `common/controller/` |
| **Class Under Test** | `LoginController` |
| **Type** | Unit |
| **Precondition** | `LoginService` mocked |
| **Input** | `register()` with valid customer, `register()` with duplicate email |
| **Expected Result** | Success: redirect to `/login#pills-login` with success flash; Failure: redirect to `/login?registerError` with error flash |
| **Implemented By** | `LoginControllerTest` |
| **Status** | ✅ |

#### 1.1.11. TC-COM-11: Profile Controller – View & Update

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-COM-11 |
| **Package** | `common/controller/` |
| **Class Under Test** | `ProfileController` |
| **Type** | Unit |
| **Precondition** | `CustomerRepository`, `PasswordEncoder` mocked |
| **Input** | `viewProfile()`, `updateProfile()`, `changePassword()` |
| **Expected Result** | Profile loaded; non-blank fields updated; password change validates old password and confirmation match |
| **Implemented By** | `ProfileControllerTest` (UT) |
| **Status** | ✅ |

#### 1.1.12. TC-COM-12: Profile Controller – Integration

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-COM-12 |
| **Package** | `common/controller/` |
| **Class Under Test** | `ProfileController` |
| **Type** | Integration |
| **Precondition** | Full Spring context, `@WithMockUser`, real repository |
| **Input** | POST `/profile/update`, POST `/profile/change-password` |
| **Expected Result** | Phone updated in DB; password changed on success; errors returned on mismatch |
| **Implemented By** | `ProfileControllerIT` |
| **Status** | ✅ |

#### 1.1.13. TC-COM-13: Customer REST Controller CRUD

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-COM-13 |
| **Package** | `common/controller/` |
| **Class Under Test** | `CustomerController` |
| **Type** | Unit |
| **Precondition** | `CustomerRepository` mocked |
| **Input** | `all()`, `get()`, `create()`, `update()`, `delete()` |
| **Expected Result** | Delegates to repository; returns 201 on create, 204 on delete; throws 404 when not found |
| **Implemented By** | `CustomerControllerTest` |
| **Status** | ✅ |

---

### 1.2. Package: security/ (Configuration & Authentication)

#### 1.2.1. TC-SEC-01: Security Configuration – Public Endpoints

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-SEC-01 |
| **Package** | `security/config/` |
| **Class Under Test** | `SecurityConfiguration` |
| **Type** | Integration |
| **Precondition** | Full Spring context with `@AutoConfigureMockMvc` |
| **Input** | GET `/`, `/shop`, `/login`, `/css/**`, `/js/**` |
| **Expected Result** | HTTP 200 OK (no authentication required) |
| **Implemented By** | `SecurityConfigurationTest` |
| **Status** | ✅ |

#### 1.2.2. TC-SEC-02: Security Configuration – Protected Endpoints

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-SEC-02 |
| **Package** | `security/config/` |
| **Class Under Test** | `SecurityConfiguration` |
| **Type** | Integration |
| **Precondition** | Unauthenticated request |
| **Input** | GET `/cart`, `/profile`, `/admin/**` |
| **Expected Result** | HTTP 3xx redirect to `/login` |
| **Implemented By** | `SecurityConfigurationTest`, `LoginTest.cart_redirectsIfNotLoggedIn` |
| **Status** | ✅ |

#### 1.2.3. TC-SEC-03: Security Configuration – Admin Role Enforcement

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-SEC-03 |
| **Package** | `security/config/` |
| **Class Under Test** | `SecurityConfiguration` |
| **Type** | Integration |
| **Precondition** | User authenticated with `ROLE_USER` (not admin) |
| **Input** | GET `/admin/dashboard` |
| **Expected Result** | HTTP 403 Forbidden or redirect |
| **Implemented By** | `AdminIntegrationTest.nonAdmin_cannotAccessAdminPages` |
| **Status** | ✅ |

#### 1.2.4. TC-SEC-04: Login Flow – Success

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-SEC-04 |
| **Package** | `common/service/`, `security/config/` |
| **Class Under Test** | `LoginController`, `CustomDetailsService`, `SecurityConfiguration` |
| **Type** | System / Integration |
| **Precondition** | User registered with encoded password |
| **Steps** | 1. POST `/login` with valid credentials |
| **Expected Result** | HTTP 3xx redirect to `/` |
| **Implemented By** | `LoginTest.login_success` |
| **Status** | ✅ |

#### 1.2.5. TC-SEC-05: Password Encoder Hashing

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-SEC-05 |
| **Package** | `security/config/` |
| **Class Under Test** | `BCryptPasswordEncoder` |
| **Type** | Unit |
| **Precondition** | None |
| **Input** | `encode("password123")`, `matches("password123", encoded)` |
| **Expected Result** | Encoded ≠ plaintext; `matches()` returns true |
| **Implemented By** | `LoginTest.passwordEncoder_hashesCorrectly` |
| **Status** | ✅ |

---

### 1.3. Package: inventory/ (Books, Shops, Merchants)

#### 1.3.1. TC-INV-01: Book Domain Model

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-INV-01 |
| **Package** | `inventory/model/` |
| **Class Under Test** | `Book` |
| **Type** | Unit |
| **Precondition** | None |
| **Input** | Constructor, getters, setters |
| **Expected Result** | All fields correctly set and retrievable |
| **Implemented By** | `BookTest` |
| **Status** | ✅ |

#### 1.3.2. TC-INV-02: Merchant Domain Model

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-INV-02 |
| **Package** | `inventory/model/` |
| **Class Under Test** | `Merchant` |
| **Type** | Unit |
| **Precondition** | None |
| **Input** | Constructor, getters, setters |
| **Expected Result** | All fields correctly set and retrievable |
| **Implemented By** | `MerchantTest` |
| **Status** | ✅ |

#### 1.3.3. TC-INV-03: Shop Domain Model

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-INV-03 |
| **Package** | `inventory/model/` |
| **Class Under Test** | `Shop` |
| **Type** | Unit |
| **Precondition** | None |
| **Input** | Constructor, getters, setters |
| **Expected Result** | All fields correctly set and retrievable |
| **Implemented By** | `ShopTest` (if exists) |
| **Status** | ⬜ |

#### 1.3.4. TC-INV-04: Book Service CRUD

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-INV-04 |
| **Package** | `inventory/service/` |
| **Class Under Test** | `BookService` |
| **Type** | Unit |
| **Precondition** | `BookRepository` mocked |
| **Input** | `findAll()`, `findById()`, `save()`, `deleteById()`, `searchBooks()` |
| **Expected Result** | Delegates to repository; search filters by title/author |
| **Implemented By** | `BookServiceTest` |
| **Status** | ✅ |

#### 1.3.5. TC-INV-05: Merchant Service CRUD

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-INV-05 |
| **Package** | `inventory/service/` |
| **Class Under Test** | `MerchantService` |
| **Type** | Unit |
| **Precondition** | `MerchantRepository` mocked |
| **Input** | `findAll()`, `findById()`, `save()`, `deleteById()` |
| **Expected Result** | Delegates to repository |
| **Implemented By** | `MerchantServiceTest` |
| **Status** | ✅ |

#### 1.3.6. TC-INV-06: Shop Service CRUD

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-INV-06 |
| **Package** | `inventory/service/` |
| **Class Under Test** | `ShopService` |
| **Type** | Unit |
| **Precondition** | `ShopRepository` mocked |
| **Input** | `findAll()`, `findById()`, `save()`, `deleteById()` |
| **Expected Result** | Delegates to repository |
| **Implemented By** | `ShopServiceTest` |
| **Status** | ✅ |

#### 1.3.7. TC-INV-07: Shop Controller – Browse & Search

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-INV-07 |
| **Package** | `inventory/controller/` |
| **Class Under Test** | `ShopController` |
| **Type** | Integration |
| **Precondition** | Full Spring context, test data loaded |
| **Input** | GET `/shop`, GET `/shop?search=...`, GET `/shop?category=...` |
| **Expected Result** | Books displayed; filters applied correctly |
| **Implemented By** | `ShopControllerTest` |
| **Status** | ✅ |

#### 1.3.8. TC-INV-08: Admin Book Management

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-INV-08 |
| **Package** | `inventory/controller/` |
| **Class Under Test** | `AdminBookController` |
| **Type** | System / Integration |
| **Precondition** | Admin authenticated |
| **Steps** | 1. GET `/admin/books` 2. POST `/admin/books` with valid book data |
| **Expected Result** | Book list displayed; new book created and redirect to list |
| **Implemented By** | `AdminIntegrationTest.admin_canViewBookList`, `AdminIntegrationTest.admin_canCreateBook` |
| **Status** | ✅ |

---

### 1.4. Package: pos/ (Cart, Order, Payment, Review)

#### 1.4.1. TC-POS-01: Cart Service Operations

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-POS-01 |
| **Package** | `pos/service/` |
| **Class Under Test** | `CartService` |
| **Type** | Unit |
| **Precondition** | Repositories mocked |
| **Input** | `getOrCreateCart()`, `addToCart()`, `removeFromCart()`, `updateQuantity()`, `clearCart()`, `getCartTotal()` |
| **Expected Result** | Cart created/retrieved; items added/removed; quantities updated; total calculated correctly |
| **Implemented By** | `CartServiceTest` |
| **Status** | ✅ |

**Boundary Values for Cart Total:**

| Scenario | Subtotal | Notes |
|----------|----------|-------|
| Empty cart | $0.00 | No items |
| Single item $10 × 2 | $20.00 | Basic calculation |
| Multiple items | Sum of (price × qty) | Aggregation |

#### 1.4.2. TC-POS-02: Order Service Operations

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-POS-02 |
| **Package** | `pos/service/` |
| **Class Under Test** | `OrderService` |
| **Type** | Unit |
| **Precondition** | Repositories mocked |
| **Input** | `createOrderFromCart()`, `getOrdersForCustomer()`, `getOrderById()`, `updateOrderStatus()` |
| **Expected Result** | Order created from cart items; orders retrieved by customer; status updated |
| **Implemented By** | `OrderServiceTest` |
| **Status** | ✅ |

#### 1.4.3. TC-POS-03: Payment Service Validation

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-POS-03 |
| **Package** | `pos/service/` |
| **Class Under Test** | `PaymentService` |
| **Type** | Unit |
| **Precondition** | None |
| **Input** | `validateCard()`, `processPayment()` |
| **Expected Result** | Valid cards accepted; invalid cards rejected; payment processed for valid orders |
| **Implemented By** | `PaymentServiceTest` |
| **Status** | ✅ |

**Luhn Algorithm Test Cases (if implemented):**

| Card Number | Valid? | Notes |
|-------------|--------|-------|
| 4532015112830366 | ✅ | Valid test Visa |
| 1234567890123456 | ❌ | Fails Luhn check |

#### 1.4.4. TC-POS-04: Review Service Operations

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-POS-04 |
| **Package** | `pos/service/` |
| **Class Under Test** | `ReviewService` |
| **Type** | Unit |
| **Precondition** | Repositories mocked |
| **Input** | `addReview()`, `getReviewsForBook()`, `getAverageRating()` |
| **Expected Result** | Review saved; reviews retrieved by book; average calculated |
| **Implemented By** | `ReviewServiceTest` |
| **Status** | ✅ |

**Boundary Values for Review Rating:**

| Rating | Valid? | Notes |
|--------|--------|-------|
| 0 | ❌ | Below minimum |
| 1 | ✅ | Minimum valid |
| 5 | ✅ | Maximum valid |
| 6 | ❌ | Above maximum |

#### 1.4.5. TC-POS-05: Cart Endpoints – Web Flow

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-POS-05 |
| **Package** | `pos/controller/` |
| **Class Under Test** | `CartController` (via `ShopController`) |
| **Type** | Integration |
| **Precondition** | User authenticated |
| **Steps** | 1. GET `/cart` 2. POST add item 3. POST update quantity 4. POST remove item |
| **Expected Result** | Cart displayed; items managed correctly |
| **Implemented By** | `ShopControllerTest`, `LoginTest.cart_redirectsIfNotLoggedIn` |
| **Status** | ✅ |

---

### 1.5. Admin Flows (Cross-Package)

#### 1.5.1. TC-ADM-01: Admin Login & Dashboard Access

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-ADM-01 |
| **Packages** | `security/`, `common/controller/` |
| **Type** | System / Integration |
| **Precondition** | Admin user in database |
| **Steps** | 1. POST `/login` with admin credentials 2. GET `/admin` |
| **Expected Result** | Login redirects to `/`; admin dashboard accessible |
| **Implemented By** | `AdminIntegrationTest.admin_canLogin`, `AdminIntegrationTest.admin_canAccessDashboard` |
| **Status** | ✅ |

#### 1.5.2. TC-ADM-02: Admin Customer Management

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-ADM-02 |
| **Packages** | `common/controller/` |
| **Type** | System / Integration |
| **Precondition** | Admin authenticated |
| **Steps** | 1. GET `/admin/customers` 2. POST `/admin/customers` with valid customer data |
| **Expected Result** | Customer list displayed; new customer created |
| **Implemented By** | `AdminIntegrationTest.admin_canViewCustomerList`, `AdminIntegrationTest.admin_canCreateCustomer` |
| **Status** | ✅ |

---

### 1.6. End-to-End / System Tests

#### 1.6.1. TC-SYS-01: Application Context Loads (Smoke Test)

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-SYS-01 |
| **Packages** | All |
| **Type** | System / Smoke |
| **Precondition** | Maven build successful |
| **Steps** | 1. Run `mvn test -Dtest="OnlineBookStoreApplicationTests"` |
| **Expected Result** | Spring Boot context starts successfully; all beans wired |
| **Implemented By** | `OnlineBookStoreApplicationTests.contextLoads` |
| **Status** | ✅ |

#### 1.6.2. TC-E2E-01: Complete Purchase Flow

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-E2E-01 |
| **Packages** | `security/`, `inventory/`, `pos/` |
| **Type** | System |
| **Precondition** | Application running, test data loaded |
| **Steps** | 1. Register (POST `/register`) 2. Login (POST `/login`) 3. Browse shop (GET `/shop`) 4. Add to cart (POST `/cart/add`) 5. View cart (GET `/cart`) 6. Checkout (POST `/checkout`) 7. Confirm order |
| **Expected Result** | Order created, confirmation displayed |
| **Implemented By** | Manual / Future E2E test class |
| **Status** | ⬜ |

#### 1.6.3. TC-E2E-02: User Review Submission Flow

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-E2E-02 |
| **Packages** | `security/`, `pos/` |
| **Type** | System |
| **Precondition** | User completed purchase |
| **Steps** | 1. Login 2. Navigate to purchased book 3. Submit review 4. Verify review appears |
| **Expected Result** | Review saved and displayed on book page |
| **Implemented By** | Manual / Future E2E test class |
| **Status** | ⬜ |

---

## 2. Test Data Requirements

### 2.1. Security / Common Test Data

```java
// Customers
Customer testUser = new Customer();
testUser.setEmail("test@example.com");
testUser.setUsername("TestUser");
testUser.setPassword(encoder.encode("password123"));
testUser.setFirstName("Test");
testUser.setLastName("User");
testUser.setPhone("1234567890");

Customer adminUser = new Customer();
adminUser.setEmail("admin@example.com");
adminUser.setUsername("admin");
adminUser.setPassword(encoder.encode("adminpass"));
adminUser.setRole("ADMIN");
adminUser.setFirstName("Admin");
adminUser.setLastName("User");
```

### 2.2. Inventory Test Data

```java
// Books
Book book1 = new Book();
book1.setTitle("Clean Code");
book1.setAuthor("Robert Martin");
book1.setCategory("Programming");
book1.setPrice(new BigDecimal("45.99"));
book1.setStock(50);

Book book2 = new Book();
book2.setTitle("Design Patterns");
book2.setAuthor("Gang of Four");
book2.setCategory("Programming");
book2.setPrice(new BigDecimal("49.99"));
book2.setStock(0); // Out of stock
```

### 2.3. POS Test Data

```java
// Cart scenario
Cart cart = new Cart();
cart.setCustomer(testUser);
cart.setActive(true);

CartItem item1 = new CartItem();
item1.setBook(book1);
item1.setQuantity(2);  // $45.99 × 2 = $91.98

// Order scenario
Order order = new Order();
order.setCustomer(testUser);
order.setStatus("PENDING");
order.setTotalAmount(new BigDecimal("91.98"));
```

---

## 3. Test Procedures

### 3.1. Unit Tests

```bash
# All unit tests
mvn clean test

# By package
mvn test -Dtest="com.bookstore.common.model.*Test"
mvn test -Dtest="com.bookstore.common.service.*Test"
mvn test -Dtest="com.bookstore.common.controller.*Test"
mvn test -Dtest="com.bookstore.pos.service.*Test"
mvn test -Dtest="com.bookstore.inventory.service.*Test"
```

### 3.2. Integration Tests

```bash
# All integration tests (classes ending in IT or IntegrationTest)
mvn clean verify

# Specific integration tests
mvn verify -Dtest="*IT"
mvn verify -Dtest="*IntegrationTest"

# By package
mvn verify -Dtest="com.bookstore.common.repository.*IT"
mvn verify -Dtest="com.bookstore.common.service.LoginTest"
mvn verify -Dtest="com.bookstore.common.controller.AdminIntegrationTest"
```

### 3.3. System / E2E Tests

```bash
# System smoke test
mvn test -Dtest="OnlineBookStoreApplicationTests"

# Full verify (includes all test types)
mvn clean verify
```

### 3.4. Coverage Report

```bash
mvn clean verify jacoco:report
# Open: target/site/jacoco/index.html
```

---

## 4. Test Summary by Package

| Package | Test Cases | Unit | Integration | System | Coverage Target |
|---------|------------|------|-------------|--------|-----------------|
| `common/` | 13 | 9 | 4 | — | ≥ 80% |
| `security/` | 5 | 1 | 4 | — | ≥ 80% |
| `inventory/` | 8 | 5 | 2 | 1 | ≥ 80% |
| `pos/` | 5 | 4 | 1 | — | ≥ 80% |
| `admin/` | 2 | — | 2 | — | ≥ 80% |
| `E2E/System` | 3 | — | — | 3 | N/A |
| **Total** | **36** | **19** | **13** | **4** | **≥ 70%** |

---

## 5. Test Class to Test Case Mapping

| Test Class | Test Cases Covered | Type |
|------------|-------------------|------|
| `CustomerTest` | TC-COM-01 | Unit |
| `AddressTest` | TC-COM-02 | Unit |
| `PasswordResetTokenTest` | TC-COM-03 | Unit |
| `CustomerServiceTest` | TC-COM-04 | Unit |
| `AddressServiceTest` | TC-COM-05 | Unit |
| `LoginServiceTest` | TC-COM-06 | Unit |
| `CustomerRepositoryIT` | TC-COM-07 | Integration |
| `AddressRepositoryIT` | TC-COM-08 | Integration |
| `LoginControllerTest` | TC-COM-09, TC-COM-10 | Unit |
| `ProfileControllerTest` | TC-COM-11 | Unit |
| `ProfileControllerIT` | TC-COM-12 | Integration |
| `CustomerControllerTest` | TC-COM-13 | Unit |
| `SecurityConfigurationTest` | TC-SEC-01, TC-SEC-02 | Integration |
| `LoginTest` | TC-SEC-02, TC-SEC-04, TC-SEC-05 | Integration |
| `AdminIntegrationTest` | TC-SEC-03, TC-ADM-01, TC-ADM-02, TC-INV-08 | Integration |
| `BookTest` | TC-INV-01 | Unit |
| `MerchantTest` | TC-INV-02 | Unit |
| `BookServiceTest` | TC-INV-04 | Unit |
| `MerchantServiceTest` | TC-INV-05 | Unit |
| `ShopServiceTest` | TC-INV-06 | Unit |
| `ShopControllerTest` | TC-INV-07, TC-POS-05 | Integration |
| `CartServiceTest` | TC-POS-01 | Unit |
| `OrderServiceTest` | TC-POS-02 | Unit |
| `PaymentServiceTest` | TC-POS-03 | Unit |
| `ReviewServiceTest` | TC-POS-04 | Unit |
| `OnlineBookStoreApplicationTests` | TC-SYS-01 | System |

---

## 6. Status Legend

| Symbol | Meaning |
|--------|---------|
| ⬜ | Not Started |
| 🟡 | In Progress |
| ✅ | Pass |
| ❌ | Fail |
| ⏭️ | Skipped |

---

## 7. UI Updates

### 7.1. Out-of-Stock Button Disabling (2025-12-01)

**Files Updated:**
- `shop.html` – Main shop listing page
- `book-details.html` – Book detail page

**Changes:**
- Added `th:disabled="${b.stock == 0}"` to all "Add to Cart" buttons
- Added `th:classappend="${b.stock == 0} ? 'disabled' : ''"` for CSS styling
- Added CSS rule for disabled button styling:
  ```css
  button:disabled,
  button.disabled {
      opacity: 0.5;
      cursor: not-allowed;
      background-color: #ccc !important;
  }
  ```

**User Impact:**
- Books with 0 stock now display disabled "Add to Cart" buttons
- Buttons are grayed out and cannot be clicked
- Prevents cart additions for out-of-stock items
- Consistent UX across shop and detail pages

**Related Test Cases:**
- TC-INV-07: Shop Controller validates stock filtering
- TC-POS-05: Cart endpoints verify cart operations

---

## 8. References

- [ISO/IEC/IEEE 29119-3:2021 on IEEE](https://standards.ieee.org/standard/29119-3-2021.html) – Test Documentation
- [IEEE 1012-2024 on IEEE SA](https://standards.ieee.org/ieee/1012/5609/) – Verification and Validation (V&V)
- [ISTQB Foundation Level Syllabus v4.0.1 (2024)](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf)
- [Thymeleaf Documentation](https://www.thymeleaf.org/doc/tutorials/3.1/usingthymeleaf.html) – Template Engine
- [Bootstrap 5.3.3 Documentation](https://getbootstrap.com/docs/5.3/) – UI Framework