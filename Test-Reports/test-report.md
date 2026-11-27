# Test Report

## Project Overview

Portfolio QA documentation for the WildRoute web application.

## Testing Objective

Verify expected user-facing behavior and document defects.

## Testing Scope

See README.md.

## Test Environment

- Operating System: Windows
- Browser: Chromium via Playwright (interactive manual exploration, not automated assertions)
- Viewports: 1366x900
- Application URL: https://wildroute-bice.vercel.app/

## Test Execution Summary

- Total test cases: 8
- Passed: 6
- Failed: 2
- Blocked: 0
- Not Tested: 0

Failed cases:
- TC-004: Product catalog displayed 0 items / loading state.
- TC-006: Tour listings displayed 0 expeditions / loading state.

## Defect Summary

No confirmed defects were recorded. The catalog loading observations require backend/data verification before classification as defects.

## Observations

- Homepage, navigation, About, and Admin pages loaded successfully.
- Products and Tours pages remained in a loading/empty state during the observed session.

## Recommendations

- Verify whether product/tour data exists in the backend.
- Re-test after data is available.
- Add screenshots as evidence for any confirmed failures.

## Conclusion

This repository now contains verified, limited manual test execution results. It does not claim full application coverage.