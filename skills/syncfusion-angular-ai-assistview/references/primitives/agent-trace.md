# Agent Trace Primitive in Angular AI AssistView

## Table of Contents
- [Overview](#overview)
- [Getting Started](#getting-started)
- [Properties](#properties)
- [Spans](#spans)
- [Filters and Selection](#filters-and-selection)
- [Events](#events)
- [Methods](#methods)
- [Templates](#templates)
- [Default Behaviour](#default-behaviour)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Related](#related)

---

## Overview

`AgentTracePrimitive` shows the operations of an agent run as a tree of spans. Each span records one step: a model call, a tool call, a retrieval, an approval, a handoff to another agent, or a custom operation. A span carries its status, timing, input and output, tokens and cost, so developers and reviewers can see how a run reached its result and find the span that failed.

The UG page and its snippet import the class from `@syncfusion/ej2-angular-interactive-chat`. The EJ2 source lives in `src/primitives/agent-trace/` and is exported from the root package `@syncfusion/ej2-interactive-chat`.

Use this primitive for inspection. To show progress to end users, use the [Agent Activity](agent-activity.md) primitive.

## Getting Started

The UG snippet renders a completed run with agent, model, tool, approval and handoff spans. Times are milliseconds from the start of the run.

```typescript
import { Component, AfterViewInit, OnDestroy, ViewChild, ElementRef } from '@angular/core';
import { AgentTracePrimitive } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
  standalone: true,
  selector: 'app-root',
  template: `<div class="primitive-agent-trace">
    <section class="demo-section">
      <div #host></div>
    </section>
  </div>`,
})
export class AppComponent implements AfterViewInit, OnDestroy {
  @ViewChild('host', { static: true }) public host!: ElementRef<HTMLElement>;
  private trace: any;

  public ngAfterViewInit(): void {
    // Times are milliseconds from the start of the run.
    this.trace = new AgentTracePrimitive({
      traceId: 'support-1',
      title: 'Support agent run',
      spans: [
        { id: 'run', name: 'Support agent', kind: 'Agent', agentName: 'Support', startTime: 0, endTime: 9200, status: 'Completed' },
        { id: 'plan', parentId: 'run', name: 'ChatCompletion', kind: 'Model', model: 'gpt-4o', provider: 'openai', startTime: 40, endTime: 1100,
          inputTokens: 812, outputTokens: 164, cost: 0.0042, output: { content: 'I will look the order up.' } },
        { id: 'lookup', parentId: 'run', name: 'lookup_order', kind: 'Tool', startTime: 1950, endTime: 3100,
          input: { orderId: 1042 }, output: { status: 'delayed', carrier: 'DHL' } },
        { id: 'approve', parentId: 'run', name: 'Approve refund', kind: 'Approval', startTime: 3200, endTime: 6200, approval: 'Approved',
          approvedBy: 'Dana Ortiz' },
        { id: 'handoff', parentId: 'run', name: 'Hand off to billing', kind: 'Handoff', agentName: 'Support', targetAgentName: 'Billing',
          startTime: 6250, endTime: 6350 }
      ]
    } as any, this.host.nativeElement as any);
  }

  public ngOnDestroy(): void {
    this.trace.destroy();
  }
}
```

The constructor takes the options object and an optional host element. The `as any` cast matches the UG snippet. The snippet's span `approval` is a plain string (`'Approved'`), which matches the source type `ApprovalState`.

## Properties

### Trace

| Property | Type | Default | Description |
|---|---|---|---|
| `traceId` | `string` | `''` | Id of the trace. Echoed in every event. |
| `title` | `string` | `''` | Title shown above the trace. |
| `spans` | `AgentTraceSpan[]` | `[]` | Spans of the trace. See [Spans](#spans). |
| `live` | `boolean` | `false` | Whether the trace is still being written. |
| `followLive` | `boolean` | `true` | While `live`, scrolls each new span into view. |
| `loading` | `boolean` | `false` | Whether the trace is loading. |
| `virtualizationThreshold` | `number` | `200` | Number of visible rows above which rows are virtualized. |
| `redactionSettings` | `RedactionSettings` | `null` | Redaction applied to span `input`, `output`, `attributes` and `errorText` before they are shown or raised in events. |

### Selection, expansion and filters

| Property | Type | Default | Description |
|---|---|---|---|
| `selectedSpanId` | `string` | `''` | Id of the selected span. Empty selects nothing. |
| `expandedSpanIds` | `string[]` | `null` | Ids of the expanded spans. `null` expands every span. |
| `kindFilter` | `AgentTraceSpanKind[]` | `null` | Span kinds chosen in the filter. See [Filters and Selection](#filters-and-selection). |
| `statusFilter` | `ExecutionStatus[]` | `null` | Span statuses chosen in the filter. See [Filters and Selection](#filters-and-selection). |

### Display

| Property | Type | Default | Description |
|---|---|---|---|
| `expanded` | `boolean` | `true` | Whether the trace body is expanded. |
| `showHeader` | `boolean` | `true` | Shows the header. |
| `showToolbar` | `boolean` | `true` | Shows the toolbar with the filters. |
| `showTimeline` | `boolean` | `true` | Shows the timeline bars. |
| `showDetail` | `boolean` | `true` | Shows the detail of the selected span. |
| `showTokens` | `boolean` | `true` | Shows token counts. |
| `showCost` | `boolean` | `true` | Shows cost. |
| `currency` | `string` | `'USD'` | ISO 4217 currency code used to format cost. |

### Icons

| Property | Type | Default | Description |
|---|---|---|---|
| `kindIconCss` | `{ [kind: string]: string }` | `null` | Icon classes by span kind. |
| `statusIconCss` | `{ [status: string]: string }` | `null` | Icon classes by status. |
| `expandIconCss` | `string` | `''` | CSS classes of the expand icon. |

The UG does not document `followLive`, `virtualizationThreshold`, `expanded`, the `show*` flags or the icon properties. They come from the source.

## Spans

Each `AgentTraceSpan` child object has these fields:

| Field | Type | Description |
|---|---|---|
| `id` | `string` | Unique id of the span. Used by `selectSpan`, `scrollToSpan` and `expandedSpanIds`. |
| `parentId` | `string` | Id of the parent span. Spans without a parent are roots. |
| `name` | `string` | Name shown for the span. |
| `kind` | `'Model' \| 'Tool' \| 'Retrieval' \| 'Handoff' \| 'Approval' \| 'Agent' \| 'Custom'` | The kind of operation. |
| `status` | `ExecutionStatus` (`'Queued' \| 'Running' \| 'Waiting' \| 'Paused' \| 'Failed' \| 'Completed' \| 'Cancelled'`) | Status of the span. |
| `startTime` / `endTime` | `number` | Start and end times, in milliseconds from the start of the run. |
| `input` / `output` | `object \| string` | Input and output of the span. Redacted by `redactionSettings`. |
| `errorText` | `string` | Error message of a failed span. |
| `model` / `provider` | `string` | Model name and provider of a model span. |
| `inputTokens` / `outputTokens` | `number` | Token counts. |
| `cost` | `number` | Cost of the span, formatted with `currency`. |
| `agentName` | `string` | Agent that ran the span. |
| `targetAgentName` | `string` | Agent the span handed off to, for a handoff. |
| `approval` | `'Pending' \| 'Approved' \| 'Rejected' \| 'Edited'` | Approval state of an approval span. A string, not an object. |
| `approvedBy` | `string` | Who approved the span. |
| `attributes` | `object` | Extra attributes of the span. |

The source `AgentTraceSpan` declares these fields. The UG lists them by name only.

## Filters and Selection

- `kindFilter` and `statusFilter` select the chips shown in the toolbar. `filterChange` fires when the user changes them, with `kindFilter` and `statusFilter` in the args.
- The source comments say a `null` or empty `kindFilter` selects none, and a `null` `statusFilter` selects none. Check the rendered trace in your application before you rely on an empty filter to show all spans.
- `selectedSpanId` selects one span. The `spanSelect` event is cancelable; cancelling keeps the current selection.
- `expandedSpanIds: null` expands every span. This is the default, although the UG lists the default as `null` without saying what it means.

## Events

| Event | Args | Cancelable | Fires when |
|---|---|---|---|
| `created` | `Object` | No | The primitive has been rendered. |
| `spanSelect` | `traceId`, `span`, `previousSpanId`, `isInteracted`, `cancel` | Yes | A span is selected. `span` is a redacted copy. `isInteracted` is `false` for a method call. |
| `spanExpand` | `traceId`, `spanId`, `expanded`, `expandedSpanIds`, `isInteracted`, `cancel` | Yes | A span expands or collapses. |
| `filterChange` | `traceId`, `kindFilter`, `statusFilter`, `cancel` | Yes | The kind or status filter changes. |
| `traceStatusChange` | `traceId`, `previousStatus`, `status` | No | The status of the trace changes. |

## Methods

| Method | Returns | Description |
|---|---|---|
| `upsertSpans(spans)` | `void` | Adds spans, or replaces the spans with the same `id`, and keeps every other span. Only the rows of the changed spans are patched. Use it for live traces. |
| `selectSpan(id)` | `void` | Selects a span by id. |
| `expandAll()` | `void` | Expands every span. |
| `collapseAll()` | `void` | Collapses every span. |
| `nextError()` | `void` | Moves the selection to the next span with an error. |
| `scrollToSpan(id)` | `void` | Scrolls a span into view. |
| `destroy()` | `void` | Removes the primitive and its event handlers. |

Use `upsertSpans` for updates. It keeps the spans you do not pass and patches only the changed rows, which suits a live trace.

## Templates

Template properties take a `string` or a `Function`. A Function receives `{ data, state, actions }` (the `PrimitiveTemplateContext` type). When a template is not set, the built-in content is rendered.

| Template | Replaces |
|---|---|
| `headerTemplate` | The header. |
| `spanTemplate` | Each span row. |
| `detailTemplate` | The detail of the selected span. |
| `emptyTemplate` | The view shown when there are no spans. |

The UG does not document these templates.

## Default Behaviour

- With an empty `spans` array the trace renders nothing to inspect; set `emptyTemplate` if you want custom empty-state content.
- Spans are arranged by `parentId` into a tree, and each span has a timeline bar from its start and end times when `showTimeline` is `true`.
- Trace rows are virtualized above `virtualizationThreshold` rows (default 200).
- While `live`, a new span is scrolled into view when `followLive` is `true` (the default).
- `redactionSettings` defaults to `null`; set it to redact span data.

## Edge Cases and Restrictions

- `approval` on a span is a string state (`'Pending'`, `'Approved'`, `'Rejected'` or `'Edited'`), not an object. Use `approvedBy` for who approved.
- `cost` is formatted with `currency`. The default is `'USD'`.
- `input` and `output` may be `object` or `string`. Use `redactionSettings` for secrets.
- `spanSelect` and `spanExpand` raise before the change, so `cancel = true` keeps the current selection or expansion.
- After `destroy()` the instance must not be used.

## Best Practices

- Call `upsertSpans` as each operation completes, and set `live` to `true` while the run continues.
- Use `nextError()` to jump to the first failure when a run ends in `Failed`.
- Set `redactionSettings` for spans that carry credentials or personal data.
- Leave `kindFilter` and `statusFilter` at their defaults unless you need a filter, and check the rendered trace in your application to confirm what they show.
- Use [Agent Activity](agent-activity.md) for the summary shown to end users, and this trace for the detail.

## Related

- [Agent Activity](agent-activity.md) shows the progress of a run.
- [Tool Call](tool-call.md) shows a single tool call.
- [Multi-Agent Activity](../multi-agent-activity.md) describes how the built-in AI AssistView shows several agents.
- [Assist View Basics](../assist-view-basics.md) describes the AI AssistView that the primitives sit beside.
