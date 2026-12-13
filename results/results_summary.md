# Results summary

All results below are transcribed from the final submitted notebook. See the notebook for protocols, tables, assumptions, and caveats.

## hHEP (GSE81252), edge-held-out five-fold CV

- AUROC: 0.9004 ± 0.0067
- AUPRC: 0.9062 ± 0.0064
- Negative sampling: 1:1 negative-to-positive ratio

## Evaluation regime comparison

| Regime | AUROC mean ± SD | AUPRC mean ± SD |
|---|---:|---:|
| Edge-held-out | 0.9004 ± 0.0067 | 0.9062 ± 0.0064 |
| Target-held-out | 0.8380 ± 0.0064 | 0.8222 ± 0.0064 |
| TF-held-out | 0.6182 ± 0.1044 | 0.6000 ± 0.1597 |

## Three-seed replication

| Dataset | AUROC mean ± SD across seed-level means | AUPRC mean ± SD across seed-level means |
|---|---:|---:|
| hHEP | 0.8987 ± 0.0015 | 0.9047 ± 0.0013 |
| mHSC-L | 0.8522 ± 0.0062 | 0.8667 ± 0.0047 |

## Notes

- These are ranking metrics on sampled candidate pairs, not biological interaction discovery rates.
- Reference-network non-edges may include true but unobserved regulatory interactions.
- The hHEP expression matrix is paired with a HepG2 ChIP-seq reference network.
- Standard edge-held-out evaluation has a training/test graph asymmetry: training-positive pairs are message-passing edges, while held-out positives are not.
- TF-held-out performance is substantially lower and more variable, indicating limited generalization to unseen transcription factors.
