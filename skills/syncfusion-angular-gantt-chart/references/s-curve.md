# S-Curve in Syncfusion Angular Gantt Chart

## Table of Contents
- [What the S-Curve shows](#what-the-s-curve-shows)
- [Setup and requirements](#setup-and-requirements)
- [sCurveSettings properties](#scurvesettings-properties)
- [Configuration example](#configuration-example)
- [Customizing the S-Curve tooltip](#customizing-the-s-curve-tooltip)
- [Edge cases and limitations](#edge-cases-and-limitations)
- [Best practices](#best-practices)

---

## What the S-Curve shows

The S-Curve draws cumulative project performance over time as an overlay on the timeline. It answers two questions:

- **Progress**: how much earned progress has accumulated up to each date.
- **Duration**: how much scheduled duration has accumulated up to each date.

The Gantt Chart calculates the values from scheduled child tasks that have a valid start date and duration. It then draws the values as lines and markers on the chart.

---

## Setup and requirements

Inject `SCurveService` in the component `providers`.

```ts
import { GanttModule, SCurveService } from '@syncfusion/ej2-angular-gantt';

@Component({
  imports: [GanttModule],
  standalone: true,
  providers: [SCurveService],
  selector: 'app-root',
  template: `<ejs-gantt [dataSource]="data" [taskFields]="taskFields" [sCurveSettings]="sCurveSettings" height="450px"></ejs-gantt>`
})
export class AppComponent { }
```

Only scheduled child tasks feed the calculation. Tasks without a start date or duration are skipped.

---

## sCurveSettings properties

| Property | Type | Description |
|---|---|---|
| `visible` | `boolean` | Shows or hides the S-Curve. |
| `dataSet` | `object[]` | One entry per S-Curve dataset. |
| `dataSet.field` | `string` | Dataset type. Supported values: `Progress`, `Duration`. |
| `dataSet.color` | `string` | Color of the dataset line and markers. |

Add one `dataSet` entry for each curve. The example below uses both types.

---

## Configuration example

```ts
import { Component, ViewEncapsulation } from '@angular/core';
import { GanttModule, SCurveService, ToolbarService, EditService, SelectionService } from '@syncfusion/ej2-angular-gantt';

@Component({
  imports: [GanttModule],
  providers: [SCurveService, ToolbarService, EditService, SelectionService],
  standalone: true,
  selector: 'app-root',
  template: `
    <ejs-gantt height="450px" [dataSource]="data" [taskFields]="taskSettings"
      [treeColumnIndex]="1" [columns]="columns" [allowSelection]="true"
      [splitterSettings]="splitterSettings" [editSettings]="editSettings"
      [toolbar]="toolbar" [timelineSettings]="timelineSettings"
      [sCurveSettings]="sCurveSettings" [projectStartDate]="projectStartDate"
      [projectEndDate]="projectEndDate"></ejs-gantt>
  `,
  encapsulation: ViewEncapsulation.None
})
export class AppComponent {
  public data = [
    { TaskID: 1, TaskName: 'Project Planning', StartDate: new Date('2026-01-05'), Duration: 5, Progress: 100 },
    { TaskID: 2, TaskName: 'Requirements', StartDate: new Date('2026-01-08'), Duration: 4, Progress: 80 },
    { TaskID: 3, TaskName: 'Development', StartDate: new Date('2026-01-14'), Duration: 10, Progress: 40 },
    { TaskID: 4, TaskName: 'Testing', StartDate: new Date('2026-01-28'), Duration: 6, Progress: 0 }
  ];
  public taskSettings = { id: 'TaskID', name: 'TaskName', startDate: 'StartDate', duration: 'Duration', progress: 'Progress' };
  public columns = [
    { field: 'TaskID', headerText: 'ID', width: 70 },
    { field: 'TaskName', headerText: 'Task Name', width: 220 },
    { field: 'Progress', headerText: 'Progress (%)', width: 120 }
  ];
  public editSettings = { allowEditing: true, allowTaskbarEditing: true };
  public toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
  public timelineSettings = { topTier: { unit: 'Week' }, bottomTier: { unit: 'Day' } };
  public splitterSettings = { columnIndex: 2 };
  public sCurveSettings = {
    visible: true,
    dataSet: [
      { field: 'Progress', color: '#4CAF50' },
      { field: 'Duration', color: '#2196F3' }
    ]
  };
  public projectStartDate = new Date('2026-01-01');
  public projectEndDate = new Date('2026-02-15');
}
```

---

## Customizing the S-Curve tooltip

Hovering a data point shows a tooltip. Replace it with `tooltipSettings.sCurve`. The template receives these fields.

| Field | Description |
|---|---|
| `field` | Dataset type: `Progress` or `Duration`. |
| `name` | Display name of the dataset. |
| `date` | Timeline date of the data point. |
| `percentage` | Cumulative percentage at that date. |
| `value` | Cumulative duration value. Available only for the `Duration` dataset. |

```ts
import { Component } from '@angular/core';
import { GanttModule, SCurveService } from '@syncfusion/ej2-angular-gantt';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GanttModule],
  providers: [SCurveService],
  template: `
    <ejs-gantt [dataSource]="data" [height]="'450px'" [taskFields]="taskFields"
      [sCurveSettings]="sCurveSettings" [tooltipSettings]="tooltipSettings"></ejs-gantt>
  `
})
export class AppComponent {
  public data = [
    { TaskID: 1, TaskName: 'Project Planning', StartDate: new Date('04/01/2026'), Duration: 5, Progress: 40 },
    { TaskID: 2, TaskName: 'Requirements Analysis', StartDate: new Date('04/02/2026'), Duration: 4, Progress: 60 },
    { TaskID: 3, TaskName: 'Software Development', StartDate: new Date('04/12/2026'), Duration: 8, Progress: 20 }
  ];
  public taskFields = { id: 'TaskID', name: 'TaskName', startDate: 'StartDate', duration: 'Duration', progress: 'Progress' };
  public sCurveSettings = {
    visible: true,
    dataSet: [
      { field: 'Progress', color: '#4CAF50' },
      { field: 'Duration', color: '#2196F3' }
    ]
  };
  public tooltipSettings = {
    sCurve: '<div>${field}<br/>Date: ${this.getFormatedDate(date)}<br/>Percentage: ${percentage}%</div>'
  };
}
```

---

## Edge cases and limitations

- With `loadChildOnDemand` enabled, S-Curve rendering is not supported. The calculation needs every task record, and load-on-demand does not provide them.
- Tasks without a start date or duration do not contribute to the curve.
- The `value` field is available only for the `Duration` dataset. Do not reference it in a `Progress` tooltip.

---

## Best practices

- Enable both datasets when you compare planned effort (`Duration`) with earned progress (`Progress`).
- Set `projectStartDate` and `projectEndDate` so the curve uses the full project span.
- Use a top tier of weeks and a bottom tier of days for projects longer than a few weeks.
