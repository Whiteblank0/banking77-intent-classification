# BANKING77 Intent Classification

## Overview

An attention-based BiLSTM model for classifying customer support inquiries into 77 banking intent categories. This project was completed as part of EE P 596 at the University of Washington.

## My Contributions

This repository contains the experimental notebook that I developed for our collaborative course project, covering:

- Data preprocessing and tokenization
- Pretrained GloVe embeddings
- Attention-based BiLSTM architecture
- Model training and hyperparameter optimization with Optuna
- Ablation studies, model evaluation, and error analysis

## Results

| Model | Test Accuracy | Macro-F1 |
|---|---:|---:|
| TF-IDF + Logistic Regression | 89.35% | 89.39% |
| Attention BiLSTM | 91.40% | 91.42% |

Results are based on 3,080 held-out test samples from my experimental notebook.

## Code Sample

See [banking77_experiments.ipynb](banking77_experiments.ipynb) for the implementation and experimental results.

## Team Project

This project was developed collaboratively by Bolun Li, Chengrui Zhang, and Yaoxi Li.

The [final team repository](https://github.com/AllenLeaaaa/banking77-intent-classification) contains the packaged implementation and additional experiments.