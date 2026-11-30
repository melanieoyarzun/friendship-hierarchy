# Friendship Modulates the Expression of Hierarchy in Cooperation

Melanie Oyarzun, Carlos Rodriguez-Sickert, and Cristian Candia

This is a companion repository that provides the data, R scripts, and notebooks for reproducing the results reported in the article and its Supporting Information.

You can explore the data and results on the rendered [replication website](https://melanieoyarzun.github.io/friendship-hierarchy/), inspect the notebooks and code on [GitHub](notebooks/README.md), or clone this repository to reproduce the analyses locally.

## Replication at a glance

1. **Start with student and dyad records.** The pseudonymized inputs include one row per child in `students.csv` and one row per directed game decision in `dyads.csv`. The dyad file records who sent tokens to whom and how the sender nominated the partner in the peer survey.
2. **Prepare the analysis data.** Match each decision with the partner's transfer, classify friendship, compute popularity-based Social Rank and both gaps, then apply the null-model filter. The [main preparation script](code/01_build_main_data.R) saves `analysis_students.csv` and `analysis_dyads.csv` in `data/generated/main/`. Later analyses reuse these objects in R, read their saved files, or build them on first use.
3. **Reproduce the results.** The R scripts use those datasets to fit the models, run the Supporting Information checks, and write tables and figures. The notebooks present the same analyses step by step. Figures with several panels build each panel separately and assemble them at the end. The notebooks show intermediate tables and plot objects, and introduce repeated panels with an explicit example before using the plotting function.

| Path | Contents |
|---|---|
| [`data/`](data/README.md) | Pseudonymized inputs, Figure 2 coordinates, and the [codebook](data/codebook.md). The scripts rebuild the analysis datasets in `data/generated/`. |
| [`code/`](code/) | R scripts for data preparation, analysis, tables, and figures. |
| [`notebooks/`](notebooks/README.md) | The index groups walkthroughs for main results and Supporting Information. Jupyter notebooks (`.ipynb`) show R code alongside saved tables and figures. Quarto files (`.qmd`) are the source documents used to generate both the Jupyter notebooks and the website pages. |
| [`website/`](website/README.md) | Script that prepares the rendered pages for publication on the companion website. |


> [!NOTE]
> **How scripts, notebooks, and the website stay aligned**
>
> The R scripts (`.R`) contain the analysis code. The Quarto notebooks (`.qmd`) reuse the labeled chunks from those scripts through `knitr::read_chunk()`, adding explanations and notebook-specific chunks to inspect data, summarize models, and display plots. Quarto executes these sources to produce the website's HTML pages or export Jupyter notebooks (`.ipynb`) containing the code and saved outputs.
>
> Script changes are picked up when the notebooks are rebuilt. GitHub Actions reruns the analyses and rebuilds the website and its downloadable notebooks when changes to code, notebooks, or inputs are pushed. The `.ipynb` files stored in the repository are updated by regenerating them locally and committing the results.


### Data and measures

The pseudonymized records are archived on [Zenodo](https://doi.org/10.5281/zenodo.24210703), thay are also included here in `data`. 

The key variables are:

- **Cooperation GAP** is the number of tokens received from the partner minus the number sent.
- **Friendship type** is mutual friendship, one-sided friendship (sender declares or receiver declares), or non-friendship, based on best-friend nominations.
- **Social Rank** is classroom-specific PageRank on the weighted popularity network, rescaled to range from 0 to 1.
- **Social Rank GAP** is the sender’s Social Rank minus the receiver’s.

The [codebook](data/codebook.md) describes the inputs; the [analysis dictionary](data/main_codebook.md) defines the generated measures.

## Work locally

### Clone and reproduce

Clone the repository:

```sh
git clone https://github.com/melanieoyarzun/friendship-hierarchy.git
cd friendship-hierarchy
```

Install [R](https://cran.r-project.org/) (4.3 or later). In the R console, install the analysis dependencies.

```r
install.packages(c("tidyverse", "here", "igraph", "lfe", "ggraph",
                   "patchwork", "scales"))
```

#### Run the R scripts

Run the command for the results you want from the repository root. 

The main command reuses the prepared data in `data/generated/main/`, or builds them from `data/raw/` on first use. To rebuild the main data explicitly, run `Rscript code/01_build_main_data.R`.

| Workflow | Command | Outputs |
|---|---|---|
| Main results only | `Rscript code/run_all.R main` | Table 1, Figures 1D, 2, and 3, and numbers cited in the main text. Outputs go to `output/tables/` and `output/figures/`; formatted Table 1 is `output/tables/table1_display.csv`. |
| Figure 3 only | `Rscript code/run_figure3.R` | Figure 3 panels and complete assembly in `output/figures/`, with plotting summaries in `output/tables/`. |
| Supporting Information| `Rscript code/si/S1_study_design.R`<br>`Rscript code/si/S2_nomination_survey.R` | Supplementary tables in `output/tables/si/` and figures in `output/figures/si/`. Run both commands. |
| All available results | `Rscript code/run_all.R` | Main results and Supporting Information sections S1–S2, saved in the output folders above. |

Generated tables and figures are saved in `output/tables/` and `output/figures/`. 
Supporting Information outputs go to the corresponding `si/` subfolders: `output/tables/si/` and `output/figures/si/`.

#### Build the notebook viewer and Jupyter files

 Use the following commands to preview the website or regenerate its pages and downloadable notebooks.

| Task | Command | Result |
|---|---|---|
| Preview the website | `quarto preview notebooks` | Local preview in your browser |
| Export Jupyter notebooks | `quarto render notebooks --profile ipynb --to ipynb` | `.ipynb` files beside their `.qmd` sources |
| Build the HTML pages | `quarto render notebooks` | `notebooks/_site/index.html` |
| Prepare the local website files | `python3 website/build_site.py` | `website/_site/index.html`; requires Python 3.9 or later |

These commands require [Quarto](https://quarto.org/) (1.6 or later), installed separately, and the R packages below. To install the R packages, run this in the R console:

```r
install.packages(c("knitr", "rmarkdown", "jsonlite", "htmltools"))
```

To rebuild all formats, run these commands in order:

```sh
quarto render notebooks --profile ipynb --to ipynb
quarto render notebooks
python3 website/build_site.py
```
This order includes the refreshed Jupyter downloads in the website.

## License

The code is licensed under MIT. The data are distributed under CC BY 4.0; cite the article and the [Zenodo data record](https://doi.org/10.5281/zenodo.24210703).

*Release note v1: Supporting Information currently includes S1 and S2. The remaining sections will be added in subsequent updates.*
