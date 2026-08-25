# Derivable Judgement: A Statistical Decision-Making Model

## 📌 Project Overview

**Derivable Judgement** is a statistical analysis project that applies fundamental statistical techniques to a health-record dataset.

The project investigates relationships between demographic, lifestyle, and health-related variables using hypothesis testing, confidence intervals, correlation analysis, and other statistical methods.

The analysis is performed using **Python**, primarily with **Pandas, NumPy, SciPy, and Matplotlib**.

---

## 📊 Dataset

The project uses a dataset named:

```text
health_records_200.csv
```

The dataset contains **200 records and 15 original columns**.

### Main Variables

| Variable             | Description                |
| -------------------- | -------------------------- |
| `record_id`          | Unique record identifier   |
| `age_group`          | Age category               |
| `age`                | Age of the individual      |
| `weight`             | Weight                     |
| `gender`             | Gender                     |
| `region`             | Geographical region        |
| `smoking_status`     | Smoking classification     |
| `exercise_frequency` | Exercise frequency         |
| `bmi`                | Body Mass Index            |
| `blood_pressure`     | Blood pressure measurement |
| `diabetes`           | Diabetes status            |
| `hypertension`       | Hypertension status        |
| `cholesterol_level`  | Cholesterol measurement    |
| `glucose_level`      | Glucose measurement        |
| `visit_date`         | Date of the health record  |

The dataset includes categorical, numerical, Boolean, and date-related variables.

---

## 🎯 Objectives

The project performs several statistical investigations:

1. Formulate statistical hypotheses.
2. Calculate confidence intervals.
3. Determine statistical significance using p-values.
4. Perform an independent-samples T-test.
5. Perform a Chi-square test.
6. Perform an ANOVA test.
7. Calculate covariance and correlation.
8. Visualize relationships between variables.

---

## 🔬 Statistical Analysis

### 1. Hypothesis Formulation

Two hypotheses were formulated:

#### Smoking vs Diabetes

* **H₀:** Smoking has no effect on diabetes prevalence.
* **H₁:** Smoking affects diabetes prevalence.

#### Exercise Frequency vs Hypertension

* **H₀:** Exercise frequency has no significant association with hypertension prevalence.
* **H₁:** Exercise frequency has a significant association with hypertension prevalence.

---

### 2. Confidence Intervals

95% confidence intervals were calculated for **age** and **weight** using the t-distribution.

#### Results

| Variable |  Mean | 95% Confidence Interval |
| -------- | ----: | ----------------------: |
| Age      | 49.73 |           47.27 – 52.19 |
| Weight   | 70.50 |           68.51 – 72.49 |

The calculation uses the sample mean, standard deviation, sample size, and the critical t-value.

---

### 3. Independent T-Test

An independent-samples T-test was used to compare the average BMI of diabetic and non-diabetic individuals.

The calculated values were:

```text
Mean BMI — Diabetes:     24.62
Mean BMI — No Diabetes:  23.86

T-statistic: 1.1983
P-value:     0.2322
```

Using a significance level of **0.05**, the analysis concluded that there was no statistically significant difference in mean BMI between the two groups.

---

### 4. Chi-Square Test

A Chi-square test was performed to examine the relationship between **smoking status and diabetes**.

The contingency table was:

| Smoking Status | No Diabetes | Diabetes |
| -------------- | ----------: | -------: |
| Former Smoker  |          26 |        6 |
| Non-Smoker     |          95 |       27 |
| Smoker         |          33 |       13 |

The results were:

```text
Chi-square statistic: 1.0972
Degrees of freedom:   2
P-value:              0.5777
```

## Since the p-value is greater than 0.05, the notebook concludes that there is insufficient evidence to reject the null hypothesis.

### 5. ANOVA Test

A one-way ANOVA was performed to determine whether diabetes rates differed significantly among different age groups.

The five groups were:

* 18–25
* 26–35
* 36–45
* 46–60
* 60+

Results:

```text
F-statistic: 7.62497
P-value:     0.00000997
```

Since the p-value is below 0.05, the null hypothesis was rejected.

The notebook therefore concludes that **disease rates are significantly different among the age groups**.

---

### 6. Covariance and Correlation

The project also investigates the relationship between **Age and BMI**.

#### Covariance

```text
Covariance = 2.16885
```

The positive covariance indicates that age and BMI tend to move in the same direction in this dataset.

#### Correlation

```text
Correlation = 0.03233
```

The correlation value is very close to zero, indicating a very weak linear relationship between age and BMI in the dataset.

---

## 📈 Visualization

The project uses **Matplotlib** to visualize the relationship between age and BMI through a scatter plot.

```python
plt.scatter(df["age"], df["bmi"])

plt.xlabel("Age")
plt.ylabel("BMI")
plt.title("Age vs BMI")

plt.show()
```

This provides a visual representation of the relationship between the two continuous variables.

---

## 🛠️ Technologies Used

* **Python**
* **Pandas** — Data loading and manipulation
* **NumPy** — Numerical calculations
* **SciPy** — Statistical tests and distributions
* **Matplotlib** — Data visualization
* **Google Colab / Jupyter Notebook**

---

## 📚 Statistical Techniques Used

| Technique           | Purpose                                    |
| ------------------- | ------------------------------------------ |
| Hypothesis Testing  | Formulate and evaluate statistical claims  |
| Confidence Interval | Estimate population parameters             |
| Independent T-Test  | Compare two group means                    |
| Chi-Square Test     | Analyze categorical-variable relationships |
| One-Way ANOVA       | Compare multiple groups                    |
| Covariance          | Measure joint variation                    |
| Correlation         | Measure linear relationship                |
| Scatter Plot        | Visualize relationships                    |

---

## 📁 Project Structure

```text
project/
│
├── health_records_200.csv
├── Derivable_Judgement.ipynb
└── README.md
```

---

## ▶️ How to Run

### 1. Install the required libraries

```bash
pip install pandas numpy scipy matplotlib
```

### 2. Place the dataset in the expected location

The notebook currently loads the dataset using:

```python
pd.read_csv('/content/health_records_200.csv')
```

Therefore, when running in Google Colab, upload `health_records_200.csv` to the Colab environment.

### 3. Open the notebook

Open the `.ipynb` file using:

* Google Colab
* Jupyter Notebook
* JupyterLab

### 4. Run the cells

Execute the notebook cells sequentially to reproduce the statistical analysis.

---

## 📌 Key Findings

Based on the analysis performed in the notebook:

* The mean age of the sample is **49.73 years**.
* The mean weight is **70.50**.
* There was **no statistically significant difference** in average BMI between diabetic and non-diabetic groups according to the performed T-test.
* The Chi-square test did **not provide sufficient evidence of a relationship between smoking status and diabetes**.
* The ANOVA test found that **disease rates differ significantly among age groups**.
* Age and BMI showed **very weak linear correlation** in this dataset.

---

## ⚠️ Disclaimer

This project is intended for **educational and statistical-analysis purposes**. The results describe patterns within the provided dataset and should not be interpreted as medical advice or as evidence of causation.

---

## 👨‍💻 Project

**Project Title:** Derivable Judgement: A Statistical Decision-Making Model

**Type:** Statistical Data Analysis / Hypothesis Testing

**Language:** Python

**Author:** Ahmed bhesania / batch Ai/Ml
