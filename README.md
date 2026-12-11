# COVID-19 Outcome Prediction

Machine Learning and Data Science (ENCS5341) project at Birzeit University, January 2024, by Rama Alaqra and Ameer Zedany, supervised by Dr. Yazan Abu Farha.
Five classifiers predict a COVID-19 diagnosis from a yes/no symptom survey of 5,434 people.

**Live demo:** https://rama-alaqra.github.io/covid19-outcome-prediction/
Switch symptoms on and off to see each model's prediction, and compare the models with ROC curves and confusion matrices. (Student project, not a medical tool.)

## Approach

1. **Explore:** 5,434 rows, 21 yes/no columns, no missing values; 80.7% of people are positive
2. **Visualise:** count plots per symptom split by diagnosis, and a correlation heatmap
3. **Select features:** drop "Wearing Masks" and "Sanitization from Market" (no variation) and keep the five most frequent answers: dry cough, fever, sore throat, breathing problem, running nose
4. **Train:** 70/30 split (random_state 42); KNN with k = 1 and 3 as baselines, logistic regression, and random forest and SVM tuned with GridSearchCV (5-fold)
5. **Evaluate:** accuracy, ROC-AUC, precision, recall, F1, confusion matrices and ROC curves

## Results (test set, 1,631 people)

| Model | Test accuracy | ROC-AUC | Recall | Best parameters |
|---|---|---|---|---|
| KNN (k=1) | 88.17% | 84.13% | 90.72% | |
| KNN (k=3) | 92.52% | 89.47% | 98.25% | |
| Logistic regression | 90.74% | 91.99% | 97.49% | |
| Random forest | 92.52% | **95.42%** | 98.63% | gini, max depth 5, sqrt features, 200 trees |
| SVM | **92.70%** | 86.79% | 98.63% | RBF kernel, C = 100, gamma = 0.1 |
| Always predict positive | 80.63% | 50.00% | 100% | |

The report quotes training accuracy; the table above uses the held-out test set. ROC-AUC uses predicted probabilities.

## Files

- [untitled4 (6).py](untitled4%20(6).py): the full analysis and model code
- [Covid Dataset.csv](Covid%20Dataset.csv): the survey data
- [index.html](index.html): the interactive demo page
- [1191344_Rama_1190482_Ameer (1).zip](1191344_Rama_1190482_Ameer%20(1).zip): report (PDF), notebook, data and code

Built with Python, pandas, scikit-learn, Matplotlib, seaborn and Plotly.

![image](https://github.com/Rama1972001/Machine-Learning-and-Data-Science-Final-Project/assets/110572038/68068049-52d8-415b-9ba7-b060a818201b)

![image](https://github.com/Rama1972001/Machine-Learning-and-Data-Science-Final-Project/assets/110572038/14e4eb72-a5d2-4ea8-9bb3-58821205be58)
