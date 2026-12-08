# Implementation Plan: ERBB2 Dependency Across Cancer Cell Lines

**Author:** Dian Yu  
**Course:** BIOM 5350 Final Project

## Purpose and development of the plan

This document summarizes the implementation plan developed through discussions with ChatGPT during the project, including decisions and changes made as the analysis progressed. It is a retrospective record of that plan, not a replacement for the original AI prompts and chat history.

The original proposal focused on ERBB2 amplification and dependency in breast cancer. Following instructor feedback, the project was expanded to include other cancer lineages and compare two molecular features associated with ERBB2 dependency: gene expression and copy number. Breast cancer was retained as a positive control.

## Research question and hypothesis

Which molecular feature, ERBB2 gene expression or copy number, is more strongly associated with ERBB2 dependency across cancer cell lines?

I hypothesized that higher expression and copy number would both be associated with more negative ERBB2 gene effect scores, indicating stronger dependency. I also planned to account for cancer lineage when comparing the two molecular features.

## Planned implementation and decisions

| Step | Implementation | Rationale |
| --- | --- | --- |
| 1. Set up the environment | Use an R notebook in CoCalc with `tidyverse` and base R. | Use tools and coding methods from the course. |
| 2. Obtain input data | Download model metadata, CRISPR gene effect, RNA expression, and WGS copy number data from the same DepMap release. | Obtain the outcome variable, molecular features, and cancer lineage information. |
| 3. Extract relevant variables | Select ERBB2 (Entrez Gene ID 2064), retain relevant model metadata, and use default expression and copy number entries. | Keep relevant information and avoid multiple molecular entries for the same model. |
| 4. Merge and clean data | Use inner joins by ModelID. Exclude non-cell-line and non-cancerous models and records without disease or lineage annotation. Check unique IDs and missing values. | Construct a consistent data set for all analyses. |
| 5. Inspect distributions | Use summary statistics and histograms. Log2-transform relative copy number and retain extreme values. | Reduce copy number skew without removing potentially meaningful biological observations. |
| 6. Breast cancer positive control | Classify cell lines using relative copy number > 4 as an operational cutoff. Compare gene effect scores with a boxplot and a two-sided Wilcoxon rank-sum test. | Check whether the analysis reproduces the expected breast cancer association. |
| 7. Pan-cancer correlation | Generate scatter plots and calculate Spearman correlations between expression, log2 copy number, and gene effect. | Examine associations without requiring a strictly linear relationship. |
| 8. Cancer lineage analysis | Calculate summary statistics by lineage and plot lineages with at least five cell lines. | Explore variation across cancer types while avoiding misleading plots for very small groups. |
| 9. Linear regression | Fit four models on the same data: lineage only, lineage + expression, lineage + copy number, and lineage + both features. | Compare the additional explanatory value of each molecular feature after accounting for lineage. |
| 10. Model comparison and diagnostics | Compare R-squared and adjusted R-squared, run nested-model ANOVA tests, and inspect standard diagnostic plots. | Evaluate model fit and identify limitations of the regression analysis. |
| 11. Final visualization | Generate a four-panel figure using ggplot2 and patchwork; export it with `ggsave()`. | Summarize the positive control, molecular associations, and model comparison in one display item. |
| 12. Documentation and reproducibility | Document the data source, workflow, and output location in the README. Keep project-related AI conversations and this plan. Use the required CoCalc data paths and test the notebook from a fresh kernel and cloned repository. | Make the project reproducible and meet course submission requirements. |

## Changes during implementation

- The original breast-cancer-only analysis was expanded to a pan-cancer analysis after instructor feedback.
- R was used instead of the originally proposed Python workflow because it was consistent with the course analysis modules.
- The copy number data were right-skewed. A log2 transformation was selected instead of removing high copy number observations.
- Spearman correlation and a Wilcoxon rank-sum test were selected after inspecting the data distributions and group sizes.
- Cancer lineage was included in all four regression models. The small-lineage filter was used only for the lineage boxplot, not for the regression data.
- Cross-validation was not performed. The final question focuses on association and explanatory value in the available data, rather than prediction of new samples.
- A sensitivity analysis excluding small lineages was discussed but not performed. The diagnostic findings and related limitations were included in the report.

## Verification and expected outputs

The final notebook should run sequentially and reproduce a data set of 1,099 cancer cell lines, a breast cancer comparison with 12 amplified and 38 non-amplified models, and four regression models with R-squared values of approximately 0.1228, 0.2644, 0.3187, and 0.3379.

The final display item is `ERBB2_final_figure.png`, generated by the notebook. The write-up discusses the findings and limitations, including unequal residual variance, departures from normality, possible non-independence of some cell lines, and the lack of out-of-sample validation.

## Role of AI

ChatGPT assisted with planning the workflow, discussing statistical choices, reviewing code, debugging errors, interpreting results supplied from CoCalc, and drafting the final report and project documentation. I ran the analysis in CoCalc and used the actual outputs to develop the final results. The original project-related prompts and AI responses should be retained separately in the repository's `chat_history/` folder.
