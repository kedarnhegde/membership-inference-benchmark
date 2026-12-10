# Beyond Accuracy: Membership Inference Benchmark

A comparative empirical evaluation of membership inference attacks under computational constraints.

Developed as an individual final research project for CY 632 at San Diego State University.

## Overview

This project investigates the effectiveness and computational efficiency of membership inference attacks under varying reference-model budgets, model architectures, datasets, and training conditions.

## Methods

- LOSS (baseline)
- Difficulty Calibration
- Offline LiRA
- Offline RMIA

## Experimental Setup

| Parameter | Configuration |
|---|---|
| Datasets | Fashion-MNIST, CIFAR-10 |
| Architectures | MLP, CNN |
| Training epochs | 10, 50 |
| Reference-model budgets | 1, 2, 4, 8 |
| Random seeds | 42, 123, 2026 |
| Experimental conditions | 4 |
| Target models | 12 |
| Reference models | 96 |
| Total trained models | 108 |
| Attack evaluations | 144 |
| Hardware | NVIDIA A100 MIG (9.5 GB VRAM) |

## Key Findings

- Difficulty Calibration achieved the highest mean ROC-AUC in shorter-training conditions, while RMIA led in extended-training conditions.
- RMIA achieved a 24.1x higher true positive rate than LOSS at 1% FPR on the CIFAR-10 CNN trained for 50 epochs.
- In the same condition, RMIA with one reference model achieved a higher ROC-AUC than LiRA with eight reference models.
- Increased generalization gaps were associated with greater membership leakage.

## Repository Structure

    membership-inference-benchmark/
    ├── experiment.ipynb
    ├── requirements.txt
    ├── README.md
    ├── figures/
    └── results/

## Installation

Python 3.13 was used for the original experiments.

Clone the repository:

    git clone https://github.com/kedarnhegde/membership-inference-benchmark.git
    cd membership-inference-benchmark

Install dependencies:

    pip install -r requirements.txt

For the original CUDA 12.8 environment:

    pip install torch==2.11.0 torchvision==0.26.0 --index-url https://download.pytorch.org/whl/cu128

## Reproducing the Experiments

1. Open experiment.ipynb in Jupyter Notebook, JupyterLab, or JupyterHub.
2. Install the required dependencies.
3. Execute the notebook sequentially from the beginning.
4. Datasets are downloaded automatically.
5. Model checkpoints and experimental results are saved locally.
6. Existing compatible checkpoints and cached results are reused.

GPU acceleration is recommended for full model training.

The saved results and figures are included for inspection without retraining the models. Model checkpoints and raw datasets are excluded from version control due to their size.

## Evaluation Metrics

- ROC-AUC
- Average Precision
- TPR at 0.1%, 1%, and 5% FPR
- TPR at zero FPR
- Generalization gap
- Reference-model training time
- Attack scoring time

## Limitations

The evaluation uses controlled offline, single-query variants of the published methods rather than exact reproductions of their complete experimental settings.

The study is limited to two datasets, lightweight neural networks, three random seeds, and fixed RMIA hyperparameters. LiRA is evaluated with at least two reference models due to the selected variance estimator.

## References

1. Carlini et al. [Membership Inference Attacks From First Principles](https://ieeexplore.ieee.org/document/9833649/). IEEE Symposium on Security and Privacy, 2022.
2. Watson et al. [On the Importance of Difficulty Calibration in Membership Inference Attacks](https://openreview.net/forum?id=3eIrli0TwQ). ICLR, 2022.
3. Zarifzadeh et al. [Low-Cost High-Power Membership Inference Attacks](https://proceedings.mlr.press/v235/zarifzadeh24a.html). ICML, 2024.

## Acknowledgments

Experiments were conducted using SDSU JupyterHub.
ChatGPT was used as a supplementary research and technical assistance tool.

## Author

Kedar Hegde

San Diego State University

CY 632 - Fall 2026

[GitHub](https://github.com/kedarnhegde)

