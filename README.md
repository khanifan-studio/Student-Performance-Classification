# Student Performance Classification

## Overview
Machine learning project to classify students' academic performance using logistic regression and provide personalized learning recommendations.

## Known Issue: Data Leakage
The 90.4% accuracy below does **not** show real predictive power. The model inputs include `Total_Score`, and the grade is assigned directly from that score. The other score columns nearly rebuild it.

Same model and train/test split, with different inputs:

| Input | Accuracy |
|---|---|
| All columns | about 90% |
| Without `Total_Score` | about 90% |
| Without any score columns | about 16% |
| Baseline: always predict "C" | about 46% |

The notebooks and saved model have not been corrected yet.

## Execution Status
Full pipeline successfully executed with results:
- **preprocessing.ipynb** - Data cleaned and processed
- **train_model.ipynb** - Model trained with **90.4% accuracy**
- **predict.ipynb** - Student grades predicted
- **recommender.ipynb** - Learning recommendations generated

## Output Files Generated

### Processed Data (`data/processed/`)
1. **preprocessed_data.csv** - Cleaned and processed student data
2. **predicted_grades.csv** - Predicted student grades
3. **recommendation_output.csv** - Personalized learning recommendations

### Trained Model (`models/`)
- **student_grade_model.pkl** - Logistic Regression classifier (trained model)

## Model Performance

### Accuracy: 90.4% (affected by data leakage, see above)

### Classification Report:
```
               precision    recall  f1-score   support
           A       0.33      0.60      0.43         5
           B       0.75      0.96      0.84       134
           C       0.99      0.88      0.93       450
           D       0.96      0.91      0.93       358
           F       0.65      1.00      0.79        53

    accuracy                           0.90      1000
   macro avg       0.74      0.87      0.78      1000
weighted avg       0.92      0.90      0.91      1000
```

## How to Run

### Prerequisites
```powershell
# Activate virtual environment
.\.venv\Scripts\Activate.ps1
```

### Option 1: Run in VS Code (Jupyter Notebook)
1. Open the `scripts/` folder in VS Code
2. Open notebooks in sequence:
   - `preprocessing.ipynb`
   - `train_model.ipynb`
   - `predict.ipynb`
   - `recommender.ipynb`
3. Run each cell with **Shift + Enter** or click "Run Cell"

### Option 2: Run via Command Line
```powershell
# Install dependencies (if needed)
pip install pandas numpy scikit-learn jupyter

# Execute notebooks
jupyter nbconvert --to notebook --execute scripts/preprocessing.ipynb
jupyter nbconvert --to notebook --execute scripts/train_model.ipynb
jupyter nbconvert --to notebook --execute scripts/predict.ipynb
jupyter nbconvert --to notebook --execute scripts/recommender.ipynb
```

## Pipeline Explanation

### 1. preprocessing.ipynb
**Purpose**: Data cleaning and preparation

**Process**:
- Load raw data from `data/raw/student_performance.csv`
- Handle missing values (fill with 'Unknown')
- Remove duplicate rows
- Drop unnecessary columns (Student_ID, Names, Email)
- One-hot encode categorical features
- Min-max scaling for numeric features
- Save to `data/processed/preprocessed_data.csv`

---

### 2. train_model.ipynb
**Purpose**: Train classification model

**Process**:
- Load preprocessed data
- Split data (80% train, 20% test)
- Train Logistic Regression with `class_weight='balanced'`
- Evaluate with accuracy score and classification report
- **Result**: 90.4% accuracy
- Save model to `models/student_grade_model.pkl`

---

### 3. predict.ipynb
**Purpose**: Predict student grades

**Process**:
- Load trained model and preprocessing artifacts
- Apply preprocessing to all data
- Generate grade predictions (A, B, C, D, F)
- Save results to `data/processed/predicted_grades.csv`

---

### 4. recommender.ipynb
**Purpose**: Generate personalized learning recommendations

**Process**:
- Load predicted grades
- Create recommendations based on grade:
  - **Grade A**: "Maintain excellent performance"
  - **Grade B**: "Focus on weak areas"
  - **Grade C**: "Increase study hours"
  - **Grade D**: "Need immediate intervention"
  - **Grade F**: "Critical support needed"
- Save to `data/processed/recommendation_output.csv`

---

## Features Used by Model

The model uses every column left after preprocessing, including age and the midterm, final, assignment, quiz, participation, project and total scores. Other inputs:
1. **Gender** - Student gender
2. **Department** - Academic department
3. **Attendance (%)** - Class attendance percentage
4. **Study Hours per Week** - Weekly study time
5. **Sleep Hours per Night** - Daily sleep duration
6. **Parent Education Level** - Parents' education level
7. **Family Income** - Family income level
8. **Stress Level (1-10)** - Student stress level
9. **Internet Access at Home** - Internet availability
10. **Extracurricular Activities** - Participation in activities

## Target Variable
Model predicts 5 grade classifications:
- **A** - Excellent
- **B** - Good
- **C** - Satisfactory
- **D** - Poor
- **F** - Fail

## Model Optimization Tips

To improve accuracy:
1. **Hyperparameter Tuning** - Adjust `class_weight`, `C`, `solver`
2. **Feature Engineering** - Create new informative features
3. **Try Different Models** - RandomForest, SVM, GradientBoosting, Neural Networks
4. **Data Augmentation** - Collect more training data
5. **Cross Validation** - Use K-Fold CV for robust evaluation
6. **Class Balancing** - Handle imbalanced grade distribution (especially Grade A)

## Project Structure

```
student-performance-classification/
├── data/
│   ├── raw/
│   │   └── student_performance.csv (original data)
│   └── processed/
│       ├── preprocessed_data.csv (cleaned data)
│       ├── predicted_grades.csv (predictions)
│       └── recommendation_output.csv (recommendations)
├── models/
│   └── student_grade_model.pkl (trained model)
├── scripts/
│   ├── preprocessing.ipynb
│   ├── train_model.ipynb
│   ├── predict.ipynb
│   └── recommender.ipynb
├── README.md (English)
├── README_ID.md (Indonesian)
└── .venv/ (Python virtual environment)
```

## Use Cases
- Predict student academic performance based on various factors
- Identify at-risk students needing intervention
- Provide personalized learning recommendations
- Analyze factors influencing student success

## Next Steps
- Deploy model as API service
- Create interactive dashboard for recommendations
- Collect more student data for improved accuracy
- Implement real-time prediction system
- Add student feedback loop for model improvement

## Author
Khanifan (@Lucafivan)

---

**Project Status**: Learning project, not production ready (data leakage not yet fixed)
