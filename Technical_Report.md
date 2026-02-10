# Machine Learning-Based Network Intrusion Detection System

**Author:** Aaditya  
**Project Type:** Independent Research Project  
**Date:** February 2026  
**Target Application:** Technical University of Munich (TUM)

---

## Abstract

This project presents a machine learning-based intrusion detection system (IDS) capable of automatically classifying network traffic as normal or malicious. Using the UNSW-NB15 benchmark dataset containing 257,673 network flow records, a Random Forest classifier was trained to detect nine different attack types. The system achieved 87.27% overall accuracy with 98.5% recall on attack detection, demonstrating strong capability for real-world threat identification. While the model produces a 26.5% false positive rate due to class imbalance in training data, this trade-off is acceptable in cybersecurity applications where missing attacks carries higher cost than false alarms.

---

## 1. Introduction

### 1.1 Background

Network security has become increasingly critical as cyber attacks grow in sophistication and frequency. Traditional intrusion detection systems rely on signature-based methods that match network traffic against known attack patterns. However, these rule-based approaches cannot detect zero-day attacks and require constant manual updates.

Machine learning offers a promising alternative by learning attack patterns from data rather than relying on manually crafted rules.

### 1.2 Problem Statement

The objective of this project is to develop and evaluate a supervised machine learning classifier capable of distinguishing between normal network traffic and various types of cyber attacks.

### 1.3 Significance

This project addresses a practical cybersecurity challenge while demonstrating understanding of:
- Supervised machine learning methodologies
- Data preprocessing and feature engineering
- Model selection and evaluation
- Trade-offs between precision and recall in security applications

---

## 2. Dataset

### 2.1 UNSW-NB15 Dataset

**Source:** University of New South Wales Cyber Security Research Centre  
**Total Records:** 257,673 network flow records  
**Training Set:** 175,341 records (68% attacks, 32% normal)  
**Testing Set:** 82,332 records (55% attacks, 45% normal)  
**Features:** 42 attributes  
**Classes:** Binary (0 = Normal, 1 = Attack)

**Feature Categories:**
- Flow-based: Duration, protocol, service, connection state
- Packet-based: Source/destination bytes, packet counts
- Content-based: TCP flags, window sizes, TTL values

**Attack Types:** DoS, Exploits, Backdoors, Reconnaissance, Fuzzers, Generic, Analysis, Shellcode, Worms

---

## 3. Methodology

### 3.1 Data Preprocessing

**Feature Selection:**
- Removed non-predictive features: `id`
- Retained 42 network-relevant features

**Categorical Encoding:**
- `proto`: Network protocol → Integer encoding
- `service`: Application service → Integer encoding  
- `state`: Connection state → Integer encoding

Used scikit-learn's LabelEncoder for consistency.

### 3.2 Model Selection: Random Forest

**Algorithm:** Random Forest Classifier  

**Rationale:**
1. Ensemble learning: Combines 100 decision trees
2. Handles high-dimensional data well
3. No feature scaling required
4. Robust to overfitting

**Hyperparameters:**
- n_estimators: 100
- random_state: 42
- n_jobs: -1

### 3.3 Training Process

**Input:** 175,341 × 42 feature matrix  
**Process:** Each of 100 trees trains on random bootstrap sample  
**Training time:** ~30-60 seconds  

**Voting:** Each tree votes (Normal or Attack), majority wins

### 3.4 Evaluation Metrics

- **Accuracy:** Overall correct classification rate
- **Recall:** Proportion of actual attacks correctly identified
- **Precision:** Proportion of predicted attacks that are genuine
- **False Positive Rate:** Proportion of normal traffic misclassified
- **Confusion Matrix:** Visual representation

---

## 4. Results

### 4.1 Overall Performance

**Test Set Composition:**
- Total samples: 82,332
- Actual attacks: 45,332 (55%)
- Actual normal: 37,000 (45%)

**Performance Metrics:**
- **Overall Accuracy:** 87.27%
- **Attack Recall:** 98.54%
- **Normal Recall:** 73.45%
- **False Positive Rate:** 26.55%

### 4.2 Confusion Matrix