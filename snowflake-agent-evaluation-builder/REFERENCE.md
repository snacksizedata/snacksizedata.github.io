# Agent builder — SQL reference

Load this file when generating **derived-column SQL** (`EXPECTED_ANSWER`, `GROUND_TRUTH_OUTPUT`) or bulk regenerates. Behaviour and workflows live in [SKILL.md](SKILL.md).

## Formatted tolerance CASE

Reuse this expression wherever a formatted tolerance phrase is needed. In `UPDATE`/`SET`, reference the **`TOLERANCE` column**:

```sql
CASE
  WHEN TOLERANCE = 'exact' THEN 'Accept only exact values.'
  WHEN TOLERANCE LIKE '±$%' THEN 'Accept values within ' || TOLERANCE || ' and harmless display rounding.'
  WHEN TOLERANCE LIKE '±%pp' THEN 'Accept values within ' || TOLERANCE || ' percentage points and harmless display rounding.'
  WHEN TOLERANCE LIKE '±%' AND TOLERANCE NOT LIKE '%pp' THEN 'Accept values within ' || TOLERANCE || ' percent and harmless display rounding.'
  ELSE 'Accept values within ' || TOLERANCE || '.'
END
```

For **single-row** updates with literal `{new_tolerance}`, replace every `TOLERANCE` in the `CASE` with `'{new_tolerance}'` (quoted literal).

**Custom rubrics** — some rows use a non-standard `EXPECTED_ANSWER` (e.g. `Accept only exact group order and values.`). When updating those rows, preserve the custom phrase if `TOLERANCE` is still `exact` and the user did not ask to reset it.

## Derived columns

**`EXPECTED_ANSWER`** — assign the formatted tolerance CASE (above).

**`GROUND_TRUTH_OUTPUT`** — single-key JSON; repeat the formatted tolerance CASE inline (do not reference `EXPECTED_ANSWER` in the same `SET` clause):

```sql
OBJECT_CONSTRUCT(
  'ground_truth_output', ANSWER || ' ' || <formatted tolerance CASE>
)::VARCHAR
```

## Single-row UPDATE (answer and/or tolerance)

Substitute `{database}`, `{schema}`, `{eval_table}`, `{evaluation_id}`, `{new_answer}`, `{new_tolerance}`. Escape `'` in literals as `''`.

```sql
UPDATE {database}.{schema}.{eval_table}
SET
  ANSWER = '{new_answer}',
  TOLERANCE = '{new_tolerance}',
  EXPECTED_ANSWER = CASE
    WHEN '{new_tolerance}' = 'exact' THEN 'Accept only exact values.'
    WHEN '{new_tolerance}' LIKE '±$%' THEN 'Accept values within ' || '{new_tolerance}' || ' and harmless display rounding.'
    WHEN '{new_tolerance}' LIKE '±%pp' THEN 'Accept values within ' || '{new_tolerance}' || ' percentage points and harmless display rounding.'
    WHEN '{new_tolerance}' LIKE '±%' AND '{new_tolerance}' NOT LIKE '%pp' THEN 'Accept values within ' || '{new_tolerance}' || ' percent and harmless display rounding.'
    ELSE 'Accept values within ' || '{new_tolerance}' || '.'
  END,
  GROUND_TRUTH_OUTPUT = OBJECT_CONSTRUCT(
    'ground_truth_output', '{new_answer}' || ' ' || CASE
      WHEN '{new_tolerance}' = 'exact' THEN 'Accept only exact values.'
      WHEN '{new_tolerance}' LIKE '±$%' THEN 'Accept values within ' || '{new_tolerance}' || ' and harmless display rounding.'
      WHEN '{new_tolerance}' LIKE '±%pp' THEN 'Accept values within ' || '{new_tolerance}' || ' percentage points and harmless display rounding.'
      WHEN '{new_tolerance}' LIKE '±%' AND '{new_tolerance}' NOT LIKE '%pp' THEN 'Accept values within ' || '{new_tolerance}' || ' percent and harmless display rounding.'
      ELSE 'Accept values within ' || '{new_tolerance}' || '.'
    END
  )::VARCHAR
WHERE EVALUATION_ID = '{evaluation_id}';
```

Add `NATURAL_LANGUAGE_QUESTION = '{question}'` to `SET` when the question text changes too.

## Bulk regenerate (all rows)

Preview `COUNT(*)` and one sample row before running. No `WHERE` clause.

```sql
UPDATE {database}.{schema}.{eval_table}
SET
  EXPECTED_ANSWER = CASE
    WHEN TOLERANCE = 'exact' THEN 'Accept only exact values.'
    WHEN TOLERANCE LIKE '±$%' THEN 'Accept values within ' || TOLERANCE || ' and harmless display rounding.'
    WHEN TOLERANCE LIKE '±%pp' THEN 'Accept values within ' || TOLERANCE || ' percentage points and harmless display rounding.'
    WHEN TOLERANCE LIKE '±%' AND TOLERANCE NOT LIKE '%pp' THEN 'Accept values within ' || TOLERANCE || ' percent and harmless display rounding.'
    ELSE 'Accept values within ' || TOLERANCE || '.'
  END,
  GROUND_TRUTH_OUTPUT = OBJECT_CONSTRUCT(
    'ground_truth_output', ANSWER || ' ' || CASE
      WHEN TOLERANCE = 'exact' THEN 'Accept only exact values.'
      WHEN TOLERANCE LIKE '±$%' THEN 'Accept values within ' || TOLERANCE || ' and harmless display rounding.'
      WHEN TOLERANCE LIKE '±%pp' THEN 'Accept values within ' || TOLERANCE || ' percentage points and harmless display rounding.'
      WHEN TOLERANCE LIKE '±%' AND TOLERANCE NOT LIKE '%pp' THEN 'Accept values within ' || TOLERANCE || ' percent and harmless display rounding.'
      ELSE 'Accept values within ' || TOLERANCE || '.'
    END
  )::VARCHAR;
```

After bulk regenerate, [republish the dataset](SKILL.md#republish-and-run) before the next evaluation run.
