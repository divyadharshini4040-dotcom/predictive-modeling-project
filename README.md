The script will:

Load and explore the dataset
Split data into training and test sets (80/20)
Train all three models
Print accuracy and classification reports to the console
Save two visualization plots as PNG files


📊 Results
ModelAccuracyAUCLogistic Regression~97%~0.99     Decision Tree~94%~0.96R    andom Forest~97%~0.99

Results may vary slightly due to random state differences.


📈 Visualizations
Confusion Matrices + ROC Curves
Shows true/false positives and the trade-off between sensitivity and specificity for each model.
Feature Importance (Random Forest)
Shows which features contribute most to predictions.

🧠 Concepts Covered
ConceptDescriptionTrain/Test Split80% training, 20% testing with stratificationFeature ScalingStandardScaler applied for Logistic RegressionConfusion MatrixEvaluates TP, TN, FP, FN for each classROC CurvePlots sensitivity vs. 1-specificity at various thresholdsAUC ScoreArea under ROC curve — closer to 1.0 is betterFeature ImportanceWhich features drive Random Forest predictions

📚 Dataset
Breast Cancer Wisconsin (Diagnostic) — built into sklearn.datasets

569 samples, 30 features
Binary classification: Malignant (0) vs Benign (1)
No missing values — ready to use out of the box


🤝 Acknowledgements

scikit-learn — ML algorithms and datasets
Matplotlib & Seaborn — visualizations

