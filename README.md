# 🌍 COVID-19 Global Trends Analysis

## 📌 Project Overview

The COVID-19 Global Trends Analysis project explores the spread of COVID-19 across multiple countries using the **Our World in Data (OWID) COVID-19 dataset**. The project focuses on cleaning real-world data, analyzing trends, creating meaningful visualizations, and extracting insights that help compare the pandemic's impact across different countries.

This project demonstrates essential data analytics skills including data cleaning, exploratory data analysis (EDA), feature engineering, and data visualization using Python.

---

## 🎯 Objectives

- Load and clean the OWID COVID-19 dataset
- Handle missing values and irrelevant columns
- Compare COVID-19 trends across multiple countries
- Analyze case growth and death rates
- Compare vaccination rollout progress
- Create informative visualizations
- Generate meaningful insights from the data

---

## 📂 Dataset

**Source:** Our World in Data (OWID)

Dataset File:

```
owid-covid-data.csv
```

The dataset contains daily COVID-19 statistics for countries worldwide, including:

- Total Cases
- New Cases
- Total Deaths
- New Deaths
- Vaccinations
- Population
- Testing
- Hospitalizations
- Many additional COVID-19 indicators

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📊 Data Cleaning Process

The following preprocessing steps were performed:

- Loaded the dataset using Pandas
- Selected only relevant columns
- Converted the Date column into DateTime format
- Handled missing values
- Filtered selected countries for analysis
- Created new analytical features

### Feature Engineering

Created two new metrics:

- Case Fatality Rate (CFR)

```
Case Fatality Rate = (Total Deaths / Total Cases) × 100
```

- Vaccination Rate

```
Vaccination Rate = (People Vaccinated / Population) × 100
```

---

## 📈 Visualizations

The project includes the following visualizations:

### 1️⃣ COVID-19 Total Cases Trend

Shows how total COVID-19 cases changed over time across selected countries.

---

### 2️⃣ Vaccination Rate Comparison

Compares vaccination coverage among selected countries.

---

### 3️⃣ Country Comparison Heatmap

Compares:

- Total Cases
- Total Deaths
- Vaccination Rate
- Case Fatality Rate

---

## 📌 Key Insights

- The United States reported the highest cumulative COVID-19 cases among the selected countries.
- Vaccination coverage varied significantly across countries.
- Countries with higher vaccination coverage generally showed lower case fatality rates, although multiple factors influence outcomes.
- India and Brazil experienced significant waves of infection during the pandemic.

---

## 📁 Project Structure

```
COVID-19-Global-Trends-Analysis
│
├── data
│   ├── owid-covid-data.csv
│   └── cleaned_covid_data.csv
│
├── images
│   ├── case_trends.png
│   ├── vaccination_rate.png
│   └── heatmap.png
│
├── notebooks
│   └── covid_analysis.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🚀 How to Run

### Clone the Repository

```bash
git clone https://github.com/yourusername/COVID-19-Global-Trends-Analysis.git
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
covid_analysis.ipynb
```

---

## 📚 Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Visualization
- Time-Series Analysis
- Statistical Analysis
- Git & GitHub

---

## 📷 Project Output

The project generates:

- Cleaned Dataset
- Time-Series Line Chart
- Vaccination Comparison Chart
- Country Comparison Heatmap
- Actionable Insights

---

## 👨‍💻 Author

**Rajkumar**

Final Year Information Technology Student

GitHub: https://github.com/PKRajkumar