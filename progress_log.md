## Step 0: The big picture
- Done: Learned what dbt is and where it fits
- Decisions: Use dbt Core with DuckDB
- Files created/changed: None
- Problems solved: Too many terms at once, so we focused on four
- Concepts learned: A model is a saved select. Jinja {{ }} is filled in
  by dbt. ref() points to another model. The DAG is the build order,
  worked out automatically.
- Next step: Step 1, setup

## Step 1: Setup 
- Done: Installed dbt, set up Git and GitHub, connected dbt to
  DuckDB. dbt debug passes.
- Decisions: Stay on dbt Core v1 (1.12.8). Keep profiles.yml in the
  repo because it has no password. Download fresh crash CSVs in Step 5.
- Files created/changed: .gitignore, dbt_project.yml, profiles.yml
- Problems solved: Folder path has a space, so put quotes around it
- Concepts learned: A virtual environment keeps packages separate per
  project. dbt_project.yml describes the project. profiles.yml says how
  to reach the database. The profile name links them. dbt debug checks
  the setup and builds nothing.
- Next step: Step 2, run the jaffle_shop sample project

## Step 2: jaffle_shop sample project

**Done**
- Cloned dbt's jaffle_shop_duckdb sample and ran it: 28 of 28 steps passed (3 seeds, 5 models, 20 tests)
- Ran dbt seed, dbt run and dbt test separately (3, 5 and 20 steps)
- Deleted the database on purpose, read the errors, rebuilt with dbt build
- Switched the staging models from views to tables, then back

**Decisions**
- Reused the dbt-crashes venv (dbt-core 1.12.8, dbt-duckdb 1.12.0)
- Kept the sample in its own folder, outside dbt-crashes

**Files created/changed**
- New folder: jaffle_shop_duckdb (dbt's sample, not my own work)
- dbt_project.yml in the sample: changed, then restored

**Problems solved**
- "Table with name raw_customers does not exist": the seeds weren't loaded. dbt build fixed it.

**Concepts learned**
- Seed: a CSV in the project that dbt loads as a table
- dbt build: seeds, models and tests in dependency order. A failed test stops the models that depend on it.
- ERROR means dbt tried and failed. SKIP means it didn't try, because something upstream failed.
- Materialization: whether a model is saved as a view or a table, set in dbt_project.yml
- models/ is what I write. target/ is what dbt generates.

**Next step**
- Step 3: write my own models, source(), staging and marts, lineage graph

## Step 3: Models, ref() and the DAG (2026-12-30)
- Done: Declared a source, wrote a staging model and a mart, tried an
  ephemeral model, generated the docs site and read the lineage graph
- Decisions: Practised in the jaffle_shop sample, so the public repo
  stays clean until the crash data in Step 5
- Files created/changed (in jaffle_shop_duckdb): load_reviews.py,
  models/staging/sources.yml, models/staging/stg_reviews.sql,
  models/customer_reviews.sql
- Problems solved: "No module named duckdb" (venv was not on).
  "Source not found" (sources.yml was saved incorrectly)
- Concepts learned: source() is for tables dbt did not create, ref() is
  for models and seeds. Staging cleans, marts join and summarise. Views
  save a query, tables save rows, ephemeral models are pasted in as a
  CTE. Lineage shows what a problem affects. dbt builds a new table
  under a temp name, then swaps it in.
- Explained but not built yet: incremental models
- Next step: Step 4, tests and documentation

## Step 4: Tests and documentation (2026-12-31)
- Done: Added all four built-in tests, broke one on purpose and read the
  failure, wrote my own SQL test, added descriptions and viewed them in
  the docs site. Final build: PASS=9
- Decisions: Kept practising in the jaffle_shop sample, so the public
  repo stays clean until the crash data in Step 5
- Files created/changed (in jaffle_shop_duckdb): load_reviews.py,
  models/staging/reviews.yml, models/customer_reviews.yml,
  tests/assert_all_reviews_counted.sql
- Problems solved: relationships test pointed at its own table, so it
  would always pass. coalesce needed a 0 as its second value
- Concepts learned: A test is a query that looks for bad rows, and no
  rows means a pass. dbt run doesn't check the data, dbt build does.
  If a staging test fails, the marts after it are skipped and keep their
  old data. relationships catches rows an inner join would silently
  drop. A singular test is my own SQL in the tests/ folder
- Next step: Step 5, my own project on the crash data