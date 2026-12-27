# Task 2: Student Performance Analysis

## Objective
To analyze factors affecting student performance and predict the Final Exam Score using Exploratory Data Analysis (EDA) and Machine Learning models.

## Dataset
- **File:** student_performance_dataset.csv
- **Rows:** 1000
- **Columns:** 10
- **Columns:** Student_ID, Gender, Ethnicity, Study_Hours_per_Week, Attendance_Rate, Previous_Scores, Parental_Education_Level, Internet_Access_at_Home, Extracurricular_Activities, Final_Exam_Score

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Work Done
- Loaded the dataset and checked the first and last rows
- Checked dataset information, shape, and columns
- Checked for null values and duplicates (none found)
- Performed statistical summary using `describe()`
- Visualized Final Exam Score distribution using a Histogram
- Analyzed Study Hours vs Final Exam Score using a Scatter Plot
- Analyzed Attendance Rate vs Final Exam Score using a Scatter Plot
- Compared Parental Education Level and Internet Access at Home with Final Exam Score using Bar Plots
- Studied correlation between numerical features using a Heatmap

## Key Insights
- Study Hours per Week has the strongest correlation with Final Exam Score (0.68)
- Previous Scores also strongly affect the final score (0.53)
- Attendance Rate has a moderate positive correlation (0.28)
- Parental Education Level and Internet Access at Home show very little difference in average scores
- Most students score between 60 and 85 in the final exam

## Machine Learning Models
- Encoded categorical columns using One-Hot Encoding (13 features after encoding)
- Split data into training (800 rows) and testing (200 rows)
- Applied feature scaling using StandardScaler
- Built and compared three regression models

| Model | MAE | R2 Score |
| --- | --- | --- |
| Linear Regression | 5.13 | 0.80 |
| Decision Tree | 7.10 | 0.58 |
| Random Forest | 5.42 | 0.77 |

## Feature Importance
- Study_Hours_per_Week: 0.51
- Previous_Scores: 0.30
- Attendance_Rate: 0.13

## Conclusion
Linear Regression is the best model with an R2 Score of 0.80. Study hours and attendance have a strong impact on student performance.

## Files
- `Student_performance_analysis.ipynb` - Complete analysis and model notebook
- `student_performance_dataset.csv` - Dataset
