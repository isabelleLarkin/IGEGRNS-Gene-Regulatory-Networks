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

IGEGRNS performance varies depending on the type of unseen regulatory interaction being predicted. Performance is strongest under edge-held-out evaluation and decreases when generalizing to unseen transcription factors.

![IGEGRNS generalization performance](figures/generalization_comparison.png)


### Multi-Seed Evaluation

Aggregate results across three random seeds:

| Dataset | AUROC | AUPRC |
|---|---:|---:|
| hHEP | 0.8987 ± 0.0015 | 0.9047 ± 0.0013 |
| mHSC-L | 0.8522 ± 0.0062 | 0.8667 ± 0.0047 |

### Baseline Comparisons

The model was also evaluated against simpler prediction approaches:

| Baseline | AUROC | AUPRC |
|---|---:|---:|
| TF out-degree | 0.8479 | 0.8267 |
| Target in-degree | 0.6551 | 0.6118 |
| Absolute Pearson correlation | 0.5096 | 0.4988 |

These comparisons provide context for evaluating whether the learned model offers value beyond simpler network-structure and expression-based approaches.

The following figure compares IGEGRNS against three baseline methods using AUROC and AUPRC.

![IGEGRNS baseline performance comparison](figures/baseline_comparison.png)

## Key Findings

- The model achieved an AUROC of approximately 0.90 in the primary edge-held-out evaluation.
- The learned model outperformed the included simple baselines on the reported hHEP evaluation.
- Target-held-out performance remained stronger than TF-held-out performance.
- Generalization to unseen transcription factors remains a significant challenge.
- Evaluation methodology and reference-network quality substantially influence how model performance should be interpreted.

## Limitations and Considerations

Several limitations are important when interpreting these results:

- **Incomplete reference networks:** Unobserved TF–target pairs are treated as negatives, although some may represent real but undocumented regulatory interactions.
- **Biological context mismatch:** The hHEP expression dataset is paired with a HepG2 ChIP-seq reference network.
- **Generalization:** Performance decreases substantially when evaluating previously unseen transcription factors.
- **Message-passing asymmetry:** Training-positive edges are included in the message-passing graph, whereas held-out positive edges are excluded.
- **Prediction interpretation:** Model scores indicate predicted interaction strength, not calibrated probabilities or causal relationships.
- **Regulatory direction:** The model predicts potential interaction existence, not whether a transcription factor activates or represses its target.
- **Reproducibility:** This is an independent educational reimplementation, not an exact reproduction of every experimental detail or numerical result in the original paper.

## Repository Structure

```text
IGEGRNS-Gene-Regulatory-Networks/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   ├── IGEGRNS_reimplementation.ipynb
│   └── original_assignment_reference.ipynb
│
├── figures/
│   ├── baseline_comparison.png
│   ├── generalization_comparison.png
│
├── results/
│   └── results_summary.md
│
└── references/
    └── original_paper.md
```

The primary notebook contains the independent implementation, experiments, analysis, and documented deviations. The original assignment notebook is retained separately as a development reference.

## Technologies

- Python
- PyTorch
- PyTorch Geometric
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- NetworkX
- Jupyter Notebook
- Graph Neural Networks
- Deep Learning
- Machine Learning
- Computational Biology
- Single-Cell RNA Sequencing

## Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/isabelleLarkin/IGEGRNS-Gene-Regulatory-Networks.git
cd IGEGRNS-Gene-Regulatory-Networks
```

### 2. Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

PyTorch and PyTorch Geometric installation may require environment-specific instructions. Refer to their official installation guides:

- [PyTorch](https://pytorch.org/get-started/locally/)
- [PyTorch Geometric](https://pytorch-geometric.readthedocs.io/en/latest/install/installation.html)

### 4. Run the notebook

Open the primary notebook:

`notebooks/IGEGRNS_reimplementation.ipynb`

Run the notebook cells in order.

**Data note:** The datasets are not included in this repository. Update the notebook's data paths and configuration to point to your own local copies of the required expression and reference-network files before running the experiments.

## References and Acknowledgments

Gan, Y., Yu, J., Xu, G., Yan, C., & Zou, G. (2024). Inferring gene regulatory networks from single-cell transcriptomics based on graph embedding. *Bioinformatics, 40*(5), btae291.

https://doi.org/10.1093/bioinformatics/btae291

Original research implementation:

https://github.com/DHUDBlab/IGEGRNS

This repository is an independent reimplementation and experimental extension for educational and research purposes. Credit for the original IGEGRNS methodology belongs to the paper's authors and original repository.

