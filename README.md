
# Multi-Model Ensemble for Noisy Data Classification

## Student Information

| Information | Details |
|---|---|
| Student Name | Adeel Ahmed |
| Roll Number | 24F-AI-209 |
| Section | A2 |
| Department | BS Artificial Intelligence |
| Course | Machine Learning |
| University | Dawood University of Engineering and Technology, Karachi |
| Assignment | Complex Computing Problem (CCP) |

## Project Overview

This project focuses on applying multiple machine learning classification algorithms to a noisy Titanic Survival dataset.

The main purpose is to handle missing values, outliers, irrelevant features, and noisy data while comparing the performance of individual classifiers and ensemble learning techniques.

## Objectives

- Understand the impact of noisy data on machine learning models.
- Perform data preprocessing and feature engineering.
- Handle missing values and extreme outliers.
- Implement supervised classification algorithms.
- Compare Bagging and Boosting techniques.
- Analyze overfitting and regularization.
- Evaluate model performance using different metrics.

## Dataset

The project uses the Titanic Survival dataset with an offline synthetic data fallback.

- Total records: 891
- Original columns: 11
- Training data: 80%
- Testing data: 20%
- Target variable: Survived
- Classification type: Binary Classification

## Machine Learning Algorithms

1. Decision Tree Classifier
2. Gaussian Naive Bayes
3. Support Vector Machine (SVM)
4. Bagging Classifier
5. Gradient Boosting Classifier

## Project Methodology

1. Import required Python libraries.
2. Load and explore the dataset.
3. Identify missing values and outliers.
4. Remove irrelevant features.
5. Perform feature engineering.
6. Apply imputation, encoding and scaling.
7. Perform feature selection.
8. Split the dataset into training and testing sets.
9. Train individual and ensemble models.
10. Apply 5-fold stratified cross-validation.
11. Evaluate and compare model performance.
12. Analyze overfitting and visualize results.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Google Colab

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Cross-Validation
- Training and Testing Accuracy

## Model Performance

The following results are taken from the saved notebook outputs.

| Model | Test Accuracy |
|---|---:|
| Decision Tree | 65.92% |
| Gaussian Naive Bayes | 65.92% |
| Support Vector Machine | 68.72% |
| Bagging Classifier | 64.25% |
| Gradient Boosting | 70.39% |

Gradient Boosting achieved the highest accuracy in the saved notebook evaluation.

## Repository Structure

- 24F-AI-209_Adeel_Ahmed_Ensemble_Noisy_Data.ipynb
- Complex Computing Problem Report - Adeel Ahmed.pdf
- README.md

## How to Run

1. Download or clone this repository.
2. Open the Jupyter Notebook in Google Colab or Jupyter Notebook.
3. Install the required Python libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

4. Run all notebook cells in sequence.
5. View the model results, graphs and confusion matrices.

## Conclusion

This project demonstrates how data preprocessing, feature selection, regularization and ensemble learning can improve machine learning classification on noisy datasets.

Gradient Boosting achieved the best performance in the saved notebook experiment. The project also demonstrates how pruning and regularization can reduce overfitting.

## Author

**Adeel Ahmed**

Roll Number: 24F-AI-209

BS Artificial Intelligence

Dawood University of Engineering and Technology, Karachi

---

This project was developed for academic and educational purposes as part of the Machine Learning course.
