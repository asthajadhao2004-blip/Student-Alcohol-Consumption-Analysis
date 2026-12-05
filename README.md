# 🎓 Student Alcohol Consumption & Academic Performance

### Drink, Distract, Decline? A Data Story on Student Alcohol Consumption

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-FA0F00?style=for-the-badge&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Data Analysis](https://img.shields.io/badge/Exploratory_Data_Analysis-Data_Analytics-blue?style=for-the-badge)

---

## 📌 1. Project Overview

**Student Alcohol Consumption & Academic Performance** is an Exploratory Data Analysis (EDA) project that investigates the relationship between students' alcohol consumption, demographic characteristics, lifestyle habits, and academic performance.

The project uses the **UCI Student Performance Dataset**, which contains information about students from two Portuguese secondary schools. It includes demographic details, family background, social activities, alcohol consumption patterns, study habits, absences, and academic grades.

The primary objective is to understand how alcohol consumption patterns are associated with students' academic outcomes and lifestyle characteristics through data analysis and visualisation.

The project follows a complete data analytics workflow, starting from data loading and preprocessing to feature engineering, exploratory analysis, insight generation, and dashboard-based reporting.

### 🎯 Central Research Question

**How does teenage alcohol consumption relate to demographics, lifestyle, and academic performance?**

---

## 🎯 2. Project Objectives

The major objectives of this project are:

- Analyse alcohol consumption patterns across different age groups and genders.
- Examine the relationship between workday and weekend alcohol consumption.
- Investigate the association between alcohol consumption and academic grades.
- Understand how family background and parental characteristics relate to student drinking patterns.
- Explore lifestyle factors such as free time, going out, relationship status, and health.
- Analyse the relationship between alcohol consumption and school absences.
- Compare academic performance in Mathematics and Portuguese.
- Identify patterns, trends, and meaningful insights through exploratory data analysis.
- Present the findings through data visualisations and an interactive Power BI dashboard.

---

## 📂 3. Dataset Description

### Dataset Source

**UCI Machine Learning Repository – Student Performance Dataset**

The dataset was collected from two Portuguese secondary schools and contains information about student achievement and personal, social, and school-related characteristics.

| Dataset Information | Details |
|---|---|
| Total records | 1,044 |
| Mathematics records | 395 |
| Portuguese records | 649 |
| Number of schools | 2 |
| Student age range | 15–22 years |
| Total attributes | 33 |
| Country | Portugal |

### Dataset Files

The original dataset consists of two files:

1. `student-mat.csv` – Student performance in Mathematics.
2. `student-por.csv` – Student performance in Portuguese.

Both datasets contain the same set of attributes, but their academic grades relate to different subjects.

### Important Dataset Variables

| Variable | Description |
|---|---|
| `school` | School attended by the student |
| `sex` | Student gender |
| `age` | Student age |
| `studytime` | Weekly study time |
| `failures` | Number of previous class failures |
| `absences` | Number of school absences |
| `Dalc` | Workday alcohol consumption (1–5) |
| `Walc` | Weekend alcohol consumption (1–5) |
| `goout` | Frequency of going out with friends |
| `freetime` | Amount of free time after school |
| `health` | Self-rated health status |
| `G1` | First-period grade |
| `G2` | Second-period grade |
| `G3` | Final grade |

**Note:** Alcohol consumption variables use a scale from 1 to 5, while academic grades are measured on a scale from 0 to 20.

---

## 🧹 4. Data Cleaning and Preprocessing

Data preparation was performed using Python and Pandas in Jupyter Notebook.

The following steps were included:

1. Imported the required Python libraries.
2. Loaded the Mathematics and Portuguese datasets.
3. Checked dataset dimensions, column names, and data types.
4. Examined missing values and duplicate records.
5. Reviewed inconsistencies and data quality.
6. Combined both subject datasets into a unified dataset.
7. Created additional analytical features.
8. Prepared separate datasets for different analysis requirements.

### Feature Engineering

New variables were created to support deeper analysis.

| Feature | Logic | Purpose |
|---|---|---|
| `total_alc` | `Dalc + Walc` | Combined alcohol consumption score |
| `has_failed` | Based on previous failures | Identifies students with previous failures |
| `passed` | `G3 >= 10` | Identifies students who passed |
| `parent_edu_avg` | Average of mother's and father's education | Represents parental education |
| `drinker_type` | Heavy if `total_alc >= 6` | Groups students by alcohol consumption |

### Three Analytical Cohorts

To avoid double-counting students in different analyses, three datasets were considered:

**1. Combined Dataset**
- Contains 1,044 student-course records.
- Used for academic grade and subject-level analyses.

**2. Unique Students Dataset**
- Contains 662 unique student records.
- Duplicate student profiles were identified using 13 matching attributes.
- Used for demographic, behavioural, and lifestyle analyses.

**3. Matched Dual-Enrolled Dataset**
- Contains students appearing in both Mathematics and Portuguese datasets.
- Used to examine consistency in self-reported alcohol consumption.

---

## 📊 5. Exploratory Data Analysis (EDA)

The project includes **12 analyses organised into four major categories**.

### Category 1: Alcohol Consumption & Demographics

**1. Alcohol Consumption by Gender and Age**
- Compared alcohol consumption between male and female students.
- Examined patterns across different age groups.
- Identified differences in reported consumption.

**2. Alcohol Consumption by Family Size and Parental Cohabitation**
- Analysed alcohol consumption across family sizes.
- Compared students whose parents live together and apart.
- Examined differences in average consumption.

**3. Alcohol Consumption vs Parental Education and Job**
- Explored the relationship between parental education and student alcohol consumption.
- Compared consumption across parental job categories.
- Investigated whether family background showed clear patterns.

### Category 2: Alcohol Consumption & Academic Performance

**4. Final Grades by Weekend Alcohol Use: Portuguese vs Mathematics**
- Compared final academic grades across weekend alcohol consumption levels.
- Analysed subject-wise differences.
- Explored whether higher weekend consumption was associated with lower grades.

**5. Grade Trends (G1–G3) by Drinking Level**
- Compared academic progression among heavy and light/moderate drinkers.
- Examined first-, second-, and final-period grades.
- Studied whether performance gaps changed over time.

**6. Pass Rate by Weekend Alcohol Consumption**
- Calculated pass rates across different weekend alcohol consumption levels.
- Defined passing as a final grade of 10 or above.
- Examined changes in academic outcomes across groups.

### Category 3: Lifestyle & Social Factors

**7. Absences and Self-Rated Health vs Alcohol Consumption**
- Examined the relationship between alcohol consumption and school absences.
- Compared alcohol consumption across self-rated health categories.
- Identified patterns requiring cautious interpretation.

**8. Alcohol Consumption by Free Time and Going Out**
- Investigated the combined effect of free time and socialising patterns.
- Used a heatmap to compare average consumption across groups.
- Identified combinations associated with higher reported consumption.

**9. Alcohol Consumption by Relationship Status**
- Compared alcohol consumption between single students and students in relationships.
- Examined differences in average consumption and distributions.

### Category 4: Cross-Subject Analysis & Data Reliability

**10. Drinking, Grades, and Absences: Mathematics vs Portuguese**
- Compared average final grades across subjects.
- Examined differences in absences.
- Compared reported alcohol consumption between subject groups.

**11. Age vs Previous Course Failures**
- Investigated the relationship between student age and previous academic failures.
- Examined how retention patterns may influence age-related findings.

**12. Consistency of Self-Reported Alcohol Use**
- Compared workday and weekend alcohol responses among students appearing in both datasets.
- Examined consistency across the two questionnaires.
- Used matched records to assess response agreement.

---

## 🔍 6. Key Findings and Insights

The analysis revealed several interesting patterns.

### Alcohol Consumption and Demographics

- Male students reported higher average alcohol consumption than female students in the analysed age groups.
- Male alcohol consumption peaked around ages 17–18.
- Smaller families showed a slightly higher average consumption than larger families.
- Parental education and job categories did not show a clear protective pattern.

### Alcohol Consumption and Academics

- Portuguese final grades showed a downward trend as weekend alcohol consumption increased.
- Mathematics grades remained comparatively stable across weekend alcohol consumption levels.
- Heavy drinkers had an average grade of approximately 10.1, compared with 11.5 for light/moderate drinkers.
- Pass rates declined from 80.4% at the lowest weekend alcohol level to 69.8% at the highest level.

### Lifestyle and Social Factors

- Alcohol consumption showed a small positive association with school absences (r = 0.14).
- Students reporting high free time and frequent socialising had an average total alcohol score of approximately 5.67.
- Students reporting low free time and low socialising had an average score of approximately 2.3.
- Average alcohol consumption was almost identical for single students and students in relationships.

### Cross-Subject and Reliability Findings

- Average final grades were approximately 10.4 in Mathematics and 11.9 in Portuguese.
- Average absences were approximately 5.7 in Mathematics and 3.6 in Portuguese.
- All students aged 20 or above in the dataset had at least one previous course failure.
- Among matched dual-enrolled students, 98.7% gave the same workday alcohol response and 96.9% gave the same weekend alcohol response across both datasets.

---

## 📈 7. Data Visualisation

Different visualisation techniques were used to identify patterns and communicate findings.

| Visualisation | Analytical Purpose |
|---|---|
| Bar Chart | Compare alcohol consumption across groups |
| Box Plot | Compare grade and consumption distributions |
| Scatter Plot | Explore relationships between variables |
| Regression Plot | Examine trends and associations |
| Heatmap | Identify patterns across lifestyle combinations |
| Violin Plot | Compare distributions across categories |
| Line Plot | Analyse grade progression from G1 to G3 |

These visualisations help transform raw data into understandable analytical insights.

---

## 📊 8. Interactive Power BI Dashboard

An interactive Power BI dashboard was developed to present the findings in a more accessible and visual format.

### Dashboard Objectives

- Provide an overview of student alcohol consumption.
- Explore academic performance across different drinking levels.
- Compare student groups using interactive filters.
- Present important KPIs and analytical findings.
- Support exploration of the relationship between lifestyle and academic outcomes.

### Dashboard Components

The dashboard includes:
- KPI cards
- Alcohol consumption analysis
- Academic performance analysis
- Pass rate comparisons
- Lifestyle and demographic insights
- Interactive filters and visualisations

**Dashboard Preview:** Add your Power BI dashboard screenshots here.


---

## 🛠️ 9. Tools and Technologies

| Technology | Usage |
|---|---|
| Python | Data analysis and preprocessing |
| Jupyter Notebook | Development environment |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Power BI | Interactive dashboard development |
| DAX | Dashboard measures and calculations |

---

## 📁 10. Repository Structure

```text
Student-Alcohol-Consumption-Analysis/
│
├── README.md
│
├── code_SA.ipynb
│
├── Student_Alcohol_Consumption.pptx
│
├── data/
│   ├── student-mat.csv
│   └── student-por.csv
│
└── dashboard/
    ├── dashboard.pbix
    └── screenshots/
```

*The data and dashboard folders should be added when the corresponding files are available and permitted to be shared.*

---

## ⚠️ 11. Limitations

- The dataset represents students from only two secondary schools in Portugal.
- The analysis is based on observational data and cannot establish cause-and-effect relationships.
- Alcohol consumption is self-reported and may be affected by response bias.
- Some relationships may be influenced by other factors, including age, study habits, family background, and previous academic performance.
- Findings should not automatically be generalised to all students or other countries.
- The age and previous-failure relationship may be influenced by academic retention.

---

## 💡 12. Conclusion

This project demonstrates how exploratory data analysis can be used to understand relationships between student lifestyle, alcohol consumption, and academic performance.

The findings suggest that alcohol consumption patterns are associated with certain demographic, social, and academic characteristics. In particular, higher weekend alcohol consumption is associated with lower Portuguese grades and lower pass rates in the analysed dataset.

The project also highlights the importance of considering subject differences, previous academic performance, and lifestyle factors when interpreting student outcomes.

By combining Python-based analysis with Power BI visualisation, this project transforms raw student data into meaningful insights that can support further investigation and data-driven discussions.

**Important:** These findings represent associations in the dataset and should not be interpreted as proof that alcohol consumption directly causes changes in academic performance.

---

# Author

### Astha Jadhao


Interested in Data Analytics, Python, SQL, Power BI, Machine Learning, and transforming data into meaningful insights.

---

⭐ If you find this project interesting, feel free to explore the repository and its analysis.

**Project Category:** Data Analytics | Exploratory Data Analysis | Academic Research
