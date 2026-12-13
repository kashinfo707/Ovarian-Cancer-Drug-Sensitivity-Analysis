# Ovarian Cancer Drug Sensitivity Analysis

## Overview

This project focuses on studying drug sensitivity in ovarian cancer cell lines using pharmacogenomic and gene-expression data. The analysis uses data from the Genomics of Drug Sensitivity in Cancer (GDSC2) database and RNA-sequencing data from Cell Model Passports.

The main focus is to explore differences in Docetaxel response across ovarian cancer cell lines and investigate whether gene-expression patterns are associated with these differences.

## Objectives

- Explore drug-response patterns in ovarian cancer cell lines.
- Study differences in Docetaxel sensitivity using LN_IC50 and AUC values.
- Process and analyze gene-expression data.
- Explore the relationship between gene expression and drug response.
- Apply machine-learning models to the expression data.
- Identify genes selected by Lasso regression.

## Dataset

**Source:** Genomics of Drug Sensitivity in Cancer (GDSC2)

Original dataset:
- 41,957 records
- 19 variables

Ovarian cancer subset:
- 1,461 drug-response records
- 34 unique cell lines
- 34 unique drugs

For this project, Docetaxel was selected for further analysis.

Gene-expression data was collected from Cell Model Passports for the same 34 cell lines.

## Analysis

The work carried out so far includes:

- Filtering ovarian cancer cell lines from the GDSC2 dataset.
- Extracting Docetaxel response data.
- Downloading and processing RNA-sequencing data.
- Converting expression values using log2(TPM + 1).
- Selecting variable genes for further analysis.
- Building Ridge, Elastic Net and Lasso regression models.
- Evaluating the models using nested Leave-One-Out Cross-Validation.
- Comparing model performance with a baseline.
- Identifying and annotating genes selected by Lasso regression.

## Preliminary Results

Three approaches were compared:

| Model | RMSE | MAE |
|---|---:|---:|
| Baseline | 1.4801 | 1.2441 |
| 33,229 genes | 1.6344 | 1.3803 |
| 500 genes | 1.5490 | 1.3099 |

The baseline performed better than both machine-learning models. This suggests that the current dataset and approach are not sufficient for reliable prediction of Docetaxel response.

Lasso regression selected 24 genes in the inspected cross-validation fold. The top 10 were annotated using Ensembl BioMart.

## Model Performance Plots

### All 33,229 Genes

![Actual vs Predicted - All Genes](results/figures/results/figures/actual_vs_predicted_all_genes.png)

### Top 500 Genes

![Actual vs Predicted - Top 500 Genes](results/figures/results/figures/actual_vs_predicted_500_genes.png)

### Exploratory Gene Expression Analysis

![FBN2 and CFI Expression Comparison](results/figures/results/figures/FBN2_CFI_group_comparison.png)

### Interpretation

FBN2 showed higher mean expression in the sensitive group (2.16) than in the less-sensitive group (0.99), whereas CFI showed higher mean expression in the less-sensitive group (2.21) than in the sensitive group (1.04).

The Spearman correlation with LN_IC50 was negative for FBN2 and positive for CFI. Both correlations remained significant after BH adjustment among the 10 genes tested. However, these findings are exploratory and are based on only 34 cell lines; therefore, they should not be considered validated biomarkers.

## Tools & Technologies

- R and RStudio
- dplyr
- glmnet
- biomaRt
- GDSC2
- Cell Model Passports
- Ensembl BioMart
- Data analysis and visualization

## Limitations

The analysis currently includes only 34 ovarian cancer cell lines, which limits the amount of data available for machine learning. The selected genes are preliminary findings and need further investigation.

## Future Work

- Study the biological functions of the selected genes.
- Check whether the same genes are selected across different cross-validation folds.
- Explore other feature-selection methods.
- Investigate whether additional datasets can improve the analysis.
