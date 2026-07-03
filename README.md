# Evolving Electoral Dynamics in Travis County: Voter Turnout and Participation Trends

An R-based precinct-level analysis of voter turnout across five general elections (2008–2024) in Travis County, Texas, with a spatial focus on the 2024 presidential results. Produced as a final project for PS101 (Introduction to American Politics) at Caltech (December 2024).

---

## Research Question

How has voter turnout evolved across Travis County precincts from 2008 to 2024, and what spatial patterns characterize the urban-suburban-rural divide in the 2024 presidential race?

## Context

Travis County (Austin, TX) is a rapidly growing, politically diverse county that shifted from a Republican stronghold to a Democratic-leaning urban center over the past two decades while retaining Republican-majority rural precincts. The 2024 election — the first since the pandemic-era turnout spike of 2020 — offered a natural comparison point for understanding post-COVID voting behavior.

---

## Data Sources

| Dataset | Source | Notes |
|---------|--------|-------|
| Registered voter list with voting history | [Travis County Elections Division](https://countyclerk.traviscountytx.gov/elections/voter-registration/voter-registration-data/) | Individual-level; pre-aggregated to precinct level in `data/processed/voter_turnout_by_precinct.csv` |
| Precinct-level election results (XML) | Travis County Elections Division official export | `data/raw/detail.xml` |
| Precinct boundary polygons | Travis County GIS | `data/raw/travis_precincts.geojson` |
| Aggregated turnout by ZIP (2012–2024) | Derived from voter history file | `data/processed/turnout_data_*.csv` |
| Contest summary totals | Travis County Elections Division | `data/processed/summary.csv` |

### Note on voter registration data

The raw voter file (individual-level, with names, addresses, and full voting history) is not included in this repo. Turnout was pre-aggregated from that file to the precinct level and saved as `data/processed/voter_turnout_by_precinct.csv` — the only form used by the analysis. The repo is fully self-contained; no external data is required to run it.

If you want to reproduce the aggregation itself, the raw file can be requested from the Travis County Tax Assessor-Collector (Voter Registration Division) at [traviscountytax.org](https://traviscountytax.org) under Texas Election Code §18.066.

---

## Methodology

1. **Turnout data**: Pre-aggregated precinct-level turnout rates for 2008–2024 are loaded from `data/processed/voter_turnout_by_precinct.csv`. These were derived from the Travis County voter registration file with history (individual-level; not redistributed — see note above). For each of the five general elections, registered voters were filtered to those eligible as of election day; turnout rate = votes cast / eligible registered voters, aggregated by precinct code (`PCTCOD`).
3. **Precinct results parsing**: The official Travis County XML results file is parsed to extract candidate vote totals by precinct and vote type (early, election day, mail, provisional). Totals are pivoted wide and joined to turnout data.
4. **Spatial join**: Turnout and results data are joined to precinct boundary polygons via `sf`, enabling choropleth mapping.
5. **Visualization**: Four maps show turnout change from the prior election cycle (2012, 2016, 2020, 2024). Additional maps show Harris and Trump vote share and margin of victory by precinct.

All analysis is in `analysis/voter_turnout_analysis.Rmd`. The rendered PDF is in `docs/`.

---

## Key Findings

| Election | Registered Voters | Ballots Cast | Turnout Rate |
|----------|-------------------|--------------|--------------|
| 2012 | 635,300 | 391,708 | 61.7% |
| 2016 | 732,037 | 477,588 | 65.2% |
| 2020 | 862,163 | 612,696 | 71.1% |
| 2024 | 925,858 | 587,090 | 63.4% |

- **2020 peak**: Expanded early voting and mail balloting during the COVID-19 pandemic drove countywide turnout to its highest point in the study period.
- **2024 decline**: Turnout fell back to near-2016 levels, with the steepest drops in suburban and rural precincts (up to 5 percentage points below 2020).
- **Urban core**: Central Austin precincts gave Kamala Harris 70%+ in the 2024 presidential race and held turnout steady relative to 2020.
- **Rural periphery**: Donald Trump received 60%+ in rural precincts; these areas saw the largest absolute turnout declines from 2020.
- **Suburban battlegrounds**: Suburban precincts showed narrow margins and mixed turnout trends, making them the key competitive zone for both parties.

Figures are in `output/figures/`.

---

## Reproducing the Analysis

### Requirements

- R 4.3+
- RStudio (recommended for knitting the Rmd)

Install required packages:

```r
install.packages(c(
  "readr", "dplyr", "ggplot2", "sf",
  "tidyverse", "tidyr", "knitr", "broom",
  "gridExtra", "patchwork", "xml2"
))
```

### Steps

1. Open `analysis/voter_turnout_analysis.Rmd` in RStudio.
2. Click **Knit** (or run `rmarkdown::render("analysis/voter_turnout_analysis.Rmd", output_dir = "output")`).

All required data is already in the repo. Knit time is under two minutes.

---

## Repository Structure

```
travis-county-voter-turnout-2024/
├── README.md
├── .gitignore
├── data/
│   ├── raw/
│   │   ├── detail.xml                   # Official precinct results (XML)
│   │   └── travis_precincts.geojson     # Precinct boundary polygons
│   └── processed/
│       ├── voter_turnout_by_precinct.csv  # Precinct-level turnout rates (2008–2024)
│       ├── summary.csv                    # Aggregated contest totals
│       ├── turnout_data_2012.csv          # ZIP-level turnout summaries
│       ├── turnout_data_2016.csv
│       ├── turnout_data_2020.csv
│       ├── turnout_data_2024.csv
│       ├── turnout_data_2024_only.csv
│       └── parsing_issues_log.csv         # Data quality log from voter file parsing
├── analysis/
│   └── voter_turnout_analysis.Rmd       # Main analysis (R Markdown)
├── output/
│   └── figures/
│       ├── precinct_dem_vote_share.png  # Harris vote share by precinct
│       ├── precinct_rep_vote_share.png  # Trump vote share by precinct
│       └── precinct_turnout_change.png  # Turnout change map
└── docs/
    └── voter-turnout-travis-county-2024.pdf  # Rendered final report
```

---

## Limitations

- The voter history file captures whether each person voted but not how they voted (ballot secrecy is preserved). Turnout rates are calculated from participation records only.
- Precinct boundaries changed between elections. Cross-cycle comparisons use the 2024 precinct map throughout, which may introduce minor mismatches in rural areas where splits occurred.
- The analysis does not control for demographic composition; urban-rural turnout differences likely reflect underlying differences in age, education, and mobilization resources in addition to geography.
- Provisional and challenged ballots are included in the XML results file but may not appear in the voter history file, creating small discrepancies in totals.

---

## Skills Demonstrated

- Large-file data wrangling in R (600 MB+ CSV with 150+ columns)
- Geospatial analysis and choropleth mapping with `sf` and `ggplot2`
- XML parsing with `xml2`
- Precinct-level aggregation and multi-year panel construction
- Data visualization for political/policy audiences
