# OmicsQC

**A reproducible Python workflow for gene-expression matrix quality control, sample-level diagnostics, correlation analysis, and PCA visualisation.**

[![Open in Colab](https://img.shields.io/badge/Open%20in-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/AdhishMazumder/OmicsQC/blob/main/notebooks/OmicsQC_Colab.ipynb)
[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Analysis](https://img.shields.io/badge/Analysis-Omics%20QC-168B83)](#features)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Notebook validation](https://github.com/AdhishMazumder/OmicsQC/actions/workflows/notebook-check.yml/badge.svg)](https://github.com/AdhishMazumder/OmicsQC/actions/workflows/notebook-check.yml)

## Overview

OmicsQC is a notebook-based exploratory quality-control workflow for bulk gene-expression matrices. It provides structured input validation, missingness summaries, sample-level descriptive metrics, expression distribution plots, sample correlation analysis, principal component analysis (PCA), and heuristic flags for manual sample review.

The notebook accepts a feature-by-sample CSV matrix and optional sample metadata. It is designed to support transparent initial data inspection before assay-specific downstream analysis.

> **Scope:** OmicsQC does not perform differential expression analysis, batch correction, or assay-specific normalisation. It does not determine whether samples should be excluded. Results require interpretation in the context of the assay and preprocessing pipeline.

## Features

- Expression matrix and metadata loading.
- Identifier, numeric-value, and matrix-dimension checks.
- Duplicate feature identifier and negative-value warnings.
- Sample- and feature-level missingness summaries.
- Sample-level matrix sum/library-size proxy and detected-feature metrics.
- Expression distribution boxplots and density plots.
- Sample-to-sample Pearson correlation heatmap.
- PCA with optional group annotations.
- PCA variance-explained plot.
- Heuristic outlier review flags based on correlation and PCA scores.
- Optional within-group versus between-group correlation summary.
- CSV export of QC tables, PCA coordinates, correlations, flags, and analysis parameters.
- Synthetic demonstration data for testing the workflow.

## Workflow

```mermaid
flowchart TD
    A[Expression matrix and metadata] --> B[Input validation]
    B --> C[Missingness assessment]
    B --> D[Sample-level metrics]
    C --> E[Distribution diagnostics]
    D --> E
    E --> F[Sample correlation]
    F --> G[PCA]
    G --> H[Heuristic review flags]
    H --> I[Export QC results]
```

## Repository structure

```text
OmicsQC/
├── .github/
│   └── workflows/
│       └── notebook-check.yml
├── examples/
│   ├── example_expression_matrix.csv
│   └── example_sample_metadata.csv
├── notebooks/
│   └── OmicsQC_Colab.ipynb
├── CITATION.cff
├── LICENSE
├── README.md
└── requirements.txt
```

## Getting started

### Google Colab

Open the notebook using the **Open in Colab** badge. Run the cells sequentially. The first installation cell installs the dependencies.

### Local installation

```bash
git clone https://github.com/AdhishMazumder/OmicsQC.git
cd OmicsQC
python -m pip install -r requirements.txt
jupyter lab
```

Open `notebooks/OmicsQC_Colab.ipynb`.

## Input format

The expression matrix should contain feature identifiers in the first column and samples in the remaining columns.

Example:

| Gene | Sample_01 | Sample_02 | Sample_03 |
|---|---:|---:|---:|
| Gene_A | 120 | 135 | 98 |
| Gene_B | 0 | 12 | 8 |
| Gene_C | 45 | 39 | 51 |

An optional metadata CSV should contain a `Sample` column matching the expression matrix column names. Additional columns can describe groups, batches, or other sample attributes.

The notebook includes synthetic example data. To analyse your own files, set `USE_DEMO_DATA = False` and update `EXPRESSION_FILE` and `METADATA_FILE`.

## Data mode and transformations

Set `DATA_MODE` to one of:

- `raw_counts`: the notebook uses `log2(count + 1)` for exploratory distribution, correlation, and PCA visualisations. The raw column sum is reported as a library-size proxy.
- `transformed`: the supplied values are used as provided. Column sums are not interpreted as sequencing depth.

The notebook does not perform count normalisation. Median imputation is used only to enable exploratory multivariate visualisation after features with substantial missingness are filtered. These choices should not be mistaken for a formal assay-specific preprocessing pipeline.

## Visual analytics

| Plot or summary | Purpose |
|---|---|
| Missingness plots | Identify samples or features with missing values |
| Sample metrics | Compare matrix totals, detected features, medians, and missingness |
| Boxplots and density curves | Inspect sample expression distributions |
| Correlation heatmap | Explore sample-level profile similarity |
| PCA scatter plot | Visualise major sources of variation |
| PCA scree plot | Summarise variance captured by principal components |
| Outlier review table | Flag samples for manual investigation |

## Output files

The notebook writes to `omicsqc_results/`:

- `omicsqc_sample_metrics.csv`
- `omicsqc_sample_missingness.csv`
- `omicsqc_feature_missingness.csv`
- `omicsqc_sample_correlations.csv`
- `omicsqc_pca_coordinates.csv`
- `omicsqc_outlier_review_flags.csv`
- `omicsqc_analysis_parameters.csv`

## Scientific interpretation and limitations

1. QC flags are prompts for review, not automatic exclusion criteria.
2. PCA separation does not establish a treatment effect or biological mechanism.
3. Correlation depends on the input scale, transformation, feature filtering, and sample composition.
4. The simple `log2(count + 1)` transformation is for exploratory visualisation and is not a replacement for established RNA-seq workflows.
5. The notebook does not perform DESeq2/edgeR normalisation, limma-voom, batch correction, differential expression, or pathway analysis.
6. It is intended for bulk expression matrices and is not a single-cell QC pipeline.
7. Demonstration data are synthetic and must not be used for scientific conclusions.

For RNA-seq differential expression, use established count-based methods such as DESeq2 or edgeR, with appropriate experimental design and normalisation. For microarray, proteomics, metabolomics, and other assays, select preprocessing methods suited to the measurement technology and missingness structure.

## Requirements

- Python 3.9+
- NumPy
- pandas
- Matplotlib
- Seaborn
- SciPy
- scikit-learn
- Jupyter

See [`requirements.txt`](requirements.txt).

## Citation

If you use or adapt this workflow, cite the repository version used in your analysis. For a persistent DOI, create a versioned release and archive it with Zenodo.

```bibtex
@software{mazumder_omicsqc,
  author = {Mazumder, Adhish},
  title = {OmicsQC: Expression Matrix Quality Control and Exploratory Analysis},
  year = {2026},
  version = {0.1.0},
  url = {https://github.com/AdhishMazumder/OmicsQC}
}
```

## Author

**Adhish Mazumder**

- GitHub: [AdhishMazumder](https://github.com/AdhishMazumder)
- Google Scholar: [Profile](https://scholar.google.com/citations?user=gkdwT58AAAAJ&hl=en)
- ResearchGate: [Profile](https://www.researchgate.net/profile/Adhish-Mazumder-2)
