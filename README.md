# Task 10: Python EDA – Summary & Outlier Detection

## 📌 Overview
This project focuses on performing **Exploratory Data Analysis (EDA)** using Python to understand the dataset structure, identify patterns, detect outliers, and prepare a cleaned dataset for further analysis.

The task demonstrates practical skills in data inspection, visualization, outlier handling, and correlation analysis.

---

## 🛠 Tools & Libraries Used
- Python
- Google Colab / Jupyter Notebook
- pandas
- numpy
- matplotlib

---

## 📂 Dataset
- Domain: House Prices
- File used: `data.csv`
- Final cleaned output: `cleaned_dataset.csv`

---

## 🔍 Steps Performed

1. Loaded the dataset and performed basic inspection using `.shape()`, `.info()`, and `.head()`.
2. Generated descriptive statistics using `.describe()`.
3. Checked missing value percentages for each column.
4. Visualized data distributions using histograms and boxplots.
5. Detected outliers using the **Interquartile Range (IQR)** method.
6. Created boolean outlier flag columns for numerical features.
7. Handled outliers using **capping** instead of removal to preserve dataset size.
8. Analyzed relationships between numerical features using a correlation matrix.
9. Exported the cleaned dataset for future use.

---

## 📊 Key Findings
- Several numerical features showed right-skewed distributions.
- Outliers were present in price and area-related variables.
- Strong positive correlation was observed between house price and living area features.
- Proper outlier handling improved data reliability without losing records.

Detailed findings are documented in the `eda_findings.txt` file.

---

## 📁 Project Files
