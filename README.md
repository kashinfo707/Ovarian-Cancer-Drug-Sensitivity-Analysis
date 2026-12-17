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
- Identify and investigate genes selected by Lasso regression.

## Dataset

**Source:** Genomics of Drug Sensitivity in Cancer (GDSC2)

**Original dataset:**
- 41,957 records
- 19 variables

**Ovarian cancer subset:**
- 1,461 drug-response records
- 34 unique cell lines
- 34 unique drugs

Docetaxel was selected for further analysis because it had available response records for the ovarian cancer cell lines.

Gene-expression data was collected from Cell Model Passports for the same 34 cell lines.

## Analysis Workflow

The analysis includes:

1. Filtering ovarian cancer cell lines from the GDSC2 dataset.
2. Extracting Docetaxel response data.
3. Downloading and processing RNA-sequencing data.
4. Converting expression values using log2(TPM + 1).
5. Selecting variable genes for further analysis.
6. Building Ridge, Elastic Net and Lasso regression models.
7. Evaluating models using nested Leave-One-Out Cross-Validation.
8. Comparing model performance with a baseline.
9. Identifying and annotating genes selected by Lasso regression.
10. Performing gene-expression correlation analysis.
11. Investigating the consistency of selected gene associations using leave-one-out sensitivity analysis.

## Results

### 1. Model Performance Comparison

Three approaches were evaluated using RMSE and MAE.

| Model | RMSE | MAE |
|---|---:|

- Investigate the biological functions of the selected genes.
- Check gene-selection consistency across different cross-validation folds.
- Explore additional feature-selection methods.
- Investigate independent datasets for validation.
- Explore whether additional samples and molecular features improve model performance.
- Organize the analysis into reproducible R scripts.
