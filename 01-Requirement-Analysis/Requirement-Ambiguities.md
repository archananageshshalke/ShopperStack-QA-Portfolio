Requirement Ambiguities and Clarifications – ShopperStack

1. Purpose

This document records unclear, incomplete or inconsistent statements identified during the initial analysis of the ShopperStack requirement documentation.

The objective is to clarify expected behaviour before finalising test scenarios and test cases.

These observations are requirement-level findings, not confirmed application defects.

2. Identified Ambiguities

ID| Module| Observation| Clarification Required
RA-01| Admin Registration| Requirement documentation lists Male and Female, while the observed registration UI includes Other.| Are all three options supported?
RA-02| Shopper Registration| The documentation mentions account association with Admin or Super Admin without clearly explaining the rules.| Is association mandatory? How is the association selected?
RA-03| Merchant Registration| Company type and address-related descriptions contain inconsistent validation information.| What are the correct field-level validation rules?
RA-04| Payment| The documented navigation steps are not entirely consistent.| What is the correct sequence from address selection to order confirmation?
RA-05| Card Payment| The credit-card workflow contains a reference to a debit-card selection option.| Should the user select a debit or credit card option?
RA-06| Admin and Merchant Login| Some documentation statements use Admin and Merchant terminology inconsistently.| What are the expected permissions and landing pages for each role?
RA-07| Product Management| The available requirement extract ends during Product Name validation.| What are the remaining product field validations?

3. Impact on Testing

Unresolved requirements can lead to:

- Incorrect expected results.
- Incomplete test coverage.
- Invalid test cases.
- Incorrect defect reporting.
- Confusion between intended behaviour and actual application behaviour.

Therefore, these points should be clarified before treating unexpected behaviour as a confirmed defect.

4. Recommended QA Actions

1. Review the original requirement documentation.
2. Compare documented requirements with the observed application interface.
3. Record questions requiring clarification.
4. Obtain confirmation of expected behaviour where possible.
5. Update test scenarios and test cases after clarification.
6. Report application defects only when unexpected behaviour is reproducible against an established expected result.

5. Current Status

Status: Clarification Pending

The observations in this document are based on the available requirement information and initial UI observations. They are subject to revision as further information becomes available.

6. Conclusion

Identifying requirement ambiguities early helps prevent incorrect assumptions during test design and execution.

This document will be updated as additional requirements are reviewed and clarifications become available.
