# Summary Rows, Summary Columns and Group Summary

Show totals for each time unit and each resource group in the Scheduler. A summary row adds one cell per time unit at the bottom of the content area. A summary column adds one cell per time-axis row at the right edge. A group summary adds a parent row for each resource group that summarizes its child resources.

**Package**: `@syncfusion/ej2-angular-schedule`

---

## Table of Contents

- [When to Read This Reference](#when-to-read-this-reference)
- [Feature Overview](#feature-overview)
- [Module Injection](#module-injection)
- [Summary Row](#summary-row)
- [Summary Column](#summary-column)
- [Group Summary](#group-summary)
- [Cell Units](#cell-units)
- [Templates](#templates)
- [Events](#events)
- [Methods](#methods)
- [Minimal Working Sample](#minimal-working-sample)
- [Common Scenarios and Best Practices](#common-scenarios-and-best-practices)
- [Hallucination Prevention (for AI Assistants)](#hallucination-prevention-for-ai-assistants)

---

## When to Read This Reference

Read this reference when you need to:
- Show total hours or event counts under a timeline or vertical view
- Show a per-day total at the right edge of the Week or Day view
- Show a parent resource row that totals its child resources, including several levels of resources
- Customize the cell text or the label cells with templates
- React to clicks on summary cells

---

## Feature Overview

| Element | Where it appears | Settings | Set at |
|---------|------------------|----------|--------|
| Summary row | Bottom of the content area | `summaryRow` | Component and view |
| Summary column | Right edge of the content area | `summaryColumn` | Component and view |
| Group summary | Parent rows of grouped resources | `groupSummary` | View only |

The summary row and the summary column meet at a grand total cell. The `totalTemplate` renders that cell, and only when the summary column is also enabled.

---

## Module Injection

Inject `SummaryService` in `providers`. It registers the summary, the summary column and the group summary in one module.

```typescript
import { SummaryService } from '@syncfusion/ej2-angular-schedule';

@Component({
  providers: [TimelineViewsService, SummaryService]
})
```

Without `SummaryService`, the summary settings have no effect.

---

## Summary Row

`summaryRow` is a `SummaryRowModel` with these properties:

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `enable` | `boolean` | `false` | Renders the summary row. When `false`, no summary elements render and no summary events fire for it. |
| `cellUnit` | `SummaryRowCellUnit` | `null` | How much time one cell covers. `null` uses one bottom header tier of the view. A unit not allowed in the active view falls back to the default. |
| `template` | `string \| Function` | `null` | Template for each summary cell. |
| `labelTemplate` | `string \| Function` | `null` | Template for the label cell. Rendered with an empty context. |
| `totalTemplate` | `string \| Function` | `null` | Template for the grand total cell. Rendered only when the summary column is enabled. |

The summary row can be set on the component (`[summaryRow]`) or on a view (`views[i].summaryRow`). A view value takes precedence for that view.

---

## Summary Column

`summaryColumn` is a `SummaryColumnModel` with these properties:

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `enable` | `boolean` | `false` | Renders the summary column. |
| `cellUnit` | `SummaryColumnCellUnit` | `null` | `'Slot'` covers one time-axis row. `'MajorSlot'` covers one major slot. |
| `template` | `string \| Function` | `null` | Template for each summary cell. |
| `labelTemplate` | `string \| Function` | `null` | Template for the label cell. |

`cellUnit` applies only to the Day, Week and Work Week views. The timeline and Month views have a fixed unit and ignore it.

---

## Group Summary

`groupSummary` is a `GroupSummaryModel`. It makes each parent resource row summarize its child resources.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `enable` | `boolean` | `false` | Turns on the group summary parent rows. |
| `resources` | `string[]` | `null` | Names of the grouped resources whose parent rows show the summary, as in `group.resources`. Several names create a multi-level group summary. When empty, every grouped resource level that has child levels is used. Unknown names and the name of the last level are ignored. |
| `cellUnit` | `SummaryRowCellUnit` | `null` | How much time one group summary cell covers. |
| `template` | `string \| Function` | `null` | Template for each group summary cell. |

Group summary is set on a view (`views[i].groupSummary`). Each named parent row summarizes all of its descendants at every depth.

---

## Cell Units

| Type | Values |
|------|--------|
| `SummaryRowCellUnit` | `'Slot'`, `'Hour'`, `'Date'`, `'Week'`, `'Month'`, `'Year'` |
| `SummaryColumnCellUnit` | `'Slot'`, `'MajorSlot'` |

A unit that the active view does not allow falls back to the default unit. The summary column's `cellUnit` applies only to the Day, Week and Work Week views.

---

## Templates

Use the `template` option of `summaryRow`, `summaryColumn` or `groupSummary` to customize the markup of each cell. Use the `labelTemplate` option for the label cells and `totalTemplate` for the grand total cell.

To change the text of a cell before it displays, handle `renderSummaryCell` and update `args.text`. The `text` field is set on each cell, and `renderSummaryCell` also gives the `element` and the time range of the cell.

---

## Events

| Event | Fires | Key arguments |
|-------|-------|---------------|
| `renderSummaryCell` | Before each summary cell is shown. | `renderType`, `mode`, `text`, `element`, `startTime`, `endTime`, `groupIndex`, `resourceData`, `eventData`, `groupLevel` |
| `summaryCellClick` | When the user clicks a summary cell. | `renderType`, `element`, `startTime`, `endTime`, `groupIndex`, `resourceData`, `eventData`, `groupLevel`, `resourceName`, `isCollapsed`, `childResourceData` |

`renderType` is one of `'SummaryRow'`, `'SummaryColumn'`, `'SummaryTotal'`, `'SummaryRowLabel'`, `'SummaryColumnLabel'` or `'GroupSummary'`.

`mode` is `'Initial'` when the layout is drawn and the cells are blank, or `'Refresh'` when events are rendered and the values can be calculated.

`groupLevel`, `resourceName`, `isCollapsed` and `childResourceData` are set only for the `GroupSummary` render type.

```typescript
public onSummaryCellClick(args: SummaryCellClickEventArgs): void {
  if (args.renderType === 'GroupSummary') {
    console.log(args.resourceName, args.childResourceData);
  }
}
```

---

## Methods

| Method | Description |
|--------|-------------|
| `refreshSummary(cell?)` | Recalculates and redraws the summary. Pass a cell to refresh one cell. |
| `getSummaryCellDetails(element)` | Returns the `RenderSummaryCellEventArgs` for a summary cell element. |

Call `refreshSummary()` after you change event data outside the Scheduler's own CRUD flow.

---

## Minimal Working Sample

```typescript
import { Component } from '@angular/core';
import {
  ScheduleModule,
  ViewsModel,
  GroupModel,
  ResourcesModel,
  EventSettingsModel,
  SummaryRowModel,
  SummaryColumnModel,
  TimelineViewsService,
  SummaryService
} from '@syncfusion/ej2-angular-schedule';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [ScheduleModule],
  providers: [TimelineViewsService, SummaryService],
  template: `
    <ejs-schedule
      width="100%"
      height="550px"
      currentView="TimelineWeek"
      [selectedDate]="selectedDate"
      [group]="group"
      [resources]="resources"
      [summaryRow]="summaryRow"
      [summaryColumn]="summaryColumn"
      [eventSettings]="eventSettings">
    </ejs-schedule>
  `
})
export class AppComponent {
  public selectedDate: Date = new Date(2024, 0, 15);

  public group: GroupModel = { resources: ['Teams'] };

  public resources: ResourcesModel[] = [
    {
      field: 'TeamId',
      title: 'Team',
      name: 'Teams',
      dataSource: [
        { Id: 1, TeamName: 'Design' },
        { Id: 2, TeamName: 'Build' }
      ],
      textField: 'TeamName',
      idField: 'Id'
    }
  ];

  public summaryRow: SummaryRowModel = { enable: true, cellUnit: 'Date' };

  public summaryColumn: SummaryColumnModel = { enable: true };

  public eventSettings: EventSettingsModel = {
    dataSource: [
      {
        Id: 1,
        Subject: 'Sprint review',
        StartTime: new Date(2024, 0, 15, 9, 0),
        EndTime: new Date(2024, 0, 15, 10, 30),
        TeamId: 1
      }
    ]
  };
}
```

---

## Common Scenarios and Best Practices

### Show daily totals under a timeline

Enable `summaryRow` with `cellUnit: 'Date'` in a timeline view.

### Total child resources under each team

Set `groupSummary.enable: true` on the view, and name the parent level in `groupSummary.resources`. Add more names for a multi-level total.

### Keep the summary off for views that do not need it

Enable the summary per view with `views[i].summaryRow` so the Agenda and other list views are not affected.

---

## Hallucination Prevention (for AI Assistants)

- Use `SummaryService` for the summary module. Do not invent `SummaryModule` for Angular.
- `groupSummary` is set on a view. It is not a `group` property.
- `cellUnit` values are only the ones in `SummaryRowCellUnit` and `SummaryColumnCellUnit`. Do not invent `'Day'` or `'Minute'`.
- Summary events are `renderSummaryCell` and `summaryCellClick`.
- Summary settings are off by default. Set `enable: true` to show them.
