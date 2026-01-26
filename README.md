# Phishing URL Detection using Machine Learning

This project implements a basic machine learning approach to detecting phishing URLs using handcrafted, URL-based features and a Random Forest classifier.

URLs are transformed into numerical features such as length, number of special characters, presence of IP addresses, use of HTTPS, number of subdomains, and whether the URL uses a known shortening service. These features are used to train and evaluate a binary classifier that predicts whether a URL is malicious or legitimate.

The model achieves very high accuracy and consistent cross-validation results. Further analysis suggests that the dataset is relatively easy to classify, with clear separations between phishing and legitimate URLs rather than issues such as data leakage or class imbalance.

This project is intended as a learning exercise in feature engineering, traditional machine learning workflows, and model evaluation. Future work includes testing on more challenging datasets, performing hyperparameter tuning, and comparing against other classification models.

---
