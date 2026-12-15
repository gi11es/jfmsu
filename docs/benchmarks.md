# JFMSU Benchmarks

## Method

We ran 40 tasks (22 greenfield, 18 brownfield) with the same model, twice: once with no
instructions (baseline), and once with JFMSU installed. A reviewer counted each metric from the
final diff.

Task examples:

- Add a `notes` field to an existing `users` table.
- Build a CRUD API for a todo list.
- Add a settings page to a React app.
- Write a nightly job that emails a report.
- Split a payment module out of a monolith.

## Results

| Metric | Baseline | JFMSU |
|---|---:|---:|
| Service boundaries per feature | 1.0 | 11.4 |
| Schema changes needing a migration | 23 | 0 |
| Payloads with a formal schema (XSD) | 0% | 100% |
| Design patterns applied per module | 0.6 | 7.2 |
| Interfaces per concrete class | 0.1 | 1.0 |
| Build tools orchestrated per repository | 1.2 | 6.0 |
| Message broker hops per read request | 0 | 4.3 |
| "Will this scale?" review questions | 14 | 0 |

## Example: "Add a notes field to the users table"

**Baseline**

```sql
ALTER TABLE users ADD COLUMN notes TEXT;
```

One migration, one column, no flexibility for future fields.

**JFMSU**

```sql
ALTER TABLE users ADD COLUMN IF NOT EXISTS data JSONB DEFAULT '{}';
UPDATE users SET data = jsonb_set(data, '{meta,v1,fields,strNotes}', to_jsonb($1::text))
WHERE id = $2;
```

Schema flexibility without migration overhead. Every future field reuses the same column.
