---
title: DSL reference
description: Quick index of every supported intent construct - one line and one snippet each - plus the recognised-but-not-yet-implemented list.
---

# DSL reference

The quick lookup surface for the intent DSL: one line and one minimal snippet per construct. The
in-product assistant guide (shipped with the engine) remains the authoritative reference for
rules, edge cases and validation messages; [The `.intent` file](/help/intent/intent-file) walks a
complete worked example.

| Construct | What it gives you |
|---|---|
| [`entities`](#entities) | tables + CRUD UI + generated Java repository/REST |
| [field / relation attributes](#field-relation-attributes) | uniqueness, layout, read-only, dropdown filtering, cascades |
| [`pickable`](#pickable-which-target-rows-a-picker-offers) | which target rows a to-one's picker offers: a failing row listed disabled with a message, or left out |
| [`inlineCreate`](#inlinecreate-a-picker-of-existing-rows-only) | `false` removes the "New &lt;Entity&gt;" button beside a to-one's picker |
| [`unique`](#unique-a-business-key-over-more-than-one-field) | a business key spanning more than one field or relation |
| [`generated: { from }`](#generated-from-where-generated-keys-start) | the first value a generated primary key takes, and the floor a seed import never moves the key counter below |
| [`renamedFrom` / `dropped`](#renamedfrom-dropped-evolving-a-table-that-already-holds-data) | rename a live column in place so its values follow the new field name / drop retired columns explicitly - a field merely deleted from the file keeps its column and data |
| [`function`](#function-presentation-role) | explicit presentation role (Document, Setting, ...) |
| [`label`](#label-stored-display-name) | a stored, read-only display name for lookups and dropdowns |
| [`checks`](#checks-declarative-validations) | cross-field / cross-line validations |
| [`immutableWhen` / `immutable`](#immutablewhen-immutable-user-write-immutability) | 409 on user writes in a status / append-only snapshots |
| [`period` / `immutableInPeriod`](#period-immutableinperiod-date-based-immutability) | 409 on user writes to a record dated in a closed fiscal period |
| [`lifecycle`](#lifecycle-the-legal-status-graph) | the whole legal status graph, enforced on every status write |
| [a status the flow writes](#a-status-the-flow-writes-is-the-flow-s-own) | 409 on a direct create/update of a status a `processes:` flow drives |
| [`hierarchy` / `leafOnly`](#hierarchy-leafonly-tree-entities) | tree entities, leaf-only references |
| [`personal` / `partner`](#personal-partner-row-scoped-surfaces) | per-user and per-partner row-scoped surfaces (+ `sensitive` stripping) |
| [`share`](#share-an-issued-document-through-a-link) | a random, revocable link that hands a record's issued copy to a reader without an account; opt-in per entity |
| [`visibleTo`](#visibleto-role-scoped-fields) | a field only some roles may read or write, enforced in the REST responses |
| [`multilingual` / `languages`](#multilingual-translated-master-data) | `_LANG` tables + read-time translation overlay, on entity reads and report columns alike |
| [`translatable: false`](#a-key-is-not-a-label-translatable-false) | keeps a key of a multilingual entity out of the `_LANG` table, so what a rule matches on cannot be translated out from under it |
| [calculated fields](#calculated-fields-actions) | server+UI-evaluated expressions, date functions, Java call-outs |
| [`view`](#view-calendar-range-slots) | an additional calendar / range page, or a slot-booking page |
| [`documentItemsLayout: chat`](#documentitemslayout-chat-conversation-threads) | render a document's items as a chat thread |
| [`uses`](#uses-cross-model-references) | reuse entities owned by another intent model |
| [`uses[].optional`](#an-optional-dependency-optional-true) | a dependency the application may not ship: where its model is absent, Generate leaves out the relations to it and what names them, and says so in `warnings` |
| [`processes`](#processes-workflows) | BPM workflows with user tasks, decisions, delegates, waits and boundary timers |
| [`forms`](#forms-task-ui) | task data-entry pages |
| [`actions`](#actions-custom-buttons) | developer-defined buttons opening custom pages |
| [`generates`](#generates-create-from) | one-click document-from-document cloning |
| [`generates.items.where`](#which-source-rows-become-lines-where-refuse) | which of the source document's rows become target lines - and what an unqualified one costs |
| [`generates.event`](#event-driven-creation-event) | mint the document on a source event - a status write, a create, or a process step |
| [`generates.event.mode`](#cardinality-mode-once-append) | one target per source (`once`, default) or one per delivered event (`append`) |
| [`generates.prompt`](#prompted-input-prompt) | collect a couple of values in a dialog before the create |
| [`generates.link`](#recorded-from-the-document-it-settles-link) | write the source's link row (an allocation) to the new target in the same transaction |
| [`reversals`](#reversals-reverse-a-booked-document-red-storno) | a manual Reverse on a posted document - its negated twin, linked both ways |
| [`transitions`](#transitions-guarded-status-flips) | guarded on-demand status flips (void / cancel / reopen) |
| [`transitions.prompt`](#asking-for-input-prompt) | ask for the record's own fields before the move and write the answers with the status |
| [`postings`](#postings-source-document-to-ledger) | declarative source-document to balanced-document posting |
| [`expansions`](#expansions-child-rows-from-a-date-span) | generated child rows per day/week/month |
| [`rollups`](#rollups-denormalised-parent-totals) | counts, sums, balance + status maintenance, transitive chains |
| [`rollups[].where`](#which-children-count-where) | which child rows a roll-up counts - `eq` / `ne` terms, `value: null` for an empty property |
| [`settlements`](#settlements-payment-allocation) | auto-allocation of payments across open invoices |
| [`reports`](#reports-read-only-aggregations) | aggregations, charts, dashboard KPI tiles, balance reports, financial and cash-flow statements, user-set parameters |
| [`widgets`](#widgets-custom-dashboard-tiles) | custom KPI / embedded-page dashboard tiles |
| [`seeds`](#seeds-initial-data) | initial data, CSV-backed sets, translations |
| [`notifications`](#notifications-email-on-change) | email on create/update/delete |
| [notify link placeholders](/help/intent/glue#links-back-to-the-application-recordurl-inboxurl-appurl) | `{recordUrl}` / `{inboxUrl}` / `{appUrl}` - a message that carries the way back into the application |
| [`{shareUrl}`](/help/intent/sharing#mailing-a-link-shareurl) | a share link to the issued copy of a `share:` record, created when the message is sent - for the reader without an account |
| [`{#if}` in a notify text](#a-line-that-depends-on-the-record-if) | keep or leave out a sentence of a message on a value being set or on a comparison over the record; an empty value prints as nothing |
| [`notify.forEach`](/help/intent/glue#one-message-per-related-row-foreach) | fan a notify block out over a related collection: one message per row, every bare path resolved against the row |
| [`attach: recordPrint`](/help/intent/glue#one-document-many-recipients-attach-recordprint) | in a fan-out: attach the ANCHOR record's document, rendered once, to every recipient (`{record.<field>}` addresses that record) |
| [`attach: { report, bind }`](/help/intent/glue#mail-a-report-attach-report-bind) | attach a rendered REPORT instead of a document, its declared `parameters:` bound from the recipient row - the customer statement |
| [the notify block / `attach:`](/help/intent/glue#the-notify-block-and-attach-sending-the-document-or-a-report) | send a message about a record - with the record's own document, or a report scoped to it, attached - from a process step, a transition or a schedule |
| [`schedules`](#schedules-cron) | cron: notify or generate records per matching row |
| [`integrations`](#integrations-outbound-http) | outbound HTTP on a data change |
| [`integrations.payload`](#integrations-outbound-http) | the declared envelope a message carries, instead of the record as stored |
| [the event axis](/help/intent/glue#the-event-axis-lifecycle-and-process-step-events) | what a notification / integration binds to: an entity lifecycle event, or a process step reached / completed |
| [`inbound`](#inbound-arrivals-from-outside) | records arriving from outside: a webhook, a queue/topic message, a dropped file |
| [`imports`](#imports-a-file-uploaded-into-rows) | an uploaded file (CSV with locale rules, MT940, camt.053) read into rows, with a duplicate key, an import ledger and a post-import hook |
| [`outbound`](#outbound-departures-to-another-system) | a record emitted on a queue or a topic when an event fires |
| [`exports`](/help/intent/glue#exports-a-file-in-an-exacting-format-over-a-query) | a fixed-width, delimited or XML file over an entity or a report, every run recorded on a ledger |
| [`permissions`](#permissions-roles-and-access-gates) | roles, and the access gates the generated app enforces |
| [`tools`](#tools-what-the-application-offers-to-assistants) | the tools the application offers to an AI assistant at its Model Context Protocol endpoint: a read, a search, a report, a hand-written endpoint or a proposed change, each with a description for the model |
| [`tools[].create` / `update` / `action`](#create-update-action-tools-that-propose-a-change) | a tool that proposes a new record, new values for a record or a transition: the change waits as a proposal until its person confirms it in the application |
| [`tools: false`](#keeping-a-field-out-of-every-tool-tools-false) | on a field or a to-one relation: it never leaves the application through a tool |
| [`tools[].aggregate`](#aggregate-counts-sums-and-averages-by-what-the-call-chooses) | a tool that answers an entity's records counted, summed and averaged in the database, grouped by the dimensions the call chooses, never answering a group smaller than a minimum |
| [Planned](#planned-recognised-but-not-yet-implemented) | recognised, not yet implemented |

## entities

The data model - every entity becomes a table, a generated Java repository + REST controller, and
a UI page. Integer primary keys only; composition is opt-in.

```yaml
entities:
  - name: Member
    icon: user
    audit: true                # adds CreatedAt/CreatedBy/UpdatedAt/UpdatedBy
    history: true              # every write recorded as field-level deltas (see below)
    group: master-data         # nav group in the shared application shell
    fields:
      - { name: id,   type: integer, primaryKey: true, generated: true }
      - { name: name, type: string,  required: true, length: 200 }
    relations:
      - { name: loans, kind: oneToMany, to: Loan }
  - name: Loan
    fields:
      - { name: id,    type: integer, primaryKey: true, generated: true }
      - { name: dueOn, type: date }
    relations:
      - { name: member, kind: manyToOne, to: Member, composition: true }  # detail of Member
```

## Field / relation attributes

```yaml
- { name: code,  type: string, unique: true, length: 30 }              # UNIQUE constraint
- { name: username, type: string, length: 64, unique: { ignoreCase: true } }  # UNIQUE in any letter case
- { name: nationalId, type: string, label: National ID }               # the label, not the humanized name
- { name: iban,  type: string, label: IBAN, countryLabels: { BG: ЕГН } }  # a label the tenant's country resolves
- { name: maxLoans, type: integer, readOnly: true, emptyText: No limit }  # what an empty value reads as
- { name: uuid,  type: uuid, major: false }                            # issued by the server on create, off the list table
- { name: Number, type: string, number: { series: Sales Invoice, per: Company, stampOn: create } }  # document number
- { name: total, type: decimal, precision: 18, scale: 2, readOnly: true }
- { name: hours, type: decimal, required: true, defaultValue: 8 }        # default value (see below)
- { name: period, type: month }                                        # YYYY-MM month picker
- { name: sprint, type: week }                                         # YYYY-Www ISO-week picker
- { name: number, type: string, function: DocumentTitle }              # the document title/number
- { name: Currency, kind: manyToOne, to: Currency, size: 4 }           # form width (12-col grid)
- { name: Payment, kind: manyToOne, to: Payment, show: [date, number] }  # extra read-only lookup columns
- { name: Status, kind: manyToOne, to: OrderStatus, function: EntityStatus, init: 1 }  # managed badge, seeded default
# Depends-On - cascade, narrow-to-referenced, auto-populate:
- { name: City,  kind: manyToOne, to: City, dependsOn: { relation: Country, filterBy: Country } }
- { name: UoM,   kind: manyToOne, to: UoM,  dependsOn: { relation: Product, valueFrom: UoM } }
- { name: price, type: decimal,             dependsOn: { relation: Product, valueFrom: price } }
# Conditional auto-populate (field only): the copied property picked by a classifier - an own
# property, a one-hop Relation.property, or a path starting at the composition parent relation
# (the open document header). No matching case and no default = no copy.
- name: price
  type: decimal
  dependsOn:
    relation: Product
    valueFrom:
      by: SalesOrder.Customer.priceLevel     # the open document's customer carries the classifier
      cases: { 1: wholesalePrice, 2: retailPrice }
      default: retailPrice
# Header-mediated auto-populate (field on a document item): a two-segment relation path
# <composition parent>.<parent relation> copies from the record the open HEADER points at,
# so a line defaults from the document's counterparty. valueFrom is required (no option list).
- { name: discount, type: decimal, dependsOn: { relation: SalesOrder.Customer, valueFrom: standardDiscount } }
# Input format (string / text fields only): the regex reaches the HTML input's pattern attribute
# AND a server-side check in the generated controller, so an API caller cannot bypass the form.
- { name: email, type: string, length: 320, pattern: '^[^@\s]+@[^@\s]+\.[A-Za-z]{2,}$' }
- { name: iban,  type: string, length: 34,  pattern: '^[A-Z]{2}[0-9]{2}[A-Za-z0-9]{11,30}$' }
# A named format (string fields only, never beside pattern): email, iban (shape and check digits)
# or url - an absolute http(s) address, shown as a link that opens in a new tab (see below):
- { name: requestUrl, type: string, length: 2000, format: url }
# Stored form (string / text fields only), applied before the pattern reads it (see below):
- { name: phone, type: string, length: 20, normalize: [strip: " -()"], pattern: '^\+[1-9][0-9]{6,14}$' }
- { name: vatNumber, type: string, length: 20, unique: true, normalize: [trim, emptyToNull] }
# Static option filter - e.g. only stock-tracked products:
- { name: Product, kind: manyToOne, to: Product, where: { Type: 1 } }
# Which target rows the picker offers (see pickable below):
- { name: Customer, kind: manyToOne, to: Customer, pickable: { when: [registrationNumber != null], message: "Registration data incomplete" } }
```

`pattern` is a FORMAT check: it says what a value must look like, not what it must mean. A rule
that differs per jurisdiction (a national identifier) or that needs a checksum is not expressible
as one regular expression - leave those fields unpatterned rather than encode one country's rule
as if it were universal. On a numeric field the attribute already means the DISPLAY format, so the
parser rejects a regex there. The emitted controller splices the regex into a Java string literal,
so backslashes are escaped for you.

`format` names a format instead of writing a `pattern`: `email` (the address shape and an e-mail
input), `iban` (the IBAN shape and its ISO 7064 check digits) or `url`. A `url` field accepts an
absolute `http://` or `https://` address with a host and nothing else: the generated controllers
refuse any other value with a 400 that names the field and says "Enter a web address that starts with
http:// or https://", in the reader's language. The edit form uses a URL input. Wherever the value is
shown rather than edited, it is a link that opens in a new tab (`rel="noopener noreferrer"`): the
record's preview and Details, the list cells and the record sheet, the My and Partner pages, the
composition panels and related registers, the document lines, and a read-only field of a task form -
so the pull request or ticket a reviewer has to look at is one click away. Clicking the link in a
list row opens the address, not the row. Only a value that is an http(s) address becomes a link; a
row written before the field declared the format, or imported, keeps any other value as text, so a
`javascript:` value is never a link. In a `notify` `html:` body the placeholder is the escaped value,
as for every field.

`normalize` brings a text value to the form it is stored in before `pattern`, the length check and
`checks` read it, so a strict pattern does not refuse the way people paste a value. The transforms
are `trim`, `strip: "<characters>"` (removed wherever they occur), `upper`, `lower` and `emptyToNull`.
They run in a fixed order, whatever order you list them in: trim, strip, the case fold, then
`emptyToNull`. The generated repository applies them on every create and update (REST, client Java,
workflows), and the generated controllers apply them before their checks.

`emptyToNull` stores a blank result as NULL. "Blank" includes a no-break or zero-width space alone.
Use it on an optional `unique` text field. The column's UNIQUE lets any number of rows hold NULL,
but it compares `''` like any other value, so without `emptyToNull` the second record saved without
a value is refused with 409. `pattern` skips the NULL and `requiredWhen` sees it as missing. The
parser refuses `emptyToNull` on a `required` field, since a required field refuses a blank anyway.
On SQL Server, a UNIQUE column admits only one NULL.

A `required` field that also carries a default (`defaultValue`, or `init:` on a relation) is NOT
demanded from the caller: the database default supplies the value, and create validation that also
insisted on it in the payload would make the record uncreatable through the API. The create
response echoes the PERSISTED row, so the defaulted values come back to the caller.

A `uuid` field is the record's stable external identity - prints, exports and integrations match on
it - so the server issues it and a client never chooses it. On every create through the generated
REST API (the power, My and Partner controllers), a value the payload carries for the field is
dropped with the other system-owned columns and logged as a discarded value, and the repository
draws a fresh UUID. The field needs no extra declaration, and an update keeps the stored value.
Writers below the REST layer keep the repository's fill-when-blank: a create-from, a posting, an
`imports:` file, an inbound message or a `custom/` class gets a drawn UUID unless its intent maps a
value into the field. Data loaded below the application - seeds, demo CSVs through CSVIM,
migrations - keeps the UUID it carries.

A header-mediated `dependsOn` copies once, when a NEW line is opened - an existing line is never
re-copied, so changing the header later leaves already-entered lines untouched.

## follows on a relation - a to-one that follows a lookup

An account `5081` belongs under `508`, which belongs under `50`; its category is named by its first
digit; it takes its parent's settlement class unless told otherwise. `dependsOn` cannot say that: it
copies from a record the user has already picked, and on a relation it is the filter cascade (the
option list narrows, so the user can no longer pick another record). A `calculatedActionOnCreate`
fills the relation once, on the server, and the form shows it empty until the record is reopened.
`follows:` on a to-one relation finds the record from what the user types:

```yaml
- name: Account
  fields:
    - { name: number, type: string, length: 20 }
  relations:
    - { name: Parent,          kind: manyToOne, to: Account,         follows: "longestPrefix(number)" }
    - { name: Category,        kind: manyToOne, to: Category,        follows: "lookup(id, substring(number, 1, 1))" }
    - { name: SettlementClass, kind: manyToOne, to: SettlementClass, follows: "Parent.SettlementClass" }
```

- `longestPrefix(<text field>[, <target field>])` - the target whose field (the one named like the
  text field, unless a second operand names another) holds the longest PROPER prefix of the text, so
  a row never follows itself.
- `lookup(<target field>, <text field>)` or
  `lookup(<target field>, substring(<text field>, <from>, <length>))` - the one target whose string
  or integer field equals the text, or the part of it that starts at the 1-based `<from>`. None or
  several is no match: the server never picks one of several.
- `<to-one>.<to-one>` - the record another to-one of the entity points at, through a to-one of that
  record. It keeps the whole option list, unlike a `dependsOn` filter.

**In the form** (the entity form and the document header) the record is selected in the picker as
soon as the text is known and moves when it changes, before save. A record the user picks stays;
emptying the relation makes it follow again on the next change. Opening a stored record, a relation
equal to the computed one still follows and any other is the user's own.

**On the server** the generated repository fills the relation only when it arrives empty: a REST
create (or a `generates:` create-from) without `Parent` stores the found record, one with `Parent`
keeps it. The lookups by text run first, and a relation read through another one after it, so
`SettlementClass` above reads the parent just found. No match leaves the relation as it is.

**An update that leaves the relation out** (or sends `null`, as the form does when nothing matches)
keeps the stored record in two cases:

- the value it follows is unchanged;
- the stored record is the user's own: it differs from what the *stored* value gives.

Otherwise the record was followed, and it follows the changed value - to its new match, to the
`otherwise:` record (below) or to none:

| Stored account | Update | Parent afterwards |
| --- | --- | --- |
| `71235` under `7123`, its longest prefix | `{ "Number": "7Q123" }` | none |
| `71235` under `7123`, its longest prefix | `{ "Number": "501" }` | `50` |
| `71235` under `40`, picked by the user | `{ "Number": "7Q123" }` | `40` |
| `71235` under any account | `{ "Number": "7Q123", "Parent": 12 }` | the account with id `12` |

Some consequences:

- A pick that happens to equal the match counts as followed.
- When the lookup has moved on since the save (a closer prefix `71234` was added for `712345`), the
  stored record no longer equals what its number gives. It counts as the user's own and is kept.
- The user's own record cannot be cleared by an update, only replaced by another one.
- An ordinary field a `PUT` leaves out is written empty, so leaving `Number` out is a changed number.
- A field the platform owns (`readOnly`, `number`) counts with its stored value: a request that leaves
  it out, or sends another one, does not change it.
- Do not follow a calculated field: it is computed after the lookup, which does not see it.
- Records stored before this rule are not repaired. One left behind its number differs from what the
  number gives, so it counts as the user's own until somebody picks another record.
- A `required` relation left without a record refuses the update with a `400`
  (`checks.fieldRequired`).
- Code that loads a record, changes its number and writes the same object back sends the stored
  parent with it, and a record that is sent is always taken. Set the relation to `null` first to let
  it follow. An `update` tool of the model leaves out a relation its proposal does not name.

`follows:` is refused at parse time on anything but a same-model `manyToOne` / `oneToOne`, with an
expression other than the three shapes, with operands of the wrong type (the text field must be a
string; `longestPrefix` compares a string field, `lookup` a string or integer one), with a path that
does not end at the relation's own target, and on a relation the platform fills another way:
cross-model, `function: EntityStatus`, `composition`, `personal`, `partner`, `owner`, a calculated
action, `dependsOn`, `fixedAfterCreate`, `fixedWhenReferenced`, `init` and a `subset`.

The personal and partner forms and the line dialog of a document do not preview the relation; the
server fills it on their save. On an edit they show the stored record, and send it only when you
picked it in this edit or when the field it follows did not change. Otherwise they send the relation
empty and the update rule above decides. When a `required` relation finds no match, the save is
refused, the form marks the relation and shows it empty, and you pick a record.

### A fallback when nothing matches - `follows: { of, otherwise }`

An account without a parent has no class to follow, and the relation stays empty - while other
modules refuse an account without a class. The object form names the record taken instead:

```yaml
- name: SettlementClass
  kind: manyToOne
  to: SettlementClass
  required: true
  follows: { of: Parent.SettlementClass, otherwise: None }
```

`of` is any of the three shapes; `otherwise` is a row of the relation's target, by id or by the name
of a row the model seeds (as `init:` takes one). The repository takes it whenever the relation would
be written empty - no match, several matches for a `lookup`, an empty input - so the relation may be
`required: true`. Nothing else changes: a record the request sends is stored, an update that leaves
the relation out keeps or follows it as above, and the form shows the fallback under the same rule as any
followed record (a record the user picks stays).

An `otherwise` that is not among the rows the model seeds for the target is refused at parse time.
When the target is seeded elsewhere the id cannot be checked there; a write that falls back to a row
that does not exist is answered `400` by the reference check (`checks.fieldReferenceMissing`), like
any reference to a missing record.

### A read-only following relation - `follows:` with `readOnly: true`

A following relation is the user's to re-pick, and an update keeps their pick. Beside `readOnly: true` it is
derived instead - "the category is always the one the number's first digit names":

```yaml
- name: Category
  kind: manyToOne
  to: Category
  required: true
  readOnly: true
  follows: "lookup(id, substring(number, 1, 1))"
```

**In the form** the picker is disabled. The entity form and the document header fill it as the
number is typed and empty it when no category corresponds to the number; the personal and partner
forms show it disabled and empty until the save.

**On the server** the generated repository computes it again on every create and every update and
never takes the value a request carries, so a renumbering moves the category. The derivation is in
the repository, not in the REST controller: an import, a `generates:` create-from, a posting, a
schedule and a workflow write (`updateWithoutEvent`) derive it like a form save. The targeted column
writes (`updateProperty`, `updateProperties`) write the columns they are given and derive nothing.

A derived relation may be `required: true` (a plain `readOnly` relation may not). When nothing
matches and no `otherwise` is named, the save is refused with a `400` about the field to correct,
from the catalog and in the user's language:

| Shape | `messageKey` | `field` | en-US text |
| ----- | ------------ | ------- | ---------- |
| `longestPrefix`, `lookup` | `checks.fieldFollowsNoMatch` | the typed field | No Category corresponds to the 'Number' 9000 |
| `<to-one>.<to-one>` | `checks.fieldFollowsNone` | the relation read through | The selected 'Parent' has no Settlement Class |

When the input itself is missing the refusal is the ordinary `checks.fieldRequired`. A derived
relation that is optional and finds nothing is stored empty; one that names an `otherwise` takes it
and never refuses. The field a derived relation follows must be one a caller sets: a `readOnly` or
`number:` field is refused at parse time.

## pickable - which target rows a picker offers

A to-one's dropdown used to render every target row the same way, and most rules about WHICH row
may be picked are not a filter on one value - they are a completeness rule over the target row. An
invoice can only go out to a customer who carries a registration number and an address; a customer
created with only a name is a legitimate row, so it cannot be refused at creation. Without a way to
say so on the picker, a clerk picked it onto an invoice, typed twenty lines, and learned only at
Issue that the invoice could not go out. `where:` narrows by one static value and
`dependsOn.filterBy` by another control's value; neither says "offer this row only while it is
complete", and neither can say why a row is not offered.

```yaml
- name: SalesInvoice
  relations:
    - { name: Customer, kind: manyToOne, to: Customer, model: customers, required: true,
        pickable: { when: [registrationNumber != null, address != null],
                    else: mark, message: "Registration data incomplete" } }
    - { name: Product, kind: manyToOne, to: Product,
        pickable: { when: "active == true", else: hide } }
```

`when:` is the condition over the TARGET row - one term, or a list of terms, which is their AND. A
term is `<target property> ==|!= <literal>` (the same typed guard terms a check's `when` takes:
a string, integer or boolean field, or a to-one's key, with a literal of that type) or
`<target property> ==|!= null`: `== null` means absent, `!= null` means present - neither null nor
blank - on a field of any type. A term reads the target row itself, its own fields and to-one
relations; a path is refused. Several terms are written as a list: `"a != null && b != null"` in one
string is refused, and the message points at the list form.

`else:` decides what the picker does with a row that fails the condition:

- **`mark`** (the default) lists it dimmed and not choosable, with `message:` as a muted second line
  under its name - so the clerk learns why before choosing. Without an authored message the
  condition text itself is shown: a marked row always says why.
- **`hide`** leaves it out of the list.

Either way, a value the record already holds keeps its label and stays listed, disabled, with the
reason, even when it now fails the rule - a customer whose data was removed after the invoice was
drafted never turns into a bare key or an empty control. The rule applies on every generated picker
that builds its own options: the manage form, the document header and its line dialog, and the
personal and partner forms and documents. A Depends-On re-filter applies it too, and auto-selects
only when exactly one remaining row is pickable.

::: warning The picker only, never the server
A REST client, an import or an automated create never sees a picker, so `pickable:` does not gate
any write. Declare the write-side rule next to it as a `checks:` entry - typically a
[`requiredWhen`](#checks-kind-requiredwhen-a-value-required-only-under-a-condition) gated on the
status that needs the value:

```yaml
- name: SalesInvoice
  checks:
    - { kind: requiredWhen, field: Customer.registrationNumber, when: "taxInvoice == true", status: ISSUED,
        message: "A tax invoice needs the customer's registration number" }
```
:::

`pickable:` is refused on anything but a `manyToOne` / `oneToOne`, on a composition parent (preset
by the layout, never picked), on a `function: EntityStatus` relation (a read-only badge), on a
`kind: subset`, and together with `leafOnly` (the hierarchy picker is built without it, so the rule
would look enforced while it is not). `else:` accepts only `mark` and `hide`, and `when:` is
required. A same-model target's properties are checked when the intent is read; a cross-model
target is held to the grammar there and its properties are checked against the owner `.model` at
Generate. Delivered in
[eclipse-dirigible/dirigible#7514](https://github.com/eclipse-dirigible/dirigible/pull/7514)
(issue [#7496](https://github.com/eclipse-dirigible/dirigible/issues/7496)).


## inlineCreate - a picker of existing rows only

A to-one dropdown on a generated form, document header or document line dialog offers a
**New &lt;Entity&gt;** button that creates a target row on the spot. That row is saved on its own,
before the record you are editing, so everything that reacts to its creation runs first. Under an
[auto-settlement](#settlements-payment-allocation) that is wrong, not just early: a payment created
from an allocation row's picker is spread over the customer's oldest open invoice before the
allocation you are entering is saved, and that allocation is then refused. `inlineCreate: false`
keeps the picker to existing rows:

```yaml
- name: SalesInvoiceCustomerPayment
  relations:
    - { name: SalesInvoice, kind: manyToOne, to: SalesInvoice, composition: true, required: true }
    - { name: CustomerPayment, kind: manyToOne, to: CustomerPayment, model: customer-payments,
        required: true, inlineCreate: false }
```

The button disappears from the form, the document header and the document item dialog; the value a
record already holds still shows its label. Record such a target from the document it belongs to
instead, with a [create-from that writes the link row](#recorded-from-the-document-it-settles-link).
Absent, the generated UI decides as before (offered for any target outside Settings).
`inlineCreate` is refused on a collection relation (it has no picker) and on a `kind: subset`.
Delivered in
[eclipse-dirigible/dirigible#7756](https://github.com/eclipse-dirigible/dirigible/pull/7756).
## label / countryLabels - what a field is called

A field's caption is the humanized form of its name, which cannot produce an acronym, a unit or a
term of art: `nationalId` renders as "National Id". `label:` states it instead - and it is the
label everywhere the field is rendered (the form caption, the list column header, the read-only
details block), seeding the field's entry in the generated `i18n/en-US/<model>.model.json` catalog,
so it is translated exactly like any other label. Before this the only correction was to edit that
catalog by hand, which the next Generate overwrote.

```yaml
fields:
  - { name: nationalId, type: string, label: National ID }
  - { name: iban,       type: string, label: IBAN }
```

Some terms are fixed by the **company's country**, not by the language its users read the UI in. A
national identification number is called ЕГН in Bulgaria and Steuer-ID in Germany - so the label
cannot live in the language catalogs: an English-reading accountant at a Bulgarian company would
see the generic term on the same record where their Bulgarian-reading colleague sees the correct
local one, and reversing the assignment only moves the error. Declare such a label per country:

```yaml
- name: nationalId
  type: string
  label: National ID
  countryLabels:
    BG: ЕГН
    DE: Steuer-ID
```

Keys are ISO 3166-1 alpha-2 country codes, and the tenant's country resolves them:
**`DIRIGIBLE_APPLICATION_COUNTRY`** (blank by default), which is tenant-overridable like
`DIRIGIBLE_APPLICATION_LANGUAGES` - set it per tenant in the application shell's *Settings > Tenant
Configuration* page. A matching variant wins over `label:` **in every language**, since a
country-resolved term is not a translation; a country that declares none falls back to `label:`,
and a field that declares no label to the humanized name. A model that declares neither generates
byte-identical output, and an application that declares no variant makes no extra request at
runtime.

A key that is not a country code (a language code, say) is rejected at Generate: it could never
match a tenant, so the base label would keep rendering with nothing reported. A blank `label:` and
a variant with no label are rejected for the same reason.

The labels of [report](#reports-read-only-aggregations) columns are deliberately not covered: a
report column's label is also the alias its SQL query gives the column and the `{{alias}}` key a
print template interpolates.

## emptyText - what an empty value reads as

For many fields an empty value means something: a loan limit with no value is *no limit*, a
membership with no expiry date *never* expires, a nickname nobody chose is *not set*. Without a
declaration the generated Details rail hides a read-only field's row while it is empty (and the whole
Details block when every value in it is), and every other surface prints a dash - so a reader cannot
tell "no limit" from "not loaded" or "not filled in yet", and the only workaround was a sentinel
value (`-1`, `9999-12-31`) every rule, check and report then had to know about. `emptyText:` says
what the emptiness means:

```yaml
fields:
  - { name: maxLoans,  type: integer, readOnly: true, label: Loan limit, emptyText: No limit }
  - { name: expiresOn, type: date, label: Membership expires, emptyText: Never }
  - { name: nickname,  type: string, length: 40, emptyText: Not set }
```

An empty value (null, a blank text, an empty list) then prints the text on every generated surface
that shows the value: the record page (main column and Details rail, in preview and edit), the
document page, the personal and partner record pages, the manage list's cells and its record sheet,
the plain list, the personal and partner lists, composition panels and `related:` registers, the
declared `subtitle:` line and the document page's summary line. A Details rail row of the field is
**always shown**, and the Details block counts it as present, so "Loan limit: No limit" is visible on
a member that has no other read-only value set. A field restricted by `visibleTo:` still shows a
caller who may not see it neither its value nor its text.

On the create and edit forms the text is the **placeholder** of the field's text, e-mail, URL,
phone, number or textarea input, so the editor sees what leaving it empty means; the date, date-time,
time, month and week pickers keep their own format hint. A placeholder is never stored.

The text is translatable like a label: it seeds the en-US catalog entry `t.<DATA_NAME>_empty` (e.g.
`t.MEMBER_MAX_LOANS_empty`) beside the field's `t.<DATA_NAME>`, and every surface resolves it through
that key, so a language catalog translates it. A `related:` register over another project has no
shared catalog and prints the authored text, as its column labels do.

Nothing about the data changes: no column, no REST answer, no CSV export and no print. The list
exports keep writing an empty cell, because an export is data and may be imported again. A model that
declares no `emptyText:` generates byte-identical output.

Rejected at Generate, each naming the entity and the field: a blank text (remove it to keep the dash);
a `boolean` (a checkbox reads Yes or No, it is never empty); a `uuid` (the server issues it on
create); the primary key; a `required` field (the controllers refuse an empty value, so the text could
never show); a `number:` field (an unissued number reads as the draft marker); `placement: hidden`
(shown nowhere); an `aggregate` field (the document totals footer is not covered); the document title
(`documentTitle: true` / `function: DocumentTitle`) and a chat `messageBody`. On a relation it is an
unknown key.

Not covered yet: the document's own items table and the personal / partner child tables, report
columns, prints and notification placeholders.

Delivered in
[eclipse-dirigible/dirigible#8606](https://github.com/eclipse-dirigible/dirigible/pull/8606).

## unique: { ignoreCase: true } - a key in any letter case

`unique: true` is the column's UNIQUE, which compares a value byte for byte: `qalt1` and `QALT1`
are two employees, and one login then maps to two records. On a `string` / `text` field that is a
login, a username or an e-mail address, declare the key case-insensitive:

```yaml
- { name: username, type: string, length: 64,  unique: { ignoreCase: true } }
- { name: email,    type: string, length: 320, format: email, unique: { ignoreCase: true } }
```

- A create or update that gives the field a value another record holds in any letter case (and
  with surrounding spaces ignored) is refused with the same 409 as an exact repeat,
  `A <Entity> with this '<Field>' already exists`. A record may change the case of its own value.
- The stored value keeps the case it was typed in. To lower-case what is stored, use
  `normalize: lower`. `format: email` and `identity:` never lower-case implicitly, so an `identity:`
  field still holds what the identity provider's claim is matched against.
- The generated repository enforces it in `save`, `update` and `updateWithoutEvent`, so REST,
  `imports:`, create-from and client Java all go through it. The column's UNIQUE is unchanged and
  no DDL changes. A record that already stores exactly the value being written is not refused, so
  case duplicates stored before the key was declared stay writable until one of them changes.
- `unique: true` is the object form's empty mapping. `ignoreCase` on a type other than `string` /
  `text`, and an unknown key inside `unique: {...}`, are refused when the intent is parsed. A model
  without the key generates byte-identical code.

Limits: the check reads, then writes, so two concurrent writers of case variants can both commit
(an exact repeat is still refused by the column). A targeted `updateProperty(ies)` is not checked.
A unique index on `LOWER(col)` would close the race, but the schema model holds column lists only
and H2 has no expression indexes.

## unique - a business key over more than one field

`unique: true` on a field covers one column. When what makes a row unique spans several - one row
per `(tenant, application)`, one assignment per `(tenant, user)`, one price per
`(product, priceList, validFrom)` - declare it on the entity:

```yaml
entities:
  - name: TenantApplication
    unique:
      - { fields: [tenant, application], message: "This application is already provisioned for the tenant" }
    fields:
      - { name: id,   type: integer, primaryKey: true, generated: true }
      - { name: plan, type: string }
    relations:
      - { name: tenant,      kind: manyToOne, to: Tenant, required: true }
      - { name: application, kind: manyToOne, to: Application, required: true }
```

`fields:` names fields **or to-one relations** - a relation contributes its foreign-key column,
which is what a pair like `(tenant, application)` means. The key is the *combination* of those
columns, so the order you write them is how the key reads, not which rows collide. A colliding
write is answered with **409 Conflict** carrying your `message`, so a caller can tell a duplicate
from a generic failure; omit `message:` and one is derived from the field names.

The point of declaring it is that the rule ends up in the **database**, where it holds for every
writer at once. Left unmodelled, it lives in a read-then-write in hand-written code - a race, and
one that every writer (an import, an inbound message, a scheduled create) has to repeat - or in a
constraint added to the generated schema by hand, which the next Generate knows nothing about.

::: warning Rules Generate enforces
Every name must resolve to a field or a **to-one** relation of the same entity: a to-many has no
column on this side to constrain. A cross-model relation is rejected. A single-name key is rejected
too, naming `unique: true` on the field itself - two ways to say one thing is how the two drift
apart.
:::

::: tip Existing tables are not altered
The constraint is created with the table. A key added to an entity whose table already exists does
not retrofit itself onto that table - the same caveat every schema change carries.
:::

Entity-level extras: `order: [Id, Product, Quantity, ...]` sequences form controls and list
columns; `duplicable: true` adds a Duplicate button on a document (clones header + items through
the normal create path - see [duplicable](#duplicable-what-a-copy-does-not-carry-over)); `imports: |`
injects Java import lines into the generated repository (pairs with calculated actions);
`aggregate: true` on a document master's numeric field keeps it equal to the sum of the items'
same-named field (the totals footer).

## duplicable - what a copy does not carry over

```yaml
- name: SalesInvoice
  duplicable:
    defaults: { date: now }        # constants written into the clone
    reset: [due, taxEventDate]     # dropped, so the entity's own create-time rule refills them
```

`duplicable: true` puts a **Duplicate** button on a document. It clones the header plus its line
items into a new draft and opens it, through the normal create path, so the number, the initial
status, the audit columns and every calculated or aggregate field are reassigned by the server.

Everything else is copied - which is wrong for exactly the fields a business rule says must be
fresh. Copied verbatim, "same invoice as last month" opens dated last month, due last month, with
last month's tax event. A `calculatedActionOnCreate` cannot repair that: those fill an **empty**
value and respect a present one, which is precisely what makes the copied value stick.

The object form states the difference:

* **`reset:`** - for a field that HAS a create-time rule (a `calculatedActionOnCreate`, a
  `defaultValue`). Each name is dropped from the clone, so the create fills it exactly as it would
  on a hand-made document.
* **`defaults:`** - for a field that has none, where the copy needs a value stated here. `now` is
  today in the field's own shape (a `date` field -> `YYYY-MM-DD`, a `month` field -> `YYYY-MM`, a
  `week` field -> `YYYY-Www`) - the same token `generates.defaults` takes; any other value is a
  literal coerced to the property's type. Written after the resets.

Both keys name the entity's own fields and to-one relations; no `relation.field` paths. Anything
not named is copied, as before, and `duplicable: true` on its own generates exactly what it always
did.

::: warning Refused at parse
A name that is neither a field nor a to-one relation of the entity; one that is dropped anyway (the
primary key, the `number:` field, the `function: EntityStatus` relation, a `readOnly` or an
`aggregate` field) - naming it would let you believe you control something the Duplicate decided
long before reading this block; the same name in both lists; `now` on a property that is not a date
/ month / week; and a `reset` on a **required** value the create cannot fill on its own - a field
with neither a `defaultValue` nor a create-time rule, or a to-one relation with no `init:` - which
would make every duplicate fail on the server's own "field is required".
:::

The copy is made by the document page, one request per line, and is not atomic: a line that fails
leaves a half-copied draft, which the user can complete or delete.

## renamedFrom / dropped - evolving a table that already holds data

```yaml
entities:
  - name: Invoice
    dropped: [legacyCode]
    fields:
      - { name: id, type: integer, primaryKey: true, generated: true }
      - { name: issueDate, type: date, renamedFrom: invoiceDate }
```

Once an application holds data, renaming a field and retiring one look alike in the file: a name
disappears and, for a rename, another appears. Two keys say which it is, so the table can evolve
expand/contract style without losing rows:

* **`renamedFrom: <old field name>`** (field) - the publish renames the live column in place, so
  the existing values move with the new name instead of staying behind in the old column while the
  new field starts empty. It acts only while the old column exists and the new one does not, so it
  is harmless to leave in the file after the rename ran. On a database without an in-place column
  rename (SQL Server) the new column is added nullable, the values are copied into it, and the old
  column is kept.
* **`dropped: [names]`** (entity) - former field / to-one relation names whose columns the publish
  removes, **data included**. This is the explicit contract step: first remove the field from the
  file (its column and values stay), then list it under `dropped:` once nothing reads it any more.

A field simply deleted from the file is **not** dropped - its column and its values are kept. The
publish logs it at WARN, naming the table, the column and the artefact that owns the table, and
counts it in the `orphanColumns` detail of the `artefacts` health component at `/actuator/health`.
A kept NOT NULL column is relaxed to nullable on H2, PostgreSQL and Snowflake, so inserts that no
longer set it keep working; on MySQL, MariaDB, SQL Server and HANA it is left NOT NULL, and a WARN
says that inserts omitting it will be refused - list it under `dropped:` (or rename it with
`renamedFrom:`) there.

::: tip Dev instances: drop every undeclared column
`DIRIGIBLE_DATABASE_DROP_UNDECLARED_COLUMNS=true` makes the publish drop every column the table's
definition no longer declares, data included, without a `dropped:` entry. It is an operator opt-in
meant for development instances, where a table is rebuilt freely; leave it off where the data
matters.
:::

::: warning Refused at Generate
A `dropped:` name or a `renamedFrom:` source that the entity still declares as a field or a
relation (compared by the column the name maps to); a field `renamedFrom` its own name; a `renamedFrom` source also listed under `dropped:`; two
fields `renamedFrom` the same name; and an empty name in either key.
:::

## generated: { from } - where generated keys start

Reference data is often keyed by a stable outside code - a municipality by
`ISO-numeric x 10^9 + national code`. A CSVIM seed import writes those keys and then moves the
table's identity counter past the highest one, which used to put the next record a user creates at
that key plus one - inside the seeded range, where a later seed row could take the same key. Declare
where the generated keys start:

```yaml
entities:
  - name: Municipality
    fields:
      - { name: id,   type: long,   primaryKey: true, generated: { from: 1000000000000 } }
      - { name: name, type: string, required: true }
seeds:
  - name: municipalities
    entity: Municipality
    rows:
      - { id: 100068134, name: Sofia }
```

The table's identity is created starting at the floor (`AUTO_INCREMENT(n)` on H2,
`GENERATED BY DEFAULT AS IDENTITY (START WITH n)` on PostgreSQL), and every seed import restarts the
counter at the larger of the floor and one above the highest stored key - so the first record created
gets `1000000000000`, also after the seed is imported again. A floor added to a table that already
exists is applied on the next publish. A hand-written `.table` / `.schema` column declares the same
with `"identityStart": 1000000000000` next to `"identity": true`.

::: warning Rules
`from` is a positive whole number, only on the primary key, and at most 2147483647 on an `integer`
key - a larger floor needs `type: long`. `generated` is `true` or a mapping with `from` and nothing
else. MSSQL tables are created without an identity column, so there is no counter to floor there.
:::

## defaultValue - field defaults

```yaml
- { name: hours,    type: decimal, required: true, defaultValue: 8 }
- { name: billable, type: boolean, defaultValue: true }
```

One key, three effects:

* the column's **DB DEFAULT**;
* it **satisfies `required`** - the generated controller does not demand a value the model already
  guarantees (`isRequiredProperty && !dataDefaultValue`);
* it **seeds a new row in the generated UI** - the document item dialog opens on the default
  instead of on a blank (`def` on the column in the detail registry).

Applied on **create only**. An existing row is never re-defaulted: a value the user cleared is a
value the user chose, and re-applying the default on the next edit would silently undo it.

The to-one relation equivalent is `init: <seed id>`, which names a seeded record rather than a
literal.

## function - presentation role

Optional and authoritative when set; inferred from structure otherwise.

```yaml
- name: ProjectTimesheet
  function: Document           # header + line items + status pill + totals
- name: EmployeeTimesheet
  function: DocumentItem       # its line items (no "*Item" naming needed)
```

Values: `Document`, `DocumentItem`, `Master`, `Detail`, `List`, `Setting`, `Calendar` (entity -
`Calendar` is the role alias for `view: calendar`); `DocumentTitle` (field); `EntityStatus`
(relation). `Board` / `Gantt` / `Timeline` are reserved and rejected until those templates ship.

## label - stored display name

A stored, read-only `Name` recomputed on every write, so lookups and dropdowns show a meaningful
label instead of a raw id.

```yaml
- name: SalesInvoice
  label: "{Number} - {Date|yyyy MMMM} - {Customer.name}"
```

Tokens are own fields or **one-hop** to-one relation properties (`{Customer.name}`); `|format` is a
date pattern for temporal values - a `month` field's `YYYY-MM` value formats through it too
(`{period|yyyy MMMM}` renders "2026 July"). Deeper paths are rejected - compose by referencing the
related entity's own label (`{Parent.Name}`). Not allowed next to an authored `name` field, and a
token must never reference a `sensitive` field.

## checks - declarative validations

Row-level `exactlyOne` / `compare` / `requiredWhen` / `exists` on every user write; document-level `itemsMin` /
`itemsSumEqual` - and a `requiredWhen` that names a status - gated on a status transition, so
drafting stays unconstrained and a failing transition aborts with the authored message.

```yaml
- name: JournalEntry
  checks:
    - { kind: itemsMin,      count: 1, status: 2, message: "An entry needs at least one line" }
    - { kind: itemsSumEqual, over: [debit, credit], status: 2, message: "Debits must equal credits" }
- name: JournalEntryItem
  checks:
    - { kind: exactlyOne, fields: [debit, credit], message: "Exactly one of debit/credit" }
- name: SalesInvoice
  checks:
    - { kind: compare, field: due,  op: ge, than: date,  message: "Due cannot be before the invoice date" }
    - { kind: compare, field: paid, op: le, than: total, message: "Paid cannot exceed the total" }
    - { kind: requiredWhen, field: Customer.email, when: "sentMethod == 1", status: SENT,
        message: "Sent Method is E-mail but the customer has no e-mail address" }
```

## checks: kind: compare - two values of one row

`compare` relates two of the record's own fields, read as `field <op> than`, where `op` is `ge`,
`gt`, `le`, `lt`, `eq` or `ne`. It states the rule every business document has and no other kind
can express: a due date never before the invoice date, a validity `to` never before its `from`, a
delivery date never before the order date, an amount paid never above the total.

Being row-level it holds from the first save and takes no `status` gate - it is refused with the
authored message (HTTP 400) on every generated surface the record can be written through. Both
operands are the entity's own **fields** (a comparison of two foreign keys means nothing) and must
be in one comparison family: both dates, both timestamps, or both numbers of any width - numbers
compare by value, so a `decimal` against a `long` is exact. A date against a timestamp is refused
rather than coerced, as are a string / boolean / month operand and a field compared with itself.

An **absent operand is not a violation**: a comparison is about two values that exist, and whether
a field may be empty at all is `required:`. A record carrying no `due` passes, and starts failing
the moment a due date is entered behind the date.

::: tip
The alternative - a `calculatedActionOnCreate` / `calculatedActionOnUpdate` class that recomputes
the offending value - *corrects* instead of refusing, so the person who typed the date is never told
it was overruled, and every document type needs its own class for one comparison.
:::

### Against another record, at the move - a gated `than:` formula

With a `status:` gate, `than:` may read **another record**: a formula over the fields of one to-one
relation of the entity, which may point into another model. It states "the figure this document
stored is still what its source says" at the move that relies on it. A VAT protocol drafted from a
purchase invoice must not be issued with a stale base after a credit note changed the invoice:

```yaml
- name: VatProtocol
  checks:
    - kind: compare
      field: base
      op: eq
      than: "PurchaseInvoice.net - PurchaseInvoice.credited"
      status: ISSUED
      message: "The purchase invoice changed since this protocol was drafted"
  relations:
    - { name: PurchaseInvoice, kind: manyToOne, to: PurchaseInvoice, model: purchases }
    - { name: Status, kind: manyToOne, to: ProtocolStatus, function: EntityStatus, init: DRAFT }
```

- The related record is read when the protocol is written carrying `ISSUED` - the Issue transition
  or workflow step. A stale base refuses the Issue (HTTP 400, the authored message). A Cancel moves
  to another status and is never asked.
- The formula takes numbers, `+ - * /`, parentheses, `round`, `abs`, `min`, `max`, `ceil`, `floor`
  and `<relation>.<field>` terms. All terms read the same relation. The left field is a number, and
  the formula's result is rounded to that field's scale.
- A record that points at no related record has no right-hand side, which is not a violation.
- Refused without a `status:` gate: the related record changes on its own, so the rule is about the
  move, not every edit of the draft.
- As with every gated check, a later write of a record that is still in the gate status is judged
  again, against the related record as it then stands.

## checks: kind: requiredWhen - a value required only under a condition

`required: true` says a value must always be there. Most rules about a missing value are not like
that: the value is needed for ONE way of handling the record and meaningless for the others. An
invoice sent by e-mail needs the customer's e-mail address; one sent by post does not, and one
handed over needs neither - so `required` on the address is not the rule, and until this kind
existed the real one could not be declared at all. An e-mailed invoice whose customer carried no
address therefore reached status SENT with nobody to send it to: the mail step logged a no-op for a
recipient it did not have, nothing was stamped on the record, and the clerk who pressed the button
was told it had succeeded.

```yaml
- name: SalesInvoice
  checks:
    # the value lives on the related customer, and is needed at the status that sends the document
    - { kind: requiredWhen, field: Customer.email, when: "sentMethod == 1", status: SENT,
        message: "Sent Method is E-mail but the customer has no e-mail address" }
    # ...and a rule about the record's own field, holding from the first save
    - { kind: requiredWhen, field: reference, when: "kind == 'export'",
        message: "An export needs a reference" }
```

`field:` is the value that must be present: a field of the record, or a one-hop `Relation.field`
over a to-one - including a relation whose target is owned by another model, walked by the same
resolver a notification placeholder and a register lookup use. The related record is loaded and the
field read from it, so a relation that is not set counts as an absent value and the check fires: the
value the rule is about cannot be reached.

`when:` is the condition - one or more `<Property> ==|!= <literal>` comparisons over the record's
own properties, ANDed when given as a list. It compares strings, integers, booleans and a to-one's
key, the types an equality is exact on; a decimal, a double or a date is refused rather than
compared for equality. A literal that is not a value of the compared property's type is refused too,
as is a condition without the comparison shape at all - reading an uninterpretable condition as
"always true" would turn the entry into an unconditional `required` nobody authored, and as "always
false" would switch the rule off, both silently. A status may be named by its seeded name, as
everywhere else a status is referenced.

`status:` is optional, and its presence decides WHEN the rule is evaluated. Without it the rule
holds on every user write, enforced by every generated controller as an HTTP 400 carrying the
message. With it the rule is the generated repository's and runs when the record is persisted
carrying that status - the transition that sends the document, not the drafting before it, which is
what makes the rule expressible at all: a record being typed has not chosen how it will be sent.
The refusal travels on the synchronous transition path, so it reaches the person who completed the
task rather than a background failure nobody is watching.

::: tip
The alternative is a hand-written step: a class that reads the record, a decision that branches on
its answer, a hold task the record parks on, a form for that task and a label for it - roughly
fifteen declarative lines plus a class for one sentence of rule, and it lands the clerk on a hold
task instead of a refusal on the button they pressed. Placing that step AFTER the sending action is
worse: by then the document has been sent, and the refusal has nowhere to go.
:::

## checks: kind: exists - a write that needs a matching row of another entity

Some writes are allowed only when a row of a THIRD entity says so. A billable expense line names a
project and its claim names an employee; the line may be billed to that project only when an
`EmployeeProjectAssignment` row - a composition child of the project, owned by the projects module -
links the two. `agree` compares a property both linked records carry, and `forbidWhen` /
`requiredWhen` read the record and one hop; none of them can ask whether a row exists. So the rule
was a hand-written `calculatedActionOnCreate` that throws, or it was missing and the line was stored
with HTTP 200.

```yaml
uses:
  - { model: projects, project: base-projects }

entities:
  - name: ExpenseClaimItem
    checks:
      - { kind: exists, entity: EmployeeProjectAssignment, model: projects,
          match: { Project: Project, Employee: ExpenseClaim.Employee },
          when: "billable == true", verbs: [create, update],
          message: "Only an employee assigned to the project bills an expense to it" }
  - name: ExpenseClaim
    checks:
      # the same rule, enforced when the claim is submitted rather than while it is drafted
      - { kind: exists, entity: EmployeeProjectAssignment, model: projects,
          match: { Project: Project, Employee: Employee }, status: SUBMITTED,
          message: "Only an employee assigned to the project submits a claim for it" }
```

`entity:` is the entity the row belongs to - one of this model, or, with `model:`, one owned by a
`uses:` model, resolved into that model's generated repository exactly as any other cross-model
reference is. `match:` maps each property of that entity to a path on the record being written: a
field or to-one of the record, or a one-hop `Relation.field`, loaded by its foreign key first. Every
pair must hold on one row. The generated code asks the target repository to `count` the rows matching
a typed `Criteria`, so every value is a bound parameter and nothing is concatenated into SQL.

A **match value that is absent skips the check** - a line with no project is not refused by a rule
about projects. Whether the value must be there is the relation's `required:`, the same reading
`agree`'s default `whenNull: skip` gives an unset side.

`when:` narrows the rule, in the `forbidWhen` grammar (a status by its seeded name). `verbs:` may only
say `[create, update]`: a delete carries no values. `status:` is optional and decides WHERE the rule
runs, as for `requiredWhen`: without it every generated controller (the entity, personal and partner
surfaces) answers HTTP 400 with the message; with it the generated repository enforces it when the
record is persisted carrying that status, so a workflow step or a `transitions:` button moving the
record there is refused on the synchronous path too. The message is translated through the module's
catalogs under `checks.<Entity>_exists_<n>` (or the check's `id:`), like every other check message.

Refused when the model is generated: no `entity`, `match` or `message`; a `model:` missing from
`uses:`; an undeclared local entity, or the record's own entity (an update always matches the row it
writes); a match path that does not resolve; a match property the target does not declare - for a
cross-model target, checked against the owner's `.model`; a pair of different kinds (a foreign key
against a field, two field types), which no row would ever match; `delete` in `verbs`; `severity: warn`;
a `status:` gate on an entity without a `function: EntityStatus` relation.

::: tip
Removing the assignment later does not revisit the lines already stored - the rule is about the write
being made. Make the referencing relation `required: true` when a line must name a project at all.
:::

## checks: severity: warn - warn and confirm instead of refuse

Every check kind above refuses the write. Some rules are not refusals: a second customer with the
same name is legitimate (two companies may share a registered name under different registration
numbers), yet the person typing it should be asked first; a document line at price zero may be a
gift, or a typing mistake. The soft tier states those rules - the write stays possible, and the
person saving it is told and confirms.

```yaml
- name: Customer
  checks:
    - { kind: duplicate, fields: [name], message: "A customer with this name already exists: {match}" }
    - { kind: compare, field: discount, op: le, value: 50, severity: warn, message: "A discount above 50%" }
- name: SalesInvoice
  checks:
    # asked ONCE per document save, for all the lines that break it
    - { kind: itemsCompare, field: price, op: gt, value: 0, message: "{count} line(s) at price zero" }
```

- `severity: warn` softens an ungated row-level check (`compare`, `requiredWhen`, `forbidWhen`,
  `exactlyOne`, `agree`). A check with a `status` gate runs inside a workflow transition, where
  nobody can answer a question, so the two are refused together; a `guard` has its own soft
  outcomes (`task`, `reject`).
- `duplicate` - another record already carries the same `fields` (own fields or to-one relations).
  A `string` or `text` field is compared **ignoring case and surrounding spaces**, so "ACME Ltd" is
  asked about when "Acme Ltd " exists: the rule is the same name typed again, which rarely matches
  byte for byte, and a false positive only costs a confirmation. A to-one and a number compare
  exactly. `{match}` in the message is replaced with the existing record's label (its `name`, else
  its id), so the warning says which record it collides with. Always a warning; the hard version is
  `unique:`.
- `itemsCompare` - on the document: every item's `field` compared with `op` to the `value` literal.
  `{count}` in the message is the number of lines that break it. Always a warning; the hard version
  is a `compare` on the items entity.

The warning is enforced by the server, so a REST client is told the same thing a form is: an
unconfirmed write is answered `428 Precondition Required` listing the warnings, and nothing is
written.

```json
{ "errorType": "ConfirmationRequired",
  "warnings": [ { "code": "Customer.duplicate.0", "message": "A customer with this name already exists: Acme Ltd" } ] }
```

The caller repeats the same request with the codes in the `X-Confirm-Warnings` header
(comma-separated); a confirmation covers only the codes it names, so a warning that appears only on
the repeat is asked again. The generated forms turn the 428 into one confirm dialog and the repeat.
A process step or a job writes on nobody's behalf and is never stopped by a warning.

## checks: kind: guard - precondition over an aggregate

```yaml
- name: StockMovement
  checks:
    - kind: guard
      aggregate: onHand                 # an `aggregates` entry whose `of` is THIS entity
      minimum: 0                        # recomputed total (prior rows + this row) stays >= minimum
      message: "Insufficient stock"
      enabledBy: BLOCK_NEGATIVE_STOCK   # optional: enforced only while the config key is "true"
- name: SalesOrder
  checks:
    - kind: guard
      aggregate: openExposure
      minimum: 0
      outcome: task                     # accept the write, mark it for a human step
      marker: withinCredit
- name: LeaveRequest
  checks:
    - kind: guard
      aggregate: remaining
      minimum: 0
      outcome: reject                   # accept the write, file it already rejected
      setStatus: 4
```

| `outcome` | Companion | A violating write |
| --- | --- | --- |
| `block` (default) | - | throws `ValidationException`, mapped to 4xx; nothing stored |
| `task` | `marker:` boolean field | stored; the marker is set false (true whenever the guard holds) |
| `reject` | `setStatus:` status seed id | stored; the `function: EntityStatus` FK is set to that value |

Emitted into the generated repository's save and update paths. The total is recomputed
SYNCHRONOUSLY from the guarded entity's own rows for the incoming key-tuple (excluding the row being
updated), not read from the materialised aggregate target, so the decision cannot race the aggregate
handler. Guard and aggregate are therefore two independent computations of the same total, and the
guard is the authoritative one.

A blocking guard also holds for the record that **leaves** its key-tuple - its delete (from any of
the generated REST controllers, a composition cascade, a `whenTargetDeleted: cascade`, or a generated
handler deleting through the repository) and an update that moves it to another key. The removal is
refused with the guard's `message` when the record's own value is positive and the rows left in the
tuple fall below `minimum`: a stock receipt cannot be deleted, or re-pointed to another item, after
the stock it brought was issued. Taking out a zero or negative value (an issue) raises the total and
is never refused, and a record deleted together with the target of one of its grouping keys is not
checked - the whole tuple goes with it. `outcome: task` and `outcome: reject` never fail a write and
are not applied to a removal (dirigible #8965).

`outcome: task` stamps a flag; it does not create or route to a task. A process `decision` step
reads the marker and routes the record. `outcome: reject` requires an `EntityStatus` relation. A
companion attribute belonging to another outcome is a generation error, not ignored.

## immutableWhen / immutable - user-write immutability

```yaml
- name: JournalEntry
  immutableWhen: "Status == 2"   # while POSTED, REST update/delete return 409 (join terms with ||)
- name: InvoiceSnapshot
  immutable: true                # append-only: e.g. the frozen copy stored when an invoice is SENT
```

`immutableWhen` requires a `function: EntityStatus` relation; `immutable: true` needs none and is
mutually exclusive with it. Workflow/system writes through the repository stay possible -
corrections to an immutable record are flow-generated reversals, never edits. (`immutableIn:` is
the pre-rename spelling, rejected with a migration message.)

**The lock reaches the document's lines.** A composition child declares no immutability of its own -
the lock belongs to the document - but its writes recompute the master's totals, so a line write on
a locked document would rewrite exactly what the lock protects: after the number was stamped, after
the immutable PDF snapshot was taken, after the entry posted to the ledger. Creating, editing or
deleting a line of a locked master is therefore refused with the same **409** by the child's own
controller, on every REST surface (the power controller and the partner / personal ones). The
generated UI already withheld the affordance; this is the server agreeing with it. Declare
[`locksWithMaster: false`](#lockswithmaster-a-child-collection-that-outlives-its-master-s-lock) on a
collection that must go on being recorded past the lock.

## period / immutableInPeriod - date-based immutability

`immutableWhen` freezes a record for what it **is**: a journal entry stops being editable because
its own status says POSTED. Accounting also needs the other axis - freezing a record for **when it
falls**. Once the accountant closes March, nothing dated in March may be created, edited or deleted
any more, whatever status the individual record carries: not a draft nobody posted, not a document
someone was still correcting, not a line added to an already-issued invoice. The close is the point
at which the month's figures were reported, and they have to stop moving.

Two declarations, because the two facts live in two places. A fiscal period is an ordinary entity -
two dates and a lifecycle - so the **register** states what only the register knows:

```yaml
- name: AccountingPeriod
  period:
    start: startDate
    end: endDate                       # inclusive
    closedWhen: "Status == CLOSED"     # the immutableWhen grammar; seeded names or ids
  fields:
    - { name: id,        type: integer, primaryKey: true, generated: true }
    - { name: name,      type: string, length: 100 }
    - { name: startDate, type: date, required: true }
    - { name: endDate,   type: date, required: true }
  relations:
    - { name: Status, kind: manyToOne, to: PeriodStatus, function: EntityStatus, init: OPEN }
```

...and each **guarded** entity spends one line naming the register plus which of its own dates
decides the window it falls in:

```yaml
- name: JournalEntry
  immutableInPeriod: { period: AccountingPeriod, date: entryDate }
```

Which date counts is a modelling decision, not a convention - the issue date, the tax event date and
the posting date are three different answers, and different jurisdictions pick different ones - so
it is authored, never inferred.

Closing a period needs no new machinery: it is a status transition, so a
[`transitions`](#transitions-guarded-status-flips) button, a `lifecycle` edge or a workflow
step does it. Nothing in this construct ever writes the register.

### What the lock refuses

While the register row covering the record's date is closed, the REST surface answers **409**:

| operation | refused because |
| --- | --- |
| update / delete of a record dated inside a closed window | its figures were reported |
| **create** dated inside a closed window | this is most of what closing a period means - and unlike `immutableWhen`, which has no create to guard (a fresh record has no status yet) |
| update that **moves** a record into a closed window | checked against the incoming date as well as the stored one, or the guard would protect only what was already there |

Workflow and system writes through the repository stay possible, exactly as for `immutableWhen`: a
correction to a closed period is a reversal booked in an open one, never an edit of the original,
and the flow that books it has to be able to write.

The `GET /{id}/mutable` pre-check the status lock already exposes answers for this guard too, so a
directly typed `/edit` URL opens read-only instead of failing on Save. The browse tables keep their
**baked** per-row status check, which a data-driven period lock cannot join - a row's Edit opens a
read-only form rather than being hidden.

### Rules

- **A date covered by no period is open.** Periods are opened as they are needed, and an undeclared
  future month must not freeze what is booked into it, so "no covering row" can only mean open. A
  record whose date is unset falls in no period and stays writable.
- **Both bounds are `date` fields and both are required.** A timestamp bound would make "the period
  covering this date" depend on a time of day nobody authored. The end bound is inclusive.
- `closedWhen` is the `immutableWhen` grammar over the register's **own** `function: EntityStatus`
  relation - terms `<Status> == <seed id>` joined with `||`, [seeded
  names](#statuses-by-name-not-by-id) accepted. A register with no such relation, or with no
  `closedWhen`, is a validation error: nothing would ever close it.
- **More than one covering row is not an error.** If any covering row is closed, the record is
  frozen. Overlapping periods are a data question, not a modelling one.
- The guarded `date` must be a `date` field of the guarded entity itself.
- **The lock reaches the document's lines**, exactly as the status lock does - a line write
  recomputes the master's totals, so a document dated in a closed period freezes its lines with it.
  [`locksWithMaster: false`](#lockswithmaster-a-child-collection-that-outlives-its-master-s-lock) is
  the same opt-out.
- `immutableInPeriod` and `immutableWhen` **compose**: an entity may declare either, both or
  neither, and a record frozen by either is frozen.
- **The register is an entity of the same model.** The guard is generated alongside what it guards
  and reads the register directly; a register owned by another model is emitted as a read-only
  projection with no repository to query, so it is refused at generate time rather than silently
  producing a guard that never fires.

## lifecycle - the legal status graph

Every other status construct states one edge at a time: `init:` says where a record starts, a
`transitions` button guards the flips a user performs *through that button*, a workflow step sets a
status, a `checks` rejection files a record in another. Nothing states which moves are legal at all -
so a workflow branch, a glue action or a plain REST call can move a document from any status to any
other, and the model has no opinion about it.

`lifecycle:` states the whole graph, once:

```yaml
- name: SalesInvoice
  lifecycle:
    edges:
      - { from: DRAFT,  to: [ISSUED, CANCELLED] }
      - { from: ISSUED, to: [PAID, VOIDED] }
  relations:
    - { name: status, kind: manyToOne, to: SalesInvoiceStatus, function: EntityStatus, init: DRAFT }
```

- One entry per **source** status, listing every status reachable from it. Either side accepts a
  seeded status name or its id (see [Statuses by name](#statuses-by-name-not-by-id)).
- The graph is always over the entity's `function: EntityStatus` relation, so it names no column.
  (An `on:` key would be redundant - and YAML reads a bare `on` as the boolean `true`, so it could
  never bind; it is rejected rather than silently dropped.)
- The nomenclature must be seeded in the same intent. A status entity owned by another model is
  seeded there, and so is its lifecycle.
- A status that is no edge's `from` is terminal.

**Where it is enforced.** In the generated **repository** - the one place every status write passes
through, whoever performs it: the REST update, the transition controller's targeted write, a workflow
`setRelationField`, a rollup or a hand-written custom action. An unmodeled move is rejected with
**HTTP 400** and a message naming both statuses ("This SalesInvoice cannot move from ISSUED to DRAFT
- that is not a step its lifecycle allows"), and the record is left untouched. Guarding the
transition endpoints alone would leave every other writer free to jump anywhere, which is the hole
the declaration closes.

Where the status relation declares `init:`, the graph also fixes where a record may **enter** it: a
create carrying any other status is refused, since entering mid-lifecycle skips the graph rather than
travelling it. (The system's own create-time filing - an aggregate guard's `outcome: reject` - runs
after that check, so it still files the record where the model says it belongs.)

**What it makes impossible at generate time.** With a lifecycle declared, `transitions` become
presentation over its edges: each `from` status of a button must reach its `setStatus` along a
declared edge, and a status written by a workflow step or forced by a check's rejection must be one
some edge reaches. A reject path transiting through an approved status is reported when the intent is
read, not discovered in production.

`lifecycle:` composes with [`stage:`](#stage-what-a-status-means-to-the-lifecycle): a stage says what
a status *means* (draft / live / cancelled / void) and keeps a draft or voided document out of a
revenue total; the lifecycle says how a record may *move*.

## A status the flow writes is the flow's own

An entity whose status is driven by a `processes:` flow declares, by declaring the flow, who moves
that column. Until the generated controllers knew that, the `function: EntityStatus` relation was an
ordinary writable property on every REST surface, and a direct write moved the document anywhere:

```
PUT /.../VacationRequestController/7
{ ..., "Status": 3 }          # 3 = APPROVED
-> 200
```

The record is APPROVED with the flow bypassed end to end - the capacity check never ran, no manager
ever saw a task, the delegate that charges the employee's leave account never ran. The document reads
approved and the accounts do not know about it.

So when a `processes:` step writes the status (`setRelationField`, on the trigger entity or
[one hop away](#processes-workflows) on a related one), every generated controller -
power, personal and partner - refuses a create or update that sets or changes that column:

```
409  'Status' changes through the workflow, not a direct edit
```

Nothing the model declares loses a way to move the status: a workflow step and a
[`transitions`](#transitions-guarded-status-flips) button write the column through the targeted
write path, never through a whole-record create or update.

**What is deliberately not refused:**

- **An absent value.** A caller sends the fields its form edits, so a payload that does not mention
  the status keeps the stored one - which is also what stops a partial update from erasing it.
- **A create carrying the declared start.** With `init:` on the status relation, a create naming
  exactly that status is accepted; any other value is refused, as is any value at all when no `init:`
  is declared. A record cannot be created in the middle of its own flow.

**A `transitions` button alone does not claim the column.** A button is a user action over a status a
person may also hold otherwise, and the construct that guards every other hand write is
[`lifecycle:`](#lifecycle-the-legal-status-graph) - enforced in the repository precisely because
writers other than the button exist. Closing the plain write wherever a button exists would leave an
unmodeled move reachable from nowhere and the state machine's refusal observable from nowhere.

An entity whose status no flow writes generates exactly as before.

## phases - a moment an enrichment announces

Not everything a record needs is known when the row is inserted. A stock movement's cost comes from a
moving-average pool, a snapshot column is copied from a register, an identifier comes back from an
external system - all computed by a listener on the record's create event and written back afterwards.
That write-back must not publish an update event, or it re-fires every `onUpdate` consumer for a change
the user never made; so it is silent, and a consumer bound to `onCreate` **races** it. Two listeners on
one event have no order between them, so the consumer may read the row before the value is there and
produce a plausible-looking record computed from a null.

`phases:` declares the moments an entity announces, and the enrichment gets a channel of its own:

```yaml
entities:
  - name: StockMovement
    phases: [costed]
    fields:
      - { name: id,        type: integer, primaryKey: true, generated: true }
      - { name: costValue, type: decimal, precision: 18, scale: 2 }
```

The generated repository gains one `announce<Phase>(id, values)` method per declared phase. The
enriching listener writes through it - one targeted write carrying both the values and the notice, so
they commit together:

```java
new StockMovementRepository().announceCosted(movement.Id, java.util.Map.of("CostValue", cost));
```

Consumers bind the phase instead of the insert:

```yaml
postings:
  - name: cogsPosting
    event: { onPhase: StockMovement, phase: costed }
    creates: JournalEntry
    backReference: StockMovement
    rule: { entity: PostingRule, match: { documentType: "Goods Issue" } }
    items:
      - { Account: rule(costOfSalesAccount), debit: "CostValue" }
      - { Account: rule(inventoryAccount),   credit: "CostValue" }
```

`onPhase` is accepted by `postings`, `notifications`, `integrations`, `outbound` and an event-driven
`generates`; its `when:` guard is optional there, the phase already being one moment. A phase name is a
lower-camel identifier and may not be one of the platform channels (`updated`, `deleted`,
`transitioned`, `rekeyed`). A consumer binding a phase the entity does not declare fails the parse; a
cross-model source declares its phases in its own model, so the name is not checked from the consumer's
side there.

Declare a phase only for what a listener adds after the insert - a `calculatedOnCreate` expression, a
`calculatedActionOnCreate` action, a `number:` stamp and a document's own totals are already in the row
the create event carries. See [the enrichment axis](/help/intent/glue#phases-the-enrichment-axis).

## locksWithMaster - a child collection that outlives its master's lock

```yaml
- name: SalesInvoice
  immutableWhen: "Status == 3"        # ISSUED: the document's own content freezes
- name: SalesInvoiceCustomerPayment
  locksWithMaster: false              # ...but money keeps being recorded against it
  relations:
    - { name: SalesInvoice, kind: manyToOne, to: SalesInvoice, composition: true, required: true }
```

A master's immutability covers the document's own content, and by default it
[reaches the document's lines](#immutablewhen-immutable-user-write-immutability) - a child collection
freezes with its master, in the panel *and* at the REST layer. For some collections that is wrong:
the Add button and row actions on an invoice's allocations panel then exist only while the invoice
is DRAFT, i.e. never in the state where allocations matter.

`locksWithMaster: false` says so in the model: this collection keeps its user writes past the
master's lock, affordances and endpoints together. Content and settlement are different lifecycles
on the same document - an issued invoice's lines are frozen while money keeps arriving against it
for months.

One declaration governs both halves, so the screen and the server can never disagree about a given
collection. Engine-level writers are unaffected either way: auto-settlement, roll-ups, workflow
delegates and the void transition write through the repository rather than the controller, exactly
as the master's own guard already assumes.

Default `true`. Parse-validated on both halves - it must be a composition child, and its master must
actually declare `immutableWhen` / `immutable`, so an inert declaration fails at generate time
instead of quietly doing nothing. A document's own **line items** are unaffected by the flag: they
render in the items pane, not a child panel, and stay locked with the document.

## whenMasterDeleted - deleting a master and the children it owns

```yaml
- name: SalesOrderItem
  relations:
    # deleted with the order - the default, so the key may be omitted
    - { name: order, kind: manyToOne, to: SalesOrder, composition: true, required: true, whenMasterDeleted: cascade }

- name: SalesOrderCopy
  relations:
    # the order cannot be deleted while a copy of it exists
    - { name: order, kind: manyToOne, to: SalesOrder, composition: true, required: true, whenMasterDeleted: refuse }
```

`composition: true` declares ownership: the child is a detail of its master, managed under it, with a
NOT NULL foreign key because it cannot exist without it. So a delete of the master must not leave
those rows behind, and an orphan is a bad kind of invisible - no page renders it, since a detail is
reached through its master and the master is gone, while every report, roll-up and aggregate over the
child keeps counting it. A deleted vacation request left its five days charging the entitlement,
which stayed EXHAUSTED with the request itself no longer openable.

The cascade is generated for **every** composition, whether or not the key is authored, because it is
what composition means:

- Each child is deleted **through its own repository**, so its delete event fires (roll-ups and
  aggregates over the child relinquish what they counted), its `history` trail records the deletion,
  and its own composition children go with it - a chain of any depth unwinds level by level.
- The master's delete and the children's are **one transaction**. A repository call is otherwise its
  own transaction, so a failure half-way through would commit some of the children and keep the
  record - the orphan state the cascade exists to prevent.
- The enforcement sits in the generated repository, not in the controller, so it holds for every
  writer: a reaction, a schedule and a cascade from a further master reach the same rows.

`whenMasterDeleted: refuse` is the author's alternative for a collection that must be removed
deliberately - a printed copy, an archived attachment. The master's delete is rejected while any such
child exists, with a message naming both entities:

```
This Sales Order still has Sales Order Copy records - delete those first
```

That is a 400 with the message, like every other repository-enforced refusal (`checks:`, the
`lifecycle` graph) - the generated UI surfaces it on the Delete action. Once the children are gone
the master deletes normally.

Default `cascade`. Parse-validated: the key belongs on a `composition: true` to-one, and on the
entity's **first** composition (its ownership edge) - a later composition is emitted as a plain
association, so the key there would ask for a cascade that never runs. Any value other than
`cascade` / `refuse` is refused by name. A model that authors nothing generates byte-identically to
before, save the cascade itself.

Deleting a record that is under a workflow is the same question one altitude up: a process's
`whenDeleted: abort | refuse` retires or protects the in-flight instance, while `whenMasterDeleted`
decides the data below it. They are independent - a document under approval with lines and a
`refuse` on either side is refused by that side.

## history - the shadow change trail

```yaml
- name: Contract
  audit: true
  history: true                  # every write recorded as field-level deltas
  fields:
    - { name: id,     type: integer, primaryKey: true }
    - { name: amount, type: decimal }
```

`audit: true` keeps only the LAST writer and time, in four columns of the row itself. `history: true`
keeps the whole trail: the entity gains a sibling `<TABLE>_HISTORY` shadow table - the same pattern as
the multilingual `<TABLE>_LANG` table - shaped
`GUID, Id, Operation, Property, OldValue, NewValue, ChangedAt, ChangedBy, Source`, and the generated
repository appends **one row per property whose value actually changed** on every write path it owns:
create (`null -> value`), update, the event-free system update, the targeted `updateProperty` /
`updateProperties` writes, a document master's totals recalculation, and delete (`value -> null`).

`Source` is `USER` or `SYSTEM`. The user-facing paths record `USER`; every targeted / system write -
a roll-up total, a workflow write-back, a process trigger stamping `ProcessId` - records `SYSTEM`.
Once a number the application moved and an amount a person typed sit in the same column, nothing
downstream can tell them apart, and "who changed this" is the first question asked of a trail.

The trail is read-only end to end. The entity's own controller exposes `GET /{id}/history` (404 on an
unknown record - never an empty trail a caller could read as "nothing happened here"), and the
generated manage form and document view render it as a **History** card in the right sidebar. No
create, update or delete verb exists for the shadow table on any surface, which is what makes it
append-only by construction rather than by policy.

What is deliberately NOT recorded:

- the **primary key** (it never changes) and the **audit columns** (they restate what the entry
  already carries - who and when);
- values that differ only in representation - a recomputed decimal of a different scale, a
  translated overlay of a stored value. The before-image is read WITHOUT the multilingual overlay, so
  a translated read never reports an edit nobody made;
- rows written outside the generated repository: **CSVIM seeds** and direct database writes have no
  history, which is correct - nobody wrote them.

The **personal and partner surfaces expose no history endpoint**. A scoped controller strips
`sensitive:` fields from its responses, so handing it a trail carrying those fields' old and new
values would leak exactly what the scoping hides. When a scoped History panel is wanted it arrives
with its per-property filter.

The append happens after the entity write, on its own connection - the store commits every operation
in its own transaction, so there is no enclosing transaction to join. A failure to append is logged at
ERROR and does not fail the business write, which has already been persisted.

Use it for the entities a regulated domain must be able to reconstruct, and only for those: it
multiplies the write volume of the entity.

## hierarchy / leafOnly - tree entities

```yaml
- name: Account
  hierarchy: Parent                                        # the tree edge (self-relation)
  relations:
    - { name: Parent, kind: manyToOne, to: Account }
# elsewhere - only leaf accounts are referenceable (server-enforced):
- { name: Account, kind: manyToOne, to: Account, model: accounts, leafOnly: true }
```

The list renders as an expandable tree; the server rejects cycles and leaf-only references to a
node with children.

## multilingual - translated master data

```yaml
languages: [en, bg]            # the languages this module PROVIDES translations for
entities:
  - name: UoM
    kind: setting
    multilingual: true         # sibling <TABLE>_LANG table; reads overlay per Accept-Language
```

Translations are seeds with a `language:` code (see [seeds](#seeds-initial-data)). The
platform's supported language set is `DIRIGIBLE_APPLICATION_LANGUAGES`.

A [report](#reports-read-only-aggregations) column bound to a translatable property is served in
the caller's language too - the generated query LEFT-joins `<TABLE>_LANG` on a bound `:language`
parameter and falls back to the base value - so a report grouping by a multilingual nomenclature
shows the same term as the list page beside it. Report **filters** (`filter:`, `scope:`, per-column
conditions) stay on the base table, so translating content never changes which rows a report
returns.

### A key is not a label (`translatable: false`)

Translatability is derived from the **type**, so on a multilingual entity every string property
gets a `_LANG` column. That is right for a label and wrong for a **key** - the column a
[posting](#postings-source-document-to-ledger)'s `rule.match` selects on, the
business key an [arrival](/help/intent/glue#inbound-arrivals-from-outside)'s `lookup` / `by`
resolves a relation by, a code another model refers to. Mark such a field `translatable: false`:

```yaml
entities:
  - name: PostingRule
    kind: setting
    multilingual: true
    fields:
      - { name: id,           type: integer, primaryKey: true, generated: true }
      - { name: name,         type: string }                       # a label - translated
      - { name: documentType, type: string, translatable: false }  # a key - never translated
```

The field then has no `_LANG` column at all, which is the only place a translation can live: it is
never overlaid on a read, a report column bound to it reads the stored value, and a translation
seed that sets it is refused.

::: warning Why this matters
Without the marker the match is on a moving target. The read overlay shows the translated value,
saving the record from the UI writes that value into the **base** column (translations are
maintained through seeds, not the generated forms), and from then on the literal the intent was
authored with matches nothing. Nothing fails: the posting simply never fires again for that
language and the document sits on the unposted worklist with no explanation.
:::

Generate refuses a `rule.match` column and a lookup `by:` field that is translated, naming this
marker - and refuses the marker itself where it cannot mean anything (a non-multilingual entity, a
non-string field), rather than accepting it and ignoring it.

## Calculated fields / actions

Neutral arithmetic expressions run on the server and preview live in the UI; date functions
included. For logic beyond an expression, a hand-written `CalculatedField` component is called
out.

```yaml
- { name: net, type: decimal, calculatedOnCreate: "Quantity * Price", calculatedOnUpdate: "Quantity * Price" }
- { name: days, type: decimal, readOnly: true,
    calculatedOnCreate: "businessDaysBetween(FromDate, ToDate)" }     # also daysBetween, monthsBetween
- { name: Barcode, type: string, calculatedActionOnCreate: BarcodeAction }  # + entity imports:
```

For document numbers use the first-class [`number`](#number-document-numbering) attribute below, not
a calculated action - the platform owns a gap-free sequence for you.

## number - document numbering

Turns a string field into a platform-numbered document field. The platform owns a **gap-free,
per-tenant sequence per series** and stamps the field automatically - no hand-written number action
or delegate. The intent declares only a **reference to a series** - never how the number looks.

```yaml
# stamped on create (the number exists the moment the record is saved):
- { name: Number, type: string, number: { series: Proforma, stampOn: create } }

# partitioned per company, stamped at a modeled issue step (a UUID placeholder holds the field until then):
- name: Number
  type: string
  number:
    series: Sales Invoice   # documents sharing one legal range pass the same series
    per: Company            # optional: a to-one relation whose value partitions the sequence
    stampOn: issue          # create | issue
```

- **`series`** (mandatory) - the sequence identity. Give several document types (invoice, credit
  note, debit note) the **same series** to share one running number.
- **`per`** (optional) - a to-one relation of the entity whose value **partitions** the series:
  each partition value gets its own sequence, prefix and width. The canonical use is
  `per: Company` - two legal entities in one tenant each owe their own sequential range and must
  never share a counter. Identical numbers across partitions are correct; the partition only
  selects which sequence to draw from and never appears in the number. An `EntityStatus` relation
  cannot partition a series.
- **`stampOn`** - `create` stamps the real number on insert; `issue` puts a UUID placeholder on the
  field at create and generates a `gen/events/<Entity>NumberStamp` delegate that stamps the real
  number when the process reaches the step wired with `delegate: gen.events.<Entity>NumberStamp`.
  Stamping is **idempotent** - re-issuing after an amend keeps the same number. A document whose
  Issue is a [`transitions`](#transitions-guarded-status-flips) button rather than a process step
  is numbered by that button: declare `stamp: number` on it.

### The series is tenant configuration, not model

A number series is a **tenant-level business object**, not a module asset. A number renders as **a
literal prefix plus the sequence zero-padded to a total width** (`SI00000042`) - there is no token
grammar, and neither the prefix nor the width is authored in the intent: baking a format into the
model would force a market that numbers documents differently to fork and regenerate the
application.

A module declares the series it needs in a **`.numbers` artefact** at the project root - a
requirement declaration, exactly as `.roles` declares roles (authored by hand, never generated):

```json
{"series": [{"name": "Sales Invoice", "prefix": "SI", "size": 10}]}
```

At publish, the `.numbers` synchronizer provisions each declared series **per tenant** when the
tenant has none yet - an existing series keeps its live counter and whatever shape its
administrator configured. Two modules may declare the same series only **identically** (a shared
legal range provisions once); a differing re-declaration fails that artefact loudly, naming both
modules. Unpublishing a module never removes a series or its counter - allocated ranges are
business history.

A **partitioned** series (`per:`) may additionally declare its **partition source** - the physical
table its partition values come from, with the key and display-label columns (authored physical
coordinates, exactly like a `.csvim`'s table and columns):

```json
{"series": [{"name": "Sales Invoice", "prefix": "SI", "size": 10,
             "partitions": {"table": "CRM_COMPANY", "key": "COMPANY_ID", "label": "COMPANY_NAME"}}]}
```

With a partition source declared, the **Document Numbering** settings label each partition row by
the entity's display name ("Sales Invoice — ACME Ltd." instead of a raw id) and list a row for
**every** partition value before its first allocation - so an operator seeds a company's starting
number before its first document is issued; saving such a row provisions it exactly as the first
allocation would have (the base row's shape, then the edit). The identifiers must be plain SQL
names (validated at parse), and a differing cross-module re-declaration fails the artefact just
like a differing shape.

Sequences are **continuous and never auto-reset**. A jurisdiction that restarts numbering each year
does it by an administrator setting the prefix and the next value (e.g. prefix `2027-`, next `1`,
in January) in the application shell's **Document Numbering** settings - visible and auditable,
rather than a hidden reset rule that could mint the same number twice. Allocating from a series no
`.numbers` artefact declares fails loudly - a document must never carry a number in a shape nobody
chose.

The field is read-only in the UI, and the create-time UUID placeholder is hidden in document titles
until the real number is stamped. Each series' prefix, total width and next value are configured
per tenant in the **Document Numbering** settings, and series are reachable from bespoke code
through the Java SDK [`DocumentNumbers`](/sdk/numbering/documentnumbers) facade.

## view - calendar, range, slots

```yaml
- name: EmployeeDayAllocation
  view: calendar                                   # month/week calendar of records
  calendar: { start: day, title: note }            # start (date/timestamp) required; end/title/color optional
- name: VacationRequest
  view: range                                      # from-to bars (leave calendar)
  calendar: { start: fromDate, end: toDate }
- name: Appointment
  view: slots                                      # slot-picker booking page
  slots: { start: startTime }
```

### A calendar scoped to one record

`calendar.scope` names a to-one relation the calendar filters by. The calendar page then reads
`?<Relation>=<id>` off its own route, shows only the records of that parent, and prefills the
relation when a day is clicked - one timesheet's day allocations rather than everybody's:

```yaml
- name: EmployeeDayAllocation
  view: calendar
  calendar: { start: day, title: hours, scope: timesheet }
  relations:
    - { name: timesheet, kind: manyToOne, to: EmployeeTimesheet, required: true }
```

The record the calendar is scoped **by** links into it: `EmployeeTimesheet`'s own surfaces - its
form, its document header and the record pane of its browse list or master - each carry an
"Employee Day Allocations" button that opens the calendar already filtered to that timesheet.
Nothing is authored for the link; declaring `scope:` is enough. The scope relation must belong to
this model, since the pages carrying the button are generated from it; a cross-model scope still
filters, but generates no button.

### A view adds a page

`view: calendar`, `view: range` and `view: slots` **add** a page - they never take one away. The
entity keeps the layout its structure implies (a list, a master-detail, or a document editor) and the
view joins it:

| Route | Page |
|---|---|
| `/<Entity>` | the calendar, or the slot picker |
| `/<Entity>/list` | the entity's own browse page (list / master / document list) |
| `/<Entity>/create`, `/<Entity>/{id}/edit` | the entity's own editor |

Both browse pages carry a switch to the other, and choosing a day, an event or a free slot opens the
entity's own editor. So `function: Document` composes with `view: calendar` **and** with
`view: slots`: the documents are browsed on a calendar (or booked from a picker) and still edited on
the document page, with their line items, Print button and inline process tasks. A picker is how a
record is *created*; the list or document page is how it is worked with afterwards, and an author
needs both. The personal (My) surface mirrors the calendar - `/my/<Entity>` is the calendar,
`/my/<Entity>/list` the list.

### A document's line items on a calendar

When the entity declaring `view: calendar` is a document's **line-items** child, the document's items
pane *is* the calendar instead of the row grid - the shape for a day-grained line, such as a booked
day or an allocated hour:

```yaml
- name: Roster
  function: Document
- name: RosterItem
  function: DocumentItem
  view: calendar
  calendar: { start: day, title: Person }
  fields:
    - { name: day,   type: date, required: true }
    - { name: hours, type: decimal, precision: 18, scale: 2 }
```

The document keeps its header, totals and Print; only the items pane changes. Clicking an event edits
that line in the usual line dialog, clicking an empty day adds one with that date filled in, and
Delete moves into the dialog (a calendar has no per-row menu). It cannot be combined with
[`documentItemsLayout: chat`](#documentitemslayout-chat-conversation-threads), which claims the same
pane.

## share - an issued document through a link

`share:` on a document entity lets a user hand the **issued copy** of a record - the stored file of
its `function: Snapshot` child - to a reader without an account, through a link created on the
record. Off unless declared; no setting makes an undeclared entity shareable.

```yaml
- name: SalesInvoice
  function: Document
  share:
    when: "status == ISSUED"      # required - only a record in this state can get a link
    copy: SalesInvoiceCopy        # required - the function: Snapshot child whose stored file is served
    roles: [SalesInvoiceShare]    # required - who may create and revoke links; [] admits nobody
    expiresAfterDays: 0           # optional - 0 (default) = permanent; a tenant can only shorten it
    expiry:                       # optional - the first entry the record meets sets the link's life
      - { when: "Customer.Kind == 2", days: 30 }
```

The link carries a random token unrelated to the record's `uuid`, is shown once, can be revoked at
once and may expire. `GET /public/share/<token>` serves only the stored copy
that was the record's newest when the link was created; a record that leaves
the `when:` state loses its links for good. Rejected at Generate: a missing `when:`, `copy:` or
`roles:`, a `copy:` that is not a Snapshot composition child of a printable document, a role
`permissions` does not declare, an `expiresAfterDays` outside 0..3650, and any personal entity - a
link is a bearer credential, so a personal document stays behind sign-in.

`expiry:` reads a link's life from the record (eclipse-dirigible/dirigible#8620): a list of
`{ when, days }`, the first entry whose `when` the record meets when the link is created gives the
link its life, `expiresAfterDays` covers the rest - so an invoice to a private individual gets a
30-day link while a business's stays permanent. `when` is a
[`forbidWhen`](#checks-declarative-validations)-style condition: the
record's own field or one hop away (`Customer.Kind == 2`; a cross-model nomenclature by its numeric
id). The life is fixed when the link is created, for a mailed link too, and the tenant's cap still
shortens it. Rejected at Generate: an empty list, an entry without `when` or `days`, `days` outside
0..3650, a term that does not resolve or compares a value of the wrong type.

To mail the link, put `{shareUrl}` in a notify `body:` / `html:`: the send creates a new link under
the same rules, recorded as created by the system, and is not sent when no link can be made (bind
it to a step after the snapshot delegate); a send that fails revokes the link it created, so retries
during a mail outage leave no live link nobody received. Refused on an entity without `share:`, in a `subject:`,
in a `forEach` and on a cross-model schedule source.

The record page's Share links section, the public route, the generated endpoints, mailing a link
and the settings are described in [Sharing a document through a link](/help/intent/sharing).

## personal / partner - row-scoped surfaces

A record-owning to-one relation can scope an entity to the logged-in staff user or external
partner, adding a second generated controller with server-side row-level filtering.

```yaml
- name: Employee
  identity: email                    # field matched against the login username
- name: Expense
  relations:
    - { name: Employee, kind: manyToOne, to: Employee, personal: true }   # staff owner
    - { name: Supplier, kind: manyToOne, to: Supplier, partner: true }    # external-partner owner
  fields:
    - { name: rate, type: decimal, sensitive: true }   # stripped from the scoped surfaces
```

`identity` (on the person/partner entity) declares how a login maps to a record. `personal: true`
(at most one per entity) generates an `<Entity>MyController` filtered to the caller's owned records
on the personal shell; `partner: true` the mirror `<Entity>PartnerController` on the Partner shell
(`/services/web/partner/`, gated by the Customer / Supplier / Partner IdP roles). A `sensitive:
true` field is stripped from those scoped responses and ignored on their writes (enforced
server-side, not merely hidden). The regular controller is unaffected; an entity may carry both.
`personalReadOnly: true` makes a personal surface see-only - the scoped writes are refused and the
pages render no new/edit/delete. Alongside `personal: true` it closes the declaring entity's own
surface, for records the owner may see but never author (a balance, a payslip). On a **composition
relation** it closes only that child's inherited surface while the parent stays writable - the scope
still comes from the parent, the writes do not - which is the shape of a header the owner authors
whose lines a generator writes (a leave request whose day rows the approval flow charges against an
entitlement): the child's `<Child>MyController` answers 403 and the parent's my/document page renders
no Add on that items panel, no row actions and no Add on that child panel, while the header keeps its
Save and Delete. The key is refused where it would be carried nowhere - on a relation that is neither
`personal: true` nor a composition, on a second composition of the same entity, or on a child whose
master has no personal surface to inherit.

**Act as (delegated entry).** At runtime an ADMINISTRATOR can arm an *acting identity* for their
session (`/services/core/actas`; the shells offer it as "Enter data as..." / "Act as...") and work
the personal surfaces in that identity's name - the manager-does-the-entry mode for users who never
touch a computer. Only the identity resolution and the Inbox's assignee-task query read the
override: authentication, roles and audit stamping stay the real user's, so a delegated record
carries the acting person as its owner **and** the real user in `CreatedBy`/`UpdatedBy`;
`sensitive` stripping and `personalReadOnly` refusals hold unchanged. Requires nothing in the
intent - every `personal: true` surface inherits the mode.

### owner - a Mine filter on the standard list

`personal:` is employee self-service: a second controller and a Personal-shell surface through which
the owner also writes. A business register whose rows belong to a person - a sales rep's quotations,
leads and opportunities, a buyer's RFQs, an agent's tickets - usually wants only a **Mine** view of
its standard list. Mark its to-one relation to the identity entity `owner: true`:

```yaml
- name: Quotation
  relations:
    - { name: SalesRep, kind: manyToOne, to: Employee, owner: true }   # Employee declares identity
```

- The entity's own controller takes `?mine=true` on `GET`, `GET /count`, `POST /search` and
  `POST /count`, and answers only the rows whose FK is the caller's identity record. The caller is
  resolved exactly as `<Entity>MyController` resolves it (`User.getEffectiveName()` against the
  identity field), so **Act as** applies. The filter goes through the search, so paging, order,
  redaction and collection columns behave as the search does.
- A caller no identity record maps owns nothing: Mine is an empty list and a count of 0, never
  every row.
- The controller's role gate runs first and is unchanged; Mine only narrows what the caller may
  already read.
- The manage list (manage, document and master layouts) renders an **All / Mine** button group next
  to the Filter menu. All is the default and the choice is not remembered between visits. Mine also
  drives the column filters, the search box, Export and Print. The labels are the shell catalog's
  `shell.list.all` / `mine` / `whose` (en-US, bg-BG).
- No controller, page or perspective is added, and writes are untouched: it is a filter, not a scope,
  so the FK stays an ordinary editable relation and nothing is inherited through it.

At most one `owner:` relation per entity, on a `manyToOne` / `oneToOne` whose target declares
`identity` (a same-model target is checked when the intent is parsed, a cross-model one at
generation). It is refused on a `subset` and a `manyToMany`. A relation may carry both `owner:` and
`personal:`. A model without the key generates byte-identical code.

## visibleTo - role-scoped fields

A salary, a cost price, a margin is readable by everyone who may read the entity. `visibleTo`
scopes a single field to a list of roles: it is stripped from every REST response and ignored on
every write unless the caller holds one of them.

```yaml
permissions:
  - { role: Payroll }
  - { role: Administrator }

- name: Employee
  fields:
    - { name: name,      type: string,  required: true }
    - { name: dailyRate, type: decimal, visibleTo: [Payroll, Administrator] }
```

Holding **any one** of the listed roles is enough. Every role must be declared in `permissions:` -
a role no permission grants would hide the field from everybody, which is a typo far more often
than an intention, so Generate refuses it and names the roles the model does declare.

It is an **allow-list**, never the inverse "hidden for these roles": a role added to the
application later sees nothing until it is listed, and a misspelled role hides the value instead of
exposing it.

**What it does**

- **Reads** - the property comes back `null` for a caller outside the roles, on the regular
  controller *and* on the `personal` / `partner` ones (owning the record is not the same as being
  allowed to see every column of it).
- **Writes** - a create drops the value, an update keeps the stored one. No error: the field simply
  is not the caller's to set. The one exception is a
  [proposal of an assistant's tool](#create-update-action-tools-that-propose-a-change): its person
  reviewed every value, so a proposal carrying a value they may not write is refused as a whole.
- **Records of another model** - a [printout](/help/intent/printing) that reads records of another
  model, and a [create-from](#generates-create-from) whose target is in another model, always answer
  the caller without the fields those records' own entities withhold from them, including records
  reached through the other model's own relations. A project generated before this rule answers
  this way from its next Generate.
- **List columns over child rows** - a list column that shows a record's child rows
  (`list: [name, skills.skill]`) comes back `null` for a caller who may not read what it shows: the
  child's field, or the label of the record the child points at. The same goes for a caller without
  the permission to read the child entity or that record. An empty list still means a record without
  child rows. A project generated before this rule answers this way from its next Generate.
- **Change history** - a `history: true` entity leaves the field's entries out of the trail for
  that caller; it records the before/after of every write, so it would otherwise hand out exactly
  what the record withholds.
- **Derived totals** - a roll-up, an `aggregate: true` master field or an `aggregates:` target fed
  by a restricted field inherits its allow-list. A sum of hidden figures is that same figure one
  entity out.
- **The generated UI** - the pages ask the controller which fields it withholds from the caller
  (`GET .../restricted`) and leave those columns, inputs, totals, filters and CSV columns out. The
  browser is never told a role name, and the redaction on the wire remains the enforcement - the
  hiding is only so nobody stares at a permanently empty control.

**Not allowed on** the primary key, the entity's `identity` field or the document title: hiding
those does not produce a restricted field, it produces a broken page. A field referenced by a
`label:` is refused for the same reason - the generated `Name` is an ordinary column everyone gets.

**Reports are not scoped.** A report over a restricted field re-serves the figure to everyone who
may open the report, so Generate emits a warning naming the report, the field and its roles. That
is a legitimate thing to author - a payroll report over payroll data is the point - as long as the
report's own roles say who may open it.

## documentItemsLayout: chat - conversation threads

A document master can render its line-items child as a chat thread (message bubbles + a composer)
instead of the editable items table - support cases, tickets, comment threads. The header, status
pill, process tasks and print stay as in a normal document.

```yaml
- name: Case
  function: Document
  documentItemsLayout: chat
- name: CaseMessage
  function: DocumentItem
  audit: true                                    # bubble author + timestamp come from audit
  fields:
    - { name: body,     type: text,    messageBody: true }      # the bubble text (exactly one)
    - { name: internal, type: boolean, messageInternal: true }  # internal memo (hidden from partners)
```

## uses - cross-model references

Entities owned by another intent model are referenced read-only (a projection + FK + dropdown -
no local table/DAO). Generate leaf-first so the owner's model exists. See
[Multi-model applications](/help/intent/multi-model).

```yaml
uses:
  - { model: countries }
entities:
  - name: Supplier
    relations:
      - { name: Country, kind: manyToOne, to: Country, model: countries }
```

### An optional dependency - `optional: true`

Some modules use another for one feature only: billable expense lines name the project they are
re-billed to, while an HR application ships expenses without projects. Mark that entry optional:

```yaml
uses:
  - { model: projects, optional: true }
```

Each Generate decides. With the owner's `.model` in the workspace or published in the registry, the
model generates exactly as with a plain `uses:`. Without it, Generate succeeds **without** the owner
and lists what it left out in the response's `warnings` (one entry, e.g. `uses [projects] is
optional and its model is neither in this workspace nor published, so it is generated without it -
left out: relation [ExpenseClaimItem.Project], check [ExpenseClaimItem_requiredWhen_5],
report [ExpensesByProject]`). Left out:

- every relation to the owner - no column, no picker, no projection - and every list item that
  names the owner's alias: an `exists` / `notExists` check, a `related:` register, a `generates`, a
  roll-up, a schedule, a report's union member;
- what names such a relation by a path from its own entity: the entity's `order:` / `list:` /
  `subtitle:` entries and **checks** (a `requiredWhen` on the relation, a `forbidWhen` reading
  `Project.billable`), a form's fields, a roll-up `via:` it, and a **report** - the whole report,
  since regrouped without that dimension its figures would mean something else.

A check that stays keeps its translation key, so the catalogs need no change. Refused when the
intent is parsed, whether the owner is there or not: such a relation `required: true`, in a
`unique:` key or a number series' `per:`, and anything else that would not stand without the owner
(a field's `dependsOn` from the relation, say) - the message reads `without the optional uses
[projects]: ...`.

The decision is made at Generate, not at runtime: code generated with the owner present references
its classes like any `uses:`, so the module jar of that generation needs the owner deployed. Hand-
written code under `custom/` that imports the owner's generated classes is not covered either.

## manyToMany - the intermediate entity, materialized

An n:m is always an intermediate (link) entity - one row per link. `kind: manyToMany` writes that
entity for you:

```yaml
entities:
  - name: Order
    relations:
      - { name: products, kind: manyToMany, to: Product }        # through: OrderLine to name it
```

materializes, before validation and Generate:

```yaml
  - name: OrderProduct                       # <Declaring><Target>, or the authored `through:`
    fields:
      - { name: id, type: integer, primaryKey: true, generated: true }
    relations:
      - { name: Order,   kind: manyToOne, to: Order, composition: true, required: true }
      - { name: Product, kind: manyToOne, to: Product, required: true }
```

so the link gets a real table, a detail grid under the declaring entity's page (dropdown for the
target), and can be seeded, reported on and referenced like any other entity. The target may be
cross-model (`model:`); the target-picker attributes (`where` / `show` / `major` / `size` /
`leafOnly`) travel onto the link's target relation.

**Author the intermediate entity yourself** (composition to one side + `manyToOne` to the other,
exactly as above) when the link carries **bridge fields** - a quantity, a partial `amount`, a
valid-from date - or a lifecycle of its own; then drop the `manyToMany`. Declare an n:m on **one**
side only, and note that a relation attribute describing a hand-authored to-one (`composition`,
`function`, `init`, `dependsOn`, a calculated action, `personal`, `partner`) is rejected on a
`manyToMany` rather than silently dropped.

## related - the records that reference this entity

A generated page shows its own fields, and a document shows its composition items. An entity that is
the **target** of associations had no way to show the records pointing at it - a project-month and
its per-employee timesheet lines, a customer and its invoices, an account and its journal entries.
`related:` declares that register, on the referenced entity:

```yaml
entities:
  - name: ProjectTimesheet
    related:
      - entity: EmployeeTimesheet          # the referencing entity
        model: employee-timesheets         # omit when it is declared in this model
        via: projectTimesheet              # omit when it points here exactly once
        label: Employee Timesheets         # omit for the pluralized entity name
        show: [number, employee, totalHours, status]   # omit for the source's own list columns
```

The register renders as a read-only grid on the referenced record's form / document / master page,
filtered to that record, and each row opens the referencing record's own page (in the shared record
dialog, so the open form keeps its unsaved edits - and so a source owned by another project works
the same way).

It is a **window, not an owner**: the listed records have their own lifecycle, pages and processes,
so there is no add, edit or delete. That is the whole difference from a composition child, which IS
edited in place as a detail / document-items collection - and why a composition child is rejected
here rather than rendered a second time.

**The declaration lives on the referenced side because that is the only side that can know.**
Generation is per model and leaf-first, so the model being referenced is generated before - and
generally knows nothing about - the models that reference it.

Rules: `entity` is required; a cross-model `model:` must be listed in `uses:`; `via:` is required
only when the source reaches this entity through more than one relation (an invoice naming the same
company as both issuer and recipient), which is refused rather than guessed; every `show:` name must
be a field or relation of the source. A cross-model source is resolved against the owner model's
generated `.model` (workspace, else the published registry copy) and fails loudly when it is not
there, exactly like a cross-model relation.

Scope today: the power surfaces (the personal / partner surfaces render no registers yet), the
filtered set without paging - like the detail panels - and `sensitive:` columns marked exactly as
the source's own lists mark them.

## processes - workflows

```yaml
processes:
  - name: OrderApproval
    trigger: { onCreate: Order }
    steps:
      - { name: review,   kind: userTask, args: { assignee: manager, form: ApproveOrder } }
      - { name: decide,   kind: decision, args: { if: "action == 'approve'", then: activate, else: cancel } }
      - { name: activate, kind: serviceTask, args: { setRelationField: Status, value: 2, next: end } }
      - name: number
        kind: serviceTask
        args: { delegate: gen.events.OrderNumberStamp, next: end }   # generated by a number:{stampOn:issue} field
      - { name: cancel,   kind: serviceTask, args: { setRelationField: Status, value: 3, next: end } }
      - { name: end,      kind: end }
```

Service-task shapes: `setField` / `setRelationField` (generated handlers), `delegate` (a reusable
hand-written client `JavaDelegate` with injected `fields`). Decisions may test `relation.field`
paths (`customer.creditLimit > 10000`) - resolvers are generated. Tasks surface in the Inbox and
inline on the record's page. A user task's `assignee` is a role / candidate-group name, or the
literal `assignee: personal` to route the task to the **record owner's** Inbox (requires the
trigger entity to declare a `personal:` relation - see
[personal / partner](#personal-partner-row-scoped-surfaces)), or a **relation walk** off the trigger
record:

```yaml
- name: approve
  kind: userTask
  args:
    assignee: { path: employee.manager, fallback: manager }
    form: ApproveRequest
```

Every segment of `path` is a **to-one relation** - the first of the trigger entity, each further one
of the previous target - and the walk ends at an entity that declares `identity:`, which is what maps
the record to a login. A **cross-model** relation may only be the **last** segment (a projection
carries the target's own properties but not its relations). Every hop is validated at parse time, so
a dangling segment fails Generate rather than the running process.

`fallback` is **required** and names the candidate group. The walk is resolved at **task entry** -
later than `assignee: personal`, which is fixed at process start, so a relation an earlier step of
the same process set is visible - and when it resolves to nobody (a null hop, a deleted record, a
blank identity) the task is created unassigned and the fallback group can still claim it. That is
what stops an unresolvable path from minting a task nobody can see.

When **more than one role** may decide a task - "an approver decides, and so may an administrator of
the module" - give `assignee` a **list** of role names. Each name becomes a candidate group of the
task, so a user holding either role finds it in their Inbox and may claim and complete it, and nobody
needs a third role made for both groups' people. A walk's `fallback` takes the same list:

```yaml
- { name: review,  kind: userTask, args: { assignee: [approver, moduleAdmin], form: ReviewRequest } }
- { name: confirm, kind: userTask, args: { assignee: { path: employee.manager, fallback: [approver, moduleAdmin] } } }
```

Every entry is a role name, resolved to its declared role as a single name is. Generate refuses an
empty `assignee` list, and `personal` or a relation walk inside a list - each routes the task to one
person, not to a group. The warning about a role no `permissions:` entry declares covers each name.

A user task can **stamp its decision on the record** it decided - who completed it, and when - for the
record's page ("approved by, approved at"), a list, a report or a notify body, with no hand-written
delegate reading the engine's variables:

```yaml
- name: review
  kind: userTask
  args:
    assignee: approver
    form: ReviewRequest
    stamp: { by: decidedBy, at: decidedAt }
```

- **`by`** names a `string` field of the trigger record, which receives the completer's login, or a
  to-one relation to the entity that declares `identity:` (e.g. `by: ApprovedBy` to an `Employee`),
  which receives the completer's record. A completer with no such record (an administrator, a
  technical user) leaves the relation as it is, with a warning in the log; the moment is still stamped.
- **`at`** names a `timestamp` field, which receives the moment of completion. Either key may stand
  alone.
- **Inside the completion.** The generated `<Process><Step>StampListener` is the task's `complete`
  listener, so whatever completes the task (the Inbox, the record page, the REST API) stamps the record,
  and a stamp that cannot be written fails the completion. The completer is the user the platform
  recorded for the completion.
- **A platform write.** One targeted write of the stamped columns, publishing no `-updated` event, so
  declare the fields `readOnly: true` - nobody edits them through a form.
- Refused at Generate: an empty stamp or another key, a process without a trigger entity, a `by` that
  is neither a string field nor a to-one relation of the trigger record, a relation whose target
  declares no `identity:` (a cross-model target is checked against its owner's model), an `at` that is
  not a timestamp field, and a `stamp` on any step but a user task.

A setter can also write **one hop away**: the path of a `setField`, `clearField` or
`setRelationField` may be `<relation>.<member>`, through a to-one relation of the trigger entity. A
flow started by one record can then move the record it belongs to - an approval request moving its
order, a shipment moving its order - without a hand-written delegate:

```yaml
processes:
  - name: OrderApprovalRequest
    trigger: { onCreate: ApprovalRequest }          # ApprovalRequest has a manyToOne `order`
    steps:
      - { name: markOrderApproved, kind: serviceTask, args: { setRelationField: order.Status, value: APPROVED, next: noteIt } }
      - { name: noteIt,            kind: serviceTask, args: { setField: order.approvalNote, value: "approved by request", next: end } }
      - { name: end,               kind: end }
```

- **One hop only**, through a local `manyToOne` or `oneToOne` relation of the trigger entity. A longer
  path, a collection, a field as the first segment and a cross-model relation are refused at Generate,
  and so is an unknown member or a value the member's type cannot take.
- **The target's own rules apply.** A status name is resolved against the target's nomenclature, and a
  move the target's `lifecycle:` cannot make is refused at Generate. At run time the write goes through
  the target's own write path, so its `lifecycle:`, its `stampOn:` fields and its history apply, and a
  refused move fails the step (where `retry:` and `onError:` take over).
- **A status move publishes the target's `-transitioned` event** after the write commits, so the
  target's own flows react to it.
- **An unset relation writes nothing.** The step logs a warning naming the process, the step and the
  record, and the flow goes on.
- **The column becomes the flow's** on the target too: a direct edit of a status a flow writes one hop
  away is refused like a status the trigger's own steps write (see [A status the flow writes is the flow's own](#a-status-the-flow-writes-is-the-flow-s-own)).

A running process can also **observe the outside world**:

```yaml
steps:
  - name: review
    kind: userTask
    args:
      assignee: reviewer
      timeout: { after: P3D, then: remind }              # non-cancelling reminder / SLA escalation
      expire:  { until: validUntil, then: markExpired }  # cancelling, date-field-driven expiry
      next: awaitReply
  - { name: awaitReply, kind: wait, args: { onCreate: CaseMessage, via: case, when: "internal == false", next: work } }
```

A **`wait`** step parks the flow on a message intermediate catch event until an entity event resumes
it (a reply arrives, a payment lands, a goods receipt posts) - the generated listener correlates on
the trigger entity's stamped `ProcessId`, through the `via:` back-reference when the event entity is
a different one. **`timeout:`** / **`expire:`** are boundary timers on a user task: `after:` an
ISO-8601 duration for a non-cancelling reminder, `until:` a `date`/`timestamp` field re-read at task
entry for a cancelling expiry. **`endOn:`** ends a waiting user task on an entity event - a request
withdrawn, a matter decided elsewhere - and continues the flow at that entry's own `next`:
`endOn: [ { onTransition: PurchaseRequest, when: "Status == WITHDRAWN", next: closeRequest } ]`. The
task leaves the Inbox; an `onUpdate` entry must carry a `when`. Details:
[processes](/help/intent/intent-file#processes),
[endOn](/help/intent/intent-file#endon-end-a-waiting-user-task-on-a-data-event).

A step's failure is modelled too - **`retry:`** re-attempts it on a declared cycle, **`onError:`**
routes the exhausted (or non-retried) failure like a decision branch, and a `setField` value of
**`{error}`** records the final attempt's message on the record. Declared step data (`vars:` +
`produces:` / `uses:`) makes the variables a delegate exchanges part of the model, and `clearAfter:`
removes a produced secret once its consuming step completes:

```yaml
vars:
  - { name: dbPassword, clearAfter: provisionApp }
steps:
  - name: createSchema
    kind: serviceTask
    args: { delegate: SchemaProvisioner, produces: [dbPassword], retry: { count: 3, every: PT30S }, onError: recordFailure }
  - name: provisionApp
    kind: serviceTask
    args: { delegate: AppProvisioner, uses: [dbPassword], retry: { count: 5, every: PT1M }, onError: recordFailure, next: done }
  - { name: recordFailure, kind: serviceTask, args: { setField: failureMessage, value: "{error}", next: end } }
  - { name: done, kind: end }
```

`retry.count` is how many **further** attempts follow the first (an integer >= 1), `retry.every` an
ISO-8601 duration; an undeclared `produces` / `uses` name is a parse error, and `{error}` is valid
only on a step reachable from an `onError` route. Both keys apply to a `delegate:` and to a
`notify:` service task - a send's whole work is the message, so a delivery failure fails the task
and, undeclared, ends as an incident on the job rather than on the record. They are refused on a
setter step (a gated status write is refused synchronously to the person who acted), on a `call:` or
bare service task, and on a **fan-out** send, which is fail-soft per row and never fails at all -
use `outcome:` and `onNotifyFailed` there.
Details: [retry / onError](/help/intent/intent-file#retry-onerror-step-resilience-on-a-delegate-or-a-notify-service-task).

A **`parallel`** step runs branch steps **concurrently** and rejoins before `next` - two independent
reviews of one order at once instead of one after the other:

```yaml
steps:
  - { name: reviews, kind: parallel, args: { branches: [techReview, commercialReview], next: consolidate } }
  - { name: techReview,       kind: userTask, args: { assignee: engineer, form: ReviewOrder } }
  - { name: commercialReview, kind: userTask, args: { assignee: sales,    form: ReviewOrder } }
  - { name: consolidate,      kind: serviceTask, args: { setRelationField: Status, value: 2, next: end } }
```

It emits a BPMN parallel-gateway fork/join: the fork fans an unconditioned flow to each branch, and a
synthesized converging gateway waits for **all** branches before the single flow to `next`.

A branch is a **chain**, not a single step: it continues through that step's own routing - its
`next`, a decision's `then`/`else`, a boundary `timeout`/`expire`, an `endOn` entry's `next` - and it
may itself be a nested
`parallel` with its own fork/join pair:

```yaml
steps:
  - { name: reviews, kind: parallel, args: { branches: [techReview, commercial], next: consolidate } }
  # a two-step chain - the second step declares no routing, so it joins
  - { name: techReview,  kind: userTask,    args: { assignee: engineer, form: ReviewOrder, next: techSignoff } }
  - { name: techSignoff, kind: serviceTask, args: { setRelationField: TechStatus, value: 2 } }
  # a nested fork - no `next`, so its join flows into the enclosing one
  - { name: commercial,  kind: parallel,    args: { branches: [pricing, legal] } }
  - { name: pricing,     kind: decision,    args: { if: "amount > 1000", then: escalate, else: join } }
  - { name: escalate,    kind: userTask,    args: { assignee: manager, form: ReviewOrder } }
  - { name: legal,       kind: userTask,    args: { assignee: legal,   form: ReviewOrder } }
```

Everything a branch reaches is off the linear chain, so its declaration order carries no meaning -
and inside a branch there is **no positional fall-through**: a step routes explicitly, or, declaring
no routing at all, is a branch **terminal** and flows into the join. Route to the literal **`join`**
to converge on the enclosing join gateway explicitly - that is how a decision inside a branch rejoins
from both arms.

At least two distinct `branches`, each a declared step. `join` is valid only inside a branch, and no
step may be named `join`. A branch must never route to `end` - the join would wait forever for a
token that ended. A step may belong to only one branch, and a branch is entered through its fork
only, so a branch converges on `join`, never on the fork's own `next`. A top-level fork declares
`next` (a declared step or `end`); a **nested** fork may omit it, and then joins into its enclosing
join.

## forms - task UI

```yaml
forms:
  - name: ApproveOrder
    forEntity: Order
    fields: [orderDate, total, customer.name]     # fields or one-hop relation.field
    actions: [approve, reject]                    # complete the BPM task
```

A `relation.field` entry is read-only: a resolver step generated for the process loads the related
record before the task and publishes the field as the `<relation>_<field>` process variable the
control binds to (a task form's model is the process variables, and the form itself - a standalone
iframe - fetches nothing). The relation **may be cross-model**, which is what lets a document's form
show a field of the entity another module owns - an invoice's Send form showing the customer's
address, so the clerk sees an empty one before pressing Send. The relation's `model:` must be
declared in [`uses`](#uses-cross-model-references), the field is checked against the **owner's**
`.model` at generation (a field it does not declare is a 422, never a control bound to a variable
nothing sets), and the generated resolver loads the owner's own entity. Cross-model or not, the
control renders read-only; a multi-hop path (`a.b.c`) is rejected.

### items - the document's lines on a task form

`items:` shows the lines of the record a task is about - the rows of a composition child of
`forEntity` - as a read-only table under the fields, so the approver of an invoice sees what is
billed and not only the total
([eclipse-dirigible/dirigible#7907](https://github.com/eclipse-dirigible/dirigible/issues/7907)):

```yaml
forms:
  - { name: ApproveSalesInvoice, forEntity: SalesInvoice, fields: [number, date, Customer, total, Status],
      items: { entity: SalesInvoiceItem, fields: [name, quantity, price, vatRate, total] }, actions: [approve, reject] }
```

One column per `items.fields` entry, formatted as the same value is in the header fields (a number
to its scale, a date in the instance's date format), no row actions - the document page's items
table, read-only. The rows are listed **live** when the form opens, the way the header is read: the
process trigger seeds `__<Child>RowsUrl` (the child's generated controller) beside `__entityUrl`, and
the form lists `<url>?<MasterFk>=<id>` - the child's own read-gated list, the one the document page
reads its lines from. So the lines added after the process started show, and the approver sees them
with their own access: one who may not read the lines sees no table, and nothing is widened.

The generator refuses `items` unless `entity` is a `manyToOne` `composition: true` child of
`forEntity` in the same model, every column is one of the child's own fields (no relation, no
`relation.field`), and - as for an editable relation - the form is a task form whose `forEntity` is
the trigger entity of every process using it. A process started before the application was
regenerated has no `__<Child>RowsUrl` and shows no table.

## actions - custom buttons

```yaml
actions:
  - name: OpenPortal
    forEntity: Order
    scope: entity            # per-record; 'page' = whole-view toolbar
    page: /services/web/myapp/custom/portal.html
```

## generates - create-from

```yaml
generates:
  - name: invoice-from-timesheet
    from: ProjectTimesheet
    to: SalesInvoice
    uses: sales                       # model alias when the target is cross-model
    map: { Customer: Customer }
    defaults: { InvoiceDate: now }
    items: { from: ProjectTimesheetItem, to: SalesInvoiceItem, map: { Description: Description } }
```

Adds a button on the source view; the clone saves through the target's repository so numbering,
status init and calculated fields fire. `map` copies a source value; `defaults` sets a constant -
`now` means "today", rendered in the **target field's own shape** (a `date` field gets today's
date, a `month` field the current `YYYY-MM`, a `week` field the current `YYYY-Www`). The same
rule applies to a `schedules[].generate` defaults block.

### Guarding the click - `fromStatus`

A create-from mints a document, and most sources can only produce one. The button, however, is offered
on every record of the source view and the endpoint behind it answers every call the same way - so a
proforma that has already been invoiced kept a live **Generate Invoice** button, and a double-click, or
a second visit the next day, issued a **second invoice to the same customer**. Nothing failed; the
duplicate is an ordinary-looking document with a number of its own.

`fromStatus:` names the statuses the source may stand in for the action to run at all - the
[`from:` of a transition](#transitions-guarded-status-flips), spelled differently only because `from:`
on a create-from already names the source **entity**:

```yaml
generates:
  - name: invoice-from-proforma
    from: ProformaInvoice
    to: SalesInvoice
    forEntity: ProformaInvoice
    fromStatus: [CONFIRMED]          # the source statuses this action may run from
    sourceStatus: INVOICED           # where the proforma lands once the invoice exists
    map: { Customer: Customer, ProformaInvoice: id }
```

- The endpoint answers **409** from any other status, naming the action and the source's current
  status, and does so **before** anything is created - a guard asked after the document exists is not a
  guard.
- The contributed button carries the same guard, so it stops offering itself on a record the endpoint
  would refuse. The 409 remains the contract: the affordance follows enforcement, it does not replace it
  (any other caller of the endpoint meets the same refusal).
- **A declared `sourceStatus:` implies the guard against itself.** A source standing where the
  completion hook put it has been generated from, so that one status is refused with no `fromStatus:`
  at all - which is what corrects a model carrying this defect today without an authoring change. An
  explicit `fromStatus:` states the whole rule and replaces the implied one.
- Statuses are seeded names or ids, as everywhere a status is named.
- The guard is on the **click**. An [event-driven](#event-driven-creation-event) create-from carries the
  at-most-once back-reference guard and qualifies its moment with `event.when:`, so `fromStatus:` on a
  create-from that contributes no button is rejected at parse rather than silently ignored - qualify the
  event, or add `button: true` to keep the click and its guard.
- Also rejected at parse: `scope: page` (a whole-view action has no record whose status could be read),
  a source declaring no `function: EntityStatus` relation (nothing to read), and a `fromStatus:` list
  that contains the `sourceStatus` the action itself writes (it re-opens exactly the duplicate the guard
  removes).

### Which source rows become lines - `where:` / `refuse:`

The mirror `items:` form above clones **every** row of the source document, which is only right when
the whole document qualifies. Usually it does not: an unapproved member timesheet must not reach the
customer's invoice, and one with no hours at all is a line the target refuses outright - so a single
unfinished row used to stop the whole month from being invoiced, with nothing the model could say
about it.

`where:` is the source-row rule:

```yaml
generates:
  - name: invoice-from-timesheet
    from: ProjectTimesheet
    to: SalesInvoice
    items:
      from: EmployeeTimesheet
      to: SalesInvoiceItem
      where:
        - { field: Status,     op: eq, value: APPROVED }   # only approved member timesheets
        - { field: totalHours, op: gt, value: 0 }          # an empty one is not a line
      map: { Name: employeeName, Quantity: totalHours, Price: rate }
```

Every condition must hold for a row to become a line. It is the same `{ field, op, value }` triple a
[`schedules[].where`](#schedules-cron) carries: `op` is `eq` / `ne` / `gt` / `ge` /
`lt` / `le` / `like`, and the value may be a [moment](#schedules-cron)
(`CURRENT_DATE`, `CURRENT_TIMESTAMP-PT30M`), resolved against the clock of the run that generates.
The conditions narrow the very query that selects the source's rows by their master foreign key, so
an unqualified row is never loaded at all.

`field:` names a field or a to-one relation of the items `from:` entity; a condition on its own
`function: EntityStatus` relation may use the **seeded status name**, as every other status
reference may. It is resolved on the ITEM's nomenclature, not the document header's. An absent value
never matches, which is what makes `gt 0` say "an empty row is not a line" directly.

**Skipping is the default; `refuse:` is the other reading.** A rejected line quietly dropped from an
invoice and a rejected line quietly billed are both wrong, for different months, so the document
declares which it means:

```yaml
    items:
      from: EmployeeTimesheet
      to: SalesInvoiceItem
      where:
        - { field: Status, op: eq, value: APPROVED }
      refuse: "Member timesheet is not approved"
      map: { Name: employeeName, Quantity: totalHours, Price: rate }
```

With it, an unqualified row refuses the whole create-from with **400** carrying that message and the
keys of the offending rows - which of a hundred lines to go and fix is the caller's whole question.
Nothing is created: the header, its lines and the source's `sourceStatus:` flip are one transaction.
`refuse:` without `where:` is rejected at parse - with no conditions no row is ever unqualified.

**A rule that qualifies no row refuses either way.** An invoice with no lines is not the invoice that
was asked for, and it is the harder failure to notice - it exists and counts as the period's
billing - so the run answers 400 rather than committing the header.

The rule belongs to the mirror form. The computed form - `items` as a LIST, described below - has
no source rows to select from and guards each synthetic line with its own `when` cell instead. An
items block that declares no `where:` regenerates byte-identical output.

### Consumed rows - `backLink:`

Pass-through items are billed by a create-from: the billable expense lines of a project, its unbilled
timesheet days, the materials a job consumed. Each row must reach the customer's invoice exactly once,
but the mirror form never wrote the rows it read - a second click billed them again, and a
`billed eq false` rule had nobody to flip the flag. `backLink:` names a to-one of the items `from:`
entity to the target, and every row that becomes a line is marked with the invoice it went to. The
items `map:` also copies the row's key onto the line, so each line says which row it carries:

```yaml
generates:
  - name: invoice-billable-expenses
    from: Project
    to: Invoice
    map: { Project: id }
    items:
      from: ExpenseClaimItem       # selected by its Project foreign key - not the project's own lines
      to: InvoiceItem
      where:
        - { field: billable, op: eq, value: true }
      backLink: BilledInvoice      # ExpenseClaimItem: { name: BilledInvoice, kind: manyToOne, to: Invoice,
                                   #                     whenTargetDeleted: nullify }
      map: { name: description, amount: amount, ExpenseClaimItem: id }   # InvoiceItem: { name: ExpenseClaimItem,
                                   #   kind: manyToOne, to: ExpenseClaimItem } - the row this line carries
```

- The generated create-from sets `BilledInvoice` on each consumed row right after its line is saved,
  in the same transaction as the invoice and its lines - a targeted write of the one column, past
  `immutableWhen`, as a reversal's `backLink:` is. A refused run leaves every row unmarked.
- A marked row is never selected again (it is left out of the item query - no `where:` condition
  needed, and `refuse:` does not count it as unqualified). A click that finds nothing left answers
  **400** ("no Expense Claim Item row of the Project qualifies ...") instead of creating an empty
  invoice.
- The source is locked for the run, so two concurrent clicks on the same project take turns.
- Deleting the generated invoice does to the marks what the relation's `whenTargetDeleted` says:
  `nullify` frees the rows for the next run, the default `restrict` refuses the delete while a row is
  marked. A **voided** invoice keeps its marks.
- **A row stays billed only while a line carries it**
  ([#8977](https://github.com/eclipse-dirigible/dirigible/issues/8977)). Deleting ONE line of the
  invoice does the same to the one row it carries, in the line's delete transaction: `nullify` frees
  that expense for the next run (the rest of the invoice stays billed), the default `restrict` answers
  **409** ("This Invoice Item is referenced by 1 Expense Claim Item ...") while the row is marked. A
  `cascade` or `keep` mark is left to the invoice's delete. Generated artifact:
  `gen/events/<module>/<ClassName>GenerateLineRelease.java`, a delete rule the line's repository asks.
- The relation must be a non-composition `manyToOne` / `oneToOne` of the items `from:` entity to the
  create-from's `to:` (with `model:` equal to its `uses:` for a target in another model) - anything
  else is rejected at parse, and so is `backLink:` on `items: fromReport:`. The items `map:` must copy
  the row's key onto the line (`ExpenseClaimItem: id`) - an intent without it is rejected at parse
  since 16.0.
- The mark is an ordinary field of the row: a user who may edit the expense may also clear it. Keep
  it off the expense's form, or restrict who edits billed rows, until the mark is held against edits.

### Lines from a report - `items: fromReport:` and `undo:`

A year close books the ledger's own balances: one closing journal with a line per result account,
taking its year balance off it, and the opposite on the account it closes into. Every one of those
numbers is a row of a `kind: balance` report, so a create-from's items block can read that report
instead of the source's child rows:

```yaml
generates:
  - name: closeYear
    from: FiscalYear                   # the button sits on the fiscal year
    to: Journal
    label: Close year
    map: { Year: id, date: endDate }   # required: the year's key on the journal
    items:
      fromReport: YearBalance          # kind: balance, grouped by Account.id
      parameters: { fromDate: startDate, toDate: endDate }
      to: JournalLine
      where:
        - { field: Account.ClosingAccount, op: ne, value: null }   # result accounts only
      map: { Account: Account.id, debit: closingCredit, credit: closingDebit }
      counter: { Account: Account.ClosingAccount, debit: closingDebit, credit: closingCredit }
    undo: reverse
```

- **Columns.** A report dimension (`Account.id` - group by the key, not the bare `Account`, which is
  the account's label) or one of the six balance amounts `openingDebit`, `openingCredit`, `debit`,
  `credit`, `closingDebit`, `closingCredit`. An amount goes into a decimal field, and only there. `closingBalance`, `closingNetDebit`
  and `closingNetCredit` read the closing balance as one number (debit minus credit, or the side it
  stands on).
- **Exact amounts.** Each amount is written as the exact decimal its field holds. A value that would
  need rounding refuses the run with a 400 - a ledger is never rounded silently.
- **Parameters.** `fromDate` and `toDate` must be bound to properties of the source; a fiscal year
  with no end date refuses the run instead of closing all time.
- **Counter line.** Rows whose counter cells other than the amounts are equal share one counter line
  with the summed amounts - one line on profit and loss for every result account closing into it.
- **A second run is a 409** while the closing journal stands: not cancelled, and not reversed by a
  posted reversal. Two concurrent clicks cannot both pass - the fiscal year is locked first.
- **Undo.** `undo: reverse` adds an **Undo Close year** button on the fiscal year. It books the
  journal's declared [`reversals:`](#reversals-reverse-a-booked-document-red-storno) entry (it must
  declare `backLink:`), and refuses a journal already reversed or still in draft. Once the reversal
  is posted, the year can be closed again. Declare no `date:` default on that reversal if the storno
  must land in the closed year.
- Every line is built before the journal is saved, so a refused run spends no journal number.
- The report reads the balances committed when the run starts; close the year's periods first if
  postings may still arrive.

#### One row per report row - opening balances

Next year's opening balances carry each balance-sheet account forward - and, for an account kept per
counterparty and document, each document still open. Declare `fromReport:` on the generation itself
and every qualifying row becomes one record:

```yaml
generates:
  - name: openingBalances
    from: FiscalYear
    to: OpeningBalance
    label: Carry balances forward
    fromReport: YearBalance              # dimensions: [Account.id, Account.ClosingAccount, Partner.id, Document.id]
    parameters: { fromDate: startDate, toDate: endDate }
    where:
      - { field: Account.ClosingAccount, op: eq, value: null }   # balance-sheet accounts only
      - { field: closingBalance, op: ne, value: 0 }              # a paid invoice carries nothing
    backReference: Year                  # required: written on every row
    map: { Account: Account.id, Partner: Partner.id, Document: Document.id,
           debit: closingNetDebit, credit: closingNetCredit }
    undo: delete
```

- `map:` reads the report's columns (there is no header to map the fiscal year onto); `defaults:` sets
  constants. The `backReference:` is written by the run - do not map it.
- `closingNetDebit` / `closingNetCredit` put each balance on the side it stands on, exactly; a value
  needing rounding refuses the run.
- All rows are written in one transaction. A second run answers **409** while any row of that year
  exists.
- **Undo** (`undo: delete`) deletes exactly the rows carrying that year - through the entity's own
  repository, in one transaction - and answers 409 when there is nothing to delete. Rows another run
  or a person wrote for another year are untouched.
- Not combinable with `items:`, `prompt:`, `link:` or `sourceStatus:`.

Not yet available: refusing the undo once the next year has postings.

### Event-driven creation - `event:`

A create-from may declare an `event:` and run by itself when the source reaches a state, instead of
waiting for someone to press the button. The canonical case is a document that arrives from outside and
is completed by an earlier step: a fine ingested by an [inbound arrival](#inbound-arrivals-from-outside), whose
responsible person is identified by a [transition](#transitions-guarded-status-flips), must produce a
declaration document from the fine and that person.

```yaml
generates:
  - name: declaration-from-fine
    from: Fine
    to: Declaration
    event: { onTransition: Fine, when: "Status == IDENTIFIED" }   # or { onCreate: Fine }
    map:
      Fine: id                       # REQUIRED with an event - the back-reference, i.e. the guard
      Vehicle: Vehicle
    defaults: { declaredAt: now }
    items:                           # a whole document - header AND items
      - { name: "Fine {number}", amount: Amount }
```

- Exactly one trigger, from either axis. The **lifecycle** axis: `onTransition` (a status write - the
  `when: "<StatusRelation> == <status>"` guard is **mandatory**; the status may be its seeded name) or
  `onCreate` (the source's insert - the guard is optional, for a source with no status lifecycle). The
  entity named there must be the one `from:` declares; the owning model is never repeated (`fromUses:`
  declares it). The **process-step** axis is described [below](#the-process-step-axis).
- **`map:` must copy the source's `id` onto the target's to-one relation back to the source.** Under the
  default cardinality that back-reference is the at-most-once guard: the create-from looks for a target
  already back-referencing the source and returns it instead of creating a second one, so a redelivered
  event - or a click afterwards - is a no-op. That holds for the **lifetime of the target**, not merely
  for a redelivery of one event, unless the target is retired - see
  [superseding a retired target](#superseding-a-retired-target). Declaring an `event` without it is
  rejected at parse; see [`mode:`](#cardinality-mode-once-append) for its second role.
- **The button is dropped by default**; add `button: true` to keep both triggers. They share one
  generated create-from, and therefore one guard. `button: false` without an `event` is rejected - the
  action would have no trigger at all.
- `sourceStatus:` composes unchanged (the flip happens once the target exists, and cannot re-trigger the
  create-from because the guard has already claimed the source) - but note that a source it has flipped
  can no longer re-qualify on its own, so an event-only rule needs
  [`sourceStatusOnRetire:`](#reissuing-automatically-sourcestatusonretire) to be reissuable at all.

Generated artifacts: `gen/events/<module>/<ClassName>GenerateOnEvent.java`, a `MessageHandler` on the
source's `<project>-<perspective>-<Entity>-transitioned` topic (or its bare create topic for
`onCreate`, or the step-scoped topic for a step binding) that re-reads the source by id, applies the
guard, and calls the create-from in `<ClassName>Generate.java`. Without `button: true` that class
carries no `@Controller`/`@Post` - there is no endpoint, because nothing links to one.

#### The process-step axis

The `event:` map also takes the [process-step binding](./glue.md#the-event-axis-lifecycle-and-process-step-events)
that notifications, integrations and departures use - `onStepReached` / `onStepCompleted:
{ process: <Process>, step: <step> }`. Use it when the follow-up document belongs to a **moment in a
flow** rather than to a status, and as the route around a source whose write publishes no transition
at all.

```yaml
generates:
  - name: log-activation
    from: Claim
    to: LogEntry
    event: { onStepCompleted: { process: ClaimApproval, step: activate }, mode: append }
    map:
      Claim: id                # the back-reference: required on both axes and in both modes
      amount: amount
    defaults:
      step: "activate"         # which moment this row records - a literal per generates block
      date: now
```

The process must run **on the source**: its `trigger:` entity has to be the `from:` entity, because a
step event is delivered as a message about the record the process runs on, and that record is the one
the create-from reads by id. The step must be a `userTask` or a `serviceTask` (a decision, a wait or an
end occupies no moment), and the source must be local - a process and its steps belong to the model
that declares them, so a `fromUses:` source is rejected. `when:` stays optional here: the step is the
moment. The step emitter is generated once per observed moment even when a create-from is its only
consumer.

#### Superseding a retired target

"At most one target per source" is a claim about targets that still count, not about rows that exist.
Void the generated document and the source must be able to produce a replacement - "void and reissue"
is an ordinary business flow, and the voided document is kept for the audit trail rather than edited
back into shape.

Nothing on the create-from declares this. The guard reads what the target's statuses **mean**, which
is already declared once where the nomenclature is seeded - the
[`stage:`](#stage-what-a-status-means-to-the-lifecycle) classification a report's `scope:` resolves
through:

```yaml
entities:
  - name: Declaration
    relations:
      - { name: Fine,  kind: manyToOne, to: Fine }              # the back-reference / guard
      - { name: State, kind: manyToOne, to: DeclarationState, function: EntityStatus, init: DRAFT }

seeds:
  - name: declaration-states
    entity: DeclarationState
    rows:
      - { id: 1, name: DRAFT,     stage: draft }
      - { id: 2, name: FILED,     stage: live }
      - { id: 3, name: CANCELLED, stage: cancelled }   # a target in either of these
      - { id: 4, name: VOIDED,    stage: void }        # no longer blocks its source
```

- A target whose status is classified `cancelled` or `void` is **retired**: the guard steps over it, so
  the next qualifying event - or a click - mints a fresh document. Both rows stay; the new one carries
  its own number and its own trail.
- A `draft` or `live` target still blocks, so idempotence under redelivery is unchanged: a redelivered
  event keeps finding the document it created.
- A target that carries **no** status lifecycle keeps the existence-only guard - there is no state that
  could retire it.
- A target that carries a lifecycle whose nomenclature **nobody classified** also keeps the
  existence-only guard, and Generate says so: that is the case where the guard looks state-aware and is
  not, and a voided document would silently block its replacement forever. Classify the seeds to fix it.
- A **cross-model** target is seeded in its owner model, so no classification is resolvable at the
  consumer - the same limit [`scope:`](#scope-which-lifecycle-rows-an-aggregate-counts) has.

#### Reissuing automatically - `sourceStatusOnRetire`

Superseding frees the source's slot. Where the rule also declares a `sourceStatus:` completion hook,
nothing can refill it - and this is the one combination where an event-driven create-from stops being
event-driven after its first document.

The hook exists to move the source **off** the status its own trigger qualifies on, so that the
guard-claimed source stops matching. Once it has run the source stands at the post-generation status, and
the [lifecycle graph](#lifecycle-the-legal-status-graph) declares no edge back, so the source never
transitions through the qualifying status again and no qualifying event is ever published. Void the
target and the slot is free with nobody able to knock. With `button: true` a person can click; an
event-only rule has no reissue path at all.

`sourceStatusOnRetire:` is the hook's **inverse** - where the source returns when a target this rule
produced is retired:

```yaml
generates:
  - name: invoice-from-proforma
    from: Proforma
    to: Invoice
    event: { onTransition: Proforma, when: "Status == APPROVED" }
    map: { Proforma: id }
    sourceStatus: INVOICED           # forward: the proforma is done once the invoice exists
    sourceStatusOnRetire: APPROVED   # back: voiding the invoice returns it - and the trigger re-fires
```

Voiding the invoice returns the proforma to APPROVED - a real transition of the proforma, published on
its own [`-transitioned` channel](./glue.md#the-event-axis-lifecycle-and-process-step-events) like a
transition somebody performed. The ordinary trigger re-fires, the guard steps over the retired invoice,
and the replacement is minted. **The reissue is the ordinary path**, built from machinery that was
already there - and nothing new declares what "retired" means: it is the same
[`stage:`](#stage-what-a-status-means-to-the-lifecycle) classification the guard reads, asked from the
other end.

- It **acts only while the source still stands at this rule's `sourceStatus`**, so a source that has
  travelled further down its own lifecycle is never dragged back - **and only while no target of that
  source still counts**, which is the create-from's own guard asked from this end, over the same
  classification. That second condition is what closes redelivery: lifecycle events are delivered
  at-least-once, so a void can arrive again *after* the replacement exists - and by then the source is
  standing at `sourceStatus` once more, because the reissue put it there. The reopen runs exactly when a
  creation would be allowed through, which is what makes it idempotent with no marker column.
- It writes **only the status**, through the targeted single-column primitive, with the `-transitioned`
  notice riding that write - so the flip and its announcement commit together and the create-from's own
  listener cannot miss the moment that frees it. The retired document is left exactly as it is.
- **Deleting the target returns the source too**
  ([#8977](https://github.com/eclipse-dirigible/dirigible/issues/8977)). A deleted draft is the document
  that never existed, so the proforma goes back to APPROVED under the same two conditions, in the
  delete's own transaction - a delete that is refused leaves it INVOICED. Without
  `sourceStatusOnRetire:` neither a void nor a delete moves the source back: declare it on every
  create-from whose target may be voided or deleted.
- **Whether the replacement is immediate is the trigger's decision, not the reopen's.** Return the source
  to the status the trigger qualifies on and the reissue happens at once. Return it to an earlier status
  (a `DRAFT` for correction) and nothing fires until a person moves it forward - which is how a reissue
  that should be reviewed is modelled.

Refused where it could never fire, at parse: without an `event:` (a button-only create-from carries no
guard, so nothing blocks a replacement and the button is already the reissue - there is no trigger to
re-fire), without `sourceStatus:` (there is nothing to invert), when it names the same status (a write
that changes nothing announces nothing), on `mode: append` (no guard, so no slot), and for a target with no status lifecycle or an unclassified nomenclature. And when the source declares a `lifecycle:`, the
graph must declare the edge from `sourceStatus` back - that is exactly where the source stands when the
retirement arrives, so a missing edge would fail the flip at runtime.

Generated artifact: `gen/events/<module>/<ClassName>GenerateReopen.java`, a `MessageHandler` on the
**target's** `-transitioned` topic, and the delete rule the target's repository asks before a delete. An intent that declares no `sourceStatusOnRetire:` regenerates
byte-identical output.

**A target another model owns** ([#7954](https://github.com/eclipse-dirigible/dirigible/issues/7954)).
The commonest create-from in a modular application bills one module's document into another module's
invoice - a milestone, a project-month. The invoicing module cannot declare the reopen (it would need
`uses:` back to the source module - the cycle), so it is declared on the source's side and reads the
owner's classification:

```yaml
uses:
  - { model: sales-invoices }
generates:
  - name: invoice-from-milestone
    from: Milestone
    to: SalesInvoice
    uses: sales-invoices
    map:
      reference: number
      milestone: id          # the back-reference: a plain integer field of SalesInvoice
    fromStatus: [REACHED]
    sourceStatus: INVOICED
    sourceStatusOnRetire: REACHED   # voiding the invoice returns the milestone
```

- What retires the invoice is the `stage:` classification **the sales-invoices model** seeds; its
  generated `.model` publishes it on the invoice's status property, and Generate reads it from there.
  The owner declares nothing else and never names the source's module.
- Generate refuses, against the owner's `.model`, a target with no `function: EntityStatus` relation and
  an owner that classifies no seed row `cancelled` or `void` - classify them there and generate that
  module first.
- The `GenerateReopen` listener is generated in the **source's** module (which already compiles against
  the invoice for the create-from) and binds the owner project's
  `<project>-<perspective>-SalesInvoice-transitioned` topic.
- The void's `-transitioned` notice is recorded in the outbox with the void itself, so the milestone is
  returned only after the void committed; a void the invoice refuses (a failing check) publishes
  nothing and leaves the milestone INVOICED.
- An event-driven create-from over a cross-model target steps over a retired one by the same
  classification, so the re-fired trigger mints the replacement.
- Deleting the invoice in the sales-invoices module returns the milestone as well, in the same
  transaction as the delete: the invoice's repository asks the delete rules of every deployed module.

#### Cardinality - `mode: once|append`

`mode:` inside the `event:` map declares how many targets the trigger may produce.

| `mode` | Behaviour |
| --- | --- |
| `once` (default) | at most one target per source - the existing-target lookup above |
| `append` | one target per **delivered event** - no lookup at all |

`append` is what expresses a log entry per step, a protocol line per transition, an activity record per
delivery: rows that accumulate by design. The back-reference stays required - it is the appended row's
**provenance** rather than a dedup key - and two appending rules may deliberately share a target and a
back-reference, each recording a different moment.

::: warning `append` is the absence of a guard, not a state-aware one
Step and lifecycle events are published after commit and are not transactional with the write, so
delivery is at-least-once: under `append` a redelivery appends a duplicate row. It is therefore the
wrong answer to "I voided the document and cannot regenerate it" - that is what
[superseding a retired target](#superseding-a-retired-target) does, on `mode: once`, rather than a
cardinality that would also mint a document on every later qualifying event. Anything that must exist
at most once per source keeps `mode: once`.
:::

An intent that declares no `mode:` and no step binding regenerates byte-identical output - the default
is today's behaviour.

Prefer this over [`posts`](#posts-derived-rows-on-an-event) when the result is a document with line
items: `posts` writes flat mapped rows and cannot reference the freshly created header. Prefer it over a
button plus a `wait` step when the step is really waiting for a person to remember to click - an
unclicked record parks its process instance indefinitely.

### Prompted input - `prompt:`

When the target needs a value or two that cannot be derived from the source, `prompt:` declares a
small input form shown before the target is created. The canonical case is manual payment allocation
on an issued invoice - which payment, and how much (an allocation is often partial). It also reaches
a child record on an **immutable** document, because per-record action buttons are not gated on
mutability the way the document's own panels are (the same reason Void works on an issued invoice) -
the action-shaped sibling of
[`locksWithMaster: false`](#lockswithmaster-a-child-collection-that-outlives-its-master-s-lock),
which reopens the child's own panel: use the panel when the rows are ordinary data entry, and a
prompted action when the create is a guided one - a narrowed form over values the source mostly
derives.

```yaml
generates:
  - name: allocate-payment
    from: SalesInvoice
    to: SalesInvoiceCustomerPayment  # a composition child of forEntity: its own form metadata types the dialog
    label: Allocate Payment
    icon: link
    map:
      SalesInvoice: id               # the clicked record becomes the child's master FK
      Customer: Customer             # derived values stay mapped - prompt only what cannot be derived
    prompt:
      - { field: CustomerPayment, required: true }   # a to-one relation of the target -> a dropdown
      - { field: amount, required: true }            # a field of the target -> a typed input
```

Each `prompt` entry names a **field or to-one relation of the target**, so the dialog's controls are
typed from the target's own definitions and the target's `dependsOn:` declarations apply unchanged
(the payment list narrows to the invoice's customer, `amount` defaults to the picked payment's
amount). `required: true` is enforced in the dialog and again by the generated controller (HTTP 400
before anything is written). An answer that is not of its field's type - `"abc"`, `true`, an object
or a list for an amount, a fraction for a to-one's key - is an HTTP 400 naming the input too, with
the sentence the entity's own controller answers a mistyped value with
(`application-core:refusals.request.invalidValue`, `...wholeNumber`), never a server error. A
property may not be both prompted and mapped/defaulted - exactly one writer. The create still goes through the target's repository, so the ordinary `-created` event,
roll-ups and status flips fire unchanged.

An entry may declare `default: <source property>`: the input starts from that value of the record
the action runs on (an amount from the invoice's `balance`), and the generated controller applies the
same default to an input left empty, so a defaulted required input is never missing. It names a
field of the source of the same type, or, for a prompted to-one, a to-one of the source to the same
entity.

A target that is a composition child of `forEntity` renders the dialog from its own generated form
metadata, `dependsOn:` cascade included. Any other target, a standalone entity or one owned by another
model (`uses:`), renders it from controls the generated action carries: the field's type and caption
and, for a to-one, the picker of its target (a third model's included). Those controls carry no
`dependsOn:` cascade. The action needs `scope: entity` (the default), and a `timestamp` field cannot be
prompted yet.

`prompt:` cannot be combined with [`event:`](#event-driven-creation-event) - an event-driven
create-from runs with nobody there to answer the form.

### Recorded from the document it settles - `link:`

A payment is often recorded from the invoice it pays, and must stay on that invoice. With an
[auto-settlement](#settlements-payment-allocation) a payment saved on its own is spread over the
customer's open invoices oldest first, so creating it and then allocating it in a second step lets it
land on the wrong invoice. `link:` writes the allocation in the **same transaction** as the payment:

```yaml
generates:
  - name: record-payment
    from: SalesInvoice
    to: CustomerPayment
    uses: customer-payments
    label: Record payment
    fromStatus: [3, 4, 5, 6]
    map: { Customer: Customer, Currency: Currency, Company: Company }
    defaults: { date: now }
    prompt:
      - { field: amount, required: true, default: balance }   # starts from the invoice's balance
      - { field: Method, required: true }
      - { field: reference }
    link:
      entity: SalesInvoiceCustomerPayment   # a composition child of SalesInvoice, in this model
      map: { amount: amount }               # link field <- created payment field (same type)
```

The link row's composition relation is set to the invoice, its to-one to the payment to the payment
just created (name it with `relation:` when the link entity has more than one to-one to the target),
and its mapped fields are copied from the payment. It is saved through the link entity's generated
repository after the payment and any lines, so everything that repository enforces holds, the
[roll-up capacity guard](#rollups-denormalised-parent-totals) among them, and a refused row rolls the
payment back with it (HTTP 400, nothing saved). The payment's `-created` event is published only once
the whole transaction has committed, so the settlement finds it fully allocated and touches nothing.

::: warning Controller-only checks
The row checks that carry no `status:` (`compare`, `agree`, `forbidWhen`, `requiredWhen`) are run by
the generated REST controller, not by the repository, so a link row written by the create-from does
not meet them. Express the limit the link must respect as a roll-up `capacity:` or a status-gated
check.
:::

The link entity must live in the source's model, so a create-from with a cross-model source
(`fromUses:`) cannot declare `link:`. Pair it with
[`inlineCreate: false`](#inlinecreate-a-picker-of-existing-rows-only) on the allocation's payment
picker, so the one path that would race the settlement is not offered at all. Delivered in
[eclipse-dirigible/dirigible#7756](https://github.com/eclipse-dirigible/dirigible/pull/7756).

`items` has two mutually-exclusive shapes. As an **object** (above) it **mirrors** each source
child row 1:1. As a **list** it builds **computed** synthetic lines whose cells are expressions
over the **source** record - use it when a create-from must produce a computed line (e.g. one
invoice line carrying a period's rolled-up total) rather than a 1:1 clone. The target's line-items
child is resolved automatically (never named):

```yaml
    items:                                 # computed synthetic lines over the SOURCE record
      - name: "Services for {period}"      # string: {field} interpolation (or a source-field copy / literal)
        quantity: 1                        # numeric: an arithmetic expression over the source, rounded to
        price: BillableAmount              #   the target field's scale (a bare literal is a trivial one)
        when: "BillableAmount != 0"        # optional guard: <SourceField> ==|!= <number>
```

A **numeric** cell is an arithmetic expression evaluated exactly as a calculated field or a posting
item amount is (source identifiers are the PascalCase field names; a null reads as 0); a **string**
cell interpolates `{field}` placeholders, copies a bare source property, or is a plain quoted
literal; a **to-one relation** cell copies the raw source foreign key; a `when` cell guards the
whole line. The list form is not available on a `schedules[].generate`.

## reversals - reverse a booked document (red storno)

A manual **Reverse** on a posted document that has no source event to void - the hand-written journal
entry. One click creates the document's **negated twin**: every line is copied onto the SAME side
with the declared amounts negated, the twin points at the original and the original at the twin, so
the pair nets to zero and each record names the other. (A document a [posting](#postings-source-document-to-ledger)
created is reversed on its source's void by `postings: reverses:` instead.)

```yaml
reversals:
  - name: reverseEntry
    forEntity: JournalEntry
    when: "Status == POSTED"            # offered and accepted only here (409 elsewhere)
    label: Reverse
    icon: undo-2
    link: Storno                        # the twin's to-one to the original
    backLink: ReversedBy                # optional: the original's to-one to its twin
    negate: [debit, credit, currencyAmount]   # decimal fields of the header and/or its lines
    defaults: { date: now }             # header values set instead of copied
    refuse:                             # conditions over the original, each answered with 409 + message
      - { when: "ReversedBy != null", message: "This entry is already reversed" }
      - { when: "Storno != null",     message: "A reversal cannot be reversed - reverse the original entry" }
```

A reversal is a [create-from](#generates-create-from) of the entity onto itself, so the twin is
saved through the generated repositories in one transaction with its lines and the back-link:
checks, document numbering, the init status, the entity's process and the
[period lock](#period-immutableinperiod-date-based-immutability) all apply. The twin starts at the
init status (a draft the accountant can still re-date before posting it the usual way), and a twin
dated into a CLOSED period is refused with nothing written.

- **Copied** - every field and to-one of the header and of its lines as it stands. **Not copied** -
  the key, `unique` fields, a `number:` field (the twin draws its own), calculated and `aggregate`
  fields, the `function: EntityStatus` relation, a `personal` owner, `link` / `backLink`, the line's
  composition foreign key (re-pointed at the twin) and every `defaults:` key.
- `link` and `backLink` are to-ones of `forEntity` to itself. The back-link is written on the original
  as a system write, past `immutableWhen` (which guards user writes) - the original stays as it was.
- `when` compares the entity's `function: EntityStatus` relation with one status (a seeded name or its
  id) and also hides the button in every other status. Any other precondition is a `refuse:` entry: one
  comparison or an ANDed list over the entity's own fields and to-ones (`<field> ==|!= <value | null>`),
  decided under a row lock on the original, so two concurrent clicks cannot both reverse it.
- `negate` names `decimal` fields only - a rate or a quantity that multiplies an amount is copied, not
  negated.
- The endpoint is `/services/java/<project>/gen/events/<module>/<Name>Generate/run` (body `{"id": n}`)
  and answers the created twin.

## transitions - guarded status flips

A per-record button that flips an entity's `function: EntityStatus` relation on demand - void,
cancel, close, reopen - guarded by the allowed source statuses and an optional condition. A flip from
any other status (or a failing guard) returns **HTTP 409**; a successful flip publishes the
`-transitioned` event (which `postings` and integrations can consume).

```yaml
transitions:
  - name: VoidInvoice
    forEntity: Invoice            # must declare a function: EntityStatus relation
    from: [ISSUED, SENT]          # allowed source statuses (seeded names, or ids)
    setStatus: VOIDED             # the target status (not one of `from`)
    when: "Paid == 0"             # optional guard: <Field> ==|!= <number>
    label: Void
    icon: ban
    notify:                       # optional: mail the counterparty after the flip commits
      to: Customer.email          # (fail-soft - a mail problem cannot fail the flip)
      subject: "Invoice {number} was voided"
      body: "The invoice has been cancelled."
      attach: print               # optionally with the document itself attached
```

When the entity declares a [`lifecycle`](#lifecycle-the-legal-status-graph), a transition is
presentation over its edges: its `from`/`setStatus` pair must be one of them, and the graph is what
every OTHER writer is held to as well.

The `notify:` block is the same shape a notification or a schedule uses: `attach: print` mails the
record's own rendered document, and `attach: { report, bind }` a report render scoped to it - see
[the notify block](/help/intent/glue#the-notify-block-and-attach-sending-the-document-or-a-report).

### Issuing the document number - `stamp: number`

A transition that IS the document's Issue declares `stamp: number`: the entity's
[`number: { stampOn: issue }`](#number-document-numbering) is drawn and written in the same write as
the status. A draft holds no number, so a draft deleted before it was issued leaves no gap in the
series.

```yaml
transitions:
  - { name: IssueProtocol,  forEntity: VatProtocol, from: [DRAFT], setStatus: ISSUED, stamp: number }
  - { name: CancelProtocol, forEntity: VatProtocol, from: [DRAFT], setStatus: CANCELLED }
```

- The move is checked **before** a number is drawn: its lifecycle edge and the
  [`checks`](#checks-declarative-validations) gated on the target status. A refused Issue answers
  **HTTP 400** with the check's message and spends no number. The draw and the status write commit
  together, so a write refused after the draw returns the number as well.
- A document already numbered keeps its number.
- Only the transition that declares `stamp: number` numbers the document - the Cancel above does not.
- `number` is the only value. It is refused when the entity has no `stampOn: issue` number field.
- The number travels in the transition's own `-transitioned` event.

### Asking for input - `prompt:`

A move the law requires to carry data - the reason an issued invoice is voided - declares `prompt:`.
The button then opens an input dialog instead of the plain confirm, and the answers are written onto
the record in the same write as the status. Each entry names a field or a to-one relation of the
record being moved, with the [`generates` prompt](#prompted-input-prompt) grammar (`field`,
`required`):

```yaml
entities:
  - name: SalesInvoice
    immutableWhen: "Status == ISSUED || Status == SENT || Status == VOIDED"
    fields:
      - { name: voidReason, type: string, length: 500, readOnly: true }   # only the move writes it
      - { name: voidedOn, type: date, stampOn: { status: VOIDED } }       # the date stamps itself
    relations:
      - { name: ReplacedBy, kind: manyToOne, to: SalesInvoice, readOnly: true }

transitions:
  - name: VoidSalesInvoice
    forEntity: SalesInvoice
    from: [ISSUED, SENT]
    setStatus: VOIDED
    label: Void
    prompt:
      - { field: voidReason, required: true }
      - { field: ReplacedBy }            # an optional to-one - a picker over invoices
```

- The answers ride the transition's targeted write, so the `immutableWhen` lock - a rule about user
  edits - does not refuse them, and the [`checks`](#checks-declarative-validations) gated on the
  target status read them (a `requiredWhen` on the reason at VOIDED holds for every writer).
- A required answer left out is **HTTP 400** naming the field (the same field refusal a form gets),
  checked after the `from:` / `when:` guards, and the record does not move. The dialog checks it too,
  but the endpoint is what holds it for every caller: the generated controller reads the answers from
  `values` in the posted body, `{ "id": 42, "values": { "VoidReason": "Wrong customer" } }`.
- An optional answer left out keeps the stored value.
- An answer is held to its field's rules, as an edit of the record is: one that is not of the field's
  type (a due date that is no date, a key that is no whole number), longer than its `length`, off its
  `pattern`, or a to-one naming a record that does not exist is **HTTP 400** naming the field, and the
  record does not move. The record's ungated `checks` hold for the record carrying the answers, and
  only the references the answers change are asked - so a voided invoice can never be left pointing
  at an invoice that is not there. The to-one refusal is `checks.fieldReferenceMissing`
  (`<label> <id> does not exist`), the same one every create and update answers.
- With `stamp: number`, the answers are written in the same write as the number, and the checks the
  move asks before the draw read them.
- Refused at parse: a property the entity does not have, the status relation, the key, a `number:` or
  `stampOn:` field, a `timestamp` field, and `default:` - a date stamped with the move is the field's
  own `stampOn: { status }`, as `voidedOn` above. Declare a field only the move should write
  `readOnly: true`.

## postings - source-document to ledger

When a (usually cross-model) source document reaches a status, create one local document with
computed multi-line content. Idempotent via the back-reference; a missing rule or account skips
(the unposted worklist), never throws.

```yaml
postings:
  - name: salesInvoicePosting
    event: { onTransition: SalesInvoice, model: sales-invoices, when: "Status == 3" }
    creates: JournalEntry
    backReference: SalesInvoice
    map: { entryDate: date, reason: "Sales invoice {number}" }
    rule: { entity: PostingRule, match: { documentType: "Sales Invoice" } }
    items:
      - { Account: rule(receivableAccount), debit: "Net + Vat" }
      - { Account: rule(revenueAccount),    credit: "Net" }
      - { Account: rule(vatAccount),        credit: "Vat", when: "Vat != 0" }
```

`rule.match` is a single `column: literal` selector, and the literal has to say something. It is
rendered into the generated handler AS the authored literal, so a blank one looks up the empty string:
it matches no rule row, and the posting then skips every source document to the unposted worklist with
nothing failing anywhere - the intent, the generation and the publish are all green. An empty or
omitted match value is therefore refused when the intent is read.

**Conditional rule column.** When the account column must be chosen by a source value (a payment posts
to the bank account for a transfer, the cash account for cash), a single item row selects the rule
column by a classifier instead of duplicating the row per case - the same `by` / `cases` / `default`
shape the conditional `dependsOn` `valueFrom` uses. Quote it (it carries colons and braces):

```yaml
    items:
      - { Account: "rule(by: Method, cases: { 1: BankAccount, 2: CashAccount }, default: SuspenseAccount)", debit: "Amount" }
```

`by` is a source field/relation compared as a number (like a `when` guard); `cases` keys are the
classifier's seed ids and values are columns of the rule entity; `default` (optional) is the fallback.
No match and no default - or a null selected column - skips the posting to the unposted worklist. A
conditional cell already branches the account, so it cannot also carry a row `when`.

The trigger is `onTransition` — a status write, with the `when` status guard mandatory — or **`onCreate`**, for a source document with **no status lifecycle at all**: a booked payment's only event is being created, and it is exactly the document an accountant expects posted. `when` stays optional there as a plain `<Property> == <number>` guard; an `onCreate` posting reacts to the source's create event.

A third trigger is [`onPhase: <Source>, phase: <name>`](#phases-a-moment-an-enrichment-announces), a declared enrichment moment of the source. It is the only trigger a posting may bind when the amount it posts is computed by a listener after the source row is inserted: bound to `onCreate` the posting races that listener and can post from a null. `when` is optional there too, the phase already being one moment.

```yaml
postings:
  - name: customerPaymentPosting
    event: { onCreate: CustomerPayment, model: customer-payments }   # no status, no guard
    creates: JournalEntry
    backReference: CustomerPayment
    map: { entryDate: date, reason: "Payment {number}" }
    rule: { entity: PostingRule, match: { documentType: "Customer Payment" } }
    items:
      - { Account: rule(bankAccount),       debit: "Amount" }
      - { Account: rule(receivableAccount), credit: "Amount" }
```

**An amended source rewrites its post.** A document that is rejected, corrected and issued again
reaches the posting's moment a SECOND time, and what was posted the first time no longer describes
it. The handler therefore derives the whole content and compares it with the post the source already
carries: identical is a redelivery and does nothing, different rewrites that post in place - the
header assignments re-applied, the items replaced. There is never a second document for one source.

The rewrite is **one transaction**: the rows it replaces, the header and every derived line either
all become durable or none of them does. Written as separate transactions, a line a validation
refuses halfway leaves a header with a partial set of lines - an unbalanced entry - and nothing ever
comes back to repair it, because the source has already reached its moment and raises no further
event. That is worse than the stale but balanced post the rewrite set out to fix, so the whole post
is written together or not at all.

The rewrite stops where the created document's own lifecycle says somebody has taken it over: it is
rewritable only while its `function: EntityStatus` relation still holds the `init:` value the
posting's own create wrote (a created document with no status lifecycle has nothing to act on, so it
is always rewritable). Past that - the entry is posted, approved, closed - the divergence is logged
naming both documents and the entry is left alone: unwinding a document somebody has acted on is a
correcting entry's job, not a silent overwrite.

A second posting can **reverse** the first (red storno) when the source document is voided - pair it
with the [`transitions`](#transitions-guarded-status-flips) void that flips the source into its void
status. The reversal inherits `creates` / `backReference` / `rule` / `map` / `items` from the sibling
it names, negates every item amount on the **same** side (a red storno, not a swap of debit/credit),
links back to the original through the `storno` self-relation, and is fail-soft (nothing to reverse
when the source was never posted).

```yaml
postings:
  - name: docPosting
    event: { onTransition: Doc, when: "Status == 2" }   # posted
    creates: Entry
    backReference: Doc
    items:
      - { debit: "Amount" }
      - { credit: "Amount" }
  - name: docStorno
    event: { onTransition: Doc, when: "Status == 3" }   # voided
    reverses: docPosting                                 # inherit + negate the sibling's items
    storno: Storno                                       # the self-link field on the created Entry
```

## expansions - child rows from a date span

```yaml
expansions:
  - name: installments
    from: Loan
    into: LoanInstallment
    unit: month                                     # day (default) | week | month
    between: { start: startDate, end: endDate }
    map: { dueDate: period }
    spread: { total: principal, into: amount, round: 2 }   # last row absorbs the remainder
    count: periods
```

A span change is **reconciled as a diff**: the missing periods are inserted, the rows whose period
fell out of the span are deleted, and every row the span still covers is kept - with its identifier
and with whatever was edited on it. A generated handler has no transaction boundary (each write
commits on its own), so deleting the whole set first and recreating it meant a failure partway
through the recreation destroyed rows that were already committed; the diff only touches what
actually changed. With `spread`, a kept row's share is recomputed for the new row count.

Never mix hand-entered rows into an expanded child: a row on a period the span does not cover is
deleted as stale, and a second row on an already covered period is deleted as a duplicate.

Deleting the master deletes the rows it generated: the expansion owns that set, and a foreign key is
never a database constraint in Dirigible (referential integrity is checked in the generated
repository), so nothing else would stop the rows from outliving the record they belong to and going
on feeding roll-ups and reports. The rows are removed one by one through the child's
repository, so each row's delete event still fires and the roll-ups and guards downstream of it run
exactly as they would for a hand-deleted row.

## rollups - denormalised parent totals

```yaml
rollups:
  - { name: memberLoanCount, entity: Loan, via: member, field: loanCount }        # count
  - { name: invoicePaid, entity: Allocation, via: SalesInvoice, field: paid,      # sum + balance + status
      op: sum, of: amount, capacity: total, balance: balance,
      status: Status, statusWhenFull: 7, statusWhenPartial: 6 }
```

With `capacity`, a `sum` roll-up also keeps `balance` (= `capacity - sum`) and drives the parent's
`status` relation: `statusWhenFull` once `sum >= capacity`, `statusWhenPartial` while
`0 < sum < capacity`. At zero it gives the status back: the first move into one of those two
statuses remembers the status it displaced in a hidden `Displaced<Status>` column on the parent, and
a sum that returns to zero restores it - so an invoice whose only allocation is deleted, amended to 0
or re-parented away is CONFIRMED (or ISSUED) again rather than PAID with nothing paid. Only a status
the roll-up itself set is ever relinquished; there is no `statusWhenEmpty`.

Every `op` - `count`, `sum` and `latest` alike - recomputes on the child's create, **update** and
delete. The update pass matters for a plain count too: a child changes parents by an ordinary edit of
its parent relation, so without it the parent that received the child would never count it.

**The capacity check also holds for the child that leaves its parent** - its delete (any generated
REST controller, a composition cascade, a `whenTargetDeleted: cascade`, a generated handler) and an
update that moves it to another parent. A cash desk funding its payments through a receipt (a
negative outflow) cannot have that receipt deleted, or moved to another desk, once the payments it
funded would exceed the opening cash: the delete or the move answers the same 400 the update that
lowers the receipt gets (`{sum}` the total with the row, `{requested}` what taking it out adds).
Only a negative amount taken out is checked; taking out a payment lowers the sum and always goes
through, and a child deleted together with its parent is never refused. The parent the row leaves is
locked from the check to the commit, as the one a row enters is. A capacity gated by `guardAt:` is
checked only when a child enters its status, not on a removal (dirigible #8965).

### A roll-up over a file child

`op: latest` keeps `field` equal to the `of` value of the child row with the greatest `by` (a
`date` / `timestamp` of the child); the parent field must have the type of `of`, and a parent with no
children has none. `of`, `by` and `where` also read the columns Dirigible injects into the child
without your declaring them: a `function: Attachment` (or `Snapshot`) child's `FileName`,
`ContentType`, `FileSize`, `StoragePath` and `Uuid` (and a snapshot's `Version`), and the `CreatedAt`
/ `CreatedBy` / `UpdatedAt` / `UpdatedBy` audit columns of a file child or an `audit: true` entity.
They keep their column types (`FileSize` a long, `CreatedAt` / `UpdatedAt` timestamps, the rest
text), so the same type rules apply. Mirror the newest upload onto its parent - a company's logo path,
one hop from every invoice that names the company - and count only the PNGs:

```yaml
rollups:
  - { name: latestLogo, entity: CompanyLogo, via: Company, field: logo,
      op: latest, of: StoragePath, by: CreatedAt }
  - { name: pngImages, entity: CompanyLogo, via: Company, field: pngImages,
      where: [ { field: ContentType, op: eq, value: image/png } ] }
```

Roll-ups compose transitively across a multi-level composition (leaf edit → mid total → top
total); recomputation stops when values stop changing.

The parent may live in ANOTHER model: when `via` is a cross-model relation the child stays local (it
owns the event the handler binds to) and the parent's package + perspective are resolved from the
owner's `.model`, so the generated handler imports `gen.<owner>.data.<perspective>.<Parent>Repository`
and writes through it. The relation's model must be declared in `uses:`; the parent field is checked
against the owner's model at generation time, and a roll-up that cannot be resolved (undeclared model,
unknown field) is surfaced in the generate response's issues instead of being dropped silently.

`capacity` and `balance` work in that direction, **overdraw guard included**: the capacity is a read
of one numeric column of the foreign parent, the balance is a second column on the targeted write the
sum already makes, and the guard that refuses a child row overdrawing the parent is emitted into the
CHILD's repository - which is local here, since the child owns the event. That is what lets both sides
of an allocation be guarded from the module that owns the link rows ("an invoice cannot be paid past
its payable" and "a payment cannot be applied past its amount" are one sentence for the business).
`capacity` / `balance` are checked against the owner's model like `field`, and a `balance` with no
`capacity` is refused at parse (the balance IS `capacity - sum`). `status` stays local-only: it moves
the parent through the owner's own status seeds and its displaced-status column.

The CHILD may be the foreign side instead, which is what an n:m allocation needs: the link entity
belongs to the module that owns one side of the pairing, while the other side's total belongs to the
module that owns it. Declare it on the parent's module with `model:` (the owner's `uses:` alias) plus
`parent:` (the local entity the total lands on - authored, because a foreign child's relations are not
in this document for `via` to be walked through):

```yaml
uses:
  - { model: sales-invoices }
rollups:
  - { name: paymentAllocated, entity: SalesInvoiceCustomerPayment, model: sales-invoices,
      parent: CustomerPayment, via: CustomerPayment, field: allocated,
      op: sum, of: amount, capacity: amount, balance: unapplied }
```

`parent:` must be a local entity (a total landing in a third model is that model's roll-up to
declare), `via` must be a to-one relation of the foreign child that references that parent, and
`via` / `of` / `by` are validated against the owner's generated model - an unknown property, or a
`via` pointing at another entity, drops the roll-up with an issue instead of keying the total on the
wrong rows. Here `capacity` / `balance` / `status` DO work (they are writes on the local parent), but
the overdraw guard is not installed - it belongs to the child's write path, which the owner module
generates, and Generate reports that. Re-parenting a foreign row corrects the parent it moved to at
once; the parent it left is corrected only when the owner model publishes a re-key notice for that
relation.

### Which children count - `where:`

`where:` is a list of `{ field, op, value }` terms over the child's own fields and to-one relations,
`eq` or `ne`, their AND (a status may be named by its seeded name). Only the matching rows are
reduced, and the same filter is applied to the row in hand by the capacity and fit guards the child's
repository runs, so the stored total and the enforced ceiling cannot disagree.

`value: null` is the presence test: with `eq` a term keeps the rows whose property is empty, with `ne`
the rows where it is set. Every other comparison leaves an empty column out, so this is the only way to
count "not a reversal" or "not reversed yet" - a posted-entry count that must not count a red storno
or the entry it reversed:

```yaml
rollups:
  - { name: postedEntries, entity: JournalEntry, via: CustomerPayment, field: postedEntries,
      where: [ { field: Status,     op: eq, value: POSTED },
               { field: Storno,     op: eq, value: null },
               { field: ReversedBy, op: eq, value: null } ] }
```

The recompute query renders `Storno is null` / `is not null` (the generated `Criteria.eq(..., null)` /
`ne(..., null)`), and the guards test the row being written with `== null` / `!= null`. A schedule's
`where` and a create-from's `items: where` read `value: null` the same way.

## aggregates - keyed cross-entity totals

```yaml
aggregates:
  - name: onHand
    of: StockMovement           # the source rows
    op: sum                     # sum (default) | count
    sum: quantity               # the summed field
    by: [Product, Store]        # the grouping keys (to-one relations of BOTH source and target)
    into: ProductAvailability   # the target entity, keyed by the same relations
    field: onHand               # the target field holding the total
```

Where `rollups` write a total onto the parent of a composition (one key, the child's own parent
relation), an aggregate is keyed by SEVERAL relations and lands in its own entity, so the total is a
real row other records can reference and pickers can point at: on-hand per product and store, open
exposure per customer, remaining allowance per employee and year.

Emits three `gen/events/<module>/<Name>AggregateOn{Create,Update,Delete}.java` handlers on the
source's topics. Each upserts the target row for the incoming row's key-tuple and recomputes the
field from every source row sharing it (idempotent, self-healing), then writes ONLY the aggregate
column through the target repository's `updateDerived` - so a concurrent edit to another column of
the target row is never reverted. A source row with any grouping key null is ignored.

Eventually consistent, not transactionally exact.

Editing a grouping key MOVES the row between tuples and both sides are repaired. The tuple it moved
into is recomputed off the `-updated` event; for the tuple it LEFT the generated DAO re-reads the row
before the write, compares every grouping key, and - only when one actually moved - publishes the
PREVIOUS row on `<project>-<perspective>-<Entity>-rekeyed`, which a fourth handler
(`<Name>AggregateOnRekey`) recomputes. Only aggregate handlers listen on that topic, so no roll-up,
notification or integration sees a phantom event. A tuple whose last contributing row leaves keeps
its target row with a zero total. A grouping key changed through a TARGETED write
(`updateProperty` / `updateProperties`, e.g. a workflow setter) moves no tuple, because those paths
raise no entity event at all.

## posts - derived rows on an event

```yaml
posts:
  - name: goodsReceiptLedger
    event: POSTED               # a status value of the source, or `create`
    forEach: items              # the composition child to iterate (omit for one row per record)
    into: StockMovement         # the target entity (local or cross-model)
    idempotentBy: GoodsReceipt  # the target's back-reference FK to the source
    set:
      Date:         Receipt.Date
      Store:        Receipt.Store
      Product:      item.Product
      Quantity:     item.Quantity
      Direction:    1
      GoodsReceipt: Receipt.Id
```

A `set` value is a constant, `<Source>.<field>`, `item.<field>`, or a `Calc` expression over those
(`-item.Quantity` for a sign flip). Several entries under one event emit several rows per item: a
stock transfer posts an OUT and an IN movement from one document.

Emits a `MessageHandler` on the source's `-transitioned` topic (or the create topic for
`event: create`) that re-loads the source, skips when target rows already carry the
`idempotentBy` back-reference, and writes each row through the target repository - so the target's
own numbering, `checks:` and derived fields fire. The declarative form of the hand-written
document-to-ledger delegate; contrast `generates`, which creates ONE document from a user action.

## resolves - fill a relation from a register valid on a date

```yaml
resolves:
  - name: identifyDriver
    event: { onCreate: Fine }               # onCreate or onUpdate, optional `when` guard
    set: driver                             # the to-one of Fine this fills
    from: VehicleAssignment                 # the register
    match: { vehicle: vehicle }             # register property <- record property (one or more)
    between: { start: validFrom, end: validTo, value: violationAt }
    outcome: resolution                     # optional string field: found / notFound / ambiguous
    found:     { setStatus: IDENTIFIED }
    notFound:  { setStatus: UNRESOLVED }
    ambiguous: { setStatus: UNRESOLVED }
```

The register says "X applied to Y from A to B" - a vehicle assignment, a price list, a contract in
force, an org assignment - and the record carries the match key(s) and the date. `dependsOn` cannot
express it (it is an authoring-time copy matched by equality), a `decision` condition is a single
comparison, and a `setField` step writes a constant.

**All three outcomes are first-class.** Exactly one covering row fills the relation; NO covering row
and MORE THAN ONE covering row both leave it unset - a lookup never picks one of two candidates,
because a silently-wrong driver (or price, or approver) is worse than an unresolved record. Route
each outcome with `setStatus` (a seed id or a [status name](#statuses-by-name-not-by-id)) and record
it with `outcome:`, so the unresolved records are a filterable worklist a person can finish and a
process `decision` can branch on.

| Key | Meaning |
| --- | --- |
| `event` | `{ onCreate: <Record> }` or `{ onUpdate: <Record> }`, plus an optional `when: "<Field> == <value>"` guard. `onDelete` is rejected - there is nothing left to fill |
| `set` | the to-one relation of the record the lookup fills |
| `from` | the register entity (declared in this model) |
| `match` | equality keys, `<registerProperty>: <recordProperty>`; at least one |
| `between` | `start` / `end` are `date`/`timestamp` fields of the register (either may be omitted = open-ended), `value` the record's date the period must cover |
| `outcome` | optional `string` field of the record stamped `found` / `notFound` / `ambiguous` |
| `found` / `notFound` / `ambiguous` | optional `{ setStatus: <id or name> }`; needs a `function: EntityStatus` relation on the record |

The value copied is derived, not authored: the register must have exactly ONE to-one relation to the
same entity as `set:` - zero or two is a generation error naming the register, since a lookup with a
choice of columns to copy is exactly the ambiguity this construct refuses. A record that already
carries the relation is skipped, so a manual correction is never overwritten and a re-delivered event
is a no-op. The end of a period is inclusive, and a date-only bound covers its whole day.

Generates a `MessageHandler` under `gen/events` that queries the register with a typed `Criteria`,
keeps the covering rows, and writes the resolved relation, the outcome and the status in ONE targeted
`updateProperties` - nothing else of the record is touched and no `-updated` event re-fires.

### copy - the values the covering row names

A register often carries the value itself: a price list names the price of a product, a tariff the
rate of a service. `copy: { <register field>: <record field> }` writes those scalars onto the record,
beside the relation `set` fills:

```yaml
resolves:
  - name: priceFromList
    event: { onCreate: SalesInvoiceItem }
    set: priceListItem
    from: PriceListItem
    match: { product: product, priceList: salesInvoice.customer.priceList }
    between: { start: validFrom, end: validTo, value: salesInvoice.issuedOn }
    copy: { price: price }
```

A copy is written only when exactly one row covers, field by field, and never replaces a value the
record carries - a typed price, a price a create-from copied from its source line, or the field's own
`defaultValue:`. Both sides must be plain fields of the same declared type.

**The copy is made on the record's own write** (dirigible
[#7911](https://github.com/eclipse-dirigible/dirigible/issues/7911)). The generated repository runs
the lookup in `save()` for an `onCreate` lookup and in `update()` for an `onUpdate` one, after the
field defaults and before the calculated fields and checks. A line created without a price - from
the form, over REST, by an import - is stored with the list price, its calculated amount reads it, a
`required: true` price is satisfied by it, and the document total includes it.

**The form shows the list price before the save.** The record's controller answers
`POST .../<Entity>Controller/resolve` with the same lookup for a record not yet written. When a copied
field has a `dependsOn` (the product's own price, say), the line dialog and the entity form ask it
when the Depends-On fires and show the covering row's value; the `dependsOn` value is the fallback
where no row covers. So keep the `dependsOn` on the price - it is the default where the list has no
row. A copied field without a `dependsOn` is filled on the save.

## settlements - payment allocation

```yaml
settlements:
  - name: autoAllocate
    junction: SalesInvoiceCustomerPayment
    invoice: SalesInvoice
    payment: CustomerPayment
    amount: amount
    total: total
    paid: paid
    pot: amount
    order: date                       # allocate oldest first
    match: [Customer, Currency]
    status: Status
    payableStatuses: [3, 4, 6]
```

Generates the on-payment spread handler and an on-invoice pull delegate; pair with a `rollups`
sum entry that maintains `paid`/`balance`/status.

The spread handler is bound to the payment's **create and its update**, and it allocates the
payment's *unallocated* balance rather than appending to whatever is already allocated. A payment
booked for the wrong amount and corrected the next day - or created incomplete and completed later -
is therefore re-allocated for the amount it actually carries, instead of leaving the invoice settled
at the original figure. An amount corrected below what the payment already covers gives the excess
back, newest allocation first, and the `paid` roll-up follows it down. Because every delivery
recomputes rather than appends, a re-delivered or replayed event changes nothing.

**An invoice re-filed under another customer is re-settled.** The `match` columns pair a payment with
an invoice on both sides. A payment moved to another customer already gives its allocation back and
spreads again (`<Name>OnPaymentRekeyed`, for a payment of the same module). An invoice moved to
another customer - or to another value of any `match` column - is handled by `<Name>OnInvoiceRekeyed`,
bound to the invoice's re-key event: it gives back every allocation whose payment no longer matches
the invoice, newest first through the junction repository, so both `paid` and the payment's allocated
roll-up follow; then it runs the same pull as the on-invoice delegate, so the new customer's money on
account settles the invoice - oldest payment first, up to the open amount, only in a payable status.
An allocation from a payment that still matches is kept, and an edit that moves no `match` column
changes nothing. The handler is generated for every settlement, including one whose payment lives in
another module.

::: tip Not covered
The status is read when the handler runs. An invoice that the `paid` roll-up holds in a PAID status
outside `payableStatuses` is released, but not settled again in the same run - the new customer's
next payment settles it. The released money stays on the former customer's account and is not spread
onto that customer's other open invoices. An edit that lowers the `total` below what is already
allocated keeps the larger allocation.
:::

**Deleting the payment takes its allocation with it.** A further handler is bound to the payment's
delete event and removes every junction row of that payment through the junction repository, so the
`paid` roll-up recomputes and the invoice relinquishes PAID / PARTIAL exactly as it does when an
allocation row is deleted by hand. Nothing else could do it: a foreign key never becomes a database
constraint on this platform, so there is no cascade, and when the payment lives in another module
its owner knows nothing of this settlement and does not own the junction rows. Without it the rows
outlived the payment as orphans pointing at an id that no longer existed, and the invoice stayed
settled forever.

## reports - read-only aggregations

```yaml
reports:
  - name: OrdersByMonth
    source: Order
    dimensions: ["month(orderDate)"]          # month()/year() bucket dates; relation.field joins
    measures: ["count(*)", "sum(total)"]
    filter: "total > 0"
    parameters:                               # user-set inputs above the report - see below
      - { name: fromDate, target: orderDate, op: ge }
      - { name: toDate, target: orderDate, op: le }
    scope: live                               # which lifecycle rows to count - see below
    chart: bar                                # render as a chart page
    widget: { value: "sum(total)", at: { "month(orderDate)": now }, label: Revenue (this month) }
  - name: TrialBalance
    kind: balance                             # opening / period / closing debit+credit per dimension
    source: JournalEntryItem
    date: journalEntry.entryDate              # runtime From/To pickers
    debit: debit
    credit: credit
    dimensions: [account.code, account.name]
    filter: "journalEntry.status == 2"
```

In `filter:`, reference relations via `relation.field` (translated to a JOIN); a bare relation
name passes into the SQL untranslated.

#### An opening-balance register - `union:` under `kind: balance`

A `union:` under `kind: balance` or `kind: statement` reads the posted lines and the register as one
ledger. Each member maps `date:` (required on every member), `debit:` and `credit:` - each a numeric
field, or numeric fields joined by `+` and `-` - instead of `amount:`, and passes the report's
dimensions through as `columns:` entries. The report's own `date`, `debit` and `credit` are the
union's columns and are left out. A member's `date:` may be `startOfYear(<field>)`, where the field
is an integer: the row is dated the first day of that year. The opening columns then hold the
register's rows dated before the window's From date, and opening + period = closing holds for every
row. `cashAccounts:` is not combinable with a union; `correspondence:` is, under `kind: ledger` and
`kind: balance` (below).

An account card (`kind: ledger`) may read the same union. `account:` names a to-one column every member
passes through, and every member needs a primary key. Mark the register member `opening: true` (the same key as for a
balance union, with the same `startOfYear(<field>)` date): its rows are in the opening row of a window that starts on or after their date.
The card is ordered by date, then the register's rows, then the other members in the order they are declared,
then each member's document and primary key, and its running balance is continuous across the members, so the
card opens with the same figure as the trial balance. A `startOfYear` member that is not marked `opening: true`
is an ordinary dated line.

```yaml
reports:
  - name: AccountCard
    kind: ledger
    union:
      - { source: JournalEntryItem, date: journalEntry.entryDate, debit: debit, credit: credit,
          columns: { account: account } }
      - { source: OpeningBalance, date: "startOfYear(year)", opening: true, debit: debit, credit: credit,
          columns: { account: account } }
    account: account
```

The card keeps its per-line columns over the union. A member's `columns:` entry may also name a field - its
own (`note: note`) or one to-one hop away (`number: JournalEntry.number`) - instead of a to-one relation. Such
a scalar column need not be mapped by every member: a member that does not map it reads it as empty (the
register row shows no entry number and its own `documentNumber`), and the members that map it map fields of
the same type. `correspondence:` lists each posted line's counter-accounts - the accounts on the other side of
its journal entry - and is empty on a register row; exactly one member's `date:` may hang off a journal entry
(the generator refuses the report otherwise).

```yaml
reports:
  - name: AccountAnalysis
    kind: ledger
    union:
      - { source: JournalEntryItem, date: JournalEntry.date, debit: debit, credit: credit,
          columns: { account: Account, number: JournalEntry.number,
                     documentNumber: JournalEntry.documentNumber, note: note } }
      - { source: OpeningBalance, date: "startOfYear(year)", opening: true, debit: debit, credit: credit,
          columns: { account: Account, documentNumber: documentNumber } }
    account: account
    columns: [source, number, documentNumber, note]
    correspondence: account.number
```

The general ledger - `kind: balance` with `correspondence:` - reads the same union. Each posted line is split over
the counter-accounts of its journal entry in proportion to their amounts, as over one source; a register row
belongs to no entry, so its amounts stay whole in the row with an empty counter-account, where a line whose entry
has nothing on the counter side is too. Each account's rows add up to the trial balance over the same union, and an
account only the register knows is listed. As for the account card, exactly one member's `date:` hangs off a
journal entry and every member needs a primary key. A member's `filter:` also narrows the counter side its lines
are split over; the report's own `filter:` does not.

```yaml
reports:
  - name: GeneralLedger
    kind: balance
    union:
      - { source: JournalEntryItem, date: journalEntry.entryDate, debit: debit, credit: credit,
          columns: { account: account } }
      - { source: OpeningBalance, date: "startOfYear(year)", opening: true, debit: debit, credit: credit,
          columns: { account: account } }
    dimensions: [account.code]
    correspondence: account.code
```

The trial balance:

```yaml
reports:
  - name: TrialBalance
    kind: balance
    union:
      - { source: JournalEntryItem, date: journalEntry.entryDate, debit: debit, credit: credit,
          columns: { account: account } }
      - { source: OpeningBalance, date: "startOfYear(year)", debit: debit, credit: credit,
          columns: { account: account } }
    dimensions: [account.code]
```


### parameters - user-set inputs

A report is often read for a period, a threshold or a name the reader chooses. `filter:` cannot do
that - it is fixed when the report is generated - and the report page's per-column filter panel can
only narrow the columns the report already displays. `parameters:` declares the inputs:

```yaml
reports:
  - name: Revenue
    source: SalesInvoice
    dimensions: [date, Customer.name]
    measures: ["sum(total)"]
    parameters:
      - { name: fromDate, target: date, op: ge }                 # From picker
      - { name: toDate, target: date, op: le }                   # To picker
      - { name: minTotal, target: total, op: ge, initial: "0" }  # amount threshold
      - { name: customer, target: Customer.name, op: like }      # name search
```

Each parameter renders as an input above the report and is bound into the generated query:

| key | meaning |
| --- | ------- |
| `name` | the input's label source and the name the value is sent under. A plain identifier. |
| `target` | the field it filters: a field of the source, or a one-hop `relation.field` path (joined exactly like a dimension, so a parameter may filter by a column the report does not display) |
| `op` | `ge`, `le`, `eq` or `like`. `like` matches anywhere in the value. |
| `type` | optional: `date`, `timestamp`, `number` or `string`. The target field already types the parameter; when declared, this is checked against it. |
| `initial` | the value bound when the input is left empty - what the report shows before the reader touches it |

**A parameter is bound on every call**, so `initial` is what makes the untouched report the
unfiltered one. Two comparisons have a neutral "any value" default and need no `initial`: a date
`ge`/`le` bound (widened to all time) and a `like` search (the empty pattern, which matches
everything). An `eq` selector and a numeric bound have none - declare the value the report opens
with, e.g. `initial: "0"` for an amount threshold.

A `timestamp` target is compared as a date, so a `le` bound includes the whole day chosen. A row
holding **no** value in the target column still appears while the input is empty; once a value is
set, that row is outside the filter.

The target must be a **field**. A relation itself is not one (name a field of it: `Customer.name`),
and `boolean` and `text` fields are not parameterizable. The name must be a plain identifier that is
not a Java keyword and not one the platform already uses (`language`, `filter`, `limit`, `offset`,
`repository`).

A [balance report](#reports-read-only-aggregations) declares its own `fromDate`/`toDate` window; it
may add further parameters, but not redeclare those two.

### kind: statement - balance sheets and income statements

A balance report answers "what is the balance of each account". A statutory statement asks something
one altitude up: **what are the lines of the form, and which accounts make up each one**. The line
structure is prescribed by the jurisdiction, the mapping from accounts to lines by the chart, and
neither can be derived from the ledger - so `kind: statement` declares them:

```yaml
reports:
  - name: BalanceSheet
    kind: statement
    source: JournalEntryItem              # the ledger line items - as for kind: balance
    date: journalEntry.entryDate          # the date the runtime From/To pickers apply to
    debit: debit
    credit: credit
    account: account.code                 # the account CODE the lines select on (a string field)
    filter: "journalEntry.status == 2"    # only posted entries count
    lines:
      - { code: A.I,  label: Fixed assets, accounts: "20*,21*", measure: closingNetDebit }
      - { code: A.II, label: Receivables,  accounts: "41*",     measure: closingNetDebit }
      - { code: A,    label: Total assets, sum: [A.I, A.II] }
      - { code: B.I,  label: Payables,     accounts: "40-49",   measure: closingNetCredit }
      - { code: B,    label: Net assets,   sum: [A], less: [B.I] }
```

The report's rows are the declared `lines`, in the authored order, as three columns - **Code**,
**Label**, **Amount** - and it carries the same runtime From/To date parameters a balance report does,
with the same window meaning.

A line is either a **leaf** or **computed**, never both. A leaf reads the ledger: `accounts` selects
the accounts, `measure` says which of their balances to take. A computed line is arithmetic over other
lines of the same statement, named by their `code` - `sum:` adds them, `less:` subtracts them, and a
line may carry both. Subtotals compose, so a total may reference other totals.

#### accounts - the selector

Comma-separated terms over the account code; an account matching any term contributes:

| term    | selects                                                                        |
| ------- | ------------------------------------------------------------------------------ |
| `20*`   | every account whose code starts with `20`                                       |
| `4110`  | exactly that account                                                            |
| `60-69` | every account starting inside the range - `601` and `6999` included             |

A range compares equally long code prefixes, which is why its bounds must be the same length: a plain
comparison of whole codes would drop `601`, since `601` sorts after `69`. An account code may hold
letters, digits, dot and underscore; the hyphen is the range separator and a trailing asterisk makes a
prefix.

#### measure - which balance the line takes

Twelve names, `opening` / `period` / `closing` crossed with `Debit`, `Credit`, `NetDebit` and
`NetCredit`:

```
openingDebit  openingCredit  openingNetDebit  openingNetCredit
periodDebit   periodCredit   periodNetDebit   periodNetCredit
closingDebit  closingCredit  closingNetDebit  closingNetCredit
```

The plain four sum the raw side, which is a **turnover** - what an income statement's gross movement
lines want. The `Net` four **net an account's two sides before the line sums it** and keep only what is
left on the named side, which is what a balance-sheet line almost always wants:

::: tip Why netting happens per account
A settlement account is an asset when it is in debit and a liability when it is in credit, and which
one it is this period is a fact about the data, not about the model. Put `closingNetDebit` on the
asset line and `closingNetCredit` on the liability line and each account files itself on the right
side - a debit balance contributes to the first and exactly nothing to the second. Netting after the
sum instead of per account would report the section's gross turnover and silently place every
both-type account on whichever side the section happened to be.
:::

#### Rules

- `dimensions` and `measures` must be empty - the lines *are* the rows.
- `date` must be a `date` field (a `timestamp` is rejected, as for a balance report); `debit` and
  `credit` numeric fields of the source; `account` a `string` field, its own or one hop away.
- Line codes are unique; every `sum`/`less` code names a declared line; the references must not form
  a cycle.
- A line whose accounts hold nothing renders as **zero**, not as a missing row - the structure is the
  statement.
- `filter:` and `scope:` restrict which ledger rows count, exactly as for a balance report.

::: info The print layout stays yours
A statement report computes the statement's **numbers**. The legally mandated form - its typography,
its column blocks, its comparative prior-year column on paper - stays a hand-authored
[print template](/help/intent/printing) over that result. That boundary is
deliberate: the model expresses the mapping, a document designer expresses the form.
:::

### scope - which lifecycle rows an aggregate counts

An aggregation over an entity that carries a lifecycle (a `function: EntityStatus` relation) is
**wrong by default**: drafts nobody has issued, cancelled documents and voided ones all land in the
sum. Classify the status nomenclature with [`stage:`](#stage-what-a-status-means-to-the-lifecycle)
and the report expresses "the rows that count" declaratively, instead of as a predicate over status
ids:

```yaml
reports:
  - name: RevenueByMonth
    source: SalesInvoice
    # no scope: an aggregation over a stage-classified lifecycle counts the LIVE rows
    dimensions: ["month(date)"]
    measures: ["sum(total)"]

  - name: InvoicesByStatus
    source: SalesInvoice
    scope: all                    # explicit opt-out: this report is ABOUT the lifecycle
    dimensions: [Status]
    measures: ["count(*)"]

  - name: VoidedInvoices
    source: SalesInvoice
    scope: void                   # a stage name selects the statuses classified with it
    measures: ["count(*)", "sum(total)"]
```

`scope` is `all` or one stage name, and requires the source to declare a `function: EntityStatus`
relation. A stage scope adds `WHERE <alias>."<STATUS FK>" IN (<the stage's seed ids>)` to the
generated query, ANDed onto any `filter:`.

**With no `scope`, a report counts the live rows only when all three hold:** it aggregates (has
`measures`, or is a balance report); its nomenclature is stage-classified; and neither its dimensions
nor its `filter` mention the status. The last condition matters - a breakdown **by** status keeps its
draft rows, and a hand-written status predicate stays authoritative rather than being combined with an
implicit one. Anything else counts every row, exactly as before.

::: warning Classify your statuses
When the nomenclature carries no `stage:` markers there is nothing to resolve, so **Generate reports a
warning** naming the report and its status relation - shown in the Intent Editor's notes strip and in
the Builder shell's publish panel, and returned as `warnings` from
`POST /services/ide/intent/generate`. That warning is the only signal the omission has: the report
still generates and the tile still renders a number. Treat it as a bug in the model.
:::

A nomenclature owned by **another model** (`uses:`) is seeded there, so its stages cannot be resolved
from this file; a `scope` over it is rejected at parse with a message pointing at an explicit
`filter:`.

### statement - financial statements and the cash-flow statement

`kind: statement` reads the same signed ledger as a balance report, but its rows are the FIXED lines
of a statutory form - a balance sheet, an income statement - where every line is a formula over the
chart of accounts and some lines are subtotals of others. The report has three columns, **Code**,
**Label** and **Amount**, and the same runtime From/To window as a balance report.

```yaml
reports:
  - name: BalanceSheet
    kind: statement
    source: JournalEntryItem
    date: journalEntry.entryDate
    debit: debit
    credit: credit
    account: account.code                     # the account CODE the lines select on
    filter: "journalEntry.status == 2"
    lines:
      - { code: A.I,  label: Fixed assets, accounts: "20*,21*", measure: closingNetDebit }
      - { code: A.II, label: Receivables,  accounts: "41*",     measure: closingNetDebit }
      - { code: A,    label: Total assets, sum: [A.I, A.II] }
      - { code: B.I,  label: Payables,     accounts: "40-49",   measure: closingNetCredit }
      - { code: B,    label: Net assets,   sum: [A], less: [B.I] }
```

A line either reads the ledger (`accounts` + `measure`) or is arithmetic over other lines
(`sum` adds, `less` subtracts, by `code`), never both. The `accounts` selector is comma-separated:
`20*` a prefix, `4110` one account, `60-69` a range of equally long code prefixes (so it takes `601`
and `6999` too). The `measure` is one of `opening`/`period`/`closing` x `Debit`/`Credit`/`NetDebit`/`NetCredit`;
the `Net` ones net each account's two sides before the line sums it, which is what files a both-type
settlement account as a receivable when it is in debit and a payable when it is in credit.

The line classification is generated as a `<REPORT>_LINES` database view next to the `.report`, so
the statement's structure is a named object other reports and tools can read.

**The cash-flow statement - `cashAccounts:`.** The direct-method cash-flow statement classifies cash
movements by their counter-side: receipts from customers are the credits to the receivable accounts
in entries that debit cash. Name the cash accounts and the statement switches to the cash basis:

```yaml
reports:
  - name: CashFlow
    kind: statement
    source: JournalEntryItem
    date: journalEntry.entryDate              # must go through the entry relation
    debit: debit
    credit: credit
    account: account.code
    cashAccounts: "50*"                       # the cash and bank accounts
    filter: "journalEntry.status == 2"
    lines:
      - { code: A.1, label: Receipts from customers, accounts: "41*", measure: periodCredit }
      - { code: A.2, label: Payments to suppliers,   accounts: "40*", measure: periodDebit }
      - { code: A,   label: Operating activities,    sum: [A.1], less: [A.2] }
      - { code: B.1, label: Purchases of equipment,  accounts: "20*", measure: periodDebit }
      - { code: B,   label: Investing activities,    less: [B.1] }
      - { code: C.1, label: Borrowings,              accounts: "15*", measure: periodCredit }
      - { code: C,   label: Financing activities,    sum: [C.1] }
      - { code: N,   label: Net cash flow,           sum: [A, B, C] }
```

On the cash basis a line's `accounts` are counter-accounts: `periodCredit` is the cash received from
them and `periodDebit` the cash paid to them. When an entry's cash covers only part of its counter
side, the cash is spread over it by amount (100 cash against 75 receivable and 25 sales gives the
customer 75 and sales 25). Over balanced entries, operating + investing + financing therefore equals
the change in the cash accounts' balance for the window. A transfer between two cash accounts is no
cash flow, and an entry that touches no cash account is not read. The per-entry cash totals are a
second generated view, `<REPORT>_CASH_TOTALS`.

::: tip Rules
Only the four `period*` measures apply on the cash basis (a cash flow is a movement within the
window), and `date` must be a `<relation>.<field>` path over the item's relation to its journal entry,
because the cash an entry moved is a fact about the entry.
:::

### ledger - the account analysis (account card)

`kind: ledger` lists the posted lines of ONE account in date order with a running balance - the
account card an accountant reconciles with. A balance report sums per account; a ledger shows what
makes up one account's figure.

```yaml
reports:
  - name: AccountAnalysis
    kind: ledger
    source: JournalEntryItem
    date: journalEntry.entryDate
    debit: debit
    credit: credit
    account: account                          # the RELATION to the account - chosen at runtime
    columns: [journalEntry.number, journalEntry.reason, Customer, note]
    correspondence: account.code              # optional: each line's counter-side accounts
    filter: "journalEntry.status == 2"
```

The report opens with an **Opening balance** row (everything before the From date), lists the lines
of the window ordered by date, entry and line - each with its own **Debit**, **Credit** and a
running **Balance** - and ends with a **Closing balance** row carrying the window's turnover. The
window is the balance report's, so opening + debit - credit = closing, the same figure a
`kind: balance` report shows for that account. Besides From/To the report takes an **account**
parameter (the account's id); until one is chosen it shows an empty card.

When the account entity declares `hierarchy:`, choosing a **group account** lists the lines of every
account below it - a generated `<REPORT>_ACCOUNT_TREE` database view walks the chart - so a group's
balance is the sum of its leaves'. The query pages in the database: a busy account loads one page at a
time, and every page carries the running balance of the whole window.

`columns` are the per-line columns shown between the date and the amounts: a field of the item, a
one-hop `relation.field`, or a to-one relation (shown by its label). `correspondence` lists, per line,
the accounts on the other side of its entry (`411, 453` for a compound entry).

::: tip Rules
`account` must be a to-one relation of the source, not one of its fields, and the source needs a
`primaryKey` (the running balance accumulates line by line in key order). A ledger takes no
`dimensions`, `measures`, `lines`, `cashAccounts`, `widget` or `chart` - its rows are the account's
lines.
:::

## widgets - custom dashboard tiles

```yaml
widgets:
  - { name: SystemHealth, kind: kpi,  url: /services/js/myapp/custom/health.js, icon: activity }
  - { name: SalesFunnel,  kind: page, url: /services/web/myapp/custom/funnel/index.html }
```

## seeds - initial data

```yaml
seeds:
  - name: statuses
    entity: OrderStatus
    rows:
      - { id: 1, name: DRAFT, stage: draft }  # what the status MEANS to the lifecycle
      - { id: 2, name: POSTED, stage: live }
  - name: cities
    entity: City
    rows:
      - { id: 1, name: Sofia, Country: 34 }   # FK by the relation's authored name (case-sensitive)
  - name: countries
    entity: Country
    file: data/countries.csv                  # large sets: developer-owned CSV in a subfolder
  - name: uoms-bg
    entity: UoM
    language: bg                              # translations for a multilingual entity (_LANG)
    rows:
      - { id: 1, name: "Килограм" }
```

Row keys must match a field or relation name exactly (case-sensitive).

A `date` is written `2026-11-02`, a `timestamp` `2026-11-02 10:30:00`, or `2026-11-02T10:30:00Z` for a
moment in UTC. Quotes make no difference, and the day does not move with the server's time zone. A value
that is not a valid date or timestamp for its field, such as `2026-02-30`, is refused by Generate with
the seed and the field.

### stage - what a status means to the lifecycle

A seed row of a **status nomenclature** (the target of a `function: EntityStatus` relation) should
classify itself with `stage`:

| Stage | Meaning |
| --- | --- |
| `draft` | Nobody has issued it yet - visible to its author, not yet economically real. |
| `live` | It counts: issued, sent, paid - anything in normal circulation. |
| `cancelled` | Withdrawn before it ever became live. |
| `void` | Deliberately retired while keeping its number (анулиране) - out of circulation by design. |

`stage` is **metadata, not data**: it never becomes a column, so the generated CSV and the imported
table are unchanged. It exists so that "the rows that count" is declared once, where the nomenclature
lives, instead of being re-derived as a magic-number predicate in every report and guard - see
[`scope`](#scope-which-lifecycle-rows-an-aggregate-counts) for what an aggregate counts, and
[superseding a retired target](#superseding-a-retired-target) for when a generated document stops
blocking its source.

A classified row must also carry its `id` (the stage classifies that id), the value must be one of the
four, and an entity that declares its own `stage` field cannot be classified this way - the collision
is reported rather than guessed at.

### Statuses by name, not by id

Everywhere the intent names a status - `transitions[].from` / `setStatus`, a relation's `init:`, a
`setRelationField` step's `value:`, `abortOn.status`, a check's `status` / `setStatus`,
`immutableWhen`, a `lifecycle` edge, a posting's `event.when`, a report's `filter:` - write the seeded **name** instead of
the number:

```yaml
transitions:
  - { name: VoidInvoice, forEntity: Invoice, from: [ISSUED, SENT], setStatus: VOIDED, when: "Paid == 0" }
reports:
  - { name: OverdueInvoices, source: Invoice, filter: "balance > 0 AND Status != VOIDED", measures: ["sum(total)"] }
```

Names are resolved to ids at parse time, so nothing downstream changes and numeric ids keep working.
Prefer names: **a status id is positional.** Inserting a status into the middle of a nomenclature
shifts every later id, and every guard authored against the old numbering keeps generating valid code
that now means a different status - nothing can tell, because the emitted constant is well-formed.
This is not hypothetical: it is how a red-storno posting guarded on the pre-insertion id stopped
matching the Void it was written for, leaving a general ledger holding a receivable for a document
that no longer existed.

An unknown name fails Generate with the known statuses listed. A name has no ordering, so
`Status >= ISSUED` is rejected - use a report `scope:` for "the rows that count". A status owned by
another model must still be referenced by its numeric id, since its seeds live in that model.

## notifications - email on change

```yaml
notifications:
  - name: welcomeMember
    event: { onCreate: Member }               # exactly one of onCreate/onUpdate/onDelete
    to: email                                 # a field, one-hop relation.field, or a literal
    subject: "Welcome"
    body: "Your membership is active."
```

Any notify block (a `notifications[]` entry, `schedules[].notify`, `transitions[].notify`, a
`serviceTask`'s `args.notify`) may add `html:`, the same message marked up, sent with `body` as one
`multipart/alternative`. `body` stays required and `html` may not be blank; the markup is sent as
written and every `{placeholder}` value is HTML-escaped. See
[glue › a styled message](/help/intent/glue#a-styled-message-html).

```yaml
    body: "Your membership is active."
    html: "<p>Your membership is <strong>active</strong>.</p>"
```

A shared header and footer are declared once: a top-level `mailLayouts:` list of `{ name, html, body }`
layouts, each part carrying `{content}` exactly once, picked by a block's `layout: <name>` or the
model's `mailLayout:` default (`layout: none` opts out). The block's `html` / `body` fill the slots and
the layout's own placeholders resolve as the block's. See
[glue › one look for every mail](/help/intent/glue#one-look-for-every-mail-maillayouts).

```yaml
mailLayout: standard
mailLayouts:
  - name: standard
    html: '<div class="header">Acme</div>{content}<div class="footer">Acme Ltd</div>'
    body: "{content}\n\n-- Acme"
```

### A line that depends on the record - `{#if}`

A `subject:`, `body:` or `html:` of any notify block may keep or leave out a sentence with
`{#if <condition>}...{/if}`, so a message that depends on what happened needs no hand-written Java and
no field that exists only to carry a sentence to the mail:

```yaml
    subject: "Request {number}{#if urgent} (urgent){/if}"
    body: |
      Your request {number} was declined.
      {#if declineReason}Reason: {declineReason}{/if}
      {#if Status == APPROVED}It is on its way.{/if}
```

- The condition is a **path** a placeholder of the block could read (a field, a to-one, `relation.field`,
  `record.<field>` inside a `forEach`, `escalation.<field>`), which holds when its value is set - not
  empty, and `true` for a boolean - or **one comparison** `<Property> ==|!= <literal>` over the
  record's own property, exactly as an `event.when` takes it, a status by its seeded name.
- A block alone on its line takes the line with it when it is left out, so no empty line is left
  where the sentence was.
- Blocks do not nest and there is no `else`: write `{#if Status == X}` and `{#if Status != X}`. An
  unclosed block, a nested one, another directive, or a condition that does not resolve fails
  Generate.
- An empty value - a field without a value, a relation that is not set - prints as nothing, never
  `null`, in every part of the message.
- A translation of the text in the model catalog may move a block but must copy its condition exactly
  as authored.

## schedules - cron

Per matching row, `notify` and/or `generate`, or a hand-written [`delegate`](#delegate-a-clock-for-hand-written-code):

```yaml
schedules:
  - name: monthlyTimesheets
    cron: "0 0 1 1 * ?"
    entity: Employee                          # SOURCE - local, or cross-model via `model:`
    where:
      - { field: status, op: eq, value: ACTIVE }
    generate:
      to: EmployeeTimesheet                   # cross-model target via `uses:` alias
      map: { Employee: id }
      defaults: { Period: now }
```

The source may live in another model via `model: <uses alias>` (generate action only; a `forEach` collection may carry its own `model:` too) - see [glue › cross-model source](/help/intent/glue#cross-model-source-model).

A `where` value is a literal or a **moment**: `CURRENT_DATE` / `CURRENT_TIMESTAMP` (`NOW`), optionally
offset by a single signed ISO-8601 duration resolved against the clock of the run that fires - which is
what makes a staleness sweep expressible. Exactly one offset on one token, and the token's shape must
match the queried field's (a `date` takes `CURRENT_DATE` and a date-only amount, a `timestamp` takes
`CURRENT_TIMESTAMP` and any); a mismatch, a second offset, a non-ISO offset or a non-temporal field is
an authoring error rather than a query that never matches. See
[glue › a where value relative to now](/help/intent/glue#a-where-value-relative-to-now-the-staleness-sweep).

```yaml
schedules:
  - name: stuckProvisioning
    cron: "0 */5 * * * ?"
    entity: TenantApplication
    where:
      - { field: provisioningStatus, op: eq, value: Provisioning }
      - { field: changedAt,          op: lt, value: "CURRENT_TIMESTAMP-PT30M" }
    notify: { to: ops@example.com, subject: "Application {id} has been provisioning for over 30 minutes" }
```

### children - which rows, and a refused child (`where` / `onRefused: skip`)

A scheduled `generate` can fan out `children` (one per matching row of a `forEach: { entity, match }`
collection, or one per working day). Two keys on a children entry decide which rows become children
and what one refused child costs:

```yaml
    generate:
      to: ProjectTimesheet
      unique: [Project, period]
      map: { Project: id }
      defaults: { period: now }
      children:
        - to: EmployeeTimesheet
          parent: ProjectTimesheet
          forEach: { entity: EmployeeProjectAssignment, model: projects, match: { Project: id } }
          where:
            - { field: Employee.active, op: eq, value: true }   # the employees model's employee; an inactive one gets no timesheet
          map: { Employee: Employee }
          onRefused: skip            # a timesheet its repository refuses is left out, not the month
          children:
            - to: EmployeeDayAllocation
              parent: EmployeeTimesheet
              forEach: { days: workingDays }
              dayField: day
              defaults: { hours: 8 }
              onRefused: skip        # a day the allocation refuses (before the hire date, over 24 h) is left out
```

- **`where:`** is the `schedules[].where` triple list (same operators, same `CURRENT_DATE` /
  `CURRENT_TIMESTAMP` moments), over the collection row's own fields or through ONE to-one relation
  (`Employee.active`). It is pushed into the query that selects the rows, so a row that does not
  qualify is never loaded; a hop selects the related rows with the same conditions and keeps the
  collection rows whose foreign key points at one of them (an empty foreign key never qualifies). A
  cross-model collection (`forEach.model:`) works too: its fields and relations come from the owner's
  `.model`, and a hop target the owner carries as a projection of a third model is queried through
  that model's own generated repository (`gen.<employees>.data.employee.EmployeeRepository`) - every
  field checked against its owner at Generate, never a job that cannot run. A status name on a field
  of a collection of this model resolves to its seed id, as in `schedules[].where`; through a hop or
  on a cross-model collection give the id. A `days` child takes no `where:`.
- **`onRefused: skip`** is per children entry. The generated job writes each source row in one
  `UnitOfWork`; with `skip`, each child of that entry is written in a **nested** unit on a database
  savepoint. A child the target's generated repository refuses with a `ValidationException` (a
  capacity guard, a required value, a status-gated check, a calculated action) is rolled back to the
  savepoint - its row, the rows written beneath it, the document number it drew and the events those
  writes recorded - logged at WARN with the schedule, the child, the collection row's key and the
  source row's key, and left out. The parent and its other children are still created. Any other
  exception still rolls the whole source row back, as before.
- A refused child takes its own children with it, unless their entry declares `onRefused: skip`
  itself; then each of them is skipped on its own.
- **Totals follow the created children only.** A document total recalculated on a line's save is
  undone with the skipped line, and a `rollups:` recompute never sees a child that was rolled back.
- On a database without savepoints the refused child fails the whole source row.
- Without `where:` and `onRefused`, a children entry generates exactly as before.

See [glue › schedules](/help/intent/glue#schedules) for the rest of the schedule block.

### delegate - a clock for hand-written code

Work on a clock that is neither a message nor a record - a sweep that reads another system and writes
what it found, a poll - keeps its clock in the model and its logic in a hand-written class:

```yaml
schedules:
  - name: reviewStateSweep
    cron: "@config:REVIEW_SWEEP_CRON"            # read from the configuration when the job is registered
    entity: PurchaseRequest
    where:
      - { field: status, op: eq, value: WAITING }
    delegate: custom.requests.ReviewStateSweep   # called once per matching row
  - name: exchangeRatePoll
    cron: "0 0 6 * * ?"
    delegate: custom.rates.ExchangeRatePoll      # no entity: called once per firing
```

- The class is a client-Java `@Component`. With an `entity` it implements
  `java.util.function.Consumer` of the row (a `Consumer<PurchaseRequestEntity>`, or `Consumer<Object>`
  as scaffolded), and the generated `gen/events/<module>/<Schedule>Job.java` hands it every row the
  `where:` selects - local or cross-model through `model:`. Without an `entity` it implements
  `Runnable` and is called once per firing.
- The job takes the class through its constructor, so it is named fully qualified. When the class is
  under `custom.` and the project does not have it, Generate scaffolds a stub there once and never
  overwrites it.
- A row the class throws on is logged with the row's key and the tick goes on with the next row; the
  tick logs how many rows were handled and how many failed. No transaction is opened around a call:
  writes that must commit together go in one `UnitOfWork.call(...)`, and the entity is written through
  its generated repository.
- `delegate` is the schedule's whole action: combined with `notify`, `generate` or `escalate` it is
  refused, and so is a `where:` without an `entity:`.

**A cron read from the configuration.** The `cron` of any schedule may be `"@config:KEY"`, as a notify
recipient may: the job reads the key with `Configurations.get` when it is registered (on publish and on
start), so a deployment sets `REVIEW_SWEEP_CRON=0 */5 * * * ?` as an environment variable or a
configuration value. The value is handed to the Quartz scheduler as written, so it is a Quartz
expression (seconds first, `?` in the day field that carries no schedule). An unset key logs an ERROR
naming it and the job is not scheduled; an empty key is refused at Generate.

## integrations - outbound HTTP

```yaml
integrations:
  - { name: pushNewMember, event: { onCreate: Member }, method: POST, url: "https://api.example.com/members" }
```

An optional `payload:` replaces the raw record with the envelope the receiver's contract actually
specifies. Values are a literal, a direct field, a one-hop `relation.field`, `@config:KEY`, or one of the
four context tokens `{uuid}` / `{now}` / `{tenant}` / `{user}`; interpolated text, nested values,
multi-hop paths and unknown tokens are parse errors, and a payload needs a method that carries a body.
See [Declarative glue › payload](/help/intent/glue#payload-the-declared-envelope).

```yaml
integrations:
  - name: announceMember
    event: { onCreate: Member }
    method: POST
    url: "@config:ANNOUNCE_URL"
    payload:
      type: "member.registered"
      version: 1
      messageId: "{uuid}"
      tenantId: "{tenant}"
      email: email
      country: country.name
      registeredAt: "{now}"
```

## inbound - arrivals from outside

Exactly one arrival per entry: an HTTP `path`, or a `source` naming exactly one of `queue` / `topic` /
`folder`. All three deserialise the JSON into `create:` and save it through the entity's repository; a
`folder` is polled (hence the mandatory `cron`), and every read file leaves the drop folder. See
[Declarative glue](/help/intent/glue#inbound-arrivals-from-outside).

```yaml
inbound:
  - { name: leadHook,  path: /webhooks/lead, create: Lead }
  - { name: leadQueue, source: { queue: leads.inbound }, create: Lead }
  - { name: leadFeed,  source: { topic: crm.leads }, create: Lead }
  - { name: leadDrop,  source: { folder: /data/inbox/leads, cron: "0 */5 * * * ?" }, create: Lead }
  # a contract with a system outside this deployment - never tenant-scoped
  - { name: leadFeedExternal, source: { queue: "global:codbex.leads" }, create: Lead }
```

A `queue` / `topic` name is scoped to the tenant on the broker unless it is prefixed `global:`, which
resolves it to the bare name for every tenant and every deployment bound to it - see
[global destinations](/help/develop/message-listeners#global-destinations-a-contract-with-another-system).

### accept and map - when the payload is an envelope

The shape above only works when the sender's JSON already **is** the entity, field for field. A real
arrival contract is an envelope, and these two optional keys read it. Both work on all three arrivals -
what the payload looks like has nothing to do with what it travelled on - and omitting them keeps the
behaviour above exactly.

```yaml
inbound:
  - name: userAssignments
    source: { queue: "global:codbex.user-assignment-requests" }
    accept: { type: user.assignment.requested, version: 1 }   # anything else: warn and ignore
    create: TenantUserAssignment
    map:
      messageId: messageId                                     # entity field <- envelope key
      email:     email
      tenant:      { lookup: Tenant,         by: tenantId, from: tenantId }   # business key -> FK
      role:        { lookup: AssignmentRole, by: name,     from: role }
```

| Key | Means |
| --- | --- |
| `accept: { <envelopeKey>: <value>, ... }` | Gate on the declared keys. A message that does not match is **acknowledged and ignored** with a warning - never failed, since failing it would only have it redelivered and a sender rolling out a new version must not fill this receiver's error queue. A webhook answers **202**; a record in a drop file is skipped and the file still counts as processed. |
| `map: { <field>: <envelopeKey> }` | Fill an entity field or relation from an envelope key. A key the map does not name is not the record's business. |
| `map: { <relation>: { lookup, by, from } }` | Resolve a **business key to a relation**: read `<envelopeKey>` (`from`), find the `lookup` entity whose `by` field matches, store its id. |
| `map: { <oneToMany>: { from, max?, map } }` | Fill the rows of a one-to-many relation from an **envelope array** - see [collections](#collections-an-envelope-array-onto-composition-children) below. |

Rules worth knowing:

- **`by:` must be unique.** It names a `unique: true` field of the looked-up entity (or its primary
  key), because a lookup that could match several rows would silently pick one - so a non-unique `by`
  fails at Generate rather than in production. It must be a string or integer field.
- **A lookup that matches nothing rejects the arrival**, with a log naming the value it could not
  resolve - never a stored record with a null relation. A webhook answers 400; a drop file moves to
  `failed/` whole, so it can be re-dropped rather than half-ingested.
- **Everything still saves through the entity's repository**, so validations, translations and the
  create event fire exactly as for any other write.
- Do not map the primary key - it is generated on insert. Give the arrival's own identifier a field of
  its own and declare `unique: true` on it, which is also what makes a redelivery refuse itself.
- A lookup reads an entity declared in the **same** model; a cross-model lookup is not supported yet.

### collections - an envelope array onto composition children

A `map:` key that names a **one-to-many** relation of `create:` takes a collection, which turns an
array in the envelope into child rows saved with the record. See
[Declarative glue](/help/intent/glue#when-the-envelope-carries-a-list) for the walkthrough.

```yaml
map:
  orderNumber: orderNumber
  lines:                                             # PurchaseOrder.lines -> PurchaseOrderLine
    from: lines                                      # the envelope key holding the array
    max: 100
    map:
      quantity: qty                                  # child field <- element key
      product:  { lookup: Product, by: sku, from: sku }
  tags: { from: tags, map: { label: "." } }          # "." is the element itself
```

| Key | Means |
| --- | --- |
| `from` | The envelope key holding the array. Required, and never `"."`. |
| `map` | The element map: each child field or to-one relation, filled from an **element key**, from `"."` (the element itself, for an array of bare values), or from a lookup `{ lookup, by, from }` whose `from` is an element key or `"."`. Required. |
| `max` | Optional. A whole number from 1 to 10000; more elements reject the arrival. |

Rules worth knowing:

- **The target is a composition child** of `create:`, declared in the same model, and each child
  relation takes at most one collection.
- **One bad element rejects the whole arrival**, the way a failed lookup does: the key is not an array,
  an element is null or of the wrong shape, there are more than `max`, an element lacks a key a lookup
  reads, or a lookup matches no single row. Nothing is stored; a webhook answers 400 and a drop file
  moves to `failed/`.
- **The record and its children are saved in one unit of work**, and the create events fire after it
  commits, so one arrival starts one process that already sees every child. The change history and
  document numbering stay outside the unit, and a drop file saves one unit per record.
- An absent or empty array means no children. Elements are kept as sent; a child `unique:` is what
  refuses a duplicate.
- The element map cannot fill the child's primary key or its back-reference to the record, and an
  element cannot hold a collection of its own.

Generate refuses a collection that cannot work, with one of these messages. `<p>` stands for
`inbound [<name>] map [<key>]`, `<E>` for the entity of `create:` and `<C>` for the child:

| Message | When |
| --- | --- |
| `<p> is not a field, a to-one or a one-to-many relation of [<E>]` | the key names nothing on `<E>` (the one-to-many part appears only when `<E>` has one) |
| `<p> declares both lookup and map - a value is either a lookup or a collection` | one value carries both |
| `<p> is a one-to-many relation of [<E>] - it is filled by a collection { from, map }, not by an envelope key or a lookup` | a one-to-many is given a key or a lookup |
| `<p> is not a one-to-many relation of [<E>] - a collection { from, map } fills the rows of a one-to-many relation` | a collection is given to anything else |
| `<p> must be an envelope key or a lookup { lookup, by, from }, not a list - an envelope array is mapped by a collection { from, map } on a one-to-many relation` | the value is a YAML list |
| `<p> declares unknown key [<k>] - a collection names from, map and max` | a key other than `from`, `map`, `max` |
| `<p> has no from - the envelope key holding the array` | `from` is missing |
| `<p> reads its array from [.] - a collection's from names an envelope key` | `from: "."` |
| `<p> max [<v>] must be a whole number from 1 to 10000` | `max` out of range or not whole |
| `<p> fills [<C>], which must be an entity declared in this model (cross-model collections are not supported)` | a cross-model child |
| `<p> fills unknown entity [<C>]` | the child is not declared |
| `<p> fills [<C>], which is not a composition child of [<E>]; an arrival creates only rows it owns` | the child is not a composition child of `<E>` |
| `<p> fills [<C>] a second time - one collection per child relation` | two collections fill one child |
| `<p> has no map - the element map filling each [<C>] row` | `map` is missing or empty |
| `<p> element [<k>] is not a field or a to-one relation of [<C>]` | an element key names nothing on `<C>` |
| `<p> element [<k>] fills the primary key of [<C>], which is generated on insert` | the element map names the child's key |
| `<p> element [<k>] fills the composition back-reference, which is filled from the saved [<E>]` | the element map names the back-reference |
| `<p> element [<k>] is a nested collection - nested collections are not supported in this revision` | a collection inside the element map |
| `<p> element [<k>] must be an element key, [.] or a lookup { lookup, by, from }` | any other element value |
| `<p> mixes [.] with named element keys - an element is either a value or an object` | `"."` beside named keys |
| `<p> element [<k>] has no value - name the element key it is filled from, or [.] for the element itself` | an element key with no value |

A lookup inside the element map is held to the same rules as any other lookup. Delivered in
[eclipse-dirigible/dirigible#7594](https://github.com/eclipse-dirigible/dirigible/pull/7594)
(issue [#7593](https://github.com/eclipse-dirigible/dirigible/issues/7593)).

## imports - a file uploaded into rows

An uploaded file - CSV with locale rules, MT940 or camt.053 - read into rows of `into:`, generated as
`gen/events/<module>/<Name>Import.java`: an upload endpoint gated by the entity's write role, and an
`importFile(fileName, bytes)` method a job calls. A file is imported whole or not at all (400 for an
unreadable value, 409 for a repeated `duplicateKey`), every attempt is recorded in the entity's
`<TABLE>_IMPORTS` ledger, and `<Name>Import.Hook` beans run after the commit. See
[Declarative glue](/help/intent/glue#imports-a-file-uploaded-into-rows) for the statement vocabulary and the rules.

```yaml
imports:
  - name: bankCsv
    into: StatementLine
    format: csv                       # csv | mt940 | camt053
    encoding: windows-1251
    csv: { separator: ";", decimal: ",", grouping: ".", dateFormat: dd.MM.yyyy, skipLines: 1 }
    map: { statementId: _file, lineNumber: _line, bookedOn: Дата, amount: Сума, details: Основание }
    duplicateKey: [statementId, lineNumber]
  - name: swift
    into: StatementLine
    format: mt940
    map: { statementId: statementId, lineNumber: lineNumber, bookedOn: valueDate, amount: amount, details: details }
    duplicateKey: [statementId, lineNumber]
```

## outbound - departures to another system

The mirror of `inbound`: on an event of the same axis, emit a message. `to:` names **exactly one** of
`queue` / `topic` - both or neither fails at Generate. `payload:` is the same declared envelope
`integrations` takes; without it the body is the record's own JSON. The publish happens after the write
is persisted and is **not** transactional with it - a failure is logged and the write stands, and there
is no outbox, exactly-once delivery or ordering guarantee. See
[Declarative glue](/help/intent/glue#outbound-departures-to-another-system).

```yaml
outbound:
  - { name: publishOrder, event: { onCreate: Order }, to: { queue: "codbex.orders" } }
  - name: announceActivation
    event: { onStepCompleted: { process: OrderApproval, step: activate }, when: "channel != internal" }
    to: { topic: "codbex.order-activations" }
    payload:
      type: "order.activated"
      messageId: "{uuid}"
      tenantId: "{tenant}"
      reference: number
  # a contract with a system outside this deployment - never tenant-scoped
  - { name: publishOrderExternal, event: { onCreate: Order }, to: { topic: "global:codbex.orders" } }
```

The same `global:` prefix applies to a departure: without it the destination is scoped to the tenant
that raised the event, which is right for a channel the application owns and wrong for one that is a
contract with someone else - see
[global destinations](/help/develop/message-listeners#global-destinations-a-contract-with-another-system).

## permissions - roles and access gates

```yaml
permissions:
  - { role: Librarian, description: Runs the desk, can: [Member:read, Member:write, Loan:create] }
  - { role: Member,    can: [Book:read] }
```

Each entry declares one role - emitted into `<intent>.roles`, which the platform's role
synchronizer picks up - and the resources that role may act on.

The `can: [Resource:action]` tokens are **what the generated application enforces**. A resource a
token names is gated by the roles declared here; a resource no token names keeps the platform's
convention gates (`<project>.<perspective>.<Entity>ReadOnly` / `<Entity>FullAccess`), which stay
declared and grantable, so partial coverage is fine. To add a role to a resource and keep its
convention roles, see [`additive`](#adding-a-role-beside-the-convention-roles-additive).

| action | gate it grants |
| --- | --- |
| `read`, `view`, `list` | read |
| `write`, `create`, `update`, `edit`, `delete`, `manage` | write, **and read with it** |
| `*`, `all` | both |
| anything else (`approve`, `start`, ...) | none - reported as a Generate advisory |

Rules worth knowing before you author a block:

- **A grant is an allow-list.** If no role may write a resource a token names, nothing may: the
  write gate names a role that is never declared. Read-only grants mean read-only.
- **A write grant carries the read gate**, because a caller who may change a record has to be able
  to load it first.
- **A composition child inherits its master's grants** when it carries none of its own. A
  document's line items must be reachable to exactly the roles the document is.
- **A business action has no generated URL behind it.** `Loan:approve` maps to no read/write gate,
  so Generate names it as an advisory rather than dropping it silently; enforce it in the process
  that owns the step, or in a hand-written constraint under `custom/`.
- **A resource the intent does not declare is a Generate issue** - it would gate nothing, which is
  a typo far more often than an intention. `Resource` may be an entity or a report for a
  gate-bearing token, and a process or a form for a business action.
- **A token that is not a `Resource:action` pair is refused at parse.** There is nothing to bind it
  to and no reading of it that could be right.

### Adding a role beside the convention roles (`additive`)

A `can:` token replaces the convention roles of the resource it names. That is not what you want
when an application gives its people one role on a resource whose convention roles must keep
working, because integration clients hold them. Mark the entry `additive: true`, and its role is
**added** to the gates of every resource it names while the convention roles stay in place:

```yaml
permissions:
  - { role: Employee, description: Self-service, can: [LeaveType:read, PublicHoliday:read], additive: true }
```

| gate of `LeaveType` | roles that pass it |
| --- | --- |
| read | `<project>.LeaveType.LeaveTypeReadOnly`, `<project>.LeaveType.LeaveTypeFullAccess`, `Employee`, then the roles the project's `.settings` appends |
| write | `<project>.LeaveType.LeaveTypeFullAccess`, then the roles the project's `.settings` appends |

`Employee` is the only role the intent authors here, so it is the only one `<intent>.roles` gains
and the only one offered beside `Owner` and `User` in
[Settings -> Users](/help/setup/tenant-users#roles-on-offer). The convention roles stay declared,
without the `assignable` mark, and stay grantable to integration clients.

::: tip Do not re-declare a convention role to keep it
Listing `<project>.LeaveType.LeaveTypeReadOnly` under `permissions:` next to your own role produces
the same gates, but it makes the convention role a role the intent authors - and every authored role
is offered to a tenant's people. Use `additive: true` on your own role instead.
:::

An additive entry never removes anything:

- **A write token (`:write`, `:*`) adds the role to the write gate and the read gate.** A `:read`
  token grants no write. The convention roles stay on both gates.
- **Beside a non-additive entry on the same resource**, that entry's roles replace the convention
  roles as they always do, and the additive role joins them.
- **Beside an `exclusive: true` entry of another role** (which keeps the roles the project's
  `.settings` appends off the resources it names), those roles stay off and the additive role is
  added.
- **One entry cannot be both `additive` and `exclusive`** - it is refused at parse. Split the tokens
  into two entries of the role.
- **A composition child takes its master's additive roles**, beside its own convention roles.
- **A report keeps its convention read role** (`<project>.Report.<Report>ReadOnly`) beside the added
  one. **An export has no convention role**, so there `additive` changes nothing: the export is
  gated by the roles that name it.
- **The `.access` constraints carry the same read gate**, convention roles included.

An intent that does not use the key generates exactly what it generated before. `additive` is
available from Eclipse Dirigible 15.33.0.

### Roles a tenant's Owner can give

Every role the intent authors is a role for the application's people. `<intent>.roles` marks each
`permissions:` role, and each role the project's `.settings` appends (`access.extraRoles` /
`access.extraRolesReadOnly`), with `"assignable": true`:

```json
[
  { "name": "Librarian", "description": "Runs the desk", "assignable": true },
  { "name": "Member", "assignable": true }
]
```

So on a multi-tenant deployment a tenant's Owner can give a person `Librarian` in
[Settings -> Users](/help/setup/tenant-users#roles-on-offer), on its own, without `User`. The
convention roles (`<Entity>ReadOnly` / `<Entity>FullAccess`) carry no mark: they stay grantable to
integration clients, and an application with many entities still offers its Owner a short list.

### The URL constraints (`.access`)

The gates above are enforced by the generated controllers. The paths the templates publish - the
controller subtrees, the generated pages, the report pages - are additionally gated by an
`<intent>.access` artefact, which is **opt-in** through the project's `.settings`:

```json
{
  "access": { "generate": true }
}
```

It carries one constraint set per covered resource, with the resource's read roles and HTTP method
`*`: the artefact decides whether a caller may reach the endpoint or the page at all, while the
read-versus-write split stays in the controller, where the operation semantics live. (The method
stays `*` deliberately - the generated controllers read through `POST .../search` and
`POST .../count`, so a "POST means write" split would lock a read-only role out of every list.)
It lives in `.settings` rather than in the intent because the paths belong to the templates that
project's own generation recipes name.

::: warning A hand-authored `.access` at the project root is deleted by the next Generate
`.access` is an intent-owned extension, so the generation pass scrubs any root-level one it did not
write. Hand-written constraints - a custom action's URL, a non-CRUD gate - belong under `custom/`,
which the scrub never touches.
:::

## tools - what the application offers to assistants

An AI assistant (Claude, or any client of the Model Context Protocol) connects to a published
application at `/services/mcp/<project>` and works with it through **tools**: named operations, each
with a description the assistant's model reads to decide when to call it. `tools:` declares the ones
the application offers. Nothing is offered without it, so an application exposes a short list of
task-shaped tools instead of its whole generated API.

[Tools for AI assistants](/help/develop/assistant-tools) walks through a sample application with
tools and the `@Tool` annotation behind them; [Connecting an AI assistant](/help/operate/assistants)
is how a tenant turns access on and an assistant connects.

```yaml
entities:
  - name: Customer
    fields:
      - { name: id,        type: integer, primaryKey: true, generated: true }
      - { name: name,      type: string, required: true }
      - { name: city,      type: string }
      - { name: taxNumber, type: string, tools: false }
    relations:
      - { name: country, kind: manyToOne, to: Country }

reports:
  - { name: CustomersByCity, source: Customer, dimensions: [city], measures: ["count(*)"] }

tools:
  - name: customer
    description: Reads one customer by its id.
    read: Customer
  - name: find_customers
    title: Find customers
    description: Finds customers by their city, their country or a part of their name.
    search: Customer
    by: [city, country]
    text: [name]
    fields: [name, city, country]
  - name: customers_by_city
    description: How many customers each city has.
    report: CustomersByCity
  - name: top_customers
    description: The customers worth a call this week.
    endpoint: custom.tools.TopCustomers
    roles: [Sales]
```

| Key | Meaning |
| --- | --- |
| `name` | required. Lower snake case (`find_customers`), at most 64 characters, unique in the intent |
| `title` | what a person reads for the tool where their assistant lists it or asks to use it - a few words, in the language of the application's people; absent, the `name` written as words |
| `description` | required. What the tool answers and when to use it, written for the model that chooses it |
| `read` | an entity of this intent: the tool answers one record by its `id` |
| `search` | an entity of this intent: the tool answers a page of its records |
| `aggregate` | an entity of this intent: the tool answers its records counted, summed and averaged, grouped by what the call chooses. See [aggregate](#aggregate-counts-sums-and-averages-by-what-the-call-chooses) |
| `report` | a report of this intent: the tool answers its rows, the report's parameters as arguments |
| `endpoint` | a class under `custom.` that answers the tool, scaffolded once |
| `roles` | on an `endpoint` - the roles one of which a caller holds, each declared in [`permissions`](#permissions-roles-and-access-gates); absent, the class's own `@Roles` alone decides |
| `create`, `update`, `action` | the tool proposes a change its person confirms in the application. See [tools that propose a change](#create-update-action-tools-that-propose-a-change) |
| `by` | on a `search`: fields and to-one relations a caller may narrow by, each an optional exact-match argument |
| `text` | on a `search`: `string` / `text` fields the `query` argument is looked for in, whatever its case |
| `fields` | on a `read` or a `search`: the fields and to-one relations a record is answered with beside its `id`, which is always answered. Absent, every one not kept out of tools. On a `create` and an `update`: required, what the tool may write |

A tool declares exactly one of `read`, `search`, `aggregate`, `report`, `endpoint`, `create`, `update` and `action`.

**What is generated.** A `read` and a `search` become read operations of the entity's own generated
controller (`.../<Entity>Controller/tools/<name>/{id}` and `.../tools/<name>`), a `report` tool one of
the report's controller. Each answers a typed result, so the assistant is told the shape of the
answer, and a list is answered as `{ "items": [...] }`. Arguments and result properties carry the
generated property names (`City`, `Country`). A search and a report answer 50 rows unless the caller
asks for more (`limit`, 200 at most) and take an `offset` for the next page.

**Relations by name.** A `read` and a `search` answer a to-one relation as the id of the record it
points at and, next to it, that record's label: `Customer: 1` with `CustomerLabel: "Northwind Traders"`.
It is the label the relation's picker shows, in the caller's language when the target is
[`multilingual`](#multilingual-translated-master-data), and nothing is declared for it. The
label is empty for a person who may not read the target or see the field it is labelled by. A target
whose label is `tools: false` has no label in any tool, and neither has a `subset` relation. For a
target of another model, generate that model again first when it keeps its label out of tools.

**Who may use a tool.** A tool that reads is governed by the read permission of what it reads: the roles of the
entity's or the report's read gate (see [`permissions`](#permissions-roles-and-access-gates)). A
person without them is neither shown the tool in the list nor answered when calling it by name, and
a [`visibleTo`](#visibleto-role-scoped-fields) field is withheld inside a tool as it is in
the REST API. There is no permission token for a tool.

**A tool never changes data.** `read`, `search`, `aggregate` and `report` read. `create`, `update`
and `action` propose a change that waits until its person confirms it in the application: see
[tools that propose a change](#create-update-action-tools-that-propose-a-change).

**`title`.** The assistant shows a person the tools it may use and asks before it uses one. `title` is
what the person reads there, in one language, as written. Without it the title is the tool's name
written as words: `find_customers` reads "Find customers". At the endpoint of every application the
title is followed by the project, "Find customers (shop)", so two applications' tools of one title are
told apart. The name a tool is called by is unchanged.

**`endpoint`.** The class is scaffolded once under `custom/` as a controller with one read
operation carrying the tool's name, title and description, and is yours from then on: declare its
arguments as query parameters and answer a record.
Use it when the answer needs logic the model does not express. One tool per class.

**`roles` on an `endpoint`.** The other kinds are offered to who may read, or write, what they are
over. An endpoint tool reads nothing the intent declares, so it names its own roles: `roles: [Sales]`
is scaffolded as `@Roles({"Sales"})` on the class's operation, and only a person holding one of the
roles is listed the tool and answered by it. Each role is declared in `permissions`. Without `roles`
the scaffold carries no `@Roles`: every person signed in to the tenant is offered the tool and may
call it, and Generate says so in a warning on every run until the tool has roles, in the intent or
on the class. The application is generated all the same.

::: warning The assistant is shown what the class says
Generate never rewrites a class under `custom/`, and the Model Context Protocol endpoint lists a tool
from the `@Tool` annotation of the code. So a `name`, a `title` or a `description` changed only in
the intent does not reach an assistant. Generate tells you when the two differ: a warning names the
tool, the class and both texts (or says that the class declares no title, or no tool of that name). Change the
`@Tool` in the class to match.

Who may call the tool is the class's too: the `@Roles` of the operation, or of the class when the
operation has none, is the one check behind both the tool list and the call. `roles` changed only in
the intent admit nobody new and refuse nobody: Generate warns, naming the tool, the class and both
lists (or that the class carries no `@Roles`). Change the `@Roles` in the class to match. Roles the
class keeps in constants are not compared.
:::

Refused at parse: a missing or duplicate `name`, a name outside the pattern, an empty `title`, a
missing `description`, none or more than one of the kinds, an unknown entity or report, an entity of
another model or an extension entity, `by` / `text` outside a `search`, `fields` on a report or an
endpoint tool, an unknown member, a `text` member that is not a `string` or `text` field, a subset
relation in `by`, an `endpoint` outside `custom.`, `roles` on a tool that is not an `endpoint`, an
empty `roles`, a role listed twice or one `permissions` does not declare, and what the tools that
propose a change refuse (below).

### aggregate - counts, sums and averages by what the call chooses

A question about many records at once ("revenue by month for the last year", "orders by customer")
is answered by an `aggregate` tool in one call. The database counts the records of the entity and
sums and averages the declared measures, and the call chooses what they are grouped by among the
declared dimensions. Use it instead of a `search` when the answer is a number over many records,
and instead of a `report` when the grouping is the caller's choice.

```yaml
tools:
  - name: sales_analysis
    description: Counts invoices and sums their totals by month, customer or city, to answer questions about revenue.
    aggregate: Invoice
    dimensions: [issuedOn, customer, city]
    measures: ["sum(total)", "avg(total)"]
    date: issuedOn
```

| Key | Meaning |
| --- | --- |
| `dimensions` | required. The members of the entity a call may group by: a `date` / `timestamp` field (by period), a to-one relation (a group per target, named by its label, or by its id for a caller who may not read the target), or a `string` / `integer` / `long` / `boolean` / `uuid` / `month` / `week` field (a group per value) |
| `measures` | `sum(<field>)` and `avg(<field>)` over a numeric field of the entity. The number of records in a group is always answered, so `count(*)` is not declared |
| `date` | the `date` / `timestamp` field the `from` and `to` arguments narrow the records by. Without it the tool has no window |
| `minGroup` | the fewest records a group is answered with. Absent, the deployment's `DIRIGIBLE_MCP_AGGREGATE_MIN_GROUP_SIZE` (5) |
| `scope` | on an entity with a lifecycle status: the stage whose records count (`draft`, `live`, `cancelled`, `void`, `all`). Absent, `live`, as for a [report](#scope-which-lifecycle-rows-an-aggregate-counts) |

**The arguments of a call.**

| Argument | Meaning |
| --- | --- |
| `groupBy`, `thenBy` | a dimension each, by its generated property name (`IssuedOn`, `Customer`, `City`). Neither: one group of every record |
| `period` | `DAY`, `WEEK`, `MONTH`, `QUARTER` or `YEAR` for a date dimension, `MONTH` when absent. A week is the ISO week, from Monday. Present only when a dimension is a date |
| `from`, `to` | the first and the last day of the window (`2026-01-01`), both included. Present only with `date` |
| `measure` | one of the measures (`SumTotal`, `AvgTotal`): only that one is computed and the groups are ordered by it, the largest first. Absent, every measure the caller may read |
| `limit` | the number of groups, 100 when absent, `DIRIGIBLE_MCP_AGGREGATE_MAX_GROUPS` (500) at most |

**The answer** is `{ "groups": [...], "smallGroupsLeftOut": false, "moreGroups": false }`. A group
carries the dimensions it was grouped by, `Count` and the measures:

```json
{ "groups": [ { "IssuedOn": "2025-12", "Count": 42, "SumTotal": 18250.00, "AvgTotal": 434.52 },
              { "IssuedOn": "2026-01", "Count": 37, "SumTotal": 16010.50, "AvgTotal": 432.72 } ],
  "smallGroupsLeftOut": false, "moreGroups": false }
```

A period is named `2026-03-14`, `2026-W11`, `2026-03`, `2026-Q1` or `2026`, and groups by a period
come in the order of time. Other groups come the largest first. A to-one relation is grouped by
the record it points at, so two customers of one name are two groups, each named by the customer's
label (in the caller's language for a multilingual entity). A caller who may read the invoices and not
the customers gets the same groups, each with the customer's id in place of the name.

**A small group is not answered.** A group of fewer records than the minimum is left out of the
answer, so a number cannot be read as one person's value, and `smallGroupsLeftOut` says that it
happened. The answer carries no total and no "others" row that includes them. `minGroup: 1`
answers every group: use it only for data that is about nobody.

**The minimum also holds for the values a measure is computed from.** `sum` and `avg` skip the
records without a value, so a group of five sales of which one has a margin would sum one sale. In
an answered group, a `sum` or an `avg` that fewer records than the minimum have a value for is
therefore not answered: it is absent, as where no record has a value, and the group is ordered last
when the groups are ordered by that measure. The group and its `Count` are still answered. The
total without a dimension follows the same rule.

::: warning The minimum bounds one answer
It does not stop a caller from comparing two answers: two windows, or the total with its breakdown
(the total minus the answered groups is what the left-out ones hold). A tool over data about people
declares few dimensions, none finer than the question needs, and keeps the default minimum or a
larger one.
:::

**Who may use it.** The read permission of the entity, as for a `search`. A call that groups by,
narrows by or asks for a measure over a [`visibleTo`](#visibleto-role-scoped-fields) field the
caller's roles may not see is refused. Without a `measure` argument, the measures the caller may not
see are left empty. A field or a relation with `tools: false` cannot be a dimension, a measure or
the `date`.

**Lifecycle.** On an entity with a lifecycle status only the records of the `live` stage are
counted, so drafts and cancelled documents are not revenue. `scope:` names another stage or `all`.
A call that groups by the status itself counts every status. When no seed row of the status
nomenclature carries a `stage:`, every status is counted and Generate warns.

**A timestamp's day.** A `timestamp` is grouped by the day of the stored value, and the window's
`from` and `to` are the same days, so a record counted in a day's group is in every window that
includes that day. The day is the server's, UTC in the shipped images, not the caller's.

Refused at parse: no `dimensions`, an unknown or repeated dimension, a `decimal` or `text` field,
the primary key, a subset or a collection relation, a relation to another model, a `relation.field`
path, a measure that is not `sum(...)` or `avg(...)` of a numeric field, `count(*)`, a repeated
measure, a `date` that is not a date or a timestamp, `minGroup` under 1, an unknown `scope` or one on
an entity without a lifecycle, a member kept out of tools, and `dimensions`, `measures`, `date`,
`minGroup` or `scope` on another kind of tool.

Not offered: a report as the source (a report keeps its `report` tool, which applies no minimum),
`min` / `max` and distinct counts, more than two dimensions in one call.

### create, update, action - tools that propose a change

A tool never changes data. A `create`, an `update` and an `action` tool **propose** a change: the
call is stored as a proposal for the person the assistant works for, and that person reads it on
the **Proposals** page of the application and confirms or dismisses it there. Only the confirmation
writes.

```yaml
entities:
  - name: Ticket
    history: true
    fields:
      - { name: id,          type: integer, primaryKey: true, generated: true }
      - { name: subject,     type: string, required: true }
      - { name: note,        type: text }
      - { name: priority,    type: integer }
      - { name: closeReason, type: string, readOnly: true }
    relations:
      - { name: Status, kind: manyToOne, to: TicketStatus, function: EntityStatus, init: 1 }

transitions:
  - name: CloseTicket
    forEntity: Ticket
    from: [1]
    setStatus: 2
    prompt:
      - { field: closeReason, required: true }

tools:
  - name: open_ticket
    description: Proposes a new ticket with its subject, a note and a priority.
    create: Ticket
    fields: [subject, note, priority]
  - name: change_ticket
    description: Proposes another note or priority for a ticket.
    update: Ticket
    fields: [note, priority]
  - name: close_ticket
    description: Proposes to close a ticket, with the reason.
    action: CloseTicket
```

| Key | Meaning |
| --- | --- |
| `create` | an entity of this intent: the tool proposes one new record with values for its `fields` |
| `update` | an entity of this intent: the tool proposes new values for some of its `fields` on the record with the given `id`. A field the call leaves out keeps its value |
| `action` | a transition of this intent: the tool proposes that transition of the record with the given `id`, with the transition's [`prompt`](#asking-for-input-prompt) fields as arguments |
| `fields` | on a `create` and an `update`: required. Every field and to-one relation the tool may carry a value for |

**Why a proposal.** The text an assistant's model reads is not all written by its person: a record,
an e-mail or a document it was asked to summarise may carry somebody else's instructions. A tool
call is therefore no evidence that the person wants the change, so no call commits one, and the
confirmation is the person's own action in the application, never an answer given to the assistant.

**What a call does.** It checks that the person may make the change now (the roles below), that
every argument is one the tool declares and that the record exists, then stores the arguments and
answers `proposalId`, `status: proposed`, `expiresAt` and a `reviewUrl` the assistant can hand to
its person. An argument the tool does not declare is refused, not dropped. The assistant is told,
in front of the tool's description, that the tool proposes and does not change.

**What the confirmation does.** It makes the same REST call the form makes, as the person, with the
roles they hold at that moment: validations, checks, events, numbering, a transition's guards and
its `prompt` rules all apply. A change the application refuses then (a role taken away, a record
that moved to another status, a failed check) is answered with the application's own refusal and
nothing is written. A [warning to confirm](#checks-severity-warn-warn-and-confirm-instead-of-refuse) is asked of
the person on the page, as on the form. On an entity with [`history: true`](#history-the-shadow-change-trail)
the change is recorded under the person with `Source` `ASSIST`, and the History card marks it
**Assistant**.

**A proposal is written in full or not at all.** `fields` may list a
[`visibleTo`](#visibleto-role-scoped-fields) field. A proposal that carries a value for it and is
confirmed by a person holding none of the field's roles is refused as a whole with a 409 that names
the field by its label (`messageKey` `checks.fieldProposalNotAllowed`, with `field` set): nothing
of the proposal is written and it keeps waiting. A value the proposal leaves out is not a write, so
the same person's proposal without it is confirmed, and a person holding one of the roles confirms
the whole proposal. A person who may not write the entity at all is answered 403, as before.

::: tip Applications generated earlier
The refusal is in the generated controller. An application with a `visibleTo` field in the `fields`
of a `create` or an `update` tool has it from its next Generate and publish.
:::

**Who may use a tool that proposes.** Who may make the change by hand: the entity's write roles for
a `create` and an `update`, the transition's roles for an `action` (see
[`permissions`](#permissions-roles-and-access-gates)).

**What is generated.** A `create` becomes `POST .../<Entity>Controller/tools/<name>`, an `update`
`PUT .../tools/<name>/{id}` and an `action` `POST .../<Transition>Transition/tools/<name>/{id}`,
each over the controller's own create, update or transition. No tool call ever runs them: they are
called by the confirmation.

Refused at parse: a `create` or an `update` without `fields`; in `fields`, the primary key, a
calculated, numbered, stamped or otherwise computed member, a `readOnly` one, one with a `function`
the application writes, the lifecycle status, a subset relation, a member with `tools: false`, and
on an `update` a member that is fixed once the record is created; an entity of another model, an
extension entity, a `systemWritten` entity, one that holds files or snapshots, and for an `update`
an `immutable` one; an `action` that is not a transition (an on-demand action, a create-from).

Not offered: deleting a record, a record together with its lines in one proposal, editing a
proposal before confirming it, and a change without its person's confirmation.

### Keeping a field out of every tool - `tools: false`

A field or a to-one relation that must never leave the application through an assistant (a tax
number, a birth date, a salary) is declared `tools: false`:

```yaml
fields:
  - { name: taxNumber, type: string, tools: false }
```

It is then in no tool's result and in no schema an assistant is shown, whatever a tool lists, and
no tool proposes a value for it. It cannot be named in `by`, `text` or `fields`, and a report that
reads it (as a dimension, a measure, a filter or a parameter) cannot be offered as a tool. The
application's own pages and REST API are unchanged by it. The primary key cannot be kept out.

## Print, tests and the shell (generated automatically)

Every document (header-items) master also gets a standard `<Entity>.print` template (the Print
button renders PDF via the document-template engine, per-language via CMS folders - see
[Printing and documents](/help/intent/printing)), a `<name>.test` UI-test manifest, and its
perspective in the generated SPA + the shared application shell (dashboard, Inbox, Documents,
Reports, Settings including Region & Language).

## Planned - recognised but not yet implemented

- Other reserved `function` values for upcoming templates are recognised but rejected with a
  clear "not yet available" message. (`function: Calendar` is now first-class - the role alias
  for `view: calendar`.)
- **Bridge fields on a generated `manyToMany` link** - the materialized link entity carries only its
  key and the two FKs; a link with data of its own is authored as an explicit intermediate entity.
- **Cross-model status names and stage scopes** - a status nomenclature owned by another model is
  seeded there, so neither its `stage:` classification nor its names can be resolved from the
  referencing intent; both are rejected with the numeric-id fallback named.
- **Declarative glue actions beyond the current set**: event-driven `generateDocument` (produce a PDF
  on an event). Today's implemented glue: triggers,
  decision/form resolvers, notifications, schedules (notify + generate), integrations, ~~process-step
  events~~ (landed: `onStepReached` / `onStepCompleted` on a notification, an integration or a
  departure), inbound arrivals (webhook, and - landed - ~~message/file events~~ queue/topic and
  polled-folder sources), ~~publish a message on an event~~ (landed: `outbound`), rollups,
  settlements, expansions, generates, transitions, postings, numbering (the
  `number:{stampOn:issue}` stamp delegate).
- ~~Cross-model schedule source~~ - landed: a schedule's `entity` (and a `forEach` collection) may
  live in another model via `model: <uses alias>` (generate action only).
- ~~`generates` completion hook~~ - landed: `sourceStatus` flips the source's status after the
  target is created.
- ~~Embedded calendar panel for a dependent composition child~~ - landed: a calendar-view
  composition child renders as an embedded calendar in its master's detail pane (a `scope:`
  relation filters and prefills by the parent).
- ~~Owner-based user-task assignment~~ - landed: `assignee: personal` routes a task to the record
  owner.
- ~~Resolver-path task assignment~~ - landed: `assignee: { path, fallback }` routes a task to the
  person a to-one relation walk off the trigger record names, resolved at task entry.
