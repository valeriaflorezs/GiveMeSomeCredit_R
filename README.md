# Give Me Some Credit: Exploratory Data Analysis in R

**English** · [Español](README.es.md)

R version (tidyverse, plotly and reactable) of an interactive EDA of the [Give Me Some Credit](https://www.kaggle.com/c/GiveMeSomeCredit) credit-risk dataset, organized as a **Bookdown** book and closed with a Random Forest explained with SHAP.

## Chapters

| File | Content |
|---|---|
| `index.Rmd` | Introduction, libraries, color palette and variable descriptions |
| `01-carga-datos.Rmd` | Loading, structure, missing values and imputation |
| `02-target.Rmd` | Target variable (`SeriousDlqin2yrs`) |
| `03-univariado.Rmd` | Descriptive statistics and interactive plots per variable |
| `04-bivariado.Rmd` | Hypothesis tests and dashboards segmented by delinquency |
| `05-multicolinealidad.Rmd` | Correlation matrix, VIF and parallel coordinates |
| `06-shap.Rmd` | Random Forest with SHAP interpretability (importance, beeswarm, dependence) |

## Tech stack

R · Bookdown · tidyverse · plotly · reactable · scales · randomForest · fastshap · GitHub Pages

## Getting started

Open the project in RStudio and run:

```r
install.packages(c("tidyverse", "plotly", "reactable", "scales",
                   "randomForest", "fastshap", "bookdown"))
bookdown::render_book("index.Rmd")
```

The book is written to `docs/`, ready for GitHub Pages (Settings → Pages → Deploy from branch → `main` / `docs`).

## Data

`RDataSets/cs-training.csv` and `RDataSets/cs-test.csv`, from the original Kaggle competition.

## Related project

[GiveMeSomeCredit](https://github.com/valeriaflorezs/GiveMeSomeCredit): the Python version, with a written report and a first classification model.

## Author

**Valeria Florez Sarmiento** · [GitHub](https://github.com/valeriaflorezs)
