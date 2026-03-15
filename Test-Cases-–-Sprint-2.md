# Test Cases – Sprint 2

## Step 2 – Data Exploration

### TC-S2-10
**Related User Story:** US-010  
**Title:** Select target variable successfully  
**Preconditions:** A valid dataset is loaded in Step 2  
**Steps:**  
1. Open the target variable selection control  
2. Select a valid target column  
3. Save the selection  

**Expected Result:**  
The selected column is marked as the target variable successfully.  

**Status:** Not Executed

---

### TC-S2-11
**Related User Story:** US-011  
**Title:** Prevent navigation to Step 3 without selecting target variable  
**Preconditions:** A valid dataset is loaded but no target variable is selected  
**Steps:**  
1. Attempt to navigate to Step 3  

**Expected Result:**  
Navigation is blocked and a warning or validation message is displayed.  

**Status:** Not Executed

---

### TC-S2-12
**Related User Story:** US-011  
**Title:** Allow navigation to Step 3 after selecting target variable  
**Preconditions:** A valid dataset is loaded and a target variable is selected  
**Steps:**  
1. Select a valid target variable  
2. Attempt to navigate to Step 3  

**Expected Result:**  
Step 3 becomes accessible.  

**Status:** Not Executed

---

## Step 3 – Data Preparation

### TC-S3-10
**Related User Story:** US-012  
**Title:** Select missing value handling strategy  
**Preconditions:** Step 3 is accessible  
**Steps:**  
1. Open missing value handling options  
2. Select one strategy (Mean / Median / Remove rows)  

**Expected Result:**  
The selected strategy is accepted and displayed as active.  

**Status:** Not Executed

---

### TC-S3-11
**Related User Story:** US-013  
**Title:** Apply normalization or scaling option  
**Preconditions:** Step 3 is accessible  
**Steps:**  
1. Open normalization options  
2. Select Z-score / Min-Max / None  
3. Apply the preprocessing settings  

**Expected Result:**  
The selected normalization method is applied successfully.  

**Status:** Not Executed

---

### TC-S3-12
**Related User Story:** US-014  
**Title:** Configure train-test split ratio  
**Preconditions:** Step 3 is accessible  
**Steps:**  
1. Move the train-test split slider  
2. Observe the displayed split ratio  

**Expected Result:**  
The displayed ratio updates correctly according to the slider position.  

**Status:** Not Executed

---

### TC-S3-13
**Related User Story:** US-015  
**Title:** Allow navigation to Step 4 after preprocessing  
**Preconditions:** Target variable is selected and preprocessing settings are applied  
**Steps:**  
1. Complete preprocessing configuration  
2. Click Apply  
3. Attempt to navigate to Step 4  

**Expected Result:**  
Step 4 becomes accessible only after preprocessing is completed successfully.  

**Status:** Not Executed