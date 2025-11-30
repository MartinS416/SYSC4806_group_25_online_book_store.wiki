# SYSC4806 Group 25 – Online Bookstore
**Version**: `3.1`  
**Date**: `2025-11-30 ` 
**Standards**: IEEE 1012-2024, ISO/IEC/IEEE 29119-3:2021, ISTQB CTFL v4.0  
**Architecture**: Package-based MVC (security/, pos/, inventory/, common/)

---

# 1. V&V Scope & Objectives
## 1.1. Objectives
- **Verification**: Ensure each package is built correctly (conforms to design specifications)
- **Validation**: Ensure system meets requirements end-to-end (cross-package flows)

Per IEEE 1012-2024, V&V determines conformance to activity requirements and fitness for use.

## 1.2. V&V Scope by Package
### 1.2.1. Security Package
- User registration, password validation, email uniqueness
- Login/logout, session handling
- Role-based access control
- **Test Path**: `src/test/java/com/bookstore/security/`

### 1.2.2. Inventory Package
- Book search, filtering, inventory CRUD
- Stock availability and display logic
- Admin operations
- **Test Path**: `src/test/java/com/bookstore/inventory/`

### 1.2.3. POS Package (Point-of-Sale)
- Cart management (add, remove, clear)
- Order creation and persistence
- Price calculations (subtotal, tax, discounts)
- Payment validation and processing
- Review submission and ratings
- Stock decrement on order
- **Test Path**: `src/test/java/com/bookstore/pos/`

### 1.2.4. Common Package
- Shared exceptions (ResourceNotFoundException, InvalidInputException, etc.)
- DTOs (serialization, validation)
- Utility functions
- **Test Path**: `src/test/java/com/bookstore/common/`

## 1.3. Exclusions
- Third-party APIs (payment gateways are mocked)
- Performance testing
- Security/penetration testing

---

# 2. V&V Activities & Methods
## 2.1 Verification Activities (Process Correctness)
Per ISO/IEC/IEEE 29119-3:2021, verification confirms software conforms to specifications.

### 2.1.1. Static Review
- [ ] Code review for all test classes (peer review required)
- [ ] Traceability matrix peer review
- [ ] Test documentation review (this document)
- **Responsibility**: QA Lead + Project Lead
- **Evidence**: Pull request approvals, review comments

### 2.1.2. Unit Testing
- [ ] All unit tests execute without failure
- [ ] Code coverage ≥ 80% for core logic (validators, services)
- [ ] Mocking used appropriately (no external dependencies)
- **Responsibility**: Developers
- **Evidence**: JaCoCo coverage report, test execution logs

### 2.1.3. Integration Testing
- [ ] Service-repository interactions validated
- [ ] Database transactions roll back correctly (`@Transactional`)
- [ ] Code coverage ≥ 70% for service layer
- **Responsibility**: Developers
- **Evidence**: Test execution logs, coverage reports

---

## 2.2 Validation Activities (Requirements Correctness)
Per IEEE 1012-2024, validation confirms software satisfies intended use and user needs.

### 2.2.1. System/E2E Testing
- [ ] Complete user workflows execute end-to-end
- [ ] User registration → Login → Search → Checkout → Payment flow succeeds
- [ ] Error handling and edge cases managed gracefully
- **Responsibility**: QA Lead + Developers
- **Evidence**: Test execution logs, screenshots/video recordings

### 2.2.2. Acceptance Criteria Testing
- [ ] Each requirement met with passing test
- [ ] Traceability matrix 100% covered (all requirements have ≥1 test)
- [ ] Manual acceptance by stakeholder (course instructor)
- **Responsibility**: QA Lead
- **Evidence**: Traceability matrix, sign-off sheet

---

# 3. Traceability Matrix (Package-Based)
## 3.1. Requirements → Test Coverage

| Req ID | Package | Feature | Test ID | Test Type | Owner | Status |
|--------|---------|---------|---------|-----------|-------|--------|
| **Security Package** ||||||||
| REQ-SEC-01 | security/model | User entity, constraints | TC-SEC-01 | Unit | Dev | ⬜ |
| REQ-SEC-02 | security/service | Password validation | TC-SEC-02 | Unit | Dev | ⬜ |
| REQ-SEC-03 | security/service | Email uniqueness | TC-SEC-03 | Unit | Dev | ⬜ |
| REQ-SEC-04 | security/repository | User persistence | TC-SEC-04 | Integration | Dev | ⬜ |
| REQ-SEC-05 | security/controller | Registration endpoint | TC-SEC-05 | System | Dev | ⬜ |
| REQ-SEC-06 | security/controller | Login/logout endpoints | TC-SEC-06 | System | Dev | ⬜ |
| **Inventory Package** ||||||||
| REQ-INV-01 | inventory/model | Book entity, constraints | TC-INV-01 | Unit | Dev | ⬜ |
| REQ-INV-02 | inventory/service | Book search logic | TC-INV-02 | Unit | Dev | ⬜ |
| REQ-INV-03 | inventory/service | Stock availability | TC-INV-03 | Unit | Dev | ⬜ |
| REQ-INV-04 | inventory/repository | Search queries | TC-INV-04 | Integration | Dev | ⬜ |
| REQ-INV-05 | inventory/controller | Search endpoint | TC-INV-05 | System | Dev | ⬜ |
| REQ-INV-06 | inventory/controller | Admin CRUD endpoints | TC-INV-06 | System | Dev | ⬜ |
| **POS Package** ||||||||
| REQ-POS-01 | pos/model | Cart, Order, Review entities | TC-POS-01 | Unit | Dev | ⬜ |
| REQ-POS-02 | pos/service | Cart operations (add/remove) | TC-POS-02 | Unit | Dev | ⬜ |
| REQ-POS-03 | pos/service | Price calculation | TC-POS-03 | Unit | Dev | ⬜ |
| REQ-POS-04 | pos/service | Payment validation (Luhn) | TC-POS-04 | Unit | Dev | ⬜ |
| REQ-POS-05 | pos/service | Review validation | TC-POS-05 | Unit | Dev | ⬜ |
| REQ-POS-06 | pos/repository | Order persistence | TC-POS-06 | Integration | Dev | ⬜ |
| REQ-POS-07 | pos/repository | Review persistence | TC-POS-07 | Integration | Dev | ⬜ |
| REQ-POS-08 | pos/controller | Cart endpoints | TC-POS-08 | System | Dev | ⬜ |
| REQ-POS-09 | pos/controller | Checkout endpoint | TC-POS-09 | System | Dev | ⬜ |
| REQ-POS-10 | pos/controller | Review endpoints | TC-POS-10 | System | Dev | ⬜ |
| **Common Package** ||||||||
| REQ-COM-01 | common/exception | Custom exception handling | TC-COM-01 | Unit | Dev | ⬜ |
| REQ-COM-02 | common/dto | DTO validation & serialization | TC-COM-02 | Unit | Dev | ⬜ |
| **End-to-End** ||||||||
| REQ-E2E-01 | security/pos/inventory | Checkout flow (register → search → cart → pay) | TC-E2E-01 | System | QA | ⬜ |
| REQ-E2E-02 | security/pos | User registration & review submission | TC-E2E-02 | System | QA | ⬜ |

**Coverage Target**: 100% of requirements mapped to ≥1 test

Per IEEE 1012-2024, traceability ensures all requirements are addressed by V&V activities.

---

# 4. Defect Management Process
## 4.1. Discovery & Logging
Test fails → Developer logs defect in GitHub Issues with:
 - Title: `[BUG] Feature_Name – Brief Description`
 - Description: Test case ID, expected vs. actual, stack trace
 - Priority: P0 (critical), P1 (high), P2 (medium), P3 (low)
 - Labels: `bug`, `test-related`, `domain-name`

## 4.2. Triage & Assignment
- QA Lead triages within 24 hours
- Assigns to responsible developer
- Severity: Critical defects must be fixed before merge

## 4.3. Resolution
- Developer creates fix branch, commits, links to issue
- Test must pass after fix
- Code review required before merge
- Close issue when merged to main

## 4.4. Tracking
- Maintain defect log (GitHub Issues)
- Count: # of P0/P1 defects resolved
- Final report includes defect summary

---

# 5. Coverage Analysis & Reporting
## 5.1. Code Coverage Metrics (JaCoCo)

| Metric | Target | Tool |
|--------|--------|------|
| Line Coverage | ≥ 70% overall | JaCoCo |
| Unit Test Layer | ≥ 80% | JaCoCo |
| Integration Layer | ≥ 70% | JaCoCo |
| Branch Coverage | ≥ 60% (if measured) | JaCoCo |

## 5.2. Test Execution Summary

| Test Level | # of Tests | # Passed | # Failed | Pass Rate | Coverage |
|-----------|-----------|---------|---------|-----------|----------|
| Unit | 0 | 0 | 0 | 0% | 0% |
| Integration | 0 | 0 | 0 | 0% | 0% |
| System | 0 | 0 | 0 | 0% | N/A |
| **Total** | **0** | **0** | **0** | **0%** | **0%** |

_(To be updated during execution)_

## 5.3. Test Metrics & KPIs (ISTQB CTFL v4.0)

- **Defect Density**: Defects per 1,000 lines of code (KLOC)
- **Test Coverage**: Percentage of code exercised by tests
- **Test Execution Rate**: % of planned tests executed
- **Defect Resolution Rate**: % of discovered defects fixed
- **Quality Gate Status**: Pass/Fail against thresholds

---

# 6. V&V Compliance Statement
This Verification and Validation plan ensures the SYSC4806 Online Bookstore system:

✅ **Complies with IEEE 1012-2024** – System, Software, and Hardware Verification and Validation standard by:
- Defining clear V&V scope and objectives
- Specifying verification (building right) and validation (right product) activities
- Establishing traceability from requirements to tests to results
- Implementing independence in test review and approval
- Addressing integrity levels and risk-informed approach

✅ **Complies with ISO/IEC/IEEE 29119-3:2021** – Software Testing standard by:
- Following defined test processes (planning, design, execution, evaluation)
- Using three distinct test levels (unit, integration, system)
- Applying recognized test design techniques (EP, BVA, state transitions)
- Maintaining comprehensive test documentation
- Organizing by test level rather than sub-process

✅ **Follows ISTQB CTFL v4.0** practices for:
- Test level objectives and exit criteria
- Test design techniques
- Test management and tools
- Quality metrics and reporting
- Collaborative team approach

---

## 7. V&V Responsibilities

| Role | Activity | Deliverable |
|------|----------|-------------|
| **Developers** | Unit/Integration testing, code review | Test code, passing tests |
| **QA Lead** | System testing, defect triage, reporting | Test execution logs, V&V report |
| **Project Lead** | Risk management, stakeholder communication | Risk register, status updates |
| **Course Instructor** | Final validation, acceptance sign-off | Grade/approval |

---

## 8. V&V Schedule

| Phase | Timeline | Deliverable |
|-------|----------|-------------|
| Unit Testing | Days 3–4 | Unit test suite, ≥80% coverage report |
| Integration Testing | Days 5–6 | Integration test suite, ≥70% coverage report |
| System Testing | Day 7 | E2E test results, traceability verification |
| Defect Resolution | Day 7 | Defect closure, P0/P1 resolution |
| Final V&V Report | Day 8 | Coverage summary, compliance statement, sign-off |

---

## 9. Approval & Sign-Off

| Name | Role | Signature | Date |
|------|------|-----------|------|
| [@TheRNB](https://github.com/TheRNB) | QA Lead | | |
| [@esfandia](https://github.com/esfandia) | Course Instructor | | |

---

## 10. References & Standards
- [IEEE 1012-2024](https://standards.ieee.org/ieee/1012/5609/): System, Software, and Hardware Verification and Validation
- [ISO/IEC/IEEE 29119-3:2021](https://standards.ieee.org/standard/29119-3-2021.html): Test Documentation
- [ISO/IEC/IEEE 29119-2:2021](https://standards.ieee.org/standard/29119-2-2021.html): Test Processes and Levels
- [ISTQB CTFL v4.0](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf): Certified Tester Foundation Level Syllabus
- [GitHub Issues Best Practices](https://guides.github.com/features/issues/)
- [JaCoCo Coverage Reports](https://www.eclemma.org/jacoco/trunk/doc/integrations.html)