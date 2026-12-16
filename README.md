# Manual QA Testing Portfolio

Welcome to my Manual QA Testing Portfolio.

This repository contains my practical software testing work using the SauceDemo web application. It demonstrates my understanding of manual testing concepts, test case design, test execution, defect identification, and bug reporting.

## Project Overview

**Application Under Test:** [SauceDemo](https://www.saucedemo.com/)  
**Testing Type:** Manual Testing  
**Testing Approach:** Functional Testing  
**Tools Used:** Microsoft Excel, Jira, GitHub

## Repository Contents

| File / Folder | Description |
|---|---|
| `SauceDemo-Test-Cases.xlsx' | Manual test cases with test data, expected results, actual results, and execution status. |
| `Test-Summary-Report.md` | Overview of testing objectives, scope, execution results, and identified defects. |
| `Bug-Reports/` | Detailed bug reports documenting identified application defects. |

## Testing Scope

The following functionalities were tested:

- Login functionality and input validation
- Product listing and filtering
- Adding products to the shopping cart
- Removing products from the shopping cart
- Checkout form validation

## Testing Results

A total of 16 test cases were documented and executed.

| Status | Count |
|---|---:|
| Passed | 11 |
| Failed | 4 |
| Needs Further Investigation | 1 |
| **Total** | **16** |

## Defect Identified

**Bug ID:** KAN-5

**Title:** Checkout accepts whitespace-only customer information.

The checkout form accepts whitespace-only values in the First Name, Last Name, and Postal Code fields and allows the user to proceed to the next checkout step.

Detailed reproduction steps and expected versus actual results are documented in the `Bug-Reports/` folder.

## Skills Practiced

- Manual Functional Testing
- Test Case Design and Execution
- Boundary Value Analysis
- Equivalence Partitioning
- Bug Identification and Reporting
- Severity and Priority Concepts
- Basic Jira Issue Tracking
- Test Documentation using Excel
- GitHub Repository Management

## About This Project

This is a learning and practice project created to develop practical manual software testing skills and build a foundation for a career in Software Quality Assurance (QA).

