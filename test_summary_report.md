# Test Summary Report — FinEdge Bank Demo Application

| | |
|---|---|
| **Document Title** | Test Summary Report |
| **Application** | FinEdge Bank — Demo Web Banking Application |
| **Prepared By** | Anene-Ogbe Uchechukwu James |
| **Date** | May 2026 |
| **Build Tested** | v1.0.0 → v1.0.1 |
| **Version** | 1.0 — Final |

---

## 1. Executive Summary

Manual QA testing was conducted on the FinEdge Bank demo web application across three modules: **Authentication**, **Funds Transfer**, and **Account Management**. A total of **42 test cases** were executed across functional, regression, and exploratory testing sessions.

**4 defects** were identified and formally reported. All Critical and High severity issues were resolved in build v1.0.1 and verified by the QA team. Two Medium severity issues (BUG-003, BUG-004) remain open and are assigned to the backend development team.

**Recommendation:** The application is **conditionally approved** for release pending resolution of BUG-003 and BUG-004, which should be addressed in the next sprint before wider user rollout.

---

## 2. Test Execution Summary

| Metric | Count |
|---|---|
| Total Test Cases Planned | 42 |
| Total Test Cases Executed | 41 |
| Passed | 37 |
| Failed | 4 |
| Blocked | 1 |
| Not Run | 0 |
| **Pass Rate** | **88%** |

---

## 3. Test Coverage by Module

| Module | Test Cases | Passed | Failed | Blocked | Pass Rate |
|---|---|---|---|---|---|
| Authentication | 18 | 15 | 2 | 1 | 83% |
| Funds Transfer | 14 | 12 | 2 | 0 | 86% |
| Account Management | 10 | 10 | 0 | 0 | 100% |
| **Total** | **42** | **37** | **4** | **1** | **88%** |

---

## 4. Defect Summary

| Bug ID | Title | Severity | Status |
|---|---|---|---|
| BUG-001 | Login bypass on empty password field | 🔴 Critical | ✅ Fixed & Verified |
| BUG-002 | Funds transfer allows negative amount entry | 🟠 High | ✅ Fixed & Verified |
| BUG-003 | Session not invalidated after logout | 🟠 High | 🔧 In Progress |
| BUG-004 | OTP not expiring after single use | 🟡 Medium | 🔧 In Progress |

---

## 5. Build Comparison

| Build | Pass Rate | Open Bugs | Release Ready |
|---|---|---|---|
| v1.0.0 | 79% | 4 | ❌ No |
| v1.0.1 | 88% | 2 | ⚠️ Conditional |

---

## 6. Key Findings & Observations

- **Authentication module** had the highest defect density — 2 formal bugs and 3 exploratory observations including an email enumeration risk
- **Session management** (BUG-003) is the most impactful open issue from a security standpoint — critical for a banking application
- **Account Management** passed all test cases with no defects — the most stable module
- **Exploratory testing** uncovered a double-submission vulnerability in the transfer flow not covered by scripted test cases — recommended for inclusion in the next test cycle as a formal test case

---

## 7. Risks & Recommendations

| Risk | Recommendation |
|---|---|
| BUG-003 open — session not invalidated | Fix before wider release — high risk on shared devices |
| BUG-004 open — OTP reuse possible | Fix before wider release — undermines 2FA effectiveness |
| Double-submission on transfer form | Add formal test case; implement backend idempotency key |
| Email enumeration via error messages | Standardise all login error messages to a single generic response |

---

## 8. Sign-Off

| Role | Name | Decision | Date |
|---|---|---|---|
| QA Engineer | Anene-Ogbe Uchechukwu James | ⚠️ Conditional Approval | May 2026 |
| Developer | Pending | — | — |
| Product Owner | Pending | — | — |

---

*Report prepared by: Anene-Ogbe Uchechukwu James — QA Engineer*  
*Contact: uchejames43@gmail.com*  
*LinkedIn: https://www.linkedin.com/in/uche-james*
