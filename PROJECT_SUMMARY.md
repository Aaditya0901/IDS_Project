# Machine Learning-Based Intrusion Detection System
## One-Page Project Summary

---

###  Project Overview

**Type:** Independent Research Project  
**Domain:** Cybersecurity & Machine Learning  
**Duration:** February 2026  
**Status:** Complete  

An automated network intrusion detection system that uses Random Forest machine learning to classify network traffic as normal or malicious with 98.5% attack detection rate.

---

###  Key Results

| Metric | Value |
|--------|-------|
| Overall Accuracy | 87.27% |
| Attack Detection Rate (Recall) | 98.5% |
| Attacks Correctly Identified | 44,673 / 45,332 |
| Missed Attacks | 659 (1.5%) |
| False Positive Rate | 26.5% |
| Training Samples | 175,341 |
| Test Samples | 82,332 |
| Features Used | 42 |

---

###  Technical Stack

**Language:** Python 3.14.2

**Core Libraries:**
- scikit-learn (Machine Learning)
- pandas (Data Processing)
- numpy (Numerical Computing)
- matplotlib & seaborn (Visualization)

**Algorithm:** Random Forest Classifier (100 estimators)

**Dataset:** UNSW-NB15 Benchmark Dataset

---

###  Methodology
```
Data Loading → Preprocessing → Model Training → Evaluation → Deployment
     ↓              ↓                ↓              ↓            ↓
UNSW-NB15     Label Encode    Random Forest    Confusion    Save Model
175K samples  Categorical     100 trees        Matrix       (.pkl)
              Features        ~45 seconds      Metrics
```

---

###  What Makes This Strong

 **Real-world dataset**: UNSW-NB15 is a recognized benchmark  
 **High attack detection**: 98.5% recall on threats  
 **Practical trade-offs**: Optimized for security context  
 **Reproducible**: Complete documentation and saved model  
 **Interpretable**: Understand why predictions are made  

---

###  Key Learning Outcomes

1. **Class Imbalance Handling**: Training data had 68% attacks vs 32% normal
2. **Precision-Recall Tradeoffs**: In security, missing attacks > false alarms
3. **Ensemble Methods**: Random Forest combines 100 trees for robustness
4. **Feature Engineering**: Converting categorical to numerical data
5. **Model Evaluation**: Accuracy isn't everything in security ML

---

###  Attack Types Detected

- DoS (Denial of Service)
- Exploits
- Backdoors
- Reconnaissance
- Fuzzers
- Generic Attacks
- Analysis
- Shellcode
- Worms

---

###  Project Structure
```
IDS_Project/
├── data/              # UNSW-NB15 dataset
├── notebooks/         # Jupyter analysis
├── models/            # Trained Random Forest
├── results/           # Confusion matrix, metrics
├── Technical_Report.md
├── README.md
└── requirements.txt
```

---

###  Why This Matters

**Problem:** Traditional IDS rely on fixed rules that can't adapt to new threats

**Solution:** ML learns attack patterns from data, detecting both known and unknown attacks

**Impact:** Automated threat detection at scale with minimal human intervention

---

###  Future Enhancements

- Multi-class classification (identify specific attack types)
- Address class imbalance with SMOTE
- Real-time traffic processing
- Hyperparameter optimization
- Feature importance analysis
- Deploy as REST API

---

###  References

- **Dataset:** UNSW-NB15 (Moustafa & Slay, 2015)
- **Source:** https://research.unsw.edu.au/projects/unsw-nb15-dataset

---

###  Author

**Aaditya**  
Computer Science Student  
Project for TUM Application & Portfolio

---

**Quick Links:**
- Full Technical Report: `Technical_Report.md`
- Code: `notebooks/exploration.ipynb`
- Trained Model: `models/ids_random_forest.pkl`
- Results: `results/confusion_matrix.png`
