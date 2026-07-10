**Heart Disease Risk Prediction with Logistic Regression**

This project analyzes a dataset using supervised machine learning to classify patients as having heart disease or not, based on clinical measurements collected during cardiac evaluations.

**Motivation**

Analyzing this dataset can help primary care physicians and cardiologists identify patients at risk of heart disease earlier. Predicting risk from clinical features can support screening and guide treatment decisions, which matters given that heart disease is the leading cause of death in the United States.

**Dataset Information**

This dataset comes from the UCI Machine Learning Repository and was collected by Robert Detrano at the Cleveland Clinic Foundation in 1988. It contains 303 patient records with 13 clinical features (including age, cholesterol, blood pressure, and chest pain type) and a binary target indicating heart disease presence.

**What I Analyzed**
1. Max heart rate (thalach) and ST depression (oldpeak) by class: both showed meaningfully different distributions between patients with and without heart disease
2. Correlation heatmap across all 13 features and the target: identified which clinical variables move together and which are most associated with disease
3. Class balance: 160 patients with heart disease vs. 137 without — balanced enough for reliable classification
4. Feature scales varied widely (e.g., cholesterol up to 564 mg/dl vs. binary features like fbs), motivating standardization before fitting

**What I Found/Produced**
1. Logistic regression model (standardized features) achieved 85% training accuracy
2. Number of major vessels (ca) had the largest positive standardized coefficient; max heart rate (thalach) had the largest negative coefficient
3. Age had a near-zero coefficient once other features were included, suggesting it adds little marginal predictive value on its own
4. Confusion matrix showed 26 false negatives vs. 19 false positives at the default 0.5 threshold — sensitivity of 81%, specificity of 88.1%
5. Raising the decision threshold to 0.7 reduced false positives (19 → 8) but increased false negatives (26 → 40), illustrating the clinical tradeoff between over- and under-diagnosis
6. Compared four models (single feature, top-3 features, full unstandardized, full standardized): full-feature models outperformed reduced ones, cutting missed disease cases nearly in half

**How to Run**
1. Use pandas, numpy, matplotlib, and scikit-learn
2. Install with: pip install pandas numpy matplotlib scikit-learn
3. jupyter notebook Sarah_Rapier_Project_2.ipynb

**Key Results**
1. The full 13-feature model, standardized, was the best-performing and most clinically useful — minimizing missed disease cases while remaining interpretable
2. Chest pain type (cp) was the most influential single feature, with model uncertainty concentrated at the intermediate category (CP = 3)
3. Threshold tuning revealed a direct, quantifiable tradeoff between catching more true disease cases and generating more false alarms
4. Age alone is a weak predictor once other clinical features are accounted for
5. Model is trained and evaluated on a single-site dataset (303 patients, one hospital), so generalization to other populations is untested

**Skills Demonstrated**
1. Python: (pandas, NumPy, matplotlib, scikit-learn)
2. Data cleaning & preprocessing: handling missing values, encoding a binary target from a multi-class label
3. Standardization: StandardScaler for coefficient interpretability and faster convergence
4. Supervised learning: logistic regression, sigmoid function, binary cross-entropy loss, gradient descent
5. Model evaluation: confusion matrices, accuracy, sensitivity/specificity, decision threshold tuning
6. Data visualization: histograms, correlation heatmaps, probability-vs-feature scatterplots
7. Statistical reasoning: interpreting standardized coefficients, log-odds, and classification tradeoffs
8. Communication: translating quantitative model behavior into clinically meaningful conclusions
