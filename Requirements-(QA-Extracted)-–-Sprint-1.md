# Requirements (QA Extracted) – Sprint 1

This document contains all testable requirements extracted from the User Guide before user stories are finalized.

---

## Step 0 – Specialty Selection

## Step 1 – Clinical Context

## Step 2 – Data Exploration

### Functional Requirements

**REQ-S2-01**  
The system must allow the user to either:
- Use the built-in example dataset  
OR  
- Upload a custom CSV file.

**REQ-S2-02**  
Uploaded file must be in .csv format.

**REQ-S2-03**  
Uploaded file must not exceed 50 MB.

**REQ-S2-04**  
Dataset must contain at least 10 rows (patients).

**REQ-S2-05**  
Dataset must contain at least one numeric measurement column.

**REQ-S2-06**  
After loading data, the system must display:
- Column summary (data type, missing values)
- Outcome distribution breakdown

**REQ-S2-07**  
If one outcome class is significantly rarer than the other, the system must display a class imbalance warning.

**REQ-S2-08**  
Step 3 must remain locked until:
- The user opens Column Mapper  
- Selects the target column  
- Clicks Save  

**REQ-S2-09**  
After saving Column Mapper, a green confirmation message must be displayed.

**REQ-S2-10**  
If Column Mapper is not saved, Step 3 must remain inaccessible.

## Step 3 – Data Preparation

## Step 4 – Model & Parameters

## Step 5 – Results

## Step 6 – Explainability

## Step 7 – Ethics & Bias