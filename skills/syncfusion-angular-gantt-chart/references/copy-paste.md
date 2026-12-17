# Task Copy and Paste in Syncfusion Angular Gantt Chart

## Table of Contents
- [What copy and paste does](#what-copy-and-paste-does)
- [Setup and requirements](#setup-and-requirements)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Configuration example](#configuration-example)
- [Edge cases and limitations](#edge-cases-and-limitations)
- [Best practices](#best-practices)

---

## What copy and paste does

Task copy and paste duplicates selected tasks, including their child tasks. The copies are inserted below the selected row. Existing tasks and hierarchies are reused, so the user does not rebuild them by hand.

Pasted tasks are added as new records. The original tasks are not changed.

---

## Setup and requirements

| Requirement | Why |
|---|---|
| `allowTaskCopyPaste: true` | Turns the feature on. |
| `allowSelection: true` | Copy and paste work on the selection. |
| `selectionSettings.mode` set to `'Row'` or `'Both'` | Cell selection does not support copy and paste. |
| `selectionSettings.type: 'Multiple'` | Needed to copy more than one task at once. With `'Single'`, only one task is copied. |
| `EditService` injected, `editSettings.allowAdding: true` | Pasted tasks are inserted as new records. |

---

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| Ctrl + C (Command + C on macOS) | Copy the selected task or tasks. |
| Ctrl + V (Command + V on macOS) | Paste the copied tasks below the selected row. |

---

## Configuration example

```ts
import { Component, ViewEncapsulation } from '@angular/core';
import { GanttModule, EditService, SelectionService } from '@syncfusion/ej2-angular-gantt';

@Component({
  imports: [GanttModule],
  providers: [EditService, SelectionService],
  standalone: true,
  selector: 'app-root',
  template: `
    <ejs-gantt height="450px"
      [dataSource]="dataSource"
      [allowTaskCopyPaste]="true"
      [allowSelection]="true"
      [taskFields]="taskFields"
      [columns]="columns"
      [selectionSettings]="selectionSettings"
      [editSettings]="editSettings">
    </ejs-gantt>
  `,
  encapsulation: ViewEncapsulation.None
})
export class AppComponent {
  public dataSource: object[] = [
    { TaskID: 1, TaskName: 'Project Initiation', StartDate: new Date('04/02/2024'), Duration: 5, Progress: 30 },
    { TaskID: 2, TaskName: 'Identify Site location', StartDate: new Date('04/02/2024'), Duration: 4, Progress: 50, ParentID: 1 },
    { TaskID: 3, TaskName: 'Perform Soil test', StartDate: new Date('04/04/2024'), Duration: 4, Progress: 20, ParentID: 1 }
  ];
  public taskFields: object = { id: 'TaskID', name: 'TaskName', startDate: 'StartDate', duration: 'Duration', progress: 'Progress', parentID: 'ParentID' };
  public columns: object[] = [
    { field: 'TaskID', headerText: 'Task ID', width: 90 },
    { field: 'TaskName', headerText: 'Task Name', width: 200 },
    { field: 'StartDate', headerText: 'Start Date', width: 130 },
    { field: 'Duration', headerText: 'Duration', width: 110 },
    { field: 'Progress', headerText: 'Progress', width: 120 }
  ];
  public selectionSettings: object = { mode: 'Row', type: 'Multiple' };
  public editSettings: object = { allowAdding: true };
}
```

After the component renders, select one or more rows, press Ctrl + C, select the row to paste after, and press Ctrl + V.

---

## Edge cases and limitations

- Copy and paste work only through the keyboard shortcuts. The docs describe no toolbar button or touch gesture for them.
- Copy and paste do not work with `selectionSettings.mode: 'Cell'`.
- Without `allowAdding: true`, pasting has no effect because pasted tasks are added as records.

---

## Best practices

- Use `type: 'Multiple'` when users need to copy a phase together with its child tasks.
- Listen to `actionComplete` if your code must track the records that were added.
