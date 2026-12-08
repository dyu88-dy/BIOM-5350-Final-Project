# ERBB2 Dependency Across Cancer Cell Lines

Dian Yu - BIOM 5350 Final Project

## Introduction

This project uses DepMap data to study the relationship between ERBB2 dependency, gene expression and copy number in different cancer cell lines. Breast cancer is used as a positive control. I also compare different linear regression models to see whether expression or copy number explains more variation in ERBB2 gene effect.

## Files

- `ERBB2_analysis.ipynb`: R code for the analysis and figures.
- `implementation_plan.md`: project analysis plan.
- `chat_history/`: folder for the actual AI prompts and chat history.
- `ERBB2_final_figure.png`: final figure.

## Data

The data are from DepMap Public 26Q3 (https://depmap.org/portal/data_page/).

The following files are stored in `~/P00_Final_Project_Data/` in CoCalc:

- `Model.csv`
- `CRISPRGeneEffect.csv`
- `OmicsExpressionTPMLogp1HumanProteinCodingGenes.csv`
- `OmicsCNGeneWGS.csv`

The notebook reads the data directly from this folder. The data files do not need to be uploaded to GitHub.

## Analysis

I first select and merge the ERBB2 data by ModelID. After data cleaning and quality control, I use a Wilcoxon test for the breast cancer groups, Spearman correlation, and linear regression with cancer lineage. I compare the regression models and make the final figure.

## How to run

1. Clone this repository into the CoCalc home folder.
2. Check that the data files are in `~/P00_Final_Project_Data/`.
3. Open `ERBB2_analysis.ipynb` with the R kernel. The packages used are `tidyverse` and `patchwork`.
4. Restart the kernel and run all cells from top to bottom.

## Output

The final figure (Figure 1 in the report) is saved as `ERBB2_final_figure.png` in the notebook's working directory. It is saved in the repository root when the notebook is run there.

## AI use

I used ChatGPT for analysis planning, code help, debugging, result interpretation and writing assistance. The implementation plan and actual project chat history should be included in the repository.
