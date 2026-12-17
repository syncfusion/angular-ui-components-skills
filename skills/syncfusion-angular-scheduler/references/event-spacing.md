# Event Spacing

Control the space between events, and the space reserved before and after the events of a track, in the Scheduler. Use `eventSpacing` to set the values for the whole component, and `views[i].eventSpacing` to override them for one view.

**Package**: `@syncfusion/ej2-angular-schedule`

---

## Table of Contents

- [When to Read This Reference](#when-to-read-this-reference)
- [How Event Spacing Works](#how-event-spacing-works)
- [Configuration](#configuration)
- [Resolution Order](#resolution-order)
- [Minimal Working Sample](#minimal-working-sample)
- [Validation Rules](#validation-rules)
- [Common Scenarios and Best Practices](#common-scenarios-and-best-practices)
- [Hallucination Prevention (for AI Assistants)](#hallucination-prevention-for-ai-assistants)

---

## When to Read This Reference

Read this reference when you need to:
- Add space between side-by-side events in Day, Week or WorkWeek views
- Add space between stacked events in the all-day row, Month or Timeline views
- Reserve space before the first or after the last event of a track
- Use a different spacing for one view than for the rest of the Scheduler

---

## How Event Spacing Works

A **track** is one line of events along the stacking axis:

- In Day, Week and WorkWeek views, a track is a day column. The stacking axis runs across the column, so `gap` separates overlapping events side by side.
- In the all-day row, Month and Timeline views, a track is a row of events (a level). The stacking axis runs down the track, so `gap` separates events stacked on top of each other.

Spacing never moves an event on the time axis. The three fields work as follows:

| Field | Meaning |
|-------|---------|
| `gap` | Space between two adjacent events. It is never added before the first or after the last event. |
| `leadingSpace` | Space reserved before the first column or level of a track. |
| `trailingSpace` | Space reserved after the last column or level. It stays free when the track is full, and it is reserved after the "more" indicator when one is shown. |

Each field accepts `null`. A `null` field uses the built-in space of the view.

The space belongs to the cell beneath it. A click, tap or drop inside the space acts on that cell.

The Agenda, Year and MonthAgenda views ignore event spacing.

---

## Configuration

### `eventSpacing` (component level)

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `eventSpacing.gap` | `number \| null` | `null` | Pixels between two adjacent events. |
| `eventSpacing.leadingSpace` | `number \| null` | `null` | Pixels reserved before the first column or level. |
| `eventSpacing.trailingSpace` | `number \| null` | `null` | Pixels reserved after the last column or level. |

### `views[i].eventSpacing` (view level)

Each view option accepts the same three fields. A field set on the view overrides the component value for that view only. A field left unset on the view falls back to the component value. A field unset at both levels uses the built-in space.

The view-level setting applies to `Day`, `Week`, `WorkWeek`, `Month`, `TimelineDay`, `TimelineWeek`, `TimelineWorkWeek`, `TimelineMonth` and `TimelineYear`.

---

## Resolution Order

For each field, the Scheduler resolves the value in this order:

1. The view value (`views[i].eventSpacing`), including a zoom preset value.
2. The component value (`eventSpacing`).
3. `null`, which means the built-in space of the view.

When you read spacing back, check the view value first, then the component value. Remember that the Agenda, Year and MonthAgenda views ignore spacing.

---

## Minimal Working Sample

```typescript
import { Component } from '@angular/core';
import {
  ScheduleModule,
  EventSpacingModel,
  ViewsModel,
  DayService,
  WeekService,
  MonthService
} from '@syncfusion/ej2-angular-schedule';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [ScheduleModule],
  providers: [DayService, WeekService, MonthService],
  template: `
    <ejs-schedule
      width="100%"
      height="550px"
      [selectedDate]="selectedDate"
      [currentView]="currentView"
      [views]="views"
      [eventSpacing]="eventSpacing"
      [eventSettings]="eventSettings">
    </ejs-schedule>
  `
})
export class AppComponent {
  public selectedDate: Date = new Date(2024, 0, 15);
  public currentView: string = 'Week';

  // Component-level spacing for every view that does not override it
  public eventSpacing: EventSpacingModel = {
    gap: 4,
    leadingSpace: 8,
    trailingSpace: 8
  };

  // The Month view uses a larger gap than the component value
  public views: ViewsModel[] = [
    { option: 'Day' },
    { option: 'Week' },
    { option: 'Month', eventSpacing: { gap: 6 } }
  ];

  public eventSettings: object = {
    dataSource: [
      {
        Id: 1,
        Subject: 'Design review',
        StartTime: new Date(2024, 0, 15, 10, 0),
        EndTime: new Date(2024, 0, 15, 11, 0)
      },
      {
        Id: 2,
        Subject: 'Sprint planning',
        StartTime: new Date(2024, 0, 15, 10, 30),
        EndTime: new Date(2024, 0, 15, 11, 30)
      }
    ]
  };
}
```

In this sample the two overlapping events in the Week view are separated by 4 px. The Month view uses a gap of 6 px, and the leading and trailing spaces of the Month view come from the built-in values because the view-level object does not set them.

---

## Validation Rules

- A value must be `null` or a finite number greater than or equal to `0`.
- A finite non-negative numeric string is converted to a number.
- Any other value (negative, `NaN`, infinite, or another type) is treated as `0`.

---

## Common Scenarios and Best Practices

### Separate overlapping events in a dense Week view

Set `gap` at the component level. Keep `leadingSpace` and `trailingSpace` at `null` so each view keeps its own edge spacing.

### Give the Month view tighter stacking

Set `views[i].eventSpacing.gap` for the Month view only. Leave the component value for the other views.

### Keep clicks reliable in the reserved space

The reserved space belongs to the cell beneath it. Do not place interactive controls in the reserved area, because a click there acts on the cell, not on the control.

---

## Hallucination Prevention (for AI Assistants)

- Use the names `eventSpacing`, `gap`, `leadingSpace` and `trailingSpace`. Do not invent `spacing`, `margin` or `padding` properties.
- Spacing is set through `eventSpacing` (component) or `views[i].eventSpacing` (view). It is not a CSS property you set on events.
- Spacing does not apply to the Agenda, Year or MonthAgenda views.
- Spacing does not change event times or durations. Use event data for that.
