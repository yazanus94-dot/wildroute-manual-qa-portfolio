# WildRoute – Manual Software QA Testing Portfolio

## 1. Project Overview

This repository is an independently developed manual software quality assurance (QA) portfolio project. It documents a QA strategy, reusable test case templates, bug report templates, and reporting formats for a web application similar in scope to the publicly available WildRoute application.

The repository is intended to demonstrate practical manual testing knowledge, documentation skills, and QA process understanding. It does not claim that any tests were executed, defects were discovered, or screenshots were collected unless explicitly stated.

## 2. Application Under Test

- **Application Name:** WildRoute
- **Application Type:** Web application
- **Reference URL:** https://wildroute-bice.vercel.app/
- **Testing Type:** Interactive manual browser testing using Playwright/Chromium (not a full automated test suite)

The original application and any original test evidence belong to their respective authors. This repository references the application for context only.

## 3. Testing Objectives

- Verify expected user-facing behavior.
- Validate navigation, forms, and UI elements.
- Identify potential functional, UI, usability, and validation defects.
- Document defects with clear reproduction steps and classification.
- Provide reusable QA documentation templates.

## 4. Testing Scope

### In Scope

- Homepage and navigation
- Page links and buttons
- Forms and input fields
- Input validation and error handling
- UI layout and visual consistency
- Responsive behavior (desktop, tablet, mobile)
- Cross-browser compatibility
- Negative and boundary value scenarios

### Out of Scope

- Performance and load testing
- Security and penetration testing
- Database and server-side testing
- Source code review
- Automated testing

## 5. Testing Methodology

The following manual testing techniques are represented in the templates and strategy:

- Functional Testing
- UI Testing
- Regression Testing
- Negative Testing
- Boundary Value Analysis
- Equivalence Partitioning
- Form Validation Testing
- Navigation Testing
- Cross-Browser Testing
- Responsive Testing
- Defect Reporting
- Severity and Priority Classification

## 6. Test Environment

| Item | Details |
| --- | --- |
| Testing Method | Interactive manual browser testing using Playwright/Chromium (not an automated test suite) |
| Operating System | Windows |
| Browser | Chromium (Playwright) |
| Viewport | 1366 x 900 |
| Application URL | https://wildroute-bice.vercel.app/ |
| Evidence | Screenshots captured on 2026-11-28 |

## 7. Test Cases

Template location: `Test-Cases/test-cases.xlsx`

The test case template includes:

- Test Case ID
- Testing Type
- Test Case Title
- Preconditions
- Steps
- Expected Result
- Actual Result
- Status

Status values: Pass, Fail, Not Tested, To Be Tested.

## 8. Bug Reporting

Template location: `Bug-Reports/bug-reports.xlsx`

Each bug report includes:

- Bug ID
- Title
- Description
- Steps to Reproduce
- Expected Result
- Actual Result
- Severity
- Priority
- Status
- Evidence reference

## 9. Test Execution Summary

A limited manual exploration was performed on 2026-11-28 using Chromium.

- Total test cases: 8
- Passed: 6
- Failed: 2
- Blocked: 0

Failed cases relate to product and tour catalog loading states. These are recorded as failed test results because the expected catalog items were not visible during the observed session. They are not classified as confirmed application defects because the behavior may depend on backend data or asynchronous loading. Backend/data verification is required before defect classification.

## 10. Defect Classification

### Severity

- Critical
- High
- Medium
- Low

### Priority

- P1
- P2
- P3
- P4

## 11. Screenshots and Evidence

Screenshots captured during the 2026-11-28 manual exploration session:

- [home.png](Screenshots/home.png)
- [products.png](Screenshots/products.png)
- [tours.png](Screenshots/tours.png)
- [about.png](Screenshots/about.png)
- [admin.png](Screenshots/admin.png)

## 12. Skills Demonstrated

- Manual software testing concepts
- Test case design
- Test documentation
- Bug reporting
- QA process documentation
- Boundary value and equivalence partitioning
- Cross-browser and responsive testing concepts

## 13. Project Attribution

- **Portfolio owner:** https://github.com/yazanus94-dot
- **Original reference repository:** https://github.com/BashMadushani/manual-qa-wildroute
- **Reference author:** Sapna Madushani (BashMadushani)

This repository is an independent QA documentation portfolio. It is not a copy of the original repository. Original test cases, bug reports, screenshots, and reports from the reference repository are not redistributed here because the original repository does not include a license permitting redistribution.

## 14. Notes

- No original personal contact information is included.
- No secrets, credentials, or private data are included.
- No original test results are represented as my own.