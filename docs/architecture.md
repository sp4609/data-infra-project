# Population Growth Explorer

Suyang Pan · Data Infrastructure and Management in Context of AI

This app helps students and researchers compare annual population growth rates across World Bank economies from 2015 through the latest available year.

```mermaid
flowchart TD
    A[World Bank API] --> B[GitHub Actions and DuckDB validation]
    B --> C[MotherDuck tables]
    C --> D[Streamlit and Gemini]
    D --> E[Answer, SQL, and result rows]
```

## Design decisions and tradeoffs

1. **Use the live API and a dynamic endpoint.** The pipeline requests data from 2015 through the current calendar year. The comparison uses the latest year with reported rates. Daily runs check for updates and source failures even though the underlying data changes infrequently.
2. **Validate before publishing.** The pipeline checks coverage, unique country-year keys, plausible rates, valid years, and freshness. A validation failure stops publication. The 75% overall coverage threshold tolerates missing observations, and the endpoint comparison includes only economies with rates in both years.
3. **Publish three tables.** Separate observation, trend, and change tables give the app direct access to common comparisons and let users inspect the SQL and rows. The yearly averages give each reporting economy equal weight, and the reporting set can change by year.

## Limits and external dependencies

The app compares annual growth rates in percentage points. It cannot answer questions about total population or establish why a rate changed. World Bank controls release dates and revisions, and MotherDuck hosts the tables. Gemini receives user questions and table descriptions for SQL generation, plus up to 50 result rows for the explanation.