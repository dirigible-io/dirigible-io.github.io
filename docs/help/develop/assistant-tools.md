---
title: Tools for AI assistants
description: Make an application assistant-ready - declare the tools an AI assistant may call over the Model Context Protocol, in an intent or with @Tool on a controller method.
---

# Tools for AI assistants

An AI assistant connected to a deployment through the [Model Context Protocol](https://modelcontextprotocol.io)
(MCP) works with an application through **tools**: named read operations, each with a description the
assistant's model reads to decide when to call it. An application offers no tool until its developer
declares one, so what an assistant can reach is a short list you chose, not the whole REST API.

There are two ways to declare a tool, and both end as the same thing:

- in an intent application, a [`tools:`](/help/intent/dsl-reference#tools-what-the-application-offers-to-assistants)
  list - Generate writes the operations for you;
- in Java, `@Tool` on a `@Get` method of a [`@Controller`](/help/develop/rest-apis).

This page is for the developer. Turning assistant access on for a tenant and connecting an assistant
is the administrator's part: see [Connecting an AI assistant](/help/operate/assistants).

## What a tool is

A tool is a read operation of a controller - a method carrying `@Get` and `@Tool`. When an assistant
calls the tool, the platform makes the REST call of that operation inside the server, as the person
the assistant acts for:

- the operation's `@Roles` and the project's `.access` constraints apply unchanged, and the answer is
  the one the same REST call gives that person;
- the list of tools is the caller's own: a tool whose roles or constraints the person does not pass is
  not listed, and calling it by name is refused;
- the tools follow a publish the moment the controllers do. Nothing is registered or generated beside
  the controller.

A tool only reads. An operation that changes data is not offered.

## In an intent: `tools:`

The sample application below declares five tools over customers and their tickets:

```yaml
entities:
  - name: Customer
    fields:
      - { name: id,    type: integer, primaryKey: true, generated: true }
      - { name: name,  type: string, required: true, length: 80 }
      - { name: city,  type: string, length: 80 }
      - { name: email, type: string, length: 120, tools: false }
  - name: Ticket
    fields:
      - { name: id,           type: integer, primaryKey: true, generated: true }
      - { name: subject,      type: string, required: true, length: 200 }
      - { name: priority,     type: string, length: 10 }
      - { name: openedOn,     type: date }
      - { name: internalNote, type: string, length: 500, tools: false }
    relations:
      - { name: customer, kind: manyToOne, to: Customer }
      - { name: status,   kind: manyToOne, to: TicketStatus }

reports:
  - { name: TicketsByStatus, source: Ticket, dimensions: [status], measures: ["count(*)"] }

tools:
  - name: ticket
    description: Reads one ticket by its id - its subject, priority, status, customer and the day it was opened.
    read: Ticket
  - name: find_tickets
    description: Finds tickets by their status or their customer, or by a word of their subject.
    search: Ticket
    by: [status, customer]
    text: [subject]
    fields: [subject, priority, status, customer, openedOn]
  - name: find_customers
    description: Finds customers by their city or a part of their name, to learn the id a ticket search needs.
    search: Customer
    by: [city]
    text: [name]
  - name: tickets_by_status
    description: How many tickets each status holds.
    report: TicketsByStatus
  - name: oldest_open_tickets
    description: The tickets that are still open, the longest waiting first.
    endpoint: custom.helpdesk.OldestOpenTickets
```

A `read`, a `search` and a `report` tool become operations of the entity's or the report's generated
controller, governed by the read permission of what they read. A fifth kind, `aggregate` (not in the
sample), answers analytic questions over an entity without a report per question:

```yaml
tools:
  - name: ticket_numbers
    description: Counts tickets by the month they were opened, by status, customer or priority.
    aggregate: Ticket
    dimensions: [openedOn, status, customer, priority]
    date: openedOn
```

An assistant asked "how many tickets were opened each month this year?" calls it once with
`groupBy: OpenedOn`, `from: 2026-01-01`, and the database does the counting. A group of fewer than
five records is not answered, so a number is never one person's. The arguments, the measures and
the minimum are under
[`aggregate`](/help/intent/dsl-reference#aggregate-counts-sums-and-averages-by-what-the-call-chooses). An `endpoint` tool is a class under
`custom/` that Generate scaffolds once and never rewrites - the `@Tool` of that class, described
below, is what an assistant is shown. `tools: false` keeps a field or a to-one relation out of every
tool, while the application's pages and REST API keep it. The keys, what is generated and what is
refused are in the DSL reference, under
[`tools`](/help/intent/dsl-reference#tools-what-the-application-offers-to-assistants) and
[`tools: false`](/help/intent/dsl-reference#keeping-a-field-out-of-every-tool-tools-false).

## In Java: `@Tool`

`org.eclipse.dirigible.sdk.mcp.Tool` opts one controller operation in:

```java
package custom.helpdesk;

import java.time.LocalDate;
import java.util.List;

import org.eclipse.dirigible.components.data.store.java.repository.Criteria;
import org.eclipse.dirigible.sdk.http.Controller;
import org.eclipse.dirigible.sdk.http.Get;
import org.eclipse.dirigible.sdk.http.QueryParam;
import org.eclipse.dirigible.sdk.mcp.Tool;
import org.eclipse.dirigible.sdk.platform.Documentation;
import org.eclipse.dirigible.sdk.security.Roles;

import gen.helpdesk.data.ticket.TicketEntity;
import gen.helpdesk.data.ticket.TicketRepository;

@Controller
public class OldestOpenTickets {

    private static final int CLOSED = 3;

    private final TicketRepository tickets;

    public OldestOpenTickets(TicketRepository tickets) {
        this.tickets = tickets;
    }

    @Get
    @Roles("SupportAgent")
    @Tool(name = "oldest_open_tickets", value = "The tickets that are still open, the longest waiting first.")
    public Result run(@QueryParam("limit") @Documentation("How many tickets to answer, 20 at most") Integer limit) {
        int count = limit == null || limit < 1 || limit > 20 ? 20 : limit;
        List<Waiting> waiting = tickets.findAll(Criteria.create().ne("Status", CLOSED).orderByAsc("OpenedOn"), count, 0)
                                       .stream()
                                       .map(t -> new Waiting(t.Id, t.Subject, t.Priority, t.OpenedOn, t.Customer))
                                       .toList();
        return new Result(waiting);
    }

    public record Result(@Documentation("The open tickets, the longest waiting first") List<Waiting> items) {
    }

    public record Waiting(Integer id, String subject, String priority, LocalDate openedOn, Integer customer) {
    }
}
```

- **The description** (`value`) is what the assistant chooses the tool by. Write it for a reader who
  knows nothing else about the application: what the tool answers and when to call it.
- **The name** (`name`) is 1 to 64 characters of letters, digits, `_` and `-`, unique in the project.
  Left empty it is `<ClassName>_<methodName>`. A name declared twice in a project is offered by
  neither declaration.
- **Only a read is offered**: the method carries `@Get` and takes no `@Body`. Its arguments are its
  path parameters, which are required, and its query parameters. `@Documentation` on a parameter
  describes the argument to the assistant.
- **Answer a typed result** - a record, a client entity, a list of either. The assistant is then given
  the schema of the answer and the answer as structured content, the same schema the application's
  OpenAPI document shows. A `Map`, `Object`, `JsonNode`, text or `void` result has no schema; such a
  tool is still offered, and the publish reports it.
- **Name who may call it** with `@Roles`, as for any REST operation. A tool without `@Roles` is offered
  to every person signed in to the tenant.

A declaration the platform does not offer - a method that is not public, not a `@Get` or takes a
`@Body`, a blank description, a name outside the rule or declared twice - and an offered tool without
a typed result are reported when the project is published: a warning in the log and an entry in the [Problems](/help/ide/views/problems) view, saying
why.

## Who is offered a tool

The same rules as the REST call decide: the operation's `@Roles`, the project's `.access` constraints
on the operation's address, and inside a generated controller the entity's own read rules (a
[`visibleTo`](/help/intent/dsl-reference#visibleto-role-scoped-fields) field is withheld in a tool
too). A person holding `DEVELOPER` or `ADMINISTRATOR` passes every `@Roles` check, as on REST - but an
assistant connected through the platform's sign-in never carries the roles `ADMINISTRATOR`,
`DEVELOPER` and `OPERATOR`, only the person's application roles. The tenant may also limit assistant
access to a few roles: see [Connecting an AI assistant](/help/operate/assistants#turn-assistant-access-on).

## Where an assistant finds the tools

| Address | What it offers |
| --- | --- |
| `/services/mcp/<project>` | the tools of one application, by their declared names. A project without a tool has no such address (404). |
| `/services/mcp` | the tools of every published application, each named `<project>__<name>`. It answers even when no application offers a tool yet, with an empty list. |

At the address of every application, every character of the project's name outside letters, digits,
`_` and `-` is replaced by `_`, and a name longer than 64 characters keeps its first 55 and ends with
`_` and eight hexadecimal digits of a SHA-256 digest of the full name, so it is the same on every
instance. When two applications would offer the same name there (`my.shop` and `my_shop` both offering
`orders`), neither tool is offered at that address; each stays at its own application's address.

Both addresses answer 404 until the tenant turns assistant access on.

## Try a tool without an assistant

Turn assistant access on for the tenant (Settings > Assistants, see
[Connecting an AI assistant](/help/operate/assistants#turn-assistant-access-on)), then post
JSON-RPC messages to the address with any sign-in the deployment accepts - here a user of the `basic`
profile who holds `SupportAgent`:

```bash
curl -u agent:secret -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' \
  http://localhost:8080/services/mcp/sample-intent-assistant
```

```bash
curl -u agent:secret -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"ticket","arguments":{"id":2}}}' \
  http://localhost:8080/services/mcp/sample-intent-assistant
```

The list carries each tool's description and the schemas of its arguments and answer; the call answers
`result.content` (the answer as text) and, for a typed tool, `result.structuredContent`. A refused call
is a result with `isError: true` carrying the REST refusal.

## The sample

[`sample-intent-assistant`](https://github.com/eclipse-dirigible/dirigible/tree/master/tests/tests-integrations/src/main/resources/sample-intent-assistant)
is the help desk above: the intent, its seeded customers and tickets, the `SupportAgent` role and the
hand-written `OldestOpenTickets`. Import it into a workspace, press Generate and Publish, and follow
its README. The integration test `IntentAssistantSampleIT` runs the same journey on every build: it
generates and publishes the sample, turns assistant access on, and calls each tool with the protocol's
reference client.

## What an assistant is shown

Every name, description and schema of a tool, and every answer of a call, leaves the deployment for
the assistant. Decide what a tool answers with that in mind, and keep personal or internal data out
with `tools: false` or a narrower result. See
[What leaves the deployment](/help/operate/assistants#what-leaves-the-deployment).
