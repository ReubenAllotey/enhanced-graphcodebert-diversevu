# Explainable Cross-Project Vulnerability Detection Using an Enhanced GraphCodeBERT Framework

This repository contains the code, experiment configs, and reproducibility artifacts for my research on explainable, cross-project software vulnerability detection. The work fine-tunes an enhanced variant of GraphCodeBERT on the DiverseVul dataset, with the explicit goals of (1) producing SHAP-based explanations for individual vulnerability predictions and (2) maintaining detection performance when evaluated on entirely unseen software projects.

## Research Question

Can an enhanced GraphCodeBERT-based model provide faithful, human-interpretable SHAP explanations for vulnerability predictions while generalizing to software projects not seen during training?

## Dataset

- **Primary dataset:** [DiverseVul](https://arxiv.org/abs/2304.00409) (Chen et al., 2023) — 18,945 vulnerable functions across 150 CWEs and 330,492 non-vulnerable functions, extracted from 7,514 security-fixing commits across 797 open-source C/C++ projects.
- **Tier:** Public dataset only (per project rubric, this caps the dataset-quality score at 6/10). No synthetic or field-collected data is used.
- **Splitting strategy:** Project-disjoint train/validation/test split (70/15/15) to support a genuine cross-project generalization evaluation. No function-level random splitting is used, to avoid project-style leakage.

## Model

Base model: `microsoft/graphcodebert-base` (12 layers, 12 attention heads, hidden size 768, ~125M parameters).

This project extends the base model with an interpretability-oriented architectural addition (see `/model` for the exact implementation and `docs/architecture.md` for the design rationale). The enhancement is designed so that SHAP can be computed over a compact, named feature/concept space rather than raw embedding dimensions, improving explanation faithfulness without sacrificing detection performance.

## Repository Structure

```
.
├── data/                # Data loading, preprocessing, AST/DFG extraction scripts
├── model/               # Enhanced GraphCodeBERT architecture definitions
├── training/            # Training loop, hyperparameter configs, checkpointing
├── evaluation/          # Evaluation protocol, baseline comparisons, statistical tests
├── explainability/      # SHAP pipeline and explanation generation/visualization
├── notebooks/           # Exploratory analysis and result notebooks
├── docs/                # Methodology notes, architecture rationale
├── requirements.txt     # Pinned dependency versions
└── README.md
```

## Reproducibility

- **Random seed:** Fixed at `SEED = 42` for primary runs; results additionally reported as mean ± std across 5 seeds (`42, 123, 2024, 7, 99`).
- **Environment:** Python 3.10, PyTorch 2.1.0, Transformers 4.44.0 (see `requirements.txt` for the full pinned list).
- **Compute:** Kaggle Notebooks (free tier, 30 GPU-hrs/week) as primary; Google Colab Pro (A100) as fallback for larger runs.
- **Checkpointing:** Model checkpoints saved every epoch to persistent storage (Kaggle output dataset / Google Drive), including optimizer state and training step, to allow resuming after session interruption.

Full methodology, including preprocessing, class imbalance handling, hyperparameters, baselines, and statistical testing, is documented in `docs/methodology.md` and in the corresponding paper's Methodology section.

## Baselines

1. Standard (unmodified) GraphCodeBERT-base — scientific control
2. CodeBERT (no graph input)
3. GNN-based baseline (Devign-style)
4. XGBoost on hand-engineered code metrics

## Status

🚧 Work in progress. This repository is being actively developed as part of an ongoing research project. Code, configs, and results will be added incrementally as experiments are completed.

## Citation

If you use this code, please cite the accompanying paper (citation to be added upon publication).

## License

[Choose and add a license, e.g., MIT — to be finalized]

## Contact

[Your name / institutional email]
