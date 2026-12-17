# Progress Line in Syncfusion Angular Gantt Chart

## Table of Contents
- [What the progress line shows](#what-the-progress-line-shows)
- [Setup and requirements](#setup-and-requirements)
- [progressLine settings](#progressline-settings)
- [Configuration example](#configuration-example)
- [Refresh behavior](#refresh-behavior)
- [Edge cases and limitations](#edge-cases-and-limitations)
- [Best practices](#best-practices)

---

## What the progress line shows

The progress line draws a continuous line across the chart area at a project status date. It compares the completed portion of each task with that date. A project manager can see at a glance which tasks are ahead of schedule and which are behind.

The Gantt Chart calculates the line from each task's `progress` value and the `statusDate`. It renders the line across eligible task rows.

---

## Setup and requirements

Inject `ProgressLineService` in the component `providers`. Map `progress` in `taskFields`, because the line depends on task progress values.

```ts
import { GanttModule, EditService, ProgressLineService } from '@syncfusion/ej2-angular-gantt';

@Component({
  imports: [GanttModule],
  standalone: true,
  providers: [EditService, ProgressLineService],
  selector: 'app-root',
  template: `<ejs-gantt [dataSource]="data" [taskFields]="taskFields" [progressLine]="progressLine" height="450px"></ejs-gantt>`
})
export class AppComponent { }
```

---

## progressLine settings

Set the `progressLine` property to configure the line.

| Property | Type | Description |
|---|---|---|
| `statusDate` | `Date` | Reference date used to calculate and draw the progress line. |
| `lineColor` | `string` | Color of the progress line. |
| `lineWidth` | `number` | Width of the progress line in pixels. |

---

## Configuration example

```ts
import { Component } from '@angular/core';
import { GanttModule, EditService, ProgressLineService } from '@syncfusion/ej2-angular-gantt';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GanttModule],
  providers: [EditService, ProgressLineService],
  template: `
    <ejs-gantt
      [dataSource]="data"
      [taskFields]="taskFields"
      [editSettings]="editSettings"
      [progressLine]="progressLine"
      [projectStartDate]="projectStartDate"
      [projectEndDate]="projectEndDate"
      height="450px">
    </ejs-gantt>
  `
})
export class AppComponent {
  public data = [
    { TaskID: 1, TaskName: 'Design', StartDate: new Date('04/02/2026'), Duration: 5, Progress: 100 },
    { TaskID: 2, TaskName: 'Development', StartDate: new Date('04/07/2026'), Duration: 6, Progress: 40 },
    { TaskID: 3, TaskName: 'Testing', StartDate: new Date('04/15/2026'), Duration: 4, Progress: 0 }
  ];

  public taskFields = {
    id: 'TaskID',
    name: 'TaskName',
    startDate: 'StartDate',
    duration: 'Duration',
    progress: 'Progress'
  };

  public editSettings = { allowEditing: true, allowTaskbarEditing: true };

  public progressLine = {
    statusDate: new Date('04/07/2026'),
    lineColor: '#e3165b',
    lineWidth: 2
  };

  public projectStartDate = new Date('04/01/2026');
  public projectEndDate = new Date('04/30/2026');
}
```

---

## Refresh behavior

- The line recalculates when task data, progress values, or timeline settings change.
- With `enableVirtualization`, the line recalculates during scrolling so it stays aligned with the visible rows.

---

## Edge cases and limitations

- The line depends on `progress`. Map `taskFields.progress` for it to work.
- Set `projectStartDate` and `projectEndDate` so the status date falls inside the visible timeline.

---

## Best practices

- Update `statusDate` at each reporting cycle rather than rebuilding the component.
- Use a color that contrasts with the taskbar colors, for example `#e3165b` with the default theme.
- Keep `lineWidth` small (1 to 3 pixels) so the line does not hide taskbars.
