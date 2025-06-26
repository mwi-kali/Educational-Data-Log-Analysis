# Educational Data Log Analysis

The notebooks turn learning platform logs into two decisions, which learners a tutor should contact and in which week, and what a course team should change before the next run. Every step is written in SQL against a DuckDB warehouse built from the Open University Learning Analytics Dataset and a term of Moodle logs from the University of Perugia. A learner who stops clicking is silent for a median of 10 days before any withdrawal is recorded, the first assignment loses about one learner in five in two of the three modules, and in the top tenth of the list from a simple model trained on earlier runs and tested on the October 2014 runs, 81.9% of learners did not pass. On DuckDB 1.3 the same list can be made every week inside the warehouse, where a scorecard written entirely in SQL reaches an AUC of 0.768 at week 8 against 0.764 for the model and names the main reason for each call.

![Python](https://img.shields.io/badge/python-3.13-blue)

## The question

The project asks how early the logs show that a learner is heading for failure or withdrawal, and what in a course's design makes that more likely. The notebooks take it in order. Can the raw tables be trusted, and at what grain? What does a normal course run look like, and when do learners who pass, fail and withdraw start to differ? How much time do learners actually spend, and does working at weekends or in bursts matter? Which measures at week 8 order the outcomes, and do segments built on those measures pick better call lists than a click ranking? In which week is each kind of loss most likely, and how long is a learner silent before the record shows a withdrawal? How much does a model add, how early does it work, and what would take one learner off the list? Can the weekly list live inside the warehouse, when does it first reach each learner, and what should each call be about?

## The data

`data/` holds two openly licensed sources under CC BY 4.0. The Open University Learning Analytics Dataset (OULAD) contributes every course run of modules AAA, EEE and GGG, 8 of its 22 runs, with 6,216 enrolments, the final results and assessments, and 1,698,904 daily click rows in eight gzipped files under 2 MB each. Of the enrolments, 59.4% passed, 22.2% failed and 18.3% withdrew. The Unistudium 2022 Moodle logs contribute 201,797 events from 1,234 learners in four blended courses after 6,312 exact duplicates are dropped, with a timestamp on every event and no outcomes. `data/duckdb_version_benchmark.csv` holds timings of the warehouse under DuckDB 1.1.1, 1.2.2 and 1.3.0, measured for this project. [DATA_SOURCES.md](DATA_SOURCES.md) gives the sources, the licences, the access dates, how the OULAD subset was drawn with a script that rebuilds it byte for byte, the checksums, the meaning of each column and the data audit.

## Results

The story runs through the notebooks in order, and each number comes from the notebook named.

### The warehouse

A star schema of dimensions and facts sits on the loaded tables as views, with a weekly fact that keeps every silent week as a zero row. All 15 blocking quality rules hold, and a broken rule stops the notebook through DuckDB's `error()`. 21.42% of learner, site and day keys in the published click file repeat with different counts and are summed. One learner in AAA 2014J stopped clicking in week 6 and was recorded as unregistered in week 14 (Building the Warehouse).

### Normal looks like this

The three outcome groups differ from the first week. 81.9% of learners who went on to pass were active in week 0, against 59.8% of those who failed and 48.9% of those who withdrew. The median passing learner clicked 1,072 times over the run, against 203 and 54, and 34.6% of learners who withdrew never clicked. Each tutor marked assignment keeps fewer learners than the one before, and failure falls from 30.6% in the most deprived band to 14.6% in the least deprived (Exploratory Data Analysis).

### Time and rhythm

Gaps and islands sessionisation turns the Moodle events into 34,248 sessions with a 30 minute cut, a median of 3 events and 0.8 minutes each. Dedication time depends heavily on the cut, from 0.9 hours per learner at 5 minutes to 15.9 hours at four hours. Weekend learners stay to the end as often as others once activity is held fixed, and in OULAD the longest silence in weeks 0 to 7 is the clearest single signal, with 85.1% passing among learners never silent for more than a week against 34.6% among those silent for more than five (Sessions and Dedication Time).

### Segments at week 8

Among 5,604 learners still registered at day 56, six rule based segments order the outcomes from 20.5% passing among learners who had not started to 84.0% among steady learners. The not started and gone quiet segments together are 22.5% of learners, and 62.7% of calls to those learners reach someone who will not pass, against 58.5% for the bottom click quartile. Handing in the first assignment late goes with a lower pass rate at every mark, 67.1% against 87.6% for early submitters among those scoring 80 or more (Engagement Measures and Segments).

### When learners go

Learners who first click after the start keep the habit far less. The first assignment loses 22.0% of EEE and 19.4% of GGG enrolments. An `ASOF` join finds a median of 10 days between the last click and the recorded withdrawal, 22 days in GGG. 536 learners who started in the top half of the run and then went silent for four weeks passed at 40.5%, against 83.6% for strong starters who kept going (Cohorts, Retention and Drop-off).

### Early warning

A logistic regression on eleven SQL features, trained on the five runs that started in 2013 and February 2014 and tested once on the three runs of October 2014, gives these ROC AUC values on the test runs (Early Warning).

| Snapshot week | Test learners still registered | Share not passing | Model on eleven features | Click percentile alone |
|---|---|---|---|---|
| 1 | 2,194 | 0.371 | 0.695 | 0.680 |
| 4 | 2,086 | 0.338 | 0.705 | 0.691 |
| 8 | 2,038 | 0.322 | 0.764 | 0.713 |
| 10 | 2,009 | 0.313 | 0.804 | 0.730 |
| 20 | 1,901 | 0.274 | 0.873 | 0.790 |

At week 8, 81.9% of the learners in the top tenth of scores did not pass, and that tenth reaches 25.4% of all learners at risk. Calling 22.5% of learners reaches someone at risk with 66.9% of calls. Missing assignments, the longest silence and a low click rank carry the model. The scores rank well inside each module and run too high for AAA, where half of the flags at a score of 0.5 are wrong.

### One learner at a time

Six example trails in EEE 2014J score from 0.151 for a steady learner to 0.964 for one who never started. A learner who clicked 885 times in four weeks and then vanished scores 0.857, and coming back in week 7 with the first assignment handed in would bring that to 0.254 (Scoring the Example Learners).

### What DuckDB 1.3 changes

On the same SQL, DuckDB 1.3.0 builds the warehouse in 0.67 of the DuckDB 1.1.1 time and needs 2.53 times the memory to do it, while the heaviest queries move by under a fifth either way and the week 8 feature query needs 0.65 of its earlier memory. `TRY` lets the load count unreadable values instead of stopping, and the published Moodle export has none. Python style lambdas, `list_reduce` with a starting value and `MAP` subscripts that return the value carry a weekly naive Bayes scorecard entirely in SQL. It reaches an AUC of 0.768 at week 8 on the test runs against 0.764 for the logistic regression, stays within 0.017 of the regression at every week shown, and its top tenth at week 8 has the same 81.9% precision, with 155 of its 204 learners also on the regression's list. A weekly list of a tenth of each run reaches 41.8% of future fails by week 8, and 43.5% of withdrawals reach a list before leaving, a median of 5 weeks ahead. The main reason for each call follows the assessment calendar, with work taking over from week 3 in AAA and week 5 in EEE, while every GGG call is about activity until week 9 (What DuckDB 1.3 Changes).

## The notebooks

Read the notebooks in this order. The Building the Warehouse notebook runs first when the notebooks are executed together, since it writes `data/processed/warehouse.duckdb`, which every later notebook opens read only. The run times come from the committed run on a laptop CPU, about two minutes in all.

| Notebook | Question it answers | Run time |
|---|---|---|
| [Building the Warehouse](notebooks/Educational_Data_Log_Analysis_Building_the_Warehouse.ipynb) | What is in the tables, at what grain, which quality rules hold, and how does one withdrawal look in the data? | about 15 seconds |
| [Exploratory Data Analysis](notebooks/Educational_Data_Log_Analysis_Exploratory_Data_Analysis_%28EDA%29.ipynb) | How are outcomes spread over runs and learner groups, when do the outcome groups start to differ, and what do the Moodle courses look like? | about 10 seconds |
| [Sessions and Dedication Time](notebooks/Educational_Data_Log_Analysis_Sessions_and_Dedication_Time.ipynb) | How are sessions rebuilt in SQL, how much does the session cut matter, do weekend learners do worse, and what do silences and streaks of days say in OULAD? | about 10 seconds |
| [Engagement Measures and Segments](notebooks/Educational_Data_Log_Analysis_Engagement_Measures_and_Segments.ipynb) | Which measures at week 8 order the outcomes, do segments pick better call lists than click quartiles, and does late work predict failure at the same mark? | about 10 seconds |
| [Cohorts, Retention and Drop-off](notebooks/Educational_Data_Log_Analysis_Cohorts_Retention_and_Drop_Off.ipynb) | Do late starters keep the habit, where does the assignment funnel leak, how long is the silence before a withdrawal, and how do OULAD and Moodle differ? | about 10 seconds |
| [Early Warning](notebooks/Educational_Data_Log_Analysis_Early_Warning.ipynb) | Which week's clicks say most, how much does a model add on later runs, how good is its list of calls, and how early does it work? | about 15 seconds, thirteen weekly refits |
| [Scoring the Example Learners](notebooks/Educational_Data_Log_Analysis_Scoring_the_Example_Learners.ipynb) | What scores do six example trails get, what pushes each score, which single change moves it most, and when would each learner first be flagged? | about 15 seconds |
| [What DuckDB 1.3 Changes](notebooks/Educational_Data_Log_Analysis_What_DuckDB_1_3_Changes.ipynb) | Is the warehouse faster or leaner on DuckDB 1.3, can the load count broken rows, can a weekly early warning score live entirely in SQL, and when and why does the weekly list call each learner? | about 25 seconds, twenty weekly refits |

### SQL in the notebooks

| Notebook | Techniques |
|---|---|
| Building the Warehouse | `read_csv` with a missing value marker and a glob, star schema views, `ROLLUP`, `QUALIFY` on a window count, data quality rules as `ANTI JOIN` counts with an `error()` assertion, catalog queries on `duckdb_columns()` and `duckdb_views()` |
| Exploratory Data Analysis | `ROLLUP` with `GROUPING()`, `GROUPING SETS`, `UNPIVOT`, `PIVOT`, `quantile_cont` beside `approx_quantile`, `FILTER` clauses, window shares |
| Sessions and Dedication Time | gaps and islands with `LAG` and a running `SUM`, DuckDB variables, `EXPLAIN`, a `CROSS JOIN` of gaps with session cuts, `NTILE`, `PIVOT` with an explicit `IN` list, islands of days with `ROW_NUMBER` and `LEAD` |
| Engagement Measures and Segments | a CTE chain for the measures, `PERCENT_RANK`, `NTILE`, `UNPIVOT` with `COLUMNS(* EXCLUDE ...)`, rule based segments in `CASE`, `ROLLUP`, `GROUPING SETS`, `QUALIFY` with `ROW_NUMBER` |
| Cohorts, Retention and Drop-off | a weekly cohort retention matrix with `PIVOT`, drop-off rates with `LAG`, a funnel with `FIRST_VALUE` and `LAG` over a named window, `ASOF LEFT JOIN`, gaps and islands on silent weeks, `UNION ALL BY NAME`, `regr_slope` |
| Early Warning | a Mann Whitney AUC from `RANK` with a tie correction, a parameterised feature query, scores registered back into DuckDB, `NTILE(10)` lift with running sums, calibration bands |
| Scoring the Example Learners | the feature query mirrored on registered example tables, percentiles against the real run through correlated subqueries |
| What DuckDB 1.3 Changes | `TRY` (1.3), Python style lambdas in `list_transform` and `list_reduce` with a starting value (1.3), list slices for weekly trajectories, one `MAP` per scorecard measure read with subscripts that return the value (1.2), prefix aliases (1.2), `COLUMNS` with a lambda and `UNPACK` (1.3), `UNPIVOT` and `PIVOT` of the scorecard, `UNION ALL BY NAME`, `list_position` for the first flag, `duckdb_external_file_cache()` (1.3), the benchmark read with `read_csv` |

## Quickstart

```bash
make setup       # uv sync --locked into .venv
make notebooks   # rerun every notebook in place, the warehouse notebook first, and keep the outputs
make check       # ruff, then execute every notebook without saving
```

The data is committed, so nothing is downloaded and every notebook runs offline. The later notebooks read `data/processed/warehouse.duckdb`, so run `make notebooks` or the warehouse notebook once before opening any other notebook alone. `uv run --with jupyterlab jupyter lab` opens the notebooks without adding jupyterlab to the project. `make help` lists every target.

## Project structure

```text
Educational-Data-Log-Analysis/
├── data/
│   ├── oulad_courses.csv                      8 course runs
│   ├── oulad_assessments.csv                  57 assessments
│   ├── oulad_vle.csv                          1,116 activity sites
│   ├── oulad_student_info.csv                 6,216 enrolments with final results
│   ├── oulad_student_registration.csv         6,216 registration and unregistration days
│   ├── oulad_student_assessment.csv           26,261 submissions
│   ├── oulad_student_vle_AAA_2013J.csv.gz     daily clicks, one file per course run
│   ├── oulad_student_vle_AAA_2014J.csv.gz
│   ├── oulad_student_vle_EEE_2013J.csv.gz
│   ├── oulad_student_vle_EEE_2014B.csv.gz
│   ├── oulad_student_vle_EEE_2014J.csv.gz
│   ├── oulad_student_vle_GGG_2013J.csv.gz
│   ├── oulad_student_vle_GGG_2014B.csv.gz
│   ├── oulad_student_vle_GGG_2014J.csv.gz
│   ├── unistudium_moodle_logs.csv.gz          208,109 Moodle log rows as published
│   └── duckdb_version_benchmark.csv           timings under DuckDB 1.1.1, 1.2.2 and 1.3.0
├── notebooks/
│   ├── Educational_Data_Log_Analysis_Building_the_Warehouse.ipynb
│   ├── Educational_Data_Log_Analysis_Exploratory_Data_Analysis_(EDA).ipynb
│   ├── Educational_Data_Log_Analysis_Sessions_and_Dedication_Time.ipynb
│   ├── Educational_Data_Log_Analysis_Engagement_Measures_and_Segments.ipynb
│   ├── Educational_Data_Log_Analysis_Cohorts_Retention_and_Drop_Off.ipynb
│   ├── Educational_Data_Log_Analysis_Early_Warning.ipynb
│   ├── Educational_Data_Log_Analysis_Scoring_the_Example_Learners.ipynb
│   └── Educational_Data_Log_Analysis_What_DuckDB_1_3_Changes.ipynb
├── .gitattributes
├── .gitignore
├── .pre-commit-config.yaml
├── DATA_SOURCES.md
├── Makefile
├── README.md
├── pyproject.toml
└── uv.lock
```

`data/processed/` holds the warehouse written by the first notebook and is ignored by git, and `data/raw/` is kept free for a fresh download of the published files.

## Tech stack

| Part | Choice |
|---|---|
| Language | Python 3.13 |
| Environment | uv with `uv.lock`, `package = false`, packages as of May 30, 2025 |
| Warehouse and queries | DuckDB 1.3, SQL in every notebook |
| Data frames | pandas, only to hand query results to the plots and the model |
| Model and metrics | scikit-learn logistic regression with a standard scaler, ROC AUC and ROC curves, and a naive Bayes scorecard written in SQL |
| Plots | seaborn on matplotlib |
| Notebook execution | Jupyter through nbclient and ipykernel |
| Lint and format | ruff, pre-commit |

## What to do with this

These recommendations follow from the numbers above, for runs like the ones in the data.

1. Make a first call list in week 2 or 3 from activity alone. One week of clicks already ranks learners with an AUC of 0.681 on the test runs. Learners who have not started or who first click after the start keep the habit least, and two in three learners who had not started by week 8 went on to fail, so an early call is the first chance to reach those learners.
2. Make the main list just after the first assignment is due. Missing work is the strongest feature in the model, and the model pulls clearly ahead of a click ranking from week 5 on (0.764 against 0.713 at week 8). At 22.5% of learners called, two calls in three reach someone who will not pass. The SQL scorecard makes the same list every week inside the warehouse, with the same 81.9% precision in its top tenth at week 8, so the weekly list no longer waits on a model fitted in Python.
3. Let the module calendar set the topic of each call. The main reason on the weekly list turns to missing work from week 3 in AAA, week 5 in EEE and week 9 in GGG, and before that the call is about starting and coming back.
4. Act on two silent weeks, without waiting for the record. The median silence before a recorded withdrawal is 10 days, and 43.7% of withdrawing learners with clicks were silent for two weeks or more first. Each silent week at week 8 costs about 8 to 16 points of pass rate. A weekly list of a tenth of each run reaches only 43.5% of withdrawals before the learner leaves, so the silence rule stays beside the list.
5. Treat a late first assignment as a warning even when the mark is good. Among learners scoring 80 or more, 67.1% of late submitters passed against 87.6% of those two days early or more.
6. In course design, look first at the first assignment and the first eight weeks. The first assignment loses 22.0% of EEE and 19.4% of GGG enrolments. GGG has nothing due before week 8 and 28.1% to 29.9% of its learners gone quiet at the snapshot, so an early, light first task is worth testing there. Until week 9 every GGG call on the weekly list can only be about activity, which is a second reason for an earlier checkpoint.
7. Ignore when learners work. Weekend learners stay as often as others at the same level of activity, so a weekend flag would add calls and no information.

The limits matter as much as the numbers. Everything comes from three modules of one distance learning university in 2013 and 2014 and four courses of one Italian university, and nothing here covers learners in Kenya, mobile only learners or face to face teaching. The model's scores rank well and run too high for AAA, so a per module cutoff is needed before the probabilities are quoted to anyone. Silence rules from OULAD misfire on blended Moodle courses, where a quiet week can be a week of lectures. And the data shows who is at risk while saying nothing about whether a call helps. Whether outreach changes outcomes needs a trial with a randomly chosen group that is not called.

## Limitations and next steps

Dedication time is a lower bound that moves by a factor of more than four with the session cut, so hours should always be quoted with the cut. OULAD records only daily click counts, so sessions and time of day come from Moodle, which has no outcomes, and the two sources cannot be joined at the learner level.

The early warning model is trained on five runs and tested on three. Every comparison in the notebooks uses the same split, and a second year of later runs would give a firmer test. A model per module, or per module cutoffs chosen on the training runs, is the next step for the calibration gap in AAA.

The DuckDB timings come from one laptop and three rounds, and most queries take well under a second, so differences of a few hundredths are within the noise of a rerun, while the load time and the memory differences are large and repeat in every round. The SQL scorecard treats its five measures as independent, which pushes the scores of learners with several warning bands towards 0 or 1, so its scores are a ranking in the same way as the regression's.

The segments and the model use only activity and assessments, never the learner's background, so no learner is picked for a postcode or an age band. The early warning notebook checks the flags by module. A check by deprivation band and disability on a larger test set is the next fairness check to add.
