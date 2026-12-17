# Tool Call Primitive in Angular AI AssistView

## Table of Contents
- [Overview](#overview)
- [Getting Started](#getting-started)
- [Properties](#properties)
- [Approval Object](#approval-object)
- [Events](#events)
- [Methods](#methods)
- [Templates](#templates)
- [Default Behaviour](#default-behaviour)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Related](#related)

---

## Overview

`ToolCallPrimitive` shows one tool call made by an agent: the tool name, its `status`, the input it received, the output or error it returned, and the inline approval the user answered before it ran. It can also show progress, duration, Retry and Cancel.

The primitive is a **controlled** component. The application owns the call's state: it sets `status`, `input`, `output`, `errorText` and `approval`. Accept, Reject, Retry and Cancel only raise cancelable events; the control never changes `status` or `approval` itself.

The UG page and its snippet import the class from `@syncfusion/ej2-angular-interactive-chat`. The EJ2 source lives in `src/primitives/tool-call/` and is exported from the root package `@syncfusion/ej2-interactive-chat`.

Use this primitive for a single call in your own interface. To show an action that needs approval before it runs, use the [Approval Card](approval-card.md). To show every call in a run, use the [Agent Trace](agent-trace.md).

## Getting Started

The UG snippet walks a call through its states with timers: the input streams in, the backend asks for approval, and the call runs after Accept and completes with its output.

```typescript
import { Component, AfterViewInit, OnDestroy, ViewChild, ElementRef } from '@angular/core';
import { ToolCallPrimitive } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
  standalone: true,
  selector: 'app-root',
  template: `<div class="primitive-tool-call">
    <div #host></div>
  </div>`,
})
export class AppComponent implements AfterViewInit, OnDestroy {
  @ViewChild('host', { static: true }) public host!: ElementRef<HTMLElement>;
  private call: any;
  private timers: number[] = [];

  private later(ms: number, action: () => void): void {
    this.timers.push(window.setTimeout(action, ms));
  }

  public ngAfterViewInit(): void {
    const input: any = { database: 'analytics', query: 'SELECT id, name, email FROM users WHERE active = true LIMIT 3' };
    const rows: any[] = [
      { 'User ID': 1, 'Name': 'John Doe', 'Email': 'john@example.com' },
      { 'User ID': 2, 'Name': 'Jane Smith', 'Email': 'jane@example.com' },
      { 'User ID': 3, 'Name': 'Bob Wilson', 'Email': 'bob@example.com' }
    ];

    this.call = new ToolCallPrimitive({
      toolName: 'database_query',
      serverName: 'mcp-postgres',
      status: 'Pending',
      allowCancel: true,
      approvalResponse: (args: any) => {
        if (!args.approved) {
          this.call.setProperties({ approval: { approved: false, reason: 'Rejected by the user' }, status: 'Denied' });
          return;
        }
        this.call.setProperties({ approval: { approved: true }, status: 'Responded' });
        this.later(500, () => this.call.setProperties({ status: 'Running', startedAt: Date.now(), progressText: 'Querying users' }));
        this.later(2300, () => this.call.setProperties({
          status: 'Completed', output: rows, resultSummary: '3 rows', durationMs: 1800, progressText: ''
        }));
      },
      cancel: () => this.call.setProperties({ status: 'Cancelled' })
    } as any, this.host.nativeElement as any);

    // The input streams in, then the backend asks for approval.
    this.later(600, () => this.call.setProperties({ input: input }));
    this.later(1400, () => this.call.setProperties({ status: 'AwaitingApproval', approval: { id: 'live-1', message: 'This tool will execute a query on the production database.' } }));
  }

  public ngOnDestroy(): void {
    this.timers.forEach((id: number) => window.clearTimeout(id));
    this.call.destroy();
  }
}
```

The constructor takes the options object and an optional host element, so `new ToolCallPrimitive(options, hostElement)` is equivalent to `new ToolCallPrimitive(options)` followed by `appendTo(hostElement)`. The snippet passes `as any` because the handlers are typed by the source event args.

## Properties

### Identity and status

| Property | Type | Default | Description |
|---|---|---|---|
| `toolName` | `string` | `''` | Name of the tool. |
| `title` | `string` | `''` | Title shown for the call. |
| `serverName` | `string` | `''` | Name of the server that provides the tool. |
| `untrusted` | `boolean` | `false` | Marks the tool as coming from an untrusted source; the header shows an "External" badge. |
| `status` | `ToolCallStatus` | `'Pending'` | Status of the call. See [Approval Object](#approval-object) for the approval values. |
| `approval` | `ToolCallApproval` | `{}` | The approval object (`id`, `message`, `approved`, `reason`). |

`ToolCallStatus` values in the source: `'Pending'`, `'AwaitingApproval'`, `'Responded'`, `'Running'`, `'Completed'`, `'Error'`, `'Denied'`, `'Cancelled'`. The UG does not list them.

### Data

| Property | Type | Default | Description |
|---|---|---|---|
| `input` | `object` | `null` | Input the tool received. Shown in the PARAMETERS section. |
| `output` | `object`, `string`, `number` or `boolean` | `null` | Output the tool returned. Shown in the RESULT section. |
| `errorText` | `string` | `''` | Error message of a failed call. Shown in the ERROR section. |
| `resultSummary` | `string` | `''` | Short summary of the result. |
| `redactionSettings` | `RedactionSettings` | `null` | Redaction applied to `input` and `output` before they reach the DOM, templates and event arguments. `null` uses the default key matcher and mask. |

### Progress and timing

| Property | Type | Default | Description |
|---|---|---|---|
| `progress` | `number` | `null` | Progress from 0 to 100, shown as a progress bar while the status is `Running`. Clamped to 0 to 100. |
| `progressText` | `string` | `''` | Text shown with the progress. |
| `startedAt` | `number` | `null` | Start time (epoch milliseconds). |
| `durationMs` | `number` | `null` | Final duration in milliseconds, shown in the header. |

### Expansion

| Property | Type | Default | Description |
|---|---|---|---|
| `expanded` | `boolean` | `false` | Whether the body (parameters, approval, result, error) is expanded. |
| `expandOnApproval` | `boolean` | `true` | Expands the body when the status changes to `AwaitingApproval`. |
| `expandOnError` | `boolean` | `true` | Expands the body when the status changes to `Error`. |
| `expandOnComplete` | `boolean` | `false` | Expands the body when the status changes to `Completed`. |

### Actions and sections

| Property | Type | Default | Description |
|---|---|---|---|
| `allowRetry` | `boolean` | `false` | Shows a Retry button when the status is `Error` or `Cancelled`. |
| `allowCancel` | `boolean` | `false` | Shows a Cancel button when the status is `Pending` or `Running`. |
| `showInput` | `boolean` | `true` | Shows the PARAMETERS section. |
| `showOutput` | `boolean` | `true` | Shows the RESULT section. |
| `showApproval` | `boolean` | `true` | Shows the inline approval panel. |
| `showDuration` | `boolean` | `true` | Shows the duration in the header. |

### Icons

| Property | Type | Default | Description |
|---|---|---|---|
| `toolIconCss` | `string` | `''` | CSS classes of the tool icon. |
| `statusIconCss` | `{ [status: string]: string }` | `null` | Icon classes by status. |
| `retryIconCss` / `cancelIconCss` | `string` | `''` | CSS classes of the Retry and Cancel icons. |

The UG does not document `showApproval`, `showDuration` or the icon properties. They come from the source.

## Approval Object

`approval` is a `ToolCallApproval` child object. The backend supplies the request; the application records the answer.

| Field | Type | Default | Description |
|---|---|---|---|
| `id` | `string` | `''` | Approval id from the backend. It is echoed as `approvalId` in `approvalResponse`. |
| `message` | `string` | `''` | Approval message shown in the request view. |
| `approved` | `boolean` | `null` | `true` accepted, `false` rejected, `null` not answered yet. |
| `reason` | `string` | `''` | Rejection reason, shown as "Rejected: {reason}". |

## Events

Each event receives the arguments listed below. The cancelable events set `cancel = true` to tell other listeners that the response was handled; the control does not otherwise change state.

| Event | Args | Cancelable | Fires when |
|---|---|---|---|
| `created` | `Object` | No | The primitive has been rendered. |
| `approvalResponse` | `approved`, `approvalId`, `toolName`, `input`, `cancel` | Yes | The user clicks Accept (`approved: true`) or Reject (`approved: false`). `input` is a redacted copy. |
| `retry` | `toolName`, `input`, `status`, `cancel` | Yes | The user clicks Retry. |
| `cancel` | `toolName`, `input`, `status`, `cancel` | Yes | The user clicks Cancel. |
| `expandedChange` | `expanded`, `isInteracted`, `cancel` | Yes | The body is about to expand or collapse. `isInteracted` is `false` for a method call or an automatic expand on a status change. |
| `statusChange` | `previousStatus`, `status` | No | The status changes. |

The `approvalResponse` handler in the snippet is the usual place to update `approval` and `status`:

```typescript
approvalResponse: (args: any) => {
  if (!args.approved) {
    this.call.setProperties({ approval: { approved: false, reason: 'Rejected by the user' }, status: 'Denied' });
    return;
  }
  this.call.setProperties({ approval: { approved: true }, status: 'Responded' });
}
```

## Methods

| Method | Returns | Description |
|---|---|---|
| `expand()` | `void` | Shows the body. Raises `expandedChange` with `isInteracted: false`. |
| `collapse()` | `void` | Hides the body. |
| `toggle()` | `void` | Switches between expanded and collapsed. |
| `destroy()` | `void` | Removes the primitive and its event handlers. |

## Templates

Template properties take a `string` or a `Function`. A Function receives `{ data, state, actions }` (the `PrimitiveTemplateContext` type). When a template is not set, the built-in content is rendered.

| Template | Replaces |
|---|---|
| `headerTemplate` | The header. |
| `inputTemplate` | The PARAMETERS section. |
| `outputTemplate` | The RESULT section. |
| `errorTemplate` | The ERROR section. |
| `approvalTemplate` | The inline approval panel. |
| `footerTemplate` | The footer. |

The UG does not document these templates.

## Default Behaviour

- A new call has `status: 'Pending'` and an empty `approval`. Nothing runs until the application changes `status`.
- The body expands when the status becomes `AwaitingApproval` (`expandOnApproval`) or `Error` (`expandOnError`). It does not expand on `Completed` unless `expandOnComplete` is set.
- Accept and Reject raise `approvalResponse` only; the call stays in its current status until the application updates it.
- Progress is shown only while `status` is `Running`.
- `input` and `output` are redacted before they are rendered or passed to event args.

## Edge Cases and Restrictions

- The control never changes `status` or `approval`. If you do not update them in `approvalResponse`, the approval panel stays on the request view.
- Setting `status` to `'Denied'` after a rejection is the application's choice; the source does not set it.
- `progress` values outside 0 to 100 are clamped.
- `redactionSettings` applies to event args too, so `approvalResponse.input` and `retry.input` are redacted copies, not the original `input`.
- `ToolCallApproval.approved` is `null` until the user or backend answers. Do not treat `null` as rejected.
- Retry appears only for `Error` or `Cancelled`. Cancel appears only for `Pending` or `Running`.
- After `destroy()` the instance must not be used. Clear any timers before calling it, as the UG snippet does.

## Best Practices

- Use `setProperties()` for each backend update, with the full set of fields that changed (for example `status` and `approval` together).
- Set `approval.id` to the backend's id so `approvalResponse.approvalId` lets you match the answer to the request.
- Set `redactionSettings` for tools that take secrets, and keep `showInput` on only when the user should see the parameters.
- Use `statusChange` to log transitions, not to drive the status itself.

## Related

- [Approval Card](approval-card.md) asks the user to approve an action before it runs.
- [Agent Trace](agent-trace.md) shows every tool call of a run.
- [Human in the Loop Approval](../human-in-the-loop-approval.md) and [Tool Activity Display](../tool-activity-display.md) describe tool calls and approvals in the built-in AI AssistView.
- [Assist View Basics](../assist-view-basics.md) describes the AI AssistView that the primitives sit beside.
