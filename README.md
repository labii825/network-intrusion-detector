# Network Intrusion Detector

A machine learning project that classifies network connections as **normal** or **attack** using the NSL-KDD dataset.

## Overview

Network intrusion detection is a core part of cybersecurity. This project trains and compares three classifiers on labelled network traffic records and evaluates how well each one detects attacks on an unseen test set.

## Dataset

- **NSL-KDD** (improved version of KDD Cup 99, with duplicate records removed)
- Source: Kaggle (NSL-KDD by M Hassan Zaib)
- Files used: `KDDTrain+.txt` (training) and `KDDTest+.txt` (testing)
- 41 features per record (protocol type, service, flag, bytes transferred, error rates, etc.)
- Labels were converted to binary: `normal` = 0, any attack type = 1
- The dataset files are not included in this repository because of their size. Download them from Kaggle and place them in a `data/` folder.

## Approach

1. Load the training and test files and assign column names
2. Convert labels to binary (normal / attack)
3. One-hot encode the categorical features: `protocol_type`, `service`, `flag`
4. Train three models: Random Forest, Decision Tree, Logistic Regression
5. Evaluate on the test set using accuracy, precision, recall and F1-score
6. Plot the model comparison, confusion matrix and feature importance

## Results

Evaluated on `KDDTest+` (22,544 records):

| Model | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| Random Forest | 0.778 | 0.969 | 0.631 | 0.764 |
| Decision Tree | 0.815 | 0.960 | 0.705 | 0.813 |
| Logistic Regression | 0.753 | 0.917 | 0.623 | 0.742 |

The Decision Tree gave the best overall accuracy and F1-score. All three models have high precision (above 0.91), so almost every alert they raise is a real attack, but recall is lower (0.62 to 0.71), so some attacks are missed.

### Graphs

![Model comparison](model_comparison.png)
![Confusion matrix](confusion_matrix.png)
![Feature importance](feature_importance.png)

## Observations

- The test set contains attack types that do not appear in the training set, which explains why recall on attacks is lower than precision.
- Precision is high across all models, meaning few false alarms.
- The feature importance plot shows which traffic features contribute most to detecting attacks.

## How to Run

1. Clone the repository
2. Download `KDDTrain+.txt` and `KDDTest+.txt` from Kaggle and put them in a `data/` folder
3. Install the dependencies:

```
pip install -r requirements.txt
```

4. Run the notebook or script:

```
python train.py
```

## Tech Stack

Python, pandas, scikit-learn, matplotlib

## Future Work

- Multi-class classification (Normal, DoS, Probe, R2L, U2R)
- Try XGBoost and hyperparameter tuning
- Train on a larger dataset such as CICIDS2017
- Build a simple Streamlit app for live predictions

## Author

Laiba Javed
Software Engineering, National University of Modern Languages (NUML), Islamabad
Email: laibajaved031835@gmail.com
