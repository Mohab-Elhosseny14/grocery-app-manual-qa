# Rabbit — Manual QA Test Design

A Course Project — Manual QA Test Design for **Rabbit**, an Android grocery shopping application.  
This project focuses on translating product requirements and business rules into structured test scenarios and test cases.

| Item | Details |
|---|---|
| **Project Type** | Course Project — Manual QA Test Design |
| **Application** | Rabbit — Android Grocery Shopping App |
| **Document Type** | Test Scenarios & Test Cases |
| **Execution Status** | Design Only (Not Executed) |
| **Total Test Cases** | 106 |

---

## Project Overview

This project covers the core customer journey in the Rabbit grocery shopping app—from browsing and searching for products to managing cart operations and checkout minimum-order rules.

The primary goal is to demonstrate **test-design thinking and business-rule analysis**: understanding how business logic governs user behavior, identifying edge cases and boundaries, and writing clear, maintainable test cases before execution.

> **Note:** All 106 test cases were designed as a test-design exercise and were **not executed** against a live build. No pass/fail execution metrics or defect reports are claimed.

---

## Testing Scope

### In Scope
- **Browsing:** Exploring products via Home, Category, Sub-Category, and Product Details pages, as well as guest browsing behavior.
- **Search:** Exact and partial keyword search, case sensitivity, Arabic/English queries, search suggestions, search history limits, and result sorting.
- **Cart Operations:** Adding items from multiple entry points, updating quantities, and enforcing stock limits and product capping.
- **Cart Business Rules:** Minimum Basket Value (MBV), Minimum Basket Quantity (MBQ), promotional offers, free items, and dynamic admin/stock changes during an active session.

### Out of Scope
- Test execution results (Actual Result / Pass-Fail status)
- Test automation, API testing, performance testing, and security testing

---

## Test Case Summary

| File | Module | Test Cases | Focus Areas |
|---|---|---:|---|
| `Grocery App - Browsing_01.csv` | Browsing | 13 | Navigation across Home, Categories, Product Details, and guest cart restrictions |
| `Grocery App - Search_02.csv` | Search | 26 | Keyword matching, bilingual search, suggestions cap, history FIFO behavior, negative inputs |
| `Grocery App - Add_to_cart_03.csv` | Cart Operations | 39 | Multi-entry cart additions, quantity increments/decrements, stock & capping limits |
| `Grocery App - Cart_Business_Rules_04.csv` | Cart Business Rules | 28 | MBV (200 EGP) & MBQ (5 items) boundaries, offers impact, live admin/stock updates |
| **Total** | | **106** | |

---

## Test Design Techniques Applied

- **Boundary Value Analysis (BVA):** Designed boundary cases for checkout thresholds—MBV at `199 / 200 / 201 EGP` and MBQ at `4 / 5 / 6 pieces`—as well as search history capacity (`5` items) and suggestions limit (`10` items).
- **Equivalence Partitioning (EP):** Grouped inputs into valid and invalid partitions (e.g., existing vs. non-existing products, in-stock vs. out-of-stock items, valid keywords vs. empty/whitespace queries).
- **Business Rule Validation:** Covered scenarios for mutually exclusive checkout rules (MBV vs. MBQ), product capping constraints vs. available stock, and how promotional discounts affect minimum basket eligibility.
- **State Transition Thinking:** Designed scenarios to validate how the cart reacts when product prices, stock availability, or admin minimum-order settings change mid-session.
- **Negative Testing:** Covered guest users attempting to add items without logging in, exceeding stock/capping limits, and submitting blank searches.

---

## Key Business Rules Covered

- **Guest Access Restriction:** Guest users can browse and search freely but must log in before adding products to the cart *(clarified by the Product Owner during the course)*.
- **Stock vs. Product Capping:** Users cannot exceed available stock or the maximum per-product cap, even when trying to meet minimum checkout thresholds.
- **MBV & MBQ Exclusivity:** Minimum Basket Value and Minimum Basket Quantity operate as mutually exclusive checkout conditions.
- **Dynamic Session Changes:** Discounts/offers lowering cart total below MBV, out-of-stock adjustments, or mid-session admin rule switches immediately re-evaluate checkout eligibility.

---

## Test Case Structure

Each test case in the workbook is documented with the following fields:
- **TC ID** & **Test Scenario**
- **Title** & **Preconditions**
- **Steps** & **Test Data**
- **Expected Result**
- **Connection** & **Platform**

---

## Tools & Project Artifacts

- **Google Sheets:** Test scenario structuring and test case authoring.
- **GitHub:** Version control and portfolio documentation.
- **Artifacts:** Full workbook snapshot (`PDF`) and module-level exports (`CSV`).

---

## Test Documentation

-  **[Open Full Workbook (Google Sheets)](https://docs.google.com/spreadsheets/d/1aknq3ALRWtd_3Oul7DnlmDacC_M3U4bpiyGHruAb4co/edit?usp=sharing)**
-  **[View Complete Test Design (PDF)](test-design/rabbit-test-design.pdf)**

### Module CSV Files
- [01 — Browsing (13 Test Cases)](test-design/Grocery%20App%20-%20Browsing_01.csv)
- [02 — Search (26 Test Cases)](test-design/Grocery%20App%20-%20Search_02.csv)
- [03 — Cart Operations (39 Test Cases)](test-design/Grocery%20App%20-%20Add_to_cart_03.csv)
- [04 — Cart Business Rules (28 Test Cases)](test-design/Grocery%20App%20-%20Cart_Business_Rules_04.csv)

---

## Author

**Mohab Ali Elhosseny**  
Junior QA Tester  

[LinkedIn](https://www.linkedin.com/in/mohab-elhosseny/) | [GitHub](https://github.com/Mohab-Elhosseny14)
