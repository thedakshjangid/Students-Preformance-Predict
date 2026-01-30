# Students Preformance Predict

This repository contains a **machine learning project** to **predict student performance** using educational data. The model analyzes student-related features and predicts academic outcomes.

---

## 📌 Project Overview

The objective of this project is to build a predictive model that estimates student performance based on demographic and academic-related attributes such as gender, parental education, lunch type, and test preparation.

This project demonstrates a complete **machine learning pipeline**, including data preprocessing, feature engineering, model training, and evaluation.

---

## 🗂️ Dataset

The dataset used in this project is the **Students Performance in Exams** dataset from Kaggle.

🔗 **Dataset Link:**  
https://www.kaggle.com/datasets/spscientist/students-performance-in-exams

### Dataset Description
- Gender
- Race/Ethnicity
- Parental level of education
- Lunch type
- Test preparation course
- Math score
- Reading score
- Writing score

⚠️ **Note:**  
The dataset is **not included** in this repository due to size and licensing constraints. Please download it directly from Kaggle using the link above.

---

## 🧠 Model & Approach

- **Problem Type:** Classification / Regression  
- **Algorithm Used:** XGBoost  
- **Evaluation Metric:** Accuracy  

### Workflow
1. Data loading and exploration
2. Data cleaning and preprocessing
3. Encoding categorical features
4. Train-test split
5. Model training using XGBoost
6. Model evaluation

---

## 📊 Model Performance

- **Final Accuracy:** **98%**

> Accuracy is reported on the test/validation dataset after preprocessing.

---

## 🧪 Libraries & Tools

- Python
- NumPy
- Pandas
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn

---

## 🚀 How to Run the Project

```bash
# Clone the repository
git clone https://github.com/Naman0911/Students-Preformance-Predict.git

# Navigate into the project directory
cd Students-Preformance-Predict

# Install required dependencies
pip install -r requirements.txt

# Run the training script
python train.py
```

*(Update script names if different in your project.)*

---

## 📁 Project Structure

```
Students-Preformance-Predict/
├── data/                # Dataset directory (ignored by git)
├── notebooks/           # EDA and experiments
├── src/                 # Source code
├── models/              # Saved models
├── requirements.txt
└── README.md
```

---

## 👤 Author

**Naman Upadhyay**

---

## ⭐ Acknowledgements

- Kaggle
- Students Performance in Exams Dataset
- XGBoost & Scikit-learn Documentation

---

If you find this project useful, feel free to ⭐ the repository!
