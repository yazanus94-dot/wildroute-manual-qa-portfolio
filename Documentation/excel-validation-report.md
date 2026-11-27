# Excel Validation Report

## Test-Cases/test-cases.xlsx

- Worksheet name: `Test Cases`
- Header row: TC ID, Testing Type, Test Case Title, Preconditions, Steps, Expected Result, Actual Result, Status, Evidence
- Data rows: 8

| TC ID | Testing Type | Status | Evidence |
| --- | --- | --- | --- |
| TC-001 | Functional Testing | Pass | Screenshots/home.png |
| TC-002 | Navigation Testing | Pass | Screenshots/home.png |
| TC-003 | Functional Testing | Pass | Screenshots/products.png |
| TC-004 | Functional Testing | Fail | Screenshots/products.png |
| TC-005 | Functional Testing | Pass | Screenshots/tours.png |
| TC-006 | Functional Testing | Fail | Screenshots/tours.png |
| TC-007 | Functional Testing | Pass | Screenshots/about.png |
| TC-008 | Functional Testing | Pass | Screenshots/admin.png |

Counts: 6 Pass, 2 Fail, 0 Blocked.

## Bug-Reports/bug-reports.xlsx

- Worksheet name: `Bug Reports`
- Header row: Bug ID, Title, Description, Steps to Reproduce, Expected Result, Actual Result, Severity, Priority, Status, Evidence
- Data rows: 0
- Defect records: None (no confirmed defects recorded)

## Workbook metadata

- Test-Cases creator: openpyxl (default)
- Test-Cases title: None
- Bug-Reports creator: openpyxl (default)
- Bug-Reports title: None
- No personal information found in workbook properties.

## Cross-check with Test-Reports/test-report.md

- Total test cases: 8 (matches)
- Passed: 6 (matches)
- Failed: 2 (matches)
- Blocked: 0 (matches)