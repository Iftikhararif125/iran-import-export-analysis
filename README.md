# Iran's Import and Export Data Analysis (1396–1404)

An exploratory data analysis project using R to study Iran's international trade, identify major trading partners, and understand changes in export and import patterns from 1396 to 1404.

## Project Overview

This project analyzes Iran's export and import data using R. It focuses on identifying the country's major trade partners, comparing export and import values, and examining changes in international trade over time.

The project also introduces a unique visualization called the **Trade Balance Dumbbell Chart**, which compares exports and imports for Iran's major trading partners in a single graph.

## Research Questions

1. Which customs offices handle the highest export and import values in each year?
2. What percentage of Iran's total exports goes to each country?
3. Which three countries receive the highest exports from Iran in each year?
4. Which three countries are the largest sources of imports for Iran in each year?
5. Which countries have positive and negative trade balances with Iran?
6. Which countries experienced a decrease in exports compared with the previous year?

### Additional Research Question

**Is Iran's trade with its biggest partners balanced, or is it one-sided?**

This question is explored through a Trade Balance Dumbbell Chart, comparing export and import values for Iran's major trading partners.

## Dataset

The project uses Iran's export and import data from 1396 to 1404.

The datasets contain information about:

| Variable | Description |
|---|---|
| Year | Year of the trade record |
| Customs | Name of the customs office |
| Country | Trading partner country |
| Trade Value | Export or import value in US dollars |

The analysis uses aggregated trade values by country, customs office, and year.

## Tools and Technologies

- **R** — Data analysis and statistical computing
- **RStudio** — Development environment
- **dplyr** — Data manipulation and summarization
- **readxl** — Reading Excel datasets
- **ggplot2** — Data visualization
- **tidyr** — Data cleaning and transformation
- **forcats** — Categorical data visualization
- **scales** — Graph formatting

## Data Analysis

The project includes the following analytical techniques:

- Grouping and summarizing trade data by year and country
- Ranking countries and customs offices by trade value
- Calculating export percentages
- Computing trade balances
- Comparing exports with the previous year
- Identifying countries with increasing or decreasing exports
- Visualizing trade patterns using line charts, bar charts, area charts, and dumbbell charts

## Unique Visualization: Trade Balance Dumbbell Chart

The Trade Balance Dumbbell Chart compares Iran's exports and imports with its major trading partners.

Each country is represented by two points:

- Blue point: Export value
- Orange point: Import value
- Connecting line: Difference between exports and imports

This visualization helps identify countries with which Iran has a trade surplus or deficit and makes it easier to compare the balance of trade across countries.

## Project Structure

```text
iran-trade-analysis/
│
├── data/
│   ├── exports.xlsx
│   └── imports.xlsx
│
├── R/
│   └── trade_analysis.R
│
├── graphs/
│   └── trade_balance_dumbbell.png
│
├── README.md
└── .gitignore
```

## How to Run the Project

1. Install R and RStudio.
2. Clone or download this repository.
3. Open the project in RStudio.
4. Install the required packages:

```r
install.packages(c(
  "readxl",
  "dplyr",
  "tidyr",
  "ggplot2",
  "forcats",
  "scales"
))
```

5. Place the export and import datasets in the `data` folder.
6. Open the R script and update the file paths if necessary.
7. Run the script to perform the analysis and generate the graphs.

## Expected Outputs

The project generates:

- Annual rankings of export and import customs offices
- Export percentages by country
- Top three export and import partners for each year
- Country-level trade balances
- Countries with the largest trade surpluses and deficits
- Countries with decreasing exports
- Visualizations of Iran's international trade patterns

## Conclusion

This project provides an analytical view of Iran's international trade from 1396 to 1404. It uses data visualization and R programming to identify major trading partners, examine trade balances, and explore changes in export and import relationships over time.

The findings can help explain how Iran's international trade is distributed across countries and customs offices.

---

**Author:** Iftikhar Arif  
**Field:** Statistics and Data Science  
**Programming Language:** R
