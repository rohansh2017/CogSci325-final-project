# What Makes a Word Feel Concrete?

Final project for CogSci 325 (Data with R), Fall 2026. Rohan Sharma

I looked at whether word frequency, word class, or age of acquisition best predicts how concrete
a word is rated.

## Files

- `concreteness_exploratory.Rmd` and `concreteness_exploratory.nb.html`: exploratory analysis
- `concreteness_article.Rmd` and `concreteness_article.pdf`: final article
- `Concreteness_ratings_Brysbaert_et_al_BRM.txt`: concreteness ratings
- `13428_2013_348_MOESM1_ESM.xlsx`: age of acquisition ratings

To knit, open either Rmd in RStudio and click Knit. You need the tidyverse, readxl, knitr and
rmarkdown packages. The PDF also needs LaTeX (`tinytex::install_tinytex()` works).

## Data

**Concreteness ratings** (Brysbaert, Warriner & Kuperman, 2014)

- Data page: https://github.com/ArtsEngine/concreteness
- To download: open `Concreteness_ratings_Brysbaert_et_al_BRM.txt` on that page and click "Download raw file"
- Paper: https://doi.org/10.3758/s13428-013-0403-5

**Age of acquisition ratings** (Kuperman, Stadthagen-Gonzalez & Brysbaert, 2012)

- Data page: https://link.springer.com/article/10.3758/s13428-013-0348-8 (the erratum, which has the data file for https://doi.org/10.3758/s13428-012-0210-4)
- To download: scroll to "Electronic supplementary material" and download the XLSX file
