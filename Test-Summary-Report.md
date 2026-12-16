# SauceDemo – Manual Testing Summary Report

## 1. Project Overview

- **Application:** SauceDemo
- **Website:** https://www.saucedemo.com/
- **Testing Type:** Manual Testing
- **Testing Approach:** Functional Testing
- **Testing Environment:** Web Browser
- **Test Account:** standard_user

## 2. Testing Objectives

The main objectives of this testing activity were:

- Verify login functionality using valid and invalid credentials.
- Test login form validation.
- Verify product and shopping cart functionality.
- Test adding and removing products from the cart.
- Verify checkout form validation.
- Identify and document application defects.

## 3. Scope of Testing

The following application functionalities were tested:

### Login Functionality
- Login with valid credentials.
- Login with incorrect username.
- Login with incorrect password.
- Login with empty username or password.
- Login using whitespace-only username.
- Handling of extremely long passwords.

### Product and Cart Functionality
- Adding a product to the cart.
- Double-clicking the Add to Cart button.
- Removing a product from the cart.

### Checkout Functionality
- Submitting checkout information with all fields empty.
- Submitting whitespace-only values in individual customer information fields.
- Submitting whitespace-only values in all customer information fields.
- Proceeding with valid customer information.

## 4. Test Execution Summary

A total of 16 test cases were recorded and executed.

| Test Status | Number of Cases |
|---|---:|
| Passed | 11 |
| Failed | 4 |
| Needs Further Investigation | 1 |
| **Total** | **16** |

The detailed test scenarios, test data, expected results, actual results, and execution statuses are documented in the accompanying Excel test-case spreadsheet.

## 5. Defect Identified

### Defect: Checkout Accepts Whitespace-Only Customer Information

**Description:**

The checkout form accepts whitespace-only values in the First Name, Last Name, and Postal Code fields.

**Steps to Reproduce:**

1. Log in using valid credentials.
2. Add a product to the shopping cart.
3. Navigate to checkout.
4. Enter only spaces in the First Name field while providing valid values in the other fields.
5. Click Continue.
6. Repeat the test with whitespace-only values in the Last Name and Postal Code fields.

**Expected Result:**

The application should reject whitespace-only values and display an appropriate validation message.

**Actual Result:**

The application accepts whitespace-only values and allows the user to proceed to the next checkout step.

**Severity:** High (provisional)

**Affected Test Cases:** TC12, TC13, TC14, TC15.

## 6. Tools and Technologies Used

- **SauceDemo:** Application under test.
- **Microsoft Excel:** Test case creation and execution documentation.
- **Jira:** Bug tracking and defect documentation.
- **GitHub:** Hosting and maintaining the QA testing portfolio.

## 7. Conclusion

Manual functional testing was performed on the SauceDemo web application, covering login, product selection, shopping cart operations, and checkout validation.

A total of 16 test cases were documented. The testing identified a checkout validation defect where whitespace-only customer information is accepted.

The test cases and defect details have been documented as part of this manual QA testing project.

This project demonstrates practical experience with manual test execution, test case documentation, defect identification, and basic bug tracking.
