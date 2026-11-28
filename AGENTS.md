# Objectiveweb DB Instructions

## Objectiveweb DB Rules
- When using a DI container, configure `Objectiveweb\DB` with the host application’s database settings and inject it into services. Register `PDO` separately if the application needs direct PDO access.
- Prefer the service layer for database access; controllers orchestrate only.
- Prefer associative arrays for `DB::select()` filters so scalar values are bound as parameters.
- Filter behavior:
  - `['field' => '%abc%']` -> `LIKE`
  - `['field' => null]` -> `IS NULL`
  - `['field' => [1,2,3]]` -> `IN (...)`
- Supply a restrictive filter for every update and delete. Use `DB::update($table, $data, $where)` and `DB::delete($table, $where)`.
- A join map can use entries such as `['*category' => 'category.id = item.category_id']`.

## Service Query Patterns
- Use `DB::select($table, $where, $params)` for reads. Set `fields`, `join`, `group`, `order`, `limit`, and `offset` as needed.
- Use `$db->table($name, $params)` for table-level CRUD helpers such as `index($params)`, `get($key)`, `post($data)`, and `put($key, $data)`. The `index()` helper accepts `filter`, `sort`, and `range` parameters.
- Keep business validation in services before `insert()` or `update()`.
- For multi-step writes, use `$this->db->transaction(function (DB $db) { ... });`.

## Database Migrations
- Use the host application’s migration tooling and conventions. Check migration status before rolling back, and preserve migrations already applied in shared environments.

## Related Objectiveweb package instructions

For work that crosses package boundaries, read the relevant package instructions first (paths are relative to the host application root):

- `vendor/objectiveweb/router/AGENTS.md`
- `vendor/objectiveweb/db/AGENTS.md`
- `vendor/objectiveweb/auth/AGENTS.md`
