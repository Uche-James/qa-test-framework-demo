# Test Cases — Funds Transfer Module

**Module:** Funds Transfer  
**Tester:** Anene-Ogbe Uchechukwu James  
**Date:** May 2026  

---

## TC-TRF-001 — Successful Transfer to Saved Beneficiary

| Field | Detail |
|---|---|
| **Test Case ID** | TC-TRF-001 |
| **Module** | Funds Transfer |
| **Priority** | High |
| **Type** | Functional — Positive |

**Preconditions:** User is logged in. User has sufficient account balance. A saved beneficiary exists.

**Test Steps:**
| Step | Action | Expected Result |
|---|---|---|
| 1 | Navigate to Funds Transfer | Transfer page loads with form fields |
| 2 | Select a saved beneficiary | Beneficiary details auto-populate |
| 3 | Enter a valid transfer amount within balance | Amount field accepts input |
| 4 | Enter a transfer narration/description | Narration field accepts input |
| 5 | Click "Proceed" | Confirmation screen shows transfer summary |
| 6 | Confirm the transfer | Success message: "Transfer successful" |
| 7 | Check account balance | Balance reduced by the transferred amount |
| 8 | Check transaction history | Transfer appears in history with correct details |

**Expected Result:** Transfer completes successfully. Balance updated. Transaction recorded.  
**Status:** ⬜ Not Run

---

## TC-TRF-002 — Transfer with Insufficient Balance

| Field | Detail |
|---|---|
| **Test Case ID** | TC-TRF-002 |
| **Module** | Funds Transfer |
| **Priority** | High |
| **Type** | Functional — Negative |

**Preconditions:** User is logged in. Account balance is known (e.g. ₦5,000).

**Test Steps:**
| Step | Action | Expected Result |
|---|---|---|
| 1 | Navigate to Funds Transfer | Transfer page loads |
| 2 | Select a beneficiary | Beneficiary details populate |
| 3 | Enter an amount greater than the account balance (e.g. ₦10,000) | Amount field accepts input |
| 4 | Click "Proceed" | Error message: "Insufficient funds" |
| 5 | Verify no transfer is made | Account balance unchanged |

**Expected Result:** Transfer is blocked with a clear insufficient funds error. Balance unchanged.  
**Status:** ⬜ Not Run

---

## TC-TRF-003 — Transfer with Negative Amount

| Field | Detail |
|---|---|
| **Test Case ID** | TC-TRF-003 |
| **Module** | Funds Transfer |
| **Priority** | High |
| **Type** | Functional — Negative / Boundary |

**Preconditions:** User is logged in.

**Test Steps:**
| Step | Action | Expected Result |
|---|---|---|
| 1 | Navigate to Funds Transfer | Transfer page loads |
| 2 | Select a beneficiary | Beneficiary details populate |
| 3 | Enter a negative amount (e.g. -500) | Field should reject negative values |
| 4 | Click "Proceed" | Validation error: "Please enter a valid amount" |
| 5 | Verify no transfer is initiated | No transaction recorded |

**Expected Result:** Application rejects negative amounts with a clear validation error.  
**Status:** ⬜ Not Run

---

## TC-TRF-004 — Transfer with Zero Amount

| Field | Detail |
|---|---|
| **Test Case ID** | TC-TRF-004 |
| **Module** | Funds Transfer |
| **Priority** | Medium |
| **Type** | Functional — Boundary |

**Preconditions:** User is logged in.

**Test Steps:**
| Step | Action | Expected Result |
|---|---|---|
| 1 | Navigate to Funds Transfer | Transfer page loads |
| 2 | Select a beneficiary | Beneficiary details populate |
| 3 | Enter 0 as the transfer amount | Field accepts input |
| 4 | Click "Proceed" | Validation error: "Amount must be greater than zero" |

**Expected Result:** Zero amount is rejected with a clear validation message.  
**Status:** ⬜ Not Run

---

## TC-TRF-005 — Transfer Exceeding Daily Limit

| Field | Detail |
|---|---|
| **Test Case ID** | TC-TRF-005 |
| **Module** | Funds Transfer |
| **Priority** | High |
| **Type** | Functional — Boundary / Security |

**Preconditions:** User is logged in. Daily transfer limit is set (e.g. ₦500,000).

**Test Steps:**
| Step | Action | Expected Result |
|---|---|---|
| 1 | Navigate to Funds Transfer | Transfer page loads |
| 2 | Enter an amount exceeding the daily limit | Amount field accepts input |
| 3 | Click "Proceed" | Error: "Transfer amount exceeds your daily limit" |
| 4 | Verify no transaction is created | Transaction history unchanged |

**Expected Result:** Transfer blocked with a daily limit exceeded message.  
**Status:** ⬜ Not Run

---

## TC-TRF-006 — Transfer Confirmation Screen Accuracy

| Field | Detail |
|---|---|
| **Test Case ID** | TC-TRF-006 |
| **Module** | Funds Transfer |
| **Priority** | Medium |
| **Type** | Functional — Positive |

**Preconditions:** User is logged in with sufficient balance.

**Test Steps:**
| Step | Action | Expected Result |
|---|---|---|
| 1 | Initiate a transfer with valid details | Confirmation screen appears |
| 2 | Verify beneficiary name on confirmation screen | Correct beneficiary name shown |
| 3 | Verify account number on confirmation screen | Correct account number shown |
| 4 | Verify amount on confirmation screen | Correct amount shown |
| 5 | Verify narration on confirmation screen | Correct narration shown |
| 6 | Verify bank name on confirmation screen | Correct bank name shown |

**Expected Result:** All transfer details on the confirmation screen match what was entered.  
**Status:** ⬜ Not Run

---

## TC-TRF-007 — Add New Beneficiary

| Field | Detail |
|---|---|
| **Test Case ID** | TC-TRF-007 |
| **Module** | Funds Transfer — Beneficiary Management |
| **Priority** | Medium |
| **Type** | Functional — Positive |

**Preconditions:** User is logged in.

**Test Steps:**
| Step | Action | Expected Result |
|---|---|---|
| 1 | Navigate to Beneficiary Management | Beneficiary list loads |
| 2 | Click "Add New Beneficiary" | Add beneficiary form appears |
| 3 | Enter a valid account number | Field accepts 10-digit input |
| 4 | Select the bank from a dropdown | Bank selected |
| 5 | Click "Verify Account" | Account name resolves and displays |
| 6 | Confirm and save the beneficiary | Success: "Beneficiary saved successfully" |
| 7 | Verify beneficiary appears in the list | New beneficiary visible in list |

**Expected Result:** New beneficiary added and available for future transfers.  
**Status:** ⬜ Not Run
