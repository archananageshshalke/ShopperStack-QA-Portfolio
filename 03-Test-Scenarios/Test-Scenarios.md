Test Scenarios – ShopperStack E-commerce Application

1. Objective

This document identifies the major functional test scenarios for the ShopperStack e-commerce application.

The scenarios are derived from the available requirement documentation and initial application observations. They will be expanded into detailed test cases before execution.

2. Scenario Summary

Module| Scenario Count| Priority
Shopper Registration| 12| High
Shopper Login| 8| High
Product Search| 6| High
Shopping Cart| 7| High
Address Management| 7| High
Order Placement| 6| High
Payment| 6| High
Total| 52| 

Counts represent the scenarios listed in this initial draft.

3. Shopper Registration

Scenario ID| Test Scenario| Priority
SS-REG-001| Verify registration page is accessible.| High
SS-REG-002| Verify registration with valid mandatory details.| High
SS-REG-003| Verify validation when First Name is empty.| High
SS-REG-004| Verify validation when Last Name is empty.| High
SS-REG-005| Verify name fields against documented minimum and maximum lengths.| Medium
SS-REG-006| Verify name fields reject unsupported characters.| Medium
SS-REG-007| Verify phone number accepts the documented 10-digit format.| High
SS-REG-008| Verify phone number rejects invalid length and starting digits.| High
SS-REG-009| Verify email address format validation.| High
SS-REG-010| Verify password and confirm password matching.| High
SS-REG-011| Verify password complexity requirements.| High
SS-REG-012| Verify mandatory terms acceptance.| High

4. Shopper Login

Scenario ID| Test Scenario| Priority
SS-LOGIN-001| Verify Shopper Login page is accessible.| High
SS-LOGIN-002| Verify login using valid registered credentials.| High
SS-LOGIN-003| Verify login with an invalid email address.| High
SS-LOGIN-004| Verify login with an incorrect password.| High
SS-LOGIN-005| Verify login when email is empty.| High
SS-LOGIN-006| Verify login when password is empty.| High
SS-LOGIN-007| Verify behaviour when both fields are empty.| Medium
SS-LOGIN-008| Verify navigation after successful authentication.| High

5. Product Search

Scenario ID| Test Scenario| Priority
SS-SEARCH-001| Verify product search using a valid product keyword.| High
SS-SEARCH-002| Verify search using a partial product name.| Medium
SS-SEARCH-003| Verify search using an unavailable product keyword.| Medium
SS-SEARCH-004| Verify search with an empty input.| Medium
SS-SEARCH-005| Verify search behaviour with leading and trailing spaces.| Low
SS-SEARCH-006| Verify product description is accessible from search results.| High

6. Shopping Cart

Scenario ID| Test Scenario| Priority
SS-CART-001| Verify a product can be added to the cart.| High
SS-CART-002| Verify cart count updates after adding a product.| High
SS-CART-003| Verify the Add to Cart button changes to Added, as documented.| Medium
SS-CART-004| Verify multiple products can be added to the cart.| High
SS-CART-005| Verify cart contents after navigating away and returning.| Medium
SS-CART-006| Verify behaviour when adding the same product more than once.| Medium
SS-CART-007| Verify cart behaviour when no products have been added.| Medium

7. Address Management

Scenario ID| Test Scenario| Priority
SS-ADDR-001| Verify the delivery address form is accessible.| High
SS-ADDR-002| Verify address submission with valid mandatory details.| High
SS-ADDR-003| Verify validation for empty mandatory fields.| High
SS-ADDR-004| Verify phone number validation.| High
SS-ADDR-005| Verify PIN code length and numeric validation.| High
SS-ADDR-006| Verify country, state and city selection.| Medium
SS-ADDR-007| Verify delivery PIN code information and supported delivery behaviour.| Medium

8. Order Placement

Scenario ID| Test Scenario| Priority
SS-ORDER-001| Verify Buy Now navigation from a product page.| High
SS-ORDER-002| Verify navigation to delivery address selection.| High
SS-ORDER-003| Verify order flow with a selected delivery address.| High
SS-ORDER-004| Verify navigation after selecting Proceed.| High
SS-ORDER-005| Verify order confirmation for an approved safe test workflow.| High
SS-ORDER-006| Verify behaviour when delivery address information is unavailable.| Medium

9. Payment

Scenario ID| Test Scenario| Priority
SS-PAY-001| Verify available payment methods are displayed.| High
SS-PAY-002| Verify Cash on Delivery selection, where available.| High
SS-PAY-003| Verify Net Banking navigation in an approved test environment.| Medium
SS-PAY-004| Verify debit card form validation using safe test data.| Medium
SS-PAY-005| Verify credit card form validation using safe test data.| Medium
SS-PAY-006| Verify payment and order status after a safe test transaction.| High

10. Execution Status

All scenarios in this document are currently identified for future validation.

Status| Meaning
Not Executed| Scenario identified but not yet tested
Pass| Actual behaviour matches the expected result
Fail| Actual behaviour does not match the expected result
Blocked| Execution cannot proceed because of an external dependency
Not Applicable| Scenario is outside the available testing scope

No execution results are claimed in this document.

11. Next Activity

The next activity is to convert the identified scenarios into detailed test cases containing:

- Test Case ID
- Scenario ID
- Preconditions
- Test Data
- Execution Steps
- Expected Result
- Actual Result
- Status
