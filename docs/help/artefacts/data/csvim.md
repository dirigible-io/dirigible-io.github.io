---
title: CSVIM artefact
description: Bulk CSV import model. Synchronizer CsvimSynchronizer.
---

# CSV import model - `*.csvim` + `*.csv`

The `*.csvim` file is the **import model**: it lists CSV files to load, the target table for each, column mappings, and transformations. The matching `*.csv` files hold the data. Synchronizer: `CsvimSynchronizer` (`components/data/data-csvim`).

## File format

```json
{
    "files": [
        {
            "name": "COUNTRY",
            "table": "COUNTRY",
            "schema": "PUBLIC",
            "file": "data/COUNTRY.csv",
            "header": true,
            "delimField": ",",
            "delimEnclosing": "\"",
            "distinguishEmptyFromNull": false,
            "keys": [
                { "column": "ID", "values": [] }
            ],
            "version": "1.0.0"
        }
    ]
}
```

## Fields

| Field | Notes |
| ----- | ----- |
| `name`             | Logical entry name. |
| `table`            | Target table. |
| `schema`           | Target schema (optional, dialect-dependent). |
| `file`             | Path to the CSV, relative to the project root. |
| `header`           | `true` if the first CSV row is the column list. |
| `delimField`       | Field delimiter. |
| `delimEnclosing`   | Field-quote character. |
| `distinguishEmptyFromNull` | `true` -> empty string stays empty; `false` -> empty -> `NULL`. |
| `keys`             | Composite primary key spec for idempotent re-imports. |
| `version`          | Caller-managed version label. |

## Optional seed packs

A file entry can be an **optional seed pack**: a larger reference data set (a country's settlements, a bank list) that a tenant imports only when its Owner chooses it.

```json
{
    "table": "COUNTRIES_CITY",
    "schema": "PUBLIC",
    "file": "/countries/data/cities-de.csv",
    "header": true,
    "useHeaderNames": true,
    "delimField": ",",
    "delimEnclosing": "\"",
    "optional": true,
    "pack": "cities-de",
    "label": "Germany - municipalities"
}
```

| Field | Notes |
| ----- | ----- |
| `optional` | `true` -> the file is not imported on synchronization unless the tenant has chosen its pack. Absent -> imported into every tenant, as before. |
| `pack`     | Required with `optional`. The id a tenant chooses the pack by: letters, digits, `.`, `_`, `-`, up to 100 characters. Several files (a table and its `_LANG` translations) form one pack by naming the same id; they are imported in the order the `.csvim` lists them. |
| `label`    | How the pack reads to the tenant's Owner. Defaults to the pack id. |

A `pack` or `label` on a file that is not `optional` is refused when the `.csvim` is parsed.

- **Choosing a pack.** The Owner of a tenant (or an administrator or operator) sees the optional packs of the installed projects under **Settings -> Data packs**, with each pack's row count, and starts an import there. The same is available over REST: `GET /services/core/seed-packs` lists the packs with where the current tenant's import of each stands, and `POST /services/core/seed-packs/{pack}/import` starts one (`202`). No route takes a tenant: it is always the caller's current tenant.
- **The import** runs in the background, for that tenant only, and reports its progress (`rowsDone` of `rowsTotal`). It is create-if-absent like every seed: a row whose key already exists is left alone. Two imports of the same pack of one tenant never run at once (`409`); an imported pack is not imported again (`409`). A failed import can be started again; the rows already imported are kept.
- **Later releases.** A completed import is the tenant's choice, recorded per tenant. From then on every synchronization treats the pack like any other seed for that tenant, so rows a later release adds to the pack reach it, and rows the tenant has edited stay as they are. Tenants that did not choose the pack never get its rows.
- **No removal.** A pack, once imported, stays: business data may refer to its rows.

Give every row of a pack a stable key that does not depend on the tenant or on the order packs are imported in (for example a national settlement code), so a place shipped both in a default seed and in its country's pack is stored once.

## Demo seeds: import only into empty tables

A `.csvim` can declare `"importInto": "emptyTables"` beside `files`:

```json
{
  "importInto": "emptyTables",
  "files": [ ... ]
}
```

A demo seed carries fixed ids and imports create-if-absent, so a demo child row whose own id is free would be inserted under a parent id that belongs to a tenant's own record. With the key, the **first** synchronization of the `.csvim` for a tenant decides, once:

- **A target table of any of its files already holds rows:** the whole `.csvim` is skipped for that tenant - nothing is inserted into any of its tables, one `SKIPPED` line is logged with the reason (the artefact is not `FAILED`) - and it stays skipped on every later synchronization of that tenant, even when the `.csvim` or its CSV files change.
- **Every target table is empty:** the `.csvim` is imported as usual. From then on the rows are the tenant's own data, and later changes are imported create-if-absent as for any `.csvim`.

The decision is recorded per tenant before the import starts, so retrying a failed import is not mistaken for a tenant that holds data. The only value is `emptyTables`; any other is refused when the `.csvim` is parsed. Absent, the `.csvim` is imported into every tenant, as before.

### Tables of another `.csvim`: `alsoEmpty`

The check covers only the tables of the `.csvim`'s own files. A child demo `.csvim` (for example invoices) whose own tables are empty would still be imported although its parent `.csvim` (customers, in another module) was skipped because the tenant has its own customers - the invoices would point at customers that do not exist. List the parent tables beside `importInto`:

```json
{
  "importInto": "emptyTables",
  "alsoEmpty": ["CUSTOMERS_CUSTOMER"],
  "files": [ ... ]
}
```

The `.csvim` is then imported for a tenant only when its own tables **and** every listed table are empty in that tenant's schema; otherwise it is skipped for the tenant, with the same once-and-for-all decision.

One case is not counted against it: a listed table whose rows come from the parent demo itself. When another `.csvim` with `importInto: emptyTables` imports into the listed table and was imported for the tenant, the listed table counts as empty, so the outcome does not depend on the order the two `.csvim` files are synchronized in - the child follows its parent's decision whether it is synchronized before it, together with it or after it. Rows a `.csvim` without `importInto` put in a listed table are the tenant's data like any other.

Each tenant is checked in its own schema, and a table name is written as in the `table` of a file entry. A listed table is looked up in the schema of the `.csvim`'s first file; a table that does not exist fails the check with its name and the `.csvim` is retried, it never counts as empty. `alsoEmpty` is read only together with `importInto`; without it the `.csvim` is refused when parsed.

## Reconciliation

On CREATE / UPDATE the synchronizer loads each referenced CSV into the target table. Re-imports use `keys` to decide insert vs update. DELETE removes the imported rows when the artefact is deleted.

## Editor

CSVIM has a dedicated editor in the IDE - see [`/help/ide/editors/csv-and-csvim`](/help/ide/editors/csv-and-csvim).

## Tenant isolation

CSV imports land in the **tenant-isolated** data source. Multi-tenant deployments get one materialised copy of the data per tenant.

## See also

- [Table](/help/artefacts/data/table)
- [Schema](/help/artefacts/data/schema)
- [Data transfer](/help/operate/data-transfer)
