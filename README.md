# Honolulu Residential Permit Wait Times and Plans Examiner Retention

Anthony Zhong, University of Hawaii at Manoa. PLAN 495, Housing, Land, & Community (Professor Trey Gordner), Fall 2026.

This project looks at why residential building permits in Honolulu take longer than they used to, and at one way to help: pairing a national certification for county building plans examiners with a pay raise.

**Read the report:** open the website for this repository (Settings → Pages shows the address), or open `index.html`.

## What's here

| File | What it is |
|---|---|
| `index.html` | The report: wait times, backlog, and costs of delay for Honolulu one- and two-family home permits, 2005 to June 2025. This is the website's main page. |
| `retention-model.xlsx` | The spreadsheet behind the policy memo's estimates: cost of a four-step (about 17%) raise for Building Plans Examiners I–V, expected turnover, days saved, and savings to applicants. Inputs are on the *Inputs* tab, each marked as sourced or as our guess. |
| `permit-analysis.Rmd` | The R code that produced the report. |

## Data

City and County of Honolulu, *Building permits, January 1, 2005 – June 30, 2025*, on the city's open data site:
https://catalog.data.gov/dataset/building-permits-january-1-2005-thru-december-31-2019

The file is about 320 MB, too large for GitHub, so it is not included. To rerun the analysis, download it as `dpp_building_permits.csv`, put it in the same folder as `permit-analysis.Rmd`, and knit the file in RStudio.

## Limits

- The data covers Honolulu only, and only records before the city's August 2025 switch to the HNL Build system.
- Turnover estimates in the spreadsheet use pay responses measured in other jobs, so they are a range of what-ifs, not a forecast.
- Permit records show when all reviews finished, not which office or step was slowest.

## Citation

Zhong, A. (2026). *Honolulu residential building permit wait times, 2019–2024* [Report and data analysis]. University of Hawaii at Manoa.
