# Bank Soundness Model (BSM)

A simple Python-based **Bank Soundness Model (BSM)** demonstrating how banking indicators can be combined into an overall soundness score using the **RGEC framework: Risk Profile, Good Corporate Governance, Earnings, and Capital**.

## 🚀 Run in Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/priandoyo/bsm/blob/main/bsm.ipynb)

## Overview

The notebook uses illustrative data for 10 banks (Bank A to Bank J), evaluating six banking indicators across four RGEC dimensions.

| Dimension | Indicators | Weight |
|---|---|---:|
| **R — Risk Profile** | NPL, LDR | 30% |
| **G — Good Corporate Governance** | GCG Score | 20% |
| **E — Earnings** | ROA, NIM | 25% |
| **C — Capital** | CAR | 25% |
| **Total** | | **100%** |

## Methodology

The model follows five steps:

1. Prepare sample banking data.
2. Convert financial indicators into scores ranging from 1 (poor) to 5 (excellent).
3. Calculate the average score for each RGEC dimension.
4. Calculate a weighted final soundness score.
5. Classify each bank into a soundness category.

### Scoring formula

```text
Final Score =
  (Risk Score     × 30%) +
  (GCG Score      × 20%) +
  (Earnings Score × 25%) +
  (Capital Score  × 25%)
```

### Soundness classification

| Final Score | Classification |
|---:|---|
| 4.00–5.00 | Strong |
| 3.00–3.99 | Fair |
| Below 3.00 | Weak |

## Visualisation

The notebook generates two visualisations.

### 1. Bank Soundness Comparison

Compares the final soundness scores of the ten sample banks, including Strong, Fair, and Weak classifications.

![Bank Soundness Model](bsm.png)

### 2. Indicator Score Heatmap

Provides a comparative view of the six indicator scores for each bank, helping users identify relative strengths and weaknesses.

## Technology Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab / Jupyter Notebook

## Repository Structure

```text
bsm/
├── bsm.ipynb
├── bsm.png
└── README.md
```

## Purpose and Limitations

This project is an educational and analytical demonstration of how banking indicators can be scored, weighted, and visualised using Python.

The dataset, scoring thresholds, and weights are illustrative assumptions. They do not represent official OJK or Bank Indonesia assessment criteria, nor should the resulting classifications be interpreted as formal regulatory bank ratings.

A real-world implementation would require validated banking data, regulatory alignment, documented scoring methodologies, and expert review.

## Author

**Anjar Priandoyo**

- [GitHub Repository](https://github.com/priandoyo/bsm)
- [Open in Google Colab](https://colab.research.google.com/github/priandoyo/bsm/blob/main/bsm.ipynb)
