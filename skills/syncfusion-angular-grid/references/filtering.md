# Filtering

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Filter Bar](#filter-bar)
- [Filter Menu](#filter-menu)
- [Date Range Menu Filter](#date-range-menu-filter)
- [Excel-Like Filter](#excel-like-filter)
- [Advanced Filtering](#advanced-filtering)
- [Filter Modes](#filter-modes)
- [Setup and Initial Filters](#setup-and-initial-filters)
- [Filter Operators](#filter-operators)
- [Wildcard and LIKE Filtering](#wildcard-and-like-filtering)
- [Diacritics Filtering](#diacritics-filtering)
- [Enum Column Filtering](#enum-column-filtering)
- [Case Sensitivity](#case-sensitivity)
- [Per-Column Filter Type and Operator](#per-column-filter-type-and-operator)
- [Programmatic Filtering](#programmatic-filtering)
- [Get Filtered Records](#get-filtered-records)
- [Clear Filtering](#clear-filtering)
- [Filter Events](#filter-events)

## When to Use This Skill

Use this skill when you need to:
- **Enable data filtering** — Allow users to filter grid by column values
- **Filter bar** — Add inline filter input below headers
- **Filter menu** — Provide dropdown menus for filtering options
- **Excel-like filtering** — Implement Excel-style filter UI with checkboxes
- **Advanced filtering** — Build complex multi-criteria filters
- **Programmatic filtering** — Filter grid data via code/API
- **Filter events** — Handle filtering state changes
- **Search and filter** — Combine search with advanced filtering
- **Filter modes** - Provide instant search results

## Overview

Filtering enables users to display only rows that match specified criteria. Grid supports multiple filtering modes to suit different use cases.

## Filter Bar

Enable inline filter bar below the header:

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-filter-bar-grid',
  template: `
    <ejs-grid [dataSource]="data" [allowFiltering]="true">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
        <e-column field="OrderDate" headerText="Order Date" type="date" format="yMd" width="130"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class FilterBarGridComponent {
  data = [
    { OrderID: 10248, CustomerName: 'VINET', Freight: 32.38, OrderDate: new Date(1996, 6, 4) },
    { OrderID: 10249, CustomerName: 'TOMSP', Freight: 11.61, OrderDate: new Date(1996, 6, 5) },
    { OrderID: 10250, CustomerName: 'HANAR', Freight: 65.83, OrderDate: new Date(1996, 7, 16) }
  ];
}
```
## Filter Menu

Enable filter dropdown menu in headers:

```typescript
import { Component } from '@angular/core';
import { FilterSettingsModel } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-filter-menu-grid',
  template: `
    <ejs-grid [dataSource]="data" 
              [allowFiltering]="true"
              [filterSettings]="filterSettings">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class FilterMenuGridComponent {
  filterSettings: FilterSettingsModel = {
    type: 'Menu'  // 'FilterBar' (default), 'Menu', 'CheckBox', 'Excel'
  };

  data = [
    { OrderID: 10248, CustomerName: 'VINET', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', Freight: 11.61 },
    { OrderID: 10250, CustomerName: 'HANAR', Freight: 65.83 }
  ];
}
```

## Date Range Menu Filter

Date and datetime columns can filter by a date range in the filter menu. Set `filter.dateRanges` on the column. Set `enablePresets` to `true` to add preset ranges such as Today, This Month and Last Month.

`dateRanges` takes these properties:

- `enablePresets`: `true` shows the preset list in the filter menu.
- `presetMode`: which presets to show. `Default` shows the built-in presets. `Custom` shows only `customPresetRanges`. `Both` shows the built-in presets and the custom ones.
- `customPresetRanges`: an array of `{ label, start, end }` objects. Each item needs a `label` text and `start` and `end` dates.

Set `filterSettings.type` to `'Menu'` so the column shows the filter menu. Define the date column with a `[filter]` binding. Give the binding an object with `dateRanges`.

The following standalone component enables presets and custom presets, and lets the user change the preset mode. Each control change updates the column's `filter` object, then calls `refreshColumns()` so the menu reads the new settings.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { CheckBoxModule } from '@syncfusion/ej2-angular-buttons';
import { DropDownListModule } from '@syncfusion/ej2-angular-dropdowns';
import {
  FilterService,
  FilterSettingsModel,
  GridComponent,
  GridModule,
  PageService
} from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-date-range-filter-grid',
  standalone: true,
  imports: [GridModule, CheckBoxModule, DropDownListModule],
  providers: [PageService, FilterService],
  template: `
    <div style="padding: 10px 0">
      <ejs-checkbox label="Enable Presets" [checked]="false" (change)="onEnablePresetsChange($event)"></ejs-checkbox>
      <span style="margin-left: 10px">
        <ejs-checkbox label="Enable Custom Presets" [checked]="false" (change)="onCustomPresetsChange($event)"></ejs-checkbox>
      </span>
      <span style="margin-left: 10px">
        <ejs-dropdownlist [dataSource]="presetModes" value="Default" width="180px" placeholder="Preset Mode"
          (change)="onPresetModeChange($event)"></ejs-dropdownlist>
      </span>
    </div>
    <ejs-grid #grid [dataSource]="data" [allowPaging]="true" [allowFiltering]="true" [filterSettings]="filterSettings">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="120" textAlign="Right"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
        <e-column field="OrderDate" headerText="Order Date" width="150" type="date" format="yMd" [filter]="orderDateFilter"></e-column>
        <e-column field="Freight" headerText="Freight" width="120" format="C2" textAlign="Right"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class DateRangeFilterGridComponent implements OnInit {
  @ViewChild('grid') public grid?: GridComponent;

  public data: object[] = [
    { OrderID: 10248, CustomerID: 'VINET', OrderDate: new Date(), Freight: 32.38 },
    { OrderID: 10249, CustomerID: 'TOMSP', OrderDate: new Date(new Date().setDate(new Date().getDate() - 3)), Freight: 11.61 },
    { OrderID: 10250, CustomerID: 'HANAR', OrderDate: new Date(new Date().setDate(new Date().getDate() + 2)), Freight: 65.83 }
  ];

  public filterSettings: FilterSettingsModel = { type: 'Menu' };
  public presetModes: string[] = ['Default', 'Custom', 'Both'];
  public enablePresets = false;
  public enableCustomPresets = false;
  public presetMode = 'Default';

  public customRanges: { label: string; start: Date; end: Date }[] = [
    { label: 'Yesterday', start: new Date(new Date().setDate(new Date().getDate() - 1)), end: new Date(new Date().setDate(new Date().getDate() - 1)) },
    { label: 'Today', start: new Date(), end: new Date() },
    { label: 'Next 5 Days', start: new Date(), end: new Date(new Date().setDate(new Date().getDate() + 4)) }
  ];

  // Initial column filter. The grid reads it when the column renders.
  public orderDateFilter: object = {};

  ngOnInit(): void {
    this.orderDateFilter = this.buildDateRangeFilter();
  }

  public onEnablePresetsChange(args: any): void {
    this.enablePresets = args.checked;
    this.updateDateRangeSettings();
  }

  public onCustomPresetsChange(args: any): void {
    this.enableCustomPresets = args.checked;
    this.updateDateRangeSettings();
  }

  public onPresetModeChange(args: any): void {
    this.presetMode = args.value;
    this.updateDateRangeSettings();
  }

  public updateDateRangeSettings(): void {
    // Change the column's filter object, then redraw the column headers.
    const column: any = this.grid?.getColumnByField('OrderDate');
    column.filter = this.buildDateRangeFilter();
    this.grid?.refreshColumns();
  }

  private buildDateRangeFilter(): object {
    return {
      dateRanges: {
        enablePresets: this.enablePresets,
        presetMode: this.presetMode,
        customPresetRanges: this.enableCustomPresets ? this.customRanges : []
      }
    };
  }
}
```

The `[filter]` binding sets the initial value. To change the settings at run time, get the column with `getColumnByField`, assign a new `filter` object, and call `refreshColumns()`.

`presetMode: 'Custom'` shows only the entries in `customPresetRanges`. `'Both'` shows the built-in presets and the custom entries.

## Excel-Like Filter

Enable spreadsheet-style filtering with checkboxes:

```typescript
import { Component } from '@angular/core';
import { FilterSettingsModel } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-excel-filter-grid',
  template: `
    <ejs-grid [dataSource]="data" 
              [allowFiltering]="true"
              [filterSettings]="filterSettings">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Status" headerText="Status" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class ExcelFilterGridComponent {
  filterSettings: FilterSettingsModel = {
    type: 'Excel'  // Excel-like filter UI
  };

  data = [
    { OrderID: 10248, CustomerName: 'VINET', Status: 'Pending' },
    { OrderID: 10249, CustomerName: 'TOMSP', Status: 'Completed' },
    { OrderID: 10250, CustomerName: 'HANAR', Status: 'Pending' },
    { OrderID: 10251, CustomerName: 'VICTE', Status: 'Completed' }
  ];
}
```

## Filter Modes

Control when filters are applied: **Default** (after clicking OK) or **Immediate** (instant live update as you check/uncheck items) with Excel or CheckBox filtering.

### Default Mode

Apply filters only after user clicks OK button. Best for large datasets and performance.

**When to Use:**
- Large datasets (10k+ rows) — single filter action is more efficient than multiple updates
- Power users need to preview selections before applying
- Complex multi-column filtering scenarios
- Performance-critical applications

```typescript
import { Component } from '@angular/core';
import { GridModule, FilterService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-grid',
  standalone: true,
  imports: [GridModule],
  providers: [FilterService],
  template: `
    <ejs-grid
      [dataSource]="data"
      [filterSettings]="filterSettings"
      [allowFiltering]="true">

      <e-columns>
        <e-column field="Status" headerText="Status"></e-column>
      </e-columns>

    </ejs-grid>
  `
})
export class AppComponent {
  public filterSettings = {
    type: 'Excel',
    mode: 'Default'
  };
  public data = [
    { Status: 'Pending' },
    { Status: 'Completed' },
    { Status: 'Processing' }
  ];
}
```

### Immediate Mode

Update results instantly as user checks/unchecks items. Best for quick exploratory filtering and small datasets.

**When to Use:**
- Small to medium datasets (< 10k rows) — instant feedback is responsive
- Quick exploratory filtering and data discovery
- Mobile apps — eliminates extra click on OK button
- End users unfamiliar with traditional filter dialogs

```typescript
import { Component } from '@angular/core';
import { GridModule, FilterService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-grid',
  standalone: true,
  imports: [GridModule],
  providers: [FilterService],
  template: `
    <ejs-grid
      [dataSource]="data"
      [filterSettings]="filterSettings"
      [allowFiltering]="true">

      <e-columns>
        <e-column field="Status" headerText="Status"></e-column>
      </e-columns>

    </ejs-grid>
  `
})
export class AppComponent {

  public filterSettings = {
    type: 'CheckBox',
    mode: 'Immediate'
  };
  public data = [
    { Status: 'Pending' },
    { Status: 'Completed' },
    { Status: 'Processing' }
  ];
}
```

## Advanced Filtering

Advanced filtering uses a Query Builder dialog to combine conditions with `and` or `or`. Set `allowAdvancedFiltering` to `true`, add `'AdvancedFilter'` to the toolbar and inject `AdvancedFilterService` and `ToolbarService`. See [advanced-filtering.md](advanced-filtering.md) for details.

## Setup and Initial Filters

Inject `FilterService` in `providers` and set `allowFiltering` to `true`. Configure behavior through `filterSettings`. Set `allowFiltering` to `false` on a column to disable filtering for it.

```typescript
import { Component, OnInit } from '@angular/core';
import { FilterService, FilterSettingsModel, GridModule } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [FilterService],
  template: `<ejs-grid [dataSource]='data' [allowFiltering]='true' [filterSettings]='filterOptions' height='273px'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=100></e-column>
      <e-column field='CustomerID' headerText='Customer ID' width=120></e-column>
      <e-column field='ShipCity' headerText='Ship City' width=100></e-column>
      <e-column field='ShipName' headerText='Ship Name' width=100></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public filterOptions?: FilterSettingsModel;

  ngOnInit(): void {
    this.data = data;
    // Initial filter: one predicate per column
    this.filterOptions = {
      columns: [
        { field: 'ShipCity', matchCase: false, operator: 'startswith', predicate: 'and', value: 'reims' },
        { field: 'ShipName', matchCase: false, operator: 'startswith', predicate: 'and', value: 'Vins et alcools Chevalier' }
      ]
    };
  }
}
```

### Multiple values for the same column

Add several predicates for one field with `predicate: 'or'`. The grid shows rows that match any value. Use `type: 'Excel'` so the dialog reflects the selection.

```typescript
this.filterOptions = {
  type: 'Excel',
  columns: [
    { field: 'CustomerID', matchCase: false, operator: 'startswith', predicate: 'or', value: 'VINET' },
    { field: 'CustomerID', matchCase: false, operator: 'startswith', predicate: 'or', value: 'HANAR' }
  ]
};
```

### Multiple values for different columns

Add predicates for each field. Excel filtering with checkboxes needs `CheckBoxSelectionService` and the dropdown and button modules.

```typescript
import { CheckBoxModule } from '@syncfusion/ej2-angular-buttons';
import { CheckBoxSelectionService, DropDownListAllModule, MultiSelectModule } from '@syncfusion/ej2-angular-dropdowns';
// imports: [GridModule, MultiSelectModule, DropDownListAllModule, CheckBoxModule]
// providers: [FilterService, PageService, CheckBoxSelectionService]

this.filterOptions = {
  type: 'Excel',
  columns: [
    { field: 'CustomerID', matchCase: false, operator: 'startswith', predicate: 'or', value: 'VINET' },
    { field: 'CustomerID', matchCase: false, operator: 'startswith', predicate: 'or', value: 'HANAR' },
    { field: 'OrderID', matchCase: false, operator: 'lessThan', predicate: 'or', value: 10250 },
    { field: 'OrderID', matchCase: false, operator: 'notEqual', predicate: 'or', value: 10262 }
  ]
};
```

## Filter Operators

Set the operator with `operator` in `filterSettings.columns`.

| Operator | Description | Types |
|---|---|---|
| startsWith | Value begins with the text | String |
| endsWith | Value ends with the text | String |
| contains | Value contains the text | String |
| doesnotstartwith | Value does not begin with the text | String |
| doesnotendwith | Value does not end with the text | String |
| doesnotcontain | Value does not contain the text | String |
| equal | Value equals | String, Number, Boolean, Date |
| notEqual | Value does not equal | String, Number, Boolean, Date |
| greaterThan | Value is greater | Number, Date |
| greaterThanOrEqual | Value is greater or equal | Number, Date |
| lessThan | Value is less | Number, Date |
| lessThanOrEqual | Value is less or equal | Number, Date |
| isnull | Value is null | String, Number, Date |
| isnotnull | Value is not null | String, Number, Date |
| isempty | Value is empty | String |
| isnotempty | Value is not empty | String |
| between | Value is within a start and end range | Number, Date |
| in | Matches any of the selected values | String, Number, Date |
| notin | Matches none of the selected values | String, Number, Date |

Default operators: `startswith` for string columns, `equal` for numeric and boolean columns.

## Wildcard and LIKE Filtering

Both apply to string columns.

**Wildcard** uses `*`. It supports every search scenario in the grid.

| Pattern | Matches |
|---|---|
| `a*b` | Starts with "a" and ends with "b" |
| `a*` | Starts with "a" |
| `*b` | Ends with "b" |
| `a` | Contains "a" |
| `ab*` | Contains "a", then anything, then "b", then anything (as listed in the docs) |

**LIKE** uses `%` with a single pattern. It works in the filter menu, in the filter bar when `filterSettings.showFilterBarOperator` is enabled, and in the Excel custom filter.

| Pattern | Matches |
|---|---|
| `%ab%` | Contains "ab" |
| `ab%` | Docs list this as values that end with "ab" |
| `%ab` | Docs list this as values that start with "ab" |

## Diacritics Filtering

By default the grid treats accented characters as different from plain ones. Set `filterSettings.ignoreAccent` to `true` to ignore accents, so "Jose" matches "José".

```typescript
this.filterOptions = { ignoreAccent: true };
```

## Enum Column Filtering

Filter enum values with a `filterTemplate` that holds a DropDownList. Show readable names in the cell with `template`. In the dropdown `change` event, call `filterByColumn`, or `clearFiltering` for "All".

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { GridModule, GridComponent, FilterService } from '@syncfusion/ej2-angular-grids';
import { DropDownListModule, ChangeEventArgs } from '@syncfusion/ej2-angular-dropdowns';
import { data, OrderData, FileType } from './datasource';

@Component({
  imports: [GridModule, DropDownListModule],
  selector: 'app-root',
  standalone: true,
  providers: [FilterService],
  template: `
    <ejs-grid #grid [dataSource]="data" [allowFiltering]="true" height="273px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="100"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
        <e-column field="Type" headerText="Type" width="130">
          <ng-template #template let-data>
            {{ data.Type === 1 ? 'Base' : data.Type === 2 ? 'Replace' : data.Type === 3 ? 'Delta' : '' }}
          </ng-template>
          <ng-template #filterTemplate let-data>
            <ejs-dropdownlist [dataSource]="filterDropData" [fields]="{ text: 'Type', value: 'Type' }"
              [value]="filterDropData[0].Type" (change)="onTypeFilterChange($event)"></ejs-dropdownlist>
          </ng-template>
        </e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  @ViewChild('grid') public grid?: GridComponent;
  public data?: OrderData[];
  public filterDropData: { Type: string }[] = [
    { Type: 'All' }, { Type: 'Base' }, { Type: 'Replace' }, { Type: 'Delta' }
  ];
  ngOnInit(): void { this.data = data; }
  public onTypeFilterChange(args: ChangeEventArgs): void {
    if (args.value === 'All') {
      this.grid?.clearFiltering();
    } else {
      this.grid?.filterByColumn('Type', 'contains', FileType[args.value as keyof typeof FileType]);
    }
  }
}
```

The datasource exports `enum FileType { Base = 1, Replace = 2, Delta = 3 }` and rows with a `Type: FileType` field.

## Case Sensitivity

Set `filterSettings.enableCaseSensitivity` to control case matching. Assign a new object to `filterSettings` to apply a change.

```typescript
import { Component, OnInit } from '@angular/core';
import { SwitchModule } from '@syncfusion/ej2-angular-buttons';
import { FilterService, FilterSettingsModel, GridModule, PageService } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule, SwitchModule],
  providers: [PageService, FilterService],
  standalone: true,
  selector: 'app-root',
  template: `
    <label for="cs">Enable Case Sensitivity</label>
    <ejs-switch id="cs" (change)="onToggleCaseSensitive()"></ejs-switch>
    <ejs-grid [dataSource]='data' [allowFiltering]='true' [filterSettings]='filterOptions' height='270px'>
      <e-columns>
        <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=90></e-column>
        <e-column field='CustomerID' headerText='Customer ID' width=100></e-column>
        <e-column field='ShipCity' headerText='Ship City' width=120></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public isCaseSensitive = false;
  public filterOptions?: FilterSettingsModel;

  ngOnInit(): void {
    this.data = data;
    this.filterOptions = { enableCaseSensitivity: this.isCaseSensitive };
  }
  onToggleCaseSensitive(): void {
    this.isCaseSensitive = !this.isCaseSensitive;
    this.filterOptions = { enableCaseSensitivity: this.isCaseSensitive };
  }
}
```

## Per-Column Filter Type and Operator

Set `column.filter.type` (`Menu`, `CheckBox`, `Excel`) to give one column a different filter UI than the grid. Set `column.filter.operator` to change the default operator for one column. Both can be set in markup:

```typescript
import { Component } from '@angular/core';
import { FilterService, FilterSettingsModel, GridModule, PageService } from '@syncfusion/ej2-angular-grids';
import { CheckBoxSelectionService } from '@syncfusion/ej2-angular-dropdowns';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [FilterService, PageService, CheckBoxSelectionService],
  standalone: true,
  selector: 'app-root',
  template: `
    <ejs-grid [dataSource]='data' [allowFiltering]='true' [filterSettings]='filterSettings' height='220px'>
      <e-columns>
        <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=100 [filter]='{ operator: "greaterThan" }'></e-column>
        <e-column field='CustomerID' headerText='Customer ID' width=120 [filter]='{ type: "Excel" }'></e-column>
        <e-column field='ShipCity' headerText='Ship City' width=120 [filter]='{ type: "CheckBox" }'></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  public data: object[] = data;
  public filterSettings: FilterSettingsModel = { type: 'Menu' };
}
```

To change a column at run time, get it with `getColumnByField`, assign `column.filter`, and for a type change call `grid.refresh()`.

```typescript
const column = this.grid.getColumnByField('OrderID');
column.filter = { type: 'Excel' };
this.grid.refresh();
```

## Programmatic Filtering

Call `filterByColumn(field, operator, value)` from code. Pass an array as `value` to match several values. Call `clearFiltering()` first to replace earlier filters.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { CheckBoxSelectionService } from '@syncfusion/ej2-angular-dropdowns';
import { FilterService, FilterSettingsModel, GridComponent, GridModule, PageService } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule, ButtonModule],
  providers: [FilterService, PageService, CheckBoxSelectionService],
  standalone: true,
  selector: 'app-root',
  template: `
    <button ejs-button (click)="onSingleValueFilter()">Filter with single value</button>
    <button ejs-button (click)="onMultipleValueFilter()">Filter with multiple values</button>
    <ejs-grid #grid [dataSource]='data' [allowFiltering]='true' [filterSettings]='filterOptions' height='273px'>
      <e-columns>
        <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=100></e-column>
        <e-column field='CustomerID' headerText='Customer ID' width=120></e-column>
        <e-column field='ShipCity' headerText='Ship City' width=100></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public filterOptions?: FilterSettingsModel;
  @ViewChild('grid') public grid?: GridComponent;

  ngOnInit(): void {
    this.data = data;
    this.filterOptions = { type: 'Excel' };
  }
  onSingleValueFilter() {
    this.grid?.clearFiltering();
    this.grid?.filterByColumn('OrderID', 'equal', 10248);
  }
  onMultipleValueFilter() {
    this.grid?.clearFiltering();
    this.grid?.filterByColumn('CustomerID', 'equal', ['VINET', 'TOMSP', 'ERNSH']);
  }
}
```

## Get Filtered Records

`getFilteredRecords()` returns the rows that match the current filters.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { FilterService, GridComponent, GridModule, PageService } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule, ButtonModule],
  providers: [FilterService, PageService],
  standalone: true,
  selector: 'app-root',
  template: `
    <button ejs-button (click)="click()">Get Filtered Data</button>
    <button ejs-button (click)="clear()">Clear</button>
    <ejs-grid #grid [dataSource]="data" [allowFiltering]="true" [height]="220" [allowPaging]="true">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="90"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="120"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  @ViewChild('grid') public grid?: GridComponent;
  public data?: object[];

  ngOnInit(): void { this.data = data; }
  click(): void {
    console.log(this.grid?.getFilteredRecords());
  }
  clear(): void {
    this.grid?.clearFiltering();
  }
}
```

You can also read `FilterEventArgs` in `actionComplete`: `columns` (filtered columns), `currentFilterObject` (the current predicate) and `currentFilteringColumn` (the column name).

```typescript
actionComplete(args: FilterEventArgs) {
  const columns = args.columns;
  const filterObject = args.currentFilterObject;
  const name = args.currentFilteringColumn;
}
```

## Clear Filtering

`clearFiltering()` removes the filters from all columns and restores the data. Pass a field array to clear only those columns, for example `clearFiltering(['CustomerID'])`.

```typescript
public onClick(): void {
  this.grid?.clearFiltering();
}
```

## Filter Events

Use `actionBegin` and `actionComplete` with `requestType == 'filtering'`. Set `args.cancel = true` in `actionBegin` to block a filter, for example for one column:

```typescript
import { Component } from '@angular/core';
import { FilterEventArgs } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-filter-events-grid',
  template: `
    <div style="padding: 10px; background-color: #f0f0f0;">
      <p>Last Filter: {{ lastFilter }}</p>
    </div>
    <ejs-grid [dataSource]="data" 
              [allowFiltering]="true"
              (actionBegin)="onFiltering($event)"
              (actionComplete)="onFiltered($event)">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class FilterEventsGridComponent {
  lastFilter = 'None';

  data = [
    { OrderID: 10248, CustomerName: 'VINET' },
    { OrderID: 10249, CustomerName: 'TOMSP' },
    { OrderID: 10250, CustomerName: 'HANAR' }
  ];

  onFiltering(args: FilterEventArgs) {
    if (args.requestType === 'filtering' && args.currentFilteringColumn === 'CustomerName') {
      args.cancel = true;  // block filtering on this column
    }
  }

  onFiltered(args: FilterEventArgs) {
    this.lastFilter = `Column: ${args.currentFilteringColumn}, Value: ${args.currentFilterValue}`;
  }
}
```


## Related Topics

- Customize the filter dialog with an extra parameter.
- Hide sorting options in the Excel filter dialog.
- Apply an initial filter with custom binding.
- Customize the display value of checkbox filter options.
