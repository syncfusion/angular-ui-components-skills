# Event Placement

Choose how the Scheduler places events inside a day cell. `Exact` positions and sizes each event from its true start and end time. `Slot` makes each event fill the time slots it touches.

**Package**: `@syncfusion/ej2-angular-schedule`

---

## Table of Contents

- [When to Read This Reference](#when-to-read-this-reference)
- [Placement Modes](#placement-modes)
- [Configuration](#configuration)
- [Default Behaviour by View](#default-behaviour-by-view)
- [Minimal Working Sample](#minimal-working-sample)
- [Common Scenarios and Best Practices](#common-scenarios-and-best-practices)
- [Hallucination Prevention (for AI Assistants)](#hallucination-prevention-for-ai-assistants)

---

## When to Read This Reference

Read this reference when you need to:
- Show events at their exact start and end minute inside a timeline cell
- Make every event fill its time slots, so short events remain easy to click
- Use a different placement for one view than for the rest of the Scheduler
- Explain why an event looks shorter or longer than its duration

---

## Placement Modes

| Value | Behaviour |
|-------|-----------|
| `Exact` | The event starts at its `StartTime` and ends at its `EndTime`, measured within the cell. |
| `Slot` | The event fills every time slot that it touches, so it rounds out to whole slots. |

The two modes change only the drawn position and size. The event data, the time range and the drag and resize behaviour keep the real times.

---

## Configuration

### `eventSettings.placement` (component level)

```typescript
public eventSettings: EventSettingsModel = {
  dataSource: events,
  placement: 'Exact'
};
```

Type: `'Exact' | 'Slot'`. Default: not set. When not set, the default depends on the view (see below).

### `views[i].eventPlacement` (view level)

A value set on a view overrides `eventSettings.placement` for that view.

```typescript
public views: ViewsModel[] = [
  { option: 'TimelineDay', eventPlacement: 'Exact' },
  { option: 'Week', eventPlacement: 'Slot' }
];
```

The view-level `eventPlacement` applies to the timeline views and the Month view. The Day, Week and WorkWeek views use `eventSettings.placement` only.

---

## Default Behaviour by View

When `placement` is not set:

- `TimelineDay`, `TimelineWeek` and `TimelineWorkWeek` with a time scale use `Exact`.
- Every other applicable view uses `Slot`.

The rule for the timeline views applies only when the view shows a time scale.

---

## Minimal Working Sample

```typescript
import { Component } from '@angular/core';
import {
  ScheduleModule,
  EventSettingsModel,
  ViewsModel,
  DayService,
  WeekService,
  TimelineViewsService
} from '@syncfusion/ej2-angular-schedule';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [ScheduleModule],
  providers: [DayService, WeekService, TimelineViewsService],
  template: `
    <ejs-schedule
      width="100%"
      height="550px"
      currentView="TimelineDay"
      [selectedDate]="selectedDate"
      [views]="views"
      [eventSettings]="eventSettings">
    </ejs-schedule>
  `
})
export class AppComponent {
  public selectedDate: Date = new Date(2024, 0, 15);

  public views: ViewsModel[] = [
    { option: 'Day' },
    { option: 'TimelineDay', eventPlacement: 'Exact' },
    { option: 'Week', eventPlacement: 'Slot' }
  ];

  public eventSettings: EventSettingsModel = {
    dataSource: [
      {
        Id: 1,
        Subject: 'Patient check-in',
        StartTime: new Date(2024, 0, 15, 9, 10),
        EndTime: new Date(2024, 0, 15, 9, 40)
      }
    ],
    placement: 'Slot'
  };
}
```

In the `TimelineDay` view the event starts at 9:10 and ends at 9:40. In the `Day` view, which uses `eventSettings.placement`, the event fills the slots it touches.

---

## Common Scenarios and Best Practices

### Show exact times in a timeline

Set `views[i].eventPlacement: 'Exact'` on the timeline view. Use `Slot` for the Month view when you want events to fill cells evenly.

### Keep short events clickable

Use `Slot` when events are short. A slot fills its full height, which gives a bigger click target than an exact sliver.

### Keep one placement across the Scheduler

Set `eventSettings.placement` only and do not set view-level values. Each view then uses the same mode.

---

## Hallucination Prevention (for AI Assistants)

- The property is `placement` on `eventSettings` and `eventPlacement` on a view. Do not invent `eventPlacement` at the root.
- Valid values are only `'Exact'` and `'Slot'`.
- `spannedEventPlacement` is a different option. It controls where events longer than 24 hours render (`AllDayRow` or `TimeSlot`). Do not confuse it with `placement`.
- Placement changes drawing only. It does not change event times.
