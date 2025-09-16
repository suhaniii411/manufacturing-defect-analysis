# 🏭 Manufacturing Defect Analysis

This repository contains an exploratory data analysis (EDA) of a manufacturing dataset to understand factors that affect defect rates and product quality.

---

## 📊 Dataset Description

- Rows: 3,240  
- Columns: 17  
- Target Variable:`DefectStatus` (0 = No Defect, 1 = Defect)

### Key Features
- `ProductionVolume` – Number of units produced.  
- `ProductionCost` – Cost of production per batch.  
- `SupplierQuality` – Supplier quality score (0–100).  
- `DeliveryDelay` – Delay in days for raw material delivery.  
- `DefectRate` – Percentage of defective items per batch.  
- `QualityScore` – Internal product quality score (0–100).  
- `MaintenanceHours` – Hours spent on equipment maintenance.  
- `DowntimePercentage` – Percentage of downtime during production.  
- `InventoryTurnover` – Number of times inventory cycles in a period.  
- `StockoutRate` – Percentage of time with stockouts.  
- `WorkerProductivity` – Productivity score of workers.  
- `SafetyIncidents` – Number of safety incidents recorded.  
- `EnergyConsumption` – Energy consumed.  
- `EnergyEfficiency` – Efficiency of energy usage.  
- `AdditiveProcessTime` – Time taken for additive processes.  
- `AdditiveMaterialCost` – Material cost for additive processes.  
- `DefectStatus` – Target variable (0 = No defect, 1 = Defect).

---

## 📷 Visualizations

![FeatureDescription](image1.png)(image2.png)
![Heatmap](image3.png)
![WorkerProductivity vs Defect Status](image4.png)
![Production cost vs quality score by defect](image5.png)
![Downtime vs defect status](image6.png)
![Worker productivity vs worker status](image7.png)
![Logistic Regression-Confusion Matrix](image8.png)
![ROC Curve](image9.png)
![Precision Recall Curve](image10.png)
![Random Forest-Feature Importance](image11.png)
![Defect Status](image12.png)



## 📈 Key Insights

1. Lower quality scores are linked to higher defect rates — clear from the boxplot of `QualityScore` by `DefectStatus`.
2. Supplier quality is negatively correlated with defect rate — better suppliers = fewer defects.
3. Downtime and maintenance hours are higher in defective batches, indicating equipment reliability affects quality.
4. Energy efficiency shows slight negative correlation with defect rates, suggesting process improvements can reduce defects.
5. Production volume is not strongly correlated with defect rates, meaning defects are more process-driven than volume-driven.

---

## 🚀 How to Run the Notebook

1. **Clone this repository:**
   ```bash
   git clone https://github.com/suhaniii411/manufacturing-defect-analysis.git
   cd manufacturing-defect-analysis