# Sprint 2 QA Report

## Overview

This report summarizes the quality assurance activities performed during Sprint 2.  
The focus of this sprint was validating Step 2 (Data Exploration) and Step 3 (Data Preparation) functionalities.

---

## Tested Features

The following user stories were tested:

- US-010 — Select target variable for prediction
- US-011 — Prevent navigation to Step 3 without selecting target variable
- US-012 — Select missing value handling strategy
- US-013 — Apply normalization or scaling
- US-014 — Configure train-test split ratio
- US-015 — Allow navigation to Step 4 after preprocessing

---

## Test Execution Summary

| Metric | Value |
|------|------|
| Total Test Cases | 7 |
| Passed | 7 |
| Failed | 0 |
| Blocked | 0 |
| Pass Rate | 100% |

---

## Defects Summary

No defects were identified during Sprint 2 testing.

All features behaved according to their acceptance criteria.

---

## Validation Coverage

All functional user stories in Sprint 2 were covered by test cases.

| Story Coverage | Status |
|------|------|
| US-010 to US-015 | Fully Covered |

---

## Key Observations

- Target variable selection works correctly and enforces workflow constraints.
- Step 3 access is properly restricted until required inputs are completed.
- Missing value handling strategies function as expected.
- Normalization and scaling options apply successfully.
- Train-test split configuration updates correctly.
- Navigation to Step 4 is only allowed after preprocessing is completed.

---

## Risks & Issues

No critical or major risks were identified.

Minor risks to monitor in future sprints:
- Edge cases with unusual datasets (e.g., extreme values, large datasets)
- Performance impact with larger datasets

---

## QA Conclusion

All Sprint 2 features have been successfully tested and validated.

The system meets all defined acceptance criteria and quality standards.

Sprint 2 is approved from a QA perspective and is ready for progression to the next sprint.