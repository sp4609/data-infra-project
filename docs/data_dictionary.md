# Data Dictionary · Population Growth Explorer

## Part 1 · About the project

**Project:** Annual population growth rates from 2015 through 2023.

**Source:** World Bank World Development Indicators, `SP.POP.GROW` (Population growth, annual %).

**Coverage:** The pipeline requests 2015–2023. The base table retains missing rates as NULL. The trend table excludes missing rates, and the change table requires rates for both 2015 and 2023.

## Part 2 · The tables

### Table 1: `population_growth`

**What it is:** The base table of annual growth rates.

**One row is:** One World Bank entity in one year, identified by `country_code` and `year`.

**Built from:** `raw`

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| `country_code` | Text | World Bank entity code | Unique together with `year` | CHN |
| `country` | Text | Entity name supplied by the World Bank | Name | China |
| `region` | Text | World Bank region label | Region label | East Asia & Pacific |
| `income_level` | Text | World Bank income group label | Income group label | Upper middle income |
| `year` | Integer | Observation year | 2015–2023 | 2023 |
| `population_growth_pct` | Number | Annual population growth rate | Percent. Negative means decline. NULL means missing. | -0.2 |

### Table 2: `population_growth_trend`

**What it is:** A yearly summary of records with a reported growth rate.

**One row is:** One year with at least one reported rate.

**Built from:** `population_growth`

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| `year` | Integer | Observation year | 2015–2023 | 2023 |
| `avg_growth_pct` | Number | Unweighted mean of non-NULL rates, rounded to three decimal places | Percent | 1.250 |
| `countries_reporting` | Integer | Number of rows with a non-NULL rate that year | Count | 200 |
| `countries_declining` | Integer | Number of reporting rows with a rate strictly below zero | Count | 30 |

### Table 3: `population_growth_change`

**What it is:** A comparison of annual growth rates in 2015 and 2023.

**One row is:** One entity with a reported rate in both endpoint years.

**Built from:** `population_growth`

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| `country_code` | Text | World Bank entity code | Entity code | CHN |
| `country` | Text | Entity name supplied by the World Bank | Name | China |
| `region` | Text | World Bank region label | Region label | East Asia & Pacific |
| `growth_2015_pct` | Number | Annual growth rate in 2015 | Percent | 0.5 |
| `growth_2023_pct` | Number | Annual growth rate in 2023 | Percent | -0.2 |
| `change_pp` | Number | 2023 rate minus 2015 rate, rounded to three decimal places | Percentage points | -0.7 |

Example values are illustrative.

## Part 3 · What this data can't tell you

1. The tables contain growth rates. They cannot tell you total population, urban population share, or future population.
2. The yearly average gives each reporting row equal weight. It cannot be used as the global population growth rate. The set of reporting entities can vary by year.
3. The SQL does not explicitly exclude World Bank aggregates. If aggregate records are present, they can appear in the counts, averages, and rankings. Use verified country filters for country-only comparisons.
4. Treat NULL as missing. A rate of zero means zero growth. A positive `change_pp` means the growth rate rose, even if the final growth rate was still negative.

## Part 4 · Example questions it can answer

1. What was China's annual population growth rate each year from 2015 to 2023? (`population_growth`)
2. How many records reported negative population growth in 2023? (`population_growth_trend`)
3. Which five entries had the largest increase in annual population growth rate between 2015 and 2023, in percentage points? (`population_growth_change`)
4. How did the unweighted average of reported population growth rates change from 2015 to 2023? (`population_growth_trend`)
