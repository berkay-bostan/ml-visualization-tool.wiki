# Test Cases – Sprint 2

## Step 2 – Data Exploration

### TC-S2-01
**Title:** Upload valid CSV file  
**Preconditions:** User is on Step 2  
**Steps:** Upload a valid CSV file under 50MB with at least 10 rows and one numeric column  
**Expected Result:** File uploads successfully, success banner appears, dataset summary is shown  
**Status:** Not Executed

### TC-S2-02
**Title:** Reject non-CSV file  
**Preconditions:** User is on Step 2  
**Steps:** Attempt to upload a non-CSV file  
**Expected Result:** Upload is rejected and red error banner appears  
**Status:** Not Executed

### TC-S2-03
**Title:** Reject file larger than 50MB  
**Preconditions:** User is on Step 2  
**Steps:** Attempt to upload a CSV file larger than 50MB  
**Expected Result:** Upload is blocked and size limit error is displayed  
**Status:** Not Executed

### TC-S2-04
**Title:** Reject dataset with fewer than 10 rows  
**Preconditions:** User is on Step 2  
**Steps:** Upload a CSV dataset with fewer than 10 rows  
**Expected Result:** Validation error appears and Step 3 remains locked  
**Status:** Not Executed

### TC-S2-05
**Title:** Reject dataset without numeric columns  
**Preconditions:** User is on Step 2  
**Steps:** Upload a dataset with no numeric columns  
**Expected Result:** Validation error appears and Step 3 remains locked  
**Status:** Not Executed

### TC-S2-06
**Title:** Save Column Mapper successfully  
**Preconditions:** Valid dataset is loaded  
**Steps:** Open Column Mapper, select target column, click Save  
**Expected Result:** Green confirmation message appears and Step 3 unlocks  
**Status:** Not Executed

### TC-S2-07
**Title:** Keep Step 3 locked before Column Mapper save  
**Preconditions:** Valid dataset is loaded  
**Steps:** Do not save Column Mapper  
**Expected Result:** Step 3 stays locked  
**Status:** Not Executed

## Step 3 – Data Preparation

### TC-S3-01
**Title:** Change missing value handling option  
**Preconditions:** Step 3 is unlocked  
**Steps:** Select Median / Mode / Remove rows  
**Expected Result:** Selected option is applied successfully  
**Status:** Not Executed

### TC-S3-02
**Title:** Change normalization option  
**Preconditions:** Step 3 is unlocked  
**Steps:** Select Z-score / Min-Max / None  
**Expected Result:** Selected normalization option is applied  
**Status:** Not Executed

### TC-S3-03
**Title:** Adjust train-test split slider  
**Preconditions:** Step 3 is unlocked  
**Steps:** Move train-test split slider  
**Expected Result:** Displayed ratio updates correctly  
**Status:** Not Executed

### TC-S3-04
**Title:** Apply preparation settings  
**Preconditions:** Step 3 is unlocked  
**Steps:** Select preprocessing options and click Apply  
**Expected Result:** Preparation is applied and success feedback is shown  
**Status:** Not Executed

### TC-S3-05
**Title:** Display before/after charts  
**Preconditions:** Preparation applied successfully  
**Steps:** Review Step 3 output area  
**Expected Result:** Before/after normalization or class balance charts are displayed  
**Status:** Not Executed