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
|---|---:|---:|
| Baseline | 1.4801 | 1.2441 |
| All 33,229 genes | 1.6344 | 1.3803 |
| Top 500 genes | 1.5490 | 1.3099 |

The baseline model performed better than both machine-learning approaches. Although feature selection improved performance compared with the all-gene model, neither model outperformed the baseline.

These results indicate that the current dataset and modelling approach were insufficient for reliable prediction of Docetaxel response.

### 2. Model Evaluation

Residual analysis was performed to examine the differences between actual and predicted LN_IC50 values.

The models showed considerable prediction errors, with predictions tending to cluster around the mean response rather than capturing the full variation between cell lines.

This suggests that the models had limited ability to distinguish between cell lines with different levels of Docetaxel sensitivity.

### 3. Lasso Feature Selection

Lasso regression selected 24 non-zero genes in the inspected cross-validation fold. The top 10 genes were identified based on the absolute values of their coefficients and annotated using Ensembl BioMart.

Some of the selected genes included:

- CHI3L1
- SNORA50C
- LINC00958
- CFI
- LYPD1
- FBN2
- QPCT
- INA
- LINC02432
- MT2P1

These genes were selected from an individual cross-validation fold and should be considered exploratory candidates rather than consistently selected biomarkers.

### 4. Gene Expression and Docetaxel Response

Spearman correlation analysis was performed between the expression of the 10 selected genes and LN_IC50 values.

Two genes showed significant associations after Benjamini-Hochberg (BH) adjustment:

| Gene | Spearman correlation (ρ) | Adjusted p-value | Association |
|---|---:|---:|---|
| FBN2 | -0.513 | 0.0193 | Negative |
| CFI | +0.478 | 0.0210 | Positive |

FBN2 showed a negative association with LN_IC50, whereas CFI showed a positive association.

### 5. Leave-One-Out Sensitivity Analysis

A sensitivity analysis was performed by recalculating the Spearman correlations after excluding one cell line at a time.

| Gene | Minimum correlation | Maximum correlation |
|---|---:|---:|
| FBN2 | -0.572 | -0.467 |
| CFI | +0.456 | +0.598 |

Both genes retained the same direction of association across all leave-one-out analyses.

This suggests that the observed correlations were not driven entirely by any single cell line.

### 6. Sensitive vs Less-Sensitive Cell Lines

The 10 most-sensitive and 10 least-sensitive cell lines were compared based on their mean gene-expression values.

| Gene | Sensitive group mean | Less-sensitive group mean |
|---|---:|---:|
| FBN2 | 2.156 | 0.991 |
| CFI | 1.043 | 2.214 |

FBN2 showed higher mean expression in the sensitive group, whereas CFI showed higher mean expression in the less-sensitive group.

These group-level differences were consistent with the direction of the Spearman correlations.

## Result Tables

The following CSV files contain the numerical results generated during the analysis:

- [Model performance comparison](results/tables/model_comparison.csv)
- [Nested LOOCV predictions – all genes](results/tables/nested_loocv_predictions.csv)
- [Nested LOOCV predictions – top 500 genes](results/tables/nested_loocv_predictions_500_genes.csv)
- [Top 10 annotated Lasso-selected genes](results/tables/top10_lasso_annotated_genes.csv)
- [Gene-expression correlation results](results/tables/gene_response_correlations.csv)
- [Leave-one-out sensitivity analysis](results/tables/gene_sensitivity_analysis.csv)
- [Sensitive vs less-sensitive gene-expression comparison](results/tables/sensitive_vs_resistant_gene_expression.csv)
- [Lasso-selected genes from the inspected fold](results/tables/lasso_selected_genes_last_fold.csv)

## Model Performance Plots

### All 33,229 Genes

Actual vs Predicted – All Genes

![Actual vs Predicted – All Genes](results/figures/results/figures/actual_vs_predicted_all_genes.png)

### Top 500 Genes

Actual vs Predicted – Top 500 Genes

![Actual vs Predicted – Top 500 Genes](results/figures/results/figures/actual_vs_predicted_500_genes.png)

## Exploratory Gene Expression Analysis

### FBN2 and CFI Expression Comparison

![FBN2 and CFI Expression Comparison](results/figures/results/figures/FBN2_CFI_group_comparison.png)

### FBN2 Expression vs Docetaxel Response

![FBN2 Expression vs Docetaxel](results/figures/results/figures/FBN2_expression_vs_docetaxel.png)

### CFI Expression vs Docetaxel Response

![CFI Expression vs Docetaxel](results/figures/results/figures/CFI_expression_vs_docetaxel.png)

## Interpretation

The analysis explored whether gene-expression patterns could help explain differences in Docetaxel response among ovarian cancer cell lines.

### Model Performance

Neither the all-gene model nor the top-500-gene model outperformed the baseline model. This indicates that the gene-expression features and modelling approach used in this study did not provide reliable predictive improvement.

The predictions also showed a tendency to cluster around the mean LN_IC50 value, suggesting that the models had difficulty capturing the variation in drug response between individual cell lines.

### Gene Expression Associations

Two genes, FBN2 and CFI, showed significant associations with Docetaxel response after Benjamini-Hochberg adjustment among the ten selected genes.

- **FBN2:** Higher expression was associated with lower LN_IC50 values. Since lower LN_IC50 indicates greater drug sensitivity, this suggests that cell lines with higher FBN2 expression tended to be more sensitive to Docetaxel.
- **CFI:** Higher expression was associated with higher LN_IC50 values, suggesting a tendency towards lower Docetaxel sensitivity.

These patterns were also observed in the comparison between the ten most-sensitive and ten least-sensitive cell lines. FBN2 showed higher mean expression in the sensitive group, whereas CFI showed higher mean expression in the less-sensitive group.

### Reliability and Biological Significance

Both genes retained the same direction of correlation during leave-one-out sensitivity analysis, indicating that their observed associations were not entirely dependent on a single cell line.

However, these findings should be interpreted cautiously. The analysis involved only 34 ovarian cancer cell lines, and the genes were selected and investigated using the same dataset. This introduces the possibility of selection bias.

The observed associations do not establish whether either gene has a direct role in Docetaxel response. Further investigation of their biological functions and validation using independent datasets would be necessary.

Overall, FBN2 and CFI represent exploratory candidates for further investigation, rather than validated biomarkers or established predictors of Docetaxel sensitivity.

## Repository Structure

```text
Ovarian-Cancer-Drug-Sensitivity-Analysis/
│
├── README.md
│
└── results/
    │
    ├── figures/
    │   └── results/
    │       └── figures/
    │           ├── actual_vs_predicted_all_genes.png
    │           ├── actual_vs_predicted_500_genes.png
    │           ├── FBN2_expression_vs_docetaxel.png
    │           ├── CFI_expression_vs_docetaxel.png
    │           └── FBN2_CFI_group_comparison.png
    │
    └── tables/
        ├── gene_response_correlations.csv
        ├── gene_sensitivity_analysis.csv
        ├── lasso_selected_genes_last_fold.csv
        ├── model_comparison.csv
        ├── nested_loocv_predictions.csv
        ├── nested_loocv_predictions_500_genes.csv
        ├── sensitive_vs_resistant_gene_expression.csv
        └── top10_lasso_annotated_genes.csv
```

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

- The analysis includes only 34 ovarian cancer cell lines, limiting the available sample size for machine learning.
- Neither machine-learning model outperformed the baseline.
- Lasso-selected genes were examined from an individual cross-validation fold and may not be consistently selected across folds.
- Gene-expression associations were investigated using the same small dataset used for feature selection, so selection bias is possible.
- The observed correlations do not establish causal relationships or confirm drug-response biomarkers.

## Future Work

- Investigate the biological functions of the selected genes.
- Check gene-selection consistency across different cross-validation folds.
- Explore additional feature-selection methods.
- Investigate independent datasets for validation.
- Explore whether additional samples and molecular features improve model performance.
- Organize the analysis into reproducible R scripts.
