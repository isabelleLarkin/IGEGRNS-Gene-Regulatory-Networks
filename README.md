# IGEGRNS: Gene Regulatory Network Inference with Graph Embeddings

A step-by-step reimplementation and extension of **IGEGRNS**, a graph-embedding framework for inferring directed gene regulatory interactions from single-cell RNA-sequencing (scRNA-seq) data.

This project was completed as a course milestone at the New Jersey Institute of Technology (NJIT). The notebook documents the implementation, experiments, results, assumptions, and limitations.

## Research foundation and attribution

This work is based on:

Gan, Y., Yu, J., Xu, G., Yan, C., & Zou, G. (2024). *Inferring gene regulatory networks from single-cell transcriptomics based on graph embedding.* **Bioinformatics, 40**(5), btae291. https://doi.org/10.1093/bioinformatics/btae291

Original implementation: https://github.com/DHUDBlab/IGEGRNS

This repository is an educational reimplementation and extension, not the original IGEGRNS project. Please consult the paper and original repository for the authors' method and implementation. The final submission is the primary portfolio artifact. The original assignment-stage notebook is retained separately as a development/reference record; it is not the main showcase. The notebooks identify implementation choices, assumptions, and deviations.

## Project overview

The task is framed as **directed link prediction**: given a transcription factor (TF) and a candidate target gene, predict whether the TF regulates that target.

The implemented pipeline includes:

1. Load and preprocess gene-expression data and a reference regulatory network.
2. Construct candidate TF-to-target pairs and positive/negative labels.
3. Build fold-specific message-passing graphs using training-positive edges.
4. Generate gene embeddings with a GraphSAGE encoder using mean aggregation.
5. Apply learnable Top-k pooling to provide global graph context.
6. Construct edge representations from TF, target, and pooled embeddings.
7. Classify candidate interactions with a three-stage 1D CNN edge decoder.
8. Evaluate with stratified five-fold cross-validation, AUROC, and AUPRC.
9. Compare with structural/expression baselines and conduct additional evaluation experiments.
10. Export ranked candidate regulatory interactions.

## Model architecture

- **Node features:** each gene's expression profile across cells.
- **Graph encoder:** GraphSAGE with mean aggregation.
- **Global context:** learnable Top-k pooling (`k=1` in the main configuration).
- **Edge decoder:** three 1D convolutional feature-extraction stages followed by a fully connected binary classifier.
- **Training objective:** binary cross-entropy with logits, applied to raw logits.
- **Evaluation:** five-fold stratified cross-validation.

The notebook contains implementation details, equations, configuration, comparisons to the reference code, and validation checks.

## Data used

The primary analysis uses:

- Human hepatocyte scRNA-seq expression data, GSE81252 (hHEP).
- HepG2 ChIP-seq reference regulatory network.
- Processed expression matrix described in the notebook as 1,032 genes × 465 cells.
- 11,064 directed reference interactions retained after matching genes, involving 34 TFs and 908 targets.

An independent replication experiment uses the BEELINE `mHSC-L` example dataset.

**Important:** the hHEP expression data and HepG2 reference network are distinct sources. The notebook describes the pairing and its limitations. Do not interpret this benchmark as a fully matched, experimentally validated hHEP regulatory network.

## Selected results

### Primary hHEP evaluation

Five-fold stratified edge-held-out cross-validation, with a 1:1 sampled negative-to-positive ratio:

| Metric | Mean | Standard deviation |
|---|---:|---:|
| AUROC | 0.9004 | 0.0067 |
| AUPRC | 0.9062 | 0.0064 |

### Additional evaluation regimes

| Evaluation regime | AUROC (mean ± SD) | AUPRC (mean ± SD) |
|---|---:|---:|
| Edge-held-out | 0.9004 ± 0.0067 | 0.9062 ± 0.0064 |
| Target-held-out (unseen targets) | 0.8380 ± 0.0064 | 0.8222 ± 0.0064 |
| TF-held-out (unseen TFs) | 0.6182 ± 0.1044 | 0.6000 ± 0.1597 |

### Multi-seed replication

Across three seeds and five folds:

| Dataset | AUROC (mean ± SD across seed-level means) | AUPRC (mean ± SD across seed-level means) |
|---|---:|---:|
| hHEP (GSE81252) | 0.8987 ± 0.0015 | 0.9047 ± 0.0013 |
| mHSC-L | 0.8522 ± 0.0062 | 0.8667 ± 0.0047 |

The notebook also includes baseline comparisons, ablations/sensitivity experiments, permutation controls, and inferred-network case studies. See the notebook for full experimental details and tables.

## Interpretation and limitations

These metrics describe performance on the notebook's sampled candidate-pair evaluation setup; they are **not** the percentage of all biological interactions correctly discovered.

- Negative examples are pairs absent from the reference network, not necessarily experimentally confirmed non-regulatory pairs. Incomplete reference networks can therefore create false negatives.
- The standard edge-held-out protocol places training-positive edges in the message-passing graph. Held-out positive edges are excluded from that graph; this train/test asymmetry is discussed in the notebook.
- Performance is weaker when generalizing to unseen TFs than in the standard edge-held-out setting.
- The hHEP expression matrix is paired with a HepG2 reference network, so biological context mismatch is a limitation.
- Predicted edges do not establish causality, and this model does not predict activation versus repression.
- Results depend on dataset construction, negative sampling, folds, random seed, and implementation choices.
- The CNN assumes local structure across learned embedding coordinates; the notebook discusses this modeling assumption and alternatives.

## Repository contents

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── IGEGRNS_reimplementation.ipynb
│   └── original_assignment_reference.ipynb
├── figures/
├── results/
│   └── results_summary.md
└── references/
    └── original_paper.md
```

## Setup

Python 3.10+ is recommended. Install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate        # macOS/Linux
# .venv\Scripts\activate         # Windows

python -m pip install --upgrade pip
pip install -r requirements.txt
```

For PyTorch installation options compatible with your operating system and hardware, consult https://pytorch.org/get-started/locally/. Then install PyTorch Geometric as documented at https://pytorch-geometric.readthedocs.io/.

## Running the notebook

Open `notebooks/IGEGRNS_reimplementation.ipynb` in Jupyter or Google Colab and run the cells in order.

The notebook includes Google Drive mounting and data-path configuration for the original working environment. Update those paths for your own environment. The underlying datasets are not included in this repository; follow the data sources and instructions documented in the notebook and original research resources.

Some experiments are computationally expensive and may require a GPU or reduced settings. Check the configuration and optional experiment flags before running all cells.

## Reproducibility

The notebook sets random seeds and reports fold-level variation. It also includes multi-seed experiments. Exact numerical reproduction can vary with package versions, hardware, data versions, and random-number implementations.

## Author

Isabelle Larkin  
New Jersey Institute of Technology  
