---
name: DOM Virtualization
description: 'DOM virtualization in Syncfusion Angular TreeGrid - enableDomVirtualization, domVirtualizationSettings, expand and collapse behaviour, and limits compared with virtual scrolling.'
---

# DOM Virtualization

DOM virtualization renders only the rows inside the visible area of a large TreeGrid. The grid keeps the full record list in memory and creates row elements as the user scrolls. Use it for hierarchies with many visible rows, where a fixed height is set and the rows must stay in the same order.

## When to Use

Use DOM virtualization when you need to:
- Show thousands of visible tree rows in a fixed-height grid
- Keep expand, collapse and keyboard navigation working while rows are recycled
- Tune the number of buffered rows and the scroll throttle

Do not use it when rows have detail templates. The TreeGrid source treats detail rows with virtualization as unsupported.

## Table of Contents

- [Enable DOM Virtualization](#enable-dom-virtualization)
- [Settings](#settings)
- [Expand and Collapse](#expand-and-collapse)
- [Compared with Virtual Scrolling](#compared-with-virtual-scrolling)
- [Limits](#limits)

## Enable DOM Virtualization

Set `enableDomVirtualization` and give the grid a fixed `height`. Without a height, the grid has no visible area to virtualize.

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-large-tree',
  template: `
    <ejs-treegrid
      [dataSource]='data'
      childMapping='subtasks'
      height='400'
      [enableDomVirtualization]='true'>
      <e-columns>
        <e-column field='TaskID' headerText='ID' width='90' isPrimaryKey='true'></e-column>
        <e-column field='TaskName' headerText='Task' width='250'></e-column>
      </e-columns>
    </ejs-treegrid>
  `
})
export class LargeTreeComponent {
  public data: Object[] = [];
}
```

For a flat list that uses `idMapping` and `parentIdMapping`, the same property works. The TreeGrid builds the hierarchy from the flat list, and the grid virtualizes the result.

## Settings

`domVirtualizationSettings` passes values to the inner grid. These are the defaults in the TreeGrid spec:

| Property | Default | Meaning |
|----------|---------|---------|
| `virtualDomType` | `'Row'` | The only value the TreeGrid documents. Other values are not checked. |
| `rowBuffer` | `5` | Extra rows rendered above and below the visible area. |
| `scrollThrottle` | `0` | Delay in milliseconds for scroll handling. |
| `autoRowHeight` | `false` | Measures row heights instead of using a fixed height. |

```typescript
<ejs-treegrid
  [enableDomVirtualization]='true'
  [domVirtualizationSettings]='{ rowBuffer: 10, scrollThrottle: 20 }'>
```

The grid applies these values. The TreeGrid does not validate them.

## Expand and Collapse

Expand and collapse change the list of visible records. The TreeGrid updates the record's `expanded` flag, removes the descendants of a collapsed row from the visible list, and keeps them in a cache. Re-expanding a row restores the cached rows, including their own collapsed sub-trees, and does not reload them.

Two events behave differently under DOM virtualization:
- `expandAll()` raises `collapsed` for both expand-all and collapse-all. It does not raise `expanding` or `collapsing`.
- Listen for `expanded` and `collapsed` in your code. Do not rely on `expanding` for this mode.

```typescript
<ejs-treegrid (collapsed)='onCollapsed($event)'></ejs-treegrid>
```

## Compared with Virtual Scrolling

| Feature | Setting | Rows in the DOM | Use |
|---------|---------|-----------------|-----|
| DOM virtualization | `enableDomVirtualization` | Only the visible rows and the buffer | Large hierarchies in a fixed-height grid |
| Virtual scrolling | `enableVirtualization` | A window of rows, with a virtual scroll bar | Large flat or tree data with fixed row heights |
| Infinite scrolling | `enableInfiniteScrolling` | Rows loaded in pages as the user scrolls | Data loaded from a server in chunks |

Set only one of these modes. When both `enableVirtualization` and `enableDomVirtualization` are true, the TreeGrid does not register the classic virtual scroll module.

## Limits

- **Detail rows:** detail rows are not supported with DOM virtualization.
- **Keyboard:** Arrow Down and Arrow Up skipping of hidden rows is disabled when `enableVirtualization` is on or a `rowTemplate` is set. The spec does not confirm the same rule for DOM virtualization. Test keyboard navigation in your own app.
- **Selection, editing and frozen columns:** the spec does not verify how these behave together with DOM virtualization. Test them before you ship.
- **Test coverage:** the TreeGrid test suite for this mode is weak. Check the behaviour your app needs in a real browser.

## Best Practices

1. Set a fixed `height` on the grid. Without it, every row renders.
2. Start with the default `rowBuffer` and increase it only if the user sees blank rows while scrolling fast.
3. Use `collapsed` and `expanded` for side effects, because `expanding` and `collapsing` do not run in every expand-all path.
4. Avoid detail templates in the same grid.
