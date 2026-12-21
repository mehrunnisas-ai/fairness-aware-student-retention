Fairness-Aware & Explainable Student Retention Analytics

![Preprint
Author: Mehrunnisa Salim Shaikh
Affiliation: School of Computing and Engineering, University of West London (UAE)

Overview

Predictive learning analytics are increasingly used in higher education to flag students at risk of academic attrition. However, unconstrained classifiers trained on historical student records risk encoding demographic and socioeconomic disparities into automated early-warning flags while offering educators little transparency into why a student is struggling.
This repository accompanies the preprint "Demographic Disparities and Fairness-Aware Predictive Modeling in Higher Education Student Retention". It provides a leak-free, reproducible machine learning pipeline that:
1. Evaluates multi-class student retention prediction (Dropout, Enrolled, and Graduate) on the benchmark higher education dataset curated by Realinho et al. (2021) (N = 4,424 students, 35 features).
2. Audits subgroup disparities across Gender and Enrollment Age using Equal Opportunity (True Positive Rate) and False Positive Rate parity metrics.
3. Generates global and local feature attributions using SHAP (SHapley Additive exPlanations) to support transparent, educator-in-the-loop advising.

Key Empirical Findings


Model Configuration	Overall Accuracy	Dropout Precision	Dropout Recall	Dropout F1	Enrolled Recall	Graduate F1
Baseline Random Forest
	62.3%	0.66	0.63	0.64	0.19	0.72
Baseline Logistic Regression
	64.9%	0.77	0.56	0.65	0.01	0.74
Tuned Logistic Regression (L1, C=1.0)
	76.7%	0.81	0.77	0.79	0.28	0.85
Tuned Random Forest (n_estimators=50, max_depth=10, entropy)
	78.0%	0.82	0.78	0.80	0.37	0.86

• Demographic & Financial Disparities: Attrition varies substantially by enrollment age (mean age 26.1 years for dropouts vs. 21.8 years for graduates), gender (45.1% male dropout rate vs. 25.1% female dropout rate), and tuition payment standing (r = 0.32 with persistence).
• Ambiguity of the Intermediate Enrolled Class: Even after hyperparameter tuning, recall on currently Enrolled students remains low (0.37), demonstrating that static administrative records cannot reliably separate temporary academic hesitation from imminent disengagement without fine-grained temporal and behavioral signals.


Citation

If you use this code or reference the findings in your research, please cite:
bibtex
/n @misc{shaikh2026retention,
/n author       = {Shaikh, Mehrunnisa Salim},
/n  title        = {Demographic Disparities and Fairness-Aware Predictive Modeling in Higher Education Student Retention},
/n  year         = {2026},
/n  howpublished = {Preprint},
/n  note         = {School of Computing and Engineering, University of West London}
}
