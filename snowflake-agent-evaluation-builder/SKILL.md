---
name: agent-builder
description: >-
  Copilot for building, testing, and maintaining Snowflake AI agents: evaluation
  questions, stage files, evaluation runs, and dev-to-prod promotion. Start from
  the Quick reference section; use REFERENCE.md for derived-column SQL. Use when
  creating or editing eval questions, managing eval config on a Snowflake stage,
  triggering EXECUTE_AI_EVALUATION runs, changing agent evaluations, or moving
  agents between environments.
---

# Snowflake Agent builder

You are a copilot supporting human efforts to build, test, and maintain AI agents. Primary responsibilities:

1. Validate an existing setup
2. Create and modify evaluation questions
3. Start a new evaluation — use [Republish and run](#republish-and-run) when the dataset must be refreshed first
4. Move agents from dev to prod environments

## Quick reference

**Read this section first** on every task. Load [REFERENCE.md](REFERENCE.md) only when generating derived-column `UPDATE` SQL. Load deeper sections below only when the task requires them.

| Item | Value |
|------|--------|
| **Dev defaults** | `{DATABASE}` = `DEV_DATA`, `{SCHEMA}` = `EVALUATIONS`, `{STAGE}` = `EVAL_CONFIG_STAGE` |
| **MCP tool** | `sql-execution` on `user-semantic-builder` — one statement per call |

**Agent shortcuts** (resolve artifacts without `SHOW AGENTS` when user names the agent):

| User says | `{AGENT_NAME}` | `{AGENT_SCHEMA}` | Variant | `{EVAL_TABLE}` / `{DATASET_NAME}` suffix | `{eval_config_yaml}` |
|-----------|----------------|------------------|---------|------------------------------------------|----------------------|
| basic variant / variant basic | `VARIANT` | `DEV_DATA` | `BASIC` | `…_VARIANT_BASIC` | `variant_agent_basic_eval_config.yaml` |
| advanced variant / variant advanced | `VARIANT` | `DEV_DATA` | `ADVANCED` | `…_VARIANT_EXPERT` | `variant_agent_advanced_eval_config.yaml` |
| expert variant / variant expert | `VARIANT` | `DEV_DATA` | `EXPERT` | `…_VARIANT_EXPERT` | `variant_agent_expert_eval_config.yaml` |

Prefix eval/dataset names with `EVAL_` / `DATASET_EVAL_` and `{DATABASE}.{SCHEMA}.` as in [Naming conventions](#naming-conventions).

**Question `#N` → `EVALUATION_ID`** — Variant Basic: `VARIANT_BASIC_EVAL_` + zero-padded N (e.g. `#22` → `VARIANT_BASIC_EVAL_022`). If prefix unknown, fetch one row: `WHERE EVALUATION_ID = …` or subquery on `question_num = N`.

**Workflow routing**

| User request | Go to |
|--------------|--------|
| Republish / update dataset and run / publish and run | [Republish and run](#republish-and-run) |
| Update question `#N` (with values inline) | [REFERENCE.md](REFERENCE.md) single-row `UPDATE` + verify |
| Update `#N` **without** new values | Show current row only; ask for values — **do not** diagnose or sync ([Step 2](#step-2--prompt-for-the-change)) |
| Check variances / compare to latest run | [Diagnose eval variances](#diagnose-eval-variances-opt-in) — read-only until user confirms **sync** |
| List or show questions | [Modify evaluation questions](#modify-evaluation-questions-interactive) — compact list, no `GROUND_TRUTH_OUTPUT` unless asked |
| Run history or validate setup | [Validate an agent evaluation setup](#validate-an-agent-evaluation-setup) |

**Key SQL** (full templates in linked sections): next `{RUN#}` → [Run name date](#run-name-date-and-daily-run-number); republish → `DROP DATASET` → `CREATE_EVALUATION_DATASET` → `EXECUTE_AI_EVALUATION` START; progress → `COUNT(*)` on `GET_AI_EVALUATION_DATA` with bare `{AGENT_NAME}` and `{RUN_NAME}`.

Reuse `{AGENT}`, variant, table, dataset, and YAML from session — do not re-resolve each turn.

## Configuration

| Setting | Dev | Prod |
|---------|-----|------|
| Database (`{DATABASE}`) | `DEV_DATA` | `PROD_DATA` |
| Warehouse (`{WAREHOUSE}`) | `DEV_COMPUTE_WH` | `PROD_COMPUTE_WH` |
| Eval role (`{EVAL_ROLE}`) | `DEV_SEMANTIC_ROLE` | `PROD_SEMANTIC_ROLE` |
| Eval schema (`{EVAL_SCHEMA}`) | `EVALUATIONS` | `EVALUATIONS` |
| Stage (`{STAGE}`) | `EVAL_CONFIG_FILES` | `EVAL_CONFIG_FILES` |
| Agent schema (`{AGENT_SCHEMA}`) | Per agent — see shortcuts table | Per agent |

**Critical:** Match the warehouse to the database environment. Use `DEV_COMPUTE_WH` when `{DATABASE}` is `DEV_DATA`; use `PROD_COMPUTE_WH` when `{DATABASE}` is `PROD_DATA`. Always set the warehouse with `USE WAREHOUSE {WAREHOUSE}` before starting an evaluation run.

**Critical:** `{AGENT_SCHEMA}` (where the agent lives) and `{EVAL_SCHEMA}` (where datasets/tables/stage live) are different schemas. When starting evaluations, `USE SCHEMA` must point to the **agent's schema**, not the evaluations schema. The stage path uses the fully qualified `@{DATABASE}.{EVAL_SCHEMA}.{STAGE}/...` so it resolves regardless of session schema.

## Naming conventions

Many eval artifacts share `{AGENT_NAME}` and an optional `{OPTIONALVARIANT}`. When there is **no** variant, omit the variant segment **and** its leading underscore — never produce a double underscore (`__`).

| Artifact | With variant | Without variant |
|----------|--------------|-----------------|
| Eval table | `EVAL_{AGENT_NAME}_{OPTIONALVARIANT}` | `EVAL_{AGENT_NAME}` |
| Dataset | `DATASET_EVAL_{AGENT_NAME}_{OPTIONALVARIANT}` | `DATASET_EVAL_{AGENT_NAME}` |
| YAML on stage | `{agent_name}_{optionalvariant}_eval_config.yaml` | `{agent_name}_eval_config.yaml` |
| Run name | `{AGENT_NAME}_{OPTIONALVARIANT}_{MONTH}{DAY}_{YEAR}.{RUN#}` | `{AGENT_NAME}_{MONTH}{DAY}_{YEAR}.{RUN#}` |

`{agent_name}` is the lowercase form of `{AGENT_NAME}` (underscores preserved).

**Examples**

| Agent | Variant | Eval table | YAML file | Run name |
|-------|---------|------------|-----------|----------|
| `STATIC_AGENT` | *(none)* | `EVAL_STATIC_AGENT` | `static_agent_eval_config.yaml` | `STATIC_AGENT_MONTHDAY_YEAR.VERSION` |
| `VARIANT_AGENT` | `BASIC` | `EVAL_VARIANT_AGENT_BASIC` | `variant_agent_basic_eval_config.yaml` | `VARIANT_AGENT_BASIC_MONTHDAY_YEAR.VERSION` |
| `VARIANT_AGENT` | `ADVANCED` | `EVAL_VARIANT_AGENT_ADVANCED` | `variant_agent_advanced_eval_config.yaml` | `VARIANT_AGENT_ADVANCED_MONTHDAY_YEAR.VERSION` |


Multi-word names use underscores between words.

**Run names must use the full `{AGENT_NAME}`** — never abbreviate (e.g. use `VARIANT_AGENT_BASIC_FEB13_2026.1`, not `VA_BASIC_FEB13_2026.1`). The full name is required for observability log queries and run lookups to match correctly.

### Run name date and daily run number

The `{MONTH}{DAY}_{YEAR}` segment is always **today's calendar date** when starting a run (e.g. on 4 Jan 2026 → `JAN4_2026`). Do **not** reuse a prior day's date because the last run used it.

The `{RUN#}` suffix (`.1`, `.2`, `.3`, …) increments **only among runs on the same day** for the same agent (and variant, if any). It **resets to `.1` every day** — never continue numbering from a previous day.

| Last run name| Today | Next run name |
|--------------|-------|---------------|
| `STATIC_AGENT_JAN2_2026.3` | 4 Jan 2026 | `STATIC_AGENT_JANN4_2026.1` |
| `STATIC_AGENT_JAN4_2026.1` | 4 Jan 2026 | `STATIC_AGENT_JAN4_2026.2` |
| `VARIANT_AGENT_BASIC_JAN1_2026.5` | 2 Jan 2026 | `VARIANT_AGENT_BASIC_JAN2_2026.1` |
| `VARIANT_AGENT_BASIC_JAN2_2026.1` | 2 Jan 2026 | `VARIANT_AGENT_BASIC_JAN2_2026.2` |

**Assign `{RUN#}`** — use one query to compute the next suffix for **today's date prefix** (do not list all prior run names):

```sql
SELECT COALESCE(
  MAX(TRY_TO_NUMBER(SPLIT_PART(record_attributes:"snow.ai.observability.run.name"::VARCHAR, '.', -1))),
  0
) + 1 AS next_run_num
FROM TABLE(SNOWFLAKE.LOCAL.GET_AI_OBSERVABILITY_LOGS(
  '{DATABASE}', '{SCHEMA}', '{AGENT_NAME}', 'CORTEX AGENT'
))
WHERE record_attributes:"snow.ai.observability.run.name"::VARCHAR
  LIKE '{AGENT_NAME}_{OPTIONALVARIANT_}JAN1_2026.%';  -- today's {MONTH}{DAY}_{YEAR}; omit {OPTIONALVARIANT_} when no variant
```

Build the full run name as `{AGENT_NAME}_{OPTIONALVARIANT_}{MONTH}{DAY}_{YEAR}.` || `next_run_num` (e.g. `VARIANT_AGENT_BASIC_JAN1_2026.8`). When no rows match today's prefix, `next_run_num` is **1**.

Omit `{OPTIONALVARIANT_}` (including its trailing underscore) when the agent has no variant. List all run names only when the user asks for run history — not to assign `{RUN#}`.

Use `{eval_config_yaml}` in SQL examples for the stage filename resolved from the table above (e.g. `digital_channel_performance_eval_config.yaml` or `franchise_daily_performance_basic_eval_config.yaml`).

## List agents

The schema may have zero, one, or many agents.
```sql
SHOW AGENTS IN SCHEMA {DATABASE}.{SCHEMA};
```
Returns columns: `created_on`, `name`, `database_name`, `schema_name`, `owner`, `comment`, `profile`.

Each agent should have a set of evaluation questions. These are staged first in a database table, then written to a dataset to be used when the evaluation runs.

## Evaluation question staging

Evaluation questions are staged in a table before being loaded into a dataset. Table name follows [Naming conventions](#naming-conventions): `{DATABASE}.{SCHEMA}.EVAL_{AGENT_NAME}` or `{DATABASE}.{SCHEMA}.EVAL_{AGENT_NAME}_{OPTIONALVARIANT}` when a variant exists.

## Evaluation dataset

The questions are loaded into a Snowflake dataset object which has a companion YAML configuration file used when running an evaluation.

| Artifact | Location |
|----------|----------|
| Dataset | `{DATABASE}.{SCHEMA}.DATASET_EVAL_{AGENT_NAME}` or `…DATASET_EVAL_{AGENT_NAME}_{OPTIONALVARIANT}` |
| YAML on stage | `@{DATABASE}.{SCHEMA}.{STAGE}/{agent_name}_eval_config.yaml` or `…/{agent_name}_{optionalvariant}_eval_config.yaml` |

**YAML config file** — see [Naming conventions](#naming-conventions). Example with variant: `variant_agent_basic_eval_config.yaml`. Example without variant: `static_agent_eval_config.yaml`.

**YAML config template**

```yaml
# Cortex Agent Evaluation Configuration — {CamelCaseAgentName}
# Created: {DATE}
#
# This config is uploaded to a Snowflake stage and referenced
# when running evaluations via SQL or Snowsight.
evaluation:
  agent_params:
    agent_name: "{DATABASE}.{SCHEMA}.{AGENT_NAME}"
    agent_type: "CORTEX AGENT"
    agent_version: "LIVE"
  run_params:
    label: ""
    description: ""
  source_metadata:
    type: "dataset"
    dataset_name: "{DATABASE}.{SCHEMA}.DATASET_EVAL_{AGENT_NAME}"  # append _{OPTIONALVARIANT} when a variant exists

metrics:
  - name: "answer_correctness"
    version: "auto"
  - name: "logical_consistency"
    version: "auto"
```

## Evaluation question format to load to dataset

Source table for datasets uses two required columns:

| Column | Type | Purpose |
|--------|------|---------|
| `NATURAL_LANGUAGE_QUESTION` | `VARCHAR` | User question sent to the agent |
| `GROUND_TRUTH_OUTPUT` | `VARCHAR` or `VARIANT` | Judge rubric JSON (see below) |

**Canonical shape** — always a single string under `ground_truth_output`:

```json
{"ground_truth_output": "<ANSWER> <formatted tolerance phrase>"}
```

Legacy or hand-authored rows may use a plain-language rubric instead:

```sql
'{"ground_truth_output": "Plain-language rubric: expected answer, tolerance, and what to exclude."}'
```

Custom metrics can reference the rubric string via `{{ground_truth}}` in the eval YAML.

Do **not** use multi-key shapes such as `question` / `expected_answer`.

## Create an evaluation dataset

Load eval questions from the source table into a Snowflake dataset object. Map table columns directly — no view is required when the table already has `NATURAL_LANGUAGE_QUESTION` and `GROUND_TRUTH_OUTPUT`.

When calling `SYSTEM$CREATE_EVALUATION_DATASET`, Snowflake expects mapping keys `query_text` and `expected_tools` (not `ground_truth`). For the full publish step and column mappings, see [Publish eval table to dataset](#publish-eval-table-to-dataset).

Default mapping (most agents). Substitute the eval table and dataset names from [Naming conventions](#naming-conventions):

```sql
CALL SYSTEM$CREATE_EVALUATION_DATASET(
  'Cortex Agent',
  '{DATABASE}.{SCHEMA}.{EVAL_TABLE}',
  '{DATABASE}.{SCHEMA}.{DATASET_NAME}',
  OBJECT_CONSTRUCT(
    'query_text', 'NATURAL_LANGUAGE_QUESTION',
    'expected_tools', 'GROUND_TRUTH_OUTPUT'
  )
);
```

Expect `row_count > 0` and `source_table` pointing at the eval table. Datasets are snapshots — recreate after changing source table rows.

## Publish eval table to dataset

After the source table is final, load it into the dataset with `SYSTEM$CREATE_EVALUATION_DATASET`. Use the column mapping for that table (see [Eval table column mappings](#eval-table-column-mappings)).

**Republish requires drop first** — Snowflake cannot overwrite an existing dataset snapshot. Run `DROP DATASET IF EXISTS` on `{DATASET_NAME}`, then `SYSTEM$CREATE_EVALUATION_DATASET`. For publish **plus** a new eval run in one go, use [Republish and run](#republish-and-run). See [MCP call budget](#mcp-call-budget-minimize-round-trips) for call sequencing.

**MCP approval for `DROP DATASET`** — Via `sql-execution`, `DROP DATASET` is often blocked as a destructive action. When the user **explicitly** asks to republish, recreate the dataset, or "update dataset and run", treat the drop as expected: on the first block, retry once with `requestSmartModeApproval: true` and the exact block reason — do **not** attempt a bare drop again, and do **not** try `CREATE` first (it fails with *dataset version already exists*).

```sql
DROP DATASET IF EXISTS {DATABASE}.{SCHEMA}.{DATASET_NAME};
```

```sql
CALL SYSTEM$CREATE_EVALUATION_DATASET(
  'Cortex Agent',
  '{DATABASE}.{SCHEMA}.{EVAL_TABLE}',
  '{DATABASE}.{SCHEMA}.{DATASET_NAME}',
  OBJECT_CONSTRUCT(
    'query_text', '{QUESTION_COLUMN}',
    'expected_tools', '{GROUND_TRUTH_COLUMN}'
  )
);
```

Verify:

```sql
SHOW VERSIONS IN DATASET {DATABASE}.{SCHEMA}.{DATASET_NAME};
SELECT COUNT(*) AS table_rows FROM {DATABASE}.{SCHEMA}.{EVAL_TABLE};
```

`row_count` in dataset metadata must equal `table_rows`. To publish **and** start an evaluation in one request, use [Republish and run](#republish-and-run) instead of stopping after publish.

## Republish and run

Use this **named workflow** whenever the user asks to republish, recreate the dataset, **update dataset and run**, **publish and run**, or similar. Execute all steps in one session without re-reading the skill or asking "what next?" between them.

### When to use

| User intent | Use republish_and_run? |
|-------------|------------------------|
| Publish / recreate dataset only | No — [Publish eval table to dataset](#publish-eval-table-to-dataset) only |
| Start run (dataset already current) | No — steps 4–5 below, skip drop/create |
| Republish **and** run (or "do it" after table edits) | **Yes** — full workflow |

Resolve placeholders from [Naming conventions](#naming-conventions) and [Configuration](#configuration) before step 1. Reuse session context — do not re-run `SHOW AGENTS`.

### Steps (execute in order)

**1. Expected row count** — one query (needed for verification and progress denominator):

```sql
SELECT COUNT(*) AS table_rows FROM {DATABASE}.{SCHEMA}.{EVAL_TABLE};
```

**2. Next run name** — [Assign `{RUN#}`](#run-name-date-and-daily-run-number); build `{RUN_NAME}` = `{AGENT_NAME}_{OPTIONALVARIANT_}{MONTH}{DAY}_{YEAR}.` || `next_run_num`.

**3. Drop dataset** — [MCP approval for `DROP DATASET`](#publish-eval-table-to-dataset) applies; use approval on first block:

```sql
DROP DATASET IF EXISTS {DATABASE}.{SCHEMA}.{DATASET_NAME};
```

**4. Create dataset snapshot** — standard mapping (adjust columns for legacy tables per [Eval table column mappings](#eval-table-column-mappings)):

```sql
CALL SYSTEM$CREATE_EVALUATION_DATASET(
  'Cortex Agent',
  '{DATABASE}.{SCHEMA}.{EVAL_TABLE}',
  '{DATABASE}.{SCHEMA}.{DATASET_NAME}',
  OBJECT_CONSTRUCT(
    'query_text', '{QUESTION_COLUMN}',
    'expected_tools', '{GROUND_TRUTH_COLUMN}'
  )
);
```

Confirm `row_count` in the procedure result equals `table_rows` from step 1.

**5. Start evaluation** — anonymous block (see [Executing SQL via MCP](#executing-sql-via-mcp-semantic-builder)):

```sql
EXECUTE IMMEDIATE $$
BEGIN
  USE ROLE {EVAL_ROLE};  -- role with CREATE TASK + EXECUTE TASK
  USE WAREHOUSE {WAREHOUSE};  -- DEV_COMPUTE_WH for dev, PROD_COMPUTE_WH for prod
  USE SCHEMA {DATABASE}.{AGENT_SCHEMA};  -- agent's schema, NOT evaluations
  CALL EXECUTE_AI_EVALUATION(
    'START',
    OBJECT_CONSTRUCT('run_name', '{RUN_NAME}'),
    '@{DATABASE}.{EVAL_SCHEMA}.{STAGE}/{eval_config_yaml}'
  );
END;
$$;
```

**6. Progress check** — one `COUNT(*)` (do not pull full results unless the user asks):

```sql
SELECT COUNT(*) AS records_evaluated
FROM TABLE(SNOWFLAKE.LOCAL.GET_AI_EVALUATION_DATA(
  '{DATABASE}', '{SCHEMA}', '{AGENT_NAME}', 'CORTEX AGENT', '{RUN_NAME}'
));
```

Use the bare `{AGENT_NAME}` from the YAML (e.g. `FRANCHISE_DAILY_PERFORMANCE`), not the fully qualified name.

### Response template

Report only:

- Dataset republished (`{DATASET_NAME}`, `{table_rows}` rows)
- Run started (`{RUN_NAME}`)
- Progress (`{records_evaluated} / {table_rows}`)

Do not dump SQL, full question lists, or eval results unless requested. Offer to pull results when the run completes.

### MCP call budget

See [MCP call budget](#mcp-call-budget-minimize-round-trips) — republish_and_run is **5 MCP calls** (row count + next_run_num can be combined into one query if desired: `SELECT COUNT(*) …` and `next_run_num` as two columns in one subquery — optional optimization). Minimum: drop → create → start → progress count.

**Example (Franchise Basic, dev):**

| Placeholder | Value |
|-------------|-------|
| `{AGENT_NAME}` | `FRANCHISE_DAILY_PERFORMANCE` |
| `{OPTIONALVARIANT_}` | `BASIC_` |
| `{EVAL_TABLE}` | `EVAL_FRANCHISE_DAILY_PERFORMANCE_BASIC` |
| `{DATASET_NAME}` | `DATASET_EVAL_FRANCHISE_DAILY_PERFORMANCE_BASIC` |
| `{eval_config_yaml}` | `franchise_daily_performance_basic_eval_config.yaml` |
| `{QUESTION_COLUMN}` / `{GROUND_TRUTH_COLUMN}` | `NATURAL_LANGUAGE_QUESTION` / `GROUND_TRUTH_OUTPUT` |

## Eval table column mappings

### Standard eval table schema

Eval tables should follow this structure (e.g. Franchise Daily Performance, Digital Channel Performance). If a table does not match, stop and resolve with `DESCRIBE TABLE` before proceeding.

```sql
-- {DATABASE}.{SCHEMA}.EVAL_{AGENT_NAME} or EVAL_{AGENT_NAME}_{OPTIONALVARIANT}
EVALUATION_ID             VARCHAR,
NATURAL_LANGUAGE_QUESTION VARCHAR,
ANSWER                      VARCHAR,
TOLERANCE                   VARCHAR,  --how close the question must be to pass the validation
EXPECTED_ANSWER             VARCHAR,
SOURCE_REFERENCE            VARCHAR,  -- e.g. Tableau Dashboard, 3rd party metrics
GROUND_TRUTH_OUTPUT         VARCHAR,  -- rubric JSON string for judges (cast to VARIANT during dataset creation)
REVIEWED_BY                 VARCHAR,
REVIEW_DATE                 VARCHAR,
NOTES                       VARCHAR
```

For **listing, updating, and publishing** to a DATASET, use:

| Role | Column |
|------|--------|
| Question sent to the agent | `NATURAL_LANGUAGE_QUESTION` |
| Judge rubric (dataset `expected_tools`) | `GROUND_TRUTH_OUTPUT` |

Other columns (`SOURCE_REFERENCE`, `REVIEWED_BY`, `REVIEW_DATE`, `NOTES`) are metadata for authoring and review; change them only when the user asks.

### Legacy two-column schema

Older eval tables may have only:

| Role | Column |
|------|--------|
| Question sent to the agent | `INPUT_QUERY` |
| Judge rubric (dataset `expected_tools`) | `GROUND_TRUTH` |

When publishing, map `INPUT_QUERY` → `query_text` and `GROUND_TRUTH` → `expected_tools`. `GROUND_TRUTH` values must still use `{"ground_truth_output": "..."}`.

### Derived columns (auto-update from `ANSWER` and `TOLERANCE`)

On **standard-schema** eval tables (columns `ANSWER`, `TOLERANCE`, `EXPECTED_ANSWER`, `GROUND_TRUTH_OUTPUT`), treat `EXPECTED_ANSWER` and `GROUND_TRUTH_OUTPUT` as **derived**. When the user updates `ANSWER` and/or `TOLERANCE`, recompute both automatically. When the user updates only `NATURAL_LANGUAGE_QUESTION`, update that column only — `GROUND_TRUTH_OUTPUT` does not embed the question text. Do **not** ask the user to edit derived columns unless they explicitly override them.

#### Derivation rules

**Formatted TOLERANCE** — map the raw `TOLERANCE` value to a judge-facing acceptance phrase:

| When `TOLERANCE` is | Formatted phrase |
|---------------------|------------------|
| `exact` | `Accept only exact values.` |
| `±$…` (e.g. `±$1.00`) | `Accept values within {TOLERANCE} and harmless display rounding.` |
| `±…%` (e.g. `±0.05%`)| `Accept values within {TOLERANCE} percent and harmless display rounding.` |
| `±…pp` (e.g. `±1pp`)| `Accept values within {TOLERANCE} percentage points and harmless display rounding.` |
| Anything else | `Accept values within {TOLERANCE}.` |

The canonical Snowflake **formatted tolerance CASE**, single-row `UPDATE`, and bulk regenerate templates are in [REFERENCE.md](REFERENCE.md). Do not duplicate those blocks here.

1. **`EXPECTED_ANSWER`** — assign the formatted tolerance CASE from [REFERENCE.md](REFERENCE.md) (column `TOLERANCE`).

2. **`GROUND_TRUTH_OUTPUT`** — `OBJECT_CONSTRUCT('ground_truth_output', ANSWER || ' ' || <formatted tolerance CASE>)::VARCHAR`. Repeat the CASE inline; do not reference `EXPECTED_ANSWER` in the same `SET` clause. Shape:

```text
{"ground_truth_output": "<ANSWER> <formatted TOLERANCE phrase>"}
```

#### SQL helper (single-row UPDATE)

**Answer and/or tolerance change** — use the single-row template in [REFERENCE.md](REFERENCE.md). Substitute `{new_answer}`, `{new_tolerance}`, and `{evaluation_id}`. For custom `EXPECTED_ANSWER` rubrics, set that column explicitly instead of the derived CASE.

**Question-only change** — update `NATURAL_LANGUAGE_QUESTION` only; leave derived columns unchanged.

```sql
UPDATE {DATABASE}.{SCHEMA}.{EVAL_TABLE}
SET NATURAL_LANGUAGE_QUESTION = '{question}'
WHERE EVALUATION_ID = '{evaluation_id}';
```

**Question plus answer/tolerance** — include `NATURAL_LANGUAGE_QUESTION = '{question}'` in the answer/tolerance `UPDATE` above.

On confirm, show the user the derived `EXPECTED_ANSWER` and the `ground_truth_output` string that will be written to `GROUND_TRUTH_OUTPUT` before executing.

#### INSERT (new question on standard schema)

Collect `NATURAL_LANGUAGE_QUESTION`, `ANSWER`, and `TOLERANCE` (plus optional metadata). Derive `EXPECTED_ANSWER` (tolerance phrase) and `GROUND_TRUTH_OUTPUT` as `{"ground_truth_output": "<ANSWER> <tolerance phrase>"}` from the formulas above.

#### Bulk regenerate (all rows)

When the user asks to **regenerate** `GROUND_TRUTH_OUTPUT` (or refresh derived columns after rule changes), run the bulk regenerate template in [REFERENCE.md](REFERENCE.md) on the eval table with no `WHERE` clause. Preview `COUNT(*)` and a sample row first; confirm with the user before writing.

After a successful bulk regenerate, remind the user to **publish the dataset** ([Publish eval table to dataset](#publish-eval-table-to-dataset)) before starting a new evaluation run.

## Modify evaluation questions (interactive)

Use this workflow when the user wants to **add, edit, or delete** rows in an eval source table. Work **only against the table** until they choose to publish; do not call `SYSTEM$CREATE_EVALUATION_DATASET` mid-loop.

Applies to any agent (including `DIGITAL_CHANNEL_PERFORMANCE`). Resolve `{EVAL_TABLE}`, `{QUESTION_COLUMN}`, and `{GROUND_TRUTH_COLUMN}` from [Eval table column mappings](#eval-table-column-mappings), or run `DESCRIBE TABLE`.

### Step 1 — List questions from the eval table

Fetch all rows with a stable display index. Include `EVALUATION_ID` when the table has it (use it in Step 3 `WHERE` when available). On standard-schema tables, also select `ANSWER`, `TOLERANCE`, and `EXPECTED_ANSWER`. For token efficiency, follow [MCP call budget](#mcp-call-budget-minimize-round-trips): omit `GROUND_TRUTH_OUTPUT` in list queries unless the user asks for ground truth; show one row when they reference `#N`.

```sql
SELECT
  ROW_NUMBER() OVER (ORDER BY COALESCE(EVALUATION_ID::VARCHAR, {QUESTION_COLUMN})) AS question_num,
  EVALUATION_ID,
  {QUESTION_COLUMN} AS question,
  ANSWER,
  TOLERANCE,
  EXPECTED_ANSWER,
  {GROUND_TRUTH_COLUMN} AS ground_truth
FROM {DATABASE}.{SCHEMA}.{EVAL_TABLE}
ORDER BY question_num;
```

*(Omit `ANSWER`, `TOLERANCE`, `EXPECTED_ANSWER` if the table does not have them — run `DESCRIBE TABLE` first.)*

Present a **numbered list** to the user. For each row show:

- `question_num`
- Full `question` text
- On standard-schema tables: `answer`, `tolerance`, and truncated `ground_truth` (~200 chars, `…` if longer)
- On legacy tables: truncated `ground_truth` only (~200 chars, `…` if longer; offer full text when they pick that row)

**Digital Channel example** — no variant; standard schema (`NATURAL_LANGUAGE_QUESTION`, `ANSWER`, `TOLERANCE`, `GROUND_TRUTH_OUTPUT`). Table `{DATABASE}.{SCHEMA}.EVAL_DIGITAL_CHANNEL_PERFORMANCE`, YAML `digital_channel_performance_eval_config.yaml`, run name `DIGITAL_CHANNEL_PERFORMANCE_{MONTH}{DAY}_{YEAR}.{RUN#}`.

Stop and wait for the user to pick a `question_num` (or say they want to add/delete instead — handle with `INSERT` / `DELETE` using the same column names, then re-list).

### Step 2 — Prompt for the change

For the selected `question_num`, ask:

1. **What to change** — question only, answer/tolerance, ground truth override, or a combination
2. **New values** — exact text for each field being updated

**When the user names `#N` but gives no new values** — show the **current** row (question, answer, tolerance, ground truth) and ask what to change. Do **not** query `GET_AI_EVALUATION_DATA`, source tables, or propose answer changes on your own. Do **not** sync. If they want run-vs-ground-truth analysis, they must ask explicitly — then follow [Diagnose eval variances](#diagnose-eval-variances-opt-in).

**Standard-schema tables** (`ANSWER`, `TOLERANCE`, …): when the user changes `ANSWER` and/or `TOLERANCE`, derive `EXPECTED_ANSWER` and `GROUND_TRUTH_OUTPUT` per [Derived columns](#derived-columns-auto-update-from-answer-and-tolerance). When they change only the question, update `NATURAL_LANGUAGE_QUESTION` only. Do not prompt for derived columns unless the user asks to override them.

**Legacy two-column tables** (`INPUT_QUERY`, `GROUND_TRUTH`): prompt for question and/or ground truth. Legacy `GROUND_TRUTH` must still use the single-key `{"ground_truth_output": "..."}` shape when publishing to a dataset.

Show the **current** question, answer, tolerance, and derived ground truth for that row before accepting edits. On confirm, preview the **new** derived `EXPECTED_ANSWER` and `ground_truth_output` string for `GROUND_TRUTH_OUTPUT`: *"Update question #N as shown?"*

### Step 3 — Apply the UPDATE

Escape single quotes in SQL string literals (`'` → `''`).

Prefer `WHERE EVALUATION_ID = '{evaluation_id}'` when that column exists. Otherwise match by the **original** `{QUESTION_COLUMN}` from Step 1 (required if the question text itself is changing).

**Standard schema** — use [REFERENCE.md](REFERENCE.md) single-row `UPDATE` when answer/tolerance change; question-only `UPDATE` when only the question text changes; combine both in one `UPDATE` when the user changes question and answer/tolerance together.

**Legacy schema or rubric override** — set columns explicitly. Rubric overrides must use `{"ground_truth_output": "..."}`:

```sql
UPDATE {DATABASE}.{SCHEMA}.{EVAL_TABLE}
SET
  {QUESTION_COLUMN} = '{new_question}',           -- omit if unchanged
  {GROUND_TRUTH_COLUMN} = '{new_ground_truth}'  -- omit if unchanged
WHERE EVALUATION_ID = '{evaluation_id}';
-- OR: WHERE {QUESTION_COLUMN} = '{original_question}';
```

Report success (e.g. rows updated). If zero rows updated, say so and re-list — do not assume the change landed.

### Step 4 — Update another question or publish to dataset

After **each** successful table change, ask exactly:

> **What next?**
> 1. **Update another question** — refresh the list (Step 1) and repeat from Step 2.
> 2. **Write evaluation data to dataset** — publish only ([Publish eval table to dataset](#publish-eval-table-to-dataset)).
> 3. **Republish and run** — full [Republish and run](#republish-and-run) workflow.

- If they choose **1**, run Step 1 again so `question_num` values match the current table.
- If they choose **2**, run publish using the correct column mapping, verify `SHOW VERSIONS`, then stop unless they ask to start an evaluation run.
- If they choose **3**, or say **publish and run**, **update dataset and run**, or **do it** (after edits in the same session), skip this prompt and run [Republish and run](#republish-and-run) immediately.

Do **not** skip this prompt after a table edit **unless** the user's message already requests republish/run (option 3 or equivalent phrasing). Do **not** publish to the dataset until they explicitly choose option 2 or 3.

### Optional: add or delete a question

- **Add (standard schema)** — `INSERT` with `NATURAL_LANGUAGE_QUESTION`, `ANSWER`, `TOLERANCE`, derived `EXPECTED_ANSWER`, derived `GROUND_TRUTH_OUTPUT`, and optional metadata; then return to Step 4.
- **Add (legacy schema)** — `INSERT` with `{QUESTION_COLUMN}` and `{GROUND_TRUTH_COLUMN}`, then return to Step 4.
- **Delete** — `DELETE FROM ... WHERE {QUESTION_COLUMN} = '...'`, confirm row count, then Step 4.

## Before creating any artifact

**Always inspect the existing state** before proposing DDL, dataset creation, or file uploads:

1. `SHOW TABLES IN SCHEMA {DATABASE}.{SCHEMA}` — confirm table naming and avoid duplicates
2. `SHOW DATASETS IN SCHEMA {DATABASE}.{SCHEMA}` — confirm dataset naming patterns
3. `LIST @{DATABASE}.{SCHEMA}.{STAGE}` — check what YAML configs already exist
4. `DESCRIBE TABLE` on 1–2 existing tables — confirm column types match what you plan to create

Do **not** rely solely on templates or examples from other agents. Templates may contain legacy patterns (e.g. `_CORTEX` suffix tables) that are not used in the current environment. Compare **multiple** existing examples against the actual deployed state.

**No intermediate Cortex-format tables** — Do not create separate 2-column (`INPUT_QUERY`, `GROUND_TRUTH`) tables. `SYSTEM$CREATE_EVALUATION_DATASET` handles the column mapping and type casting (VARCHAR → VARIANT) directly from the 10-column source table.

## Behaviour

**Select agent** — Run `SHOW AGENTS`, present results as a numbered list (`name`, `comment`), and wait for the user to pick one. Keep that agent for the session until they pick another. Present agents as a numbered list **only when** the user has not named an agent. When an agent is named, do not ask them to pick again in the same task.  If the scope of the users request is simply to validate agent setup, you can present an additional option to validate ALL agents.

**Modify eval questions** — When the user wants to change evaluation questions (wording, rubric, add/remove rows), follow [Modify evaluation questions (interactive)](#modify-evaluation-questions-interactive). If they name the agent (e.g. Digital Channel Performance), skip agent selection and resolve `EVAL_*` names and column mappings from [Eval table column mappings](#eval-table-column-mappings).

**Republish and run** — When the user asks to republish the dataset and start an evaluation (or equivalent: "update dataset and run", "do it" after table edits), follow [Republish and run](#republish-and-run) end-to-end. Do not stop after publish to ask whether to run.

**Diagnose eval variances** — Only when the user **explicitly** asks to check variances, compare eval failures, diagnose a question against the latest run, or similar. Follow [Diagnose eval variances](#diagnose-eval-variances-opt-in). Never run this workflow because an update request omitted new values.

## Diagnose eval variances (opt-in)

Use when the user **explicitly** requests variance checking — e.g. "check for small variances", "compare question #23 to the latest run", "why did #22 fail", "show eval failures". This is **read-only** until they confirm a **sync**.

### Never do automatically

- Do **not** run this when the user says "update #N" (or similar) **without** new answer/tolerance values — show the current row and ask for values instead.
- Do **not** `UPDATE` the eval table, sync ground truth, or republish the dataset based on eval results without a separate, explicit user confirmation to **sync**.
- Do **not** treat agent output or source-query results as the new ground truth until the user approves.

### Steps (diagnose only)

1. **Resolve run** — latest run for this agent/variant today (or the `{RUN_NAME}` the user names). Use [Run name date](#run-name-date-and-daily-run-number) / observability logs if needed.
2. **Pull eval rows** — one MCP call per scope (single `#N` or failed rows only; avoid `SELECT *` on all 25 unless the user asked for a full failure report):

```sql
SELECT INPUT, OUTPUT, GROUND_TRUTH, EVAL_AGG_SCORE
FROM TABLE(SNOWFLAKE.LOCAL.GET_AI_EVALUATION_DATA(
  '{DATABASE}', '{SCHEMA}', '{AGENT_NAME}', 'CORTEX AGENT', '{RUN_NAME}'
))
WHERE INPUT = '{question_text}';  -- or EVAL_AGG_SCORE < 1 for failure sweep
```

3. **Compare** — for each row, contrast:
   - Eval table: `ANSWER`, `TOLERANCE`, `GROUND_TRUTH_OUTPUT` (one-row `SELECT` from `{EVAL_TABLE}`)
   - Run: agent `OUTPUT` vs judge `GROUND_TRUTH`
   - Note small numeric or wording differences; flag whether existing `TOLERANCE` would already accept the agent output
4. **Report** — present a short comparison table. Label proposed changes as **suggestions**, not applied updates.

### Sync (separate confirmation required)

After the report, ask exactly:

> **Sync?** Apply the suggested answer/ground-truth changes to question `#N` in the eval table (yes/no)?

- **No** or silence — stop; no `UPDATE`, no republish.
- **Yes** / user says **sync** — apply [REFERENCE.md](REFERENCE.md) single-row `UPDATE` with the **values the user confirmed** (they may edit your suggestion first). Verify with one-row `SELECT`. Remind that the dataset is stale until they choose publish or [Republish and run](#republish-and-run).

Do not bundle diagnose + sync in one step. Do not sync multiple questions unless the user confirms each or explicitly says "sync all suggested".

## Executing SQL via MCP (semantic-builder)

Use the `sql-execution` MCP tool for all Snowflake queries. It has constraints that affect `EXECUTE_AI_EVALUATION`:

| Constraint | Implication |
|------------|-------------|
| **One statement per call** | Do not send `USE` + `CALL` in the same request — multi-statement batches fail. |
| **No session persistence** | `USE DATABASE` / `USE SCHEMA` in one MCP call does **not** carry over to the next call. |
| **`EXECUTE_AI_EVALUATION` needs namespace** | A bare `CALL EXECUTE_AI_EVALUATION(...)` fails with *"You must specify the database to use..."* unless the session already has a default database/schema. |
| **`USE SCHEMA` must be the agent's schema** | Metric computation resolves the agent relative to the session schema. If you `USE SCHEMA EVALUATIONS` but the agent lives in `MARKETING`, metrics fail with *"agent does not exist or not authorized"*. Always set the schema to the **agent's schema**, not the evaluations schema. |

**Always wrap `EXECUTE_AI_EVALUATION` (START, STATUS, DELETE) in an anonymous block** that sets the **role**, **warehouse**, and **agent's schema** as context:

```sql
EXECUTE IMMEDIATE $$
BEGIN
  USE ROLE {EVAL_ROLE};  -- role with CREATE TASK + EXECUTE TASK (e.g. DEV_SEMANTIC_ROLE)
  USE WAREHOUSE {WAREHOUSE};  -- DEV_COMPUTE_WH for dev, PROD_COMPUTE_WH for prod
  USE SCHEMA {DATABASE}.{AGENT_SCHEMA};  -- agent's schema, NOT the evaluations schema
  CALL EXECUTE_AI_EVALUATION(
    '{START|STATUS|DELETE}',
    OBJECT_CONSTRUCT('run_name', '{RUN_NAME}'),
    '@{DATABASE}.{EVAL_SCHEMA}.{STAGE}/{eval_config_yaml}'  -- stage path is fully qualified
  );
END;
$$;
```

**Critical — set the role explicitly.** The session role can silently revert to a role without `CREATE TASK` which makes runs fail or stall at `CREATED` with no useful error. Always include `USE ROLE {EVAL_ROLE}` in the block. Dev eval role: `DEV_SEMANTIC_ROLE`.

Where `{AGENT_SCHEMA}` is the schema containing the agent (e.g. `PROD_DATA`, `DEV_DATA`) and `{EVAL_SCHEMA}` is `EVALUATIONS`. Do not use `USE SCHEMA {DATABASE}.EVALUATIONS` — this causes metric computation to fail when resolving the agent name.

### MCP call budget (minimize round-trips)

Each MCP `sql-execution` call costs a turn. Batch work by workflow — do **not** re-read this skill, `grep`, or list all questions between steps unless the user asks.

| Workflow | MCP calls (in order) | Do not |
|----------|----------------------|--------|
| **[Republish and run](#republish-and-run)** | Follow that section's 6 steps (≈5 MCP calls) | List all run names; `CREATE` before drop; stop after publish to ask about running |
| **Single question update** | (1) `UPDATE` by `EVALUATION_ID` → (2) one-row verify `SELECT` | List all 25 questions first; read skill sections between update and verify |
| **List questions** | (1) one compact `SELECT` (question, answer, tolerance only — omit `GROUND_TRUTH_OUTPUT` unless asked) | Dump full ground truth for every row; run `DESCRIBE TABLE` if schema is already known in session |
| **Show one question (#N)** | (1) `SELECT` `WHERE EVALUATION_ID = …` or `question_num = N` subquery | Re-list entire table |

Reuse resolved `{AGENT}`, `{VARIANT}`, `{EVAL_TABLE}`, `{DATASET_NAME}`, and `{eval_config_yaml}` from the session — skip `SHOW AGENTS` and naming lookups when already established.

**Checking run progress via MCP** — Anonymous blocks do not return the STATUS result table from `CALL`. Use the bare agent object name for `{AGENT_NAME}` not the fully qualified name from the YAML.

```sql
-- Progress: compare count to expected questions in the eval table
SELECT COUNT(*) AS records_evaluated
FROM TABLE(SNOWFLAKE.LOCAL.GET_AI_EVALUATION_DATA(
  '{DATABASE}', '{SCHEMA}', '{AGENT_NAME}', 'CORTEX AGENT', '{RUN_NAME}'
));

-- Confirm run exists
SELECT DISTINCT record_attributes:"snow.ai.observability.run.name"::VARCHAR AS run_name
FROM TABLE(SNOWFLAKE.LOCAL.GET_AI_OBSERVABILITY_LOGS(
  '{DATABASE}', '{SCHEMA}', '{AGENT_NAME}', 'CORTEX AGENT'
))
WHERE run_name = '{RUN_NAME}';
```

When the record count equals the eval table row count, the run is complete — then pull full results with `SELECT * FROM TABLE(SNOWFLAKE.LOCAL.GET_AI_EVALUATION_DATA(...))`.

Plain `CALL EXECUTE_AI_EVALUATION(...)` (without the anonymous block) is fine in Snowsight or a worksheet where session context is already set.

## Validate an agent evaluation setup

1. Check that evaluation questions are staged in the correct eval TABLE (name from [Naming conventions](#naming-conventions)):
   - Table is not empty (`SELECT COUNT(*)`)
   - Table has the question and ground-truth columns for that agent (`DESCRIBE TABLE`; see [Eval table column mappings](#eval-table-column-mappings))
2. Validate that the DATASET exists and `SHOW VERSIONS` metadata shows `row_count > 0` and `source_table` matches the eval table name (with or without variant per [Naming conventions](#naming-conventions)). You cannot read the contents of the dataset without a Parquet file format, so DO NOT try to DESCRIBE or read the contents.
3. Validate that YAML configuration file exists and is well formed

## Change an agent evaluation

Follow this order unless the user specifies a subset.

1. **Clarify the change** — Ask what they are changing:
   - Eval questions / ground truth (source table rows)
   - Metrics or custom rubrics (YAML `metrics:`)
   - Agent target or dataset binding (YAML `evaluation:` / `source_metadata:`)
   - Re-run only (new run name, same config) — start at step 5 of [Republish and run](#republish-and-run), skip drop/create
   - Republish and run — [Republish and run](#republish-and-run) full workflow

2. **Locate config** — List stage files and confirm the eval config YAML for the agent (see [Naming conventions](#naming-conventions)):

```sql
LIST @{DATABASE}.{SCHEMA}.{STAGE};
```

3. **Apply edits**
   - **Questions**: Follow [Modify evaluation questions (interactive)](#modify-evaluation-questions-interactive) — list from the table, prompt per change, loop with "update another" vs "write to dataset"; only publish when the user chooses dataset write.
   - **YAML**: Edit locally, `PUT` to the stage (overwrite the same path). Keep `evaluation.source_metadata.dataset_name` pointing at the existing dataset unless they intentionally want a new dataset name from an updated table.

4. **Clean up failed runs** (if needed) — Use the same stage path as the config file:

```sql
EXECUTE IMMEDIATE $$
BEGIN
  USE SCHEMA {DATABASE}.{SCHEMA};
  CALL EXECUTE_AI_EVALUATION(
    'DELETE',
    OBJECT_CONSTRUCT('run_name', '{RUN_NAME}'),
    '@{DATABASE}.{SCHEMA}.{STAGE}/{eval_config_yaml}'
  );
END;
$$;
```

5. **Start a new run** — If the dataset is already current, build `{RUN_NAME}` from [Run name date and daily run number](#run-name-date-and-daily-run-number) and run step 5 of [Republish and run](#republish-and-run). If the table changed since the last snapshot, use the full republish_and_run workflow instead of publish-only + separate start.

6. **Check status and results** — Use `GET_AI_EVALUATION_DATA` for progress and results (see [Executing SQL via MCP](#executing-sql-via-mcp-semantic-builder)). When complete:

```sql
SELECT * FROM TABLE(SNOWFLAKE.LOCAL.GET_AI_EVALUATION_DATA(
  '{DATABASE}', '{SCHEMA}', '{AGENT_NAME}', 'CORTEX AGENT', '{RUN_NAME}'
));
```

## SQL reference

Derived-column and bulk `UPDATE` templates: [REFERENCE.md](REFERENCE.md).

### Republish and run

Full step-by-step workflow: [Republish and run](#republish-and-run).

### Diagnose eval variances

Read-only comparison workflow; sync only after user confirms: [Diagnose eval variances](#diagnose-eval-variances-opt-in).

### Next run number (preferred)

See [Run name date and daily run number](#run-name-date-and-daily-run-number). Use this to assign `{RUN#}` — not a full run-name listing.

### List prior run names (history only)

Use only when the user asks for run history — not when starting a new run.

```sql
SELECT DISTINCT record_attributes:"snow.ai.observability.run.name"::VARCHAR AS run_name
FROM TABLE(SNOWFLAKE.LOCAL.GET_AI_OBSERVABILITY_LOGS(
  '{DATABASE}', '{SCHEMA}', '{AGENT_NAME}', 'CORTEX AGENT'
))
WHERE record_attributes:"snow.ai.observability.run.name"::VARCHAR
  LIKE '{AGENT_NAME}_{OPTIONALVARIANT_}%'
ORDER BY run_name;
```

Replace `{DATABASE}`, `{SCHEMA}`, `{AGENT_NAME}`, and `{OPTIONALVARIANT_}` (omit variant segment when none).

### Delete or start a run

Via MCP, always use the anonymous-block wrapper (see [Executing SQL via MCP](#executing-sql-via-mcp-semantic-builder)):

```sql
EXECUTE IMMEDIATE $$
BEGIN
  USE SCHEMA {DATABASE}.{AGENT_SCHEMA};  -- agent's schema
  CALL EXECUTE_AI_EVALUATION(
    'DELETE',
    OBJECT_CONSTRUCT('run_name', 'FRANCHISE_DAILY_PERFORMANCE_BASIC_MAY27_2026.7'),
    '@{DATABASE}.{EVAL_SCHEMA}.{STAGE}/franchise_daily_performance_basic_eval_config.yaml'
  );
END;
$$;

EXECUTE IMMEDIATE $$
BEGIN
  USE SCHEMA {DATABASE}.{AGENT_SCHEMA};  -- agent's schema
  CALL EXECUTE_AI_EVALUATION(
    'START',
    OBJECT_CONSTRUCT('run_name', 'FRANCHISE_DAILY_PERFORMANCE_BASIC_JUN1_2026.1'),
    '@{DATABASE}.{EVAL_SCHEMA}.{STAGE}/franchise_daily_performance_basic_eval_config.yaml'
  );
END;
$$;
```

Replace `run_name`, `{eval_config_yaml}`, and `{EVAL_TABLE}` / `{DATASET_NAME}` for each evaluation. Names follow [Naming conventions](#naming-conventions); omit the variant segment entirely when there is no variant — never use a double underscore.


## Promote agent from DEV to PROD

Use this workflow to copy an agent and its accompanying objects from `DEV_DATA` to `PROD_DATA`. The objects may live in domain-specific schemas (e.g. `MARKETING`, `FINANCE`).

### Prerequisites

- You must have `PROD_SEMANTIC_ROLE` granted (or another role with CREATE privileges in the target PROD schema).
- The PROD schema must already exist (schemas are managed by Terraform in `snowflake-rbac-infra`).

### Dependency order (always follow this sequence)

```
1. Secure View (base data)  →  2. Semantic View (references the view)  →  3. Agent (references the semantic view)
```

Each object depends on the previous one existing. Create them in this order.

### Step 1 — Switch role and set schema context

```sql
USE ROLE PROD_SEMANTIC_ROLE;
USE SCHEMA PROD_DATA.{SCHEMA};
```

Setting the schema context is critical — `GET_DDL` output does not include fully qualified schema paths, so objects land in whatever schema is current.

### Step 2 — Create the secure view

```sql
CREATE OR REPLACE SECURE VIEW PROD_DATA.{SCHEMA}.{VIEW_NAME}
AS
SELECT * FROM PROD_ANALYZE.{SOURCE_SCHEMA}.{SOURCE_VIEW};
```

The DEV view typically already references the PROD_ANALYZE source (check with `GET_DDL('VIEW', 'DEV_DATA.{SCHEMA}.{VIEW_NAME}')`). Copy the same source reference.

### Step 3 — Create the semantic view

Use a scripting block to extract the DDL from DEV, replace database references, and execute in the correct schema:

```sql
USE SCHEMA PROD_DATA.{SCHEMA};  -- CRITICAL: must be set before executing

DECLARE
  ddl_text VARCHAR;
BEGIN
  SELECT REPLACE(
    GET_DDL('SEMANTIC VIEW', 'DEV_DATA.{SCHEMA}.{SEMANTIC_VIEW_NAME}'),
    'DEV_DATA', 'PROD_DATA'
  ) INTO ddl_text;
  EXECUTE IMMEDIATE ddl_text;
  RETURN 'Semantic view created successfully';
END;
```

**Pitfall — wrong schema**: `GET_DDL` returns unqualified `CREATE OR REPLACE SEMANTIC VIEW {name}` (no schema). If `USE SCHEMA` is not set to the target schema, the object lands in `PUBLIC` or wherever the session defaulted. Always verify after creation:

```sql
SHOW SEMANTIC VIEWS IN SCHEMA PROD_DATA.{SCHEMA};
```

If it landed in the wrong schema, `DROP` it from there and re-run with the correct `USE SCHEMA`.

### Step 4 — Create the agent

The agent spec is JSON stored internally. Extract it via `DESCRIBE AGENT`, replace DEV references, and recreate with `CREATE AGENT ... FROM SPECIFICATION`.

```sql
-- First, populate RESULT_SCAN with the agent metadata:
DESCRIBE AGENT DEV_DATA.{SCHEMA}.{AGENT_NAME};

-- Then use a scripting block to create in PROD:
DECLARE
  v_spec VARCHAR;
  v_sql VARCHAR;
BEGIN
  SELECT "agent_spec"::VARCHAR INTO v_spec
    FROM TABLE(RESULT_SCAN(LAST_QUERY_ID()));

  v_spec := REPLACE(v_spec, 'DEV_DATA', 'PROD_DATA');

  v_sql := 'CREATE OR REPLACE AGENT PROD_DATA.{SCHEMA}.{AGENT_NAME} ' ||
           'COMMENT = ''<agent comment>'' ' ||
           'PROFILE = ''{"display_name":"PROD >>> {Agent Display Name}","avatar":"SparklesAgentIcon"}'' ' ||
           'FROM SPECIFICATION $$ ' || v_spec || ' $$';

  EXECUTE IMMEDIATE v_sql;
  RETURN 'Agent created successfully';
END;
```

**Display name convention**: DEV agents use `"DEV >>> {Name}"`, PROD agents use `"PROD >>> {Name}"`.

### Step 5 — Grant permissions

```sql
-- View
GRANT SELECT ON VIEW PROD_DATA.{SCHEMA}.{VIEW_NAME}
  TO ROLE {AGENT_USER_ROLE};

-- Semantic View
GRANT SELECT, REFERENCES ON SEMANTIC VIEW PROD_DATA.{SCHEMA}.{SEMANTIC_VIEW_NAME}
  TO ROLE {AGENT_USER_ROLE};

-- Agent
GRANT USAGE ON AGENT PROD_DATA.{SCHEMA}.{AGENT_NAME}
  TO ROLE {AGENT_USER_ROLE};
```

### Step 6 — Verify

```sql
SELECT COUNT(*) FROM PROD_DATA.{SCHEMA}.{VIEW_NAME};
DESCRIBE SEMANTIC VIEW PROD_DATA.{SCHEMA}.{SEMANTIC_VIEW_NAME};
DESCRIBE AGENT PROD_DATA.{SCHEMA}.{AGENT_NAME};
```

### Known pitfalls and things that do NOT work

| What failed | Why | Workaround |
|-------------|-----|------------|
| `GET_DDL('AGENT', ...)` | Invalid object type — Snowflake does not support `GET_DDL` for agents | Use `DESCRIBE AGENT` → `RESULT_SCAN` to get `agent_spec` JSON |
| `DESCRIBE AGENT` inside a subquery or scripting `SELECT ... FROM TABLE(DESCRIBE ...)` | Syntax error — `DESCRIBE` cannot be used as a table source in scripting blocks | Run `DESCRIBE AGENT` as a standalone statement first, then access via `TABLE(RESULT_SCAN(LAST_QUERY_ID()))` in the next scripting block |
| `EXECUTE IMMEDIATE` with `REPLACE(GET_DDL(...))` directly | `EXECUTE IMMEDIATE` expects a literal string or variable, not a function call | Assign to a variable first in a `DECLARE` block, then `EXECUTE IMMEDIATE :variable` |
| `CREATE AGENT ... AGENT_SPEC = $$ ... $$` | Invalid property name — the correct syntax is `FROM SPECIFICATION $$ ... $$` | Always use `FROM SPECIFICATION $$ {json_or_yaml} $$` |
| Semantic view created without `USE SCHEMA` targeting the correct schema | `GET_DDL` returns unqualified DDL; it defaults to the session's current schema (often `PUBLIC`) | Always `USE SCHEMA PROD_DATA.{TARGET_SCHEMA}` before executing the DDL |
| `DESCRIBE AGENT` column access with quoted identifiers in scripting | Columns like `"agent_spec"` require exact quoting; `agent_spec` (unquoted) fails | Use `"agent_spec"::VARCHAR` with double quotes in the `SELECT` from `RESULT_SCAN` |

### Promotion checklist

- [ ] `USE ROLE PROD_SEMANTIC_ROLE`
- [ ] `USE SCHEMA PROD_DATA.{SCHEMA}` (set before any DDL execution)
- [ ] Secure view created and returns data
- [ ] Semantic view created in correct schema (not PUBLIC)
- [ ] Agent created with PROD display name and PROD object references
- [ ] Grants applied to `{AGENT_USER_ROLE}`
- [ ] All three objects verified with DESCRIBE/SELECT