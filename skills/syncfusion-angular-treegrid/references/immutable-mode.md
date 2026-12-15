---
name: Immutable Mode
description: 'Immutable mode in Syncfusion Angular TreeGrid - enableImmutableMode, row reuse on expand, collapse and CRUD, and indent and drag-drop behaviour with primary keys.'
---

# Immutable Mode

Immutable mode tells the grid to reuse existing row elements when the data changes. The grid updates only the rows that changed. Use it when the user expands, collapses or edits rows and must not lose row-level state such as custom styles or focus.

## When to Use

Use immutable mode when you need to:
- Keep custom row styles after an expand, collapse or edit
- Reassign large hierarchical data without re-rendering every row
- Add, edit or delete child rows while the rest of the grid stays in place

## Table of Contents

- [Enable Immutable Mode](#enable-immutable-mode)
- [Row Reuse on Expand and Collapse](#row-reuse-on-expand-and-collapse)
- [CRUD in Immutable Mode](#crud-in-immutable-mode)
- [Indent and Drag-Drop](#indent-and-drag-drop)
- [Requirements](#requirements)
- [Limits](#limits)

## Enable Immutable Mode

`enableImmutableMode` defaults to `false`. Set it to `true` before the first render, or change it at run time. The TreeGrid passes the flag to the inner grid. When the flag is on, the grid receives a shallow copy of the result array before binding.

```typescript
<ejs-treegrid
  [dataSource]='data'
  childMapping='subtasks'
  [enableImmutableMode]='true'
  [treeColumnIndex]='1'>
  <e-columns>
    <e-column field='TaskID' headerText='ID' width='90' isPrimaryKey='true'></e-column>
    <e-column field='TaskName' headerText='Task' width='250'></e-column>
  </e-columns>
</ejs-treegrid>
```

Immutable mode helps when you reassign `dataSource` with data that has the same values. The grid does not raise `rowDataBound` for each row in that case, when the inner grid's deep compare is on. The TreeGrid spec tests this with the grid's deep-compare option enabled.

## Row Reuse on Expand and Collapse

Without immutable mode, a collapse or expand can rebuild the rows. With it, the TreeGrid keeps the parent row element. The `collapsed` and `expanded` events give you the same element, so a style set on the row stays.

The TreeGrid finds the child rows and the parent record from the primary key, not from row index classes. Set `isPrimaryKey` on a column. Without it, the lookups fail.

## CRUD in Immutable Mode

Add, edit and delete change the hierarchical source. Unaffected rows keep their elements.

- **Add a child:** the new record is pushed into the parent's child array. The first row keeps its custom style.
- **Delete a child:** the record is removed from the parent's child array, and the parent row is reused.

For self-referencing data (`idMapping` and `parentIdMapping`), the TreeGrid does not splice the parent's `childRecords` a second time after a delete. This avoids a duplicate removal in the drag-and-drop delete path.

## Indent and Drag-Drop

Indent, outdent and row drag-drop update the moved row and its new parent row in place. The new parent row shows the expand icon. The moved row is indented one level deeper.

The tree cell index moves by one when `allowRowDragAndDrop` is on, because the drag handle column comes first. Use the grid's column index settings rather than a hard-coded index.

## Requirements

- Set `isPrimaryKey` on one column. Immutable mode needs it for row lookups.
- Set `childMapping`, or `idMapping` with `parentIdMapping`, as for any hierarchy. The spec tests both shapes.

## Limits

- **Diffing rules:** the row diffing rules belong to the inner grid, and the TreeGrid source does not confirm them. Test your own data before you rely on which rows are reused.
- **Primary key validation:** the TreeGrid does not validate the primary key in immutable paths. Without `isPrimaryKey`, child lookups fail silently.
- **Virtual and infinite scrolling:** the TreeGrid tests do not cover immutable mode with these scrolling modes. Test them in your app before you combine them.
- **Operator precedence in indent:** the TreeGrid source has a condition that re-runs the row modifier after an indent or outdent. It works in the tests, but it is a known gap. Check your indent flow in your app.

## Best Practices

1. Turn on immutable mode when the user keeps row-level state, such as styles or selections that you apply in `rowDataBound`.
2. Always set `isPrimaryKey`.
3. Keep the data shape consistent. Do not mix flat and nested data in the same binding.
4. Test expand, collapse, add and delete together, because they share the same code path.
