# Risk Register – Sprint 1

This document identifies potential risks that may affect the ML Visualization Tool project during Sprint 1.

---

## Risk Rating Scale

- Probability: Low / Medium / High
- Impact: Low / Medium / High
- Risk Level = Combined assessment based on impact and probability

---

## Identified Risks

### RISK-01 – Step Locking Logic Misimplementation
**Description:** Incorrect implementation of step unlocking logic may cause progression issues.  
**Probability:** Medium  
**Impact:** High  
**Mitigation:** Define clear unlocking conditions in requirements and validate during UI review.

---

### RISK-02 – Column Mapper Dependency Failure
**Description:** Step 3 may unlock without proper Column Mapper confirmation.  
**Probability:** Medium  
**Impact:** High  
**Mitigation:** Explicit validation rule (REQ-S2-08 & VAL-S2-05).

---

### RISK-03 – Incomplete Validation Rules
**Description:** Missing validation cases (e.g., file format, size, minimum rows) may cause rework in later sprints.  
**Probability:** High  
**Impact:** High  
**Mitigation:** Early validation behaviour specification in Sprint 1.

---

### RISK-04 – Ambiguous Acceptance Criteria
**Description:** User stories may lack measurable acceptance criteria.  
**Probability:** Medium  
**Impact:** Medium  
**Mitigation:** QA refinement sessions with Product Owner.

---

### RISK-05 – Metric Threshold Confusion (Future Risk)
**Description:** Performance metric thresholds (e.g., Sensitivity < 70%) may be inconsistently implemented.  
**Probability:** Medium  
**Impact:** High  
**Mitigation:** Document performance validation rules before development begins.

---

## Risk Review Plan

Risks will be reviewed:
- During Sprint Planning
- Mid-Sprint Check
- Sprint Review

New risks will be added continuously.