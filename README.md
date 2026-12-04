# Trends in US Mortality Rate

This project explores trends in US mortality data from the National Center for Health Statistics (NCHS).

## Overview

The project presents basic data visualizations covering:

- Overall US age-adjusted mortality trends
- Mortality differences between states
- Age-adjusted death rates by cause
- Comparisons of heart disease and cancer mortality

The completed poster is included as `SHRIJANPOSTERFINAL.pdf`.

## Preview

![US age-adjusted death rate](pictures/us_age_adjusted_death_rate.svg)

![State age-adjusted death rates](pictures/state_age_adjusted_death_rates.svg)

## Project Structure

```text
.
├── DataAnalysis.ipynb   # Data analysis and visualizations
├── SHRIJANPOSTERFINAL.pdf         # Final poster presentation
├── dataset/                       # NCHS source and derived CSV datasets
│   ├── dataset.csv                    # Base NCHS leading causes of death dataset (1999–2017)
│   ├── exclude_all.csv                # All states & US totals excluding "All causes"
│   ├── exclude_states_exclude_all.csv # Individual states/DC only, excluding "All causes"
│   ├── include_all.csv                # All states & US totals for "All causes" only
│   ├── exclude_states_include_all.csv # Individual states/DC only for "All causes"
│   ├── average_deaths.csv             # Annual mean deaths per state/DC across the 10 causes
│   ├── new_df.csv                     # State-level specific causes with Average Deaths column
│   ├── US_aggregate.csv               # US national totals for "All causes" (1999–2017)
│   ├── US_sorted.csv                  # US national "All causes" data sorted chronologically
│   ├── US_include_exclude_all.csv     # US national data for the 10 individual causes
│   ├── exclude_states_only_all.csv    # Individual states/DC with "All causes" totals
│   ├── rates_by_state.csv             # State mortality rates for 1999, 2017, and change
│   ├── all_state_first_last.csv       # State "All causes" records for 1999 and 2017
│   ├── cause_rates.csv                # Annual US age-adjusted rates pivoted by cause
│   ├── heart.csv                      # US national heart-disease records (1999–2017)
│   └── cancer.csv                     # US national cancer records (1999–2017)
├── pictures/                      # Exported SVG visualizations
└── LICENSE                        # MIT License
```

## Getting Started

### Prerequisites

- Python 3
- Jupyter Notebook or JupyterLab

The notebook uses common data analysis packages including `pandas` and `matplotlib` (along with `NumPy`).

### Run the Notebook

1. Clone the repository:

   ```bash
   git clone [https://github.com/SlytherSavior/Trends-in-US-Mortality-Rate.git](https://github.com/SlytherSavior/Trends-in-US-Mortality-Rate.git)
   cd Trends-in-US-Mortality-Rate
   ```

2. Install the required packages:

   ```bash
   pip install jupyter pandas numpy matplotlib
   ```

3. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `Shrijan_Project2_Part1.ipynb` and run the cells.

## Data

The raw dataset originates from the CDC/NCHS dataset **[NCHS - Leading Causes of Death: United States](https://data.cdc.gov/National-Center-for-Health-Statistics/NCHS-Leading-Causes-of-Death-United-States/bi63-dtpu/about_data)** (covering 1999–2017). The `dataset/` directory contains the base file and all subdatasets generated in `Shrijan_Project2_Part1.ipynb`:

| File Name | Dimensions | Description |
| :--- | :--- | :--- |
| `dataset.csv` | 10,868 × 6 | Base NCHS dataset containing `Year`, `113 Cause Name`, `Cause Name`, `State`, `Deaths`, and `Age-adjusted Death Rate` across 11 cause categories (10 leading causes + `All causes`) and 52 jurisdictions (50 states, District of Columbia, and `United States`). |
| `exclude_all.csv` | 9,880 × 6 | Filtered from `dataset.csv` to exclude `All causes` (`Cause Name != 'All causes'`), retaining only the 10 individual leading causes of death (Heart disease, Cancer, Unintentional injuries, CLRD, Stroke, Alzheimer's disease, Diabetes, Influenza and pneumonia, Kidney disease, and Suicide) across all states, DC, and the US aggregate. |
| `exclude_states_exclude_all.csv` | 9,690 × 6 | Filtered from `exclude_all` to remove `United States` (`State != 'United States'`), isolating state-level mortality counts and age-adjusted rates (50 states + DC) for the 10 individual leading causes. |
| `include_all.csv` | 988 × 6 | Filtered from `dataset.csv` to retain only combined mortality totals (`Cause Name == 'All causes'`) for each year from 1999 to 2017 across all 50 states, DC, and the `United States` aggregate. |
| `exclude_states_include_all.csv` | 969 × 6 | Filtered from `include_all` to exclude `United States`, containing annual total deaths and age-adjusted death rates (`All causes`) for each individual state and DC. |
| `average_deaths.csv` | 969 × 3 | Grouped summary (`State`, `Year`, `Deaths`) calculating the annual mean number of deaths across the 10 leading causes for each state/DC from 1999 to 2017. |
| `new_df.csv` | 9,690 × 7 | Enriched version of `exclude_states_exclude_all` with an added `Average Deaths` column showing each state's annual average deaths across all 10 specific leading causes for that year. |
| `US_aggregate.csv` | 19 × 6 | Filtered from `include_all` where `State == 'United States'`, containing national annual `All causes` deaths and age-adjusted death rates from 1999 to 2017. |
| `US_sorted.csv` | 19 × 6 | Chronologically sorted version of `US_aggregate` ordered by `Year` (1999–2017), used for plotting the overall US age-adjusted mortality rate trend. |
| `US_include_exclude_all.csv` | 190 × 6 | National records for the 10 leading individual causes, with `All causes` excluded and `United States` retained. Contains 19 annual observations for each cause from 1999 to 2017. |
| `exclude_states_only_all.csv` | 969 × 6 | State-level subset of `All causes` records for the 50 states and District of Columbia, with the `United States` aggregate excluded. |
| `rates_by_state.csv` | 51 × 4 | State comparison table containing the 1999 and 2017 age-adjusted death rates and the change between those years for each state/DC jurisdiction. |
| `all_state_first_last.csv` | 102 × 6 | First and last-year `All causes` records for every state and District of Columbia, used to compare mortality levels between 1999 and 2017. |
| `cause_rates.csv` | 19 × 10 | Wide-format national age-adjusted death-rate table with one row per year (1999–2017) and a separate column for each of the 10 leading causes. |
| `heart.csv` | 19 × 6 | National heart-disease records from 1999 to 2017, containing annual deaths and age-adjusted death rates for `United States`. |
| `cancer.csv` | 19 × 6 | National cancer records from 1999 to 2017, containing annual deaths and age-adjusted death rates for `United States`. |

> **Note:** Original sources and data definitions should be verified against the NCHS documentation before formal or published use.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
