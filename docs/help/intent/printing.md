---
title: Printing and documents
description: How an intent generates printable documents - the .print template, the doc/ CMS-seed folder, the relation-aware print feeder, customization and multi-language.
---

# Printing and documents

A document (header-items) entity - one with an `*Item` composition child, like `SalesInvoice` + `SalesInvoiceItem` - gets a **printable document template** on Generate. The template is written in the document-template DSL (a small XML-like layout language), seeded into the CMS, and rendered to PDF on demand from the entity's own data.

## The generated `.print` template

`PrintIntentGenerator` emits one template per document master, at the exact path it must occupy in the CMS, under the project's `doc/` folder:

```
doc/Templates/<Entity>/Print/en/standard.print
```

The master is detected exactly like the document layout in the [entity generator](/help/intent/generators) - an entity that is the composition parent of a child named `*Item`. The generated template is a complete starting point: a humanized title, the document number subtitle, the header fields, an items table, and a totals footer.

**It is generated once and never regenerated over.** Like the developer-owned `.settings` file, the template is written *create-if-absent*: a later Generate leaves an existing file untouched. This is deliberate - a printed business document is a formatted, audited artifact you adapt by hand, and a newly added model field must **not** silently appear on an already-designed invoice. Treat the generated file as a per-tenant starting layout to adapt, not a finished document.

## The document-template DSL

The template is a tree of layout tags. The ones you will use most:

| Tag | Purpose |
| --- | --- |
| `<page width height padding>` | the page box |
| `<header>` / `<footer>` | rendered once, top and bottom |
| `<section>` / `<stack>` | a vertical block of content |
| `<row>` | side-by-side columns, one per child `<stack width="...">` |
| `<field label="...">` | a labelled value |
| `<text style="title\|subtitle\|caption" align="...">` | free text |
| `<table source="items">` + `<column width label>` | the line-items table |
| `<total align="right">` | the emphasized document total |
| `<line/>` | a horizontal rule |
| `<if source="...">` | keep the children only when the value is present |
| `filter="..."` / `match="..."` | row filtering on `table`/`for`, value matching on `if` |

Values are Mustache placeholders. A two-column header with the seller on the left and invoice meta on the right:

```xml
<header>
  <row>
    <stack width="55%">
      <text style="title">{{document.Organization}}</text>
      <text>{{document.Organization.Address}}</text>
    </stack>
    <stack width="45%">
      <text align="right" style="title">INVOICE</text>
      <field align="right" label="No">{{document.Number}}</field>
      <field align="right" label="Date">{{document.Date}}</field>
    </stack>
  </row>
  <line/>
</header>

<table source="items">
  <column width="4*" label="Description">{{Name}}</column>
  <column width="*" align="right" label="Qty">{{Quantity}}</column>
  <column width="1.5*" align="right" label="Net">{{Net}}</column>
</table>
```

Decimal values print in the money pattern (`### ### ### ##0.00`); an unresolved placeholder renders empty (a printout never shows raw braces). Wrap an optional field in `<if source="...">` so its label does not print when the value is blank.

### Alternative operands - a fallback inside the placeholder

A placeholder may list several paths separated by a vertical bar, and the **first one resolving to a non-blank value wins**, left to right:

```xml
<field label="Customer">{{document.Customer.NameLocal|document.Customer.Name}}</field>
```

Every operand obeys the same path rules as a single one (the `document.` and `items.` scopes, and the row scope inside a table). "Blank" means null, missing, or whitespace-only. Any number of operands is allowed, and that is the whole grammar: no literals, no expressions.

The **last** operand is rendered whatever it holds, so a lone path behaves exactly as it always has and all-blank alternatives render empty. An existing template is therefore byte-identical until it adopts the syntax.

This exists because an optional twin field is the normal shape of business data. A partner record may carry a locally registered `NameLocal` next to the canonical `Name`, filled for some partners and not for others; without a fallback the template has to pick one, and every record that happens to have the other filled prints a hole in a legal document.

### Row filtering - grouped tables over one collection

A `table` (or a row-expanding `for`) can filter the collection it renders - a declarative value match, never an expression: `filter="<path>"` keeps the rows whose path, resolved in the row's own scope, is truthy, and adding `match="A | B"` keeps only the rows whose value equals one of the `|`-separated literals. The same `match` on an `<if>` compares its resolved `source` against the listed values instead of testing truthiness.

One fed collection can this way render into several purpose-grouped tables - a payslip's earnings and deductions columns, a journal entry's debit and credit sides, a VAT summary per rate:

```xml
<row gap="16">
  <stack>
    <text style="subtitle">Earnings</text>
    <table source="items" filter="Kind" match="BASE | ENTRY">
      <column width="3*" label="Earning">{{Name}}</column>
      <column width="*" align="right" label="Amount">{{Amount}}</column>
    </table>
  </stack>
  <stack>
    <text style="subtitle">Deductions</text>
    <table source="items" filter="Kind" match="CONTRIBUTION | TAX">
      <column width="3*" label="Deduction">{{Name}}</column>
      <column width="*" align="right" label="Amount">{{Amount}}</column>
    </table>
  </stack>
</row>
```

A null or unresolved value never matches a `match` list; a runtime that predates the attributes ignores them and renders all rows, so a filtered template degrades gracefully instead of failing.

## The data contract - the print feeder

The template binds against data supplied by a generated **print feeder** - a small `@Controller` (`gen/events/<Entity>PrintFeeder.java`) that loads the document and its related records through the generated repositories and returns a nested document-and-items payload. This is what lets a template reach related data, not just the document's own columns:

```text
{{document.<Property>}}            the document's own field
{{document.<Relation>}}            a to-one relation's display label (e.g. the customer's name)
{{document.<Relation>.<Field>}}    a field of the related record - e.g. document.Organization.Iban,
                                   document.Customer.Address
{{<Property>}}                     a line-item field (inside <table source="items">)
```

The feeder walks the document master's whole reachable to-one graph (two hops within the same model, one hop into a referenced module) and is regenerated with the application, so the generated Java is an exact, auditable record of everything a print receives. Because it loads through the repositories and is called by the browser as the signed-in user, it inherits the multilingual translation overlay and the caller's authorization and tenant - no server-side data fetching or credential forwarding. The overlay resolves in the **render language**, not the UI locale: the Print flow pins the feeder call's `Accept-Language` to the language chosen for the render, so a Bulgarian template never comes back over English values. Date and timestamp fields are supplied as ISO strings; numbers are left raw so the template's money formatting applies.

### Which text a relation prints

The `document.<Relation>` placeholder and a relation column in the items table print the target of a to-one relation by its **label** - the same text the generated views show it by (the picker, the list column, the filters). It is, in this order: the target's `label:` expression (its stored `Name`); else its `name` field; else its `function: DocumentTitle` field; else its first string field that is not a `text` field. Where the target has neither a `label:` nor a `name` field, the first entry of the relation's `show:` that is a field of the target comes before the last two steps. A field that is `sensitive` or limited by `visibleTo` is never used for the last two steps: a printed document is read by people it is withheld from, so a target whose only string field is such a field counts as having no label (the views keep showing it as before). The lookup a prompt offers for a to-one input follows the same chain, `show:` included; a task's subject is not widened and still names a record only by its `label:`, `name` or `function: DocumentTitle` field.

A `Book` with only a `title` and a `blurb` paragraph is therefore printed by its `title`, both as a header relation and as a column of a line made of nothing but relations. The generated print feeder puts that text under `__label`, and the scaffold uses the same rule to decide which relations get a placeholder and a column.

A target that resolves no label at all (only a key and numbers, or only restricted strings) is not printed by its key: the relation is left out of the generated template, and Generate returns a **warning** in `warnings` naming the document, the relation and the remedy - give the target a `name` field, a `label:` expression, a field with `function: DocumentTitle`, or a string field. What the views show does not change: they still fall back to the key.

A relation to an entity of another model is labelled, on a printout and in a prompt lookup, by what its owner declares: the owner's `Name` (a `name` field or a `label:`), else its document number (the `function: DocumentTitle` field), else its first string field that is neither `sensitive` nor limited by `visibleTo`. The relation's `show:` is not consulted for this label. A target with none of these has no print label: the standard template leaves the relation out and Generate reports it, naming the model. The label is the one the owner declared when this project was generated, so a field its owner marks `sensitive` later is followed at this project's next Generate.

The standard template is written only where none exists: a project generated earlier gets the new column only by deleting or editing its print template. A relation column already in a template whose target now resolves no label prints empty until the template is edited.

### What a printout withholds

The feeder answers the signed-in caller, so a [`visibleTo`](/help/intent/dsl-reference#visibleto-role-scoped-fields) field is empty on the printout of a person outside its roles. A printout that reads records of another model always answers the caller without the fields those records' own entities withhold from them, including records reached through the other model's own relations: what is withheld is asked of each record's own entity at the request, so a field its owner restricts later is withheld without generating this project again. The same holds for the answer of a create-from whose target is in another model.

::: tip Projects generated earlier
The rule is in the generated feeder: a project that prints or creates another model's records answers this way from its next Generate.
:::

## The `doc/` folder and CMS seeding

Everything under a project's **`doc/` folder** is seeded into the CMS on publish, mirroring the path it has under `doc/`:

```
<project>/doc/Templates/SalesInvoice/Print/en/standard.print
        -> CMS  /Templates/SalesInvoice/Print/en/standard.print
```

The `CmsSeedSynchronizer` does this generically - it is not print-specific. Any file under `doc/` (print templates, images, other documents) is seeded as CMS content. Three rules:

- **Create-if-absent, never overwrite** - the CMS copy is the business user's customization surface; a re-publish never clobbers it.
- **Delete never touches the CMS** - removing the source file (or the project) removes only the tracking record; uploaded customizations survive.
- **Per-tenant** - each tenant's publish seeds its own copy under its own CMS root.

`doc/` is a raw CMS staging area - do not place model artefacts (`.csvim`, `.bpmn`, ...) there expecting their normal engines to run; under `doc/` they are treated as opaque content.

## Customizing and multi-language

Business users customize a document through the [Documents perspective](/help/ide/perspectives/documents): download the seeded `standard.print`, edit it, and upload it back - the upload is the version that prints, and it is never overwritten by a re-publish.

Only English (`en`) is generated. To add a language, add another file under a sibling language folder:

```
doc/Templates/SalesInvoice/Print/en/standard.print
doc/Templates/SalesInvoice/Print/bg/standard.print
```

When several languages exist, the Print button asks which to use; otherwise it prints the only one. The default follows the user's Region &amp; Language setting. The Print button always renders **live** - current master data, the language just chosen. The immutable copy of an issued document is a separate, first-class surface: see below.

::: tip The language selects the template and the data
The chosen language does not only pick the template folder. It is also the language the document's **data** is read in, so every multilingual nomenclature the document reaches - payment method, delivery method, status - resolves in it. A document rendered in one language is in that language throughout; the two halves cannot disagree.
:::

## The issued copy and its language

A document may declare a `function: Snapshot` composition child - an **immutable, versioned PDF copy** minted by the process (typically right after Issue) and served by a read-only files panel on the document page, with a per-version **Open** and **Download**. Printing and the stored copy answer different questions: Print renders the document as it is *now*; the snapshot panel serves the document as it was *issued* - both stay one click apart on the same page.

The language a copy is **minted** in is a knob on the snapshot child:

```yaml
- name: SalesInvoiceCopy
  function: Snapshot
  languageFrom: customer.language      # per record - the customer decides the invoice's language
  # or: language: bg                   # fixed
  relations:
    - { name: salesInvoice, kind: manyToOne, to: SalesInvoice, composition: true }
```

`languageFrom` is a one-hop path on the document master - a to-one relation and a string field of its target holding the language code; it works across models like any other cross-model reference. `language` fixes the code; the two are mutually exclusive. Absent both (or when the resolved value is blank), the mint uses the first entry of the tenant's application language set (`DIRIGIBLE_APPLICATION_LANGUAGES`) - so a tenant configured `bg,en` mints Bulgarian copies with no intent change, provided a `bg` template exists.

The mint language names the **template and the data**, exactly as the interactive Print does. This one needs saying because the two paths get there differently: the browser carries an `Accept-Language` header and a process step does not, so a snapshot minted by a workflow - and a PDF attached by a `notify` block, which runs in the same caller-less place - used to render a Bulgarian template over base-language values. The generated delegates now bind the render language for the duration of the feed and the render (`User.setLanguage(...)` around it, cleared in a `finally` so a pooled worker thread never leaks it), so the multilingual overlay the repositories apply resolves in the copy's own language. The archived copy and the copy the counterparty receives are the two nobody re-reads before they leave, which is exactly why they must not be the ones that disagree.

The stored copy is also what a share link serves: an entity that declares `share:` lets a user hand the issued copy to a reader without an account - see [Sharing a document through a link](/help/intent/sharing).

## Naming the rendered file - `fileName`

Both server-side renders - the copy a snapshot mints and the PDF a `notify` block attaches with `attach: print` - accept a **`fileName`** pattern: literal text and `{token}` interpolations over the record being rendered. A real archive wants a self-describing name (`SI0000042_20260822_MyCompany_AcmeLtd.pdf`), not `Order 42 v1.pdf`.

```yaml
- name: SalesInvoiceCopy
  function: Snapshot
  languageFrom: customer.language
  fileName: "{number}_{date:yyyyMMdd}_{company.shortName|company.name}"
  relations:
    - { name: salesInvoice, kind: manyToOne, to: SalesInvoice, composition: true }
```

```yaml
transitions:
  - name: SendInvoice
    forEntity: SalesInvoice
    from: [DRAFT]
    setStatus: SENT
    notify:
      to: customer.email
      subject: "Invoice {number}"
      body: "Please find the invoice attached."
      attach: print
      fileName: "{number}_{customer.name}"
```

| Token | Renders |
| --- | --- |
| `{field}` | a field of the rendered record |
| `{relation.field}` | a field of a one-hop to-one relation of it |
| `{field:pattern}` | a `date` or `timestamp` field through a `DateTimeFormatter` pattern |
| `{A\|B}` | the first non-blank of the listed operands, left to right |
| `{Version}` | the copy's version - a snapshot only |

Tokens name the **authored** field and relation names, exactly as a notify `subject` or `body` does; the generated entity's PascalCase property is what the emitted code reads. A snapshot's pattern resolves against its **document master** (the copy row itself only carries the stored file's coordinates); a notify block's against the record that block renders. `.pdf` is appended automatically.

**Values are sanitized, separators are yours.** Each interpolated value is trimmed, internal whitespace becomes one `_`, and path/control characters (`/ \ : * ? " < > |`) are removed - business data can never produce a name the file system, the CMS or a mail client rejects. Non-ASCII is deliberately kept: a document in a local language legitimately carries a non-Latin name, and keeping names Latin is an application data convention, not the platform's guess. The literal text between tokens is emitted verbatim.

**Versions.** A snapshot pattern that places `{Version}` itself decides where the version goes; one that does not gets `_v<n>` appended, because two versions of a copy must never share a name.

**Absent a pattern**, the name is the document's own number when the entity declares a `number:` field, else `<Entity> <id>` - plus the version on a snapshot. Note this is a **behaviour change**: the mint previously named the file after the numeric primary key (`Order 42 v1.pdf`) while the mail already used the document number, so the same document reached the archive and the customer's inbox under two different names. Both now use the same expression. Already-stored copies are untouched.

**What is rejected at Generate** (not rendered empty): an unknown field or relation, a multi-hop path, unbalanced or nested braces, a date format on a non-date field, a format string `DateTimeFormatter` will not accept, a pattern that interpolates nothing, and `{Version}` on a mailed copy. A token that silently dropped would produce archive names nobody can tell apart - the failure the knob exists to fix. Two further rules: on a notify block `fileName` needs an `attach:` (a plain-text message has no file to name), and with `attach: recordPrint` only fields of the anchor are readable, because that document is rendered once before the per-row loop.

## Printing at runtime

In a generated document view, the **Print** button (available while editing a record) calls the feeder for the current record, then posts the payload to the print service, which resolves the template from the CMS, binds the data, and returns a PDF:

- `GET /services/print/{entity}/languages` - the languages a document has templates for.
- `POST /services/print/{entity}?lang=en` with `{ "document": { ... }, "items": [ ... ] }` - returns `application/pdf`.

Rendering goes through the document parser, the data binder, and an XSL-FO / Apache FOP transform to PDF.

## See also

- [Sharing a document through a link](/help/intent/sharing)
- [Generators and generation](/help/intent/generators)
- [The `.intent` file](/help/intent/intent-file)
- [The Documents perspective](/help/ide/perspectives/documents)
- [The synchronizer model](/help/concepts/synchronizer-model)
