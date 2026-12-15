---
name: Hierarchy Checkbox Selection
description: 'Hierarchy checkbox selection in Syncfusion Angular TreeGrid - parent and child checkbox cascade modes, tri-state parent rows, filtered hierarchy, and checkbox events.'
---

# Hierarchy Checkbox Selection

Hierarchy checkbox selection lets users check rows in a tree. Checking a parent can check all of its descendants. A parent shows a partial state when only some of its children are checked.

## When to Use

Use hierarchy checkboxes when you need to:
- Let users select several tasks or folders at once
- Check a parent and have every child follow
- Show whether a parent has all, some or none of its children selected
- Limit the cascade to rows that match the active filter

## Table of Contents

- [Enable Checkboxes](#enable-checkboxes)
- [Cascade Modes](#cascade-modes)
- [Tri-State Parent Rows](#tri-state-parent-rows)
- [Programmatic Selection](#programmatic-selection)
- [Checkbox Events](#checkbox-events)
- [Best Practices](#best-practices)
- [Limits](#limits)

## Enable Checkboxes

Set `showCheckbox` on the column that shows the checkbox. The checkbox appears in that column on every row.

```typescript
import { Component, ViewChild } from '@angular/core';
import { TreeGridComponent, CheckBoxChangeEventArgs } from '@syncfusion/ej2-angular-treegrid';

@Component({
  selector: 'app-task-checks',
  template: `
    <ejs-treegrid #treegrid
      [dataSource]='data'
      childMapping='subtasks'
      [hierarchyCheckboxMode]='checkMode'
      (checkboxChange)='onCheckboxChange($event)'>
      <e-columns>
        <e-column field='TaskName' headerText='Task' width='250' showCheckbox='true'></e-column>
        <e-column field='Duration' headerText='Duration' width='100'></e-column>
      </e-columns>
    </ejs-treegrid>
  `
})
export class TaskChecksComponent {
  @ViewChild('treegrid') treegrid!: TreeGridComponent;

  public checkMode: 'self' | 'hierarchy' | 'filteredHierarchy' = 'hierarchy';

  public data: Object[] = [
    {
      TaskID: 1,
      TaskName: 'Planning',
      subtasks: [
        { TaskID: 2, TaskName: 'Scope', Duration: 4 },
        { TaskID: 3, TaskName: 'Budget', Duration: 4 }
      ]
    }
  ];

  onCheckboxChange(args: CheckBoxChangeEventArgs): void {
    console.log('Checked:', args.checked, this.treegrid.getCheckedRecords().length);
  }
}
```

## Cascade Modes

Set `hierarchyCheckboxMode`. The default is `'self'`.

| Mode | What happens when a row is checked |
|------|------------------------------------|
| `self` (default) | Only that row changes. Its children and parent do not change. |
| `hierarchy` | The row and all of its descendants are checked. Ancestors update to match their children. |
| `filteredHierarchy` | Only the child records that match the active filter are checked. A parent becomes partial unless all of its filtered descendants are checked. |

Do not set `autoCheckHierarchy` yourself. The TreeGrid derives it from `hierarchyCheckboxMode`. It is `true` for `hierarchy` and `filteredHierarchy`, and `false` for `self`. The value is recalculated when the grid starts and whenever the mode changes, so a direct assignment is overwritten.

## Tri-State Parent Rows

With `hierarchy` or `filteredHierarchy`, each record has a `checkboxState` of `check`, `uncheck` or `indeterminate`.

- A parent is `indeterminate` when some, but not all, of its children are checked. Its checkbox and the header checkbox show the mixed state.
- A parent is `check` when all of its children are checked.
- The checkbox reports `aria-checked` as `true`, `false` or `mixed`.

Read the state from the grid with `getCheckedRecords()`. Do not write `checkboxState` into your data.

## Programmatic Selection

`selectCheckboxes(indexes)` takes row indexes in the current view, not primary keys.

```typescript
selectFirstParent(): void {
  this.treegrid.selectCheckboxes([0]);   // cascades when the mode is 'hierarchy'
}

checkedRecords(): Object[] {
  return this.treegrid.getCheckedRecords();
}

checkedIndexes(): number[] {
  return this.treegrid.getCheckedRowIndexes();
}
```

With `self`, `selectCheckboxes([0])` checks only row 0. With `hierarchy`, the same call also checks every descendant of row 0.

## Checkbox Events

`checkboxChange` fires when a hierarchy checkbox or the header select-all checkbox is clicked.

| Argument | Meaning |
|----------|---------|
| `checked` | The new checked value |
| `target` | The checkbox element |
| `rowElement` | The row element |
| `rowData` | The record for a row checkbox. For the header checkbox, the checked records. |

For a Grid checkbox column (`type: 'checkbox'`), the event is the Grid's `checkBoxChange`, forwarded with the Grid's arguments. Those arguments include `selectedRowIndexes`.

## Best Practices

1. Choose `hierarchyCheckboxMode` before the first render. Change it only when the user changes a setting.
2. Use `getCheckedRecords()` for business logic. Do not read checkbox state from the DOM.
3. Use `filteredHierarchy` only when users expect a filter to limit the cascade.
4. After you add, edit or delete rows, check that the parent states still match the children. The TreeGrid updates them on those actions, so test the result in your app.
5. To keep selection across expand and collapse with virtual scrolling, set `selectionSettings.persistSelection` to `true`.

## Limits

- **Sorting, filtering and paging:** the spec does not confirm that `persistSelection` keeps selection across sort, filter or paging. The inner grid handles it, and no TreeGrid test covers it.
- **Selection outside the viewport:** the spec does not confirm that `selectRow(index)` applies to a row outside the current virtual viewport once it scrolls into view. Test this case if your app uses it.
