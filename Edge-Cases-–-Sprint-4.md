# Edge Cases – Sprint 4

---

## 🔹 Step 6 – Explainability Edge Cases

- Feature importance values are all zero  
  → Chart should still render without crashing  

- Only one feature exists  
  → Chart should display correctly without layout issues  

- Feature importance values are missing (null/NaN)  
  → System should handle gracefully and show fallback message  

- No patient data available  
  → Patient selector should show empty state message  

- Patient selection fails  
  → System should not crash and should display error feedback  

- Waterfall chart receives invalid data  
  → Chart should not render incorrect values  

- Extremely high or low values  
  → Visualization should scale correctly  

---

## 🔹 Step 7 – Ethics & Bias Edge Cases

- Subgroup has very small sample size  
  → System should warn about unreliable results  

- Sensitivity cannot be calculated (division by zero)  
  → System should display "N/A" instead of crashing  

- Bias difference exactly 10%  
  → No bias banner should be displayed  

- Bias difference slightly above 10% (e.g., 10.1%)  
  → Bias banner should be triggered  

- Missing subgroup data  
  → System should handle gracefully without breaking UI  

- All subgroups have identical values  
  → No bias should be detected  

---

## 🔹 Certificate Generation Edge Cases

- API endpoint fails (/api/generate-certificate)  
  → System should return error message  

- PDF generation timeout (>10 seconds)  
  → System should notify user  

- Missing required data (metrics, model, etc.)  
  → PDF should not be generated  

- Invalid domain or model  
  → System should reject request  

---

## 🔹 End-to-End Edge Cases

- User skips a required step  
  → System should block navigation  

- Invalid CSV file uploaded  
  → System should reject file  

- Empty dataset uploaded  
  → System should show validation error  

- Large dataset uploaded  
  → System should handle without performance issues  

- Rapid user interactions (click spam)  
  → System should remain stable  

- Unexpected system error  
  → System should not crash and should show error message  