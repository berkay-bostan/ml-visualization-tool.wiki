# Test Strategy v1.0 – Sprint 1

## 1. Purpose

This document defines the Quality Assurance strategy for Sprint 1 (Foundation & Design phase) of the ML Visualization Tool project.

The purpose of this strategy is to ensure that all functional requirements extracted from the User Guide are testable, validated, and properly documented before development progresses.

---

## 2. Scope of Testing (Sprint 1)

The following areas are in scope:

- Requirement validation
- UI behaviour validation (based on wireframes)
- Step navigation logic validation
- Step locking and unlocking rules
- Data upload validation rules
- Error and warning behaviour specification
- Documentation consistency review

---

## 3. Out of Scope (Sprint 1)

The following areas are not covered in this sprint:

- AI model performance testing
- Bias detection accuracy validation
- Performance testing (load / stress)
- Security penetration testing
- Deployment validation

These areas will be addressed in later sprints.

---

## 4. Test Levels

Testing in Sprint 1 will include:

### 4.1 Requirement Testing
Verification that all functional requirements are clearly defined and testable.

### 4.2 Functional Validation
Validation of system behaviour based on documented rules.

### 4.3 UI & Flow Validation
Verification of:
- Step progression logic
- Locked step behaviour
- Reset behaviour
- User feedback messages

### 4.4 Documentation Testing
Cross-check between:
- User Guide
- Extracted Requirements
- Acceptance Criteria (when available)

---

## 5. Risk-Based Testing Approach

The QA approach prioritises high-risk areas, including:

- Step locking logic
- Column Mapper dependency
- Dataset validation rules
- Warning and error handling behaviour
- Metric threshold logic (future sprint risk)

Risk mitigation is documented in the Risk Register.

---

## 6. Definition of Done (QA Perspective)

A feature is considered QA-approved when:

- Functional requirements are documented
- Acceptance criteria are defined
- Validation behaviour is specified
- No critical logical gaps exist
- Documentation is updated accordingly

---

## 7. Deliverables (Sprint 1)

QA deliverables for this sprint:

- Requirements (QA Extracted) – Sprint 1
- Error & Validation Behaviour Specifications
- Test Strategy v1.0
- Initial Risk Register
- Sprint 1 QA Report (template prepared)

---

## 8. Approval

This Test Strategy will be reviewed and updated at the end of Sprint 1 during the Sprint Review meeting.