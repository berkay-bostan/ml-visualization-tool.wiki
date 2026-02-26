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

### Error & Validation Behaviour

**VAL-S2-01**  
If the uploaded file is not in .csv format:  
- The system must reject the file  
- Display a red error banner  
- Provide clear message: "Invalid file format. Please upload a CSV file."

**VAL-S2-02**  
If file size exceeds 50MB:  
- Upload must be blocked  
- Display error message explaining size limit

**VAL-S2-03**  
If dataset has fewer than 10 rows:  
- Show validation error  
- Prevent user from proceeding

**VAL-S2-04**  
If no numeric column exists:  
- Display warning  
- Prevent progression to Step 3

**VAL-S2-05**  
If Column Mapper is not saved:  
- Step 3 remains visually locked (greyed out)  
- Tooltip message: "Complete Column Mapper to unlock Step 3."

## Step 3 – Data Preparation

### Functional Requirements

**REQ-S3-01**  
The system must allow the user to define the train/test split ratio using a slider.

**REQ-S3-02**  
The system must clearly display the selected split ratio (e.g., 80% training / 20% testing).

**REQ-S3-03**  
The system must provide options for handling missing values:
- Median (recommended)
- Mode
- Remove patients

**REQ-S3-04**  
The system must provide normalization options:
- Z-score
- Min-Max
- None

**REQ-S3-05**  
Normalization must be applied only if Z-score or Min-Max is selected.

**REQ-S3-06**  
If class imbalance is detected, the system must provide the option to apply SMOTE.

**REQ-S3-07**  
SMOTE must be applied only to training data and never to test data.

**REQ-S3-08**  
After clicking "Apply Preparation Settings", the system must display a side-by-side comparison of data before and after preparation.

**REQ-S3-09**  
The system must split the dataset into training and testing sets before model training.

**REQ-S3-10**  
Normalization parameters (mean, std, min, max) must be calculated using training data only.

**REQ-S3-11**  
The same normalization parameters must be applied to the test dataset.

---

### Error & Validation Behaviour

**VAL-S3-01**  
If no preparation method is selected, default settings must be applied automatically.

**VAL-S3-02**  
If invalid split ratio is selected (e.g., 0% training), the system must prevent progression and display validation warning.

**VAL-S3-03**  
If SMOTE is applied without class imbalance, the system should display informational warning.

**VAL-S3-04**  
If normalization is set to "None", no scaling must be applied to either training or testing data.

**VAL-S3-05 – Data Leakage Protection Rule**  
The system must ensure that normalization parameters are NOT calculated using test data.

Violation of this rule must be considered a critical defect.

## Step 4 – Model & Parameters

## Step 5 – Results

### Functional Requirements

**REQ-S5-01**  
The system must display the following performance metrics:
- Accuracy
- Sensitivity
- Specificity
- Precision
- F1 Score
- AUC-ROC

**REQ-S5-02**  
The system must calculate performance metrics using only the test dataset.

**REQ-S5-03**  
The system must display a 2x2 confusion matrix with clearly labeled:
- True Positive
- True Negative
- False Positive
- False Negative

**REQ-S5-04**  
If Sensitivity < 70%, the system must display an amber warning message.

**REQ-S5-05**  
If Sensitivity < 50%, the system must display a red critical alert banner.

**REQ-S5-06**  
If Accuracy < 65%, the system must display a reliability warning.

**REQ-S5-07**  
If AUC < 0.75, the system must display a separation warning.

**REQ-S5-08**  
All warning messages must clearly explain the clinical implication.

**REQ-S5-09**  
If Sensitivity < 50%, certificate generation must be disabled.

---

### Error & Validation Behaviour

**VAL-S5-01**  
If metric values cannot be calculated (e.g., division by zero), the system must display a clear calculation error message.

**VAL-S5-02**  
If no model has been trained, the Results page must not display performance metrics.

**VAL-S5-03**  
Confusion matrix values must sum correctly to total test sample size.

**VAL-S5-04**  
Metric values must be rounded consistently (e.g., 2 decimal places).

**VAL-S5-05 – Test Data Protection Rule**  
Performance metrics must be calculated strictly using test data.  
Using training data for metric calculation must be considered a critical defect.

## Step 6 – Explainability

## Step 7 – Ethics & Bias