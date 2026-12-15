# PDF Export

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Critical Rule: Async Methods](#critical-rule-async-methods)
- [Basic PDF Export](#basic-pdf-export)
- [PDF Export Options](#pdf-export-options)
- [Custom Headers and Footers](#custom-headers-and-footers)
- [Exporting with Templates](#exporting-with-templates)
- [Setup](#setup)
- [Show Spinner While Exporting](#show-spinner-while-exporting)
- [Custom Data Source](#custom-data-source)
- [Custom Aggregate Export](#custom-aggregate-export)
- [Cell and Row Spanning](#cell-and-row-spanning)
- [Merge Duplicate Cells](#merge-duplicate-cells)
- [Custom Date Format](#custom-date-format)
- [Exporting Multiple Grids](#exporting-multiple-grids)
- [Exporting Hierarchy Grid](#exporting-hierarchy-grid)
- [Remove Header Row](#remove-header-row)

## When to Use This Skill

Use this skill when you need to:
- **Export to PDF** — Generate PDF files from grid data
- **Create reports** — Generate formatted reports for distribution
- **Custom PDF styling** — Control fonts, colors, and layout in PDF
- **Add headers/footers** — Include titles, page numbers, dates in PDF
- **Hierarchical export** — Export master-detail grids to PDF
- **Wide grid export** — Fit wide grids across PDF pages
- **Template export** — Include formatted content in PDF
- **Async export handling** — Wait for PDF generation completion

## Overview

Export grid data to PDF format for documentation, reports, and sharing. Supports custom styling, headers, footers, and hierarchical data.

## Critical Rule: Async Methods

#### Rule 1: PDF Export Methods Return Promises — Must Be Awaited

PDF export methods are asynchronous. Failing to await causes incomplete exports or race conditions.

```typescript
// ❌ WRONG - Export might not complete
@Component({...})
export class MyComponent {
  handleExport() {
    this.gridComponent.pdfExport();    // Fire and forget
    this.updateStatus('Done');         // Runs before export finishes
  }
}

// ✅ CORRECT - Wait for completion
@Component({...})
export class MyComponent {
  async handleExport() {
    await this.gridComponent.pdfExport();
    this.updateStatus('Export complete');  // Runs after export finishes
  }
}

// ❌ WRONG - Multiple exports race condition
export() {
  this.gridComponent.pdfExport();
  this.gridComponent.csvExport();   // Both may interfere
}

// ✅ CORRECT - Export sequentially
async export() {
  await this.gridComponent.pdfExport();   // Wait for PDF
  await this.gridComponent.csvExport();   // Then CSV
}

// ❌ WRONG - UI updates before export completes
export() {
  this.isExporting = true;
  this.gridComponent.pdfExport();
  this.isExporting = false;  // Too early
}

// ✅ CORRECT - Update UI after export
async export() {
  this.isExporting = true;
  try {
    await this.gridComponent.pdfExport();
    this.showSuccess('PDF exported');
  } catch (error) {
    this.showError('Export failed');
  } finally {
    this.isExporting = false;
  }
}
```

---

## Basic PDF Export

Export grid data to PDF with toolbar button:

```typescript
import { Component } from '@angular/core';
import { ToolbarItems } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-pdf-export-grid',
  template: `
    <ejs-grid id='Grid' [dataSource]="data" 
              [toolbar]="['PdfExport']"
              [allowPdfExport]='true'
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
export class PdfExportGridComponent {
  data = [
    { OrderID: 10248, CustomerName: 'VINET', Freight: 32.38, OrderDate: new Date(1996, 6, 4) },
    { OrderID: 10249, CustomerName: 'TOMSP', Freight: 11.61, OrderDate: new Date(1996, 6, 5) },
    { OrderID: 10250, CustomerName: 'HANAR', Freight: 65.83, OrderDate: new Date(1996, 7, 16) }
  ];

  toolbarClick(args: ClickEventArgs): void {
    if (args.item.id === 'Grid_pdfexport') { // 'Grid_pdfexport' -> Grid component id + _ + toolbar item name
        (this.grid as GridComponent).pdfExport();
    }
  }
}
```

## PDF Export Options

Configure PDF export with page setup and styling:

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent, PdfExportProperties } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-pdf-options-grid',
  template: `
    <button (click)="pdfExportOptions()">Export PDF with Options</button>
    <button (click)="pdfExportLandscape()">Export Landscape</button>
    
    <ejs-grid #grid [dataSource]="data" [allowPdfExport]='true'>
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class PdfOptionsGridComponent {
  @ViewChild('grid') grid!: GridComponent;

  data = [
    { OrderID: 10248, CustomerName: 'VINET', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', Freight: 11.61 },
    { OrderID: 10250, CustomerName: 'HANAR', Freight: 65.83 }
  ];

  pdfExportOptions() {
    const pdfExportProperties: PdfExportProperties = {
      fileName: 'orders.pdf',
      pageSize: 'A4',
      pageOrientation: 'Portrait'
    };
    this.grid.pdfExport(pdfExportProperties);
  }

  pdfExportLandscape() {
    const pdfExportProperties: PdfExportProperties = {
      fileName: 'orders-landscape.pdf',
      pageSize: 'A4',
      pageOrientation: 'Landscape',
      dataSource: this.data
    };
    this.grid.pdfExport(pdfExportProperties);
  }
}
```

## Custom Headers and Footers

Add headers and footers to PDF export:

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent, PdfExportProperties } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-pdf-header-footer-grid',
  template: `
    <button (click)="exportWithHeaderFooter()">Export with Header & Footer</button>
    
    <ejs-grid #grid [dataSource]="data" [allowPdfExport]='true'>
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class PdfHeaderFooterGridComponent {
  @ViewChild('grid') grid!: GridComponent;

  data = [
    { OrderID: 10248, CustomerName: 'VINET', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', Freight: 11.61 }
  ];

  exportWithHeaderFooter() {
    const pdfExportProperties: PdfExportProperties = {
      fileName: 'orders-report.pdf',
      pageOrientation: 'Portrait',
      pageSize: 'A4'
    };

    // Add custom header
    (pdfExportProperties as any).header = {
      fromTop: 0,
      height: 60,
      contents: [
        {
          type: 'text',
          value: 'Order Report',
          position: { x: 250, y: 20 },
          style: { fontSize: 20, bold: true }
        },
        {
          type: 'text',
          value: `Generated on ${new Date().toLocaleDateString()}`,
          position: { x: 250, y: 45 },
          style: { fontSize: 10 }
        }
      ]
    };

    // Add custom footer
    (pdfExportProperties as any).footer = {
      fromBottom: 160,
      height: 60,
      contents: [
        {
          type: 'pageNumber',
          format: 'Page ${$current} of ${$total}',
          position: { x: 250, y: 20 },
          style: { fontSize: 10 }
        }
      ]
    };

    this.grid.pdfExport(pdfExportProperties);
  }
}
```

## Exporting with Templates

Export grid with grouped data and templates:

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent, PdfExportProperties } from '@syncfusion/ej2-angular-grids';
import { GroupSettingsModel } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-pdf-template-grid',
  template: `
    <button (click)="exportGroupedPDF()">Export Grouped Data</button>
    
    <ejs-grid #grid [dataSource]="data"
              [allowGrouping]="true"
              [groupSettings]="groupSettings"
              [allowPdfExport]='true'>
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class PdfTemplateGridComponent {
  @ViewChild('grid') grid!: GridComponent;

  groupSettings: GroupSettingsModel = {
    columns: ['ShipCity']
  };

  data = [
    { OrderID: 10248, CustomerName: 'VINET', ShipCity: 'Reims', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', ShipCity: 'München', Freight: 11.61 },
    { OrderID: 10250, CustomerName: 'HANAR', ShipCity: 'Rio de Janeiro', Freight: 65.83 },
    { OrderID: 10251, CustomerName: 'VICTE', ShipCity: 'Rio de Janeiro', Freight: 41.34 }
  ];

  exportGroupedPDF() {
    const pdfExportProperties: PdfExportProperties = {
      fileName: 'grouped-orders.pdf',
      pageSize: 'A4',
      pageOrientation: 'Landscape'
    };
    this.grid.pdfExport(pdfExportProperties);
  }
}
```


## Setup

PDF export needs three things:
1. Inject `PdfExportService` in the component `providers`.
2. Set `[allowPdfExport]="true"`.
3. Call `pdfExport()`.

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent, GridModule, PdfExportService, ToolbarItems, ToolbarService } from '@syncfusion/ej2-angular-grids';
import { ClickEventArgs } from '@syncfusion/ej2-angular-navigations';
import { data } from './datasource';

@Component({
  standalone: true,
  imports: [GridModule],
  providers: [PdfExportService, ToolbarService],
  selector: 'app-root',
  template: `<ejs-grid #grid id="Grid" [dataSource]="data" [toolbar]="toolbarOptions"
               height="272px" [allowPdfExport]="true" (toolbarClick)="toolbarClick($event)">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') grid?: GridComponent;
  data = data;
  toolbarOptions: ToolbarItems[] = ['PdfExport'];

  toolbarClick(args: ClickEventArgs): void {
    if (args.item.id === 'Grid_pdfexport') {   // grid id + _ + toolbar item name
      this.grid?.pdfExport();
    }
  }
}
```

## Show Spinner While Exporting

Call `showSpinner()` before `pdfExport()`. Call `hideSpinner()` in the `pdfExportComplete` event.

```typescript
toolbarClick(args: ClickEventArgs): void {
  if (args.item.id === 'Grid_pdfexport') {
    this.grid?.showSpinner();
    this.grid?.pdfExport();
  }
}
pdfExportComplete(): void {
  this.grid?.hideSpinner();
}
```

```html
<ejs-grid #grid id="Grid" [dataSource]="data" [toolbar]="toolbarOptions" [allowPdfExport]="true"
          (pdfExportComplete)="pdfExportComplete()" (toolbarClick)="toolbarClick($event)">
```

## Custom Data Source

Set `dataSource` in `PdfExportProperties` to export data that is not bound to the grid. Records must use the same field names as the grid columns, because the export maps values by column `field`.

```typescript
toolbarClick(args: ClickEventArgs): void {
  if (args.item.id === 'Grid_pdfexport') {
    const pdfExportProperties: PdfExportProperties = { dataSource: changedData };
    this.grid?.pdfExport(pdfExportProperties);
  }
}
```

## Custom Aggregate Export

Set the aggregate column `type` to `Custom` and give it a `customAggregate` function. The function receives an object with a `result` array or the plain array. Handle both.

```typescript
import { AggregateService, PdfExportService, ToolbarService } from '@syncfusion/ej2-angular-grids';

// providers: [PdfExportService, ToolbarService, AggregateService]
customAggregateFn = (customData: object[] | { result?: object[] }) => {
  let rows: object[] = [];
  if ('result' in customData && Array.isArray(customData.result)) {
    rows = customData.result;
  } else if (Array.isArray(customData)) {
    rows = customData;
  }
  const brazilCount = rows.filter((item: any) => item.ShipCountry === 'Brazil').length;
  return `Brazil count: ${brazilCount}`;
};
```

```html
<e-aggregates>
  <e-aggregate>
    <e-columns>
      <e-column columnName="ShipCountry" type="Custom" [customAggregate]="customAggregateFn">
        <ng-template #footerTemplate let-data>{{ data.Custom }}</ng-template>
      </e-column>
    </e-columns>
  </e-aggregate>
</e-aggregates>
```

## Cell and Row Spanning

Set `rowSpan` and `colSpan` on the `queryCellInfo` args to span cells in the grid. Repeat them in `pdfQueryCellInfo`. In that event, set `args.cell.rowSpan` for row spans and `args.colSpan` for column spans.

```typescript
import { Column, PdfQueryCellInfoEventArgs, QueryCellInfoEventArgs } from '@syncfusion/ej2-angular-grids';

queryCellInfoEvent(args: QueryCellInfoEventArgs): void {
  const id = (args.data as any).OrderID;
  const field = (args.column as Column).field;
  if (id === 10248 && field === 'CustomerID') { args.rowSpan = 2; }
  if (id === 10250 && field === 'CustomerID') { args.colSpan = 2; }
}

pdfQueryCellInfo(args: PdfQueryCellInfoEventArgs): void {
  const id = (args.data as any).OrderID;
  const field = (args.column as Column).field;
  if (id === 10248 && field === 'CustomerID') { (args.cell as { rowSpan?: number }).rowSpan = 2; }
  if (id === 10250 && field === 'CustomerID') { args.colSpan = 2; }
}
```

Bind both: `(queryCellInfo)="queryCellInfoEvent($event)" (pdfQueryCellInfo)="pdfQueryCellInfo($event)"`. Add `gridLines="Both"` to make the spans visible.

Note: `updateCell` does not support row and column spanning.

## Merge Duplicate Cells

Set `[enableRowSpan]="true"` on the grid to merge equal cells in the view. For the PDF, count equal consecutive values in `pdfQueryCellInfo` and set `rowSpan` on the first `PdfGridCell` of the run. Reset the state in `pdfExportComplete`.

```typescript
import { PdfGridCell } from '@syncfusion/ej2-pdf-export';

currentCell: PdfGridCell | null = null;
currentOrderID: number | null = null;
cellIndexCount = 1;

pdfQueryCellInfo(args: PdfQueryCellInfoEventArgs): void {
  if (!args.column || args.column.field !== 'OrderID') { return; }
  const id = (args.data as any).OrderID;
  if (!this.currentOrderID) {
    this.currentOrderID = id;
    this.currentCell = args.cell as PdfGridCell;
  } else if (this.currentOrderID === id) {
    this.cellIndexCount++;
  } else {
    (this.currentCell as PdfGridCell).rowSpan = this.cellIndexCount;
    this.currentOrderID = id;
    this.currentCell = args.cell as PdfGridCell;
    this.cellIndexCount = 1;
  }
}

pdfExportComplete(args: PdfExportCompleteArgs): void {
  this.currentOrderID = null;
  this.currentCell = null;
  this.cellIndexCount = 1;
}
```

```html
<ejs-grid #grid id="Grid" [dataSource]="data" [enableRowSpan]="true" [allowPdfExport]="true"
          (pdfQueryCellInfo)="pdfQueryCellInfo($event)" (pdfExportComplete)="pdfExportComplete($event)">
```

## Custom Date Format

Set the column `format` to a format options object. The PDF uses the same format as the grid.

```typescript
formatOptions = { type: 'date', format: "EEE, MMM d, ''yy" };  // Thu, Jul 4, '96
```

```html
<e-column field="OrderDate" headerText="Order Date" [format]="formatOptions" width="100"></e-column>
```

## Exporting Multiple Grids

List the grid ids in `[exportGrids]` on the grid that holds the toolbar. Call `pdfExport(properties, true)` on that grid. Every exported grid needs `[allowPdfExport]="true"`.

`multipleExport.type`:
- `AppendToPage`: grids go on the same page. `blankSpace` sets the gap between grids.
- `NewPage`: each grid starts on a new page.

```typescript
@Component({
  standalone: true,
  imports: [GridModule],
  providers: [PdfExportService, ToolbarService],
  selector: 'app-root',
  template: `
    <ejs-grid #firstGrid id="FirstGrid" [dataSource]="firstGridData" [toolbar]="toolbarOptions"
              [allowPdfExport]="true" (toolbarClick)="toolbarClick($event)" [exportGrids]="exportGrids">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="90"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="100"></e-column>
      </e-columns>
    </ejs-grid>
    <ejs-grid #secondGrid id="SecondGrid" [dataSource]="secondGridData" [allowPdfExport]="true">
      <e-columns>
        <e-column field="EmployeeID" headerText="Employee ID" textAlign="Right" width="90"></e-column>
        <e-column field="FirstName" headerText="First Name" width="100"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  @ViewChild('firstGrid') firstGrid?: GridComponent;
  firstGridData = data;
  secondGridData = employeeData;
  toolbarOptions: ToolbarItems[] = ['PdfExport'];
  exportGrids = ['FirstGrid', 'SecondGrid'];

  toolbarClick = (args: ClickEventArgs) => {
    if (args.item.id === 'FirstGrid_pdfexport') {
      const props: PdfExportProperties = {
        multipleExport: { type: 'AppendToPage', blankSpace: 10 }  // or { type: 'NewPage' }
      };
      this.firstGrid?.pdfExport(props, true);
    }
  };
}
```

Limitation: multiple grid export is not supported with server-side exporting.

## Exporting Hierarchy Grid

Set `hierarchyExportMode` in `PdfExportProperties`. Inject `DetailRowService` for the child grid.

| Mode | Behavior |
|------|----------|
| `Expanded` | Exports the master grid with expanded child grids |
| `All` | Exports the master grid with all child grids |
| `None` | Exports only the master grid |

```typescript
childGrid: GridModel = {
  dataSource: data,
  queryString: 'EmployeeID',
  columns: [
    { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 90 },
    { field: 'CustomerID', headerText: 'Customer ID', width: 100 }
  ]
};

toolbarClick(args: ClickEventArgs): void {
  if (args.item.id === 'Grid_pdfexport') {
    const exportProperties: PdfExportProperties = { hierarchyExportMode: 'All' };
    this.grid?.pdfExport(exportProperties);
  }
}
// providers: [PdfExportService, ToolbarService, DetailRowService]
```

### Format child grid columns before export

The `exportDetailDataBound` event fires once per child grid during export. Change the child column format there.

```typescript
exportDetailDataBound(args: DetailDataBoundEventArgs): void {
  ((args.childGrid as GridModel).columns as ColumnModel[])[2].format = { type: 'date', format: 'dd\\/MM\\/yyyy' };
}
```

```html
<ejs-grid #grid id="Grid" [dataSource]="data" [childGrid]="childGrid" [allowPdfExport]="true"
          (exportDetailDataBound)="exportDetailDataBound($event)" (toolbarClick)="toolbarClick($event)">
```

## Remove Header Row

In `pdfHeaderQueryCellInfo`, set the header cell value to an empty string and its height to an empty string. The header then takes no space.

```typescript
import { PdfHeaderQueryCellInfoEventArgs } from '@syncfusion/ej2-angular-grids';

pdfHeaderQueryCellInfo({ cell }: PdfHeaderQueryCellInfoEventArgs): void {
  const typedCell = cell as { value: string; height: string };
  typedCell.value = '';
  typedCell.height = '';
}
```

```html
<ejs-grid #grid id="Grid" [dataSource]="data" [allowPdfExport]="true"
          (pdfHeaderQueryCellInfo)="pdfHeaderQueryCellInfo($event)" (toolbarClick)="toolbarClick($event)">
```
