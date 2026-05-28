# Test Plan — FinEdge Bank Demo Application

| | |
|---|---|
| **Document Title** | Master Test Plan |
| **Application** | FinEdge Bank — Demo Web Banking Application |
| **Prepared By** | Anene-Ogbe Uchechukwu James |
| **Date** | May 2026 |
| **Version** | 1.0 |

---

## Table of Contents
1. [Introduction](#1-introduction)
2. [Scope](#2-scope)
3. [Test Objectives](#3-test-objectives)
4. [Test Strategy](#4-test-strategy)
5. [Test Environment](#5-test-environment)
6. [Entry & Exit Criteria](#6-entry--exit-criteria)
7. [Test Schedule](#7-test-schedule)
8. [Roles & Responsibilities](#8-roles--responsibilities)
9. [Risk & Mitigation](#9-risk--mitigation)
10. [Deliverables](#10-deliverables)

---

## 1. Introduction

This test plan defines the strategy, scope, objectives, and approach for manual quality assurance testing of the **FinEdge Bank Demo Web Application** — a fictional banking platform used to demonstrate real-world QA testing practices.

The application provides core retail banking functionality including user authentication, funds transfer, account management, and transaction history.

---

## 2. Scope

### In Scope
| Module | Features Covered |
|---|---|
| **Authentication** | Login, logout, password reset, OTP verification, session management |
| **Funds Transfer** | Internal transfer, beneficiary management, transfer limits, confirmation flow |
| **Account Management** | Profile update, statement download, account settings, notification preferences |

### Out of Scope
- Backend infrastructure and database testing
- Performance and load testing
- Third-party payment gateway integrations
- Mobile application (web only)

---

## 3. Test Objectives

- Verify that all in-scope features function correctly per requirements
- Identify and document defects with clear reproduction steps and severity ratings
- Validate input field behaviour — boundary values, negative inputs, special characters
- Confirm correct error handling and user feedback messages
- Verify session management and authentication security controls
- Ensure consistent behaviour across supported browsers (Chrome, Firefox, Edge)

---

## 4. Test Strategy

### Testing Types

| Type | Description | Coverage |
|---|---|---|
| **Functional Testing** | Verify features work as specified | All in-scope modules |
| **Negative Testing** | Test invalid inputs and edge cases | All input fields |
| **Boundary Value Analysis** | Test at minimum, maximum, and boundary values | Transfer amounts, field limits |
| **Regression Testing** | Re-test core flows after defect fixes | Authentication, Transfer |
| **Exploratory Testing** | Unscripted testing to discover unexpected behaviour | All modules |
| **Cross-browser Testing** | Verify consistent rendering and behaviour | Chrome, Firefox, Edge |

### Test Design Technique
- **Equivalence Partitioning** — group inputs into valid and invalid classes
- **Boundary Value Analysis** — test at edges of acceptable input ranges
- **Decision Table Testing** — map combinations of inputs to expected outputs
- **Error Guessing** — apply experience to target likely defect areas

---

## 5. Test Environment

| Item | Detail |
|---|---|
| **Application URL** | Demo environment (local/staging) |
| **Browsers** | Chrome (latest), Firefox (latest), Microsoft Edge (latest) |
| **OS** | Windows 10/11 |
| **Test Data** | Predefined demo accounts with known balances |
| **Bug Tracking** | Jira |
| **API Testing** | Postman |
| **Screen Capture** | Snipping Tool / ShareX |

---

## 6. Entry & Exit Criteria

### Entry Criteria (testing begins when):
- Test environment is stable and accessible
- Test data (demo accounts) is set up and verified
- Requirements documentation is reviewed and signed off
- Test cases are written and peer-reviewed

### Exit Criteria (testing is complete when):
- All planned test cases have been executed
- All Critical and High severity bugs are resolved and re-tested
- Test summary report has been produced and shared
- No open blockers remain

---

## 7. Test Schedule

| Phase | Activity | Duration |
|---|---|---|
| Week 1 | Test planning, test case design | 3 days |
| Week 1–2 | Functional test execution | 5 days |
| Week 2 | Bug reporting and regression testing | 3 days |
| Week 2 | Exploratory testing | 2 days |
| Week 2 | Test summary report | 1 day |

---

## 8. Roles & Responsibilities

| Role | Name | Responsibility |
|---|---|---|
| QA Engineer | Anene-Ogbe Uchechukwu James | Test planning, execution, bug reporting, reporting |
| Developer | Dev Team | Bug fixes, build deployment |
| Product Owner | — | Requirements sign-off, UAT |

---

## 9. Risk & Mitigation

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Test environment instability | Medium | High | Maintain backup test data; coordinate with dev team |
| Incomplete requirements | Medium | High | Raise clarification queries early; document assumptions |
| Time constraints | Low | Medium | Prioritise Critical and High severity test cases first |
| New builds during testing | Medium | Medium | Re-run smoke tests after each new build deployment |

---

## 10. Deliverables

| Deliverable | Description |
|---|---|
| Test Plan | This document |
| Test Cases | Functional, regression, and exploratory test cases |
| Bug Reports | Individual defect reports per finding (Jira format) |
| Test Summary Report | Final execution results and sign-off recommendation |
