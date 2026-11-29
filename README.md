Contrasting spatial patterns of settlement growth in three pre-Hispanic regions of Colombia (under review)
--------------------------------------------------------------
This repository contains the R code and data used to compare settlement growth in three pre-Hispanic regions of Colombia, the Río Frío basin (Sierra Nevada de Santa Marta), Filandia (Middle Cauca), and the Sabana de Bogotá, through 2,812 site records in nine period layers between about 400 BC and AD 1600, and to examine whether the concentration of occupied area, the spacing and clustering of sites, the connectivity of proximity graphs, site-size structure, and population density changed together as settlement grew.

Repository Structure:
----------------------------------
1. Rdata:
   - Contains 12 spatial datasets stored as sf objects in R data files (WGS 84 / UTM zone 18N, EPSG:32618), a text file with information on the datasets, and the R Markdown file:
     - `Rio_Frio_Limite_Survey.RData`, `Filandia_Limite_Survey.RData`, `Bogota_Limite_Survey.RData`: the systematic survey polygons of the Río Frío basin (52.2 km²), Filandia (22.2 km²), and the Sabana de Bogotá (232.5 km², of which 119.06 km² could be effectively surveyed).
     - `Rio_Frio_Sitios_Neguanje.RData`, `Rio_Frio_Sitios_Buritaca.RData`, `Rio_Frio_Sitios_Tairona.RData`: 190, 178, and 551 sites of the Neguanje (AD 100 to 700), Buritaca (AD 700 to 1000), and Tairona (AD 1000 to 1600) periods.
     - `Filandia_Sitios_Periodo_Temprano.RData`, `Filandia_Sitios_Periodo_Medio.RData`, `Filandia_Sitios_Periodo_Tardio.RData`: 141, 204, and 421 sites of the Early (200 BC to AD 500), Middle (AD 500 to 1100), and Late (AD 1100 to 1600) periods.
     - `Bogota_Sitios_Early_Herrera.RData`, `Bogota_Sitios_Late_Herrera.RData`, `Bogota_Sitios_Muisca.RData`: 194, 387, and 546 sites of the Early Herrera (400 BC to AD 200), Late Herrera (AD 200 to 1000), and Muisca (AD 1000 to 1600) periods.
     - `Info.txt`: information on the datasets.
     - `NPJ_CONTRASTING_SPATIAL_2026.Rmd`: the R Markdown file that reproduces the analyses.

2. Data Fields (site layers):
   - Fields used in the analyses:
     - `Site_ID`: unique site identifier within each period layer.
     - `Size_HA`: recorded site area (ha).
     - `geometry`: polygon of mapped site extent.
   - Each site is analyzed as a point placed inside its polygon and weighted by its recorded area. Occupied area is the sum of recorded site areas, and site density uses each survey boundary. All 2,812 site records are retained in the analyses.

3. R Code File:
   - The R Markdown file (`NPJ_CONTRASTING_SPATIAL_2026.Rmd`) contains the code to:
     - a) Load the required packages, configure parallel processing, and start the graphics processor engine for K and L functions (PyTorch through reticulate), which is checked against spatstat.
     - b) Read the 12 spatial datasets directly from GitHub, verify site counts, identifiers, coordinate reference system, geometries, and containment within the survey boundaries, and compute MD5 checksums of the downloaded files, which are compared with a reference manifest when `EXPECTED_MD5_FILE` is set.
     - c) Summarize sites, occupied area, and site density by period (Table 1), and estimate area-weighted kernel intensity surfaces with Gini coefficients, concentration shares, and correlations between successive periods (Figure 2).
     - d) Examine spacing and clustering with nearest-neighbor distances and Clark-Evans ratios, compared with random placement with and without the minimum observed distance (Figure 3), and with L functions tested against complete spatial randomness and a fitted log-quadratic trend through global envelope tests, with the trend refitted to each simulated pattern and Holm-adjusted p values (Figure 4 and Table 2).
     - e) Compare complete spatial randomness, Thomas, Strauss, and trend processes through Approximate Bayesian Computation with four validation checks (Table 3).
     - f) Measure connectivity in six-nearest-neighbor, Gabriel, and distance-threshold graphs against random and Thomas null models (Figure 5), and site-size structure with rank-size A coefficients, bootstrap ranges, and Cliff's delta (Figure 6).
     - g) Estimate population density with the proportional error of Berrey (2018) in Filandia and the Sabana de Bogotá and with 5 to 10 persons per structure in Río Frío (Figure 7), and classify site-level measures with Random Forest and principal components (Figure 8).
     - h) Generate Figures 2 to 8 and Tables 1 to 3 as presented in the manuscript (Figure 1 is not produced by the code), together with numerical summaries, a validation summary, and the list of packages and versions.
   - The code displays figures, tables, and numerical summaries in the rendered document and keeps them in the R session (`manuscript_figures`, `manuscript_tables`, `numeric_summaries`). By default it writes no output files, and the downloaded datasets are kept only in a temporary folder of the R session. Setting `EXPORT_FIGURES` to TRUE in Section 1 writes Figures 2 to 8 as PDF and 600 dpi TIFF files to the `npj_figures` folder.
   - Section numbers cited in the Supplementary Information of the manuscript refer to the numbered sections (1 to 21) of this R Markdown file.

Software and Key Package Versions:
----------------------------------
- R version: 4.6.1
- Key R packages used in this project include (with version numbers):
  - sf: version 1.1.3
  - dplyr: version 1.2.1
  - tibble: version 3.3.1
  - tidyr: version 1.3.2
  - ggplot2: version 4.0.3
  - patchwork: version 1.3.2
  - ggspatial: version 1.1.11
  - scales: version 1.4.0
  - knitr: version 1.52
  - rmarkdown: version 2.32
  - spatstat.geom: version 3.8.2
  - spatstat.explore: version 3.8.2
  - spatstat.random: version 3.5.1
  - spatstat.model: version 3.7.2
  - spdep: version 1.4.2
  - igraph: version 2.3.3
  - deldir: version 2.0.4
  - abc: version 2.2.2
  - abcrf: version 2.0
  - randomForest: version 4.7.1.2
  - caret: version 7.0.1
  - future: version 1.75.0
  - future.apply: version 1.20.2
  - parallelly: version 1.48.0
  - RhpcBLASctl: version 0.23.42
  - reticulate: version 1.47.0
  - PyTorch (Python): version 2.11.0+cu128, with NumPy 2.5.3, used through reticulate for the GPU K-function engine.

Getting Started:
----------------------------------
1. Clone or download this repository.
2. Open the R Markdown file (`NPJ_CONTRASTING_SPATIAL_2026.Rmd`) in RStudio.
3. Ensure that you have installed the required R packages and have an active Internet connection; the code reads all 12 spatial datasets directly from GitHub. If the repository is private, configure a GitHub personal access token through the `GITHUB_PAT` environment variable. K and L functions run by default on an NVIDIA graphics processor through PyTorch; set `GPU_PYTHON` to a Python environment with PyTorch and CUDA (the default path points to the author's computer), or set `K_ENGINE` to "cpu" to compute them with spatstat. Because `GPU_STRICT` is TRUE by default, the code stops if the graphics processor is not available; set it to FALSE to switch automatically to spatstat on the CPU.
4. Run all chunks from top to bottom (Run All), or knit the document to PDF with XeLaTeX, to reproduce the figures and tables as presented in the manuscript. A fixed random seed (42) and parallel-safe random number streams make the simulations reproducible. The primary analyses use 999 simulations for Clark-Evans tests and for L-function envelopes against complete spatial randomness and the fitted trend, 199 simulations for nearest-neighbor references and network null models, 2,000 Approximate Bayesian Computation simulations per process with 500 validation simulations, 1,000 bootstrap resamples for rank-size ranges and Cliff's delta, and a Random Forest of 1,000 trees. The code uses parallel processing, allocating 24 workers by default on a computer with 32 logical processors, and `FAST_MODE` runs a reduced version for testing. Execution time depends on available computational resources.
5. For any issues, contact the corresponding author.

Manuscript Summary:
----------------------------------
Demographic growth is often expected to bring settlement hierarchy. This study examines that expectation with 2,812 site records in nine period layers, from about 400 BC to AD 1600, in three systematic Colombian surveys, Río Frío, Filandia, and the Sabana de Bogotá. Spacing, clustering, and connectivity were judged against patterns simulated per survey, alongside concentration, size structure, and population density. Site density roughly tripled in every sequence, yet the regions diverged. Río Frío sites stayed aggregated, recorded occupation in Bogotá centered on a few dense foci, and Filandia spacing was indistinguishable from unrestricted random placement. Clustering beyond a fitted trend survived multiple-testing adjustment only in Tairona-period Río Frío and Late Filandia. Rank-size distributions remained convex, only four of 23 network effects held across graphs, and no selected process passed all validation checks. At common bandwidths occupation evened out everywhere, but size structure diverged, in line with multilineal accounts of complexification.

For questions or further information, please contact: lms313@pitt.edu
