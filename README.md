# Student Performance Synthetic Dataset

A synthetic student academic performance dataset containing **1,000,000 records** designed for practicing Data Analysis, Data Visualization, and Machine Learning.

## 📌 About the Dataset

The Student Performance Synthetic Dataset represents student academic information through study hours, attendance, classroom participation, total scores, and grades.

This dataset is intended for educational purposes and provides an opportunity to explore relationships between students' academic habits and their performance.

**Dataset Information:**
- **Total Records:** 1,000,000
- **Total Columns:** 6
- **File Format:** CSV
- **Data Type:** Synthetic Data
- **Use Cases:** Data Analysis, Regression, Classification, and Machine Learning

## 📂 Dataset File

`student_performance _synthetic_dataset.csv`

## 📊 Dataset Features

| Column Name | Data Type | Description |
|---|---|---|
| `student_id` | Integer | Unique identification number assigned to each student. |
| `weekly_self_study_hours` | Float | Number of hours spent on self-study per week. |
| `attendance_percentage` | Float | Student's attendance percentage. |
| `class_participation` | Float | Student's classroom participation value. |
| `total_score` | Float | Student's overall academic score. |
| `grade` | Categorical | Academic grade assigned to the student. |

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## 🚀 How to Use the Dataset

### 1. Clone the Repository

```bash
git clone https://github.com/AvirupBasak/Student-Performance-Synthetic-Dataset.git
```

### 2. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 3. Load the Dataset Using Pandas

```python
import pandas as pd

data = pd.read_csv("student_performance _synthetic_dataset.csv")

print(data.head())
```

### 4. Explore the Dataset

```python
# Dataset dimensions
print(data.shape)

# Dataset information
data.info()

# Statistical summary
print(data.describe())

# Check missing values
print(data.isnull().sum())
```

## 🎯 Machine Learning Applications

This dataset can be used to practise the following machine learning concepts:

### Regression
Predict students' total academic scores using:
- Weekly self-study hours
- Attendance percentage
- Class participation

### Classification
Predict students' academic grades using their academic information.

### Data Analysis
- Exploratory Data Analysis (EDA)
- Correlation analysis
- Data preprocessing
- Missing value detection
- Feature selection
- Data visualization

## ⚠️ Important Note

This is a **synthetic dataset**, not real student academic records. It is intended for learning, experimentation, and educational projects.

The relationships found in this dataset should not be treated as evidence of real-world student performance patterns.

---

**Created for educational and machine learning practice.**
