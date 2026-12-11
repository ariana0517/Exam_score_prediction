## Exam Score Prediction
Predicting exam scores based on past performances and study habits using machine learning in Python

## Overview 
This project explores how factors such as sleep hours, study hours and past performance relate to exam results.

## Dataset
Each row is a student. The columns used are: 

|Column| Description |
|---|---|
|study_hours| Hours spent studying |
|attendance_percent| Percentage of attendance |
|previous_score| Score on previous exam |
|sleep_hours|Average hours of sleep|
|exam_score| Final exam score|

Source: Practice dataset shared by the Instagram page Python Hubb

## Getting Started

Requirements 
- Python
- pandas
- matplotlib
- scikit-learn

Install them with: 

``` pip install pandas matplotlib scikit-learn ```

Running the Project

```
git clone https://github.com/ariana0517/Exam_score_prediction.git
cd Exam_score_prediction
jupyter notebook model.ipynb

```

## Approach
- Exploratory Data Analysis
- Split the data: 80% for training, 20% for testing, random_state = 42 
- Train a model
- Evaluate: Measure performance on unseen data

## Project Structure

```
├ model.ipynb
├ README.md
├ student_performance_messy.csv
```

## Future Improvements 
- Try other models (Random Forest) and compare the results
- Add more features
- Tune Model Settings
