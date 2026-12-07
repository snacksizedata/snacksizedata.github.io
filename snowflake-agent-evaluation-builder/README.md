# Snowflake Agent Evaluation Builder — Configuration & Variables

A reference guide to all Snowflake environment settings, roles, warehouses, naming placeholders, and YAML template variables used across [SKILL.md](SKILL.md), [REFERENCE.md](REFERENCE.md), and [eval_config_templates/](eval_config_templates/).

Use this guide when adapting the skill to your own Snowflake account or onboarding a new Cortex Agent.

---

## Contents

| File | Purpose |
|------|---------|
| [SKILL.md](SKILL.md) | Copilot skill instructions covering setup validation, eval question edits, dataset publishing, evaluation runs, variance diagnosis, and dev-to-prod promotion |
| [REFERENCE.md](REFERENCE.md) | Derived-column SQL templates (`EXPECTED_ANSWER`, `GROUND_TRUTH_OUTPUT`) for single-row `UPDATE` and bulk regeneration |
| [eval_config_templates/static_agent_eval_config.yaml](eval_config_templates/static_agent_eval_config.yaml) | Baseline evaluation YAML template for a single-suite agent (no variant) |
| [eval_config_templates/variant_agent_basic_eval_config.yaml](eval_config_templates/variant_agent_basic_eval_config.yaml) | Evaluation YAML template for the `BASIC` variant tier |
| [eval_config_templates/variant_agent_advanced_eval_config.yaml](eval_config_templates/variant_agent_advanced_eval_config.yaml) | Evaluation YAML template for the `ADVANCED` variant tier |
| [eval_config_templates/variant_agent_expert_eval_config.yaml](eval_config_templates/variant_agent_expert_eval_config.yaml) | Evaluation YAML template for the `EXPERT` variant tier |

---

## 1. Snowflake Environment Variables

These values define where your agents, evaluation tables, datasets, stages, and compute resources live. Update them in [SKILL.md](SKILL.md#configuration) and your YAML config files before running workflows.

| Variable / Placeholder | Dev Default | Prod Default | Used In | Description & Requirements |
|------------------------|-------------|--------------|---------|----------------------------|
| `{DATABASE}` / `{database}` | `DEV_DATA` | `PROD_DATA` | `SKILL.md`, `REFERENCE.md`, `eval_config_templates/*.yaml` | Target Snowflake database holding agent schemas and the evaluations schema. |
| `{WAREHOUSE}` | `DEV_COMPUTE_WH` | `PROD_COMPUTE_WH` | `SKILL.md` | Compute warehouse for evaluation execution. Must match the database environment (`USE WAREHOUSE {WAREHOUSE}`). |
| `{EVAL_ROLE}` | `DEV_SEMANTIC_ROLE` | `PROD_SEMANTIC_ROLE` | `SKILL.md` | Execution role used in `EXECUTE IMMEDIATE` blocks and promotion. **Must hold `CREATE TASK` and `EXECUTE TASK`** (missing task privileges causes runs to stall at `CREATED`) plus `CREATE` privileges in target PROD schemas. |
| `{AGENT_USER_ROLE}` | *(per org)* | *(per org)* | `SKILL.md` (Promotion Step 5) | Consumer role granted `SELECT` on secure views, `SELECT` + `REFERENCES` on semantic views, and `USAGE` on promoted Cortex Agents in PROD. |
| `{EVAL_SCHEMA}` (also `{SCHEMA}` / `{schema}` in eval queries) | `EVALUATIONS` | `EVALUATIONS` | `SKILL.md`, `REFERENCE.md`, `eval_config_templates/*.yaml` | Schema storing eval source tables (`EVAL_*`), Snowflake datasets (`DATASET_EVAL_*`), and the YAML config stage. |
| `{AGENT_SCHEMA}` (also `{SCHEMA}` / `{TARGET_SCHEMA}` in agent & promotion queries) | `AGENTS` *(templates)* / per agent | Per agent *(e.g. `MARKETING`, `FINANCE`)* | `SKILL.md`, `eval_config_templates/*.yaml` | Schema where the Cortex Agent object lives. **Critical:** `USE SCHEMA` inside `EXECUTE_AI_EVALUATION` blocks must target `{AGENT_SCHEMA}`, not `{EVAL_SCHEMA}`. |
| `{STAGE}` | `EVAL_CONFIG_FILES` | `EVAL_CONFIG_FILES` | `SKILL.md` | Internal Snowflake stage holding uploaded `*_eval_config.yaml` files (`@{DATABASE}.{EVAL_SCHEMA}.{STAGE}/...`). |

---

## 2. MCP & Infrastructure Variables

These identifiers tie the skill to your local MCP server and infrastructure tooling.

| Setting | Current Value in Skill | Where Referenced | Description |
|---------|------------------------|------------------|-------------|
| **MCP Tool Name** | `sql-execution` | `SKILL.md` (Quick Reference, MCP section) | Tool invoked to execute Snowflake SQL statements (one statement per call, no session persistence across calls). |
| **MCP Server Name** | `user-semantic-builder` | `SKILL.md` (Quick Reference) | MCP server providing the `sql-execution` tool. |
| **Schema IaC Repo** *(optional)* | `snowflake-rbac-infra` | `SKILL.md` (Promotion Prerequisites) | Reference to the Terraform repository managing PROD schemas and RBAC grants. |

---

## 3. Dev-to-Prod Promotion Object Variables

Used in the [Promote agent from DEV to PROD](SKILL.md#promote-agent-from-dev-to-prod) workflow when copying views, semantic views, and agents from `DEV_DATA` to `PROD_DATA`.

| Variable / Placeholder | Example / Default | Description |
|------------------------|-------------------|-------------|
| `PROD_DATA` *(hardcoded source DB)* | `PROD_DATA` | Upstream analytics database queried by the base secure view (`SELECT * FROM PROD_DATA.{SOURCE_SCHEMA}.{SOURCE_VIEW}`). Replace with your analytics/curated database name. |
| `{SOURCE_SCHEMA}` | *(per domain)* | Schema in `PROD_DATA` containing the upstream source view or table. |
| `{SOURCE_VIEW}` | *(per agent)* | Upstream view or table name queried by the secure view. |
| `{VIEW_NAME}` | *(per agent)* | Secure view name created in `{DATABASE}.{SCHEMA}` (dependency #1). |
| `{SEMANTIC_VIEW_NAME}` | *(per agent)* | Semantic view name copied via `GET_DDL('SEMANTIC VIEW', ...)` (dependency #2). |
| `{Agent Display Name}` / `{Name}` | `DEV >>> ...` / `PROD >>> ...` | Friendly agent label placed inside `PROFILE = '{"display_name":"PROD >>> {Agent Display Name}", ...}'`. |
| `<agent comment>` | *(free text)* | SQL `COMMENT` string applied on `CREATE OR REPLACE AGENT`. |
| `{json_or_yaml}` | *(auto-extracted)* | Agent specification body extracted from `DESCRIBE AGENT` (`"agent_spec"`) and passed to `FROM SPECIFICATION $$ ... $$`. |

---

## 4. Agent & Evaluation Artifact Variables

These placeholders follow the naming conventions in [SKILL.md](SKILL.md#naming-conventions) and are resolved per agent and optional evaluation variant.

| Variable / Placeholder | Format / Example | Description |
|------------------------|------------------|-------------|
| `{AGENT_NAME}` / `{AGENT}` | `STATIC_AGENT`, `VARIANT_AGENT` | Bare uppercase Cortex Agent object name (underscores between words; never abbreviated in run names). |
| `{agent_name}` | `static_agent`, `variant_agent` | Lowercase form of `{AGENT_NAME}` used in YAML stage filenames. |
| `{CamelCaseAgentName}` | `VariantAgent` | Human-readable agent name used in YAML header comments. |
| `{OPTIONALVARIANT}` / `{VARIANT}` | `BASIC`, `ADVANCED`, `EXPERT` | Optional evaluation suite tier. Omit completely when the agent has a single eval suite. |
| `{OPTIONALVARIANT_}` | `BASIC_` or *(empty)* | Variant segment **including** its trailing underscore; omit entirely when there is no variant so double underscores (`__`) are never produced. |
| `{optionalvariant}` | `basic`, `advanced`, `expert` | Lowercase variant segment used in YAML filenames. |
| `{EVAL_TABLE}` / `{eval_table}` | `EVAL_{AGENT_NAME}` or `EVAL_{AGENT_NAME}_{OPTIONALVARIANT}` | Staging table in `{DATABASE}.{EVAL_SCHEMA}` holding evaluation questions and ground truth. |
| `{DATASET_NAME}` | `DATASET_EVAL_{AGENT_NAME}` or `DATASET_EVAL_{AGENT_NAME}_{OPTIONALVARIANT}` | Snowflake evaluation dataset snapshot created from `{EVAL_TABLE}` via `SYSTEM$CREATE_EVALUATION_DATASET`. |
| `{eval_config_yaml}` | `{agent_name}_eval_config.yaml` or `{agent_name}_{optionalvariant}_eval_config.yaml` | YAML config filename uploaded to `@{DATABASE}.{EVAL_SCHEMA}.{STAGE}/`. |
| `EVALUATION_ID` prefix | `VARIANT_BASIC_EVAL_` + zero-padded `#N` (e.g. `VARIANT_BASIC_EVAL_014`) | Row ID prefix convention used to resolve shorthand question numbers (`#14`) directly to `EVALUATION_ID`. |

---

## 5. Evaluation Run & Runtime Variables

Computed dynamically each time an evaluation run is started, checked, or deleted.

| Variable / Placeholder | Format / Example | Description |
|------------------------|------------------|-------------|
| `{RUN_NAME}` | `{AGENT_NAME}_{OPTIONALVARIANT_}{MONTH}{DAY}_{YEAR}.{RUN#}` (e.g. `VARIANT_AGENT_BASIC_JAN1_2026.1`) | Unique observability run identifier passed to `EXECUTE_AI_EVALUATION` and `GET_AI_EVALUATION_DATA`. |
| `{MONTH}` | `JAN`, `FEB`, … `DEC` | 3-letter uppercase month of today's calendar date. |
| `{DAY}` | `1`–`31` | Day of month (no leading zero) of today's calendar date. |
| `{YEAR}` | `2026` | 4-digit year of today's calendar date. |
| `{DATE}` | `2026-12-06` | ISO date used in YAML config header comments (`# Created:` / `# Updated:`). |
| `{RUN#}` | `1`, `2`, `3`, … | Daily sequential run counter per agent/variant; resets to `1` each calendar day. |
| `{START\|STATUS\|DELETE}` | `'START'`, `'STATUS'`, `'DELETE'` | Action argument for `CALL EXECUTE_AI_EVALUATION(...)`. |
| `{table_rows}` | Integer | Row count in `{EVAL_TABLE}` used to verify dataset snapshots and track run completion. |
| `{records_evaluated}` | Integer | Count of evaluated rows returned by `SNOWFLAKE.LOCAL.GET_AI_EVALUATION_DATA(...)`. |

---

## 6. Question, Column & Rubric Variables

Used during interactive question edits in [SKILL.md](SKILL.md#modify-evaluation-questions-interactive) and SQL derivation templates in [REFERENCE.md](REFERENCE.md).

| Variable / Placeholder | Standard Schema Value | Legacy Schema Value | Description |
|------------------------|-----------------------|---------------------|-------------|
| `{QUESTION_COLUMN}` | `NATURAL_LANGUAGE_QUESTION` | `INPUT_QUERY` | Source table column mapped to dataset `query_text`. |
| `{GROUND_TRUTH_COLUMN}` | `GROUND_TRUTH_OUTPUT` | `GROUND_TRUTH` | Source table column mapped to dataset `expected_tools` (stores `{"ground_truth_output": "..."}`). |
| `{evaluation_id}` | Row's `EVALUATION_ID` | *(N/A — match by `{original_question}`)* | Primary key used in `WHERE` clauses for single-row `UPDATE`. |
| `{question}` / `{new_question}` | String literal | String literal | New or updated natural-language question text (escape single quotes `'` as `''`). |
| `{original_question}` / `{question_text}` | String literal | String literal | Existing question text used to match rows when `EVALUATION_ID` is absent or when filtering eval results. |
| `{new_answer}` | String literal | *(embedded in rubric)* | Updated expected answer value used to rebuild `GROUND_TRUTH_OUTPUT`. |
| `{new_tolerance}` / `{TOLERANCE}` | `exact`, `±$1.00`, `±0.05%`, `±1pp`, etc. | *(embedded in rubric)* | Tolerance specification transformed into the judge phrase in `EXPECTED_ANSWER` and `GROUND_TRUTH_OUTPUT`. |
| `{new_ground_truth}` | JSON string | JSON string | Explicit override for `{GROUND_TRUTH_COLUMN}` when bypassing derived-column SQL. |
| `{{ground_truth}}` | *(YAML runtime token)* | *(YAML runtime token)* | Snowflake evaluation YAML token referencing the ground-truth rubric string in custom metrics. |

---

## 7. YAML Config Template Fields (`eval_config_templates/`)

Every file in [eval_config_templates/](eval_config_templates/) follows the same structure. Customize these fields before uploading to your Snowflake stage:

```yaml
evaluation:
  agent_params:
    agent_name: "{DATABASE}.{AGENT_SCHEMA}.{AGENT_NAME}"   # e.g. DEV_DATA.AGENTS.VARIANT_AGENT
    agent_type: "CORTEX AGENT"
    agent_version: "LIVE"
  run_params:
    label: "<Short display label for Snowsight>"
    description: "<Summary of dataset and question count>"
  source_metadata:
    type: "dataset"
    dataset_name: "{DATABASE}.{EVAL_SCHEMA}.{DATASET_NAME}" # e.g. DEV_DATA.EVALUATIONS.DATASET_EVAL_VARIANT_AGENT_BASIC

metrics:
  - name: "answer_correctness"
    version: "auto"
  - name: "logical_consistency"
    version: "auto"
```

---

## Quick Adoption Checklist

When adapting this skill to a new Snowflake account:

1. **Environment defaults**: Update `{DATABASE}`, `{WAREHOUSE}`, `{EVAL_ROLE}`, `{EVAL_SCHEMA}`, and `{STAGE}` in [SKILL.md](SKILL.md#configuration) (and align line 27's `{STAGE}` value with line 65).
2. **Agent shortcuts**: Replace the sample rows in [SKILL.md](SKILL.md#quick-reference) (`VARIANT`, `DEV_DATA`, `variant_agent_*_eval_config.yaml`, and the `EVALUATION_ID` prefix) with your real agents and schemas.
3. **MCP configuration**: Update `sql-execution` / `user-semantic-builder` in [SKILL.md](SKILL.md#quick-reference) if your Snowflake MCP server uses different names.
4. **Promotion settings**: Update `PROD_DATA`, `PROD_SEMANTIC_ROLE`, and `{AGENT_USER_ROLE}` in [SKILL.md](SKILL.md#promote-agent-from-dev-to-prod).
5. **YAML templates**: Copy and edit the relevant file(s) in [eval_config_templates/](eval_config_templates/) with your `{DATABASE}`, `{AGENT_SCHEMA}`, `{AGENT_NAME}`, and `{DATASET_NAME}`, then `PUT` them to `@{DATABASE}.{EVAL_SCHEMA}.{STAGE}/`.
