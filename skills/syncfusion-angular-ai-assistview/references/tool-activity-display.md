# Tool Activity Display in Angular AI AssistView

## Table of Contents
- [Overview](#overview)
- [Showing Tool Calls](#showing-tool-calls)
- [Tool Call Statuses](#tool-call-statuses)
- [Reporting Tool Calls from the Host](#reporting-tool-calls-from-the-host)
- [Custom Tool Result Templates](#custom-tool-result-templates)
- [Tool Result Kinds](#tool-result-kinds)
- [Events](#events)
- [Metrics and Reporting](#metrics-and-reporting)
- [Default Behaviour](#default-behaviour)
- [Restrictions and Edge Cases](#restrictions-and-edge-cases)
- [Best Practices](#best-practices)
- [Related References](#related-references)

---

## Overview

Tool activity display shows what the assistant did while it answered: each tool call appears as a card in the response with its name, arguments, status and result. Users can follow a multi-step answer and see when a tool is still running, waiting for approval, finished, failed or denied.

Tool cards are part of the response, not a separate panel. The cards come from the tools the model calls (the `tools` property and connector tools) and from tool calls your application reports through the [response writer](human-in-the-loop-approval.md#host-driven-approval-with-the-response-writer).

---

## Showing Tool Calls

The [showToolCalls](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#showtoolcalls) property specifies whether tool calls, such as web search or function calls, are shown as cards in the response.

| Property | Type | Default | Description |
|---|---|---|---|
| `showToolCalls` | `boolean` | `true` | Shows tool calls as cards in the response. |
| `toolResultTemplates` | `{ [serverTool: string]: string \| Function }` | `null` | Custom renderers for tool results, keyed by `server.tool`. See [Custom Tool Result Templates](#custom-tool-result-templates). |

`showToolCalls` is usually used with [showReasoning](chain-of-thoughts.md) so that the reasoning and the actions that led to the answer are both visible.

```typescript
import { Component } from '@angular/core';
import { AIAssistViewModule } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        id="aiAssistView"
        [showToolCalls]="true"
        [showReasoning]="true">
    </ejs-aiassistview>`
})
export class AppComponent {}
```

---

## Tool Call Statuses

Each tool call has a status. The status is shown on the tool card, and the values come from the `ToolStatus` type:

| Status | Meaning |
|---|---|
| `running` | The tool is executing. |
| `awaiting` | The tool is waiting for the user's approval. The card shows "needs approval". |
| `complete` | The tool finished and returned a result. |
| `error` | The tool failed. The card shows the error text. |
| `denied` | The user, or the connector's `block` permission, prevented the call. |
| `cancelled` | The call was cancelled before it finished. |

A tool call also carries `durationMs`, `untrusted` (the output is marked as untrusted), `approved`, `edited` (the user changed the arguments) and `denyReason`.

---

## Reporting Tool Calls from the Host

When your application produces the response, use the `responseWriter` passed to `promptRequest` to add a tool call and update it as it progresses.

| Writer method | Parameters | Returns | Description |
|---|---|---|---|
| `addToolCall(part, needsApproval?)` | `part`: `{ toolCallId?, server, tool, args?, untrusted? }` | `Promise<string>` | Adds the call. The promise resolves to the decision (`'allow_once'`, `'always_allow'` or `'deny'`), or to `'allow_once'` when `needsApproval` is false. It does **not** return the tool call id. |
| `updateToolCall(toolCallId, patch)` | `patch`: `{ status, result?, error?, durationMs? }` | `void` | Updates the status, result, error or duration of the call. |

Because `addToolCall` does not return the id, pass your own `toolCallId` in `part` and reuse it in `updateToolCall`.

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
        const toolCallId: string = 'weather-' + Date.now();
        const started: number = Date.now();

        writer.addToolCall({
            toolCallId: toolCallId,
            server: 'weather',
            tool: 'get_weather',
            args: { city: 'Paris' }
        }, false);

        setTimeout(() => {
            writer.updateToolCall(toolCallId, {
                status: 'complete',
                result: { kind: 'text', text: '18 °C, cloudy' },
                durationMs: Date.now() - started
            });
            writer.addPromptResponse('It is 18 °C and cloudy in Paris.', true);
        }, 1200);
    }
}
```

---

## Custom Tool Result Templates

The [toolResultTemplates](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#toolresulttemplates) property renders the result of a specific tool with your own markup. Keys use the form `server.tool`, for example `weather.get_weather`. A template receives the data `{ part, message, result }`, where `part` is the tool call, `message` is the assistant message and `result` is the tool's result.

| Property | Type | Default | Description |
|---|---|---|---|
| `toolResultTemplates` | `{ [serverTool: string]: string \| Function }` | `null` | Map of `server.tool` to an HTML template string, or a function that returns one. |

```typescript
import { Component } from '@angular/core';
import { AIAssistViewModule } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        id="aiAssistView"
        [toolResultTemplates]="toolResultTemplates">
    </ejs-aiassistview>`
})
export class AppComponent {
    public toolResultTemplates: { [serverTool: string]: string } = {
        'weather.get_weather': '<div class="weather-result">${result.text}</div>'
    };
}
```

For a custom UI that the model can request by name, use `registerToolUI` instead; it is described in [Generative UI](generative-ui.md).

---

## Tool Result Kinds

A tool that the application provides through the `tools` property returns its value to the model. If the return value has a `kind` field, the result also renders inside the tool card:

| Kind | Renders |
|---|---|
| `text` | Plain text. |
| `list` | A list of items. |
| `chart` | A chart. |
| `diff` | A diff of changed text. |

The `ToolResult` type is `{ kind: string; [key: string]: unknown }`. Other kinds are not documented; use `toolResultTemplates` for custom rendering.

---

## Events

Tool calls have no dedicated event on the component. Two general events carry them:

| Event | Argument | Fires when |
|---|---|---|
| `assistEvent` | `AssistEventArgs` (`eventName`, `payload`) | Every runtime event, including tool activity. |
| `toolApproval` | `AssistEventArgs` | A tool approval decision is made. See [Human-in-the-Loop Approval](human-in-the-loop-approval.md#tool-approval-event). |

The runtime raises a `toolCall` event when a request includes a tool that is not allowed in the current mode, with a `denied` value. It reaches `assistEvent`. The `assistEvent` payload fields are not listed in the UG; use the `eventName` to read them.

---

## Metrics and Reporting

The [telemetry](telemetry.md) report counts tool calls in the `toolCalls` metric, and the time a response waits for the user (approvals, questions, plans) in `waitMs`. Add `toolCalls` to the `metrics` list to show the count under each response.

The standalone [Tool Call primitive](primitives/tool-call.md) shows one tool call in your own interface, with its approval, progress and retry controls.

---

## Default Behaviour

- `showToolCalls` is `true`, so tool calls show as cards.
- A tool call without approval runs with status `running` and then moves to `complete` or `error`.
- Without a `toolResultTemplates` entry, the result is shown with the default renderer for its `kind`.
- In Ask mode no tools are offered, so no tool cards appear. See [Agent, Plan, and Ask Modes](agent-plan-ask-modes.md).

---

## Restrictions and Edge Cases

- **`addToolCall` does not return the id.** Set `toolCallId` yourself, or `updateToolCall` has nothing to update.
- **Writer calls after the response ends are ignored.** `updateToolCall` does nothing once the response has completed, stopped or failed.
- **Templates are HTML strings.** They are sanitized after rendering. Do not rely on scripts or event handlers inside them.
- **Templates are keyed by `server.tool`.** A tool with another name is not matched, and the default rendering is used.
- **Setting `showToolCalls` to `false`** hides the cards. The UG does not state whether approval prompts for those calls are still shown; test this case if your flow depends on it.

---

## Best Practices

1. **Always set `toolCallId`** when you report tool calls from the host, and call `updateToolCall` with the same value.
2. **Report the duration.** Pass `durationMs` on completion so users see how long each step took.
3. **Keep results short.** Return a summary as `text` and the full data in a separate field, so the card stays readable.
4. **Use `error` for failures.** Put the message in `error` with `status: 'error'`, so the card shows the failure.
5. **Use `untrusted` for external content.** Mark output from the web or other users as untrusted when you report it through `addToolCall`.

---

## Related References

- [Human-in-the-Loop Approval](human-in-the-loop-approval.md) explains the `awaiting` status and the approval decisions.
- [Multi-Agent Activity](multi-agent-activity.md) shows tool calls made inside sub-agent runs.
- [Generative UI](generative-ui.md) covers `registerToolUI` for custom tool blocks.
- [Chain of Thoughts](chain-of-thoughts.md) covers `showReasoning` and the reasoning summary.
- [Response Metrics](telemetry.md) covers the `toolCalls` and `waitMs` metrics.
