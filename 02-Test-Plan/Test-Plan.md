Test Plan – ShopperStack E-commerce Application

1. Document Information

Field| Details
Project| ShopperStack QA Portfolio
Application| ShopperStack
Document Type| Test Plan
Testing Approach| Manual Testing, API Testing and UI Automation
Status| Draft – In Progress
Prepared For| Independent QA Practice

2. Introduction

This test plan defines the proposed testing approach for the ShopperStack e-commerce web application.

The purpose is to establish testing objectives, scope, methods, resources, risks and completion criteria before test execution.

This plan will be updated as application behaviour and available test environments are examined.

3. Testing Objectives

The main objectives are:

1. Verify application functionality against documented requirements.
2. Validate positive, negative and boundary input conditions.
3. Identify inconsistencies between requirements and observed application behaviour.
4. Verify important user workflows.
5. Document reproducible defects with supporting evidence.
6. Explore API behaviour using Swagger and Postman.
7. Develop UI automation tests using Playwright.
8. Maintain traceability between requirements, scenarios and test results.

4. Scope of Testing

4.1 In Scope

Module| Planned Testing
Admin Registration| Mandatory fields and input validation
Shopper Registration| Registration fields and validation
Merchant Registration| Personal and company information validation
Shopper Login| Login field validation and authentication
Admin Login| Login field validation and authentication
Merchant Login| Login field validation and authentication
Product Search| Search functionality and product results
Shopping Cart| Add-to-cart behaviour and cart updates
Address Management| Address form validation and address handling
Order Placement| Purchase workflow
Payment| Payment method selection and safe test-flow validation
Product Management| Product information and field validation
API| Documented endpoint exploration and response validation
Automation| Selected UI workflows using Playwright

4.2 Out of Scope

- Real financial transactions.
- Use of actual bank credentials or payment cards.
- Unauthorised access to production databases.
- Destructive testing against shared application data.
- Load and performance testing unless a suitable authorised environment is available.
- Security penetration testing.

5. Testing Types

The following testing types are planned:

- Functional Testing
- Positive Testing
- Negative Testing
- Boundary Value Analysis
- Equivalence Partitioning
- UI Testing
- Integration Testing where testable
- Retesting
- Regression Testing
- API Testing
- UI Automation Testing

6. Testing Approach

The testing process will follow these stages:

1. Review requirements and identify ambiguities.
2. Identify test conditions and test scenarios.
3. Prepare detailed test cases.
4. Define test data.
5. Execute manual test cases.
6. Record actual results and execution status.
7. Document and track reproducible defects.
8. Perform retesting and regression testing where fixes are available.
9. Explore API endpoints using documented specifications.
10. Automate selected stable workflows using Playwright.
11. Prepare a test execution summary.

7. Test Environment

Component| Details
Application| ShopperStack
Application URL| https://www.shoppersstack.com/
API Documentation| Swagger
API Tool| Postman
Automation Framework| Playwright
Programming Languages| JavaScript / TypeScript
Repository| GitHub
Browser| To be recorded during execution
Operating System| To be recorded during execution

8. Test Deliverables

The planned deliverables include:

1. Requirement Analysis
2. Requirement Ambiguities and Clarifications
3. Test Plan
4. Test Scenarios
5. Test Cases
6. Test Data
7. Test Execution Results
8. Defect Reports
9. API Test Documentation
10. Playwright Automation Scripts
11. Test Summary Report

9. Entry Criteria

Testing activities can begin when:

- Relevant requirements are available.
- The application is accessible.
- The relevant module can be opened.
- Suitable test data is prepared.
- Expected behaviour is sufficiently understood.

10. Exit Criteria

A testing activity can be considered complete when:

- Planned test cases have been executed or their pending status documented.
- Actual results are recorded.
- Identified defects are documented.
- Retesting results are recorded where applicable.
- Outstanding risks and limitations are reported.

The project as a whole will remain in progress until the planned activities have been completed or explicitly marked as not applicable.

11. Risks and Mitigation

Risk| Potential Impact| Mitigation
Incomplete requirements| Incorrect test expectations| Record ambiguities and seek clarification
Application unavailability| Testing delays| Record access issues and retry later
Shared test environment| Data conflicts| Use controlled test data and avoid destructive actions
Payment functionality| Financial risk| Use approved test environments only
Unstable application behaviour| Unreliable automation| Automate stable workflows and investigate failures
Incomplete API documentation| Limited API coverage| Record undocumented or unclear endpoints

12. Assumptions and Constraints

- The publicly accessible application and available documentation will be used for independent learning.
- Application functionality may change over time.
- Access to some modules may require authorised accounts.
- Some workflows may not be safely executable in a shared environment.
- Test results will reflect the actual execution performed.
- No affiliation with ShopperStack is implied.

13. Approval and Status

Document Status: Draft – In Progress

This is an independently prepared test plan for learning and portfolio demonstration. It will be refined as testing progresses and actual environment constraints become clear.
