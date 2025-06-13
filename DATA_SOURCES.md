# Data sources

## Open University Learning Analytics Dataset (`oulad_*.csv`, `oulad_student_vle_*.csv.gz`)

| | |
|---|---|
| Files | `data/oulad_courses.csv` (8 rows, 223 bytes), `data/oulad_assessments.csv` (57 rows, 2,267 bytes), `data/oulad_vle.csv` (1,116 rows, 46,893 bytes), `data/oulad_student_info.csv` (6,216 rows, 654,059 bytes), `data/oulad_student_registration.csv` (6,216 rows, 208,312 bytes), `data/oulad_student_assessment.csv` (26,261 rows, 836,080 bytes) and eight gzipped click files `data/oulad_student_vle_<module>_<presentation>.csv.gz` (1,698,904 rows in all, 445 KB to 1.5 MB each), committed |
| Source | [UCI Machine Learning Repository, dataset 349](https://archive.ics.uci.edu/dataset/349), the zip of the seven published tables and `OULAD.names` |
| What it is | Anonymised enrolments, learner attributes, final results, assessment deadlines and submissions, and daily click counts per learner and activity site, for 22 presentations of seven distance learning modules of the Open University in the UK in 2013 and 2014 |
| Terms | Creative Commons Attribution 4.0 International (CC BY 4.0), as stated on the UCI page |
| Citation | Kuzilek, J., Hlosta, M. and Zdrahal, Z. (2017). Open University Learning Analytics dataset. Scientific Data 4, 170171. https://doi.org/10.1038/sdata.2017.171 |
| Accessed | September 24, 2024, the zip downloaded and its checksum recorded. Licence read again on September 26, 2024 |
| SHA 256 of the published zip | `f2ed1902616c1fe8d2824d872c0b7d2d72be435bf0124d077044fe4be2c6d3e4` |
| SHA 256 of the published tables | `courses.csv` `4f16eee7454b15e109b0a21a0e43be820e6846ed6f9301bb7feb5ab5ad737a75`, `assessments.csv` `9ce92381e4a0ac457f8e251b2eb2c179ed51e023ab30d1d671a0268bd62316ba`, `vle.csv` `d7a146497edd0e47ef536144b58796c07b554002d3753e848b8e4cd8a56f4c38`, `studentInfo.csv` `815fbc3e2de29f79900bc63f0345a35db62c9146afaa1d86e7107b8b3beffc60`, `studentRegistration.csv` `bbc87a0de1fe2a9ec6decce1ca6c1a02cf17b54ad3bdcc673fc6413b41c61d47`, `studentAssessment.csv` `b1839e17618a5de36b6d189a242d3123f7939a56c8c9ccef0c17b9199c614a6b`, `studentVle.csv` `52668253d876c5becbcb72185977152700cecab2942aca807fecc3dd54b937f0` |

### Why a subset, and how it was drawn

The published click table, `studentVle.csv`, is 453,836,331 bytes with 10,655,280 rows, far over the 2 MB limit that the pre-commit hook sets for a committed file. Sampling learners at random would break the weekly cohort, retention and funnel analyses, which need every learner of a course run. The subset therefore keeps whole course runs. It holds every presentation of three modules, AAA (2013J and 2014J), EEE (2013J, 2014B and 2014J) and GGG (2013J, 2014B and 2014J), which is 8 of the 22 runs, 6,216 of the 32,593 enrolments and 1,698,904 of the click rows. The three modules were chosen because the set covers a social science module with five assignments (AAA), a science module with high withdrawal (EEE) and a social science module with high failure and no assessment before week 8 (GGG), and because each one's click files fit under 2 MB once gzipped. Every module has runs that started in 2013 and runs that started in October 2014, so the early warning notebook can train on the earlier runs and test on the later ones.

The subset changes the published files in three ways only.

1. Rows of the other four modules are dropped from every table. `studentAssessment.csv` has no module column and keeps the rows whose `id_assessment` belongs to an assessment of AAA, EEE or GGG.
2. Line endings are converted from CRLF to LF. Every field, quote and missing value marker (`?`) is kept as published, and the rows stay in the published order.
3. The click rows are split into one file per course run and gzipped with a fixed header (no file name, time stamp 0), so a rebuild gives the same bytes.

The script below rebuilds the committed files from the published zip unpacked into `data/raw/`, which git ignores, and prints each file's checksum to compare with the table that follows.

```python
import csv, gzip, io, os

RAW, OUT, MODULES = "data/raw", "data", {"AAA", "EEE", "GGG"}


def lines(name):
    with open(os.path.join(RAW, name), newline="") as f:
        for line in f:
            yield line.rstrip("\r\n") + "\n"


def field(line, i):
    return next(csv.reader([line]))[i]


def subset(name, column):
    rows = lines(name)
    header = next(rows)
    return [header] + [row for row in rows if field(row, column) in MODULES]


def write(name, rows, gzipped=False):
    data = "".join(rows).encode()
    if gzipped:
        buffer = io.BytesIO()
        with gzip.GzipFile(filename="", mode="wb", fileobj=buffer, mtime=0, compresslevel=9) as g:
            g.write(data)
        data = buffer.getvalue()
    with open(os.path.join(OUT, name), "wb") as f:
        f.write(data)


write("oulad_courses.csv", subset("courses.csv", 0))
assessments = subset("assessments.csv", 0)
write("oulad_assessments.csv", assessments)
ids = {field(row, 2) for row in assessments[1:]}
write("oulad_vle.csv", subset("vle.csv", 1))
write("oulad_student_info.csv", subset("studentInfo.csv", 0))
write("oulad_student_registration.csv", subset("studentRegistration.csv", 0))
rows = lines("studentAssessment.csv")
header = next(rows)
write("oulad_student_assessment.csv", [header] + [row for row in rows if field(row, 0) in ids])
runs = {}
rows = lines("studentVle.csv")
header = next(rows)
for row in rows:
    if row[1:4] in MODULES:
        runs.setdefault((row[1:4], row[7:12]), []).append(row)
for (module, presentation), run_rows in sorted(runs.items()):
    write(f"oulad_student_vle_{module}_{presentation}.csv.gz", [header] + run_rows, gzipped=True)
write("unistudium_moodle_logs.csv.gz", list(lines("unistudium_moodle_logs.csv")), gzipped=True)
```

### SHA 256 of the committed files

| File | Rows | Bytes | SHA 256 |
|---|---|---|---|
| `oulad_courses.csv` | 8 | 223 | `b2813ab4489723a3cf5e0588733611d28fd330638d0aa8596e85d6bc16cf5a66` |
| `oulad_assessments.csv` | 57 | 2,267 | `1243c75f4c2eb22fe6ea5334200170b10eb64113db30ae5f75dbf0ffb1bd79a2` |
| `oulad_vle.csv` | 1,116 | 46,893 | `50bed1af9a269ff452ef1207aa4cf990d0e448b36a318e9a102c0abb32081b05` |
| `oulad_student_info.csv` | 6,216 | 654,059 | `56d05021cd9dbd730516308aa2c808e969e822bd9497b7982c0060cac3732d09` |
| `oulad_student_registration.csv` | 6,216 | 208,312 | `2381f727c46c55869d661a5e3c47e833330a28ebc19acb71ebc0282296a066d0` |
| `oulad_student_assessment.csv` | 26,261 | 836,080 | `1ab5208acb2872a830905966de39f6cc1a4807f18a1af22ee8ffc2d3d42b4bc4` |
| `oulad_student_vle_AAA_2013J.csv.gz` | 180,982 | 733,821 | `58faeaff58d913ee9de97072e4fa67ea0e205fdc344ac4b12db6c5346e069ae7` |
| `oulad_student_vle_AAA_2014J.csv.gz` | 169,316 | 666,054 | `f9fbddcedb7fe9be74c0ff064a23c3daa9d3aeb30e2a213cc0726cc29691be24` |
| `oulad_student_vle_EEE_2013J.csv.gz` | 356,262 | 1,379,844 | `0edd29a5bfdd656c4c2f8183ff730603aedf7016b8aa51f1c44e7f7a52159885` |
| `oulad_student_vle_EEE_2014B.csv.gz` | 202,224 | 793,338 | `e4881097bc992c331830016c4e11bd7f0b6fdefb2f0bad0c40b4af939d4fc758` |
| `oulad_student_vle_EEE_2014J.csv.gz` | 402,947 | 1,521,964 | `27ed89e65e242170a60e1727d5502dd0eb0343bc57d0dcef75471712cb6d439a` |
| `oulad_student_vle_GGG_2013J.csv.gz` | 145,995 | 545,652 | `33e77f3fc1769723c891f562f977445c26433b919700db176bd76023046e49a6` |
| `oulad_student_vle_GGG_2014B.csv.gz` | 123,319 | 457,998 | `93ecc30d4e4ce70f8b2ebacf5eb79f3872a71de86a24e1188fda97065745f324` |
| `oulad_student_vle_GGG_2014J.csv.gz` | 117,859 | 447,307 | `136b865a77284862c3da3b921f5a0b8b43a149b85c1e1c1ad4c07f53f3975b1d` |
| `unistudium_moodle_logs.csv.gz` | 208,109 | 985,785 | `de4c2a424cf0262ac6d90d6be19b3d32f557ceb2a29683007afd656eac3160f6` |

### Columns

The warehouse notebook reads each file with `?` as the missing value marker and renames a few columns.

| File | Published column | Name in the warehouse | Meaning |
|---|---|---|---|
| `oulad_courses.csv` | `module_presentation_length` | `length_days` | length of the course run in days |
| all OULAD files | `code_module`, `code_presentation` | `module`, `presentation`, joined as `course_run` | a module such as `EEE` and a presentation such as `2014J`, the year and B for a February start or J for an October start |
| `oulad_assessments.csv` | `date` | `due_day` | deadline in days from the start of the run, empty for the two AAA exams |
| `oulad_assessments.csv` | `assessment_type` | same | `TMA` (tutor marked), `CMA` (computer marked) or `Exam` |
| `oulad_vle.csv` | `activity_type` | same | the kind of page or tool a site is, such as `oucontent`, `forumng`, `quiz` or `ouwiki` |
| `oulad_student_info.csv` | `final_result` | `final_result`, grouped as `outcome` | Pass or Distinction (passed), Fail (failed) or Withdrawn (withdrew) |
| `oulad_student_info.csv` | `imd_band`, `age_band`, `highest_education`, `disability`, `num_of_prev_attempts` | same, the last as `previous_attempts` | learner attributes, reported by group and never used as model inputs |
| `oulad_student_registration.csv` | `date_registration`, `date_unregistration` | `registered_day`, `unregistered_day` | days from the start of the run, negative before it |
| `oulad_student_assessment.csv` | `date_submitted`, `is_banked`, `score` | `submitted_day`, `is_banked`, `score` | day the work came in, 1 when a result was carried over from an earlier attempt, and the mark out of 100 |
| `oulad_student_vle_*.csv.gz` | `date`, `sum_click` | `day`, `clicks` | the day of the activity and the number of clicks on one site that day |

### Data audit

The counts come from the warehouse notebook.

| Check | Value |
|---|---|
| Course runs, enrolments, distinct learners | 8, 6,216, 6,096 |
| Learners enrolled in more than one run | 119 |
| Final results | 59.4% passed (12.8% with distinction), 22.2% failed, 18.3% withdrew |
| Click rows, clicks | 1,698,904 rows, 6,564,763 clicks |
| Click rows that repeat a learner, site and day | 21.42% of the 1,320,487 keys have two to ten rows, with different counts, summed in the warehouse |
| Click days | day minus 24 to day 269, with 5.75% of clicks before day 0 |
| Enrolments with no clicks | 430 |
| Click rows after the learner unregistered | 2,023 |
| Missing values | deprivation band for 147 enrolments, registration day for 2, score for 14 submissions, due day for 2 exams, unregistration day for 7 withdrawn learners |
| Blocking rules broken | 0 of 15 |

### What the data cannot show

OULAD is distance learning at one British university in 2013 and 2014, and the subset is three of its seven modules. Nothing here covers learners in Kenya or elsewhere in Africa, learners on mobile data whose clicks may be lost, or face to face teaching. Clicks are daily counts per site with no time of day, so sessions cannot be rebuilt from OULAD. None of the subset's runs has exam submissions recorded, so the analysis has the final result and no exam mark.

## Unistudium 2022 Moodle logs (`unistudium_moodle_logs.csv.gz`)

| | |
|---|---|
| Files | `data/unistudium_moodle_logs.csv.gz` (208,109 rows, 985,785 bytes), committed |
| Source | [Zenodo record 13763175](https://zenodo.org/records/13763175), the zip with `unistudium_students_group_moodle_logs_2022.csv` and a README |
| What it is | Moodle event logs of the students of four courses (A to D) on Unistudium, the University of Perugia's learning platform, over one term of blended teaching, with user ids replaced at random and course names removed |
| Terms | Creative Commons Attribution 4.0 International (CC BY 4.0), as stated on the Zenodo record |
| Citation | Franzoni, V., Biondi, G. and Milani, A. (2024). Unistudium 2022, students groups logs on moodle. Zenodo. https://doi.org/10.5281/zenodo.13763175 |
| Accessed | September 25, 2024, the zip downloaded and its checksum recorded. Licence read again on September 26, 2024 |
| SHA 256 of the published zip | `1b6abee439d669b4b101243e85cff5e778f11c22294385b8d84d5429b88863a1` |
| SHA 256 of the published CSV | `66bfe766f9e27865ad2092ea38607473b3fb6219084b9a255c4757750d38aa06` |

The published CSV is 8,184,288 bytes, so it is committed whole and gzipped with the same fixed header as the click files. The only other change is the line endings, from CRLF to LF. The script above writes it from a copy of the CSV saved as `data/raw/unistudium_moodle_logs.csv`.

### Columns

| Published column | Name in the warehouse | Meaning |
|---|---|---|
| `userId` | `learner_id` | a random key of the form `user915`, kept as the number |
| `moodleAction` | `action` | the short Moodle event name, such as `course_viewed` or `attempt_submitted` |
| `course` | `course` | the course label, A to D |
| `dateTime` | `occurred_at` | epoch seconds, read as a UTC timestamp |

### Data audit

| Check | Value |
|---|---|
| Rows read, rows kept | 208,109 read, 201,797 kept |
| Exact duplicate rows dropped | 6,312 (3.0%), of which 4,988 in course A |
| Learners | 1,234 (503 in A, 142 in B, 384 in C, 205 in D), none in more than one course |
| Actions | 45 distinct, with `course_module_viewed` and `course_viewed` the most common |
| Time span | 90 days per course, read as October to December 1977 |
| Outcomes | none |

The README of the record says the logs cover one term from September to December, and the timestamps read as the last quarter of 1977. The dates were shifted during anonymisation. The notebooks use time since each course's first event, the hour of day in UTC and the weekday, and treat the hour and weekday as patterns. The record has no final results, so Moodle stands in for sessions and timing and never for outcomes.

## DuckDB version benchmark (`duckdb_version_benchmark.csv`)

| | |
|---|---|
| Files | `data/duckdb_version_benchmark.csv` (54 rows, 2,286 bytes), committed |
| Source | measured for this project on June 12, 2025, on a 10 core Apple silicon laptop |
| What it is | the time and peak memory of the warehouse load and of five of the heaviest queries under DuckDB 1.1.1, 1.2.2 and 1.3.0, read by the notebook on what DuckDB 1.3 changes |
| Terms | measurements made for this project, with no third party terms |

Each DuckDB version was installed alone in a fresh virtual environment beside Python 3.13.3, so the only thing that differs between the runs is DuckDB. The SQL is read from the notebooks themselves, the load from the warehouse notebook, the session query from the sessions notebook and the week 8 feature query from the early warning notebook, so the benchmark times exactly what the notebooks run. DuckDB used its default of one thread per core.

* The load step rebuilds `warehouse.duckdb` from the committed CSV files five times in one process, with a `CHECKPOINT` at the end of each build, and records the median time, the growth of the process's peak resident memory over the five builds and the size of the file.
* Each query step opens the file built by the same version read only, runs the query once to record the growth of peak resident memory, then runs it seven more times and records the median time.
* Every step runs in a new process. The three versions take turns at each step, and the whole set ran three times, so each version and step has three rows. The notebook takes the median over the rounds.

```python
import json, os, re, resource, statistics, sys, time
from pathlib import Path

import duckdb

PROJECT, WORK, STEP = Path(sys.argv[1]).resolve(), Path(sys.argv[2]).resolve(), sys.argv[3]
NB = PROJECT / "notebooks"


def cells(name):
    nb = json.loads((NB / f"Educational_Data_Log_Analysis_{name}.ipynb").read_text())
    return ["".join(c["source"]) for c in nb["cells"] if c["cell_type"] == "code"]


def string_constant(text, name):
    for source in text:
        m = re.search(name + r' = """(.*?)"""', source, re.S)
        if m:
            return m.group(1)
    raise KeyError(name)


def executed_sql(source):
    return re.search(r'con\.execute\("""(.*?)"""\)', source, re.S).group(1)


warehouse = cells("Building_the_Warehouse")
LOAD = [
    executed_sql(next(s for s in warehouse if marker in s))
    for marker in ("CREATE TABLE courses AS", "CREATE TABLE moodle_raw AS",
                   "CREATE VIEW dim_course_run AS", "CREATE VIEW quality_checks AS")
]
SESSION_SQL = string_constant(cells("Sessions_and_Dedication_Time"), "SESSION_SQL")
early = cells("Early_Warning")
LABELLED = executed_sql(next(s for s in early if "CREATE TEMP VIEW labelled" in s))
FEATURE_SQL = string_constant(early, "FEATURE_SQL")
QUERIES = {
    "repeated click keys": """
        SELECT copies, count(*) FROM (
            SELECT module, presentation, id_student, id_site, day, count(*) AS copies
            FROM student_vle GROUP BY ALL) GROUP BY copies""",
    "dense learner week fact": "SELECT count(*), sum(clicks), sum(active::INTEGER) FROM fact_learner_week",
    "quality rules": "SELECT * FROM quality_checks",
    "Moodle sessions": f"SELECT count(DISTINCT (learner_id, course, session_no)) FROM ({SESSION_SQL})",
    "week 8 features": FEATURE_SQL,
}


def peak_mb():
    return resource.getrusage(resource.RUSAGE_SELF).ru_maxrss / 2**20


os.chdir(NB)
db = WORK / f"warehouse_{duckdb.__version__}.duckdb"
if STEP == "build":
    before, times = peak_mb(), []
    for _ in range(5):
        db.unlink(missing_ok=True)
        con = duckdb.connect(str(db))
        con.execute("SET enable_progress_bar = false")
        start = time.perf_counter()
        for sql in LOAD:
            con.execute(sql)
        con.execute("CHECKPOINT")
        times.append(time.perf_counter() - start)
        con.close()
    row = {"step": "load and checkpoint", "seconds": statistics.median(times),
           "peak_mb": peak_mb() - before, "file_mb": db.stat().st_size / 1e6}
else:
    name = sys.argv[4]
    con = duckdb.connect(str(db), read_only=True)
    con.execute("SET enable_progress_bar = false")
    con.execute(LABELLED)
    con.execute("SET VARIABLE week = 8")
    con.execute("SET VARIABLE session_gap = INTERVAL 30 MINUTE")
    before = peak_mb()
    con.sql(QUERIES[name]).fetchall()
    peak, times = peak_mb() - before, []
    for _ in range(7):
        start = time.perf_counter()
        con.sql(QUERIES[name]).fetchall()
        times.append(time.perf_counter() - start)
    row = {"step": name, "seconds": statistics.median(times), "peak_mb": peak}
print(json.dumps({"version": duckdb.__version__, **row}))
```

### Columns

| Column | Meaning |
|---|---|
| `round` | 1 to 3, the pass over all versions and steps |
| `duckdb_version` | `1.1.1`, `1.2.2` or `1.3.0` |
| `step` | `load and checkpoint`, `repeated click keys`, `dense learner week fact`, `quality rules`, `Moodle sessions` or `week 8 features` |
| `median_seconds` | median wall clock time of the step |
| `peak_memory_mb` | growth of the process's peak resident memory during the step, in MB of 2^20 bytes |
| `warehouse_file_mb` | size of the warehouse file after the load, in MB of 10^6 bytes, empty for the query steps |

Timings depend on the machine. The ratios between versions are the useful part, and a rerun on other hardware should be compared as ratios.

## Looked at and not used

* The full OULAD click table. Committing it would take about 35 MB of gzipped files, and the eight runs kept here are enough for every question in the notebooks.
* The Moodle extracts of a 10 Academy training program, used in the first version of this repository in 2020. The extracts come with no public licence, so the files are removed and nothing in the notebooks depends on the data.
