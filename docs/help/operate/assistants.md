---
title: Connecting an AI assistant
description: Turn assistant access on for a tenant, connect an AI assistant to one application or to every application over the Model Context Protocol, and decide what leaves the deployment.
---

# Connecting an AI assistant

An AI assistant that speaks the [Model Context Protocol](https://modelcontextprotocol.io) (MCP) can
work with the applications of a tenant on a person's behalf: it uses what the applications offer as
**tools**, with that person's roles. A tool reads, or it proposes a change the person confirms in
the application. The developer decides which tools an application offers (see
[Tools for AI assistants](/help/develop/assistant-tools)); this page is for the people who run the
deployment and administer a tenant:

1. [turn assistant access on](#turn-assistant-access-on) for the tenant,
2. [connect an assistant](#connect-an-assistant) to the address of one application or of every
   application,
3. [watch the connections and the calls](#connections-calls-and-limits),
4. know [how a change an assistant proposes is made](#changes-an-assistant-proposes),
5. and before all of it, [decide what may leave the deployment](#what-leaves-the-deployment).

## Turn assistant access on

Assistant access is decided per tenant and is **off** until somebody turns it on. While it is off,
both addresses below answer 404 to every sign-in, as if there were no endpoint, and the assistant
sign-in is not offered.

1. Open the application shell, `/services/web/application/` (or the Settings of a generated
   application), as the tenant's `Owner`, an `ADMINISTRATOR` or an `OPERATOR`.
2. Go to **Settings > Assistants**.
3. Switch **Assistants may use the applications of this tenant** on.
4. Optionally fill **Only for these roles**: a person then needs one of these roles to connect an
   assistant and at every call. Empty means everybody signed in to the tenant.

A person the roles leave out is answered 403, with an error the assistant can explain. The switch
records who changed it and when.

The page saves through `PUT /services/security/mcp/access` with `{ "enabled": true, "roles": [...] }`,
which a script of an owner, an administrator or an operator may call too. A request without `roles`
keeps the roles the tenant is limited to, so turning the switch alone never changes who is admitted.
An explicit list replaces them, and `"roles": []` lifts the limit.

**Turning access off ends every connection** of an assistant in the tenant: the next call of each is
refused, and turning access on again does not bring them back - each person connects again.

::: tip Upgrading from 15.51.0
In 15.51.0 every signed-in person reached the address of an application that offered tools. From 16.0
the addresses answer 404 until a tenant turns assistant access on, so after an upgrade an owner, an
administrator or an operator turns it on in Settings > Assistants.
:::

## Connect an assistant

An assistant connects to one of two addresses of the deployment:

| Address | What the assistant gets |
| --- | --- |
| `https://<host>/services/mcp/<project>` | the tools of one application, by the names its developer declared |
| `https://<host>/services/mcp` | the tools of every published application in one connection, each named `<project>__<name>` |

Prefer the address of one application when the assistant is meant for one task: it sees fewer tools
and chooses better among them. With subdomain tenants the host is the tenant's own
(`https://<tenant>.<host>/...`).

In the assistant, add a custom connector or a remote MCP server and give it the address. How that is
done is the assistant's own feature; the deployment needs nothing else from it.

### Sign in with the deployment's own login

Set

```bash
DIRIGIBLE_MCP_OAUTH_ENABLED=true
```

and an assistant needs the address alone. The deployment then answers as the OAuth authorization
server of its MCP addresses: the assistant discovers it from the address, sends the person's browser
to the deployment's own sign-in (whatever login profile the deployment runs - `basic`, Keycloak,
Cognito, ...), and the person is asked on a consent page:

- which assistant asks, by the name it gives and the host its description was read from,
- which application, or every application, and in which tenant,
- with a warning when the assistant says it runs on the person's own computer, which cannot be checked.

**Allow** gives the assistant an access token for that one address. The person's password never
reaches the assistant. What the connection may do is decided at every call:

- it acts with the roles the person holds **at the call**, not at the consent, and never with the
  platform's own roles `ADMINISTRATOR`, `DEVELOPER` and `OPERATOR`;
- on an OpenID Connect profile (Keycloak, Cognito) the roles are the ones the platform last saw when
  the person used it in the browser. Once that is older than `DIRIGIBLE_MCP_OAUTH_ROLES_MAX_AGE_HOURS`
  (24), the calls are refused and the assistant is asked for a new sign-in;
- an access token is accepted for `DIRIGIBLE_MCP_OAUTH_ACCESS_TOKEN_MINUTES` (60) and renewed by the
  assistant for up to `DIRIGIBLE_MCP_OAUTH_REFRESH_TOKEN_DAYS` (30) after its last renewal;
- a token opens only the address it was issued for: a token for one application does not open
  another application or the address of every application, and the other way round.

Requirements on the assistant: it identifies itself with a client ID metadata document (an `https`
address publishing its name and redirect addresses), uses PKCE, and is a public client. The deployment
offers no dynamic client registration. To read that document the deployment makes one outgoing
request to the assistant's address: `https` only, never to an address inside its own network, 64 KB at
most and ten seconds for the exchange.

Behind a proxy that terminates TLS, set `SERVER_FORWARD_HEADERS_STRATEGY=framework`, so the
addresses the deployment announces are the ones the browser and the assistant use.

Under `TOKEN_GROUPS` one address serves every tenant, and the connection belongs to
the tenant the person has selected when they allow it. A person with several tenants who has selected
none is sent to the tenant picker, which continues to the home page, so the request is lost: they select the
tenant and start the connection from the assistant again.

### Without the assistant sign-in

With `DIRIGIBLE_MCP_OAUTH_ENABLED` off (the default), the addresses accept what the deployment's login
accepts already: a bearer token of its identity provider (Keycloak, Cognito) or, on the `basic`
profile, a user name and password. Use it for an assistant that lets you set the `Authorization`
header, and for testing (see [Try a tool without an assistant](/help/develop/assistant-tools#try-a-tool-without-an-assistant)).
The assistant then holds a credential of the person, so prefer a token the identity provider issued
for this use over a password, and never give it the credentials of a person holding `ADMINISTRATOR` or
`DEVELOPER`: on this path those roles pass every role check.

## Connections, calls and limits

**Settings > Assistants** shows each person, once the assistant sign-in is on and access admits them,
**Your assistants**: the assistants they connected through the sign-in, the application, when they connected and when it was last used, and **End** to
disconnect one. The tenant's owner, administrators and operators also see:

- **Connections in this tenant** - everybody's connections, each with **End**;
- **Record of calls** - every tool call made in the tenant, the newest first, filtered by person and
  application;
- the limits in force.

**The record of calls** holds, for every call: when, the person, how they signed in (assistant
connection, access token, password, session), the assistant and its connection for a sign-in through
the assistant, the application and the tool, the outcome (answered, failed, unknown tool, too many
calls, result too large, and for a [proposal](#changes-an-assistant-proposes) proposed, confirmed,
dismissed, refused, expired, outcome not known), the size of the result and the duration. **It never holds what the call
asked or what it answered.** A call that cannot be recorded has its result withheld. Records are kept
`DIRIGIBLE_MCP_CALL_RECORD_RETENTION_DAYS` (90) days, and are deleted with the tenant and when a
person is forgotten.

**Limits** keep an assistant in a loop from flooding the applications:

| Variable | Default | Meaning |
| --- | --- | --- |
| `DIRIGIBLE_MCP_CALLS_PER_PERSON_PER_MINUTE` | `60` | tool calls one person may make in one tenant within a minute, all their assistants together |
| `DIRIGIBLE_MCP_CALLS_PER_TENANT_PER_MINUTE` | `600` | tool calls all the people of one tenant may make within a minute |
| `DIRIGIBLE_MCP_MAX_RESULT_BYTES` | `262144` | the largest result handed to an assistant, in bytes; a larger one is withheld and the assistant is told to ask for less |

Zero or less means no limit. A call over a limit is refused with a sentence the assistant can pass on,
in the person's language. Each instance counts its own calls, so behind a load balancer the limits
apply per instance.

A call of a tool that does not exist counts against the same limits, and over a limit it is refused
like any other call. Refused calls are not counted and do not fill the record of calls: it takes at
most one "too many calls" row of a person a minute, however many calls were refused in that minute.

**Grouped numbers.** A tool that counts, sums and averages records
([`aggregate`](/help/intent/dsl-reference#aggregate-counts-sums-and-averages-by-what-the-call-chooses))
has two limits of its own:

| Variable | Default | Meaning |
| --- | --- | --- |
| `DIRIGIBLE_MCP_AGGREGATE_MIN_GROUP_SIZE` | `5` | the fewest records a group is answered with, so a number cannot be read as one person's value. A smaller group is left out and the answer says so. An application may set another minimum for one tool |
| `DIRIGIBLE_MCP_AGGREGATE_MAX_GROUPS` | `500` | the most groups one call is answered with |

## Changes an assistant proposes

An application may offer tools that change data. Such a tool **never changes anything**: its call
is stored as a proposal for the person the assistant works for, and only that person makes the
change, by confirming it in the application.

1. The assistant calls the tool. The deployment checks that the person may make the change now,
   stores the values and answers that a proposal waits, with a link.
2. The person opens **Proposals** in the application shell (it appears in the navigation while a
   proposal waits) or follows the link. The page shows the application, the tool, the assistant and
   every value the proposal would write, for an existing record beside what it holds now.
3. **Confirm** makes the change as the person, with the roles they hold at that moment and by every
   rule of the application. **Dismiss** discards the proposal.

A text an assistant reads may carry instructions that are not its person's, which is why a call
commits nothing. Tell the people of the tenant to read the values before they confirm.

What the deployment guarantees:

- no tool reads, confirms, changes or withdraws a proposal, and the access token of an assistant
  connected through the sign-in opens only the MCP addresses, so an assistant cannot confirm;
- a proposal is shown to and decided by its person alone, also for an administrator;
- the confirmation is a request of the person's signed-in browser session to the deployment itself;
  a request another site makes with that session is refused;
- a proposal is confirmed exactly as it was stored, once. It cannot be edited;
- a change the person may no longer make (a role taken away, a record that moved on, a failed
  check) is refused at the confirmation with the application's own message, and the proposal keeps
  waiting;
- a proposal is written in full or not at all: one that carries a value for a field the person
  may not write (a [`visibleTo`](/help/intent/dsl-reference#visibleto-role-scoped-fields) field of a
  generated application) is refused as a whole with a message naming the field, and keeps waiting;
- a confirmation that was started is never run a second time, also when it was interrupted (see
  [below](#an-interrupted-confirmation));
- a proposal that is not confirmed within `DIRIGIBLE_MCP_PROPOSAL_EXPIRY_HOURS` (72) hours is
  removed, and so is every waiting proposal when its connection is ended, when assistant access is
  turned off, when the tenant is removed and when its person is forgotten.

::: warning A person's own password is not confined
Only the assistant sign-in confines an assistant to tools. An assistant that was given a person's
password or a bearer token of the identity provider ([Without the assistant sign-in](#without-the-assistant-sign-in))
holds everything that person may do, the application's REST API and the confirmation included.
Use the sign-in for assistants that run outside your control.
:::

### An interrupted confirmation

A confirmation can be cut off after the application was asked to make the change: the instance was
stopped, the connection to a database was lost, the application failed. The change may have been
made or not, and confirming again could make it twice. Such a proposal therefore cannot be confirmed
again. It stays on the **Proposals** page, marked **Outcome not known**, with the time it was
confirmed. The person checks in the application whether the change was made and dismisses the
proposal; if the change is missing, they ask the assistant to propose it again. A confirmation that
is still running looks the same to a second window until it ends.

A proposal left this way is removed `DIRIGIBLE_MCP_PROPOSAL_EXPIRY_HOURS` hours after it was
confirmed.

**In the record of calls** a proposal is six outcomes, each with the proposal's number: proposed,
confirmed, dismissed, refused (at the confirmation), expired and outcome not known (the confirmation
was interrupted, or the application failed). The values are not recorded. A proposal that is
refused again and again adds at most one "refused" row a minute. Where
an entity keeps a change history, a confirmed change is recorded under the person and marked as
proposed by an assistant.

| Variable | Default | Meaning |
| --- | --- | --- |
| `DIRIGIBLE_MCP_PROPOSAL_EXPIRY_HOURS` | `72` | how long a proposal waits for its person, one hour at least |
| `DIRIGIBLE_MCP_PROPOSALS_MAX_PENDING_PER_PERSON` | `20` | proposals that may wait for one person in one tenant; a further call is refused until they decide some |
| `DIRIGIBLE_MCP_PROPOSAL_MAX_BYTES` | `65536` | the largest proposal, in bytes |

## What leaves the deployment

An assistant is a program outside the deployment, usually backed by a language model its vendor runs.
Whatever the deployment hands to the assistant is then under the assistant's and its vendor's terms,
not the deployment's. Decide on that before you turn access on.

**What leaves, to the assistant:**

- the list of tools the person may use: their names, their titles, their descriptions and the schemas of their
  arguments and answers, which name the fields and carry the descriptions the developer wrote;
- the answer of every call the assistant makes: the records, rows and values the tool returns for
  that person.

**What does not leave:**

- anything no tool answers. An application offers nothing until its developer declares tools, and a
  tool reads or proposes, it never changes data;
- a field or a relation declared `tools: false` in the intent, and a field the person's role may not
  read;
- a group of fewer records than the minimum, from a tool that answers grouped numbers: it is left
  out of the answer, so a count or a sum is not one person's value;
- the person's password, when the assistant connects through the sign-in. The assistant holds tokens
  for one address; the deployment stores only their hashes;
- the record of calls. It stays in the deployment and holds no content.

**What the deployment fetches:** the client ID metadata document of an assistant connecting through the
sign-in, from the address the assistant gives. Nothing else is called: the MCP addresses answer the
assistant and send nothing to a model themselves.

**How to decide:**

- **Which applications.** Leave access off in a tenant whose applications hold data that must not go
  to an assistant's vendor. Access is all or nothing per tenant; within it, an application offers only
  the tools its developer declared.
- **Who.** Limit access to the roles whose holders may hand data to an assistant (**Only for these
  roles**). Every person still sees only what their roles allow.
- **Which fields.** Ask the developers to keep personal and internal data out of the tools
  (`tools: false`, a narrower `fields:` list, a hand-written tool answering less) - see
  [Tools for AI assistants](/help/develop/assistant-tools).
- **Which assistants.** The consent page shows where an assistant identifies itself from. Agree with
  the people of the tenant which assistants, and which of their vendors' terms, are acceptable for the
  data, and check the record of calls for others.
- **How long.** Shorten `DIRIGIBLE_MCP_OAUTH_REFRESH_TOKEN_DAYS` to make people sign in again more
  often, and end connections that are no longer needed. Turning access off ends all of them.

## Settings reference

| Variable | Default | Meaning |
| --- | --- | --- |
| `DIRIGIBLE_MCP_OAUTH_ENABLED` | `false` | the deployment answers as the authorization server of its MCP addresses, so an assistant connects by the address alone |
| `DIRIGIBLE_MCP_OAUTH_ACCESS_TOKEN_MINUTES` | `60` | how long an access token issued to an assistant is accepted |
| `DIRIGIBLE_MCP_OAUTH_REFRESH_TOKEN_DAYS` | `30` | how long an assistant may renew its access without the person signing in again, from its last renewal |
| `DIRIGIBLE_MCP_OAUTH_ROLES_MAX_AGE_HOURS` | `24` | on an OpenID Connect profile, how old the roles last seen for a person may be before a connection asks for a new sign-in |
| `DIRIGIBLE_MCP_CALLS_PER_PERSON_PER_MINUTE` | `60` | see [limits](#connections-calls-and-limits) |
| `DIRIGIBLE_MCP_CALLS_PER_TENANT_PER_MINUTE` | `600` | see [limits](#connections-calls-and-limits) |
| `DIRIGIBLE_MCP_MAX_RESULT_BYTES` | `262144` | see [limits](#connections-calls-and-limits) |
| `DIRIGIBLE_MCP_AGGREGATE_MIN_GROUP_SIZE` | `5` | see [limits](#connections-calls-and-limits) |
| `DIRIGIBLE_MCP_AGGREGATE_MAX_GROUPS` | `500` | see [limits](#connections-calls-and-limits) |
| `DIRIGIBLE_MCP_PROPOSAL_EXPIRY_HOURS` | `72` | see [proposals](#changes-an-assistant-proposes) |
| `DIRIGIBLE_MCP_PROPOSALS_MAX_PENDING_PER_PERSON` | `20` | see [proposals](#changes-an-assistant-proposes) |
| `DIRIGIBLE_MCP_PROPOSAL_MAX_BYTES` | `65536` | see [proposals](#changes-an-assistant-proposes) |
| `DIRIGIBLE_MCP_CALL_RECORD_RETENTION_DAYS` | `90` | how many days the record of calls is kept |

The switch and the roles of a tenant are not variables: they are set in Settings > Assistants and
kept in the deployment's system database.

The protocol revisions answered are `2026-07-28`, `2025-11-25` and `2025-06-18`. The addresses answer
JSON and open no stream.
