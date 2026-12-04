# Trends in US Mortality Rate

This project explores trends in US mortality data from the National Center for Health Statistics (NCHS). It uses a Jupyter Notebook to clean the data and create visualizations for a poster presentation about changes in age-adjusted death rates across states and leading causes of death.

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
├── S hrijan_Project2_Part1.ipynb  # Data analysis and visualizations
├── SHRIJANPOSTERFINAL.pdf          # Final poster presentation
├── dataset/                        # NCHS-derived CSV datasets
├── pictures/                       # Exported SVG visualizations
└── LICENSE                         # MIT License
```

## Getting Started

### Prerequisites

- Python 3
- Jupyter Notebook or JupyterLab

The notebook may use common data analysis packages such as pandas, NumPy, and matplotlib.

### Run the Notebook

1. Clone the repository:

   ```bash
   git clone https://github.com/SlytherSavior/Trends-in-US-Mortality-Rate.git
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

The `dataset/` directory contains processed CSV files, including US-level summaries, state-level rates, cause-specific mortality data, and intermediate cleaned datasets. The original sources and data definitions should be verified against the NCHS documentation before formal or published use.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
