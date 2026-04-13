

---

## 🔹 Step 6 – Explainability Requirements

- The system shall display a feature importance chart with values between **0.00 and 1.00**
- The feature importance chart shall be **sorted in descending order**
- Feature names shall be displayed using **clinical terms** (not raw database column names)

- The system shall provide a **patient selector** with at least 3 patients
- Selecting a patient shall update the **explainability visualization**

- The system shall display a **waterfall chart** with:
  - 🔴 Red bars indicating increased risk
  - 🟢 Green bars indicating decreased risk

- The system shall display a **caution banner** stating:
  > “Associations are not causes”

- The system shall provide a **what-if analysis banner** showing probability changes

---

## 🔹 Step 7 – Ethics & Bias Requirements

- The system shall display a **subgroup analysis table**
  - Example groups: gender, age groups

- The system shall calculate **sensitivity values** for each subgroup

- The system shall display a **bias detection banner** when:
  - Subgroup difference **> 10 percentage points**

- The system shall NOT display the bias banner when:
  - Subgroup difference **≤ 10 percentage points**

- The system shall include a **fairness column** with status labels:
  - OK
  - Review
  - Not OK

- The system shall provide an **EU AI Act checklist** with 8 items

- At least **2 checklist items shall be pre-selected** on load

- Users shall be able to **toggle all checklist items**

---

## 🔹 Certificate & Reporting Requirements

- The system shall generate a **PDF certificate** via API endpoint:

- The generated PDF shall include:
- Selected domain
- Model name
- Performance metrics (**at least 6**)
- Bias findings
- Checklist status

- The system shall generate the PDF in **under 10 seconds**

---

## 🔹 End-to-End Requirements

- The system shall support **full pipeline execution** from Step 1 to Step 7

- The system shall **not crash** during full execution

- The system shall enforce **step locks correctly**
- Users cannot skip required steps

- The system shall work correctly with a **newly uploaded CSV dataset**