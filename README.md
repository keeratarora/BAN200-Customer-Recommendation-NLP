# Predicting Customer Recommendations Using NLP and Machine Learning

## Course Information

- Course: BAN200 – Sentiment Analysis and Text Mining
- Institution: Seneca Polytechnic
- Project: Final Course Project
- Semester: Fall 2026

## Project Overview

This project applies Natural Language Processing (NLP) and machine learning to predict whether customers recommend clothing products based on their written reviews.

The objective is to help online retailers identify potentially dissatisfied customers, understand customer feedback and support business decision-making.

## Dataset

Women's E-Commerce Clothing Reviews

- Original records: 23,486
- Cleaned records: 22,634
- Training records: 18,107
- Testing records: 4,527
- Input variable: Review Text
- Target variable: Recommended IND
- Class 0: Not Recommended
- Class 1: Recommended

Dataset source:

https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TF-IDF
- GitHub

## Project Methodology

1. Dataset loading and inspection
2. Data cleaning and text preprocessing
3. Exploratory data analysis
4. Stratified 80/20 train-test split
5. TF-IDF feature extraction
6. Machine learning model training
7. Hyperparameter tuning using cross-validation
8. Model evaluation and comparison
9. Keyword analysis
10. Misclassification analysis
11. Sample customer review predictions

## Model Performance

| Model | Accuracy | Precision (Class 0) | Recall (Class 0) | F1-score (Class 0) |
|---|---:|---:|---:|---:|
| Majority Baseline | 81.89% | 0.00% | 0.00% | 0.00% |
| Naive Bayes | 89.22% | 75.30% | 60.24% | 66.94% |
| Logistic Regression | 89.13% | 66.47% | 80.73% | 72.91% |

Logistic Regression was selected as the preferred model because it achieved the highest recall and F1-score for the non-recommendation class.

## Key Findings

- Both machine learning models outperformed the majority-class baseline.
- Logistic Regression identified approximately 81% of non-recommending customers.
- Positive recommendation keywords included love, perfect, comfortable and fits.
- Non-recommendation keywords included disappointed, cheap, returning and returned.
- The Trend department had the lowest recommendation rate.
- Mixed customer sentiments presented challenges for text classification.

## Business Recommendations

- Identify potentially dissatisfied customers automatically.
- Investigate product quality and sizing complaints.
- Prioritize departments with lower recommendation rates.
- Monitor customer feedback to improve products.
- Support customer service teams through automated review classification.

## Project Visualizations

### Model Performance Comparison

![Model Performance](model_comparison.png)

### Recommendation Rate by Department

![Department Recommendation](department_recommendation.png)

### Logistic Regression Confusion Matrix

![Confusion Matrix](confusion_matrix_logistic_regression.png)

### Recommendation Keywords

![Positive Keywords](positive_keywords.png)

### Non-Recommendation Keywords

![Negative Keywords](negative_keywords.png)

## How to Run the Project

1. Download BAN200_Final_Project.ipynb from this repository.
2. Open the notebook in Google Colab.
3. Download the dataset from the Kaggle source.
4. Upload the dataset to Google Colab.
5. Run the notebook cells sequentially.

## Limitations

- Imbalanced target classes.
- Limited understanding of sarcasm and complex language.
- Data from a single anonymized retailer.
- Potential misclassification of mixed-sentiment reviews.

## Future Improvements

- Explore transformer-based models such as BERT.
- Investigate additional class-balancing techniques.
- Optimize classification thresholds.
- Evaluate additional retail datasets.
- Develop a customer feedback monitoring dashboard.

## Conclusion

This project demonstrates how NLP and machine learning can transform unstructured customer reviews into actionable business insights. Logistic Regression provides a useful approach for identifying potentially dissatisfied customers and supporting retail decision-making.
