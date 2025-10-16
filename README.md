# 🏨 Web Tracking Meets Machine Learning: Unveiling Booking Patterns and Mitigating Bias in Sports Hotels

### 📘 Introduction

The hospitality industry thrives on online bookings, making it a key domain for applying **machine learning** to improve conversion rates.
However, hotel websites often attract many visitors who never complete a booking. This project focuses on predicting which visitors are **most likely to book** by analyzing **web tracking data** such as visit frequency, number of page views, and offer categories viewed.

Beyond simple prediction, the project emphasizes **fairness and bias mitigation**, ensuring that models make equitable predictions across different user behaviors and segments.

---

### 🎯 Project Objectives

* Analyze visitor web activity to uncover **booking behavior patterns**.
* Develop and evaluate multiple **classification models** to predict booking likelihood.
* Perform **exploratory data analysis (EDA)** to understand visitor intent and engagement.
* Visualize **decision boundaries** and identify underfitting or overfitting tendencies.
* Implement **bias detection and mitigation** techniques to ensure fair predictions.

---

### 🧩 Dataset Overview

The dataset represents **anonymized web tracking data** from a sports hotel booking website, containing features such as:

* Number of site visits
* Number of pages viewed
* Offer categories viewed
* Booking outcome (target variable)

This behavioral dataset allows us to connect digital interactions with real-world booking intentions.

---

### 🧠 Methodology

#### 1. Data Preprocessing

* Handling missing values and encoding categorical features.
* Normalization of continuous variables for fair comparison between models.

#### 2. Exploratory Data Analysis (EDA)

* Insights into **visitor behavior patterns**: most users browse more than they book.
* **Popular sports categories**: Running emerged as the most viewed, reflecting audience trends.
* Visual exploration of variable relationships using pairplots, histograms, and correlation matrices.

#### 3. Model Building

* Implemented multiple **classification algorithms** including:

  * Logistic Regression
  * Decision Tree Classifier
  * Random Forest Classifier
  * Support Vector Machine (SVM)
* Evaluated model performance using **accuracy, precision, recall, F1-score,** and **ROC-AUC**.

#### 4. Bias and Fairness Evaluation

* Checked for biases in model predictions and data distributions.
* Explored the impact of individual features on predicted outcomes.
* Investigated overfitting/underfitting using simplified two-feature models (visits vs. page views).

#### 5. Visualization

* **Decision boundary plots** to show classifier separation and performance.
* **Feature importance visualizations** to highlight key predictive factors.

---

### 📊 Key Findings

* Frequent site visits and high page engagement strongly correlate with booking intent.
* Certain offer categories introduce subtle **biases** influencing prediction accuracy.
* Simpler models (e.g., logistic regression) provide more interpretable insights, while ensemble models achieve higher accuracy.

---

### ⚖️ Fairness and Bias Mitigation

This study incorporates fairness considerations to ensure unbiased decision-making.
By visualizing and comparing model predictions, potential disparities were identified and addressed through:

* Balanced data sampling
* Feature sensitivity analysis
* Transparent interpretation of decision boundaries

---

### 🛠️ Tech Stack

* **Language:** Python
* **Environment:** Jupyter Notebook
* **Libraries:**

  * Data Handling: `pandas`, `numpy`
  * Visualization: `matplotlib`, `seaborn`, `plotly`
  * Machine Learning: `scikit-learn`
  * Fairness Evaluation: Custom statistical and visualization techniques

---

### 📈 Results

* The best-performing model achieved strong accuracy and generalization.
* Bias mitigation steps improved fairness metrics without significantly reducing performance.
* Visual comparisons highlighted that some models, though accurate, were more prone to overfitting visitor patterns.

---

### 🚀 Future Work

* Integrate real-time visitor tracking for live booking prediction.
* Incorporate deep learning architectures (e.g., Neural Networks) for complex pattern detection.
* Expand fairness evaluation using frameworks such as `AIF360` or `Fairlearn`.

---

### 📚 Conclusion

This project bridges **web analytics** and **ethical machine learning**, revealing valuable booking insights for sports hotels while ensuring fairness and transparency. It demonstrates how **data-driven predictions** can enhance business outcomes responsibly.

---
