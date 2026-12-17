# Agent Activity Primitive in Angular AI AssistView

## Table of Contents
- [Overview](#overview)
- [Getting Started](#getting-started)
- [Properties](#properties)
- [Steps](#steps)
- [Events](#events)
- [Methods](#methods)
- [Templates](#templates)
- [Default Behaviour](#default-behaviour)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Related](#related)

---

## Overview

`AgentActivityPrimitive` shows what an agent run is doing: its status, the current activity, elapsed time, progress, the steps it has completed or has left, and the Pause, Resume, Stop and Retry controls. It can render as a full card or as a compact chip that opens the card.

The primitive is a **controlled** component. The application owns `status`, `steps`, `progress` and the timing fields. Pause, Resume, Stop, Retry and Review only raise cancelable events; the control never changes `status` itself.

The UG page and its snippet import the class from `@syncfusion/ej2-angular-interactive-chat`. The EJ2 source lives in `src/primitives/agent-activity/` and is exported from the root package `@syncfusion/ej2-interactive-chat`.

Use this primitive to show a long-running run to end users. To inspect every operation the run made, use the [Agent Trace](agent-trace.md) primitive.

## Getting Started

The UG snippet simulates a three-step run. The application sets `status` and `steps`, and the Pause, Resume, Stop and Retry handlers update the status.

```typescript
import { Component, AfterViewInit, OnDestroy, ViewChild, ElementRef } from '@angular/core';
import { AgentActivityPrimitive } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
  standalone: true,
  selector: 'app-root',
  template: `<div class="primitive-agent-activity">
    <section class="demo-section">
      <div #host></div>
    </section>
  </div>`,
})
export class AppComponent implements AfterViewInit, OnDestroy {
  @ViewChild('host', { static: true }) public host!: ElementRef<HTMLElement>;
  private activity: any;
  private timer: number = 0;
  private index: number = 0;
  private readonly stepLabels: string[] = ['Search', 'Check order history', 'Draft the reply'];

  // The application owns the status and the steps; the primitive raises the control events.
  private stepsFor(active: number): any[] {
    return this.stepLabels.map((label: string, i: number) => ({
      label: label,
      status: i < active ? 'Completed' : i === active ? 'Active' : 'Pending'
    }));
  }

  private advance(): void {
    this.activity.setProperties({ steps: this.stepsFor(this.index) });
    this.timer = window.setTimeout(() => {
      this.index++;
      if (this.index < this.stepLabels.length) {
        this.advance();
      } else {
        this.activity.setProperties({ status: 'Completed', steps: this.stepsFor(this.index) });
      }
    }, 1500);
  }

  private start(): void {
    window.clearTimeout(this.timer);
    this.index = 0;
    this.activity.setProperties({ status: 'Queued', steps: this.stepsFor(0), startedAt: null });
    this.timer = window.setTimeout(() => {
      this.activity.setProperties({ status: 'Running', startedAt: Date.now() });
      this.advance();
    }, 1500);
  }

  public ngAfterViewInit(): void {
    this.activity = new AgentActivityPrimitive({
      agentName: 'Support agent',
      runId: 'run-1',
      queuePosition: 2,
      queueLength: 3,
      allowPause: true,
      allowStop: true,
      allowRetry: true,
      showSteps: true,
      steps: this.stepsFor(0),
      pause: () => {
        window.clearTimeout(this.timer);
        this.activity.setProperties({ status: 'Paused' });
      },
      resume: () => {
        this.activity.setProperties({ status: 'Running' });
        this.advance();
      },
      stop: () => {
        window.clearTimeout(this.timer);
        this.activity.setProperties({ status: 'Cancelled' });
      },
      retry: () => this.start()
    } as any, this.host.nativeElement as any);
    this.start();
  }

  public ngOnDestroy(): void {
    window.clearTimeout(this.timer);
    this.activity.destroy();
  }
}
```

The constructor takes the options object and an optional host element. The `as any` cast matches the UG snippet.

## Properties

### Identity and status

| Property | Type | Default | Description |
|---|---|---|---|
| `agentName` | `string` | `''` | Name of the agent. |
| `agentIconCss` | `string` | `''` | CSS classes of the agent icon. |
| `runId` | `string` | `''` | Id of the run. Echoed in every event. |
| `status` | `'Queued' \| 'Running' \| 'Waiting' \| 'Paused' \| 'Failed' \| 'Completed' \| 'Cancelled'` | `'Queued'` | Status of the run. The application sets it. |
| `waitReason` | `'Input' \| 'Approval'` | `null` | Why a waiting run is blocked. `null` uses the approval sentence. |
| `waitMessage` | `string` | `''` | Message shown while the run waits. Empty uses the sentence for `waitReason`. |
| `activity` | `string` | `''` | Current activity text. |
| `errorText` | `string` | `''` | Error message of a failed run. |
| `queuePosition` / `queueLength` | `number` | `null` | Position of the run in the queue and the queue length. |

### Timing and progress

| Property | Type | Default | Description |
|---|---|---|---|
| `startedAt` | `number` | `null` | Start time in epoch milliseconds. Used with the clock to show elapsed time. |
| `pausedAt` | `number` | `null` | Time the run was paused. |
| `pausedTotalMs` | `number` | `0` | Total paused time in milliseconds, excluded from elapsed time. |
| `durationMs` | `number` | `null` | Final duration in milliseconds. |
| `progress` | `number` | `null` | Explicit progress from 0 to 100. `null` derives it from the steps. Values outside 0 to 100 are clamped. |
| `progressText` | `string` | `''` | Text shown with the progress. |
| `showProgress` | `boolean` | `false` | Shows the progress bar and progress text. `false` hides both even when progress is known. |

### Steps and layout

| Property | Type | Default | Description |
|---|---|---|---|
| `steps` | `AgentActivityStep[]` | `[]` | Steps of the run. See [Steps](#steps). |
| `showSteps` | `boolean` | `true` | Shows the steps list. |
| `showStepDurations` | `boolean` | `true` | Shows each step's duration. |
| `layout` | `'Card' \| 'Compact'` | `'Card'` | `Card` renders the full card. `Compact` renders a one-line chip that opens the card. |
| `expanded` | `boolean` | `null` | Whether the steps list is expanded. `null` expands on a wide control and collapses on a narrow one. |
| `popupMode` | `'Auto' \| 'Popover' \| 'Sheet'` | `'Auto'` | How the compact chip opens the card. `Auto` uses a sheet on a narrow viewport and a popover otherwise. |
| `popupContainer` | `string \| HTMLElement` | `null` | Element or selector the compact surface is appended to. `null` appends it to `document.body`. |

### Controls

| Property | Type | Default | Description |
|---|---|---|---|
| `allowPause` | `boolean` | `false` | Shows Pause while the run is running or waiting, and Resume while it is paused. |
| `allowStop` | `boolean` | `false` | Shows Stop while the run is queued, running, waiting or paused. |
| `allowRetry` | `boolean` | `false` | Shows Retry only after the run has failed or been cancelled. |

### Icons

| Property | Type | Default | Description |
|---|---|---|---|
| `statusIconCss` | `{ [status: string]: string }` | `null` | Icon classes by status. |
| `stepIconCss` | `{ [status: string]: string }` | `null` | Icon classes by step status. |
| `pauseIconCss` / `resumeIconCss` / `stopIconCss` / `retryIconCss` | `string` | `''` | Icon classes of the controls. |

The UG does not document `showSteps`, `showProgress`, `showStepDurations`, `popupMode`, `popupContainer`, `allowRetry`, `pausedAt`, `pausedTotalMs` or the icon properties. They come from the source.

## Steps

Each `AgentActivityStep` child object describes one step:

| Field | Type | Default | Description |
|---|---|---|---|
| `id` | `string` | `''` | Identifier of the step. Echoed in template data; not shown. |
| `label` | `string` | `''` | Label of the step. Written as text. |
| `detail` | `string` | `''` | Detail shown under the label once the step has started. A pending step does not show it. |
| `status` | `'Pending' \| 'Active' \| 'Completed' \| 'Failed' \| 'Skipped' \| 'Cancelled'` | `'Pending'` | State of the step. `Skipped` counts as done. |
| `durationMs` | `number` | `null` | Duration of the step. `null` hides it. |

## Events

Events are set as options. Cancelable events set `cancel = true`; for the control events, cancelling tells other listeners that the request was handled and the control does not change `status`.

| Event | Args | Cancelable | Fires when |
|---|---|---|---|
| `created` | `Object` | No | The primitive has been rendered. |
| `pause` | `runId`, `status`, `cancel` | Yes | The user clicks Pause. |
| `resume` | `runId`, `status`, `cancel` | Yes | The user clicks Resume. |
| `stop` | `runId`, `status`, `cancel` | Yes | The user clicks Stop. |
| `retry` | `runId`, `status`, `cancel` | Yes | The user clicks Retry. |
| `review` | `runId`, `status`, `cancel` | Yes | The user asks to review the run. |
| `statusChange` | `runId`, `previousStatus`, `status` | No | The status changes. |
| `expandedChange` | `expanded`, `isInteracted`, `cancel` | Yes | The steps list is about to expand or collapse. `isInteracted` is `false` for a method call. |
| `opened` | `Object` | No | The compact surface opens. |
| `closed` | `Object` | No | The compact surface closes. |

## Methods

| Method | Returns | Description |
|---|---|---|
| `open()` | `void` | Opens the compact surface. Does nothing when `layout` is `Card` or the surface is already open. |
| `close()` | `void` | Closes the compact surface. Does nothing when it is not open. |
| `expand()` | `void` | Expands the steps list. Fires the cancelable `expandedChange` first. |
| `collapse()` | `void` | Collapses the steps list. Fires the cancelable `expandedChange` first. |
| `elapsedMs()` | `number \| null` | Elapsed time in milliseconds. Returns `null` when neither `durationMs` nor `startedAt` is set. |
| `progressBarValue()` | `number` | The value of the progress bar. Its comment says it returns `null` when the bar is not shown, but the declared return type is `number`. |
| `destroy()` | `void` | Destroys the control and its clock, observer, surface and buttons, and restores the host. |

## Templates

Template properties take a `string` or a `Function`. A Function receives `{ data, state, actions }` (the `PrimitiveTemplateContext` type). When a template is not set, the built-in content is rendered.

| Template | Replaces |
|---|---|
| `headerTemplate` | The header. |
| `activityTemplate` | The activity area (`activity` text). |
| `stepTemplate` | Each step. |
| `attentionTemplate` | The attention area (the source names it; check the source for when it is shown). |
| `compactTemplate` | The compact layout. |
| `footerTemplate` | The footer. |

The UG does not document these templates.

## Default Behaviour

- A new run is `status: 'Queued'`. Queue position and length are shown when set.
- Pause appears while the run is running or waiting; Resume appears while it is paused. Stop appears while the run is queued, running, waiting or paused. Retry appears only after a failure or cancellation, and only when `allowRetry` is `true`.
- Elapsed time is returned by `elapsedMs()`, which is `null` when neither `durationMs` nor `startedAt` is set. A clock tick updates the elapsed text only; it is not a property change and does not re-render the card.
- Progress is derived from the steps when `progress` is `null`.
- The control does not change `status` when Pause, Resume or Stop is clicked. The application sets the new status in the event handler.

## Edge Cases and Restrictions

- Pause, Resume, Stop and Retry are raised as events only. If you do not set `status` in the handler, the card keeps showing the old status.
- `allowPause`, `allowStop` and `allowRetry` default to `false`. The snippet sets them to `true` to show the controls.
- `progressBarValue()` is declared as returning `number`, but its comment describes a `null` return when the bar is hidden. Check `showProgress` before relying on the value.
- `progress` values outside 0 to 100 are clamped.
- `showProgress` is `false` by default, so a known `progress` is not visible until you set it to `true`.
- `expanded: null` means the default depends on the width of the control, so set it explicitly for predictable layout.
- After `destroy()` the instance must not be used. Clear timers first, as the UG snippet does.

## Best Practices

- Update `status` and `steps` together in one `setProperties()` call so the card does not show a new status with old steps.
- Set `startedAt` when the run starts and `durationMs` when it ends, so elapsed time and step durations are consistent.
- Use `waitReason` with `waitMessage` for a run that waits for approval or input, so the user knows what it is waiting for.
- Use `Compact` for a run that sits beside a conversation, and `Card` when the run is the main focus.
- Use [Agent Trace](agent-trace.md) for the detailed operations; keep this card to the summary.

## Related

- [Agent Trace](agent-trace.md) shows the operations of a run.
- [Multi-Agent Activity](../multi-agent-activity.md) describes how the built-in AI AssistView shows several agents.
- [Tool Call](tool-call.md) shows a single tool call.
- [Assist View Basics](../assist-view-basics.md) describes the AI AssistView that the primitives sit beside.
