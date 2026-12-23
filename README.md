# Global Development Analytics: Gapminder EDA

## Project Overview

This project explores global development patterns using the Gapminder dataset, covering the period 1952–2007.

The analysis investigates relationships between economic development, population and health outcomes across countries and continents using Python and Exploratory Data Analysis (EDA) techniques.

## Project Objectives

- Examine historical trends in global life expectancy.
- Analyse GDP per capita differences across countries and continents.
- Explore the relationship between GDP per capita and life expectancy.
- Understand demographic and economic patterns.
- Compare development trajectories between Afghanistan and Switzerland.

## Dataset Description

The dataset contains the following variables:

| Column | Description |
|---|---|
| country | Country name |
| continent | Continent |
| year | Observation year |
| life_exp | Life expectancy in years |
| gdp_cap | GDP per capita |
| pop | Population |

Time period: 1952–2007.

## Analytical Questions

The project addresses 14 exploratory questions involving:

1. Country coverage.
2. Life expectancy by continent and year.
3. Countries above the 75th GDP per capita percentile.
4. Life expectancy categorisation.
5. Top five countries by GDP per capita.
6. Country name pattern matching.
7. GDP per capita distribution by continent.
8. Countries with life expectancy above 80 years.
9. Decade-based analysis.
10. Correlation analysis.
11. Global life expectancy trends.
12. GDP per capita versus life expectancy.
13. Average GDP per capita by continent.
14. Afghanistan versus Switzerland comparison.

## Key Findings

- Global average life expectancy increased over the study period.
- GDP per capita generally showed a positive association with life expectancy.
- Oceania recorded the highest average GDP per capita in 2007 at 29,810.19.
- Africa recorded the lowest average GDP per capita in 2007 at 3,089.03.
- Afghanistan experienced a 52.18% improvement in life expectancy between 1952 and 2007.
- Switzerland experienced 154.55% GDP per capita growth over the same period.
- The economic gap between Afghanistan and Switzerland widened substantially.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
gapminder-global-development-eda/
├── README.md
├── requirements.txt
├── .gitignore
└── gapminder_eda.ipynb
```

## How to Run

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

Navigate into the project:

```bash
cd gapminder-global-development-eda
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `gapminder_eda.ipynb` to explore the analysis.

## Limitations

- Dataset coverage ends in 2007.
- Correlation does not establish causation.
- Continental averages may hide country-level disparities.
- The analysis is exploratory and does not establish causal relationships.

## Conclusion

This project demonstrates how exploratory data analysis can reveal global development patterns and socioeconomic disparities.

It also highlights the importance of combining statistical analysis, visualisation and contextual interpretation to transform raw data into meaningful insights.
