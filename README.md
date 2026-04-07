# NeuroTab: Neurological Tabular Network for Headache Disorder Classification

---

## Overview
Headache disorders, including migraines, affect a significant portion of the global population and often remain underdiagnosed. This repository introduces **NeuroTab**, a modified TabNet architecture designed for accurate classification of migraine and primary headache subtypes using tabular clinical datasets. 

NeuroTab incorporates a dimension-adaptive Feature Transformer and Sparsemax-based feature selection, augmented data handling, and explainable AI techniques to provide reliable and interpretable predictions.

---

## Research Objectives

| Objective ID | Description |
|--------------|------------|
| O1 | Automated classification of migraine and primary headaches |
| O2 | Reduce irrelevant features and improve model interpretability |
| O3 | Handle limited dataset availability through hybrid augmentation |
| O4 | Validate generalizability across internal and external datasets |

---

## Datasets

| Dataset | Description | Notes |
|--------|------------|------|
| Migraine Dataset | Clinical features for migraine patients | Augmented by 5–6× using hybrid techniques |
| Primary Headache Dataset | Features of primary headache patients | Augmented by 5–6× using hybrid techniques |
| External Datasets | Domain-related and unrelated tabular datasets | Used for generalizability validation |

---

## Data Processing Techniques

| Technique | Purpose |
|----------|--------|
| Preprocessing | Cleaning, normalization, and missing value handling |
| Feature Selection | Sparsemax-based selection reducing irrelevant features (30–51%) |
| Data Augmentation | Hybrid techniques to expand dataset by 5–6× |
| Data Splitting | Training, validation, and test partitions |

---

## Model Architecture Comparison

| Category | Model | Description |
|----------|------|------------|
| DL | TabNet | Baseline tabular deep learning model |
| Modified DL | NeuroTab | Dimension-adaptive TabNet with Feature Transformer and Sparsemax |
| ML | Traditional Classifiers | Baseline comparison models |
| Ensemble | Ensemble Models | Aggregated predictions for robustness |

---

## Methodology Pipeline

| Step | Process | Description |
|------|--------|------------|
| 1 | Data Acquisition | Migraine and primary headache datasets |
| 2 | Preprocessing | Cleaning and normalization |
| 3 | Feature Selection | Sparsemax-based selection to remove irrelevant features |
| 4 | Data Augmentation | Hybrid methods to expand dataset |
| 5 | Model Training | NeuroTab, baseline DL, ML, and ensemble models |
| 6 | Hyperparameter Tuning | Optimization of model parameters |
| 7 | Validation | K-fold and stratified K-fold cross-validation |
| 8 | Explainability | SHAP, LIME, Integrated Gradients analysis |
| 9 | Deployment | Web-based clinical support system prototype |

---

## Evaluation Metrics

| Metric | Purpose |
|--------|--------|
| Accuracy | Overall classification correctness |
| F1 Score | Balance of precision and recall |
| ROC Curve | Performance across thresholds |
| Confusion Matrix | True vs predicted class distribution |
| Computational Efficiency | Model performance speed analysis |

---

## Validation Techniques

| Technique | Description |
|----------|------------|
| K-Fold Cross-Validation | Multi-fold evaluation for robustness |
| Stratified K-Fold | Maintains class distribution in folds |
| Hyperparameter Tuning | Optimization for best performance |
| External Validation | Testing on domain-related/unrelated datasets for generalization |

---

## Results

| Model | Dataset | Accuracy | F1 Score |
|-------|--------|---------|----------|
| NeuroTab | Migraine | 98.09% | >98% |
| NeuroTab | Primary Headache | 99.31% | >98% |
| NeuroTab | External Datasets | >91% | >91% |

---

## Model Performance Summary

| Aspect | Observation |
|--------|------------|
| Best Model | NeuroTab (Modified TabNet) |
| Performance | High accuracy across datasets |
| Generalization | Validated on internal and external datasets |
| Stability | Consistent with cross-validation and augmented datasets |

---

## Explainability Analysis

| Method | Purpose |
|--------|--------|
| SHAP | Identify key features influencing predictions |
| LIME | Local interpretability of individual predictions |
| Integrated Gradients | Understand feature contributions across the network |

---

## Key Contributions

- NeuroTab: Dimension-adaptive TabNet with Sparsemax feature selection  
- Hybrid data augmentation expanding dataset by 5–6×  
- High-accuracy classification of migraine and primary headaches  
- Explainable AI techniques (SHAP, LIME, Integrated Gradients) for interpretability  
- External validation and web-based clinical support system prototype  

---

## Project Structure

| Directory/File | Description |
|---------------|------------|
| data/ | Original and augmented tabular datasets |
| preprocessing/ | Cleaning, normalization, and feature selection scripts |
| models/ | NeuroTab and baseline model definitions |
| experiments/ | Training and evaluation scripts |
| results/ | Metrics, visualizations, and analysis |
| explainability/ | SHAP, LIME, Integrated Gradients scripts |
| web_app/ | Prototype clinical support system |
| README.md | Project documentation |

---

## Ethical Considerations

| Concern | Description |
|--------|------------|
| Data Privacy | Sensitive patient clinical data confidentiality |
| Bias | Model performance may vary across populations |
| Clinical Use | Intended for research, not as a replacement for medical diagnosis |

---

## Disclaimer
This project is intended strictly for research and academic purposes. It is not a substitute for professional medical advice, diagnosis, or treatment.

---

## Keywords

| Domain | Terms |
|-------|------|
| Application | Headache Disorder Classification, Migraine Detection, Primary Headache |
| Techniques | Deep Learning, Tabular Networks, Hybrid Models |
| Methods | Feature Selection (Sparsemax), Data Augmentation, Ensemble Learning |
| Explainability | SHAP, LIME, Integrated Gradients |
