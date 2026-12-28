---
title: BPMN process
description: Flowable 2.0 process definition. *.bpmn artefact.
---

# BPMN process

`*.bpmn` is a Flowable 2.0 BPMN process definition. The platform deploys it into the embedded Flowable engine and exposes the process for start / signal / message + a task inbox.

- **File format.** Standard BPMN 2.0 XML (`bpmn:definitions`).
- **Synchronizer.** `BpmnSynchronizer` (multitenant - process definitions are deployed per tenant, but running instances are system-level).
- **Engine.** `engine-bpm-flowable` (Flowable). REST surface at `BpmFlowableEndpoint`, inbox at `BpmInboxEndpoint`.
- **Editor.** [BPMN Modeler](/help/ide/modelers/bpmn).
- **Runtime perspective.** [Processes](/help/ide/perspectives/processes).
- **JS / TS API.** [`@aerokit/sdk/bpm`](/api/bpm/process) - start process, complete task, set / get variables.

## Service-task handlers

Two delegate styles are supported on a service task:

### JS / TS handler - `${JSTask}`

```xml
<serviceTask id="task1" flowable:delegateExpression="${JSTask}">
  <extensionElements>
    <flowable:field name="handler">
      <flowable:string>project/handlers/myTask.ts</flowable:string>
    </flowable:field>
  </extensionElements>
</serviceTask>
```

The `handler` field is a registry path to a `.js` / `.mjs` / `.ts` module. The module reads / writes process variables via `@aerokit/sdk/bpm`.

`${JSTask}` is hot-reload-safe - the module is resolved per execution.

### Java handler - `${JavaTask}` or `flowable:class`

```xml
<serviceTask id="task2" flowable:delegateExpression="${JavaTask}">
  <extensionElements>
    <flowable:field name="handler">
      <flowable:string>com.acme.MyJavaTask</flowable:string>
    </flowable:field>
  </extensionElements>
</serviceTask>
```

The handler FQN must implement `org.flowable.engine.delegate.JavaDelegate`. Compiled in the same `engine-java` cycle as all other client `.java` - it can reference sibling client classes by FQN.

Pure Flowable binding via `flowable:class="com.acme.MyJavaTask"` is also wired, and only `flowable:class` lets Flowable inject the declared `<flowable:field>` values as delegate fields. Both bindings pick up a recompiled handler without a restart.

### Collaborators

A delegate takes its collaborators by **injection**, on both bindings - declare a constructor (or `@Inject` fields) and the client bean container wires the instance the engine builds:

```java
public class IssueInvoice implements JavaDelegate {

    private final DocumentNumbering numbering;   // a @Component

    public IssueInvoice(DocumentNumbering numbering) {
        this.numbering = numbering;
    }

    @Override
    public void execute(DelegateExecution execution) { ... }
}
```

::: warning Never annotate a delegate `@Component`
The engine creates a delegate, so it never becomes a managed bean. Annotating one makes the container build a *second*, fully-injected singleton that never runs, beside the un-injected instance that does - and the fields read `null` at runtime while the container looks correctly wired.
:::

A delegate with a plain public no-arg constructor and nothing to inject keeps working exactly as before, and `Beans.get(...)` inside `execute` remains available for a lookup that must be lazy. An `<flowable:field>` value is applied after injection, so a field name declared in the BPMN must not collide with an injected member. A dependency the container cannot satisfy unambiguously is refused, and the refusal fails that **step** - it never blocks a publish.

## Variables, gateways, user tasks, messages

All standard Flowable constructs work:

- **Variables** - set with `execution.setVariable(name, value)` (Java) or `process.setVariable(...)` from `@aerokit/sdk/bpm`. Variables flow through gateways and into user-task forms.
- **Gateways** - exclusive (`<exclusiveGateway>`), parallel, inclusive, event-based. Condition expressions on outgoing sequence flows: `${amount > 100}`.
- **User tasks** - appear in the inbox (`BpmInboxEndpoint`). Completed via `tasks.complete(taskId, variables)`.
- **Messages and signals** - Flowable's `messageEventReceived` / `signalEventReceived`. Trigger from JS via `@aerokit/sdk/bpm`.

A message continues an instance that waits at a message catch event or at a receive task with a `messageRef`. Send it with `Process.correlateMessageEvent(processInstanceId, messageName, variables)`. `messageName` is the `name` of the `<message>` element, not its `id`:

```xml
<message id="paidMessage" name="payment-received"/>
<process id="order" isExecutable="true">
  ...
  <receiveTask id="waitForPayment" messageRef="paidMessage"/>
```

A receive task without a `messageRef` does not react to messages. When two different receive tasks of an instance wait for the same message, the message is refused.

## Errors and repeating timers

An error raised inside an error event subprocess is not caught by that subprocess again. It goes to the scope around it, for example to a boundary event of the enclosing subprocess. If nothing catches it, the step fails.

Each round of a repeating timer (`timeCycle`) has three attempts of its own. A round that fails three times is listed as failed, and the next round is scheduled only after you repeat it.

## Tenancy

Process definitions are reconciled per tenant; running process instances are system-level (not isolated per tenant).

## Shapes the engine does not run as drawn

Some BPMN shapes are accepted by the engine but run differently from the diagram. The platform corrects what it can. What it cannot correct is reported in the **Problems** view when the file is published, with the element, the reason and the way out. The file is deployed in both cases.

| Shape | What happens |
| ----- | ------------ |
| `exclusive="false"` on asynchronous steps of paths beside each other | The steps run one after another, so that the process always ends. Problems asks you to remove the attribute. Put work that has to run at once into one step. |
| An item of an asynchronous parallel multi-instance step fails | The item is tried again. When it keeps failing it is listed as failed, and the process waits for it. |
| A compensate end event | Undoes what was completed in its own scope, then ends the path. Where that is not possible it undoes nothing and is reported. |
| A compensation handler that waits: a user or receive task, a call activity, an asynchronous step | Reported, the handler can be lost. Put its work into a subprocess with `isForCompensation="true"` and use that as the handler. |
| A compensation thrown two or more subprocess levels above the activity | Reported, the activity is not undone. Throw the compensation inside the outer subprocess, or name the inner one with `activityRef`. |
| A compensation handler attached to a whole subprocess | Reported, the handler never runs. Attach handlers to the activities in the subprocess. |
| A receive task whose `messageRef` names no `<message>` of the file | Reported, no message can continue the task. |

An instance that has nothing left to wait for and still did not end has the badge **Does not end** on the Processes page of the monitoring shell. The platform does not end such an instance by itself: check it and end it there. Items of a multi-instance subprocess never have the badge.
