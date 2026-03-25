# CIT-body-compositon-R-scripts

📘 Scripts for the article: “Childhood interpersonal trauma and adolescent obesity measured by body composition: the role of pain, psychological distress and objectively measured activity levels and sleep in the HUNT Study." (preliminary title, article not published)

📄 Description

This repository contains the R scripts used for the analyses in the article:

Childhood interpersonal trauma and adolescent obesity measured by body composition: the role of pain, psychological distress and objectively measured activity levels and sleep in the HUNT Study. (preliminary title, article not published).

The scripts allow reproduction of the statistical analyses and figures related to the compositional data analysis presented in the article. However, we were not able to share the dataset due to confidentiality.

📂 Repository structure /scripts 
Compositional_data_analysis.R # Original analysis script (without data) 
Ternary_plots_by_sex.R # Original analysis script (without data)

🖥️ Requirements (to be updated)

R version: ≥ 4.2

Required packages for CoDA:

boot

nlme

foreign

robCompositions

Required packages for ternary plots:

ggtern

dplyr

ggplot2

You can install all required packages with:

install.packages(c("boot", "nlme", "robCompositions", "foreign", "dplyr", "ggtern", "ggplot2")) (To be updated)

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
