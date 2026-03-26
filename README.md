# CIT-body-compositon-R-scripts

📘 Scripts for the article: “Childhood interpersonal trauma and adolescent obesity measured by body composition: the role of pain, psychological distress and objectively measured activity levels and sleep in the HUNT Study." (preliminary title, article not published)

📄 Description

This repository contains the R scripts used for the analyses in the article:

Childhood interpersonal trauma and adolescent obesity measured by body composition: the role of pain, psychological distress and objectively measured activity levels and sleep in the HUNT Study. (preliminary title, article not published).

The scripts allow reproduction of the statistical analyses and figures related to the compositional data analysis presented in the article. However, we were not able to share the dataset due to confidentiality.

📂 Repository structure /scripts 
Compositional_data_analysis.R # Original analysis script (without data) 
Ternary_plots_by_sex.R # Original analysis script (without data)

🖥️ Requirements

R version: ≥ 4.2

Required packages for CoDA:

robCompositions

compositions

car


Required packages for export to word:

flextable

officer

Required packages for ternary plots:

ggtern

dplyr

ggplot2

grid

gridExtra

Other relevant packages:

dplyr

tidyr

purrr

haven

You can install all required packages with typing install.packages and name in "", example:

install.packages(c( "robCompositions", "dplyr", "ggtern", "ggplot2", "haven")) 

▶️ How to run

Clone or download this repository.

Open the script in RStudio (or any R environment) and apply to own data.

To fully reproduce the article’s results, access to the original data is required (not publicly available due to confidentiality).

🔒 Data availability

The original dataset cannot be shared due to ethical and privacy restrictions.

Variable names in Compositional_data_analysis.R:

XXXX

📬 Contact

For questions regarding the code or analyses, please contact:

Maren C. Frogner Werner, macwer@ous-hf.no

OR open an issue in this repository
