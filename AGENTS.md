# Objectiveweb DB — application development instructions

These instructions describe the 0.8.x implementation (PHP 8.2+, Doctrine DBAL 4.x). Inspect the installed version and the application's conventions before editing. Version 0.8 contains breaking changes from 0.7; do not use older Table HTTP-style CRUD helpers. The public contract is DB, Table, Query, Collection, Model and Expr; private SQL compiler helpers are not extension APIs.

## Application architecture and connection setup

Install `objectiveweb/db` with Composer and enable the PDO driver for the selected database. SQLite, MySQL 8.4 and PostgreSQL 16 are tested; PHP 8.2–8.4 are in CI. SQL Server has a driver mapping but is not in that matrix.

Configure DB in the application bootstrap, using trusted environment configuration and a least-privileged database account. Inject the shared DB into services/repositories rather than constructing connections inside controllers. For Objectiveweb Router/Dice:

```php
use Objectiveweb\DB;

$app->addRule(DB::class, [
    'shared' => true,
    'constructParams' => [
        getenv('DB_DSN'),
        getenv('DB_USER'),
        getenv('DB_PASSWORD'),
        ['charset' => 'utf8mb4', 'port' => 3306], // MySQL example
    ],
]);
```

Register the rule before routing and validate configuration at startup. DB creates its own Doctrine DBAL Connection; an independently registered PDO does not share its transaction. Use the same DB instance for related writes (including Auth and Table helpers).

Constructor: `new DB($dsn, $username, $password, $options)`. The DSN may be a PDO-style string such as mysql:dbname=app;host=db, pgsql:dbname=app;host=db, sqlite:/path/db.sqlite or sqlite::memory:, or a parsed URL array (scheme, host, path/dbname, user, pass, port). The string parser currently reads host/dbname/charset for non-SQLite connections; it does **not** forward port or arbitrary DSN attributes. Pass non-default port, TLS/driver options and other supported DBAL settings explicitly in the options array. Do not assume arbitrary DSN strings or raw URL strings work. Set charset appropriate to the database; the string parser otherwise defaults to utf8.

Use `['prefix' => 'app_']` for physical table prefixes. Structured methods accept logical table names; e.g. select('user') reads app_user with alias user. Joined tables are prefixed too. Raw query() SQL is not rewritten or automatically prefixed. Configure migration tooling with the same prefix. Treat schema/table names and prefix as trusted configuration; do not accept them from HTTP input.

## Choose the right API

| API | Use |
| --- | --- |
| DB | Explicit low-level queries, joins, counts, scalar insert IDs, affected-row counts |
| Table | Reusable entity configuration, CRUD, model mapping, pagination and inheritance |
| Query | Bind and execute SQL; consume result sets |
| Collection | Materialized page of rows/models with total and range metadata |
| Model | Optional data mapping and create/update normalization |
| Expr | Explicit trusted SQL expression in SELECT fields |

Keep controllers responsible for request validation, authentication/authorization, service calls and responses. Keep queries in services/repositories. Neither DB nor Table automatically enforces tenant isolation, ownership, soft deletion or business validation. Derive scope from the authenticated principal and validate before every read/write.

## Low-level CRUD contracts

```php
$id = $db->insert('items', ['name' => 'Item', 'account_id' => $accountId]);
$row = $db->select('items', ['id' => $id, 'account_id' => $accountId])->fetch();
$updated = $db->update('items', ['name' => 'Renamed'], [
    'id' => $id, 'account_id' => $accountId,
]);
$deleted = $db->delete('items', ['id' => $id, 'account_id' => $accountId]);
```

- insert(table, data) returns the driver's generated ID as string or null. Null does not prove insertion failed: a write may succeed without a retrievable generated ID. For natural/UUID keys use the known key and verify the actual database behavior. Empty insert data is rejected.
- update(table, data, where) and delete(table, where) return an integer affected-row count. An empty update payload is rejected. Update has no limit parameter. Always supply a restrictive filter; see mutation safety below.
- select(table, where, params) executes immediately and returns a Query holding its result. Do not call exec() again just to retrieve rows.
- count(table, where, params) executes a separate COUNT query, with join and group support. Grouped counts count groups, otherwise joined result rows; this is not necessarily a count of distinct base entities. Limit/offset are not applied to count.
- Affected rows depend on the driver and statement. Zero may mean no match or no actual change. Do not blindly interpret it as a missing row or failure. Use explicit conditions, unique constraints and appropriate checks for invariants.
- Values are bound; booleans in structured CRUD/filter helpers are converted to integers. Normalize dates, JSON, enums and other complex values explicitly. The library is not a general object/JSON persistence mapper.

## Filter grammar and mutation safety

Use associative WHERE arrays; all conditions are combined with AND. Null/empty array means no WHERE clause for low-level reads. Examples:

| Filter | Meaning |
| --- | --- |
| ['id' => 42] | equality |
| ['!status' => 'archived'] | not equal |
| ['name' => '%abc%'] | LIKE |
| ['!name' => '%abc%'] | NOT LIKE |
| ['id' => [1, 2, 3]] | IN |
| ['!id' => [1, 2, 3]] | NOT IN |
| ['deleted_at' => null] | IS NULL |
| ['!deleted_at' => null] | IS NOT NULL |
| ['id' => []] | always false (1=0) |
| ['!id' => []] | always true (1=1) |

A percent anywhere in a string triggers LIKE rather than exact equality. Underscores are also wildcards when LIKE is selected. For exact matching of arbitrary identifiers containing %, use a parameter-bound raw equality query. Do not use untrusted wildcard patterns for authorization, token, credential or identity lookups. Validate/limit search patterns and implement explicit escaping when literal search is required. NULL inside IN/NOT IN has SQL three-valued semantics; use explicit null checks instead.

There is no general OR/nested-condition/comparison-operator grammar or Expr support in WHERE values. Do not invent keys such as age>, OR or raw numeric clauses. Use parameterized SQL for comparisons, OR, subqueries and other complex predicates. Raw string WHERE arguments are not accepted.

**Always validate write scope in the application.** Low-level DB update/delete reject a missing WHERE clause, not an overly broad predicate (e.g. negated empty list or nullable column). Inherited Table writes resolve matching IDs first and can perform broad writes even with an empty filter. Reject empty or unrestricted mutation filters explicitly, and never merge arbitrary request fields into trusted tenant/ownership conditions. If intentional bulk maintenance is required, use a separately authorized service/job, preview target counts, audit the operation and test rollback.

## Query options, joins and SQL expressions

```php
$rows = $db->select('items', ['items.account_id' => $accountId], [
    'fields' => ['items.id', 'items.name', 'category_name' => 'c.name'],
    'join' => [
        [
            'type' => 'left',
            'table' => 'category',
            'alias' => 'c',
            'on' => 'c.id = items.category_id',
        ],
    ],
    'order' => [['items.name', 'ASC'], ['items.id', 'DESC']],
    'limit' => 20,
    'offset' => 0,
])->all();
```

- fields accepts an array or comma-separated string of identifiers; associative keys supply aliases. Use explicit projections, especially on joins, to avoid ambiguous columns/duplicate names and exposing secrets. Use arrays when expressions contain commas.
- Supported parsed expressions include COUNT/SUM/AVG/MIN/MAX with a single identifier or *, GROUP_CONCAT([DISTINCT] identifier), limited COUNT(CASE WHEN identifier IS [NOT] NULL THEN integer [ELSE integer] END), and COALESCE with identifier arguments. SQL support varies by database. COUNT with ELSE 0 counts those rows too; omit ELSE to count only matching rows.
- `Expr::raw('...')` in fields inserts trusted SQL as written. It does not bind or sanitize the expression. Do not pass request values to it. For complex expressions needing runtime values, use raw parameterized SQL instead.
- group accepts a comma-separated identifier string or array. order accepts a field/direction string, comma-separated pieces, [field, direction] or a list of such pieces. Supports IS NULL / IS NOT NULL order expressions and ASC/DESC. Always choose allowed fields and directions server-side and add a unique tie-breaker for stable pagination.
- limit and offset are integer-cast; validate non-negative bounds and cap page sizes yourself. Offset is emitted only if limit is supplied. There is no generic HAVING/DISTINCT/UNION option; use explicit SQL where needed.
- Prefer structured joins (inner, left, right, full, cross). Legacy maps use keys such as 'left:category c' or 'category' and an ON expression as value. The old *category syntax is unsupported. Cross joins need no ON condition; their cardinality can grow rapidly.
- **ON conditions are raw SQL strings**, even in structured joins. Raw join-list strings are rejected, but ON expressions are appended without parameterization. Keep them code-defined; never interpolate untrusted input. Table/field identifier syntax checks do not authorize access to particular tables or columns.
- Use tested dialect features; FULL OUTER JOIN is PostgreSQL-only in the current test matrix, and RIGHT JOIN is not exercised on SQLite. GROUP_CONCAT and other functions are not translated between dialects.

## Raw SQL and Query execution

```php
$query = $db->query(
    'SELECT id, name FROM items WHERE account_id = :account AND id = :id'
);
$query->bind('account', $accountId)->bind('id', $itemId);
$query->exec();
$row = $query->fetch();
```

Use named placeholders and bind() or exec(['account' => ..., 'id' => ...]). Values passed to exec override stored bindings for that execution; bind values persist on the Query object. Prefer a new Query per operation. query() only constructs a Query; its optional variadic arguments are passed to sprintf(), **not SQL parameter binding**. Never use that formatting API with untrusted values. Identifiers cannot be bound as values; choose them from application-owned allowlists.

Query::exec() returns DBAL's rowCount for recognized result-set statements and affected rows for other statements. Result-set detection uses the first keyword (SELECT, SHOW, DESCRIBE, PRAGMA or WITH); it does not parse arbitrary SQL. Leading comments, EXPLAIN, VALUES or DML RETURNING may not be recognized as result sets. WITH is always classified as a result-set query. Do not assume portable support for such statements without testing; use suitable explicit DBAL integration if necessary.

fetch() returns the next associative row or false; all() returns the remaining rows; map(field) consumes remaining rows keyed by the selected field, overwriting duplicate keys and throwing InvalidQueryException for missing keys. These consume the cursor; they do not reexecute or rewind it. Use count() or SQL COUNT for reliable totals, not SELECT rowCount. Reexecuting frees the previous result. Fetch large results in bounded batches instead of materializing unrestricted all() arrays.

debug(true) logs generated SQL; Query::debugSql holds the SQL text (typically placeholders, not bound values). Avoid sensitive SQL/log content in production, including raw literals. Do not return SQL or database exception details to HTTP clients.

## Table CRUD and pagination

```php
$table = $db->table('items', ['pk' => 'id']);
$inserted = $table->insert(['name' => 'New item', 'account_id' => $accountId]);
$id = $inserted['id'] ?? null;
$page = $table->select(
    ['account_id' => $accountId],
    ['sort' => [['name', 'ASC'], ['id', 'ASC']], 'range' => [0, 19]]
);
$updated = $table->update(['id' => $id, 'account_id' => $accountId], ['name' => 'New name']);
```

| Method | Return contract |
| --- | --- |
| insert(array or Model) | PK map such as ['id' => '1'] or null |
| get() / get(array filter) | Collection |
| get(scalar key) | One array/model or NotFoundException (404) |
| select(filter, params) / findBy(field, value) | Collection |
| update(key or filter, data) | ['updated' => int] |
| delete(key or filter) | int |

Table methods are insert(), select(), get(), findBy(), update(), delete(); there are no index(), post() or put() methods in v0.8. Table::update() takes conditions first; DB::update() takes data first. Table::get(scalar) is a primary-key lookup, not a scoped lookup. Its params.filter is not applied on that path; use select() with both ID and authorized scope when ownership matters.

Table supports configured fields, joins, group, model, extends and pk. Per-call select params support fields, filter, sort, range, join, group. Do not assume low-level limit/order/offset/lock options are forwarded by Table; Table translates sort/range and does not forward lock. For locking use DB::select directly inside a transaction.

**Filter precedence:** select($filter, ['filter' => ...]) merges arrays with the second filter winning duplicate keys. It accepts JSON-encoded filter/range for convenience, but invalid JSON filters may silently become empty. Never pass raw query parameters through. Construct an allowlisted filter and enforce tenant/owner conditions last in a single validated array; do not permit negated/differently qualified keys or arbitrary field selection. Use the same policy for findBy, sort, fields, joins and grouping. Validate range as two integers, 0 <= start <= end, with a maximum page size. Without range, Table returns all matching rows.

Ranges are zero-based and inclusive: [0, 19] requests 20 rows. Table::select performs a data query and separate count (even without pagination); concurrent changes may cause inconsistent totals. Joins can duplicate rows, and group changes counting semantics. For large data, avoid unbounded lists and use appropriate indexes, stable ordering and keyset pagination via explicit SQL when needed.

Collection implements ArrayAccess, Countable, IteratorAggregate and JsonSerializable. count($collection) is page length; total() is total matched rows; data() returns materialized rows, data(index) a row; contentRange() returns e.g. items 0-19/100 or items */100 for an empty page. render() and JSON serialization return only data, not metadata. Build an explicit pagination envelope or set Content-Range deliberately in HTTP code (including CORS exposure if needed). Iteration and offsets permit mutation/by-reference access; metadata is not recalculated when data is changed. Prefer treating query results as read-only.

A Table subclass can define its logical name and configuration:

```php
use Objectiveweb\DB\Table;

class ItemTable extends Table
{
    protected ?string $table = 'items';
    protected ?array $params = [
        'pk' => 'id',
        'join' => [],
        'group' => null,
        'fields' => ['*'],
        'model' => null,
        'extends' => null,
    ];
}

$table = $db->table(ItemTable::class);
```

For a subclass with predefined params the base constructor does not merge defaults; provide the complete required configuration. DB::table(className, params) constructs the subclass with DB only; additional params are ignored in that path.

## Model mapping and validation

Models are optional; they are not active records or a full ORM. Table maps rows to new Model instances with an array constructor and normalizes write payloads only when a model class is configured. DB-level CRUD bypasses model normalization.

```php
use Objectiveweb\DB\Model;

class ItemModel extends Model
{
    protected static array $validFields = ['id', 'name', 'quantity'];
    protected static array $creationRules = [
        'name' => ['required' => true, 'type' => 'string', 'min' => 1, 'max' => 100],
        'quantity' => ['required' => true, 'filter' => FILTER_VALIDATE_INT, 'min' => 0],
    ];
    protected static array $updateRules = [
        'name' => ['required' => true, 'type' => 'string', 'min' => 1, 'max' => 100],
        'quantity' => ['required' => true, 'filter' => FILTER_VALIDATE_INT, 'min' => 0],
    ];
}

$table = $db->table('items', ['model' => ItemModel::class]);
```

The application must still supply/allowlist trusted ownership fields in its actual model and payload. validFields filters both read hydration and write payloads; an empty list permits all fields. Unknown fields are silently dropped, not rejected. Include required read fields (such as the PK), but separately forbid changes to IDs, owner fields, roles and other protected attributes. Do not pass an entire request or hydrated model blindly to update().

Creation checks required fields; update validates only supplied fields and falls back to creationRules if updateRules is empty. Rules support required, nullable, PHP filter/filter_options/filter_flags, custom validate, type, enum, pattern, min/max. Custom validators receive (value, field, data, isCreate); false or a nonempty error string rejects. The data array is normalized incrementally, not necessarily fully normalized. ModelValidationException is thrown on invalid/empty normalized payload.

Important limitations:
- Null bypasses remaining rules unless required is true and nullable is false; nullable=false alone does not reject null.
- PHP filters reject both null and false results; FILTER_VALIDATE_BOOLEAN can reject valid false. Validate booleans explicitly or use a custom validator with type bool.
- Unknown type names are not rejected; supported types are int/integer, float/double, numeric, string, bool/boolean, array. min/max use numeric comparison and string byte length, including both checks for numeric strings.
- Hydration/fill does not run validation rules. Public typed property assignment may fail while the raw attribute is retained; direct public property writes can diverge from toArray()/JSON, which serialize attributes. Prefer attributes/fill with explicitly validated data.
- Model rules are not authorization or database constraints. Enforce domain invariants and DB constraints in application services. Convert known validation failures to safe client errors (e.g. 422).

## Transactions, concurrency and connection health

```php
$result = $db->transaction(function (DB $db) use ($accountId, $itemId) {
    $row = $db->select('items', [
        'id' => $itemId, 'account_id' => $accountId,
    ], ['lock' => 'update', 'limit' => 1])->fetch();

    if ($row === false) {
        throw new \RuntimeException('Item not found', 404);
    }

    // Validate current state, write related records using this same DB.
    return $db->update('items', ['status' => 'approved'], [
        'id' => $itemId, 'account_id' => $accountId,
    ]);
});
```

This locking example targets MySQL/PostgreSQL. DB::transaction starts a transaction, invokes the callback with the same DB, commits and returns its result. Any Throwable triggers rollback and is rethrown; rollback failure becomes TransactionException. Returning false/null does NOT roll back: throw when the operation must fail. Manual beginTransaction(), commit(), rollBack() are available; prefer the callback helper.

DBAL 4 uses savepoints for nested transactions; tested nested helper calls can roll back an inner failure while an outer transaction continues if the error is handled. Uncaught inner errors roll back the outer operation. A nested success is not independently durable. Do not mix another PDO/connection, DDL with implicit commits or manual commits inside a transaction callback. Do not terminate with Router::respond(), redirect() or exit() from a transaction callback; respond after it completes.

- Keep transactions short; do not hold locks during external HTTP/email calls. Use transactional outbox/idempotency where external delivery or retries are needed; DB rollback cannot undo external side effects.
- Row locks: true/update/for update -> FOR UPDATE; share/for share -> FOR SHARE. SQLite does not support these clauses. The library emits SQL and does not choose a dialect-specific locking alternative. Use the correct concurrency strategy and test it on the production engine.
- Read-modify-write invariants require locks, atomic conditional updates or constraints. A transaction alone does not prevent races; choose isolation semantics and handle deadlock/serialization failures at the application boundary. Never blindly retry a non-idempotent write or ambiguous commit.
- ensureConnection() probes SELECT 1 and reconnects only on recognized connection loss; reconnect() closes/replaces the underlying connection. Neither is automatically called by ordinary CRUD. Use between independent jobs in long-running workers, never inside an active transaction. Recreate existing Query objects after reconnect; they retain the old connection. Reconnection discards transaction/session state and destroys an in-memory SQLite database on connection close.
- isConnectionLost() recognizes DBAL ConnectionLost and some message patterns (including 2006); it is a heuristic, not permission to replay writes.

## Table inheritance

Use extends for a one-to-one base/child representation, not arbitrary joins:

```php
$table = $db->table('item_detail', [
    'pk' => 'id',
    'extends' => [
        'table' => 'item_base',
        'fields' => ['name', 'kind'],
        'key' => 'id',
    ],
    'fields' => ['item_detail.id', 'item_base.name', 'item_base.kind', 'item_detail.value'],
]);
```

The configured child PK joins to extends.key on the base (default id). Base fields determine how payloads are split and how unqualified WHERE keys are resolved; other keys refer to the child. Explicit qualification is useful for ambiguous fields. Default joins include the base join; per-call joins merge with defaults.

Insert shares the resolved ID across both tables; update/delete resolve matching child IDs through joins and write to both tables in a transaction. Update/delete return the maximum affected count across the two tables, not the sum. Delete removes child rows before base rows. Ensure both rows belong exclusively to the same entity; add unique keys, referential constraints and indexes. Protect primary keys from mutation.

Do not assume inherited inserts always create a complete pair: generated-ID discovery can return null without throwing, and unusual/custom key configurations can require a different insert order. Check returned keys and verify both rows within an outer transaction, throwing if invariants are not met. Test explicit/generated/custom keys, parent-child constraints and rollback on your actual database.

Inherited update/delete with empty filters can resolve every child ID; guard them explicitly. The ID lookup is not automatically locked; use appropriate concurrency controls for mutable predicates. Large bulk operations can materialize large ID lists.

## Exceptions and API integration

DBException extends RuntimeException. InvalidQueryException reports invalid grammar/configuration; ModelValidationException reports model normalization failures; NotFoundException is used by missing scalar Table::get (404); TransactionException wraps transaction-operation failures (500). DBAL/driver exceptions can also propagate directly. Not every library exception has an HTTP status.

Map expected application validation errors, missing records and known constraint conflicts to the appropriate 4xx response. Do not map every DB error to a 400 or 404, hide infrastructure failures or return SQL/driver messages. Router v3 defaults to redacted 5xx errors; a custom exception serializer must retain that safety. Keep database credentials, raw rows containing secrets and bound values out of logs and public DTOs.

## Migrations and deployment

Use the host application's migration tooling (Phinx is suggested but not a runtime dependency). DB/Table/Model do not generate or evolve schemas. Keep migrations in version control, never edit an already-applied shared migration, check status before rollback, and use a new forward migration for corrections. Verify migration paths, prefixes and environment selection before running. Never run destructive tests/migrations against production.

Define appropriate types, defaults, foreign keys, unique constraints and indexes in migrations. Use transactions where the database supports transactional DDL; MySQL DDL can implicitly commit. For production schema changes, plan backup/restore, lock impact, data backfill and compatible application rollout. Configure timezone consistently (DB::now() formats PHP's current local date/time, not a DB clock or UTC guarantee).

## Testing and release checklist

Library tests: `vendor/bin/phpunit --testsuite sqlite` after composer install. For all database engines use `./scripts/test-docker.sh` (MySQL 8.4, PostgreSQL 16, PHP 8.4 test container); or TEST_DB_DRIVER and the matching MYSQL_TEST_*/PGSQL_TEST_* environment variables with the named suites. CI exercises PHP 8.2–8.4 on all three engines and lowest compatible dependencies on SQLite. Test against the production engine, not only SQLite.

For application changes, verify:
- Shared connection/configuration, non-default port, prefix consistency, charset and schema constraints.
- Parameter binding, literal percent/underscore identifiers, null/empty IN and NOT IN, allowlisted identifiers, trusted joins/expressions, tenant filters that cannot be overridden.
- CRUD return values, missing versus unchanged records, natural/UUID keys, pagination totals and stable sort, duplicate joins, bounded reads.
- Model create/update validation, null/false values, protected fields, serialization, and handling of DBAL exceptions.
- Transaction commit/rollback (including nested operations), concurrent writes, row locks on supported databases, inherited empty-filter rejection and atomic parent/child operations.
- Worker reconnect between jobs, no sensitive SQL/errors in responses, migration rollout/rollback, and no hidden side effects before commit.

Read the matching installed package documentation when crossing boundaries: vendor/objectiveweb/router/AGENTS.md for HTTP dispatch and response handling; vendor/objectiveweb/auth/AGENTS.md for identity, credential and relationship ownership. Auth uses DBAuth with logical tables, Table CRUD contracts, Collection pagination and shared transactions. Keep application-owned relations in application services; do not bypass Auth lifecycle safeguards through raw DB updates.

References: [README](README.md), [DB](src/DB.php), [Table](src/DB/Table.php), [Query](src/DB/Query.php), [Model](src/DB/Model.php), [Collection](src/DB/Collection.php), [Expr](src/DB/Expr.php), [exceptions](src/DB/Exception/), [tests](test/) and [CI](.github/workflows/ci.yml).
