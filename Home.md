# projectLSA Wiki

**projectLSA** is a comprehensive R Shiny application for integrated Latent Structure Analysis (LSA). It provides an interactive graphical user interface for performing multiple latent variable modeling techniques without writing code.

Published in: Djidu, H., Retnawati, H., Hadi, S., & Haryanto. (2026). projectLSA: A Shiny Application for Integrated Latent Structure Analysis. Applied Psychological Measurement. [DOI: 10.1177/01466216261446305](https://doi.org/10.1177/01466216261446305)

---

## Installation

### From CRAN (Stable)
```r
install.packages("projectLSA")
```

### From GitHub (Development)
```r
remotes::install_github("hdmeasure/projectLSA")
```

### Launch the Application
```r
library(projectLSA)
run_projectLSA()
```

---

## Analytical Modules

| Module | Method | Data Type | Key Features |
|--------|--------|-----------|--------------|
| **LPA** | Latent Profile Analysis | Continuous | Mixture modeling, profile plots, model comparison |
| **LCA** | Latent Class Analysis | Categorical | Standard & multilevel LCA, class probability plots |
| **IRT** | Item Response Theory | Dichotomous/Polytomous | Rasch, 2PL, 3PL, GRM, GPCM, ICC/IIC plots |
| **EFA** | Exploratory Factor Analysis | Continuous | KMO, Bartlett, parallel analysis, rotation methods |
| **CFA/SEM** | Confirmatory Factor Analysis | Continuous | Model editor, path diagrams, fit indices, reports |

---

## System Architecture

```
+-------------------------------------------------+
|   Web-Based GUI (R Shiny Framework)             |
+-------------------------------------------------+
|   Data Input Module (CSV, Excel, SPSS, Stata)   |
+-----+-----+-----+-----+-------------------------+
| LPA | LCA | IRT | EFA |      CFA/SEM            |
+-----+-----+-----+-----+-------------------------+
|   Model Comparison Framework                    |
+-------------------------------------------------+
|   Interactive Visualization (plotly, ggiraph)   |
+-------------------------------------------------+
|   Automated Reporting (HTML Export)             |
+-------------------------------------------------+
```

---

## Live Demo

Try projectLSA online without installation:
-> https://measure.shinyapps.io/ProjectLSA/

---

## Video Tutorial

[![projectLSA Tutorial](https://img.youtube.com/vi/Rqj_ZPSXVaA/maxresdefault.jpg)](https://www.youtube.com/watch?v=Rqj_ZPSXVaA)

---

## Wiki Pages

- [[Getting Started]] - Installation and first analysis
- [[LPA Module]] - Latent Profile Analysis guide
- [[LCA Module]] - Latent Class Analysis guide
- [[IRT Module]] - Item Response Theory guide
- [[EFA Module]] - Exploratory Factor Analysis guide
- [[CFA-SEM Module]] - CFA and SEM guide
- [[FAQ]] - Frequently asked questions

---

## Citation

If you use projectLSA in your research, please cite:

> Djidu, H., Retnawati, H., Hadi, S., & Haryanto. (2026). projectLSA: A Shiny Application for Integrated Latent Structure Analysis. Applied Psychological Measurement. https://doi.org/10.1177/01466216261446305

```bibtex
@article{Djidu2026projectLSA,
  title   = {projectLSA: A Shiny Application for Integrated Latent Structure Analysis},
  author  = {Djidu, Hasan and Retnawati, Heri and Hadi, Samsul and Haryanto},
  journal = {Applied Psychological Measurement},
  year    = {2026},
  doi     = {10.1177/01466216261446305}
}
```

---

## Support

- Bug Reports: [GitHub Issues](https://github.com/hdmeasure/projectLSA/issues)
- Contact: hasandjidu@gmail.com
- Support Development: [Saweria](https://saweria.co/hasandjidu)

---

(c) 2026 Hasan Djidu, Heri Retnawati, Samsul Hadi, Haryanto. MIT License.
