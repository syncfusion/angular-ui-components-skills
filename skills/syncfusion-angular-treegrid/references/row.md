---
name: Row
description: 'Rows in Syncfusion Angular TreeGrid - row templates, detail row expansion, row drag-and-drop, row spanning, and row customization.'
---

# Rows

Rows display data records with support for templates, detail expansion, and drag-drop functionality.

## When to Use

Use row features when you need to:
- **Custom row templates** — Render entire rows with custom HTML layouts
- **Detail rows** — Show expandable detail information for each row
- **Row styling** — Apply custom styles based on data conditions
- **Row hover effects** — Highlight rows on user interaction
- **Row spanning** — Merge cells across columns in a row
- **Programmatic row manipulation** — Add, remove, or update rows dynamically

## Table of Contents
- [Row Templates](#row-templates)
- [Detail Rows](#detail-rows)
- [Row Customization](#row-customization)

## Row Templates

### Custom Row Template

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-treegrid',
  template: `
    <ejs-treegrid 
      [dataSource]='data'
      [childMapping]='childMapping'
      <e-columns>
        <e-column field='TaskID' headerText='Task ID' width='90'></e-column>
        <e-column field='TaskName' headerText='Task Name' width='200'></e-column>
      </e-columns>
      <ng-template #rowTemplate let-data>
        <tr>
          <td>{{ data.TaskID }}</td>
          <td><strong>{{ data.TaskName }}</strong></td>
        </tr>
      </ng-template>
    </ejs-treegrid>
  `
})
export class AppComponent {
  public data: Object[] = [];
  public childMapping: string = 'subtasks';
}
```

## Detail Rows

### Detail Template

```typescript
<ejs-treegrid 
  [dataSource]='data'
  [childMapping]='childMapping'>
  <ng-template #detailTemplate let-data>
    <div style="padding: 20px;">
      <h3>Task Details: {{ data.TaskName }}</h3>
      <p><strong>Duration:</strong> {{ data.Duration }} days</p>
      <p><strong>Progress:</strong> {{ data.Progress }}%</p>
    </div>
  </ng-template>
</ejs-treegrid>
```

### Detail Rows in a Tree

Each record with a `detailTemplate` gets a detail row below it. The detail rows follow the tree:

- **Collapse:** collapsing a parent hides its child rows and their detail rows.
- **Expand:** expanding a parent shows its child rows. Each child's detail row expands again.
- **Initial state:** on each data bind, the detail rows of root records expand. A child under a collapsed parent stays collapsed.
- **Events:** `detailDataBound` fires for each rendered detail row.

```typescript
<ejs-treegrid
  [dataSource]='data'
  childMapping='subtasks'
  (detailDataBound)='onDetailBound($event)'>
  <e-columns>
    <e-column field='TaskID' headerText='ID' width='90' isPrimaryKey='true'></e-column>
    <e-column field='TaskName' headerText='Task' width='250'></e-column>
  </e-columns>
  <ng-template #detailTemplate let-data>
    <div style="padding: 20px;">
      <p><strong>Duration:</strong> {{ data.Duration }} days</p>
    </div>
  </ng-template>
</ejs-treegrid>
```

Detail rows are not supported with DOM virtualization or with virtual row rendering. The TreeGrid reports this combination as an unsupported setup. See [dom-virtualization.md](dom-virtualization.md).

When you add a row while a detail template is set, the edit cell skips the detail expand column. The spec covers this case, and the add completes normally.

## Row Customization

### Row Height

```typescript
<ejs-treegrid 
  [dataSource]='data'
  [childMapping]='childMapping'
  [rowHeight]='36'>
  <!-- columns -->
</ejs-treegrid>
```

### Row Selection

```typescript
<ejs-treegrid 
  [selectionSettings]='{ type: "Multiple", mode: "Row" }'>
  <!-- columns -->
</ejs-treegrid>
```

### Row Styling

```typescript
<ejs-treegrid 
  (rowDataBound)='onRowDataBound($event)'>
  <!-- columns -->
</ejs-treegrid>
```

```typescript
onRowDataBound(args: any) {
  if (args.data.Status === 'Completed') {
    args.row.classList.add('completed-row');
  }
}
```

```css
.completed-row {
  background-color: #E8F5E9;
  opacity: 0.7;
}
```
