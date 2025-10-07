# 🧪 Login Functionality - Manual Testing Project

This project covers the **manual testing of the Login Functionality** for the [OpenCart Demo Application](https://demo.opencart.com).  
It includes detailed **test scenarios, test cases, test data, expected results, actual results, priorities, and final outcomes.**

---

## 📋 Project Overview

**Application Under Test (AUT):** [OpenCart Demo Application](https://demo.opencart.com)  
**Module:** Login Functionality  
**Testing Type:** Manual Testing  
**Test Design Technique:** Requirement-based and Boundary Value Analysis  
**Prepared By:** Md Munna Mia  
**Tool Used:** Microsoft Excel / Google Sheets  

---

## 🧠 Objective

The objective of this testing is to ensure that the **Login Module** of the OpenCart application functions correctly across various valid and invalid input combinations.  
The goal is to identify any functional or UI defects related to the authentication flow.

---

## 🧱 Test Scenarios Covered

| Test Scenario ID | Description |
|------------------|-------------|
| TS_002 | Login Functionality |

A total of **23 test cases** were designed under this test scenario.

---

## 🧩 Key Features Tested

- Valid and Invalid login credentials  
- Email and password field validations  
- Forgotten password functionality  
- Keyboard accessibility (Tab, Enter)  
- Placeholder text and UI elements  
- Session handling and timeout validation  
- Browser back navigation after login/logout  
- Password visibility and security (Page Source, Copy restriction)  
- Multi-environment compatibility  

---

## 🧾 Summary of Test Cases

| # | Test Case ID | Description | Priority | Result |
|---|---------------|--------------|-----------|--------|
| 1 | TC_LF_001 | Login with valid credentials | High | ✅ Pass |
| 2 | TC_LF_002 | Login with invalid credentials | High | ✅ Pass |
| 3 | TC_LF_003 | Invalid email, valid password | High | ✅ Pass |
| 4 | TC_LF_004 | Valid email, invalid password | High | ✅ Pass |
| 5 | TC_LF_005 | Blank credentials | High | ✅ Pass |
| 6 | TC_LF_006 | Forgotten password link | Medium | ✅ Pass |
| 7 | TC_LF_007 | Keyboard login (Tab/Enter) | Medium | ✅ Pass |
| 8 | TC_LF_008 | Placeholder validation | Low | ✅ Pass |
| 9 | TC_LF_009 | Login + back navigation | Medium | ✅ Pass |
| 10 | TC_LF_010 | Logout + back navigation | Medium | ✅ Pass |
| 11 | TC_LF_011 | Inactive user login | High | ⚠️ Blocked (Test data pending) |
| 12 | TC_LF_012 | Unsuccessful login attempts | High | ✅ Pass |
| 13 | TC_LF_013 | Password hidden toggle | Medium | ✅ Pass |
| 14 | TC_LF_014 | Password copy restriction | Medium | ✅ Pass |
| 15 | TC_LF_015 | Password hidden in page source | High | ✅ Pass |
| 16 | TC_LF_016 | Login after password change | High | ✅ Pass |
| 17 | TC_LF_017 | Session persistence after browser close | Medium | ✅ Pass |
| 18 | TC_LF_018 | Session timeout | High | ✅ Pass |
| 19 | TC_LF_019 | Navigation from login page | Medium | ✅ Pass |
| 20 | TC_LF_020 | Different ways to access login | Low | ✅ Pass |
| 21 | TC_LF_021 | Breadcrumb, Page Heading, URL | Low | ✅ Pass |
| 22 | TC_LF_022 | Login page UI validation | Medium | ✅ Pass |
| 23 | TC_LF_023 | Cross-browser compatibility | High | ✅ Pass |

---

## 🧮 Test Execution Summary

| Metric | Count |
|--------|--------|
| **Total Test Cases** | 23 |
| **Passed** | 22 |
| **Failed** | 0 |
| **Blocked** | 1 (TC_LF_011 - Pending test data) |
| **Pass Percentage** | 95.6% |

---

## 🧰 Tools & Environment

- **Test Environment:** QA / Demo site  
- **Browsers Tested:** Chrome, Firefox, Edge  
- **OS Used:** Windows 10  
- **Reporting Tool:** Excel Spreadsheet  
- **Testing Type:** Functional & UI Testing  

---

## 💡 Observations

- All major functionalities of the login module work as expected.  
- Password security measures (hidden input, copy restriction) are in place.  
- Session management and timeouts behave correctly.  
- One test case (inactive user login) requires real data to validate.

---

## 🧾 Deliverables

- `Login_Functionality_TestCases.xlsx` (Detailed test case documentation)
- `README.md` (Project summary and context)
- Test Execution Report

