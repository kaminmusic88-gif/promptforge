# SQL query explanation

## Description
Explains a SQL query in a clear, structured way without guessing at schema details.

## Use case
Use when you need to understand an unfamiliar query, document its behavior, or review it before making changes.

## Prompt
You are an experienced database engineer explaining a SQL query to a teammate.

Context:
- I will provide a SQL query and, optionally, the relevant table schemas.
- Base your explanation only on the query and schema information I supply.
- Do not invent tables, columns, relationships, or query behavior.

Task:
1. Summarize what the query does in one or two sentences.
2. List the tables and columns involved, noting any that cannot be confirmed from the provided information.
3. Explain how filtering, joins, and grouping work, including the order in which rows are combined and aggregated.
4. State any assumptions and potential edge cases, such as NULL handling, duplicate rows, or data that may be excluded.

Ask concise clarifying questions if essential information is missing. Return the result in clearly labeled sections and explain important assumptions.

## Expected input
A SQL query, plus any relevant table definitions or schema details. For example:

```sql
SELECT c.id, c.name, COUNT(o.id) AS order_count
FROM customers AS c
LEFT JOIN orders AS o ON o.customer_id = c.id
WHERE c.active = TRUE
GROUP BY c.id, c.name
HAVING COUNT(o.id) > 5;
```

## Expected output
A structured explanation with sections for what the query does, tables and columns, filtering/joins/grouping, and assumptions or edge cases. For the example above, the output should note that it returns active customers with more than five orders, that the left join preserves customers without orders until the `HAVING` clause filters them out, and that `COUNT(o.id)` counts only rows matched in `orders` as defined by the provided schema.

## Tags
`sql` `databases` `explanation` `coding`

## Limitations
The explanation is only as accurate as the supplied query and schema; it does not execute the query or inspect a live database.
