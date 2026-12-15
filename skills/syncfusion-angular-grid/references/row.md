# Row

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Row Properties](#row-properties)
- [Row Events](#row-events)
- [Row Templates](#row-templates)
- [Detail Templates](#detail-templates)
- [Row Spanning](#row-spanning)
- [Row Number](#row-number)

## When to Use This Skill

Use this skill when you need to:
- **Configure row behavior** — Set row height, styles, and properties
- **Handle row events** — Respond to row selection, hover, click events
- **Row templates** — Customize row content with HTML templates
- **Detail templates** — Show expanded detail content for rows
- **Row styling** — Apply conditional styling to rows
- **Row selection** — Control single/multiple row selection
- **Row visibility** — Show/hide rows based on conditions
- **Row numbers** — Show the position of each row in the current view

## Overview

Rows are the horizontal containers that display individual records from your data source. Control row behavior through properties, templates, and events.

## Row Properties

Access and configure row properties:

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-row-grid',
  template: `
    <ejs-grid #grid [dataSource]="data" height="400">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="TotalAmount" headerText="Amount" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class RowGridComponent {
  @ViewChild('grid') grid!: GridComponent;

  data = [
    { OrderID: 10248, CustomerName: 'VINET', TotalAmount: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', TotalAmount: 11.61 },
    { OrderID: 10250, CustomerName: 'HANAR', TotalAmount: 65.83 }
  ];

  ngAfterViewInit() {
    // Access row height
    const rowHeight = this.grid.getRowHeight();
    console.log('Row height:', rowHeight);

    // Get rows
    const rows = this.grid.getRows();
    rows.forEach((row, index) => {
      console.log(`Row ${index}:`, row);
    });
  }
}
```

## Row Events

Handle row-related events:

```typescript
import { Component } from '@angular/core';
import { RowSelectEventArgs, RowDeselectEventArgs } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-row-events-grid',
  template: `
    <ejs-grid [dataSource]="data" 
              (rowSelecting)="onRowSelecting($event)"
              (rowSelected)="onRowSelected($event)"
              (rowDeselecting)="onRowDeselecting($event)">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class RowEventsGridComponent {
  data = [
    { OrderID: 10248, CustomerName: 'VINET' },
    { OrderID: 10249, CustomerName: 'TOMSP' }
  ];

  onRowSelecting(args: RowSelectEventArgs) {
    console.log('Row selecting:', args.data);
    // args.cancel = true; // To prevent selection
  }

  onRowSelected(args: RowSelectEventArgs) {
    console.log('Row selected:', args.data);
  }

  onRowDeselecting(args: RowDeselectEventArgs) {
    console.log('Row deselecting:', args.data);
  }
}
```

## Row Templates

Set `rowTemplate` with an `<ng-template #rowTemplate let-data>` inside the grid. The template replaces the whole `<tr>`, so it must emit one `<td>` per column. Keep the `<e-column>` definitions: they supply the header cells.

```typescript
import { Component } from '@angular/core';
import { GridModule } from '@syncfusion/ej2-angular-grids';
import { Internationalization } from '@syncfusion/ej2-base';

const intl = new Internationalization();

@Component({
  imports: [GridModule],
  standalone: true,
  selector: 'app-row-template-grid',
  template: `
    <ejs-grid [dataSource]="data" height="335">
      <e-columns>
        <e-column headerText="Employee Image" width="150" textAlign="Center"></e-column>
        <e-column headerText="Employee Details" width="300" textAlign="Center"></e-column>
      </e-columns>
      <ng-template #rowTemplate let-data>
        <tr>
          <td><img src="{{ data.EmployeeID }}.png" alt="{{ data.EmployeeID }}" /></td>
          <td>
            {{ data.FirstName }} {{ data.LastName }}<br />
            Hired: {{ format(data.HireDate) }}
          </td>
        </tr>
      </ng-template>
    </ejs-grid>`
})
export class RowTemplateGridComponent {
  data = [{ EmployeeID: 1, FirstName: 'Nancy', LastName: 'Davolio', HireDate: new Date(2010, 5, 1) }];

  format(value: Date): string {
    return intl.formatDate(value, { skeleton: 'yMd', type: 'date' });
  }
}
```

### Formatting inside a row template

The column `format` property is ignored when `rowTemplate` is used. Format values yourself. Call a component method that uses `Internationalization.formatDate` (as above), or use Angular pipes.

### Syncfusion controls in a row template

Place controls such as `ejs-chiplist`, `ejs-numerictextbox`, `ejs-datepicker` or `ejs-dropdownlist` in the `<td>` cells. Import each control's module in the component (for example `NumericTextBoxAllModule`, `DatePickerAllModule`, `DropDownListAllModule`, `ChipListModule`). Bind with `[(value)]="data.Quantity"`.

```html
<ng-template #rowTemplate let-data>
  <tr>
    <td><ejs-chiplist [text]="data.OrderID"></ejs-chiplist></td>
    <td><ejs-numerictextbox width="150" [(value)]="data.Quantity"></ejs-numerictextbox></td>
    <td><ejs-datepicker width="100" [value]="data.OrderDate"></ejs-datepicker></td>
    <td><ejs-dropdownlist width="100" [(value)]="data.OrderStatus" [dataSource]="dropData"></ejs-dropdownlist></td>
  </tr>
</ng-template>
```

### Chart in a grid

To show a chart in each row, the docs use a column `template` (`<ng-template #template let-data>` inside `<e-column>`). Give every chart a unique id, such as `chart-container-{{data.EmployeeID}}`, and supply its data from a method. Import `ChartModule` and `ChartAllModule`, and provide the series services (`CategoryService`, `ColumnSeriesService`, `LineSeriesService`, `LegendService`, `ChartAnnotationService`).

```html
<e-column headerText="Employee Performance" width="300">
  <ng-template #template let-data>
    <ejs-chart id="chart-container-{{data.EmployeeID}}" [primaryXAxis]="primaryXAxis"
               [dataSource]="getChartData(data.EmployeeID)" height="150">
      <e-series-collection>
        <e-series type="Column" xName="month" yName="performance"></e-series>
      </e-series-collection>
    </ejs-chart>
  </ng-template>
</e-column>
```

### Row template limitations

Row template does not work with: filtering, paging, sorting, searching, RTL, export, context menu, state persistence, selection, grouping, editing, frozen rows and columns, virtual and infinite scrolling, column chooser, column menu, detail row, foreign key column, resizing, reordering, aggregates, clipboard, adaptive view.

Use a column template instead when you need these features.

## Detail Templates

A detail template shows extra content in an expandable row under each record.

1. Provide `DetailRowService` in `providers`. Without it no expand icon appears.
2. Add `<ng-template #detailTemplate let-data>` inside `<ejs-grid>`. Do not bind `[detailTemplate]` and do not add an `<e-column type="expand">`. The grid adds the expand column.
3. Use `data` for the row record.

```typescript
import { Component, OnInit } from '@angular/core';
import { DetailRowService, GridModule } from '@syncfusion/ej2-angular-grids';
import { employeeData } from './datasource';

@Component({
  imports: [GridModule],
  providers: [DetailRowService],
  standalone: true,
  selector: 'app-detail-template-grid',
  template: `
    <ejs-grid [dataSource]="data" height="315">
      <e-columns>
        <e-column field="FirstName" headerText="First Name" width="140"></e-column>
        <e-column field="LastName" headerText="Last Name" width="140"></e-column>
        <e-column field="Country" headerText="Country" width="150"></e-column>
      </e-columns>
      <ng-template #detailTemplate let-data>
        <div style="padding: 10px">
          <img src="{{ data.EmployeeID }}.png" alt="{{ data.EmployeeID }}" />
          <span>{{ data.Title }}, {{ data.City }}</span>
        </div>
      </ng-template>
    </ejs-grid>`
})
export class DetailTemplateGridComponent implements OnInit {
  data?: object[];
  ngOnInit(): void { this.data = employeeData; }
}
```

### Render a component (nested grid) in the detail row

Put an empty placeholder element in the template. Create the component in the `detailDataBound` event and call `appendTo` on the placeholder. `args.detailElement` is the detail row element and `args.data` is the parent record.

```typescript
import { DetailDataBoundEventArgs, Grid } from '@syncfusion/ej2-angular-grids';

// template: <ng-template #detailTemplate let-data><div class="custom-grid"></div></ng-template>
// grid:     (detailDataBound)="detailDataBound($event)"

detailDataBound(e: DetailDataBoundEventArgs) {
  const detail = new Grid({
    dataSource: orders.filter(o => o.EmployeeID === (e.data as any).EmployeeID),
    columns: [
      { field: 'OrderID', headerText: 'Order ID', width: 110 },
      { field: 'CustomerID', headerText: 'Customer', width: 140 }
    ]
  });
  detail.appendTo((e.detailElement as HTMLElement).querySelector('.custom-grid') as HTMLElement);
}
```

### Expand and collapse from code

Use `grid.detailRowModule`:

| Method | Effect |
|---|---|
| `expand(index)` | Expand the detail row at the row index |
| `collapse(index)` | Collapse the detail row at the row index |
| `expandAll()` | Expand every detail row |
| `collapseAll()` | Collapse every detail row |

```typescript
@ViewChild('grid') grid!: GridComponent;
expandRow(index: number) { this.grid.detailRowModule.expand(index); }
```

### Customize the expand icon

Override these classes. The code points come from the Syncfusion icon font.

```css
.e-grid .e-icon-grightarrow::before { content: "\e655"; } /* collapsed */
.e-grid .e-icon-gdownarrow::before  { content: "\e304"; } /* expanded */
```

### Detail template limitations

Not supported with: frozen rows and columns, immutable mode, virtual scrolling, print, row template, row spanning, column spanning, lazy load grouping, state persistence.

## Row Spanning

### Automatic Row Spanning

Set `[enableRowSpan]="true"` on the grid. The grid merges vertically adjacent cells that hold the same value. No event code is needed.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, SortService } from '@syncfusion/ej2-angular-grids';
import { telecastData } from './datasource';

@Component({
  imports: [GridModule],
  providers: [SortService],
  standalone: true,
  selector: 'app-root',
  template: `
    <ejs-grid [dataSource]="data" gridLines="Both" [enableRowSpan]="true"
              [allowSelection]="false" [enableHover]="false" height="335">
      <e-columns>
        <e-column field="Channel" headerText="Channel" width="150" isPrimaryKey="true"></e-column>
        <e-column field="Genre" headerText="Genre" width="120"></e-column>
        <e-column field="Program12AM" headerText="12 AM" width="110"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  data?: object[];
  ngOnInit(): void { this.data = telecastData; }
}
```

### Disable Spanning for a Column

Set `[enableRowSpan]="false"` on a column to stop merging in that column only.

```html
<e-column field="Genre" headerText="Genre" width="120" [enableRowSpan]="false"></e-column>
```

### Manual Spanning with queryCellInfo

`queryCellInfo` fires for each cell. Set `args.rowSpan` to merge cells downward and `args.colSpan` to merge cells to the right. Use both together for a block.

```typescript
import { Column, QueryCellInfoEventArgs } from '@syncfusion/ej2-angular-grids';

// <ejs-grid ... (queryCellInfo)="queryCellInfo($event)">
queryCellInfo(args: QueryCellInfoEventArgs) {
  const field = (args.column as Column).field;
  const row = args.data as { EmployeeID: number };
  if (row.EmployeeID === 10001) {
    if (field === 'EmployeeName') { args.rowSpan = 2; }                  // two rows
    else if (field === '1:00') { args.colSpan = 3; args.rowSpan = 2; }   // block
  }
}
```

To skip spanning for a page or action, check `args.requestType` inside the handler and return early.

### Limitations

- `updateCell` does not work on spanned cells.
- Not supported with: virtual scrolling, infinite scrolling, column virtualization, grouping (including lazy load grouping), row drag and drop, autofill, inline and batch editing, CRUD operations, detail template, export, foreign key columns, hierarchy grid.

## Row Number

A row number column shows the position of each row in the current view. Set `type="RowNumber"` on an `<e-column>`. The column is read-only and has no `field`, so the data source does not need a row number property.

The grid renumbers the rows after paging, sorting, filtering, and grouping. The numbers always match what the user sees. Use `textAlign` to position the numbers, for example `Center`.

The following example adds a row number column in front of the data. Sorting and filtering are enabled, so the numbers change when the user sorts or filters. The `ProductID` column is the primary key and is hidden.

```typescript
import { Component } from '@angular/core';
import { FilterService, GridModule, SortService } from '@syncfusion/ej2-angular-grids';
import { productData } from './datasource';

@Component({
  imports: [GridModule],
  providers: [SortService, FilterService],
  standalone: true,
  selector: 'app-row-number-grid',
  template: `
    <ejs-grid [dataSource]="data" [allowSorting]="true" [allowFiltering]="true" height="273">
      <e-columns>
        <e-column type="RowNumber" textAlign="Center" width="70"></e-column>
        <e-column field="ProductID" headerText="Product ID" [visible]="false" [isPrimaryKey]="true" type="number"></e-column>
        <e-column field="ProductName" headerText="Products" width="160"></e-column>
        <e-column field="Category" headerText="Category" width="140"></e-column>
        <e-column field="SellingPrice" headerText="Price" width="130" format="C" textAlign="Right"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class RowNumberGridComponent {
  data = productData;
}
```

Bootstrap the standalone component in `main.ts`:

```typescript
import { bootstrapApplication } from '@angular/platform-browser';
import { RowNumberGridComponent } from './app/row-number-grid.component';

bootstrapApplication(RowNumberGridComponent).catch((err) => console.error(err));
```

Keep `[isPrimaryKey]="true"` on the key column even when the key is hidden. Editing and row lookup depend on it.
