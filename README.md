# Project-2-TCGA-p53-Analysis
Research Question

Is RPS27L expression altered in lung squamous cell carcinoma, and is its expression associated with TP53 mutation status?

Assigned gene and cancer type

Gene: RPS27L

Cancer type: Lung squamous cell carcinoma (LUSC)

Dataset : The Cancer Genome Atlas (TCGA)


Repository contents

01 cohort table.ipynb - Cohort data preparation and analysis.

02 p53 analysis.ipynb - Gene expression analysis, statistical comparisons and visualisation.

03 extensions.ipynb - Option C : Investigation of whether the association between TP53 mutation status and RPS27L expression extends across different cancer types.


How to run the notebooks

1. Open the notebooks in Google colab.

2. Run the setup cells to import the required libraries and load the datasets

3. Run the cells in Notebooks 1 and 2 sequentially.

4. For Notebook 3 , run the setup cells and Option C cells only.

5. Run the validation checks to confirm the functions work correctly.

 RPS27L expression was significantly lower in LUSC tumours than in normal tissue (median difference = -0.82795, p= 1.59 x 10^-72) and in TP53 mutant compared with wild-type tumours (median difference = -0.19445, p=0.000417), consistent with RPS27L being a p53 responsive gene.


Option C

Cross cancer analysis demonstrated significantly lower RPS27L expression in TP53 mutant tumours in 10 of 12 cancer types following Bonferroni correction, suggesting that this association extends across multiple tissue but is not universal.
