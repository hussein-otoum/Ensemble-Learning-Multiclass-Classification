Ensemble Learning – Multiclass Classification

Project Overview

This project implements an Ensemble Learning approach for Multiclass Classification using the Scikit-learn Digits Dataset.

The dataset contains 1,797 samples representing handwritten digits from 0 to 9, making it a 10-class classification problem.

Machine Learning Models

Three individual classification models were implemented:

1. Random Forest Classifier
2. Support Vector Machine (SVM)
3. K-Nearest Neighbors (KNN)

Ensemble Learning

A Soft Voting Classifier was implemented to combine the predictions of the three models.

The ensemble averages the predicted class probabilities and selects the class with the highest average probability.

Dataset

* Dataset: Scikit-learn Digits Dataset
* Number of Classes: 10 (0–9)
* Number of Samples: 1,797
* Image Dimensions: 8 × 8 pixels
* Number of Features: 64

Evaluation Metrics

The models were evaluated using:

* Accuracy
* Precision (Macro)
* Recall (Macro)
* F1-Score (Macro)
* Classification Report
* Confusion Matrix

Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook
* Kaggle

Kaggle Notebook

View the Complete Project on Kaggle

Project Files

* Ensemble_Learning_Multiclass_Classification.ipynb
* README.md

Author

Hussein Zaid Al-Otoum

Conclusion

This project compares three different machine learning classifiers and combines them using Soft Voting to evaluate the effectiveness of ensemble learning in multiclass classification.
