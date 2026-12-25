# FloodNet Street Flooding Analysis (MAT 327)

Daniel Luna & Helen Neundorff

Website: https://sites.google.com/view/utilizing-floodnet-sensors/home

This repository contains the R notebook and source data used to analyze NYC
FloodNet street-flooding events from November 2020 through November 2026
(`n = 3,714`).

## Files

- `Floodnet_notebook.Rmd`: analysis notebook (figures, summaries, confidence
  intervals, regression, t-tests, ANOVA, and Tukey HSD)
- `FloodNet_data.csv`: FloodNet flood-event extract from NYC Open Data
- `00_assets/`: exported plot images used on the project site

## Reproduce the analysis

Open `Floodnet_notebook.Rmd` in RStudio and run the chunks, or render from R:

```r
rmarkdown::render("Floodnet_notebook.Rmd")
```
