# Performance Validation Rules – Draft

This document defines the performance thresholds and validation rules for model evaluation in future sprints.

These rules are based on the User Guide specifications and clinical safety considerations.

---

## 1. Accuracy

- If Accuracy < 65%  
  → Display warning: "Model performance is below acceptable reliability threshold."

---

## 2. Sensitivity (Most Critical Metric)

- If Sensitivity < 70%  
  → Display amber warning: "Model is missing a significant number of true cases."

- If Sensitivity < 50%  
  → Display red alert banner:  
    "Critical Warning: Model misses more than half of true positive cases. Do NOT use for screening."

---

## 3. Specificity

- If Specificity < 65%  
  → Display warning: "High false positive rate may cause unnecessary clinical actions."

---

## 4. Precision

- If Precision < 60%  
  → Display warning: "Model produces excessive false alarms."

---

## 5. F1 Score

- If F1 Score < 65%  
  → Display warning: "Model struggles to balance sensitivity and precision."

---

## 6. AUC-ROC

- If AUC < 0.75  
  → Display warning: "Model does not sufficiently separate high-risk and low-risk patients."

---

## 7. Low Sensitivity Automatic Banner Rule

If Sensitivity < 50%, the system must:

- Display a red banner at the top of the Results page
- Prevent certificate generation
- Recommend model retraining before interpretation

---

## 8. Clinical Safety Principle

For any screening use case:

Sensitivity must be prioritised over Accuracy.

---

## 9. Team Review Status

Status: Draft  

This document is open for team discussion and approval.

The performance thresholds defined above must be reviewed during the Sprint Review meeting.

Any modifications to metric thresholds must:
- Be discussed with the full team
- Be documented with a version update
- Include a short justification note

Once approved, the status will be updated to: Approved.

