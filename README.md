**Project Overview:**

This project, "Explainable Machine Learning for Multi-Class Power Quality Disturbance (PQD) Classification Using SHAP and Feature Importance Analysis", presents an explainable AI framework to detect and classify different types of PQDs such as voltage sag, swell, harmonics, and transients.
The framework combines both traditional machine learning algorithms — Logistic Regression (LR), Decision Tree (DT), Random Forest (RF), Support Vector Machine (SVM), XGBoost — and a 1D Convolutional Neural Network (1D-CNN) to achieve high accuracy and interpretability for smart grid monitoring systems.


**Key Steps :**

Data Preprocessing:

* Replaced invalid negative Total Harmonic Distortion (THD) values with zero for physical correctness.
* Detected and capped outliers using the Interquartile Range (IQR) method. 
* Encoded categorical features and normalized all numeric attributes using Z-score standardization.

Feature Selection: Retained essential electrical and DWT-based features such as RMS Voltage, Peak Voltage, THD, and Signal-to-Noise Ratio (SNR).

Model Development: Trained six ML models and one DL model (1D-CNN) to classify five PQD classes — Normal, Sag, Swell, Transient, and Harmonics.

Evaluation: Applied metrics such as Accuracy, Precision, Recall, and F1-score. Performed 5-fold cross-validation to assess model stability and generalization. Used SHAP and feature importance analysis to interpret model decisions.

**Key Findings:** 

Top Performance: Logistic Regression achieved the highest test accuracy (99.79%), followed closely by XGBoost and 1D-CNN (both 99.58%).

Model Robustness: Cross-validation confirmed highly consistent performance with mean accuracy ≈ 99.4%, indicating excellent generalization.

Interpretability: SHAP analysis identified THD, RMS Voltage, and Peak Voltage as the most influential features driving PQD classification decisions.

**Practical Implications:**

* The proposed framework provides a transparent, interpretable, and reliable approach for PQD monitoring — bridging data-driven learning and engineering insight.
* It can be integrated into real-time grid monitoring systems to enhance power quality, fault detection, and smart grid reliability.
