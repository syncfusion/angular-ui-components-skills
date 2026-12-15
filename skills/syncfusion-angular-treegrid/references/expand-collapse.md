---
name: Expand and Collapse
description: 'Expand and collapse rows in Syncfusion Angular TreeGrid - row, level, and key APIs, cancelable expanding and collapsing events, initial state, and keyboard shortcuts.'
---

# Expand and Collapse

Expand and collapse show or hide the child rows of a parent row. The TreeGrid keeps an `expanded` flag on each record. The flag decides whether the child rows are visible, and it survives paging, sorting and re-renders.

## When to Use

Use expand and collapse APIs when you need to:
- Open a parent row from code after a user action or a search result
- Open or close every row at one depth, such as "show level 2"
- Cancel or change an expand request before it runs
- Start the grid with some parents open and others closed
- Keep the expanded state across page loads

## Table of Contents

- [Expand and Collapse One Row](#expand-and-collapse-one-row)
- [Expand and Collapse by Level or Key](#expand-and-collapse-by-level-or-key)
- [Expand and Collapse All](#expand-and-collapse-all)
- [Cancelable Events](#cancelable-events)
- [Initial Expanded State](#initial-expanded-state)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Limits](#limits)

## Expand and Collapse One Row

`expandRow` and `collapseRow` take the row element. You can also pass the record. The row argument may be `null` when you pass the record.

```typescript
import { Component, ViewChild } from '@angular/core';
import { TreeGridComponent } from '@syncfusion/ej2-angular-treegrid';

@Component({
  selector: 'app-tasks',
  template: `
    <button (click)='openFirstParent()'>Open first parent</button>
    <ejs-treegrid #treegrid
      [dataSource]='data'
      childMapping='subtasks'
      [treeColumnIndex]='1'>
      <e-columns>
        <e-column field='TaskID' headerText='ID' width='90' isPrimaryKey='true'></e-column>
        <e-column field='TaskName' headerText='Task' width='250'></e-column>
      </e-columns>
    </ejs-treegrid>
  `
})
export class TasksComponent {
  @ViewChild('treegrid') treegrid!: TreeGridComponent;

  public data: Object[] = [
    { TaskID: 1, TaskName: 'Planning', subtasks: [{ TaskID: 2, TaskName: 'Scope' }] }
  ];

  openFirstParent(): void {
    const first: Object = this.treegrid.getCurrentViewRecords()[0];
    this.treegrid.expandRow(null, first);
  }
}
```

`collapseRow(row, record?, key?)` works the same way. Both methods return `void` in the TreeGrid source.

## Expand and Collapse by Level or Key

| Method | Argument | What it does |
|--------|----------|--------------|
| `expandAtLevel(level)` | `level: number` | Expands the parents at that depth. Level 0 is the root. |
| `collapseAtLevel(level)` | `level: number` | Collapses the parents at that depth. |
| `expandByKey(key)` | primary key value | Expands the row whose primary key matches. |
| `collapseByKey(key)` | primary key value | Collapses the row whose primary key matches. |

```typescript
this.treegrid.expandAtLevel(1);     // open every level-1 parent
this.treegrid.collapseByKey(12);    // close the row with TaskID 12
```

`expandAtLevel` and `collapseAtLevel` act only on parents that are in the current view. On a grid without paging or virtual scrolling, a parent that is hidden inside a collapsed ancestor is not changed.

## Expand and Collapse All

```typescript
this.treegrid.expandAll();
this.treegrid.collapseAll();
```

Set `enableCollapseAll` to `true` when you want the grid to load with every parent collapsed. Without it, parents start expanded.

With `enableDomVirtualization`, `expandAll()` raises `collapsed`, not `expanded`, and it does not raise `expanding` or `collapsing`. Write listeners for both event names if your code must run after either action. See [dom-virtualization.md](dom-virtualization.md).

## Cancelable Events

`expanding` and `collapsing` run before the change. Set `args.cancel` to `true` to stop it.

```typescript
<ejs-treegrid (expanding)='onExpanding($event)' (collapsing)='onCollapsing($event)'>
```

```typescript
onExpanding(args: any): void {
  if (args.rowData['Locked']) {
    args.cancel = true;           // keep this parent closed
  }
}

onCollapsing(args: any): void {
  args.cancel = true;             // keep every row open
}
```

Set `args.expandAll = true` in an `expanding` handler to expand the parent and every descendant that has children.

`expanded` and `collapsed` run after the change and cannot be cancelled. Use them to save state or update a counter.

## Initial Expanded State

- Set `enableCollapseAll` to `true` to start with every parent collapsed.
- For remote data, the expanded state is kept in the grid while the rows are visible. Paging away and back drops it unless your app stores the expanded keys. See [load-on-demand.md](load-on-demand.md).
- `expandStateMapping` names a field on each record that holds the expanded flag. Use it when your data already stores that state.

```typescript
<ejs-treegrid [dataSource]='data' childMapping='subtasks' expandStateMapping='isOpen'>
```

## Keyboard Shortcuts

These shortcuts work when the grid has focus and `allowKeyboard` is not `false`.

| Keys | Action |
|------|--------|
| Ctrl + Down Arrow | Expands all rows (`expandAll`) |
| Ctrl + Up Arrow | Collapses all rows (`collapseAll`) |
| Ctrl + Shift + Down Arrow | Expands the parent row of the focused cell |
| Ctrl + Shift + Up Arrow | Collapses the parent row of the focused cell |

On a leaf row, which has no expand icon, the Ctrl + Shift shortcuts do nothing. Arrow Down and Arrow Up skip hidden child rows. There is no plain Left Arrow or Right Arrow shortcut for expanding a row.

## Limits

- **Remote data:** `collapseRow` on remote data does not raise `collapsed` from the collapse call. The event comes from the remote expand logic instead. Test your listener with remote data.
- **Custom binding:** expanded rows collapse again after paging away and back, because each page request replaces the data. Store the expanded keys in your app if they must survive a page change.
- **Expanded remote children:** the spec does not confirm the exact `expanded` event payload for remote data with `loadChildOnDemand`. Check it in your own app before you depend on its fields.

## Best Practices

1. Call `expandRow` with a record when you do not have the row element, for example after a search.
2. Use `expandAtLevel` for "show overview" buttons rather than looping over `expandRow`.
3. Put any business rule that blocks expansion in the `expanding` handler, and set `args.cancel`.
4. Do not change `expanded` on the data record directly. Call the grid methods so the rows update.
