Shopper Registration – Detailed Test Cases

1. Test Case Information

Field| Details
Project| ShopperStack QA Portfolio
Module| Shopper Registration
Reference| ShopperStack Requirement Document
Test Type| Functional Testing
Test Design Techniques| Equivalence Partitioning, Boundary Value Analysis, Negative Testing
Execution Status| Not Executed

2. Preconditions

1. ShopperStack application is accessible.
2. Shopper Registration page is available.
3. A suitable test email and phone number are prepared.
4. Test data does not contain real personal or sensitive information.
5. Registration rules are reviewed before execution.

3. Test Cases

TC-REG-001: Verify Shopper Registration Page

Field| Details
Scenario ID| SS-REG-001
Priority| High
Preconditions| Application is accessible.
Test Data| N/A

Steps:

1. Open ShopperStack.
2. Navigate to Shopper Registration.
3. Observe the registration page.

Expected Result: Shopper Registration page should be displayed with the required registration fields.

Actual Result: Not Executed

Status: Not Executed

---

TC-REG-002: Register with Valid Details

Field| Details
Scenario ID| SS-REG-002
Priority| High
Preconditions| Registration page is accessible and test data is available.
Test Data| Valid first name, last name, gender, phone, unique email, password and confirmation.

Steps:

1. Open Shopper Registration.
2. Enter a valid first name.
3. Enter a valid last name.
4. Select a gender option supported by the application.
5. Enter a valid phone number.
6. Enter a unique valid email address.
7. Enter a password satisfying documented rules.
8. Enter the matching confirmation password.
9. Accept the terms and conditions.
10. Submit the registration form.

Expected Result: Registration should complete successfully and display an appropriate confirmation.

Actual Result: Not Executed

Status: Not Executed

---

TC-REG-003: Verify First Name Mandatory Validation

Field| Details
Scenario ID| SS-REG-003
Priority| High
Preconditions| Registration page is accessible.
Test Data| First Name: Empty

Steps:

1. Open Shopper Registration.
2. Leave First Name empty.
3. Enter valid data in other mandatory fields.
4. Submit the form.

Expected Result: Application should prevent submission and display an appropriate mandatory-field validation message.

Actual Result: Not Executed

Status: Not Executed

---

TC-REG-004: Verify Last Name Mandatory Validation

Field| Details
Scenario ID| SS-REG-004
Priority| High
Preconditions| Registration page is accessible.
Test Data| Last Name: Empty

Steps:

1. Open Shopper Registration.
2. Leave Last Name empty.
3. Enter valid data in other mandatory fields.
4. Submit the form.

Expected Result: Application should prevent submission and display an appropriate mandatory-field validation message.

Actual Result: Not Executed

Status: Not Executed

---

TC-REG-005: Verify First Name Length Validation

Field| Details
Scenario ID| SS-REG-005
Priority| Medium
Preconditions| Registration page is accessible.
Test Data| Boundary values: 2, 3, 20 and 21 characters.

Steps:

1. Enter a first name with 2 characters.
2. Observe the validation.
3. Enter a first name with 3 characters.
4. Observe the validation.
5. Repeat with 20 and 21 characters.

Expected Result: According to the documented requirement, names should contain between 3 and 20 characters.

Actual Result: Not Executed

Status: Not Executed

---

TC-REG-006: Verify First Name Character Validation

Field| Details
Scenario ID| SS-REG-006
Priority| Medium
Preconditions| Registration page is accessible.
Test Data| Alphabetic name, numeric characters and special characters.

Steps:

1. Enter an alphabetic name.
2. Observe the field behaviour.
3. Enter numeric characters.
4. Observe the field behaviour.
5. Enter special characters.
6. Observe the field behaviour.

Expected Result: The application should accept and reject values according to the documented name validation rules.

Actual Result: Not Executed

Status: Not Executed

---

TC-REG-007: Verify Valid Phone Number

Field| Details
Scenario ID| SS-REG-007
Priority| High
Preconditions| Registration page is accessible.
Test Data| A reserved test number matching the documented 10-digit format and starting digit rules.

Steps:

1. Enter a valid 10-digit test phone number.
2. Complete other required fields.
3. Observe phone field validation.

Expected Result: A phone number satisfying the documented format should be accepted.

Actual Result: Not Executed

Status: Not Executed

---

TC-REG-008: Verify Invalid Phone Number

Field| Details
Scenario ID| SS-REG-008
Priority| High
Preconditions| Registration page is accessible.
Test Data| Invalid length, unsupported starting digit and alphabetic input.

Steps:

1. Enter a phone number with fewer than 10 digits.
2. Observe validation.
3. Enter a phone number with more than 10 digits.
4. Observe validation.
5. Enter a number with an unsupported starting digit.
6. Observe validation.
7. Enter alphabetic characters if the field allows input.

Expected Result: Invalid phone numbers should be rejected according to the documented rules.

Actual Result: Not Executed

Status: Not Executed

---

TC-REG-009: Verify Email Format Validation

Field| Details
Scenario ID| SS-REG-009
Priority| High
Preconditions| Registration page is accessible.
Test Data| Valid email, missing @ symbol, missing domain and email containing spaces.

Steps:

1. Enter a valid email address.
2. Observe field validation.
3. Enter an email without an @ symbol.
4. Observe field validation.
5. Enter an email without a valid domain.
6. Observe field validation.
7. Enter an email containing spaces.
8. Observe field validation.

Expected Result: Only email addresses satisfying the application's documented email validation rules should be accepted.

Actual Result: Not Executed

Status: Not Executed

---

TC-REG-010: Verify Password Confirmation

Field| Details
Scenario ID| SS-REG-010
Priority| High
Preconditions| Registration page is accessible.
Test Data| Password and mismatching confirmation password.

Steps:

1. Enter a password satisfying the documented rules.
2. Enter a different value in Confirm Password.
3. Submit the form.

Expected Result: Application should identify the mismatch and prevent registration.

Actual Result: Not Executed

Status: Not Executed

---

TC-REG-011: Verify Password Complexity

Field| Details
Scenario ID| SS-REG-011
Priority| High
Preconditions| Registration page is accessible.
Test Data| Passwords with missing uppercase, missing special character, missing numeric character and invalid length.

Steps:

1. Enter a password without an uppercase character.
2. Observe validation.
3. Enter a password without a special character.
4. Observe validation.
5. Enter a password without a numeric character.
6. Observe validation.
7. Test values outside the documented 6–10 character length.

Expected Result: Passwords should satisfy the documented length and complexity rules.

Actual Result: Not Executed

Status: Not Executed

---

TC-REG-012: Verify Terms and Conditions Validation

Field| Details
Scenario ID| SS-REG-012
Priority| High
Preconditions| Registration page is accessible.
Test Data| Terms checkbox left unchecked.

Steps:

1. Complete all mandatory registration fields with valid test data.
2. Leave the terms checkbox unchecked.
3. Submit the form.

Expected Result: Registration should not proceed without the required terms acceptance.

Actual Result: Not Executed

Status: Not Executed

---

4. Execution Summary

Metric| Value
Total Test Cases| 12
Executed| 0
Passed| 0
Failed| 0
Blocked| 0
Not Executed| 12

5. Important Notes

- Expected results are based on the available requirement documentation.
- Any unclear behaviour should be recorded for clarification.
- No test case is considered passed or failed until actual execution.
- Use safe, authorised test data only.
- Registration attempts should not create unnecessary accounts in a shared environment.
