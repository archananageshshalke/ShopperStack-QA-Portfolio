Requirement Analysis – ShopperStack

1. Document Overview

Field| Details
Project| ShopperStack QA Portfolio
Application| ShopperStack E-commerce Web Application
Document| Requirement Analysis
Activity| Independent Software Testing Practice
Status| Initial Analysis

2. Objective

The objective of this document is to analyse the available ShopperStack application requirements and understand the expected behaviour of its major functionalities.

This analysis will serve as the foundation for test scenario identification, test case design and subsequent test execution.

3. Reference Sources

- Application: https://www.shoppersstack.com/
- Requirement Document: https://www.shoppersstack.com/requirement-document
- API Documentation: https://www.shoppersstack.com/shopping/swagger-apis/shoppingcart/swagger.yaml

4. Functional Scope

The following modules have been identified from the available requirement documentation.

Module| Requirements Under Analysis
Admin Registration| Personal details, contact information, password and terms acceptance
Merchant Registration| Personal details, company information, address and registration
Shopper Registration| Personal details, contact information, password and account registration
Shopper Login| Authentication using registered email and password
Product Search| Search products and view product descriptions
Shopping Cart| Add products to cart and verify cart updates
Product Purchase| Initiate purchase using Buy Now
Address Management| Add and manage delivery address information
Payment| Explore supported payment methods and order confirmation workflow
Admin Login| Admin authentication
Merchant Login| Merchant authentication and approval-related functionality
Product Management| Merchant product information and product listing

5. Initial Requirement Analysis

5.1 Registration

The registration requirements specify validation for:

- Mandatory first and last names.
- Name length restrictions.
- Gender selection.
- Phone number format and length.
- Valid email address format.
- Password complexity and confirmation.
- Mandatory terms and conditions acceptance.
- Country, state and city selection where applicable.

5.2 Authentication

The login requirements specify:

- Email and password as mandatory inputs.
- Authentication using registered credentials.
- Navigation to the relevant landing page after successful login.

5.3 Product and Cart

The documented shopping workflow includes:

- Searching for products.
- Viewing product descriptions.
- Adding products to the cart.
- Updating the cart count.
- Proceeding to purchase.

5.4 Address and Payment

The documented purchase workflow includes:

- Selecting or adding a delivery address.
- Providing required address information.
- Selecting a supported payment method.
- Completing the documented payment workflow.
- Receiving order confirmation.

Actual payment testing must use an approved test environment and safe test data only.

5.5 Merchant Product Management

The available requirements identify product information such as:

- Product name
- Brand
- Product title
- Category
- Offer
- Price
- Quantity
- Thumbnail image link
- Description
- Product image name
- Search tags

Further field-level validation analysis is pending because the available requirement extract is incomplete.

6. Requirement Gaps and Clarifications

The following points require further analysis before finalising expected results:

ID| Area| Observation| Follow-up
RA-01| Gender| Documentation lists Male/Female, while the observed Admin Signup UI text includes Other.| Confirm the intended supported values.
RA-02| Shopper Registration| Account association with Admin or Super Admin is mentioned, but the exact rules are unclear.| Clarify account association behaviour.
RA-03| Merchant Registration| Some company and address validation descriptions appear inconsistent.| Confirm field-level validation rules.
RA-04| Payment| Some payment navigation instructions appear inconsistent.| Clarify the intended payment workflow.
RA-05| Credit Card| The documented card-selection instructions contain a possible debit/credit terminology inconsistency.| Confirm the correct card selection behaviour.
RA-06| Merchant Login| The documentation contains some inconsistent references to Admin and Merchant.| Confirm role-specific authentication behaviour.
RA-07| Product Management| The available requirement extract ends during product field validation.| Obtain the remaining requirements.

These are documentation observations, not confirmed application defects.

7. Initial UI Observations

The following page labels and fields were identified from initial application inspection:

- Admin Signup
- Admin Login
- Merchant Login
- Shopper Login

The observed login pages contain Email and Password fields.

These observations establish page identification only. Functional validation and successful authentication have not yet been recorded in this document.

8. Next Testing Activities

Following this analysis, the next activities will be:

1. Complete requirement clarification.
2. Identify test scenarios for each module.
3. Prepare detailed test cases.
4. Define test data.
5. Execute tests and record actual results.
6. Document reproducible defects with evidence.
7. Explore API testing and Playwright automation.

9. Conclusion

This initial analysis establishes the functional scope of the ShopperStack QA practice project and identifies areas requiring clarification.

The findings will be used to prepare structured test scenarios and test cases. This document will be updated as additional requirements and application behaviour are examined.
