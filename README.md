# Legal Judgment Prediction

A comprehensive Legal NLP project for predicting appeal outcomes using Machine Learning, Deep Learning, Rhetorical Role Modeling, and Semantic Structure Discovery.

## Overview

This repository explores multiple approaches for predicting whether a legal appeal will be **Accepted** or **Rejected** from judicial documents.

The project includes:

- Machine Learning Baselines
- Role-Weighted InLegalBERT
- Entity-Aware BiLSTM
- Ensemble Learning
- Monte Carlo Dropout
- Semantic Structure Discovery
- Discourse Trajectory Modeling
- Structural Heatmap Learning

---

## Prediction Task

**Binary Classification**

| Label | Meaning |
|--------|----------|
| 0 | Appeal Rejected / Dismissed |
| 1 | Appeal Accepted / Allowed |

---

## Repository Structure

```text
Legal-Judgment-Prediction/

├── README.md
│
├── Baseline-Machine-Learning-Model/
│
├── Deep-Learning-Models-Temporal-Split/
│
├── Deep-Learning-Models-Chronological-Split/
│
└── Semantic-Study/
```

---

## Repository Contents

| Folder | Description |
|----------|----------|
| Baseline-Machine-Learning-Model | Traditional ML baselines using TF-IDF features |
| Deep-Learning-Models-Temporal-Split | Deep learning experiments using a temporal train-validation-test split |
| Deep-Learning-Models-Chronological-Split | Deep learning experiments using a chronological split to evaluate temporal generalization |
| Semantic-Study | Semantic structure discovery, discourse trajectory modeling, and structural heatmap experiments |

---

## Dataset Description

The experiments are performed on the ILDC-CJPE legal judgment dataset.

The dataset consists of Indian court judgments and is used for appeal outcome prediction.

---

## Temporal Split Dataset

Standard train-validation-test split.

| Split | Documents |
|---------|---------|
| Training | 7288 |
| Validation | 911 |
| Testing | 911 |

Dataset files:

```text
Dataset/
├── train_clean_baseline1.xlsx
├── val_clean_baseline1.xlsx
└── test_clean_baseline1.xlsx
```

---

## Chronological Split Dataset

The chronological split evaluates temporal generalization.

Training and testing are performed on different time periods.

| Period | Usage |
|----------|----------|
| 1947–1979 | Training |
| 1980–1981 | Gap Period |
| 1982–1986 | Validation |
| 1987–1988 | Gap Period |
| 1989–2019 | Testing |

Document Counts:

| Split | Documents |
|---------|---------|
| Training | 6111 |
| Validation | 1012 |
| Testing | 1071 |

---

## Models

### Baseline Machine Learning Models

Implemented Models:

- Logistic Regression
- Support Vector Machine (SVM)

Features Used:

- TF-IDF Vectorization
- Text-Based Features

These models serve as baseline benchmarks for comparison against deep learning approaches.

---

### Deep Learning Models

The proposed legal judgment prediction framework combines:

- Role-Weighted InLegalBERT
- Entity-Aware BiLSTM
- Ensemble Learning
- Monte Carlo Dropout

The framework is evaluated on both Temporal and Chronological dataset splits.

---

### Temporal Split Models

Folder:

```text
Deep-Learning-Models-Temporal-Split/
```

Implemented Models:

- Role-Weighted InLegalBERT
- Entity-Aware BiLSTM
- Stacking Ensemble

Contents:

```text
Dataset/
Results/
deep-learning-models-updated.ipynb
```

---

### Chronological Split Models

Folder:

```text
Deep-Learning-Models-Chronological-Split/
```

Implemented Models:

- Role-Weighted InLegalBERT
- Entity-Aware BiLSTM
- Stacking Ensemble

Contents:

```text
Dataset/
Results/
deep-learning-models-updated-chronological.ipynb
```

---

## Results

Results are available inside:

```text
Deep-Learning-Models-Temporal-Split/Results/

Deep-Learning-Models-Chronological-Split/Results/
```

These folders contain:

- BERT Predictions
- BiLSTM Predictions
- Ensemble Predictions
- Prediction Probabilities
- Evaluation Outputs

---

## Semantic Study

The Semantic Study explores whether automatically discovered semantic structure can improve legal appeal outcome prediction.

Unlike rhetorical-role based approaches that depend on manually annotated discourse labels, these experiments attempt to discover hidden discourse structure directly from semantic representations.

---

### Study 1: Latent Discourse Trajectory Modeling

Notebook:

```text
Semantic-Study/notebookf623a9781f.ipynb
```

Key Components:

- Sentence-BERT Embeddings
- MiniBatch K-Means Clustering
- Latent Discourse States
- Discourse Trajectory Generation
- Transition Matrix Construction
- BiGRU
- Attention Pooling

Objective:

To discover latent discourse progression patterns and evaluate their usefulness for appeal outcome prediction.

---

### Study 2: Structural Heatmap Modeling

Notebook:

```text
Semantic-Study/ildc-spectogram.ipynb
```

Key Components:

- Structural Heatmaps
- Positional Encoding
- Multi-Head Attention
- BiLSTM
- CNN-Based Structural Encoder
- Semantic-Structural Fusion

Objective:

To investigate whether structural document representations improve appeal outcome prediction.

---

## Pretrained Models

Due to GitHub file size limitations, pretrained model checkpoints are hosted externally.

### Download Models

Google Drive Folder:

https://drive.google.com/drive/folders/1gC65X4Q8iXjt1NPLvalLp86B_yHkMPNb?usp=drive_link

Contents:

- Deep Learning Models (Temporal Split)
- Deep Learning Models (Chronological Split)
- Trained Rhetorical Role Model

The Google Drive folder contains all pretrained model checkpoints, embeddings, and auxiliary files required to reproduce the experiments.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/<your-username>/Legal-Judgment-Prediction.git

cd Legal-Judgment-Prediction
```

Install required packages:

```bash
pip install -r requirements.txt
```

---

## Research Contributions

This repository investigates multiple approaches for legal appeal outcome prediction:

- Traditional Machine Learning Baselines
- Legal-Domain Transformer Models
- Entity-Aware Sequential Modeling
- Rhetorical Role-Aware Learning
- Ensemble Learning
- Monte Carlo Dropout Uncertainty Estimation
- Semantic Structure Discovery
- Discourse Trajectory Modeling
- Structural Heatmap Learning

---

## Future Work

Potential future directions include:

- Long-Context Legal Transformers
- Explainable AI for Legal Judgment Prediction
- Graph-Based Legal Reasoning
- Retrieval-Augmented Legal Systems
- Advanced Discourse Modeling Techniques

---

## Contributors

Contributor information will be added after repository publication.

---

## License

This repository is intended for academic and research purposes.

Please ensure compliance with the licensing terms of any datasets, pretrained models, or external resources used in the experiments.