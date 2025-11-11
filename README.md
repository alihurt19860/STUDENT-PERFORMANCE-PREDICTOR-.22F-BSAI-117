# STUDENT-PERFORMANCE-PREDICTOR-.22F-BSAI-117
Create a Python application that predicts whether a student will pass or fail based on study  hours, attendance, and assignment scores. 


## 🎓 Student Performance Predictor

**By:** MUHAMMAD ALI
**Roll No:** 22F_BSAI_117
**Course:** Machine Learning Lab
**Platform:** Jupyter Notebook (Python)


### 🧭 Project Overview

The **Student Performance Predictor** is a machine learning project that aims to forecast a student’s academic outcome — whether they will **pass** or **fail** — based on measurable factors such as **study hours**, **attendance**, and **assignment scores**.

This project applies the knowledge from previous labs to build an integrated ML pipeline that includes **data preprocessing, visualization, regression, and classification models**, and evaluates their effectiveness in predicting student success.



### 🎯 Objectives

* Develop a model that can estimate a student’s final marks.
* Predict whether a student will pass or fail based on learning indicators.
* Apply both **regression** and **classification** models for comparison.
* Handle missing values, scale data, and visualize trends effectively.
* Compare models using performance metrics such as accuracy, precision, and recall.



### 📊 Dataset Information

**Dataset Name:** Student Performance Data Set
**Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Student+Performance)

**Description:**
The dataset contains information about students’ academic background, demographic data, study habits, and performance in two Portuguese schools.

**Key Attributes Used:**

| Feature                                                         | Description                         |
| --------------------------------------------------------------- | ----------------------------------- |
| studytime                                                       | Weekly study time (hours)           |
| absences                                                        | Number of school absences           |
| G1, G2, G3                                                      | Grades from three evaluations       |
| failures                                                        | Past class failures                 |
| health                                                          | Health condition (1–5)              |
| goout                                                           | Frequency of going out with friends |
| internet                                                        | Internet access (yes/no)            |
| address                                                         | Urban or rural residence            |
| age                                                             | Age of student                      |
| sex                                                             | Gender                              |
| **Target 1:** G3 (Final grade)                                  |                                     |
| **Target 2:** Pass/Fail (Binary classification derived from G3) |                                     |



### ⚙️ Technologies Used

* **Language:** Python
* **IDE:** Jupyter Notebook
* **Libraries:**

  * `pandas`, `numpy` — Data manipulation and preprocessing
  * `matplotlib`, `seaborn` — Visualization and pattern discovery
  * `scikit-learn` — Machine learning algorithms and metrics



### 🔧 Project Workflow

#### 1. **Data Loading and Exploration**

* Imported dataset directly from the **UCI repository**.
* Explored shape, column types, and summary statistics.
* Checked for missing values and duplicates.

#### 2. **Data Preprocessing**

* Replaced missing values with appropriate strategies (mean/mode).
* Converted categorical variables into numeric format using LabelEncoder.
* Scaled continuous features using `StandardScaler`.
* Derived a new target column:

  ```python
  df['pass_fail'] = df['G3'].apply(lambda x: 1 if x >= 10 else 0)
  ```

  *(1 = Pass, 0 = Fail)*

#### 3. **Data Visualization**

* Visualized relationships between study hours, attendance, and grades.
* Used correlation heatmaps to identify key predictors of final marks.
* Created scatterplots of study hours vs. performance.

#### 4. **Model Building and Integration**

| Model                        | Type           | Purpose                                      |
| ---------------------------- | -------------- | -------------------------------------------- |
| **Linear Regression**        | Regression     | Predicts final grade (G3) as a numeric value |
| **Logistic Regression**      | Classification | Classifies student as pass/fail              |
| **Decision Tree Classifier** | Classification | Nonlinear model for performance comparison   |

#### 5. **Model Evaluation**

* Regression Metrics:

  * **Mean Squared Error (MSE)**
  * **R² Score**
* Classification Metrics:

  * **Accuracy**
  * **Precision**
  * **Recall**
  * **Confusion Matrix**

#### 6. **Model Comparison**

| Model               | Accuracy | Precision | Recall |
| ------------------- | -------- | --------- | ------ |
| Logistic Regression | ~0.85    | ~0.83     | ~0.84  |
| Decision Tree       | ~0.88    | ~0.86     | ~0.87  |

*(Results may slightly vary due to random state and data splitting.)*



### 📈 Key Insights

* **Study time** and **assignment scores** were strong indicators of success.
* Students with **high absences** or **low study hours** were more likely to fail.
* Decision Tree performed slightly better due to its ability to handle nonlinear patterns.
* Logistic Regression gave consistent, interpretable results suitable for educational use.



### 🏁 Conclusion

This project successfully demonstrates how machine learning can be applied to **academic performance prediction**.
By integrating both **Linear Regression** and **Classification models**, we not only predict **grades** but also provide actionable insights into **student pass/fail outcomes**.

This end-to-end implementation covers the full ML pipeline — from data cleaning to evaluation — showing a practical use of predictive analytics in education.



### 📎 Deliverables

* Jupyter Notebook: `Student_Performance_Predictor.ipynb`
* Dataset: `student-mat.csv` (UCI Repository)
* GitHub Repository Link: [Add your link here]
* Submitted through QOBE portal as required.



### 💡 Future Enhancements

* Incorporate **ensemble methods** (e.g., Random Forest) for better accuracy.
* Build a **web-based predictor** using Streamlit for real-time predictions.
* Test model on **student-por.csv** (Portuguese dataset) for cross-validation.
* Add **feature importance charts** for clearer interpretation.



