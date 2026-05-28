# Test Cases — Authentication Module

**Module:** Authentication  
**Tester:** Anene-Ogbe Uchechukwu James  
**Date:** May 2026  

---

## TC-AUTH-001 — Successful Login with Valid Credentials

| Field | Detail |
|---|---|
| **Test Case ID** | TC-AUTH-001 |
| **Module** | Authentication |
| **Feature** | Login |
| **Priority** | High |
| **Type** | Functional — Positive |

**Preconditions:** User has a registered account. Application is accessible.

**Test Steps:**
| Step | Action | Expected Result |
|---|---|---|
| 1 | Navigate to the login page | Login page loads with username and password fields visible |
| 2 | Enter a valid registered email address | Email field accepts input |
| 3 | Enter the correct password | Password field accepts input and masks characters |
| 4 | Click the "Login" button | User is redirected to the dashboard |
| 5 | Verify the dashboard displays the correct account name | Correct username displayed in the header |

**Expected Result:** User successfully logs in and is redirected to their dashboard.  
**Status:** ⬜ Not Run

---

## TC-AUTH-002 — Login with Invalid Password

| Field | Detail |
|---|---|
| **Test Case ID** | TC-AUTH-002 |
| **Module** | Authentication |
| **Feature** | Login |
| **Priority** | High |
| **Type** | Functional — Negative |

**Preconditions:** User has a registered account.

**Test Steps:**
| Step | Action | Expected Result |
|---|---|---|
| 1 | Navigate to the login page | Login page loads |
| 2 | Enter a valid registered email address | Email field accepts input |
| 3 | Enter an incorrect password | Password field accepts input |
| 4 | Click the "Login" button | Error message displayed: "Invalid email or password" |
| 5 | Verify user remains on the login page | User is NOT redirected to dashboard |

**Expected Result:** Login is rejected with a clear, generic error message. No sensitive information disclosed.  
**Status:** ⬜ Not Run

---

## TC-AUTH-003 — Login with Empty Password Field

| Field | Detail |
|---|---|
| **Test Case ID** | TC-AUTH-003 |
| **Module** | Authentication |
| **Feature** | Login |
| **Priority** | Critical |
| **Type** | Functional — Negative / Security |

**Preconditions:** Application is accessible.

**Test Steps:**
| Step | Action | Expected Result |
|---|---|---|
| 1 | Navigate to the login page | Login page loads |
| 2 | Enter a valid registered email address | Email field accepts input |
| 3 | Leave the password field empty | Password field is blank |
| 4 | Click the "Login" button | Validation error: "Password is required" |
| 5 | Verify user remains on the login page | User is NOT logged in |

**Expected Result:** Form validation prevents submission. User sees a clear validation message.  
**Status:** ⬜ Not Run

---

## TC-AUTH-004 — Login Account Lockout After Failed Attempts

| Field | Detail |
|---|---|
| **Test Case ID** | TC-AUTH-004 |
| **Module** | Authentication |
| **Feature** | Login — Brute Force Protection |
| **Priority** | High |
| **Type** | Functional — Security |

**Preconditions:** User has a registered account.

**Test Steps:**
| Step | Action | Expected Result |
|---|---|---|
| 1 | Navigate to the login page | Login page loads |
| 2 | Enter valid email and wrong password | Error: "Invalid email or password" |
| 3 | Repeat step 2 four more times (5 total attempts) | Each attempt shows the same error |
| 4 | Attempt login a 6th time | Account lockout message shown: "Account temporarily locked" |
| 5 | Attempt login with correct credentials | Login still blocked due to lockout |

**Expected Result:** Account is locked after 5 failed attempts. User is notified and directed to reset.  
**Status:** ⬜ Not Run

---

## TC-AUTH-005 — Successful Logout

| Field | Detail |
|---|---|
| **Test Case ID** | TC-AUTH-005 |
| **Module** | Authentication |
| **Feature** | Logout |
| **Priority** | High |
| **Type** | Functional — Positive |

**Preconditions:** User is logged in and on the dashboard.

**Test Steps:**
| Step | Action | Expected Result |
|---|---|---|
| 1 | Click the logout button or user menu | Logout option is visible |
| 2 | Click "Logout" | User is redirected to the login page |
| 3 | Press the browser back button | User is NOT returned to the dashboard |
| 4 | Attempt to access the dashboard URL directly | User is redirected to login page |

**Expected Result:** Session is fully invalidated. User cannot access protected pages after logout.  
**Status:** ⬜ Not Run

---

## TC-AUTH-006 — Password Reset via Email

| Field | Detail |
|---|---|
| **Test Case ID** | TC-AUTH-006 |
| **Module** | Authentication |
| **Feature** | Password Reset |
| **Priority** | High |
| **Type** | Functional — Positive |

**Preconditions:** User has a registered account with a valid email.

**Test Steps:**
| Step | Action | Expected Result |
|---|---|---|
| 1 | Click "Forgot Password" on the login page | Password reset page loads |
| 2 | Enter the registered email address | Field accepts input |
| 3 | Click "Send Reset Link" | Success message: "A reset link has been sent to your email" |
| 4 | Open the email and click the reset link | Password reset form loads |
| 5 | Enter a new valid password and confirm it | Fields accept input |
| 6 | Submit the new password | Success message: "Password updated successfully" |
| 7 | Log in with the new password | Login succeeds |

**Expected Result:** Password reset flow works end-to-end. Old password no longer works after reset.  
**Status:** ⬜ Not Run

---

## TC-AUTH-007 — OTP Verification on Login

| Field | Detail |
|---|---|
| **Test Case ID** | TC-AUTH-007 |
| **Module** | Authentication |
| **Feature** | Two-Factor Authentication / OTP |
| **Priority** | High |
| **Type** | Functional — Positive |

**Preconditions:** User has 2FA enabled on their account.

**Test Steps:**
| Step | Action | Expected Result |
|---|---|---|
| 1 | Enter valid credentials and click Login | OTP prompt is displayed |
| 2 | Check registered phone/email for OTP | OTP received within 60 seconds |
| 3 | Enter the correct OTP | User is redirected to dashboard |
| 4 | Verify OTP expires after use | Re-entering same OTP shows: "Invalid or expired OTP" |

**Expected Result:** OTP authentication works correctly. Used OTPs cannot be reused.  
**Status:** ⬜ Not Run

---

## TC-AUTH-008 — Session Timeout After Inactivity

| Field | Detail |
|---|---|
| **Test Case ID** | TC-AUTH-008 |
| **Module** | Authentication |
| **Feature** | Session Management |
| **Priority** | Medium |
| **Type** | Functional — Security |

**Preconditions:** User is logged in.

**Test Steps:**
| Step | Action | Expected Result |
|---|---|---|
| 1 | Log in and remain idle (no interaction) | Session remains active initially |
| 2 | Wait for the session timeout period (e.g. 10 minutes) | Session expiry warning shown |
| 3 | Attempt to perform any action after timeout | User is redirected to login page |
| 4 | Log in again | Fresh session established successfully |

**Expected Result:** Session expires after the defined inactivity period. User must re-authenticate.  
**Status:** ⬜ Not Run
