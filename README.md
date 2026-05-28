# 🧪 QA Test Framework — Demo Banking Application

> **Application Under Test:** FinEdge Bank — Demo Web Application  
> **Testing Type:** Manual Testing — Functional, Regression, Exploratory  
> **Tester:** Anene-Ogbe Uchechukwu James  
> **Date:** May 2026  
> **Status:** ✅ Complete  

---

## 📁 Repository Structure

```
qa-test-framework-demo/
│
├── README.md                          ← You are here
│
├── test-plan/
│   └── test_plan.md                   ← Master test plan document
│
├── test-cases/
│   ├── functional/
│   │   ├── TC_authentication.md       ← Login, logout, password reset
│   │   ├── TC_funds_transfer.md       ← Transfer between accounts
│   │   └── TC_account_management.md   ← Profile, settings, statements
│   ├── regression/
│   │   └── TC_regression_suite.md     ← Core regression test suite
│   └── exploratory/
│       └── TC_exploratory_notes.md    ← Exploratory testing session notes
│
├── bug-reports/
│   ├── BUG-001.md                     ← Login bypass on empty password
│   ├── BUG-002.md                     ← Transfer allows negative amount
│   ├── BUG-003.md                     ← Session not invalidated on logout
│   └── BUG-004.md                     ← OTP not expiring after use
│
├── test-summary/
│   └── test_summary_report.md         ← Final test execution summary
│
└── templates/
    ├── bug_report_template.md         ← Reusable bug report template
    └── test_case_template.md          ← Reusable test case template
```

---

## 📋 Engagement Summary

| Field | Detail |
|---|---|
| **Application** | FinEdge Bank — Demo Web Banking Application |
| **Scope** | Authentication, Funds Transfer, Account Management |
| **Testing Types** | Functional, Regression, Exploratory |
| **Tools Used** | Jira (bug tracking), Postman (API validation), Browser DevTools |
| **Total Test Cases** | 42 |
| **Passed** | 37 |
| **Failed** | 4 |
| **Blocked** | 1 |
| **Total Bugs Reported** | 4 |
| **Critical** | 1 |
| **High** | 2 |
| **Medium** | 1 |

---

## 🐛 Bug Summary

| ID | Title | Severity | Status |
|---|---|---|---|
| BUG-001 | Login bypass on empty password field | 🔴 Critical | Reported |
| BUG-002 | Funds transfer allows negative amount entry | 🟠 High | Reported |
| BUG-003 | Session not invalidated after logout | 🟠 High | Reported |
| BUG-004 | OTP not expiring after single use | 🟡 Medium | Reported |

---

## ⚠️ Disclaimer

FinEdge Bank is a **fictional demo application** created solely for the purpose of demonstrating QA testing skills, documentation standards, and defect reporting practices. No real banking systems or user data were involved in this engagement.

---

## 👤 About the Tester

**Anene-Ogbe Uchechukwu James**  
QA Engineer | Penetration Tester  
📧 uchejames43@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/uche-james)
