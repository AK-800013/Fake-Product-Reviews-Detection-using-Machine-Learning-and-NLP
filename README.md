# Fake-Product-Reviews-Detection-using-Machine-Learning-and-NLP

### Problem Statement:-

With the rapid growth of e-commerce platforms, customer reviews have become a crucial factor influencing purchasing decisions. However, the rise of fake or manipulated product reviews poses a significant threat to both consumers and businesses. These deceptive reviews are often generated to artificially boost or degrade product ratings, misleading potential buyers and undermining trust in online platforms. Detecting such fake reviews manually is time-consuming and ineffective at scale. This project aims to leverage machine learning techniques to automatically identify and classify fake product reviews based on text content and reviewer behavior, improving review reliability and consumer trust.


### Description:-

Description: The generated fake reviews dataset, containing 20k fake reviews and 20k real product reviews. OR = Original reviews (presumably human created and authentic);
CG = Computer-generated fake reviews.


### Python Libraries and Packages Used:-

1) NumPy
2) Pandas
3) Matplotlib
4) Seaborn
5) Warnings
6) nltk
7) String
8) naive_bayes
9) feature_extraction
10) sklearn.model_selection
11) SVM(Support Vector Machine)
12) Logistic Regression
13) Decision Tree Algo.
14) KNN Classifier
15) RandomForest Classifier


### Techniques Used for Text Preprocessing:-

* Removing punctuation character
* Transfoeming text to lower case
* Eliminating Stopwords
* Stemming
* Lemmatizing
* Removing digits

## Machine Learning Algorithms Used:-

1) Logistic Regression
2) KNN
3) SVM Classifier
4) Decision Tree Classifier
5) Random Forests Classifier
6) Multinomial Naives Bayes

## Performance of various ML Models & Accuracy Score:-

1) Logistic Regression Accuracy: 86.68%
2) K Nearest Neighbors Accuracy: 57.99%
3) Decision Tree Classifier Accuracy: 73.9%
4) Random Forests Classifier Accuracy: 84.1%
5) Support Vector Machine Accuracy: 88.49%
6) Multinomial Naive Bayes accuracy: 84.95%


## Conclusion:-

This project successfully demonstrated the use of machine learning to detect fake product reviews. After preprocessing the text data and applying models like Logistic Regression, Naive Bayes, SVM, Decision Tree, and Random Forests, we found that best model is SVM algo. performed best based on accuracy and F1-score. The results show that machine learning can effectively identify deceptive reviews, helping to maintain trust in online platforms. Future improvements could include using deep learning models and additional features to enhance detection accuracy.
