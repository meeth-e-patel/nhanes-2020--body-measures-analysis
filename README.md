# 📊 NHANES Adult Body Measurement Analysis & Health Profiling

An exploratory data analysis (EDA) and statistical profiling project evaluating adult body measurement distributions from the **National Health and Nutrition Examination Survey (NHANES)** dataset.

---

## 📌 Project Overview
This project examines physiological distributions across male and female demographic cohorts. It handles data cleaning, multi-dimensional array vectorization, shape profiling, matrix standardization ($Z$-score transformation), correlation analysis, and central adiposity risk ratios.

---

## 🛠️ Tech Stack & Libraries
* **Language:** Python 3.12
* **Numerical & Matrix Computations:** `NumPy`
* **Statistical Analysis:** `SciPy` (`scipy.stats`)
* **Data Manipulation:** `Pandas`
* **Data Visualization:** `Matplotlib`, `Seaborn`
* **Environment:** JupyterLab / Google Colab

---

## 🔑 Key Analytical Steps
1. **Data Cleaning & Filtering:** Handled missing values (`NaN`s) and filtered demographic feature vectors.
2. **Distribution Shape Analysis:** Evaluated location (mean, median), dispersion (std dev, IQR), and shape metrics (skewness, kurtosis) across weight metrics.
3. **BMI Matrix Extension:** Dynamically computed Body Mass Index ($\text{BMI} = \frac{\text{weight}}{\text{height}^2}$) and extended the multidimensional NumPy array.
4. **$Z$-Score Standardization:** Normalized feature dimensions ($\mu = 0, \sigma = 1$) to remove unit scale differences across height, weight, and circumferences.
5. **Correlation Heatmaps:** Constructed vertically stacked correlation heatmaps comparing Pearson linear ($r$) vs. Spearman rank ($\rho$) relationships.
6. **Central Adiposity Ratios:** Calculated Waist-to-Height Ratio (WHtR) and Waist-to-Hip Ratio (WHR) as additional clinical risk indicators.
7. **Extreme Profile Extraction:** Used `numpy.argsort` to extract complete 10-feature profiles for the 5 lowest and 5 highest BMI cases.

---

## 📈 Key Findings
* **Positive Skewness:** Both male and female weight distributions display right skewness with heavy upper tails and extreme upper outliers.
* **Feature Coupling:** Circumference features (waist, hip, arm) exhibit strong positive correlations ($r > 0.80$) with overall body mass.
* **Health Risk Indicators:** Individuals with top-tier BMI values consistently exceeded the $0.50$ WHtR boundary, signaling elevated central adiposity risk.

---

## 👤 Author
**Meeth E Patel**  
*Data Science Engineering Student*
