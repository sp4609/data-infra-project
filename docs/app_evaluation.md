# App evaluation

<!--
Lab 5. Ask your app five questions and judge each answer like an editor would.
Use your findings (docs/findings.md) for the first three: you already know the right answer,
so you can tell whether the app got it right.
Open "How this answer was made" every time: read the SQL and the rows, not just the sentence.
-->

**App URL:** https://data-infra-project-nebf66ysfem3elyrcvaz7v.streamlit.app

**Tables the app uses:** `course.main.population_growth`, `course.main.population_growth_trend`, `course.main.population_growth_change`

## Deployment status

GitHub Actions run #18 published all three tables to MotherDuck under `course.main`. I fixed the Streamlit connection issue by pinning DuckDB to version 1.5.6. The deployed app now reads all three tables. I tested the first question about China's annual population growth from 2015 to 2023 and confirmed that the app displayed an answer, the generated SQL, and all nine result rows.

## The five questions

| # | Kind | Question you asked | What the app said | SQL right? (yes / partly / no) | Verdict (good / weak / wrong) | Why |
|---|---|---|---|---|---|---|
| 1 | From finding 1 | What was China's annual population growth rate each year from 2015 to 2023? | The app summarized the decline and listed rates for 2015, 2020, 2022, and 2023. | Yes | Weak | The SQL returned all nine years, but the written answer listed only four and missed the increase from 0.5731% in 2016 to 0.6052% in 2017. |
| 2 | From finding 2 | How many records reported negative population growth in 2023? | The app reported 39 records. | Yes | Good | The SQL selected the precomputed negative-growth count for 2023, and the written answer matched the returned value of 39. |
| 3 | From finding 3 | Which five entries had the largest increase in annual population growth rate between 2015 and 2023, in percentage points? | Syrian Arab Republic (9.197), South Sudan (5.250), Singapore (3.672), Andorra (3.576), and Lithuania (2.295), all in percentage points. | Yes | Good | The SQL sorted the change table by `change_pp` in descending order and returned the top five. The answer reported all five in order and used percentage points. |
| 4 | A harder comparison | How did the share of reporting countries with negative population growth change from 2015 to 2023, in percentage points? | The share increased by about 0.46 percentage points. | Yes | Good | The query compared the two years using each year's reporting count as the denominator. The answer correctly rounded the returned change of 0.4608 percentage points. |
| 5 | Regional comparison | In 2023, what was the average annual population growth rate in South Asia and in East Asia & Pacific, and what was the difference between the two averages in percentage points? | South Asia averaged about 0.41%, East Asia & Pacific averaged about 0.69%, and the difference was about 0.28 percentage points. | Yes | Good | The SQL averaged the 2023 growth rates by region. The written answer matched the returned values of 0.4069%, 0.6857%, and a difference of 0.2788 percentage points. |

**Verdict guide**

- **Good:** right number, right table, the sentence matches the rows.
- **Weak:** roughly right, but it used the wrong table, missed a filter, or the sentence overstates what the rows show.
- **Wrong:** wrong number, an error, or it made up an answer to a question the data can't answer.

## One improvement, tested

Pick your weakest answer. Change ONE thing, push, wait for the app to update (about a minute), and ask the same question again.

**Question:**

**What was wrong:**

**What I changed** (tick one and describe it):

- [ ] the data dictionary (`docs/data_dictionary.md`): a clearer meaning, units or allowed values
- [ ] `extra_instructions` in `app.toml`
- [ ] a new or changed table in `project.toml`

**Before:** (what it said)

**After:** (what it says now)

## What leaves your control

Every question sends your question, your table descriptions and some result rows to Google's free Gemini tier. In 2–3 sentences: is that acceptable for your data? What would you change before using this app with non-public data?

