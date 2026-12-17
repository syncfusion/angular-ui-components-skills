# Timeline Zoom

Let users switch a Timeline view between zoom levels, such as hourly and daily scales, with `Ctrl + Mouse Wheel` or a two-finger pinch. You define the zoom levels as presets in `zoomLevels`, and the Scheduler keeps the date under the pointer in place while it zooms.

**Package**: `@syncfusion/ej2-angular-schedule`

---

## Table of Contents

- [When to Read This Reference](#when-to-read-this-reference)
- [How Timeline Zoom Works](#how-timeline-zoom-works)
- [Configuration](#configuration)
- [Zoom Presets](#zoom-presets)
- [User Interaction](#user-interaction)
- [Events](#events)
- [Minimal Working Sample](#minimal-working-sample)
- [Common Scenarios and Best Practices](#common-scenarios-and-best-practices)
- [Hallucination Prevention (for AI Assistants)](#hallucination-prevention-for-ai-assistants)

---

## When to Read This Reference

Read this reference when you need to:
- Let users zoom a timeline in and out without a toolbar control
- Define a set of zoom presets, from broad to fine
- Choose the starting zoom level
- Track zoom changes in `actionBegin` and `actionComplete`

---

## How Timeline Zoom Works

- Zoom is on when `zoomLevels` is not empty. The default `[]` turns zoom off.
- Each preset is a view definition with a `key`. Selecting a preset rebuilds the timeline with that preset's settings, such as its `option` and its `ViewsModel` fields.
- `zoomLevels[0]` is the broadest preset and the last item is the finest. The order matters for `Ctrl + Mouse Wheel` and pinch.
- The Scheduler keeps the date under the pointer (or the midpoint of the pinch) in place while the layout changes.
- Timeline Zoom is built into the Scheduler. It is not a service you inject.

---

## Configuration

### `zoomLevels` (ZoomLevel[])

Each preset extends `ViewsModel` and adds these fields:

| Field | Type | Description |
|-------|------|-------------|
| `key` | `string` | Stable identifier. Select the preset by this value. |
| `option` | `TimelineView` | The timeline sub-view the preset activates: `'TimelineDay'`, `'TimelineWeek'`, `'TimelineWorkWeek'`, `'TimelineMonth'` or `'TimelineYear'`. |

Any other `ViewsModel` property (for example `timeScale`, `cellWidth`, `interval`) applies to that preset.

### `zoomLevel` (string | null)

The key of the active preset. Default: `null`.

- When `zoomLevel` is not set, the first valid preset is selected during `preRender`.
- When `zoomLevel` is set to a key that matches no preset, the Scheduler logs a non-fatal warning and uses the first valid preset.

---

## Zoom Presets

```typescript
public zoomLevels: ZoomLevel[] = [
  { key: 'month', option: 'TimelineMonth' },
  { key: 'week', option: 'TimelineWeek', timeScale: { enable: true, interval: 1440 } },
  { key: 'day', option: 'TimelineDay', timeScale: { enable: true, interval: 60, slotCount: 2 } },
  { key: 'hour', option: 'TimelineDay', timeScale: { enable: true, interval: 60, slotCount: 4 }, cellWidth: 120 }
];
```

Order the presets from the broadest span to the finest. Use the `key` values in `zoomLevel` and in the zoom events.

---

## User Interaction

| Input | Effect |
|-------|--------|
| `Ctrl + Mouse Wheel` on the timeline | Moves one preset finer or broader, anchored at the pointer. |
| Two-finger pinch on a touch device | Moves between presets, anchored at the pinch midpoint. |

The zoom changes the layout and the time range. It does not change event data.

---

## Events

Zoom runs through the action lifecycle. Use `actionBegin` before the change and `actionComplete` after the layout rebuilds. Both receive a `requestType` of `'zoomChange'`.

| Argument | Set when | Description |
|----------|----------|-------------|
| `requestType` | Always | `'zoomChange'` for a zoom change. |
| `previousLevel` | `zoomChange` | The key of the preset before the change. |
| `currentLevel` | `zoomChange` | The key of the preset after the change. |

```typescript
public onActionComplete(args: ActionEventArgs): void {
  if (args.requestType === 'zoomChange') {
    console.log(`Zoom changed from ${args.previousLevel} to ${args.currentLevel}`);
  }
}
```

Bind the events in the template: `(actionBegin)="onActionBegin($event)"` and `(actionComplete)="onActionComplete($event)"`.

---

## Minimal Working Sample

```typescript
import { Component } from '@angular/core';
import {
  ScheduleModule,
  ZoomLevel,
  ActionEventArgs,
  EventSettingsModel,
  TimelineViewsService,
  TimelineMonthService
} from '@syncfusion/ej2-angular-schedule';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [ScheduleModule],
  providers: [TimelineViewsService, TimelineMonthService],
  template: `
    <ejs-schedule
      width="100%"
      height="550px"
      [selectedDate]="selectedDate"
      [zoomLevels]="zoomLevels"
      [zoomLevel]="zoomLevel"
      [eventSettings]="eventSettings"
      (actionComplete)="onActionComplete($event)">
    </ejs-schedule>
  `
})
export class AppComponent {
  public selectedDate: Date = new Date(2024, 0, 15);

  public zoomLevels: ZoomLevel[] = [
    { key: 'week', option: 'TimelineWeek' },
    { key: 'day', option: 'TimelineDay', timeScale: { enable: true, interval: 60, slotCount: 2 } },
    { key: 'hour', option: 'TimelineDay', timeScale: { enable: true, interval: 60, slotCount: 4 }, cellWidth: 120 }
  ];

  public zoomLevel: string = 'day';

  public eventSettings: EventSettingsModel = {
    dataSource: [
      {
        Id: 1,
        Subject: 'Build deploy',
        StartTime: new Date(2024, 0, 15, 9, 0),
        EndTime: new Date(2024, 0, 15, 11, 0)
      }
    ]
  };

  public onActionComplete(args: ActionEventArgs): void {
    if (args.requestType === 'zoomChange') {
      console.log(args.previousLevel, '->', args.currentLevel);
    }
  }
}
```

Add `TimelineWeekService` and `TimelineDayService` providers only when the view options you use need them. `TimelineViewsService` covers the timeline day, week and work week views.

---

## Common Scenarios and Best Practices

### Start at a fine scale for detailed scheduling

Set `zoomLevel` to the key of the finest preset that the user needs first.

### Keep the zoom presets short

Use four to six presets. Each preset rebuilds the timeline, so many presets add choices without adding value.

### Save the zoom level with the user's state

Read `zoomLevel` in `actionComplete` for `zoomChange`, store the `currentLevel` key, and set `zoomLevel` on the next load.

---

## Hallucination Prevention (for AI Assistants)

- Presets are in `zoomLevels`, and the active one is `zoomLevel` (a key string). Do not invent `zoomPresets` or `zoomLevelIndex`.
- Each preset `option` must be a timeline view: `TimelineDay`, `TimelineWeek`, `TimelineWorkWeek`, `TimelineMonth` or `TimelineYear`.
- Zoom events use `actionBegin` and `actionComplete` with `requestType` `'zoomChange'`. Do not invent a `zoomChanged` event.
- Timeline Zoom has no service to inject.
