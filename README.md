# Machine Learning-Based Intrusion Detection System

## 📋 Overview
An intelligent network intrusion detection system that uses Random Forest machine learning to automatically detect cyber attacks in network traffic with 98.5% attack detection rate.

## 🎯 Project Objective
Develop a supervised machine learning classifier capable of distinguishing between normal network traffic and malicious activity using the UNSW-NB15 benchmark dataset.

## 📊 Dataset
- **Source:** UNSW-NB15 (University of New South Wales Cyber Security Research)
- **Training samples:** 175,341 network flow records
- **Testing samples:** 82,332 network flow records
- **Features:** 42 attributes including duration, protocol, byte counts, packet counts, connection states
- **Attack types:** DoS, Exploits, Backdoors, Reconnaissance, Fuzzers, Generic, Analysis, Shellcode, Worms

## 🛠️ Technologies Used
- **Language:** Python 3.14.2
- **Libraries:** 
  - pandas (data manipulation)
  - scikit-learn (machine learning)
  - matplotlib & seaborn (visualization)
  - pickle (model persistence)

## 🏗️ Project Structure
```
IDS_Project/
├── data/
│   ├── UNSW_NB15_training-set.csv
│   └── UNSW_NB15_testing-set.csv
├── Notebooks/
│   └── exploration.ipynb
├── models/
│   └── ids_random_forest.pkl
├── results/
│   └── confusion_matrix.png
│   └── performance_metrics.txt
├── README.md
├── Technical_Report.md
├── PROJECT_SUMMARY.md
├── HOW_TO_RUN.md
└── requirements.txt
```

## 🚀 Quick Start

### Prerequisites
```bash
python -m venv venv
venv\Scripts\activate  # On Windows
pip install -r requirements.txt
```

### Run the Project
Open and run `Notebooks/exploration.ipynb` in Jupyter or VS Code.

See `HOW_TO_RUN.md` for detailed instructions.

## 📈 Results

### Performance Metrics
- **Overall Accuracy:** 87.27%
- **Attack Detection Rate (Recall):** 98.5%
- **False Positive Rate:** 26.5%

### Key Findings
- The model successfully catches 98.5% of network attacks
- High recall demonstrates strong threat detection capability
- The 26.5% false positive rate reflects training data imbalance (68% attacks vs 32% normal traffic)
- In cybersecurity applications, this trade-off is acceptable as missing attacks is more costly than false alarms

### Confusion Matrix
![Confusion Matrix](results/confusion_matrix.png)

## 🧠 Methodology

1. **Data Preprocessing**
   - Label encoding for categorical features (protocol, service, state)
   - Feature selection (removed non-predictive columns)
   - Train-test split maintained from original dataset

2. **Model Selection**
   - Algorithm: Random Forest Classifier
   - Ensemble of 100 decision trees
   - Chosen for handling high-dimensional data and implicit feature importance

3. **Training**
   - Trained on 175,341 labeled samples
   - Features: 42 network flow attributes
   - Binary classification: Normal (0) vs Attack (1)

4. **Evaluation**
   - Tested on 82,332 unseen samples
   - Metrics: Accuracy, Precision, Recall, F1-Score, Confusion Matrix

## 💡 Key Insights

- **Class Imbalance:** Training data contained 68% attacks vs 32% normal traffic, causing the model to be biased toward security (high recall, higher false positives)
- **Security Trade-off:** In IDS applications, false positives are preferable to missed attacks (false negatives)
- **Real-world Applicability:** 98.5% attack detection rate demonstrates strong potential for production deployment with threshold tuning

## 🔮 Future Improvements

- Address class imbalance using SMOTE or class weighting
- Hyperparameter tuning for optimal precision-recall balance
- Multi-class classification for specific attack type detection
- Feature importance analysis for interpretability
- Real-time traffic analysis integration

## 📚 References

- UNSW-NB15 Dataset: https://research.unsw.edu.au/projects/unsw-nb15-dataset
- Moustafa, N., & Slay, J. (2015). UNSW-NB15: a comprehensive data set for network intrusion detection systems

## 👤 Author

**Aaditya**  
Computer Science Student  
Project developed for Technical University of Munich (TUM) application

## 📄 Documentation

- **Full Technical Report:** `Technical_Report.md`
- **Quick Summary:** `PROJECT_SUMMARY.md`
- **Setup Guide:** `HOW_TO_RUN.md`
- **Detailed Metrics:** `results/performance_metrics.txt`

---

**Note:** This project demonstrates practical machine learning application in cybersecurity and serves as a portfolio piece for graduate school applications and technical interviews.