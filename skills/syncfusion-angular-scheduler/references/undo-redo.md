# Undo and Redo

Let users revert and re-apply add, edit, delete, drag, resize and clipboard changes in the Scheduler. The Scheduler keeps two stacks, one for undo and one for redo. The application reads them to show the history and to enable or disable the buttons.

**Package**: `@syncfusion/ej2-angular-schedule`

---

## Table of Contents

- [When to Read This Reference](#when-to-read-this-reference)
- [How Undo and Redo Work](#how-undo-and-redo-work)
- [Module Injection](#module-injection)
- [Configuration](#configuration)
- [API Reference](#api-reference)
- [Events](#events)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Minimal Working Sample](#minimal-working-sample)
- [Common Scenarios and Best Practices](#common-scenarios-and-best-practices)
- [Hallucination Prevention (for AI Assistants)](#hallucination-prevention-for-ai-assistants)

---

## When to Read This Reference

Read this reference when you need to:
- Add Undo, Redo, Undo All and Redo All controls to a Scheduler
- Show the actions that can be undone or redone
- Limit the size of the history
- Clear the history after the user saves changes

---

## How Undo and Redo Work

- Each successful add, edit or delete records one transaction. The transaction holds the added, changed (before and after) and deleted records.
- `undo()` reverts the latest transaction and moves it to the redo stack. `redo()` re-applies the latest reverted transaction and moves it back.
- A new change clears the redo stack.
- Undo and redo write through the data source again, so they work with local and remote data.
- `historyLimit` drops the oldest actions when the limit is reached.

---

## Module Injection

Inject the `UndoRedo` module. Without it, `undo()`, `redo()` and the history methods do nothing, and `getUndoRedoHistory()` returns empty stacks.

```typescript
import { ScheduleComponent, UndoRedo } from '@syncfusion/ej2-angular-schedule';

ScheduleComponent.Inject(UndoRedo);
```

The `UndoRedo` module is created only when `undoRedoSettings.enable` is `true` at render time. The TypeScript demo injects it in the same way: `Schedule.Inject(..., UndoRedo)`.

---

## Configuration

### `undoRedoSettings` (UndoRedoSettings)

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `enable` | `boolean` | `false` | Turns on undo and redo. |
| `historyLimit` | `number` | `100` | The maximum number of actions in the history. `0` keeps an unlimited history. |

```typescript
public undoRedoSettings: UndoRedoSettingsModel = { enable: true, historyLimit: 50 };
```

Changing `enable` or `historyLimit` at run time applies immediately. Turning `enable` off clears the history.

---

## API Reference

| Member | Returns | Description |
|--------|---------|-------------|
| `undo()` | `void` | Reverts the last action. |
| `redo()` | `void` | Re-applies the last reverted action. |
| `undoAll()` | `void` | Reverts every action in the undo stack. |
| `redoAll()` | `void` | Re-applies every action in the redo stack. |
| `clearUndoRedoHistory()` | `void` | Clears both stacks. |
| `getUndoRedoHistory()` | `UndoRedoHistory` | Returns `{ undoStack, redoStack }`. The most recent action is the last item of each stack. |

The first four methods work only when `undoRedoSettings.enable` is `true` and the `UndoRedo` module is injected.

### `UndoRedoHistory`

| Field | Type | Description |
|-------|------|-------------|
| `undoStack` | `UndoRedoTransaction[]` | Actions that can be undone. The next action to undo is the last item. |
| `redoStack` | `UndoRedoTransaction[]` | Actions that can be redone. The next action to redo is the last item. |

### `UndoRedoTransaction`

| Field | Type | Description |
|-------|------|-------------|
| `addedRecords` | `Record<string, any>[]` | Records added by the action. |
| `changedRecords` | `{ before, after }[]` | Changed records, with their state before and after the action. |
| `deletedRecords` | `Record<string, any>[]` | Records deleted by the action. |

---

## Events

Undo and redo raise `actionBegin` and `actionComplete`. Use the `requestType` to tell them apart from normal edits.

| `requestType` | Raised by |
|---------------|-----------|
| `eventCreated`, `eventChanged`, `eventRemoved` | A normal add, edit or delete. |
| `undoAction` | `undo()` or `undoAll()` (keyboard too). |
| `redoAction` | `redo()` or `redoAll()` (keyboard too). |

The history is updated before `actionComplete` fires, so the handler can read `getUndoRedoHistory()` at that point. Update your counts and button states there.

```typescript
public onActionComplete(args: ActionEventArgs): void {
  if (['eventCreated', 'eventChanged', 'eventRemoved', 'undoAction', 'redoAction'].indexOf(args.requestType) > -1) {
    this.refreshHistory();
  }
}

private refreshHistory(): void {
  const history: UndoRedoHistory = this.scheduleObj.getUndoRedoHistory();
  this.undoCount = history.undoStack.length;
  this.redoCount = history.redoStack.length;
}
```

---

## Keyboard Shortcuts

When `allowKeyboardInteraction` is enabled:

| Shortcut | Action |
|----------|--------|
| `Ctrl+Z` (`Cmd+Z` on Mac) | Undo |
| `Ctrl+Y` or `Ctrl+Shift+Z` | Redo |

---

## Minimal Working Sample

```typescript
import { Component, ViewChild } from '@angular/core';
import {
  ScheduleComponent, ScheduleModule, UndoRedo, ActionEventArgs, UndoRedoHistory,
  UndoRedoSettingsModel, EventSettingsModel, View, DayService, WeekService, WorkWeekService, MonthService
} from '@syncfusion/ej2-angular-schedule';

ScheduleComponent.Inject(UndoRedo);

@Component({
  selector: 'app-undo-redo',
  standalone: true,
  imports: [ScheduleModule],
  providers: [DayService, WeekService, WorkWeekService, MonthService],
  template: `
    <div class="undo-redo-toolbar">
      <button class="e-btn" [disabled]="undoCount === 0" (click)="scheduleObj.undo()">
        Undo <span>{{ undoCount }}</span>
      </button>
      <button class="e-btn" [disabled]="redoCount === 0" (click)="scheduleObj.redo()">
        Redo <span>{{ redoCount }}</span>
      </button>
      <button class="e-btn e-flat" [disabled]="undoCount === 0 && redoCount === 0"
        (click)="scheduleObj.clearUndoRedoHistory(); refreshHistory()">
        Clear History
      </button>
    </div>

    <ejs-schedule #scheduleObj width="100%" height="650px"
      [selectedDate]="selectedDate" currentView="Week" [views]="views"
      [undoRedoSettings]="undoRedoSettings" [eventSettings]="eventSettings"
      (actionComplete)="onActionComplete($event)">
    </ejs-schedule>
  `
})
export class UndoRedoComponent {
  @ViewChild('scheduleObj') public scheduleObj!: ScheduleComponent;

  public selectedDate: Date = new Date(2024, 0, 15);
  public views: View[] = ['Day', 'Week', 'WorkWeek', 'Month'];
  public undoRedoSettings: UndoRedoSettingsModel = { enable: true, historyLimit: 100 };
  public eventSettings: EventSettingsModel = { dataSource: [] };

  public undoCount: number = 0;
  public redoCount: number = 0;

  public onActionComplete(args: ActionEventArgs): void {
    if (['eventCreated', 'eventChanged', 'eventRemoved', 'undoAction', 'redoAction'].indexOf(args.requestType) > -1) {
      this.refreshHistory();
    }
  }

  public refreshHistory(): void {
    const history: UndoRedoHistory = this.scheduleObj.getUndoRedoHistory();
    this.undoCount = history.undoStack.length;
    this.redoCount = history.redoStack.length;
  }
}
```

The sample calls the Scheduler methods directly from the template. The demo in the source uses the same methods from click handlers.

---

## Common Scenarios and Best Practices

### Show what each step changes

Read `undoStack` and `redoStack` from `getUndoRedoHistory()`. Each transaction lists the added, changed and deleted records, so you can build a readable label for each step.

### Clear the history after a save

Call `clearUndoRedoHistory()` after the user saves to the server. Otherwise undo can revert a change the server already holds.

### Limit memory use

Set `historyLimit` to a number that fits your data size. `0` keeps every action, which can use a lot of memory on long sessions.

---

## Hallucination Prevention (for AI Assistants)

- The settings property is `undoRedoSettings` with `enable` and `historyLimit`. Do not invent `enableUndoRedo` or `undoRedoLimit` as Scheduler properties.
- The methods are `undo`, `redo`, `undoAll`, `redoAll`, `clearUndoRedoHistory` and `getUndoRedoHistory`.
- Inject `UndoRedo` with `ScheduleComponent.Inject(UndoRedo)` for Angular.
- Count the stacks through `getUndoRedoHistory()`. The Scheduler has no `undoCount` property.
- The request types are `undoAction` and `redoAction`.
