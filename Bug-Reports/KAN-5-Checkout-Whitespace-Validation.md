# Bug Report – KAN-5

## Bug Title
Checkout accepts whitespace-only customer information.

## Bug Details

- **Bug ID:** KAN-5
- **Application:** SauceDemo
- **Module:** Checkout
- **Issue Type:** Bug
- **Priority:** Medium
- **Severity:** High (provisional)
- **Status:** As recorded in Jira

## Description

The checkout form accepts whitespace-only values in the First Name, Last Name, and Postal Code fields. Instead of rejecting these inputs, the application allows the user to proceed to the next checkout step.

## Preconditions

- User is logged in with valid credentials.
- At least one product is added to the shopping cart.

## Steps to Reproduce

1. Navigate to the checkout page.
2. Enter only spaces in the First Name field.
3. Enter valid values in the Last Name and Postal Code fields.
4. Click Continue.
5. Repeat the test separately for Last Name and Postal Code using whitespace-only values.

## Expected Result

The application should reject whitespace-only values and display an appropriate validation message.

## Actual Result

The application accepts whitespace-only values and allows the user to proceed to the next checkout step.

## Evidence

A screen recording demonstrating the issue is attached to Jira issue KAN-5.

## Impact

The checkout form allows whitespace-only values to pass customer-information validation. The impact on final order completion has not yet been established.
