# Test Cases – Sprint 1

## Step 2 – Data Exploration

---

### TC-S2-01
**Test Case ID:** TC-S2-01  
**Title:** Upload valid CSV file  
**Related Requirement ID:** REQ-S2-01, REQ-S2-02  
**Priority:** High  

**Preconditions:** User is on Step 2 page  

**Test Steps:**
1. Click Upload Dataset  
2. Select valid .csv file  
3. Confirm upload  

**Expected Result:**  
File uploads successfully and dataset summary is displayed.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S2-02
**Test Case ID:** TC-S2-02  
**Title:** Reject non-CSV file  
**Related Requirement ID:** REQ-S2-02, VAL-S2-01  
**Priority:** Critical  

**Preconditions:** User is on Step 2 page  

**Test Steps:**
1. Attempt to upload a .xlsx file  

**Expected Result:**  
Upload is rejected and red error banner appears.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S2-03
**Test Case ID:** TC-S2-03  
**Title:** Reject file larger than 50MB  
**Related Requirement ID:** REQ-S2-03, VAL-S2-02  
**Priority:** Critical  

**Preconditions:** User is on Step 2 page  

**Test Steps:**
1. Attempt to upload file larger than 50MB  

**Expected Result:**  
Upload is blocked and size limit error message displayed.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S2-04
**Test Case ID:** TC-S2-04  
**Title:** Reject dataset with fewer than 10 rows  
**Related Requirement ID:** REQ-S2-04, VAL-S2-03  
**Priority:** High  

**Preconditions:** User uploads small dataset  

**Test Steps:**
1. Upload dataset with 9 rows  

**Expected Result:**  
Validation error displayed and Step 3 remains locked.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S2-05
**Test Case ID:** TC-S2-05  
**Title:** Detect absence of numeric column  
**Related Requirement ID:** REQ-S2-05, VAL-S2-04  
**Priority:** High  

**Preconditions:** Dataset has only categorical columns  

**Test Steps:**
1. Upload dataset  
2. Review validation feedback  

**Expected Result:**  
System displays warning and prevents progression.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S2-06
**Test Case ID:** TC-S2-06  
**Title:** Display column summary  
**Related Requirement ID:** REQ-S2-06  
**Priority:** Medium  

**Test Steps:**
1. Upload valid dataset  

**Expected Result:**  
Column types and missing value summary displayed.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S2-07
**Test Case ID:** TC-S2-07  
**Title:** Display outcome distribution  
**Related Requirement ID:** REQ-S2-06  
**Priority:** Medium  

**Test Steps:**
1. Upload valid dataset  

**Expected Result:**  
Outcome category distribution displayed.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S2-08
**Test Case ID:** TC-S2-08  
**Title:** Detect class imbalance warning  
**Related Requirement ID:** REQ-S2-07  
**Priority:** High  

**Test Steps:**
1. Upload imbalanced dataset  

**Expected Result:**  
Class imbalance warning displayed.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S2-09
**Test Case ID:** TC-S2-09  
**Title:** Step 3 remains locked without Column Mapper Save  
**Related Requirement ID:** REQ-S2-08, VAL-S2-05  
**Priority:** Critical  

**Test Steps:**
1. Upload dataset  
2. Do NOT click Save in Column Mapper  

**Expected Result:**  
Step 3 remains locked and greyed out.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S2-10
**Test Case ID:** TC-S2-10  
**Title:** Step 3 unlocks after Column Mapper Save  
**Related Requirement ID:** REQ-S2-08, REQ-S2-09  
**Priority:** Critical  

**Test Steps:**
1. Upload dataset  
2. Open Column Mapper  
3. Select target column  
4. Click Save  

**Expected Result:**  
Green confirmation message displayed and Step 3 unlocks.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S2-11
**Test Case ID:** TC-S2-11  
**Title:** Reset pipeline after specialty change  
**Related Requirement ID:** REQ-S0-02  
**Priority:** High  

**Test Steps:**
1. Complete Step 2  
2. Change specialty  

**Expected Result:**  
Confirmation popup appears and pipeline resets upon confirmation.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S2-12
**Test Case ID:** TC-S2-12  
**Title:** Cancel specialty change  
**Related Requirement ID:** REQ-S0-02  
**Priority:** Medium  

**Test Steps:**
1. Attempt to change specialty  
2. Click Cancel  

**Expected Result:**  
Pipeline state remains unchanged.

**Actual Result:**  

**Status:** Not Executed  

---

## Step 3 – Data Preparation

---

### TC-S3-01
**Test Case ID:** TC-S3-01  
**Title:** Validate train/test split ratio display  
**Related Requirement ID:** REQ-S3-01, REQ-S3-02  
**Priority:** High  

**Preconditions:** User is on Step 3  

**Test Steps:**
1. Move split ratio slider  
2. Observe displayed ratio  

**Expected Result:**  
Selected split ratio is clearly displayed (e.g., 80% training / 20% testing).

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S3-02
**Test Case ID:** TC-S3-02  
**Title:** Prevent invalid split ratio  
**Related Requirement ID:** VAL-S3-02  
**Priority:** Critical  

**Test Steps:**
1. Attempt to set training ratio to 0%  

**Expected Result:**  
System prevents progression and displays validation warning.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S3-03
**Test Case ID:** TC-S3-03  
**Title:** Apply Z-score normalization correctly  
**Related Requirement ID:** REQ-S3-04, REQ-S3-10, REQ-S3-11  
**Priority:** Critical  

**Test Steps:**
1. Select Z-score normalization  
2. Apply preparation settings  

**Expected Result:**  
Normalization parameters are calculated using training data only and applied to both datasets.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S3-04
**Test Case ID:** TC-S3-04  
**Title:** Verify no scaling when "None" selected  
**Related Requirement ID:** REQ-S3-05, VAL-S3-04  
**Priority:** High  

**Test Steps:**
1. Select "None" normalization  
2. Apply preparation  

**Expected Result:**  
No scaling is applied to training or test data.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S3-05
**Test Case ID:** TC-S3-05  
**Title:** Apply SMOTE only to training data  
**Related Requirement ID:** REQ-S3-06, REQ-S3-07  
**Priority:** Critical  

**Test Steps:**
1. Select SMOTE  
2. Apply preparation  

**Expected Result:**  
SMOTE is applied only to training dataset.  
Test dataset remains unchanged.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S3-06
**Test Case ID:** TC-S3-06  
**Title:** Verify data leakage protection  
**Related Requirement ID:** VAL-S3-05  
**Priority:** Critical  

**Test Steps:**
1. Apply normalization  
2. Inspect normalization logic (technical validation)  

**Expected Result:**  
Normalization parameters are NOT calculated using test data.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S3-07
**Test Case ID:** TC-S3-07  
**Title:** Display before/after comparison  
**Related Requirement ID:** REQ-S3-08  
**Priority:** Medium  

**Test Steps:**
1. Apply preparation settings  

**Expected Result:**  
Side-by-side comparison of dataset before and after preparation is displayed.

**Actual Result:**  

**Status:** Not Executed 

---

## Step 5 – Results

---

### TC-S5-01
**Test Case ID:** TC-S5-01  
**Title:** Display all required performance metrics  
**Related Requirement ID:** REQ-S5-01  
**Priority:** High  

**Preconditions:** Model trained successfully  

**Test Steps:**
1. Navigate to Step 5  

**Expected Result:**  
The following metrics are displayed:
- Accuracy
- Sensitivity
- Specificity
- Precision
- F1 Score
- AUC-ROC

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S5-02
**Test Case ID:** TC-S5-02  
**Title:** Metrics calculated using test dataset only  
**Related Requirement ID:** REQ-S5-02, VAL-S5-05  
**Priority:** Critical  

**Test Steps:**
1. Inspect metric calculation logic (technical validation)  

**Expected Result:**  
Metrics are computed strictly from test dataset.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S5-03
**Test Case ID:** TC-S5-03  
**Title:** Display confusion matrix correctly  
**Related Requirement ID:** REQ-S5-03  
**Priority:** High  

**Test Steps:**
1. Navigate to Step 5  

**Expected Result:**  
2x2 confusion matrix displays:
- True Positive
- True Negative
- False Positive
- False Negative

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S5-04
**Test Case ID:** TC-S5-04  
**Title:** Validate confusion matrix totals  
**Related Requirement ID:** VAL-S5-03  
**Priority:** Critical  

**Test Steps:**
1. Sum confusion matrix values  

**Expected Result:**  
Sum equals total number of test samples.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S5-05
**Test Case ID:** TC-S5-05  
**Title:** Trigger amber warning when Sensitivity < 70%  
**Related Requirement ID:** REQ-S5-04  
**Priority:** High  

**Test Steps:**
1. Use model configuration with Sensitivity below 70%  

**Expected Result:**  
Amber warning message displayed.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S5-06
**Test Case ID:** TC-S5-06  
**Title:** Trigger red alert when Sensitivity < 50%  
**Related Requirement ID:** REQ-S5-05  
**Priority:** Critical  

**Test Steps:**
1. Use model configuration with Sensitivity below 50%  

**Expected Result:**  
Red critical banner displayed.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S5-07
**Test Case ID:** TC-S5-07  
**Title:** Disable certificate generation when Sensitivity < 50%  
**Related Requirement ID:** REQ-S5-09  
**Priority:** Critical  

**Test Steps:**
1. Trigger red alert condition  
2. Attempt to generate certificate  

**Expected Result:**  
Certificate generation is blocked.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S5-08
**Test Case ID:** TC-S5-08  
**Title:** Display warning when AUC < 0.75  
**Related Requirement ID:** REQ-S5-07  
**Priority:** High  

**Test Steps:**
1. Use model configuration with AUC below 0.75  

**Expected Result:**  
Separation warning message displayed.

**Actual Result:**  

**Status:** Not Executed   

---

## Step 7 – Ethics & Bias

---

### TC-S7-01
**Test Case ID:** TC-S7-01  
**Title:** Display subgroup performance table (gender + age groups)  
**Related Requirement ID:** REQ-S7-01  
**Priority:** High  

**Preconditions:** Model results are available (Step 5 completed)  

**Test Steps:**
1. Navigate to Step 7  
2. Locate subgroup performance table  

**Expected Result:**  
Table displays metrics (Accuracy, Sensitivity, Specificity) for:
- Male
- Female
- Age groups: 18–60, 61–75, 76+

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S7-02
**Test Case ID:** TC-S7-02  
**Title:** Calculate subgroup metrics using test dataset only  
**Related Requirement ID:** VAL-S7-02  
**Priority:** Critical  

**Preconditions:** Test dataset is available  

**Test Steps:**
1. Navigate to Step 7  
2. Verify subgroup metrics calculation source (technical validation / implementation review)  

**Expected Result:**  
Subgroup metrics are computed strictly from the test dataset (not training).

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S7-03
**Test Case ID:** TC-S7-03  
**Title:** Trigger bias warning when subgroup sensitivity is >10 points lower  
**Related Requirement ID:** REQ-S7-03  
**Priority:** Critical  

**Preconditions:** Use a dataset/model configuration where a subgroup sensitivity gap exists  

**Test Steps:**
1. Navigate to Step 7  
2. Compare subgroup sensitivity values to overall sensitivity  

**Expected Result:**  
Red bias warning banner appears when any subgroup sensitivity is more than 10 percentage points lower than overall sensitivity.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S7-04
**Test Case ID:** TC-S7-04  
**Title:** No bias warning when sensitivity gap is within threshold  
**Related Requirement ID:** REQ-S7-03  
**Priority:** High  

**Preconditions:** Use dataset/model where subgroup sensitivity differences are within 10 points  

**Test Steps:**
1. Navigate to Step 7  
2. Observe bias warning status  

**Expected Result:**  
No red bias warning banner is shown.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S7-05
**Test Case ID:** TC-S7-05  
**Title:** EU AI Act checklist shows pre-checked items  
**Related Requirement ID:** REQ-S7-05  
**Priority:** Medium  

**Preconditions:** Step 2 completed (data source documented), Step 6 completed (explanations available)  

**Test Steps:**
1. Navigate to Step 7  
2. Locate EU AI Act checklist  

**Expected Result:**  
Two checklist items are pre-checked:
- Model outputs include explanations (Step 6)
- Training data source is documented (Step 2)

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S7-06
**Test Case ID:** TC-S7-06  
**Title:** User can manually confirm remaining checklist items  
**Related Requirement ID:** REQ-S7-06  
**Priority:** Medium  

**Test Steps:**
1. Navigate to Step 7  
2. Toggle remaining checklist items  

**Expected Result:**  
User can check/uncheck remaining items and changes are reflected immediately.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S7-07
**Test Case ID:** TC-S7-07  
**Title:** Show under-representation warning when a group is under-represented >15 points  
**Related Requirement ID:** REQ-S7-07  
**Priority:** High  

**Preconditions:** Use dataset with a known demographic imbalance  

**Test Steps:**
1. Navigate to Step 7  
2. Review training data representation chart  
3. Observe warnings  

**Expected Result:**  
Warning banner appears if any group is under-represented by more than 15 percentage points.

**Actual Result:**  

**Status:** Not Executed  

---

### TC-S7-08
**Test Case ID:** TC-S7-08  
**Title:** Handle missing demographic columns gracefully  
**Related Requirement ID:** VAL-S7-01  
**Priority:** High  

**Preconditions:** Dataset missing gender and/or age columns  

**Test Steps:**
1. Train model with dataset lacking demographic columns  
2. Navigate to Step 7  

**Expected Result:**  
System displays clear message stating which required demographic fields are missing and subgroup calculations are not shown.

**Actual Result:**  

**Status:** Not Executed  