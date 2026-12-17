# Drag Limitation (Event Drag Restriction)

Limit what a drag can change when resources are grouped. A restricted event can move only in time, or only between resources. The setting is `eventDragRestriction`.

**Package**: `@syncfusion/ej2-angular-schedule`

---

## Table of Contents

- [When to Read This Reference](#when-to-read-this-reference)
- [How the Restriction Works](#how-the-restriction-works)
- [Configuration](#configuration)
- [Behaviour by View](#behaviour-by-view)
- [Events](#events)
- [Interaction with Other Options](#interaction-with-other-options)
- [Minimal Working Sample](#minimal-working-sample)
- [Common Scenarios and Best Practices](#common-scenarios-and-best-practices)
- [Hallucination Prevention (for AI Assistants)](#hallucination-prevention-for-ai-assistants)

---

## When to Read This Reference

Read this reference when you need to:
- Let users move an event in time, but keep it in its own resource row or column
- Let users move an event between resources, but keep its start and end time
- Understand how this differs from `allowDragAndDrop = false`

---

## How the Restriction Works

The Scheduler applies the limit while the user drags, not only on drop. The clone of the event stays on the allowed axis, so the user does not see a move that will be rejected.

| Value | What the user can do |
|-------|----------------------|
| `'None'` | Move in time and across resources. This is the current behaviour, and the default. |
| `'Resource'` | Move across resources only. Start and end time do not change. |
| `'Time'` | Move in time only. The event stays in its resource row or column. |

The restriction applies only when resources are grouped (`group.resources` is not empty). Without grouping, every value acts as `'None'`.

---

## Configuration

### `eventDragRestriction`

Type: `EventDragRestriction`, which is `'None' | 'Resource' | 'Time'`. Default: `'None'`.

```typescript
public eventDragRestriction: EventDragRestriction = 'Time';
```

The value is read at the start of each drag, so a change applies to the next drag without a refresh.

An unknown string behaves like `'None'`.

### Relation to `allowDragAndDrop`

`allowDragAndDrop` stays the master switch. When it is `false`, no drag happens, whatever `eventDragRestriction` holds.

| `allowDragAndDrop` | `eventDragRestriction` | Result |
|--------------------|------------------------|--------|
| `true` | `'None'` | Full drag. |
| `true` | `'Resource'` or `'Time'` | Limited drag, grouped Scheduler only. |
| `false` | any value | No drag. |

---

## Behaviour by View

| View (grouped by resource) | `'Resource'` | `'Time'` |
|----------------------------|--------------|----------|
| Timeline Day, Week, Work Week, Month | The clone moves to another resource row. Its horizontal position stays on the original time. | The clone moves in time. It stays in the original row. |
| Day, Week, Work Week | The clone moves to the same date and time in another resource column. | The clone moves in time. It stays in the original column. |
| Month | The clone moves to the same date in another resource. A multi-day span keeps its length. | The clone moves within the original resource. |

Other rules:

- With two or more resource levels, "resource" means every level. A move that keeps the leaf group index keeps all levels.
- An event assigned to several resources keeps all its assignments.
- An all-day event can change resource in the Month view and the all-day row. Its dates and all-day flag do not change.
- A pointer over another resource while the event is restricted to `'Time'` does not make the clone jump. The clone stays in the original lane.

---

## Events

No new event. The existing drag events carry the limited result:

| Event | Behaviour under a restriction |
|-------|-------------------------------|
| `dragStart` | Fires as usual. The restriction does not stop it. |
| `drag` | `startTime`, `endTime` and `groupIndex` show the limited values. They never show a value the user cannot reach. |
| `dragStop` | `data` holds the limited result. You can still set `cancel`. |

For a rule about one event, such as "only events with `IsLocked: true` stay put", cancel in `dragStart` instead. A per-event rule is not part of `eventDragRestriction`.

---

## Interaction with Other Options

| Option | Effect |
|--------|--------|
| Resize | Not affected. |
| `allowMultiDrag` | The limit applies to every selected event. |
| Recurring events | The edit-series prompt appears as usual. |
| Date navigation during drag | With `'Resource'`, the date cannot change, so navigation during drag has no effect. |
| `eventDragArea` | Not changed. A drop into another Scheduler or outside this one does not apply the restriction, because there is no cell here to compare. |
| Read-only events (`isReadonly`) | Never drag, as before. |
| `dragWithinRange` | Unchanged. |
| Virtual scroll, fixed rows | The limit works by group index, so it holds after scrolling. |

---

## Minimal Working Sample

```typescript
import { Component } from '@angular/core';
import {
  ScheduleModule, EventDragRestriction, GroupModel, ResourcesModel, EventSettingsModel,
  TimelineViewsService, DragAndDropService, ResizeService, TimelineViews, DragAndDrop, Resize, ScheduleComponent
} from '@syncfusion/ej2-angular-schedule';

ScheduleComponent.Inject(TimelineViews, DragAndDrop, Resize);

@Component({
  selector: 'app-drag-limit',
  standalone: true,
  imports: [ScheduleModule],
  providers: [TimelineViewsService, DragAndDropService, ResizeService],
  template: `
    <ejs-schedule width="100%" height="550px" currentView="TimelineWeek"
      [selectedDate]="selectedDate" [group]="group" [resources]="resources"
      [eventDragRestriction]="eventDragRestriction" [eventSettings]="eventSettings">
    </ejs-schedule>
  `
})
export class DragLimitComponent {
  public selectedDate: Date = new Date(2024, 0, 15);
  public group: GroupModel = { resources: ['Rooms'] };
  public eventDragRestriction: EventDragRestriction = 'Time';

  public resources: ResourcesModel[] = [
    {
      field: 'RoomId', title: 'Room', name: 'Rooms', textField: 'RoomName', idField: 'Id',
      dataSource: [
        { Id: 1, RoomName: 'Boardroom' },
        { Id: 2, RoomName: 'Studio' }
      ]
    }
  ];

  public eventSettings: EventSettingsModel = {
    dataSource: [
      {
        Id: 1, Subject: 'Board meeting',
        StartTime: new Date(2024, 0, 15, 10, 0), EndTime: new Date(2024, 0, 15, 11, 0),
        RoomId: 1
      }
    ]
  };
}
```

With `'Time'`, the user can move the board meeting to another hour, but not to the Studio row.

---

## Common Scenarios and Best Practices

### Keep a room booking in its room

Use `'Time'`. Users can reschedule the slot, and the room assignment stays as booked.

### Let staff move between teams without changing their hours

Use `'Resource'`. Shift changes keep the same hours.

### Lock some events completely

Use `dragStart` with `args.cancel = true` for those events. `eventDragRestriction` applies to the whole Scheduler, not to one event.

---

## Hallucination Prevention (for AI Assistants)

- The property is `eventDragRestriction`. Do not invent `allowTimeDrag`, `allowResourceDrag` or an `eventDrag` object.
- The values are only `'None'`, `'Resource'` and `'Time'`.
- The restriction works only with grouped resources.
- To stop all dragging, use `allowDragAndDrop: false`. Do not use `eventDragRestriction` for that.
