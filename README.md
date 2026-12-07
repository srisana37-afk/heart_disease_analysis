# heart_disease_analysis
Exploratory data analysis and Random Forest classification on a 50,000-record heart disease dataset using Python, Pandas, Matplotlib, Seaborn, and Scikit-learn.

## Project Overview
This project explores key health indicators associated with heart disease and builds a supervised machine learning classification model to predict heart disease (`0` = No Heart Disease, `1` = Heart Disease).

## Dataset Summary
- **Records & Features:** 50,000 rows × 21 columns (mixed numerical and categorical health metrics)
- **Target Variable:** `Heart_Disease` (Binary classification)
- **Key Features Analyzed:** `Age`, `Diabetes`, `Cholesterol_Total`, `Previous_Heart_Attack`, `Systolic_BP`, `Diastolic_BP`, `BMI`, `Hypertension`, and `Heart_Rate`

## Exploratory data analysis and machine learning classification on a 50,000-record heart disease dataset using Python and Scikit-learn.

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Google Colab

---

## 📁 Project Structure

```text
heart_disease_analysis/
├── heart_disease.zip              # Dataset
├── heart_disease_analysis.ipynb   # Python EDA & ML Notebook
└── README.md                      # Project Documentation Tools & Libraries
- **Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn (`RandomForestClassifier`, `confusion_matrix`, `classification_report`, `accuracy_score`)
- **Environment:** Google Colab

## Key Insights from Exploratory Data Analysis (EDA)
- **Age Distribution:** Heart disease prevalence is low below age 55 and rises sharply from age 56–58 onward
- **Top Correlated Features:** `Diabetes` (`0.40`), `Age` (`0.38`), `Cholesterol_Total` (`0.37`), and `Previous_Heart_Attack` (`0.24`) show the strongest positive linear correlation with `Heart_Disease`

## Model Performance (`RandomForestClassifier`)
Evaluated on a 10,000-record test split (`5,321` class `0` and `4,679` class `1`)
- **Accuracy:** `1.00` (100%)
- **Precision:** `1.00`
- **Recall:** `1.00`
- **F1-Score:** `1.00`

## Repository Files
- `heart_disease_analysis.ipynb` — Complete notebook containing data preprocessing, visualizations, and Random Forest model evaluation
- `README.md` — Project documentation and summary of findings
- https://github.com/srisana37-afk/heart_disease_analysis/blob/main/heart_disease_analysis.ipynb
https://github.com/srisana37-afk/heart_disease_analysis/blob/main/heart_disease.zip(data set)
- 
📚 References
• Python Documentation: https://docs.python.org/
• Pandas Documentation: https://pandas.pydata.org/
• NumPy Documentation: https://numpy.org/
• Scikit-learn Documentation: https://scikit-learn.org/stable/
• Matplotlib Documentation: https://matplotlib.org/
• Seaborn Documentation: https://seaborn.pydata.org/


👩‍💻 Author
Rizana Sherin
