---
name: Indent and Outdent
description: 'Indent and outdent rows in Syncfusion Angular TreeGrid - indent() and outdent() methods, row drag-drop prerequisites, toolbar and context-menu items, and cancelable events.'
---

# Indent and Outdent

Indent and outdent move a row one level deeper or one level higher in the tree. Indent makes the row a child of the row above it. Outdent moves the row out of its parent and places it after that parent. Both actions are built on row drag-and-drop.

## When to Use

Use indent and outdent when you need to:
- Let users reorganise a task list by keyboard or toolbar
- Move a row under a sibling without a drag gesture
- Add an Indent or Outdent button that follows the selected row

## Table of Contents

- [Prerequisites](#prerequisites)
- [Indent and Outdent from Code](#indent-and-outdent-from-code)
- [Toolbar and Context Menu Items](#toolbar-and-context-menu-items)
- [Events](#events)
- [Expanded State](#expanded-state)
- [Limits](#limits)

## Prerequisites

Indent and outdent need row drag-and-drop. Without it, both methods do nothing.

1. Enable `allowRowDragAndDrop`.
2. Provide `RowDDService` in the component `providers`.
3. Set `isPrimaryKey` on a column. The TreeGrid finds the target row by primary key when you pass a record.

```typescript
import { Component } from '@angular/core';
import { RowDDService } from '@syncfusion/ej2-angular-treegrid';

@Component({
  selector: 'app-task-tree',
  template: `
    <ejs-treegrid #treegrid
      [dataSource]='data'
      childMapping='subtasks'
      [allowRowDragAndDrop]='true'
      [toolbar]='["Indent", "Outdent"]'>
      <e-columns>
        <e-column field='TaskID' headerText='ID' width='90' isPrimaryKey='true'></e-column>
        <e-column field='TaskName' headerText='Task' width='250'></e-column>
      </e-columns>
    </ejs-treegrid>
  `,
  providers: [RowDDService]
})
export class TaskTreeComponent {
  public data: Object[] = [];
}
```

## Indent and Outdent from Code

`indent(record?)` and `outdent(record?)` act on the selected row. Pass a record to act on a specific row.

```typescript
import { ViewChild } from '@angular/core';
import { TreeGridComponent } from '@syncfusion/ej2-angular-treegrid';

@ViewChild('treegrid') treegrid!: TreeGridComponent;

indentSelected(): void {
  this.treegrid.indent();
}

outdentSecondRow(): void {
  const records: Object[] = this.treegrid.getCurrentViewRecords();
  this.treegrid.outdent(records[1]);
}
```

The rules below decide what happens:

| Call | Result |
|------|--------|
| `indent()` on row 0, the first row | Nothing happens. |
| `indent()` when the row above is its direct parent | Nothing happens. |
| `indent()` on a row whose previous row is at the same level | The row becomes the last child of the previous row. Its level rises by one. |
| `outdent()` on a root row (level 0) | Nothing happens. |
| `outdent()` on a child row | The row moves below its former parent, at the parent's level. |

Without a selection and without a record argument, `indent()` does nothing and raises no `actionBegin`.

## Toolbar and Context Menu Items

Add `Indent` and `Outdent` to `toolbar`. Add them to `contextMenuItems` for the right-click menu. Both items follow the selected row:

- Outdent is hidden for a root row (level 0).
- Indent is hidden when the selected row is deeper than the row above it.
- Both items are hidden for the first row, and when more than one row is selected.

## Events

Both actions raise `actionBegin` and `actionComplete`. The `action` field of `actionBegin` is `'indenting'` or `'outdenting'`. Set `args.cancel` to `true` to stop the move.

```typescript
<ejs-treegrid (actionBegin)='onActionBegin($event)' (actionComplete)='onActionComplete($event)'>
```

```typescript
onActionBegin(args: any): void {
  if (args.action === 'indenting' && args.data && args.data['Locked']) {
    args.cancel = true;
  }
}

onActionComplete(args: any): void {
  if (args.requestType === 'indented' || args.requestType === 'outdented') {
    console.log('Hierarchy changed:', args.requestType);
  }
}
```

The `requestType` on `actionComplete` is `'indented'` or `'outdented'`.

## Expanded State

Indent and outdent keep the expand state of the other rows. Collapsed parents stay collapsed, and expanded parents stay expanded, including when `enableCollapseAll` is set.

## Limits

- **No primary key:** without `isPrimaryKey`, indent and outdent return silently. No `actionFailure` is raised for this path.
- **Deep previous row:** when the previous row is two or more levels deeper than the selected row, the spec does not confirm the target level. The source drops the row as a child of the previous row's parent. Test this case in your app.
- **Hidden previous row:** the toolbar check reads the previous record in the current view. A row hidden inside a collapsed parent can still count as the previous row.
- **Remote data:** the source skips the row move when a count is required. Indent and outdent on remote data are not covered by tests.

## Best Practices

1. Set `isPrimaryKey`. Pass records, not row indexes, when your code acts on a row other than the selected one.
2. Cancel the action in `actionBegin` for rows that must stay fixed, such as locked or closed items.
3. Use `actionComplete` to save the new hierarchy to the server.
