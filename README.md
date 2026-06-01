# 🚢 Titanic Survival Prediction using Machine Learning

A machine learning project that predicts passenger survival on the Titanic dataset using data preprocessing, exploratory data analysis, feature engineering, and ensemble learning techniques.

---

## 📖 Overview

The sinking of the RMS Titanic remains one of history's most well-known maritime disasters. This project leverages passenger information such as demographics, ticket class, fare, and family relationships to build predictive machine learning models capable of estimating survival probability.

The project demonstrates an end-to-end machine learning workflow including:

* Data preprocessing
* Exploratory Data Analysis (EDA)
* Feature Engineering
* Model Training & Evaluation
* Prediction Generation

---

## 🎯 Project Objective

Develop a supervised classification model capable of predicting whether a passenger survived based on historical passenger information.

**Target Variable**

* `Survived = 1` → Passenger survived
* `Survived = 0` → Passenger did not survive

---

## 📂 Dataset Information

Dataset Source:

Titanic: Machine Learning from Disaster (Kaggle)

### Features Used

| Feature  | Description                       |
| -------- | --------------------------------- |
| Pclass   | Passenger ticket class            |
| Sex      | Gender                            |
| Age      | Passenger age                     |
| SibSp    | Number of siblings/spouses aboard |
| Parch    | Number of parents/children aboard |
| Fare     | Ticket fare                       |
| Embarked | Port of embarkation               |
| Ticket   | Ticket identifier                 |
| Cabin    | Cabin number                      |

---

## 🛠 Project Workflow

### 1. Data Preprocessing

Performed extensive preprocessing to improve model quality:

* Missing value handling
* Duplicate removal
* Data cleaning
* Categorical encoding
* Feature selection

### Missing Value Strategy

| Feature  | Handling Method                         |
| -------- | --------------------------------------- |
| Age      | Median Imputation                       |
| Embarked | Mode Imputation                         |
| Cabin    | Removed due to excessive missing values |

---

### 2. Exploratory Data Analysis (EDA)

Conducted detailed analysis to identify important survival patterns.

Analysis included:

* Survival distribution
* Gender-based analysis
* Passenger class analysis
* Fare distribution
* Correlation analysis
* Family size analysis

### Major Findings

✅ Female passengers had higher survival probability
✅ First-class passengers showed better survival rates
✅ Smaller family groups survived more frequently
✅ Younger passengers showed relatively higher survival chances

---

### 3. Feature Engineering

Created additional meaningful features:

```python
FamilySize = SibSp + Parch
IsAlone = 1 if FamilySize == 0 else 0
```

Generated features:

* FamilySize
* IsAlone
* Encoded categorical variables

---

## 🤖 Machine Learning Models

Multiple classification algorithms were implemented and compared.

| Model               | Purpose                     |
| ------------------- | --------------------------- |
| Logistic Regression | Baseline model              |
| Random Forest       | Ensemble learning           |
| Gradient Boosting   | Sequential boosting         |
| XGBoost             | Advanced boosting algorithm |

---

## 📈 Model Performance

| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | ~79%     |
| Random Forest       | ~80%     |
| Gradient Boosting   | ~81%     |
| XGBoost             | ~80%     |

---

## 🏆 Final Model Selection

**Selected Model: Gradient Boosting Classifier**

Reasons for selection:

* Highest validation accuracy
* Strong generalization performance
* Captures nonlinear relationships effectively
* Reduced overfitting compared to alternatives

---

## 📊 Technologies Used

### Programming

* Python

### Data Analysis

* Pandas
* NumPy

### Visualization

* Matplotlib
* Seaborn

### Machine Learning

* Scikit-learn
* XGBoost

### Development Environment

* Jupyter Notebook

---

## 📁 Project Structure

```text
Titanic-Survival-Prediction/
│
├── data/
│   ├── train.csv
│   ├── test.csv
│
├── notebooks/
│   └── titanic-survival-prediction.ipynb
│
├── submission.csv

```

---

## 🚀 How to Run

### Clone Repository

```bash
git clone https://github.com/username/Titanic-Survival-Prediction.git
cd Titanic-Survival-Prediction
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Notebook

```bash
jupyter notebook
```

---

## 📌 Results

The project achieved approximately **81% prediction accuracy** while demonstrating the importance of:

* Data preprocessing
* Feature engineering
* Ensemble learning
* Model comparison

---

## 🔮 Future Improvements

* Hyperparameter optimization
* Advanced feature engineering
* Model stacking and blending
* Deep learning experimentation
* Flask or Streamlit deployment
* CI/CD integration

---

## 🙏 Acknowledgments

Dataset:

Titanic: Machine Learning from Disaster — Kaggle

---

## 👩‍💻 Author

**Janvi Sanghavi**

Machine Learning Enthusiast | Data Science | AI Developer

---

## ⭐ Support

If you found this project useful, consider giving it a star ⭐
