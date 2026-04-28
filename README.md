# Sleep Apnea Detection using Temporal Transformer

## Overview

This project implements a sleep apnea detection system using ECG signals from the PhysioNet Apnea-ECG dataset. The pipeline extracts 9 heart rate variability HRV features from RR intervals on a per minute basis and constructs temporal sequences using a 10 minute sliding window.

A Temporal Transformer model is used to capture sequential patterns in these HRV features for apnea classification. The system includes feature engineering, sequence modeling, class imbalance handling, and threshold based evaluation to optimize detection performance.

## Key Features
- HRV feature extraction (time, frequency, entropy)
- Sequence modeling with Temporal Transformer
- Class imbalance handling
- Early stopping and gradient clipping
- Threshold tuning for sensitivity optimization

## Tech Stack
- Python
- PyTorch
- NeuroKit2
- Scikit-learn

## Results
- ROC-AUC: ~0.96
- Accuracy: ~0.90
- Sensitivity: ~0.87

## How to Run

### 1. Clone the repository
```bash
git clone https://github.com/your-username/sleep-apnea-transformer.git
cd sleep-apnea-transformer
```
### 2. Install dependencies
```bash
pip install -r requirements (1).txt
```
### 3. Download dataset

- Download the PhysioNet Apnea-ECG dataset and place it inside a directory.
- Update the dataset path in the code if needed.

### 4. Run training
```bash
python sleep_apnea_model.py
```
