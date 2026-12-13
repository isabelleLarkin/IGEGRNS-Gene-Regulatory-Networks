# IGEGRNS: Gene Regulatory Network Inference Using Graph Neural Networks

An independent reimplementation and experimental extension of **IGEGRNS**, a graph-embedding framework for inferring gene regulatory networks (GRNs) from single-cell RNA sequencing (scRNA-seq) data.

This project explores how graph neural networks and deep learning can identify potential transcription factor–target gene relationships from gene expression profiles.

## Project Overview

Gene regulatory networks describe how transcription factors (TFs) regulate the expression of other genes. Inferring these relationships from single-cell RNA sequencing data can help researchers investigate gene regulation and cellular behavior.

This project reframes gene regulatory network inference as a **supervised link prediction problem**. Given gene expression profiles and a reference network, the model learns representations of genes and predicts potential directed regulatory interactions.

The implementation follows the methodology presented in Gan et al. (2024), with additional experiments examining model performance, generalization, and baseline comparisons.

## Technical Approach

The model consists of three primary components:

1. **GraphSAGE Encoder**
   - Learns gene representations using expression profiles and graph structure.
   - Uses a mean aggregation function to incorporate information from neighboring genes.
   - Generates low-dimensional gene embeddings.

2. **Learnable Top-k Pooling**
   - Selects influential information from the learned gene representations.
   - Uses a learnable pooling strategy with k = 1 to incorporate global graph context.

3. **CNN-Based Edge Decoder**
   - Uses a three-stage one-dimensional convolutional neural network.
   - Processes gene-pair embeddings to predict whether a directed regulatory interaction exists.
   - Uses a fully connected classifier to generate interaction scores.

### Model Workflow

Expression Data + Reference Regulatory Network  
→ Gene Feature Preparation  
→ GraphSAGE Embeddings  
→ Learnable Top-k Pooling  
→ CNN-Based Edge Prediction  
→ Ranked Gene Regulatory Network

## Dataset

The primary experiment uses:

- **Expression data:** Human hepatocyte (hHEP) single-cell RNA sequencing data, GSE81252.
- **Reference network:** HepG2 ChIP-seq transcription factor–target interactions.
- **Input representation:** Gene expression profiles across individual cells.
- **Prediction task:** Directed transcription factor–target gene interaction prediction.

The hHEP expression matrix used in the experiment contains 1,032 genes across 465 cells. The paired reference network contains 11,064 directed interactions, involving 34 transcription factors and 908 target genes.

**Important dataset consideration:** The hHEP expression data and HepG2 ChIP-seq reference network represent different biological contexts. This mismatch is an important limitation when interpreting the evaluation results.

## Experimental Methodology

The implementation includes:

- Expression data preprocessing and gene selection.
- Construction of candidate directed TF–target pairs.
- Positive and negative edge generation.
- Fold-specific graph construction using training-positive edges.
- Five-fold stratified cross-validation.
- Binary cross-entropy with logits for model training.
- AUROC and AUPRC for evaluation.
- Additional target-held-out and TF-held-out evaluation.
- Comparisons against simple structural and expression-based baselines.
- Ranked regulatory interaction prediction.

The project also examines multiple evaluation settings to distinguish performance on unseen edges from generalization to previously unseen transcription factors or target genes.

## Results

### Five-Fold Cross-Validation

Primary hHEP edge-held-out evaluation, using balanced negative sampling:

| Metric | Mean | Standard Deviation |
|---|---:|---:|
| AUROC | 0.9004 | 0.0067 |
| AUPRC | 0.9062 | 0.0064 |

### Generalization Experiments

| Evaluation Setting | AUROC | AUPRC |
|---|---:|---:|
| Edge-held-out | 0.9004 | 0.9062 |
| Target-held-out | 0.8380 | 0.8222 |
| TF-held-out | 0.6182 | 0.6000 |

The results demonstrate stronger performance when predicting held-out edges than when generalizing to entirely unseen transcription factors.

### Multi-Seed Evaluation

Aggregate results across three random seeds:

| Dataset | AUROC | AUPRC |
|---|---:|---:|
| hHEP | 0.898
