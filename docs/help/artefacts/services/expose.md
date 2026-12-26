---
title: Expose
description: Restrict which files of a project the web endpoint serves. web.json file.
---

# Expose

The `web.json` file of a project limits which of its files the web endpoint serves under `/services/web/<project>/...` and `/public/web/<project>/...`.

- **File.** `<project>/web.json`, directly in the project's folder. A file of that name deeper in the project is not the project's `web.json` and is ignored.
- **Synchronizer.** `ExposesSynchronizer`.
- **Engine.** `engine-web`.
- **URL.** `/services/web/<project>/<path>`, `/public/web/<project>/<path>`.

## File format

```json
{
    "exposes": [
        "ui/",
        "assets/"
    ]
}
```

| Field | Purpose |
| --- | --- |
| `exposes[]` | Paths relative to the project root that the web endpoint serves. A leading `/` is optional; nested paths such as `ui/public/` are allowed. |

With the file above, `myproject/ui/index.html` is served at `/services/web/myproject/ui/index.html`, and a path outside `ui/` and `assets/` answers `403` with `Requested resource is not exposed.`. A path ending in `/` serves that folder's `index.html`.

Each entry matches as a prefix of the path: `ui` also matches `uikit/` and `ui.html`. End an entry with `/` to match the folder only.

A project without a `web.json`, or with one whose `exposes` list is missing or empty, is served whole, except for its server-side files (see below).

The restriction takes effect on the synchronization that follows a publish. It is stored with the project's artefact, so it holds across restarts and on every instance that shares the database.

## A web.json that cannot be read

A `web.json` that is not valid JSON, whose `exposes` is not a list, or that is empty, refuses the whole project:

- every path of the project answers `403` with `Nothing of this project is served, because its web.json cannot be read.`;
- the [Problems](/help/ide/views/problems) view lists the file with the parser's message;
- the artefact counts as failed in the `artefacts` component of `/actuator/health`.

Fix the file and publish the project to serve it again. A `web.json` that was readable before and is broken by an edit is treated the same way: the paths it listed before are not kept.

## Server-side files

Whatever `exposes` lists, the web endpoint never serves the files the server runs or generates from. They answer `403` with `Requested resource is not web content.`:

- sources and compiled code: `.java`, `.class`, `.jar`, `.ts`, `.command`, `.sh`;
- authoring models and generation records: `.intent`, `.model`, `.edm`, `.form`, `.report`, `.gen`, `.glue`, `.settings`;
- runtime artefacts: `.job`, `.listener`, `.websocket`, `.camel`, `.bpmn`, `.roles`, `.access`, `.table`, `.view`, `.schema`, `.csvim`, `.datasource`, `.extension`, `.extensionpoint`, `.migration`, `.print`, `.odata`.

::: warning
`.js` and `.mjs` files are served: the endpoint cannot tell browser scripts from server-side ones. Data files (`.csv`, `.json`, `.sql`, `.xml`, `.properties`) are served too. Keep them out of the listed paths, or out of the project, when its readers must not see them.
:::

## Authentication

`/services/web/...` requires a signed-in user. `/public/web/...` does not require a sign-in; which of its paths a request without a user may read is decided by [`*.access`](/help/artefacts/security/access) rules. The `exposes` list applies to both.
