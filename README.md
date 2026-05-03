# Project: Insurance Cost Analysis

This project explores how compounding health risks and lifestyle choices affect medical insurance charges using data engineering and linear regression.

---

## 1. How to Open the Project
To view or edit the analysis:
* Ensure **R** and **RStudio** are installed on your machine.
* Keep the **dataset (CSV file)** and the **.Rmd file** in the same folder.
* In RStudio, go to `File > Open File...` and select the `.Rmd` document.

## 2. Required R Packages
The analysis uses the following libraries. If they are not already installed, run the following command in your R console:

`install.packages(c("tidyverse", "rpart", "rpart.plot", "scales", "knitr"))`

* **tidyverse**: Used for data cleaning and `ggplot2` charts.
* **rpart & rpart.plot**: Used to build and visualize decision trees for risk thresholds.
* **scales**: Used for formatting currency ($) in visualizations.
* **knitr**: Used for generating the final report and professional tables.

## 3. How to Run the Analysis
There are two ways to run the project:

1.  **Generate a Full Report:** Click the **Knit** button (yarn icon) at the top of the RStudio editor. This will run all the code and create a finished HTML or PDF document.
2.  **Run Manually:** You can run individual code blocks by clicking the green **Play** button in the top-right corner of each "chunk" in the `.Rmd` file.

---
**Note:** The analysis includes data cleaning steps to handle outliers and feature engineering to create categorical risk tiers.