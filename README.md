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
pip install -r requirements (1).txt
python sleep_apnea_model.py
