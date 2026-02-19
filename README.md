# 📊 Loan Default Risk Analysis – Power BI Dashboard

![nofilter](https://github.com/user-attachments/assets/2332480e-fc68-4df5-8e76-19867347d300)

## 📌 Project Overview

This project analyzes loan default risk using borrower financial and credit information.  
The objective is to identify key drivers of default and compare risk profiles based on credit policy compliance.

The dashboard was built in **Power BI** using the Lending Club dataset.

---

## 📈 Global Overview (Full Dataset)

- **Total Loans:** 9,578  
- **Total Defaults:** 1,533  
- **Default Rate:** 16.0%  
- **Average Interest Rate:** 12.3%  
- **Average FICO Score:** 710.8  

### Key Insights

- Default risk decreases significantly as **FICO score increases**.
- Borrowers with **FICO < 680** show the highest default rates.
- Higher **DTI (Debt-to-Income)** levels are associated with higher default probability.
- Loan purpose matters:
  - *Small business* loans have the highest default rates.
  - *Major purchase* and *credit card* show comparatively lower risk.
- Prior delinquencies strongly increase default probability.
- Higher interest rates are positively correlated with default risk.

---

## 🟢 Meets Credit Policy

![meet](https://github.com/user-attachments/assets/bce5d479-f50c-4902-8b0c-571b0f8dbbde)

- **Total Loans:** 7,710  
- **Total Defaults:** 1,014  
- **Default Rate:** 13.2%  
- **Average Interest Rate:** 11.9%  
- **Average FICO Score:** 717.4  

### Observations

- Lower overall default rate compared to full dataset.
- Stronger credit quality (higher average FICO).
- Risk remains concentrated in:
  - Lower FICO bands (660–679).
  - Higher DTI segments.
  - Borrowers with multiple prior delinquencies.

This segment represents lower structural risk and more stable borrower profiles.

---

## 🔴 Does NOT Meet Credit Policy

![does not](https://github.com/user-attachments/assets/aa881b7d-dc4b-4f02-b632-82d0f05a1e26)

- **Total Loans:** 1,868  
- **Total Defaults:** 519  
- **Default Rate:** 27.8%  
- **Average Interest Rate:** 13.9%  
- **Average FICO Score:** 684.0  

### Observations

- Default rate more than double compared to policy-compliant loans.
- Lower average FICO score.
- Higher interest rates compensate for increased credit risk.
- Strong sensitivity to:
  - FICO bands below 700.
  - Higher DTI ratios.
  - Revolving utilization levels.
  - Multiple prior delinquencies.

This segment clearly represents high-risk borrowers.

---

## 📊 Variable-Level Insights

### 1️⃣ FICO Score
- Strong inverse relationship with default rate.
- Most predictive risk indicator in the dataset.

### 2️⃣ Interest Rate
- Positive correlation with default.
- Higher rates reflect risk-based pricing.

### 3️⃣ DTI (Debt-to-Income Ratio)
- Medium and High DTI groups show higher default rates.
- Financial leverage increases vulnerability.

### 4️⃣ Revolving Utilization
- Moderate positive relationship with default risk.
- High credit usage signals financial stress.

### 5️⃣ Prior Delinquencies
- Clear monotonic increase in default probability.
- One of the strongest behavioral predictors.

### 6️⃣ Loan Purpose
- Small business loans carry significantly higher risk.
- Consumption-related loans show moderate risk.

---

## 🎯 Business Conclusions

- Credit policy filtering reduces default rate from **27.8% to 13.2%**.
- FICO score and prior delinquencies are the strongest predictors of risk.
- Risk-based pricing is evident through higher interest rates in high-risk segments.
- Policy screening significantly improves portfolio quality.

---

## 🛠 Tools Used

- Power BI (Data modeling & Visualization)
- DAX (Measures for Default Rate, KPIs)
- Data transformation and segmentation

---

## 🚀 Project Value

This dashboard demonstrates:

- Risk segmentation analysis
- KPI-driven storytelling
- Credit risk profiling
- Business-focused data interpretation
- Professional dashboard design

---

## 📌 Author

Jose Serrano 
