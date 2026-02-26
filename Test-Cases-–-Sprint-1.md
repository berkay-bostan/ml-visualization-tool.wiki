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