# Adaptive UI

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Render Adaptive Dialogs](#render-adaptive-dialogs)
- [Vertical Row Rendering](#vertical-row-rendering)
- [Features Supported in Vertical Row Rendering](#features-supported-in-vertical-row-rendering)
- [Adaptive Layout for Mobile Screens Only](#adaptive-layout-for-mobile-screens-only)
- [Related References](#related-references)

## When to Use This Skill

Use this skill when you need to:
- **Support small screens** with full-screen filter, sort, column chooser and edit dialogs
- **Render rows vertically** with `rowRenderingMode`
- **Limit adaptive rendering to mobile** with `adaptiveUIMode`
- **Place adaptive dialogs** inside a container with `adaptiveDlgTarget`

## Overview

The adaptive UI renders the filter, sort, column chooser, column menu and edit dialogs in a layout suited to small screens. It can also render each row vertically. The column menu is supported only when `rowRenderingMode` is `Horizontal`.

| Property | Values | Default | Purpose |
|---|---|---|---|
| `enableAdaptiveUI` | `true`/`false` | `false` | Turns on adaptive dialogs and layout |
| `rowRenderingMode` | `Horizontal`, `Vertical` | `Horizontal` | Direction in which row cells render |
| `adaptiveUIMode` | `Mobile`, `Desktop`, `Both` | `Both` | Where the adaptive layout applies |
| `adaptiveDlgTarget` | `HTMLElement` | none | Element that hosts the adaptive dialogs |

## Render Adaptive Dialogs

Set `enableAdaptiveUI` to `true` so the grid shows filter, sort and edit dialogs in full-screen mode. Add the `e-bigger` class to the grid's parent element to enable the larger, touch-friendly view. Set `adaptiveDlgTarget` in the `load` event so the dialogs open inside the container (here `.e-mobile-content`) and not over the whole page.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import {
  AggregateService, EditService, FilterService, GridComponent, GridModule,
  PageService, SortService, ToolbarService
} from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [PageService, SortService, FilterService, EditService, ToolbarService, AggregateService],
  standalone: true,
  selector: 'app-root',
  template: `
    <div class="e-adaptive-demo e-bigger">
      <div class="e-mobile-layout">
        <div class="e-mobile-content">
          <ejs-grid #adaptive id="adaptivebrowser" [dataSource]="data" [enableAdaptiveUI]="true"
                    height="100%" [allowPaging]="true" [allowFiltering]="true" [allowSorting]="true"
                    [editSettings]="editSettings" [filterSettings]="filterSettings"
                    [toolbar]="toolbar" (load)="onLoad()">
            <e-columns>
              <e-column field="SNO" headerText="S NO" width="150" isPrimaryKey="true" [validationRules]="orderidrules"></e-column>
              <e-column field="Model" headerText="Model" width="200" editType="dropdownedit" [validationRules]="customeridrules"></e-column>
              <e-column field="Developer" headerText="Developer" width="200" [validationRules]="customeridrules" [filter]="menuFilter"></e-column>
              <e-column field="ReleaseDate" headerText="Released Date" width="200" type="date" format="yMMM" editType="datepickeredit"></e-column>
              <e-column field="AndroidVersion" headerText="Android Version" width="200" [validationRules]="customeridrules" [filter]="checkboxFilter"></e-column>
            </e-columns>
          </ejs-grid>
        </div>
      </div>
    </div>`
})
export class AppComponent implements OnInit {
  @ViewChild('adaptive') public grid?: GridComponent;
  public data?: object[];
  public editSettings?: Object;
  public toolbar?: string[];
  public orderidrules?: Object;
  public customeridrules?: Object;
  public filterSettings?: Object;
  public menuFilter?: Object;
  public checkboxFilter?: Object;

  ngOnInit(): void {
    this.data = data;
    this.editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Dialog' };
    this.toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel', 'Search'];
    this.orderidrules = { required: true, number: true };
    this.customeridrules = { required: true };
    this.filterSettings = { type: 'Excel' };
    this.menuFilter = { type: 'Menu' };
    this.checkboxFilter = { type: 'CheckBox' };
  }

  public onLoad(): void {
    (this.grid as GridComponent).adaptiveDlgTarget =
      document.getElementsByClassName('e-mobile-content')[0] as HTMLElement;
  }
}
```

## Vertical Row Rendering

Set `rowRenderingMode` to `Vertical` to stack each row's cells vertically. The default is `Horizontal`. `enableAdaptiveUI` must be `true`, or vertical rendering does not work. The example below switches modes with a DropDownList.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import {
  AggregateService, EditService, FilterService, GridComponent, GridModule, PageService,
  RowRenderingDirection, SortService, ToolbarService
} from '@syncfusion/ej2-angular-grids';
import { DropDownListModule } from '@syncfusion/ej2-angular-dropdowns';
import { ChangeEventArgs } from '@syncfusion/ej2-dropdowns';
import { data } from './datasource';

@Component({
  imports: [GridModule, DropDownListModule],
  providers: [PageService, SortService, FilterService, EditService, ToolbarService, AggregateService],
  standalone: true,
  selector: 'app-root',
  template: `
    <div style="display: flex; padding: 0px 0px 20px 200px">
      <label style="padding: 30px 17px 0 0;">Select row rendering mode:</label>
      <ejs-dropdownlist style="padding: 26px 0 0 0" index="0" width="150"
                        [dataSource]="dropDownData" (change)="changeAlignment($event)"></ejs-dropdownlist>
    </div>
    <div class="e-adaptive-demo e-bigger">
      <div class="e-mobile-layout">
        <div class="e-mobile-content">
          <ejs-grid #adaptive id="adaptivebrowser" [dataSource]="data" [enableAdaptiveUI]="true"
                    [rowRenderingMode]="rowMode" height="100%" [allowPaging]="true"
                    [allowFiltering]="true" [allowSorting]="true" [editSettings]="editSettings"
                    [filterSettings]="filterSettings" [toolbar]="toolbar" (load)="onLoad()">
            <e-columns>
              <e-column field="SNO" headerText="S NO" width="150" isPrimaryKey="true" [validationRules]="orderidrules"></e-column>
              <e-column field="Model" headerText="Model" width="200" editType="dropdownedit" [validationRules]="customeridrules"></e-column>
              <e-column field="Developer" headerText="Developer" width="200" [validationRules]="customeridrules" [filter]="menuFilter"></e-column>
              <e-column field="ReleaseDate" headerText="Released Date" width="200" type="date" format="yMMM" editType="datepickeredit"></e-column>
              <e-column field="AndroidVersion" headerText="Android Version" width="200" [validationRules]="customeridrules" [filter]="checkboxFilter"></e-column>
            </e-columns>
            <e-aggregates>
              <e-aggregate>
                <e-columns>
                  <e-column type="Count" field="Model">
                    <ng-template #footerTemplate let-data>Total Models: {{data.Count}}</ng-template>
                  </e-column>
                </e-columns>
              </e-aggregate>
            </e-aggregates>
          </ejs-grid>
        </div>
      </div>
    </div>`
})
export class AppComponent implements OnInit {
  @ViewChild('adaptive') public grid?: GridComponent;
  public data?: object[];
  public editSettings?: Object;
  public toolbar?: string[];
  public orderidrules?: Object;
  public customeridrules?: Object;
  public filterSettings?: Object;
  public menuFilter?: Object;
  public checkboxFilter?: Object;
  public rowMode?: string;
  public dropDownData: Object[] = [
    { text: 'Vertical', value: 'Vertical' },
    { text: 'Horizontal', value: 'Horizontal' }
  ];

  ngOnInit(): void {
    this.data = data;
    this.editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Dialog' };
    this.toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel', 'Search'];
    this.orderidrules = { required: true, number: true };
    this.customeridrules = { required: true };
    this.filterSettings = { type: 'Excel' };
    this.menuFilter = { type: 'Menu' };
    this.checkboxFilter = { type: 'CheckBox' };
  }

  public changeAlignment(args: ChangeEventArgs): void {
    (this.grid as GridComponent).rowRenderingMode = args.value as RowRenderingDirection;
  }

  public onLoad(): void {
    (this.grid as GridComponent).adaptiveDlgTarget =
      document.getElementsByClassName('e-mobile-content')[0] as HTMLElement;
  }
}
```

## Features Supported in Vertical Row Rendering

- Paging, including the page size dropdown
- Sorting
- Filtering
- Selection
- Dialog editing
- Aggregates
- Infinite scrolling
- Toolbar: Add, Filter, Sort, Edit, Delete, Search and `toolbarTemplate` appear when their features are enabled. A three-dot icon appears and holds ColumnChooser, Print, PdfExport, ExcelExport and CsvExport once those features are enabled.

The Column Menu (grouping, sorting, autofit, filter, column chooser) is supported only with `rowRenderingMode` set to `Horizontal`.

## Adaptive Layout for Mobile Screens Only

With `enableAdaptiveUI` set to `true`, the adaptive layout shows on both mobile and desktop by default (`adaptiveUIMode` = `Both`). Set `adaptiveUIMode` to `Mobile` to apply it only on mobile screen sizes. The `rowRenderingMode` behavior depends on the `adaptiveUIMode` setting.

```typescript
import {
  GridModule, PageService, SortService, FilterService, EditService, SelectionService,
  ExcelExportService, PdfExportService, ToolbarService, AggregateService, GroupService,
  GridComponent, ResizeService, ReorderService
} from '@syncfusion/ej2-angular-grids';
import { Component, OnInit, ViewChild } from '@angular/core';
import { ClickEventArgs } from '@syncfusion/ej2-navigations';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [PageService, GroupService, SortService, FilterService, EditService, ToolbarService,
    AggregateService, SelectionService, ExcelExportService, PdfExportService, ResizeService, ReorderService],
  standalone: true,
  selector: 'app-root',
  template: `
    <div class="e-adaptive-demo e-bigger">
      <div class="e-mobile-layout">
        <div class="e-mobile-content">
          <ejs-grid #grid id="Grid" [dataSource]="data" [enableAdaptiveUI]="true" adaptiveUIMode="Mobile"
                    height="100%" [allowPaging]="true" [allowGrouping]="true" [allowFiltering]="true"
                    [allowSorting]="true" [allowSelection]="true" [selectionSettings]="selectionSettings"
                    [showColumnChooser]="true" [editSettings]="editSettings" [filterSettings]="filterSettings"
                    [toolbar]="toolbar" [allowExcelExport]="true" [allowPdfExport]="true"
                    (load)="onLoad()" (toolbarClick)="toolbarClick($event)">
            <e-columns>
              <e-column field="OrderID" headerText="Order ID" width="120" isPrimaryKey="true" [validationRules]="orderidrules"></e-column>
              <e-column field="CustomerID" headerText="Customer Name" width="160" minWidth="80" maxWidth="300" [validationRules]="customerIDRules"></e-column>
              <e-column field="Freight" headerText="Freight" width="150" minWidth="80" maxWidth="300" [validationRules]="freightRules"></e-column>
              <e-column field="OrderDate" headerText="Order Date" width="200" type="date" [format]="dateFormat" editType="datepickeredit"></e-column>
              <e-column field="ShipCountry" headerText="Ship Country" width="200"></e-column>
            </e-columns>
          </ejs-grid>
        </div>
      </div>
    </div>`
})
export class AppComponent implements OnInit {
  @ViewChild('grid') public grid?: GridComponent;
  public data?: object[];
  public editSettings?: Object;
  public toolbar?: string[];
  public orderidrules?: Object;
  public customerIDRules?: Object;
  public freightRules?: Object;
  public filterSettings?: Object;
  public selectionSettings?: Object;
  public dateFormat?: Object;

  ngOnInit(): void {
    this.data = data;
    this.editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Dialog' };
    this.toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel', 'Search', 'ColumnChooser', 'ExcelExport', 'PdfExport', 'CsvExport'];
    this.orderidrules = { required: true, number: true };
    this.customerIDRules = { required: true };
    this.freightRules = { required: true };
    this.filterSettings = { type: 'Excel' };
    this.selectionSettings = { type: 'Multiple' };
    this.dateFormat = { type: 'dateTime', format: 'M/d/y hh:mm a' };
  }

  public onLoad(): void {
    (this.grid as GridComponent).adaptiveDlgTarget =
      document.getElementsByClassName('e-mobile-content')[0] as HTMLElement;
  }

  public toolbarClick(args: ClickEventArgs): void {
    switch (args.item.id) {
      case 'Grid_pdfexport':
        (this.grid as GridComponent).pdfExport();
        break;
      case 'Grid_excelexport':
        (this.grid as GridComponent).excelExport();
        break;
    }
  }
}
```

## Related References

- [responsive-design.md](responsive-design.md) for layout techniques that do not use adaptive UI
