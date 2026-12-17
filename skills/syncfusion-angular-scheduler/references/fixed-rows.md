# Fixed Rows

Keep selected resource rows at the top of a timeline view, in a fixed region that stays visible while the rest of the content scrolls. Fixed rows are off by default. You turn them on with `group.fixedRows.enable`, and you inject the `FixedRowsService` only when you use them.

**Package**: `@syncfusion/ej2-angular-schedule`

---

## Table of Contents

- [When to Read This Reference](#when-to-read-this-reference)
- [How Fixed Rows Work](#how-fixed-rows-work)
- [Configuration](#configuration)
- [Module Injection](#module-injection)
- [Minimal Working Sample](#minimal-working-sample)
- [Pinning and Unpinning from a Template](#pinning-and-unpinning-from-a-template)
- [Events](#events)
- [Methods](#methods)
- [Common Scenarios and Best Practices](#common-scenarios-and-best-practices)
- [Hallucination Prevention (for AI Assistants)](#hallucination-prevention-for-ai-assistants)

---

## When to Read This Reference

Read this reference when you need to:
- Pin important resource rows (for example, a shared room or a lead engineer) above the scrolling rows
- Mark resource rows as fixed from the data with `fixedField`
- Let users pin and unpin rows from the resource header
- Customize the separator between the fixed region and the scrolling region
- Read which rows are fixed at runtime

---

## How Fixed Rows Work

- Fixed rows appear in a region at the top of the content area. The region does not scroll vertically with the rest of the rows.
- A fixed row takes its whole subtree with it. If a parent row is fixed, its child rows move with it.
- At least one row always stays in the scrolling region.
- Fixed rows lay out in the Timeline Day, Timeline Week, Timeline Work Week and Timeline Month views, and in the vertical orientation of the Timeline Year view.
- The fixed state is kept when `enable` is `false`, but it has no layout effect until `enable` is `true`.

---

## Configuration

### `group.fixedRows` (FixedRowsSettings)

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `enable` | `boolean` | `false` | Turns on the fixed region in the view. Requires the `FixedRowsService`. |
| `showSeparator` | `boolean` | `true` | Shows the separator between the fixed region and the scrolling region. The separator appears only while at least one fixed row is visible. |
| `separatorTemplate` | `string \| Function` | `null` | Replaces the separator with one full-width strip. |
| `separatorPanelTemplate` | `string \| Function` | `null` | Template for the panel part of the strip, under the resource column. This part does not scroll horizontally. |
| `separatorTimeTemplate` | `string \| Function` | `null` | Template for the time part of the strip, under the time slots. This part scrolls horizontally with the time axis. |

### `resources[i].fixedField`

Maps a field in the resource data that says whether the row is fixed by default. Default: `'Fixed'`.

The Scheduler reads this field and never writes the fixed state back to your data.

```typescript
public group: GroupModel = {
  resources: ['Rooms'],
  fixedRows: { enable: true, showSeparator: true }
};

public resources: ResourcesModel[] = [
  {
    field: 'RoomId',
    title: 'Room',
    name: 'Rooms',
    dataSource: roomData,
    textField: 'RoomName',
    idField: 'Id',
    fixedField: 'Pinned'
  }
];
```

Each room record then needs a `Pinned` field, for example `{ Id: 1, RoomName: 'Boardroom', Pinned: true }`.

---

## Module Injection

Inject `FixedRowsService` in `providers` only when you set `group.fixedRows.enable` to `true`, and keep the injection in the same component.

- Without the service, the Scheduler logs a development warning and `getFixedResources()` returns an empty array.
- Injecting the service when fixed rows are off adds code that never runs. Do not add it by default.

```typescript
import { FixedRowsService } from '@syncfusion/ej2-angular-schedule';

@Component({
  providers: [TimelineViewsService, FixedRowsService]
})
```

---

## Minimal Working Sample

```typescript
import { Component } from '@angular/core';
import {
  ScheduleModule,
  GroupModel,
  ResourcesModel,
  EventSettingsModel,
  TimelineViewsService,
  FixedRowsService
} from '@syncfusion/ej2-angular-schedule';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [ScheduleModule],
  providers: [TimelineViewsService, FixedRowsService],
  template: `
    <ejs-schedule
      width="100%"
      height="550px"
      currentView="TimelineWeek"
      [selectedDate]="selectedDate"
      [group]="group"
      [resources]="resources"
      [eventSettings]="eventSettings">
    </ejs-schedule>
  `
})
export class AppComponent {
  public selectedDate: Date = new Date(2024, 0, 15);

  public group: GroupModel = {
    resources: ['Rooms'],
    fixedRows: { enable: true, showSeparator: true }
  };

  public resources: ResourcesModel[] = [
    {
      field: 'RoomId',
      title: 'Room',
      name: 'Rooms',
      dataSource: [
        { Id: 1, RoomName: 'Boardroom', Pinned: true },
        { Id: 2, RoomName: 'Studio', Pinned: false },
        { Id: 3, RoomName: 'Lab', Pinned: false }
      ],
      textField: 'RoomName',
      idField: 'Id',
      fixedField: 'Pinned'
    }
  ];

  public eventSettings: EventSettingsModel = {
    dataSource: [
      {
        Id: 1,
        Subject: 'Board meeting',
        StartTime: new Date(2024, 0, 15, 10, 0),
        EndTime: new Date(2024, 0, 15, 11, 0),
        RoomId: 1
      }
    ]
  };
}
```

The Boardroom row stays at the top while the other rooms scroll below it.

---

## Pinning and Unpinning from a Template

The resource header template receives the fixed state and two actions in its context. Use them to build a pin button.

| Context field | Type | Description |
|---------------|------|-------------|
| `isFixed` | `boolean` | `true` when the row is in the fixed region. |
| `fixedIndex` | `number` | Zero-based position in the fixed region. |
| `canPin` | `boolean` | `true` when the row can be pinned now. |
| `canUnpin` | `boolean` | `true` when the row is the root of a fixed block and can be unpinned. |
| `path` | `string[]` | Names of the ancestor resources, outermost first. |
| `pin()` | function | Pins the row with its subtree. |
| `unpin()` | function | Returns the fixed block to the scrolling region. |

```typescript
template: `
  <ejs-schedule ...>
    <ng-template #resourceHeaderTemplate let-data>
      <div class="room-header">
        <span>{{ data.resourceData.RoomName }}</span>
        <button *ngIf="data.canPin" (click)="data.pin()">Pin</button>
        <button *ngIf="data.canUnpin" (click)="data.unpin()">Unpin</button>
      </div>
    </ng-template>
  </ejs-schedule>
`
```

Add `CommonModule` to `imports` for `*ngIf`, or use `@if` in newer Angular versions.

---

## Events

Pin and unpin raise the action events. Handle them in `actionBegin` (cancellable) and `actionComplete`.

| `requestType` | When it fires |
|---------------|---------------|
| `resourceFix` / `resourceFixed` | Before and after a row is pinned. |
| `resourceUnfix` / `resourceUnfixed` | Before and after a row is returned to the scrolling region. |

The event args include:

- `fixedResources`: the resources affected by the change.
- `fixedIndex`: zero-based position in the fixed region after the change.
- `previousFixedResources` and `currentFixedResources`: the complete fixed list before and after the change, in region order.
- `cause`: `'user'` when the user pinned or unpinned, or `'dataRefresh'` when the `fixedField` data changed.

```typescript
public onActionBegin(args: ActionEventArgs): void {
  if (args.requestType === 'resourceFix' && this.fixedLimitReached()) {
    args.cancel = true;
  }
}
```

---

## Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `getFixedResources()` | `ResourceDetails[]` | The resources in the fixed region, in region order. Returns an empty array in non-timeline views, when `fixedRows.enable` is `false` for the active view, or when the `FixedRowsService` is not injected. |

---

## Common Scenarios and Best Practices

### Pin a shared resource

Set `fixedField` to a boolean field in the resource data, and set `group.fixedRows.enable` to `true`. Keep the data as the source of the default state.

### Limit how many rows users can pin

Handle `actionBegin` for `resourceFix`, check your own limit, and set `args.cancel = true` when the limit is reached.

### Restyle the separator

Use `separatorTemplate` for one strip across the full width. Use `separatorPanelTemplate` and `separatorTimeTemplate` when the left panel and the time area need different content.

---

## Hallucination Prevention (for AI Assistants)

- The settings object is `group.fixedRows`, not a root property.
- The data field is `fixedField` on the resource, and its default is `'Fixed'`.
- Inject `FixedRowsService`. Do not invent `FixedRowsModule` for Angular.
- Pin and unpin use the template context (`pin()` and `unpin()`). Do not invent a `fixRow()` method.
- `getFixedResources()` is the public read method for the fixed state.
