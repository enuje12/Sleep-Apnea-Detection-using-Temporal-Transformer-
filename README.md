# Sleep Apnea Detection using Temporal Transformer

## Overview
This project implements a deep learning pipeline for sleep apnea detection using ECG signals from the PhysioNet Apnea-ECG dataset.

The model uses HRV feature engineering combined with a Temporal Transformer to capture sequential patterns in heart rate dynamics.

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
