# Print

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Basic Printing](#basic-printing)
- [Page Setup](#page-setup)
- [Programmatic Printing](#programmatic-printing)
- [Print Visible Page](#print-visible-page)
- [Print Only Selected Records](#print-only-selected-records)
- [Print Hierarchy Grids](#print-hierarchy-grids)
- [Print Master Detail Grids](#print-master-detail-grids)
- [Print Large Number of Columns](#print-large-number-of-columns)
- [Show or Hide Columns During Printing](#show-or-hide-columns-during-printing)
- [Add Title to Print Header](#add-title-to-print-header)
- [Print Full Data Sets](#print-full-data-sets)
- [Retain Grid Styles While Printing](#retain-grid-styles-while-printing)
- [Print Grid with Other Components](#print-grid-with-other-components)

## When to Use This Skill

Use this skill when you need to:
- Add a Print button to the grid toolbar
- Trigger printing from an external button
- Print only the current page or only selected rows
- Print hierarchy or master-detail grids
- Show or hide columns, add a title, or keep styles in the printed output
- Print the grid together with another component such as a chart

## Overview

The grid builds a printable copy of itself. Start printing with the `Print` toolbar item or with the `print` method. Related members: `printMode`, `hierarchyPrintMode`, and the `beforePrint` and `printComplete` events.

## Basic Printing

Add `Print` to `toolbar` and inject `ToolbarService`. The Print button then appears in the toolbar.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, ToolbarItems, ToolbarService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [ToolbarService],
  template: `
    <ejs-grid [dataSource]="data" [toolbar]="toolbarOptions" height="272px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public toolbarOptions?: ToolbarItems[];

  ngOnInit(): void {
    this.data = [
      { OrderID: 10248, CustomerID: 'VINET', ShipCity: 'Reims', ShipName: 'Vins et alcools Chevalier' },
      { OrderID: 10249, CustomerID: 'TOMSP', ShipCity: 'Münster', ShipName: 'Toms Spezialitäten' }
    ];
    this.toolbarOptions = ['Print'];
  }
}
```

## Page Setup

Layout, paper size and margins cannot be set from JavaScript. Set them in the browser print dialog (Chrome, Firefox, Safari).

## Programmatic Printing

Call `print()` on the grid from any button.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { GridComponent, GridModule, PageService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, ButtonModule],
  providers: [PageService],
  template: `
    <button ejs-button cssClass="e-primary" id="print" (click)="print()">Print</button>
    <ejs-grid #grid [dataSource]="data" height="280px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  @ViewChild('grid') public gridObj?: GridComponent;

  ngOnInit(): void {
    this.data = [
      { OrderID: 10248, CustomerID: 'VINET', ShipCity: 'Reims', ShipName: 'Vins et alcools Chevalier' }
    ];
  }

  print() {
    (this.gridObj as GridComponent).print();
  }
}
```

## Print Visible Page

The grid prints all pages by default. Set `printMode` to `CurrentPage` to print only the visible page. Values: `AllPages`, `CurrentPage`.

```typescript
import { Component, OnInit } from '@angular/core';
import { ChangeEventArgs, DropDownListAllModule } from '@syncfusion/ej2-angular-dropdowns';
import { GridModule, PageService, PageSettingsModel, ToolbarItems, ToolbarService } from '@syncfusion/ej2-angular-grids';

type PrintMode = 'AllPages' | 'CurrentPage';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, DropDownListAllModule],
  providers: [ToolbarService, PageService],
  template: `
    <div style="display:flex;">
      <label style="padding: 10px 10px 26px 0">Select Print Mode</label>
      <ejs-dropdownlist style="margin-top:5px" index="0" width="120"
        [fields]="{ text: 'text', value: 'value' }" [dataSource]="dropdownlist"
        (change)="onChange($event)"></ejs-dropdownlist>
    </div>
    <ejs-grid [dataSource]="data" [printMode]="printMode" [allowPaging]="true"
              [pageSettings]="pageOptions" [toolbar]="toolbarOptions">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public toolbarOptions?: ToolbarItems[];
  public pageOptions?: PageSettingsModel;
  public printMode: string = 'CurrentPage';
  public dropdownlist: Array<{ text: string; value: PrintMode }> = [
    { text: 'All Pages', value: 'AllPages' },
    { text: 'Current Page', value: 'CurrentPage' }
  ];

  ngOnInit(): void {
    this.data = []; // load your orders here
    this.toolbarOptions = ['Print'];
    this.pageOptions = { pageSize: 6 };
  }

  onChange(args: ChangeEventArgs): void {
    this.printMode = args.value as PrintMode;
  }
}
```

## Print Only Selected Records

The grid prints the whole `dataSource` by default. In `beforePrint`, replace the rows of the print copy with clones of the selected rows. `args.element` is the print element. Its `ej2_instances[0]` is the grid instance used for printing.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { GridComponent, GridModule, PageService, PageSettingsModel, PrintEventArgs, SelectionSettingsModel, ToolbarItems, ToolbarService } from '@syncfusion/ej2-angular-grids';
import { createElement } from '@syncfusion/ej2-base';

interface CustomElement extends Element {
  ej2_instances: any[];
}

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [ToolbarService, PageService],
  template: `
    <ejs-grid #grid id="grid" [dataSource]="data" [allowPaging]="true" [pageSettings]="pageOptions"
              [selectionSettings]="selectionSettings" (beforePrint)="beforePrint($event)" [toolbar]="toolbarOptions">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  @ViewChild('grid', { static: true }) public grid?: GridComponent;
  public data?: object[];
  public toolbarOptions?: ToolbarItems[];
  public pageOptions?: PageSettingsModel;
  public selectionSettings?: SelectionSettingsModel;

  ngOnInit(): void {
    this.data = []; // load your orders here
    this.toolbarOptions = ['Print'];
    this.pageOptions = { pageSize: 6 };
    this.selectionSettings = { type: 'Multiple' };
  }

  beforePrint(e: PrintEventArgs): void {
    let rows = (this.grid as GridComponent).getSelectedRows();
    if (rows.length) {
      const printGrid = (e.element as CustomElement).ej2_instances[0];
      printGrid.getContent().querySelector('tbody').remove();
      const tbody = createElement('tbody');
      rows = [...rows];
      for (let r = 0; r < rows.length; r++) {
        tbody.appendChild(rows[r].cloneNode(true));
      }
      printGrid.getContentTable().appendChild(tbody);
    }
  }
}
```

## Print Hierarchy Grids

By default the print includes the parent grid and its expanded child grids. Change this with `hierarchyPrintMode`:

| Mode | Behavior |
|------|----------|
| `Expanded` | Parent grid with expanded child grids (default) |
| `All` | Parent grid with all child grids, expanded or not |
| `None` | Parent grid only |

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ChangeEventArgs, DropDownListAllModule } from '@syncfusion/ej2-angular-dropdowns';
import { DetailRowService, GridComponent, GridModel, GridModule, ToolbarService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, DropDownListAllModule],
  providers: [DetailRowService, ToolbarService],
  template: `
    <div class="container"><h4>Select Mode</h4>
      <ejs-dropdownlist style="margin: 14px; width:250px;" [dataSource]="dropdownData"
        (change)="onModeChange($event)" popupHeight="220px"></ejs-dropdownlist>
    </div>
    <ejs-grid #grid [dataSource]="parentData" height="230px" [childGrid]="childGrid"
              [toolbar]="['Print']" [hierarchyPrintMode]="hierarchyPrintMode">
      <e-columns>
        <e-column field="EmployeeID" headerText="Employee ID" textAlign="Right" width="120"></e-column>
        <e-column field="FirstName" headerText="First Name" width="150"></e-column>
        <e-column field="LastName" headerText="Last Name" width="150"></e-column>
        <e-column field="City" headerText="City" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public parentData?: object[];
  public dropdownData: string[] = ['All', 'Expanded', 'None'];
  public hierarchyPrintMode: string = 'All';
  public childGrid: GridModel = {
    dataSource: [], // child orders; load your data here
    queryString: 'EmployeeID',
    columns: [
      { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120 },
      { field: 'CustomerID', headerText: 'Customer ID', width: 150 },
      { field: 'ShipCity', headerText: 'Ship City', width: 150 },
      { field: 'ShipName', headerText: 'Ship Name', width: 150 }
    ]
  };
  @ViewChild('grid') public grid?: GridComponent;

  ngOnInit(): void {
    this.parentData = []; // load your employees here
  }

  onModeChange(args: ChangeEventArgs): void {
    this.hierarchyPrintMode = args.value as string;
  }
}
```

## Print Master Detail Grids

Printing a master-detail layout prints only the master grid. Handle `beforePrint` and append the detail grid markup to `args.element` to include it.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { GridComponent, GridModule, PrintEventArgs, RowSelectEventArgs, ToolbarItems, ToolbarService } from '@syncfusion/ej2-angular-grids';

interface ItemType {
  CustomerName: string;
  CustomerID: string;
  ContactName: string;
}

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [ToolbarService],
  template: `
    <ejs-grid #mastergrid id="mastergrid" [dataSource]="masterdata" [selectedRowIndex]="1" [toolbar]="toolbar"
              (rowSelected)="onRowSelected($event)" (beforePrint)="beforePrint($event)">
      <e-columns>
        <e-column field="ContactName" headerText="Customer Name" width="150"></e-column>
        <e-column field="CompanyName" headerText="Company Name" width="150"></e-column>
        <e-column field="Address" headerText="Address" width="150"></e-column>
        <e-column field="Country" headerText="Country" width="130"></e-column>
      </e-columns>
    </ejs-grid>

    <div class="e-statustext" style="margin:8px">Showing orders of Customer: <b id="key"></b></div>

    <ejs-grid #detailgrid id="detailgrid" [dataSource]="[]" [allowSelection]="false">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="Freight" headerText="Freight" format="C2" width="100" type="number"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="150"></e-column>
        <e-column field="ShipCountry" headerText="Ship Country" width="150"></e-column>
        <e-column field="ShipAddress" headerText="Ship Address" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public toolbar?: ToolbarItems[];
  public masterdata?: object[];
  public orders: object[] = []; // all orders; load your data here

  @ViewChild('mastergrid') public mastergrid?: GridComponent;
  @ViewChild('detailgrid') public detailgrid?: GridComponent;

  ngOnInit(): void {
    this.masterdata = []; // load your customers here
    this.toolbar = ['Print'];
  }

  public onRowSelected(args: RowSelectEventArgs): void {
    const selected = args.data as ItemType;
    (this.detailgrid as GridComponent).dataSource = this.orders
      .filter((record: object) => (record as ItemType).CustomerName === selected.ContactName)
      .slice(0, 5);
    (document.getElementById('key') as Element).innerHTML = selected.ContactName;
  }

  public beforePrint(args: PrintEventArgs): void {
    const customElement = document.createElement('div');
    customElement.innerHTML =
      document.getElementsByClassName('e-statustext')[0].innerHTML +
      (this.detailgrid as GridComponent).element.innerHTML;
    customElement.appendChild(document.createElement('br'));
    (args.element as Element).append(customElement);
  }
}
```

## Print Large Number of Columns

The browser page size (usually A4) may not fit many columns, and the print preview cuts off the overflow. Lower the print scale in the browser print dialog so the content fits.

## Show or Hide Columns During Printing

Change `visible` in `toolbarClick`, then restore it in `printComplete`. This example shows the hidden Customer ID column and hides Ship City while printing. The print item id is `<gridId>_print`, here `Grid_print`.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { Column, GridComponent, GridModule, PageService, PageSettingsModel, ToolbarItems, ToolbarService } from '@syncfusion/ej2-angular-grids';
import { ClickEventArgs } from '@syncfusion/ej2-navigations';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [ToolbarService, PageService],
  template: `
    <ejs-grid #grid id="Grid" [dataSource]="data" (toolbarClick)="toolbarClick($event)" (printComplete)="printComplete()"
              [allowPaging]="true" [pageSettings]="pageOptions" [toolbar]="toolbarOptions">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" [visible]="false" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public toolbarOptions?: ToolbarItems[];
  public pageOptions?: PageSettingsModel;
  @ViewChild('grid') public grid?: GridComponent;

  ngOnInit(): void {
    this.data = []; // load your orders here
    this.toolbarOptions = ['Print'];
    this.pageOptions = { pageSize: 6 };
  }

  toolbarClick(args: ClickEventArgs) {
    if (args.item.id == 'Grid_print') {
      for (const column of (this.grid as GridComponent).columns) {
        if ((column as Column).field === 'CustomerID') {
          (column as Column).visible = true;
        } else if ((column as Column).field === 'ShipCity') {
          (column as Column).visible = false;
        }
      }
    }
  }

  printComplete() {
    for (const column of (this.grid as GridComponent).columns) {
      if ((column as Column).field === 'CustomerID') {
        (column as Column).visible = false;
      } else if ((column as Column).field === 'ShipCity') {
        (column as Column).visible = true;
      }
    }
  }
}
```

## Add Title to Print Header

Insert a title element at the start of `args.element` in `beforePrint`.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, PrintEventArgs, ToolbarItems, ToolbarService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [ToolbarService],
  template: `
    <ejs-grid [dataSource]="data" [toolbar]="toolbarOptions" height="272px" (beforePrint)="beforePrint($event)">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public toolbarOptions?: ToolbarItems[];

  ngOnInit(): void {
    this.data = []; // load your orders here
    this.toolbarOptions = ['Print'];
  }

  beforePrint(args: PrintEventArgs) {
    const div = document.createElement('div');
    div.innerHTML = 'Title here';
    div.style.textAlign = 'center';
    div.style.color = 'red';
    div.style.padding = '10px 0';
    div.style.fontSize = '25px';
    (args.element as HTMLElement).insertBefore(div, (args.element as HTMLElement).childNodes[0]);
  }
}
```

## Print Full Data Sets

Printing very large data sets can slow or hang the browser because of the number of DOM elements. Row and column virtualization are not supported while printing. To print all data, export to Excel, CSV or PDF and print the file from a desktop application.

## Retain Grid Styles While Printing

Append a `<style>` element to the document head in `beforePrint`. Use `!important` so the colors print.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { GridComponent, GridModule, PageService, PageSettingsModel, ToolbarItems, ToolbarService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [ToolbarService, PageService],
  template: `
    <ejs-grid #grid [dataSource]="data" (beforePrint)="beforePrint()"
              [allowPaging]="true" [pageSettings]="pageOptions" [toolbar]="toolbarOptions">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public toolbarOptions?: ToolbarItems[];
  public pageOptions?: PageSettingsModel;
  @ViewChild('grid') public grid?: GridComponent;

  ngOnInit(): void {
    this.data = []; // load your orders here
    this.toolbarOptions = ['Print'];
    this.pageOptions = { pageSize: 6 };
  }

  beforePrint() {
    const styleElement = document.createElement('style');
    styleElement.innerHTML = `
      .e-grid .e-headercell { background: #24a0ed !important; }
      .e-grid .e-row .e-rowcell { background: #cbecff !important; }
      .e-grid .e-altrow .e-rowcell { background: #e7d7f7 !important; }
    `;
    (document.querySelector('head') as Element).appendChild(styleElement);
  }
}
```

## Print Grid with Other Components

To print the grid with a chart, clone the chart container into `args.element` in `beforePrint`. Set `printMode="CurrentPage"` and refresh the chart data after paging so the chart matches the printed page.

```typescript
import { Component, ElementRef, OnInit, ViewChild } from '@angular/core';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { ChartComponent, ChartModule, CategoryService, DateTimeService, LineSeriesService } from '@syncfusion/ej2-angular-charts';
import { ActionEventArgs, GridComponent, GridModule, PageService, PrintEventArgs } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [ChartModule, GridModule, ButtonModule],
  providers: [LineSeriesService, DateTimeService, CategoryService, PageService],
  template: `
    <button ejs-button cssClass="e-danger" (click)="onClick()">Print</button>
    <ejs-grid #grid [dataSource]="data" [allowPaging]="true" [pageSettings]="pageSettings"
              printMode="CurrentPage" (dataBound)="dataBound()"
              (actionComplete)="actionComplete($event)" (beforePrint)="beforePrint($event)">
      <e-columns>
        <e-column field="OrderDate" headerText="Order Date" width="130" format="yMd" textAlign="Right"></e-column>
        <e-column field="Freight" width="120" format="C2" textAlign="Right"></e-column>
      </e-columns>
    </ejs-grid>
    <h4>Chart</h4>
    <div #chartContainer>
      <ejs-chart #chart id="chart-container" [primaryXAxis]="primaryXAxis">
        <e-series-collection>
          <e-series type="Line" xName="OrderDate" yName="Freight" width="1" name="dataview" [marker]="marker"></e-series>
        </e-series-collection>
      </ejs-chart>
    </div>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public pageSettings?: object;
  public primaryXAxis: object = { valueType: 'DateTime' };
  public marker: object = { visible: true };

  @ViewChild('chart') public chart?: ChartComponent;
  @ViewChild('grid') public grid?: GridComponent;
  @ViewChild('chartContainer') public chartContainer?: ElementRef;

  ngOnInit(): void {
    this.data = []; // load orders with OrderDate and Freight here
    this.pageSettings = { pageSize: 10 };
  }

  dataBound() {
    this.chart!.series[0].dataSource = (this.grid as GridComponent).getCurrentViewRecords();
  }

  onClick() {
    (this.grid as GridComponent).print();
  }

  beforePrint(args: PrintEventArgs) {
    if (this.chartContainer) {
      const cloned = this.chartContainer.nativeElement.cloneNode(true);
      (args.element as Element).appendChild(cloned);
    }
  }

  actionComplete(args: ActionEventArgs): void {
    if (args.requestType === 'paging') {
      this.chart!.series[0].dataSource = (this.grid as GridComponent).getCurrentViewRecords();
      this.chart?.refresh();
    }
  }
}
```
