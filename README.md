# Capitalism 2.0: Replication Materials

[![DOI](https://img.shields.io/badge/DOI-pending-orange)](https://zenodo.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Authors:**  
Francisco Javier Ramos González, PhD (Complutense University of Madrid)  
Francisco Avendaño Martínez, PhD (Cardenal Cisneros Higher Education Centre)

**Paper:** "Capitalism 2.0: Why Digital Labour Looks Like Industrial Plus Algorithms"

**Status:** Under review

---

## Overview

This repository contains replication materials for our analysis of institutional mediation in digital capitalism, combining historical-comparative methods with panel econometrics (38 OECD countries, 1995-2023).

**Main findings:**
- Wage-productivity elasticity varies 2.3× by institutional strength (0.89 vs 0.38)
- Digital markups 2.7× higher, concentration (HHI) 3.3× greater than industrial era
- 10 structural continuities persist across 180 years of capitalism

---

## Repository Structure

```
capitalism-2-0-replication/
├── README.md                    # This file
├── data/
│   ├── README.md               # Data sources documentation
│   ├── raw/                    # Raw data sources (OECD, ICTWSS)
│   ├── processed/              # Cleaned panel dataset
│   └── historical/             # Industrial era data
├── code/
│   ├── 01_data_preparation.do  # Stata: Data cleaning
│   ├── 02_ISI_construction.do  # Stata: ISI index creation
│   ├── 03_main_regressions.do  # Stata: Main FE models
│   ├── 04_robustness.do        # Stata: IV, GMM, quantile
│   ├── 05_markups.py           # Python: De Loecker et al. method
│   └── 06_figures.R            # R: Figures generation
├── output/
│   ├── tables/                 # LaTeX tables
│   ├── figures/                # Publication-quality figures
│   └── logs/                   # Regression logs
├── docs/
│   ├── codebook.pdf            # Variable definitions
│   └── methodology.pdf         # Detailed methods
└── LICENSE                     # MIT License
```

---

## Data Sources

All data sources are publicly available:

### Primary Sources
1. **OECD Statistics** (https://stats.oecd.org)
   - National Accounts (wages, GDP, productivity)
   - Labour Force Statistics
   - Employment Protection Database
   - Minimum Wages Database

2. **ICTWSS Database v6.1** (University of Amsterdam)
   - Union density
   - Collective bargaining coverage
   - Available: https://www.ictwss.org/

3. **Compustat North America** (S&P Global)
   - Firm-level financial data (1995-2023)
   - Access: via university subscription

4. **Bureau van Dijk Orbis Global**
   - Global firm data
   - Access: via university subscription

### Historical Sources
- UK Factory Commission Reports (1833, 1842)
- Arkwright Mills Account Books
- National Archives (UK)

See `/data/README.md` for detailed documentation.

---

## Software Requirements

- **Stata 17+** (main analysis)
- **Python 3.8+** (markup estimation)
  - numpy, pandas, scipy, statsmodels
- **R 4.0+** (figures)
  - ggplot2, dplyr, tidyr

Installation instructions in `/code/README.md`

---

## Replication Instructions

### Quick Start

1. Download data (see `/data/README.md`)
2. Run Stata scripts in order:
   ```stata
   do code/01_data_preparation.do
   do code/02_ISI_construction.do
   do code/03_main_regressions.do
   do code/04_robustness.do
   ```
3. Generate figures:
   ```r
   source("code/06_figures.R")
   ```

Expected runtime: ~30 minutes (excludes data download)

### Full Replication

See `/docs/REPLICATION.md` for step-by-step guide.

---

## Key Files

- **Main results:** `/code/03_main_regressions.do` → Table 3, Table 4
- **ISI construction:** `/code/02_ISI_construction.do` → Table 2 Panel D
- **Robustness:** `/code/04_robustness.do` → Table E.2-E.5
- **Markups:** `/code/05_markups.py` → Table 6

---

## Citation

If you use these materials, please cite:

```bibtex
@article{ramos2026capitalism,
  title={Capitalism 2.0: Why Digital Labour Looks Like Industrial Plus Algorithms},
  author={Ramos González, Francisco Javier and Avendaño Martínez, Francisco},
  journal={Under Review},
  year={2026}
}
```

---

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file.

Data sources have separate licenses - see `/data/README.md`

---

## Contact

**Francisco Javier Ramos González**  
Department of Business Organization  
Complutense University of Madrid  
Email: jramos@ccee.ucm.es  
ORCID: 0009-0009-1344-8078

**Francisco Avendaño Martínez**  
Cardenal Cisneros Higher Education Centre  
Email: favedano@cescisneros.es  
ORCID: 0000-0003-1289-5430

---

## Acknowledgments

We thank participants at [conferences/seminars] for valuable feedback.

---

## Repository Status

**Current stage:** Manuscript under review  
**Full replication materials:** To be uploaded upon manuscript acceptance  
**Questions:** Contact authors via email above

---

**Last updated:** January 30, 2026  
**Repository:** https://github.com/RamosAvendano2025/capitalism-2-0-replication  
**Zenodo DOI:** To be assigned upon publication
