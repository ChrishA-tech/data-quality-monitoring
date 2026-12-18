# Data Quality Monitoring and Root Cause Dashboard
Python + SQL checks (missing values, duplicates, IQR outliers, PSI drift) on a synthetic orders feed, logged to an auditable `dq_log` table, scheduled as an Airflow DAG in Docker with retries, and exported as a star schema for a Power BI report with a Pareto view of failure causes.
- Data is synthetic, with injected problems (nulls concentrated in the `store` channel, duplicates, outliers, a shifted second batch).
- `docker-compose.yml` is an untested template; `powerbi/DAX_AND_MODEL.md` says how the report is built (the .pbix is not included).
Run: `pip install pandas numpy pytest; python src/gen_data.py; python src/run_checks.py; python src/star.py; pytest`

## Data source and retrieval
There is no live data source. Both batches are synthetic and committed under
`data/` (`batch_ref.csv` and the drifted `batch_new.csv`, 50,000 generated rows
each plus about 1% duplicated rows). `src/gen_data.py` regenerates them
deterministically (seeds 1 and 2) with injected problems: missing customer ids
and countries, missing amounts concentrated in the store channel, amount
outliers scaled by 40, duplicates, and a shifted amount distribution in the
second batch. Nothing is fetched over the network, so the checks are validated
against known injected faults, not against a real feed.

## Error handling
- Each check in `src/dq.py` reports instead of raising: missing rate per
  column, duplicate `order_id` count, IQR outlier count on `amount`
  (k = 3), and PSI drift on `amount` between the two batches.
- `run()` applies fixed thresholds (missing rate above 1%, any duplicate, any
  outlier, PSI above 0.2) and appends every result, pass or fail, to the
  `dq_log` table in `data/dq.sqlite` with a run id, so failures stay auditable.
- `root_cause()` attributes nulls by lift: the share of nulls in a dimension
  value divided by that value's share of all rows, which is how the store
  channel is identified.
- The Airflow DAG (`dags/dq_dag.py`) retries each task twice with a 5 minute
  delay. Note that `src/run_checks.py` deletes the previous `dq.sqlite` before
  running, so the log holds one run unless that line is removed.

## Error analysis and limitations
- The checks detect and log; they do not block, quarantine or repair rows, and
  no alert is sent. A failing check is visible only in `dq_log` and the
  printed table.
- Drift is measured on `amount` only, and PSI uses quantile bins from the
  reference batch with no guard for a constant or empty column.
- Thresholds are hard-coded in `run()`; the outlier check fails on a single
  outlier, which suits the injected-fault setup but would be noisy on a real
  feed.
- `docker-compose.yml` is an untested template and the Power BI `.pbix` file is
  not included; `powerbi/DAX_AND_MODEL.md` documents how the report is built
  from the exported star schema.

## How to run and test
```bash
pip install pandas numpy pytest
python src/gen_data.py     # regenerate the synthetic batches
python src/run_checks.py   # checks, dq_log and root-cause table
python src/star.py         # star schema export for Power BI
pytest -q                  # 4 unit tests on tiny in-code fixtures
```
The test fixtures are small hand-built frames in `tests/test_dq.py`; they are
test inputs only, not project data.
