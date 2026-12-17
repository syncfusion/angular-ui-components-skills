# Human-in-the-Loop Approval in Angular AI AssistView

## Table of Contents
- [Overview](#overview)
- [Approval Paths](#approval-paths)
- [Enabling Approval for Tools](#enabling-approval-for-tools)
- [Tool Approval Event](#tool-approval-event)
- [Editing Tool Arguments](#editing-tool-arguments)
- [Clarifying Questions](#clarifying-questions)
- [Host-Driven Approval with the Response Writer](#host-driven-approval-with-the-response-writer)
- [Approving Frontend Actions](#approving-frontend-actions)
- [Programmatic Decisions](#programmatic-decisions)
- [Default Behaviour](#default-behaviour)
- [Restrictions and Edge Cases](#restrictions-and-edge-cases)
- [Best Practices](#best-practices)
- [Related References](#related-references)

---

## Overview

Human-in-the-loop approval lets the user decide before the assistant acts. When a tool call or frontend action needs a decision, the AI AssistView pauses the response, shows the call with its arguments, and waits for **Allow once**, **Always allow** or **Deny**. The response continues only after the decision.

Approval is a set of cooperating features:

| Feature | Purpose | Reference |
|---|---|---|
| Per-tool permission (`allow`, `ask`, `block`) | Decides whether a tool asks at all. | This page, [Enabling Approval for Tools](#enabling-approval-for-tools) |
| Permission mode (`auto`, `manual`, `bypass`) | Decides which effect classes ask, when enabled. | [Auto and Bypass Modes](auto-bypass-modes.md) |
| `allowToolArgumentEditing` | Lets the user edit arguments before approving. | This page, [Editing Tool Arguments](#editing-tool-arguments) |
| `askUser` and `questionAnswered` | The assistant asks the user a clarifying question. | This page, [Clarifying Questions](#clarifying-questions) |
| `toolApproval` event | Records every approval decision. | This page, [Tool Approval Event](#tool-approval-event) |

The approval card shown to the user is also available as a standalone primitive, described in the UG under the Approval Card primitive.

---

## Approval Paths

A response can ask for approval in three ways. Each uses a different entry point:

1. **Provider and connector tools.** The model calls a tool declared in the `tools` property or a connector tool. The tool's permission and the permission mode decide whether the user is asked.
2. **Host-driven responses.** Your application answers a prompt itself with the `responseWriter` from `promptRequest`, and calls `requestToolApproval` or `addToolCall` with `needsApproval`.
3. **Frontend actions.** A function registered with `registerClientAction` and `requireApproval: true` asks before it runs.

---

## Enabling Approval for Tools

Approval for a tool comes from its `permission`, set on the tool itself or changed by the user in the Skills & connectors view. The values come from the `ToolPermission` type:

| Value | Behaviour |
|---|---|
| `allow` | The tool runs without asking, unless the permission mode asks for its effect. |
| `ask` | The tool waits for the user's approval before it runs. Used when no permission mode is enabled. |
| `block` | The tool never runs. |

`permission` and `effect` are set on each entry of the [tools](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#tools) property (`ProviderTool`). The `effect` is `read`, `write` or `destructive`. The effect decides what the permission mode asks for; see [Auto and Bypass Modes](auto-bypass-modes.md).

### Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `enablePermissionMode` | `boolean` | `false` | Shows the permission mode button. The mode then decides which effects ask. See [Auto and Bypass Modes](auto-bypass-modes.md). |
| `tools` | `ProviderTool[]` | `[]` | Functions the model can call. Each has `name`, `description`, `parameters`, `connector`, `effect`, `permission` and `execute`. |
| `allowToolArgumentEditing` | `boolean` | `true` | Lets the user change the arguments of a tool call before approving it. |
| `askUser` | `boolean` | `null` | Lets the model ask the user a clarifying question. `null` uses the provider's `askUser` option. |

### Example: tool that asks before it runs

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewModule, AIAssistViewComponent, AssistEventArgs, ProviderTool } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        #aiAssistView
        id="aiAssistView"
        [tools]="tools"
        [allowToolArgumentEditing]="true"
        (toolApproval)="onToolApproval($event)">
    </ejs-aiassistview>`
})
export class AppComponent {
    @ViewChild('aiAssistView')
    public aiAssistView!: AIAssistViewComponent;

    public tools: ProviderTool[] = [
        {
            name: 'send_reminder',
            description: 'Sends a reminder message to a team member.',
            effect: 'write',
            permission: 'ask',
            parameters: {
                type: 'object',
                properties: {
                    to: { type: 'string' },
                    text: { type: 'string' }
                },
                required: ['to', 'text']
            },
            execute: (args: { [key: string]: unknown }): unknown => {
                return { sent: true, to: args['to'] };
            }
        }
    ];

    public onToolApproval(args: AssistEventArgs): void {
        console.log('Approval decision', args.payload);
    }
}
```

---

## Tool Approval Event

The [toolApproval](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#toolapproval) event fires for each approval decision. Its argument is `AssistEventArgs`, and the decision is in `args.payload`.

| Payload field | Type | Description |
|---|---|---|
| `tool` | `string` | `server.tool`, for example `mail.send_email`. |
| `server` | `string` | Server or connector that provides the tool. |
| `toolName` | `string` | Name of the tool. |
| `toolCallId` | `string` | Id of the tool call. |
| `decision` | `string` | `allow once`, `always allow` or `denied`. These are display strings, not the `ApprovalDecision` values. |
| `edited` | `boolean` | `true` when the user changed the arguments. |
| `args` | `unknown` | The edited arguments when `edited` is `true`, otherwise the original arguments. |
| `reason` | `string` | Why the call was denied, when a reason was given. |

When the decision is **always allow**, the runtime also sets the permission of that connector tool to `allow`, so later calls of the tool do not ask.

The `toolApproval` event fires after the decision is applied. Its `payload` is the source of truth for the record your application keeps.

---

## Editing Tool Arguments

The [allowToolArgumentEditing](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#allowtoolargumentediting) property controls whether the user can change the arguments of a tool call on the approval card before approving it.

| Property | Type | Default | Description |
|---|---|---|---|
| `allowToolArgumentEditing` | `boolean` | `true` | `true` shows the arguments as editable; `false` hides the edit option. |

When the user edits the arguments, the tool runs with the edited values. The edited values are passed back to the tool and recorded with `edited: true` in the `toolApproval` payload. A host-driven decision returns them as `args` in `ApprovalResult`.

---

## Clarifying Questions

The assistant can ask the user a question with choices before it continues. The [askUser](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#askuser) property controls whether the model may ask these questions.

- When `askUser` is `null` (the default), the provider's `askUser` option is used.
- When `askUser` is `true` or `false`, it overrides the provider's option.
- The question is not offered in **Plan** mode, and no built-in functions are offered in **Ask** mode. See [Agent, Plan, and Ask Modes](agent-plan-ask-modes.md).

The [questionAnswered](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#questionanswered) event fires when the user answers or skips a question. Its `payload` has these fields:

| Payload field | Type | Description |
|---|---|---|
| `questionId` | `string` | Id of the question. |
| `selected` | `string[]` | Ids of the selected options. |
| `labels` | `string[]` | Labels of the selected options. |
| `text` | `string` | Free text of the answer, or empty. |
| `skipped` | `boolean` | `true` when the user skipped the question. |

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewModule, AIAssistViewComponent, AssistEventArgs } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        #aiAssistView
        id="aiAssistView"
        [askUser]="true"
        (questionAnswered)="onQuestionAnswered($event)">
    </ejs-aiassistview>`
})
export class AppComponent {
    @ViewChild('aiAssistView')
    public aiAssistView!: AIAssistViewComponent;

    public onQuestionAnswered(args: AssistEventArgs): void {
        const payload = args.payload || {};
        console.log('Answered', payload['questionId'], payload['skipped'] ? 'skipped' : payload['labels']);
    }
}
```

---

## Host-Driven Approval with the Response Writer

When your application produces the response itself, `promptRequest` passes a `responseWriter` for that one response. Its methods have the same behaviour as the AIAssistView methods of the same name, but apply only to that response.

| Writer method | Returns | Use |
|---|---|---|
| `addToolCall(part, needsApproval?)` | `Promise<string>` | Adds a tool call. With `needsApproval: true` it waits and resolves to `'allow_once'`, `'always_allow'` or `'deny'`. Without it, it resolves to `'allow_once'`. |
| `requestToolApproval(part)` | `Promise<ApprovalResult>` | Asks the user to approve a tool call. Resolves to `{ decision, args?, reason? }`. |
| `askQuestion(question)` | `Promise<QuestionAnswer \| null>` | Asks a clarifying question. Resolves to `null` when skipped. |

`part` has `server`, `tool`, optional `args` and optional `toolCallId`. After the response ends, calls are ignored: `addToolCall` resolves `'deny'`, `requestToolApproval` resolves `{ decision: 'deny' }`, and `askQuestion` resolves `null`.

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewModule, AIAssistViewComponent, PromptRequestEventArgs, ResponseWriter } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        #aiAssistView
        id="aiAssistView"
        (promptRequest)="onPromptRequest($event)">
    </ejs-aiassistview>`
})
export class AppComponent {
    @ViewChild('aiAssistView')
    public aiAssistView!: AIAssistViewComponent;

    public onPromptRequest(args: PromptRequestEventArgs): void {
        const writer: ResponseWriter = args.responseWriter as ResponseWriter;
        writer.requestToolApproval({
            server: 'mail',
            tool: 'send_email',
            args: { to: 'team@example.com', subject: 'Weekly status' }
        }).then((result) => {
            if (result.decision === 'deny') {
                writer.addPromptResponse('The email was not sent. ' + (result.reason || ''), true);
                return;
            }
            const sendArgs = (result.args || {}) as { to?: string };
            writer.addPromptResponse('Email sent to ' + (sendArgs.to || 'the team') + '.', true);
        });
    }
}
```

---

## Approving Frontend Actions

[registerClientAction](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#registerclientaction) registers a function the assistant can ask the browser to run. Its third argument is `ActionOptions`:

| Option | Type | Default | Description |
|---|---|---|---|
| `requireApproval` | `boolean` | `false` | The user approves the action before it runs. |
| `description` | `string` | none | Text shown on the approval card. |

The method returns an unregister function. Actions are not run in **Ask** mode.

```typescript
import { Component, ViewChild, AfterViewInit } from '@angular/core';
import { AIAssistViewModule, AIAssistViewComponent } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview #aiAssistView id="aiAssistView"></ejs-aiassistview>`
})
export class AppComponent implements AfterViewInit {
    @ViewChild('aiAssistView')
    public aiAssistView!: AIAssistViewComponent;

    public ngAfterViewInit(): void {
        this.aiAssistView.registerClientAction(
            'clearDraft',
            (): unknown => {
                return { cleared: true };
            },
            { requireApproval: true, description: 'Clears the draft form on this page.' }
        );
    }
}
```

---

## Programmatic Decisions

The headless runtime is available through [getRuntime()](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#getruntime). Its `thread` section approves tool calls and answers questions. Use it for tests and advanced composition; in most applications the approval card is enough.

| Runtime call | Description |
|---|---|
| `thread.approve(toolCallId, decision, details?)` | Decides one tool call. `decision` is `allow_once`, `always_allow` or `deny`. |
| `thread.approveAll(decision)` | Decides every tool call waiting for approval. |
| `thread.decideAction(actionCallId, allow)` | Allows or denies a frontend action that asks first. |
| `thread.answer(questionId, answer)` | Answers a clarifying question. `null` skips it. |

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewComponent } from '@syncfusion/ej2-angular-interactive-chat';

export class ApprovalTestComponent {
    @ViewChild('aiAssistView')
    public aiAssistView!: AIAssistViewComponent;

    public denyAllPending(): void {
        this.aiAssistView.getRuntime().thread.approveAll('deny');
    }
}
```

---

## Default Behaviour

- With `enablePermissionMode` off, a tool with permission `allow` runs directly, `ask` waits for approval, and `block` never runs.
- `allowToolArgumentEditing` is `true`, so the arguments can be edited.
- `askUser` is `null`, so the provider option decides.
- Each approval decision raises `toolApproval` once.
- The time the response waits for the user is counted separately in the telemetry report (`waitMs`); see [Response Metrics](telemetry.md).

---

## Restrictions and Edge Cases

- **Destructive tools.** A connector tool with `destructive: true` opens the approval dialog. Its approval is not applied from the inline card; it needs the dialog. The **Allow all** action is disabled while such a tool waits, so a bulk approval cannot approve it. Note that `effect: 'destructive'` is what the permission mode uses; the dialog flag is the connector tool's `destructive` field.
- **Always allow is persistent.** It changes the connector tool's permission to `allow`. Revert it in the Skills & connectors view, or set the permission to `ask` again.
- **Ask mode sends no tool requests.** No tool, action, agent or built-in function is offered in Ask mode, so there is nothing to approve.
- **Responses that have ended.** Writer calls made after the response ends are ignored and resolve to the deny or null values listed above.
- **`allowToolArgumentEditing` does not stop a call.** It only changes the arguments. Use `permission: 'block'` to stop a tool.
- **Frontend action approval** applies only to actions registered with `requireApproval: true`. Other actions run without asking.

---

## Best Practices

1. **Ask for writes and deletes.** Set `permission: 'ask'` on tools that change data, and set `effect` explicitly so the permission mode classifies them correctly.
2. **Record every decision.** Store the `toolApproval` payload in your audit log. It includes the arguments, whether they were edited, and the reason for a denial.
3. **Keep the argument editor for trusted users.** Set `allowToolArgumentEditing` to `false` when the arguments must not change, for example for payment amounts.
4. **Block what must never run.** Use `permission: 'block'` rather than relying on the user to deny a call.
5. **Give the user a reason.** When you deny in code, pass a `reason` so the model can explain the result.

---

## Related References

- [Auto and Bypass Modes](auto-bypass-modes.md) explains how the permission mode decides which effects ask.
- [Plans, Checkpoints, and Tool-Call Controls](plans-checkpoints-tool-controls.md) covers plan approval, which is also a user decision.
- [Tool Activity Display](tool-activity-display.md) shows how tool calls and their status appear in the response.
- [Generative UI](generative-ui.md) covers `registerToolUI` for custom tool blocks.
- [Chain of Thoughts](chain-of-thoughts.md) covers showing tool calls alongside reasoning.
- [Response Metrics](telemetry.md) covers the `waitMs` metric.
