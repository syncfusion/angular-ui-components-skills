# Excel Export

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Critical Rule: Async Methods](#critical-rule-async-methods)
- [Basic Export](#basic-export)
- [Export Options](#export-options)
- [Export Templates](#export-templates)
- [Exporting Server-Side](#exporting-server-side)
- [Setup and CSV Export](#setup-and-csv-export)
- [Show Spinner While Exporting](#show-spinner-while-exporting)
- [Custom Data Source and Hidden Columns](#custom-data-source-and-hidden-columns)
- [Custom Aggregate Export](#custom-aggregate-export)
- [Cell and Row Spanning](#cell-and-row-spanning)
- [Custom Date Format](#custom-date-format)
- [Merge Duplicate Cells](#merge-duplicate-cells)
- [Exporting Multiple Grids](#exporting-multiple-grids)
- [Exporting Hierarchy Grid](#exporting-hierarchy-grid)
- [Remove Header Row](#remove-header-row)
- [Formulas in Exported Cells](#formulas-in-exported-cells)
- [Pass Extra Parameters to the Server](#pass-extra-parameters-to-the-server)
- [CSV Limitations](#csv-limitations)

## When to Use This Skill

Use this skill when you need to:
- **Export to Excel** — Generate Excel files from grid data with formatting
- **Apply export options** — Configure Excel export with custom settings
- **Include templates in export** — Export formatted content from custom column templates
- **Server-side export** — Offload large exports to backend services
- **Auto-fit columns** — Automatically adjust column widths in exported file
- **Format numbers/dates** — Preserve formatting in exported Excel
- **Multi-sheet exports** — Create multiple sheets from grouped data
- **Async export handling** — Wait for export completion before proceeding

## Overview

Export grid data to Excel format with full formatting, formulas, and styling. Useful for reporting, data analysis, and archiving.

## Critical Rule: Async Methods

#### Rule 1: Export Methods Return Promises — Must Be Awaited

Export methods are asynchronous. If you don't await them, export may not complete before your code continues.

```typescript
// ❌ WRONG - Export might not complete
handleExport() {
  this.gridComponent.excelExport();  // Fire and forget
  console.log('Export complete');    // Runs before export finishes
}

// ✅ CORRECT - Wait for completion
async handleExport() {
  await this.gridComponent.excelExport();
  console.log('Export complete');  // Runs after export finishes
}

// ❌ WRONG - Multiple exports race condition
export() {
  this.gridComponent.excelExport();
  this.gridComponent.pdfExport();   // May not export all data correctly
}

// ✅ CORRECT - Export sequentially
async export() {
  await this.gridComponent.excelExport();  // Wait for Excel
  await this.gridComponent.pdfExport();    // Then PDF
}

// ❌ WRONG - Can't perform actions during export
export() {
  this.gridComponent.excelExport();
  this.disableButton();  // Runs before export completes
  this.showToast('Exporting...');
}

// ✅ CORRECT - Show feedback after export
async export() {
  try {
    this.disableButton();
    this.showToast('Exporting...');
    
    await this.gridComponent.excelExport();
    
    this.showToast('Export complete!', 'success');
  } finally {
    this.enableButton();
  }
}
```

---

## Basic Export

Export grid data to Excel with toolbar button:

```typescript
import { Component } from '@angular/core';
import { ToolbarItems } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-excel-export-grid',
  template: `
    <ejs-grid [dataSource]="data" 
              id='Grid'
              [toolbar]="['ExcelExport']"
              [allowExcelExport]='true'
              (toolbarClick)='toolbarClick($event)'
              [allowPaging]="true">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
        <e-column field="OrderDate" headerText="Order Date" type="date" format="yMd" width="130"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class ExcelExportGridComponent {
  data = [
    { OrderID: 10248, CustomerName: 'VINET', Freight: 32.38, OrderDate: new Date(1996, 6, 4) },
    { OrderID: 10249, CustomerName: 'TOMSP', Freight: 11.61, OrderDate: new Date(1996, 6, 5) },
    { OrderID: 10250, CustomerName: 'HANAR', Freight: 65.83, OrderDate: new Date(1996, 7, 16) }
  ];

  toolbarClick(args: ClickEventArgs): void {
    if (args.item.id === 'Grid_excelexport') { 
        // 'Grid_excelexport' -> Grid component id + _ + toolbar item name
        (this.grid as GridComponent).excelExport();
    }
  }
}
```

## Export Options

Configure export with custom options:

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent, ExcelExportProperties } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-excel-options-grid',
  template: `
    <button (click)="exportWithOptions()">Export with Options</button>
    <button (click)="exportSelected()">Export Selected Rows</button>
    
    <ejs-grid #grid [dataSource]="data" 
              [allowExcelExport]='true'
              [allowSelection]="true"
              [selectionSettings]="{ mode: 'Row', type: 'Multiple' }">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class ExcelOptionsGridComponent {
  @ViewChild('grid') grid!: GridComponent;

  data = [
    { OrderID: 10248, CustomerName: 'VINET', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', Freight: 11.61 },
    { OrderID: 10250, CustomerName: 'HANAR', Freight: 65.83 }
  ];

  exportWithOptions() {
    const excelExportProperties: ExcelExportProperties = {
      fileName: 'orders.xlsx',
      dataSource: this.data,
      columns: [
        { field: 'OrderID', headerText: 'Order ID', width: 100 },
        { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
        { field: 'Freight', headerText: 'Freight', format: 'C2', width: 120 }
      ]
    };
    this.grid.excelExport(excelExportProperties);
  }

  exportSelected() {
    const excelExportProperties: ExcelExportProperties = {
      fileName: 'selected-orders.xlsx',
      dataSource: this.data,
      isCollapsedStatePersist: true
    };
    this.grid.excelExport(excelExportProperties);
  }
}
```

## Export Templates

Use templates to customize exported content:

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent, ExcelExportProperties, ExcelExportEventArgs } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-excel-template-grid',
  template: `
    <ejs-grid #grid id='Grid' [dataSource]="data" 
              [toolbar]="['ExcelExport']"
              [allowExcelExport]='true'
              (toolbarClick)='toolbarClick($event)'
              (beforeExcelExport)="onBeforeExcelExport($event)">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class ExcelTemplateGridComponent {
  @ViewChild('grid') grid!: GridComponent;

  data = [
    { OrderID: 10248, CustomerName: 'VINET', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', Freight: 11.61 }
  ];

  onBeforeExcelExport(args: ExcelExportEventArgs) {
    const excelData = args.data;
    // Modify export data, add headers, styling, etc.
    console.log('Exporting to Excel:', excelData);
    // args.cancel = true; // Prevent export if needed
  }

  toolbarClick(args: ClickEventArgs): void {
    if (args.item.id === 'Grid_excelexport') { 
        // 'Grid_excelexport' -> Grid component id + _ + toolbar item name
        (this.grid as GridComponent).excelExport();
    }
  }
}
```

## Exporting Server-Side

Handle export on the server:

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent } from '@syncfusion/ej2-angular-grids';
import { HttpClient } from '@angular/common/http';

@Component({
  selector: 'app-excel-server-export-grid',
  template: `
    <button (click)="serverExport()">Export to Server</button>
    
    <ejs-grid #grid [dataSource]="data" [allowExcelExport]='true'>
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class ExcelServerExportGridComponent {
  @ViewChild('grid') grid!: GridComponent;

  data = [
    { OrderID: 10248, CustomerName: 'VINET' },
    { OrderID: 10249, CustomerName: 'TOMSP' }
  ];

  constructor(private http: HttpClient) { }

  serverExport() {
    const payload = { data: this.data };
    this.http.post('api/export/excel', payload, {
      responseType: 'blob'
    }).subscribe((result) => {
      // Download file
      const link = document.createElement('a');
      link.href = window.URL.createObjectURL(result);
      link.download = 'export.xlsx';
      link.click();
    });
  }
}
```


## Setup and CSV Export

Excel export needs three things:
1. Inject `ExcelExportService` in the component `providers`.
2. Set `[allowExcelExport]="true"`.
3. Call `excelExport()`. Call `csvExport()` for a CSV file.

Add `ExcelExport` and `CsvExport` to the toolbar. Toolbar item ids are the grid id plus `_excelexport` or `_csvexport`.

```typescript
import { Component, ViewChild } from '@angular/core';
import { ExcelExportService, GridComponent, GridModule, ToolbarItems, ToolbarService } from '@syncfusion/ej2-angular-grids';
import { ClickEventArgs } from '@syncfusion/ej2-angular-navigations';
import { data } from './datasource';

@Component({
  standalone: true,
  imports: [GridModule],
  providers: [ExcelExportService, ToolbarService],
  selector: 'app-root',
  template: `<ejs-grid #grid id="Grid" [dataSource]="data" [toolbar]="toolbarOptions"
               height="272px" [allowExcelExport]="true" (toolbarClick)="toolbarClick($event)">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
      <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') grid?: GridComponent;
  data = data;
  toolbarOptions: ToolbarItems[] = ['ExcelExport', 'CsvExport'];

  toolbarClick(args: ClickEventArgs): void {
    if (args.item.id === 'Grid_excelexport') {
      this.grid?.excelExport();
    } else if (args.item.id === 'Grid_csvexport') {
      this.grid?.csvExport();
    }
  }
}
```

## Show Spinner While Exporting

Call `showSpinner()` before the export starts. Call `hideSpinner()` in the `excelExportComplete` event. This tells the user the export is running.

```typescript
@Component({
  standalone: true,
  imports: [GridModule],
  providers: [ExcelExportService, ToolbarService],
  selector: 'app-root',
  template: `<ejs-grid #grid id="Grid" [dataSource]="data" [toolbar]="toolbarOptions"
               [allowExcelExport]="true" (excelExportComplete)="excelExportComplete()"
               (toolbarClick)="toolbarClick($event)">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="90"></e-column>
      <e-column field="CustomerName" headerText="Customer Name" width="120"></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') grid?: GridComponent;
  data = data;
  toolbarOptions: ToolbarItems[] = ['ExcelExport'];

  toolbarClick(args: ClickEventArgs): void {
    if (args.item.id === 'Grid_excelexport') {
      this.grid?.showSpinner();
      this.grid?.excelExport();
    }
  }
  excelExportComplete(): void {
    this.grid?.hideSpinner();
  }
}
```

## Custom Data Source and Hidden Columns

Set `dataSource` in `ExcelExportProperties` to export data that is not bound to the grid. The same property works for CSV. Records must use the same field names as the grid columns, because the export maps values by column `field`.

```typescript
toolbarClick(args: ClickEventArgs): void {
  if (args.item.id === 'Grid_excelexport') {
    const excelExportProperties: ExcelExportProperties = {
      dataSource: this.customData   // same field names as the grid columns
    };
    this.grid?.excelExport(excelExportProperties);
  }
}
```

Set `includeHiddenColumn: true` to export columns that have `[visible]="false"`. Hidden columns are skipped by default.

```typescript
this.grid?.excelExport({ includeHiddenColumn: true });
```

## Custom Aggregate Export

Set the aggregate column `type` to `Custom` and give it a `customAggregate` function. Inject `AggregateService`. The aggregate footer is exported with the data.

The function receives either an object with a `result` array (grouped or paged) or the plain array. Handle both.

```typescript
import { AggregateService, ExcelExportService, GridComponent, GridModule, ToolbarService } from '@syncfusion/ej2-angular-grids';

@Component({
  standalone: true,
  imports: [GridModule],
  providers: [ExcelExportService, ToolbarService, AggregateService],
  selector: 'app-root',
  template: `<ejs-grid #grid id="DefaultExport" [dataSource]="data" [toolbar]="toolbar"
               (toolbarClick)="toolbarClick($event)" [allowExcelExport]="true">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
      <e-column field="ShipCountry" headerText="Ship Country" width="150"></e-column>
    </e-columns>
    <e-aggregates>
      <e-aggregate>
        <e-columns>
          <e-column columnName="ShipCountry" type="Custom" [customAggregate]="customAggregateFn">
            <ng-template #footerTemplate let-data>{{ data.Custom }}</ng-template>
          </e-column>
        </e-columns>
      </e-aggregate>
    </e-aggregates>
  </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') grid?: GridComponent;
  data = data.slice(0, 20);
  toolbar = ['ExcelExport'];

  toolbarClick(args: ClickEventArgs): void {
    if (args.item.id === 'DefaultExport_excelexport') {
      this.grid?.excelExport();
    }
  }
  customAggregateFn = (customData: any) => {
    const rows: object[] = customData.result ? customData.result : customData;
    const count = rows.filter((item: any) => item.ShipCountry === 'Brazil').length;
    return `Brazil Count::${count}`;
  };
}
```

## Cell and Row Spanning

Set `rowSpan` and `colSpan` on the `queryCellInfo` event args to span cells in the grid. Repeat the spans in `excelQueryCellInfo` so the export keeps them. In that event, set `cell.rowSpan` and `cell.colSpan` (the `cell` is an `ExcelCell`).

```typescript
import { Column, ExcelCell, ExcelQueryCellInfoEventArgs, QueryCellInfoEventArgs } from '@syncfusion/ej2-angular-grids';

queryCellInfoEvent(args: QueryCellInfoEventArgs): void {
  const id = (args.data as any).OrderID;
  const field = (args.column as Column).field;
  if (id === 10248 && field === 'CustomerID') { args.rowSpan = 2; }
  if (id === 10250 && field === 'CustomerID') { args.colSpan = 2; }
}

excelQueryCellInfo(args: ExcelQueryCellInfoEventArgs): void {
  const id = (args.data as any).OrderID;
  const field = (args.column as Column).field;
  if (id === 10248 && field === 'CustomerID') { (args.cell as ExcelCell).rowSpan = 2; }
  if (id === 10250 && field === 'CustomerID') { (args.cell as ExcelCell).colSpan = 2; }
}
```

Bind both: `(queryCellInfo)="queryCellInfoEvent($event)" (excelQueryCellInfo)="excelQueryCellInfo($event)"`.

Note: `updateCell` does not support row and column spanning.

## Custom Date Format

Set the column `format` to a format options object. The export uses the same format as the grid.

```typescript
formatOption = { type: 'date', format: "EEE, MMM d, ''yy" };  // Thu, Jul 4, '96
```

```html
<e-column field="OrderDate" headerText="Order Date" width="130" [format]="formatOption" textAlign="Right"></e-column>
```

## Merge Duplicate Cells

To merge cells with equal values in a column, do two things:
- In `dataBound`, set `rowSpan` on the first cell of each run and hide the others with `e-hide`. This merges cells in the grid view.
- In `excelQueryCellInfo`, count equal consecutive `OrderID` values and set `rowSpan` on the first cell of the run.

Reset the counters in `excelExportComplete`. Without the reset, the next export starts with stale state.

```typescript
currentOrderID: number | null = null;
gridcells: HTMLElement | null = null;
rowspanCount = 1;

excelQueryCellInfo(args: ExcelQueryCellInfoEventArgs): void {
  if (args.column.field !== 'OrderID') { return; }
  const id = (args.data as any).OrderID;
  if (!this.currentOrderID) {
    this.currentOrderID = id;
    this.gridcells = args.cell as HTMLElement;
  } else if (this.currentOrderID === id) {
    this.rowspanCount++;
  } else {
    (this.gridcells as HTMLTableCellElement).rowSpan = this.rowspanCount;
    this.currentOrderID = id;
    this.gridcells = args.cell as HTMLElement;
    this.rowspanCount = 1;
  }
}

excelExportComplete(args: ExcelExportCompleteArgs): void {
  this.currentOrderID = null;
  this.gridcells = null;
  this.rowspanCount = 1;
}
```

Bind with `(excelQueryCellInfo)="excelQueryCellInfo($event)" (excelExportComplete)="excelExportComplete($event)" (dataBound)="onDataBound()"`. For the full `dataBound` row-hiding logic, see the Syncfusion "Merge duplicate cells on export" sample.

## Exporting Multiple Grids

List the grid ids in `[exportGrids]` on the grid that holds the toolbar. Call `excelExport(properties, true)` on that grid. The second argument `true` tells the grid to export a multi-grid workbook. Every exported grid needs `[allowExcelExport]="true"`.

`multipleExport.type`:
- `AppendToSheet`: grids go on the same sheet. `blankRows` sets the gap between grids (default 5).
- `NewSheet`: each grid goes on its own sheet.

```typescript
import { ExcelExportProperties, ExcelExportService, GridComponent, GridModule, ToolbarItems, ToolbarService } from '@syncfusion/ej2-angular-grids';

@Component({
  standalone: true,
  imports: [GridModule],
  providers: [ExcelExportService, ToolbarService],
  selector: 'app-root',
  template: `
    <ejs-grid #grid1 id="FirstGrid" [dataSource]="firstData" [toolbar]="toolbarOptions"
              [allowExcelExport]="true" (toolbarClick)="toolbarClick($event)" [exportGrids]="exportGrids">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
      </e-columns>
    </ejs-grid>
    <ejs-grid #grid2 id="SecondGrid" [dataSource]="secondData" [allowExcelExport]="true">
      <e-columns>
        <e-column field="EmployeeID" headerText="Employee ID" textAlign="Right" width="120"></e-column>
        <e-column field="FirstName" headerText="First Name" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid1') firstGrid?: GridComponent;
  firstData = data.slice(0, 5);
  secondData = employeeData.slice(0, 5);
  toolbarOptions: ToolbarItems[] = ['ExcelExport'];
  exportGrids = ['FirstGrid', 'SecondGrid'];

  toolbarClick = (args: ClickEventArgs) => {
    if (args.item.id === 'FirstGrid_excelexport') {
      const props: ExcelExportProperties = {
        multipleExport: { type: 'AppendToSheet', blankRows: 2 }  // or { type: 'NewSheet' }
      };
      this.firstGrid?.excelExport(props, true);
    }
  };
}
```

Limitation: multiple grid export is not supported with server-side exporting.

## Exporting Hierarchy Grid

Set `hierarchyExportMode` in `ExcelExportProperties`. Inject `DetailRowService` for the child grid.

| Mode | Behavior |
|------|----------|
| `Expanded` | Exports the master grid with expanded child grids |
| `All` | Exports the master grid with all child grids |
| `None` | Exports only the master grid |

```typescript
toolbarClick(args: ClickEventArgs): void {
  if (args.item.id === 'Grid_excelexport') {
    const exportProperties: ExcelExportProperties = { hierarchyExportMode: 'All' };
    this.grid?.excelExport(exportProperties);
  }
}
```

Child grid setup: `childGrid: GridModel = { dataSource: data, queryString: 'EmployeeID', columns: [...] }` and `providers: [ExcelExportService, ToolbarService, DetailRowService]`.

### Format child grid columns before export

The `exportDetailDataBound` event fires once per child grid during export. Change the child column format there.

```typescript
exportDetailDataBound(args: DetailDataBoundEventArgs): void {
  ((args.childGrid as GridModel).columns as ColumnModel[])[2].format = 'dd\\/MM\\/yyyy';
}
```

```html
<ejs-grid #grid id="Grid" [dataSource]="data" [childGrid]="childGrid" [allowExcelExport]="true"
          (exportDetailDataBound)="exportDetailDataBound($event)" (toolbarClick)="toolbarClick($event)">
```

Limitation: Excel allows seven nested outline levels. With more than seven levels, the file exports without the outline.

## Remove Header Row

Clear the header cell values in `excelHeaderQueryCellInfo`. Then remove the empty first row by wrapping the export module's `processGridExport` in the `created` event. This relies on an internal method, so test it after upgrades.

```typescript
excelHeaderQueryCellInfo(args: ExcelHeaderQueryCellInfoEventArgs): void {
  (args.gridCell as ExcelCell).value = '';
}

created(): void {
  const original = (this.grid!.excelExportModule as any).__proto__.processGridExport;
  (this.grid!.excelExportModule as any).__proto__.processGridExport = function (gobj: object, props: ExcelExport, r: boolean) {
    const rows = original.call(this, gobj, props, r);
    rows.shift();                                              // drop header row
    rows.forEach((item: any, index: number) => { item.index = index + 1; });  // renumber
    return rows;
  };
}
```

Bind with `(excelHeaderQueryCellInfo)="excelHeaderQueryCellInfo($event)" (created)="created()"`.

## Formulas in Exported Cells

Use a `valueAccessor` on a column to build the formula string. In `excelQueryCellInfo`, set `args.value` and `args.cell.formula`. Excel rows start at 1 and row 1 is the header, so data row index `i` is Excel row `i + 2`. Use `includeHiddenColumn: true` when the formula column is hidden.

```typescript
valueAccess = (field: string, data: Object[]) => {
  const cell = (this.data as Object[]).indexOf(data) + 2;
  return '=E' + cell + '+' + 'B' + cell;
};

excelQueryCellInfo(args: ExcelQueryCellInfoEventArgs): void {
  if (args.column.field === 'TotalPatents') {
    args.value = this.valueAccess(args.column.field, args.data as Object[]);
    (args.cell as CustomExcelCell).formula = args.value;
  }
}

toolbarClick(args: ClickEventArgs): void {
  if (args.item.id === 'Grid_excelexport') {
    this.grid?.excelExport({ includeHiddenColumn: true });
  }
}
// interface CustomExcelCell { formula: string; }
```

```html
<e-column field="TotalPatents" headerText="Total Patents" [visible]="false" [valueAccessor]="valueAccess" width="120"></e-column>
```

## Pass Extra Parameters to the Server

For remote data, add parameters with `Query.addParams` on the grid `query` before exporting. Save the old query first and restore it in `excelExportComplete`. Otherwise the extra parameter stays on every later request.

```typescript
import { Query } from '@syncfusion/ej2-data';

queryClone!: Query;

toolbarClick(args: ClickEventArgs): void {
  if (args.item.id === 'Grid_excelexport') {
    this.queryClone = this.grid.query;
    this.grid.query = new Query().addParams('recordcount', '15');
    this.grid.excelExport();
  }
}

excelExportComplete(args: ExcelExportCompleteArgs): void {
  this.grid.query = this.queryClone;
}
```

## CSV Limitations

CSV is plain text. It does not support cell rotation, font or color styling, column and row spanning, or formulas. Use `excelExport()` when you need those.
