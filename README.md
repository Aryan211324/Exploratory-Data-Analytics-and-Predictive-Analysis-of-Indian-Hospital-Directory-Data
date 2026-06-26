# Exploratory Data Analytics and Predictive Analysis of Indian Hospital Directory Data

## 📌 Overview
This project performs an end-to-end analysis of an Indian hospital directory dataset, combining **exploratory data analysis (EDA)** with **machine learning classification models**. The goal is to uncover patterns in hospital distribution, categories, and emergency service availability, and to evaluate how well different ML models can classify hospitals based on their attributes.

## 📊 Dataset
- **Source file:** `hospital_directory (1).csv`
- **Size:** 5,000+ hospital records
- **Attributes:** 48 columns covering hospital location (state/district), category, ownership, services offered, emergency facilities, and infrastructure details

## 🔍 Project Workflow
1. **Data Cleaning & Preprocessing**
   - Handled missing values
   - Encoded categorical variables
   - Standardized inconsistent entries across the dataset

2. **Feature Selection**
   - Identified the most relevant attributes for classification
   - Reduced noise and dimensionality for better model performance

3. **Exploratory Data Analysis (EDA)**
   - Analyzed hospital distribution across states and districts
   - Studied category-wise and emergency-service-wise patterns
   - Visualized trends using Matplotlib and Seaborn

4. **Model Building & Evaluation**
   - Trained and compared four classification models:
     - Decision Tree
     - Random Forest
     - K-Nearest Neighbors (KNN)
     - Support Vector Machine (SVM)
   - Evaluated using accuracy and other classification metrics
   - **Random Forest and KNN achieved the best performance, with accuracy up to 98.6%**

## 🛠️ Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook

## 📁 Repository Structure
```
├── hospital_directory (1).csv          # Raw dataset
├── predictive analytics final project.ipynb   # Full analysis & model code
└── README.md
```

## 🚀 How to Run
1. Clone this repository
   ```bash
   git clone https://github.com/Aryanagarwal2406/Exploratory-Data-Analytics-and-Predictive-Analysis-of-Indian-Hospital-Directory-Data.git
   ```
2. Install dependencies
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn jupyter
   ```
3. Open and run the notebook
   ```bash
   jupyter notebook "predictive analytics final project.ipynb"
   ```

## 📈 Key Results
| Model | Highlights |
|---|---|
| Random Forest | Up to 98.6% accuracy — top performer |
| KNN | Up to 98.6% accuracy — top performer |
| Decision Tree | Strong baseline performance |
| SVM | Competitive, slightly lower accuracy |

## 🎯 Purpose
This project was built for academic learning purposes, with a focus on applying the complete data science workflow — from raw, real-world data to a clean, evaluated predictive model — to a healthcare-domain dataset.

## 👤 Author
**Aryan Agarwal**
[LinkedIn](https://linkedin.com/in/aryanagarwal24) • [GitHub](https://github.com/Aryanagarwal2406)
