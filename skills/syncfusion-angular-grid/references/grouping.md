# Grouping

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Enable Grouping](#enable-grouping)
- [Group Configuration](#group-configuration)
- [Prevent Grouping for a Column](#prevent-grouping-for-a-column)
- [Drop Area and Grouped Column Display](#drop-area-and-grouped-column-display)
- [Reorder Grouped Columns](#reorder-grouped-columns)
- [Sort Grouped Columns Descending](#sort-grouped-columns-descending)
- [Group with Paging](#group-with-paging)
- [Group by Format](#group-by-format)
- [Show Grouped Rows Based on Page Size](#show-grouped-rows-based-on-page-size)
- [Collapse Groups at Initial Render](#collapse-groups-at-initial-render)
- [Group and Ungroup Externally](#group-and-ungroup-externally)
- [Expand or Collapse Externally](#expand-or-collapse-externally)
- [Expand Groups by Level](#expand-groups-by-level)
- [Clear Grouping](#clear-grouping)
- [Grouping Events](#grouping-events)
- [Caption Templates](#caption-templates)
- [Lazy-Load Grouping](#lazy-load-grouping)
- [Limitations](#limitations)
- [See Also](#see-also)

## When to Use This Skill

Use this skill when you need to:
- **Organize data by category** — Group rows based on column values
- **Multi-level grouping** — Group by multiple columns for hierarchical view
- **Collapsible group rows** — Allow expanding/collapsing groups
- **Group aggregates** — Show summary calculations per group
- **Group templates** — Customize group header content
- **Lazy-load groups** — Load grouped data on demand for performance
- **Data analysis** — Organize and summarize data by categories

## Overview

Grouping organizes rows into collapsible groups based on column values. This makes it easier to analyze and understand data hierarchies.

## Enable Grouping

Set `allowGrouping` to `true` and provide `GroupService` in `providers`. Users then drag column headers into the group drop area. Use `groupColumn` and `ungroupColumn` to group from code. The `groupSettings` property controls the drop area, grouped column display, and caption templates.

```typescript
import { Component } from '@angular/core';
import { GridModule, GroupService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-grouping-grid',
  standalone: true,
  imports: [GridModule],
  providers: [GroupService],
  template: `
    <ejs-grid [dataSource]="data" 
              [allowGrouping]="true">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class GroupingGridComponent {
  data = [
    { OrderID: 10248, CustomerName: 'VINET', ShipCity: 'Reims', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', ShipCity: 'München', Freight: 11.61 },
    { OrderID: 10250, CustomerName: 'HANAR', ShipCity: 'Rio de Janeiro', Freight: 65.83 },
    { OrderID: 10251, CustomerName: 'VICTE', ShipCity: 'Rio de Janeiro', Freight: 41.34 }
  ];
}
```

## Group Configuration

Assign field names to `groupSettings.columns` to group on first render. Multiple names create nested levels, in order. This example groups by `ShipCity`.

```typescript
import { Component } from '@angular/core';
import { GridModule, GroupService, GroupSettingsModel } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-group-config-grid',
  standalone: true,
  imports: [GridModule],
  providers: [GroupService],
  template: `
    <ejs-grid [dataSource]="data" 
              [allowGrouping]="true"
              [groupSettings]="groupSettings">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class GroupConfigGridComponent {
  groupSettings: GroupSettingsModel = {
    columns: ['ShipCity'],  // Group by city
    showDropArea: true      // Show the drop area (default)
  };

  data = [
    { OrderID: 10248, CustomerName: 'VINET', ShipCity: 'Reims', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', ShipCity: 'München', Freight: 11.61 },
    { OrderID: 10250, CustomerName: 'HANAR', ShipCity: 'Rio de Janeiro', Freight: 65.83 },
    { OrderID: 10251, CustomerName: 'VICTE', ShipCity: 'Rio de Janeiro', Freight: 41.34 }
  ];
}
```

## Caption Templates

Customize the group header with a caption template declared inside `<e-groupsettings>`. The template context exposes `key`, `field`, and `count`.

```typescript
import { Component } from '@angular/core';
import { GridModule, GroupService, GroupSettingsModel } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-caption-template-grid',
  standalone: true,
  imports: [GridModule],
  providers: [GroupService],
  template: `
    <ejs-grid [dataSource]="data" [allowGrouping]="true" [groupSettings]="groupSettings">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
      <e-groupsettings [columns]="['ShipCity']">
        <ng-template #captionTemplate let-data>
          <div style="padding: 8px; background-color: #e8f4f8; font-weight: bold;">
            {{ data.key }} ({{ data.count }} orders)
          </div>
        </ng-template>
      </e-groupsettings>
    </ejs-grid>
  `
})
export class CaptionTemplateGridComponent {
  groupSettings: GroupSettingsModel = { columns: ['ShipCity'] };

  data = [
    { OrderID: 10248, CustomerName: 'VINET', ShipCity: 'Reims', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', ShipCity: 'München', Freight: 11.61 },
    { OrderID: 10250, CustomerName: 'HANAR', ShipCity: 'Rio de Janeiro', Freight: 65.83 },
    { OrderID: 10251, CustomerName: 'VICTE', ShipCity: 'Rio de Janeiro', Freight: 41.34 }
  ];
}
```

## Prevent Grouping for a Column

Set `[allowGrouping]="false"` on a column to stop users from dragging it into the drop area. Use it for identifier columns.

```html
<e-column field="CustomerID" headerText="Customer ID" [allowGrouping]="false" width="100"></e-column>
```

## Drop Area and Grouped Column Display

- `groupSettings.showDropArea` (default `true`): set to `false` to hide the drop area. You can still group with `groupColumn` and `ungroupColumn`. The drop area appears only when at least one column can be grouped.
- `groupSettings.showGroupedColumn` (default `false`): grouped columns are hidden by default. Set it to `true` to keep them visible.

Both properties can change at run time. This example toggles the drop area with a Switch.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ChangeEventArgs, SwitchModule } from '@syncfusion/ej2-angular-buttons';
import { GridComponent, GridModule, GroupService, GroupSettingsModel } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule, SwitchModule],
  providers: [GroupService],
  standalone: true,
  selector: 'app-root',
  template: `
    <div>
      <label style="padding: 10px">Hide or show drop area</label>
      <ejs-switch (change)="onSwitchChange($event)"></ejs-switch>
    </div>
    <ejs-grid #grid [dataSource]="data" [allowGrouping]="true" [groupSettings]="groupOptions" height="270px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="90"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="100"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="100"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="120"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  @ViewChild('grid') public grid?: GridComponent;
  public groupOptions?: GroupSettingsModel;

  ngOnInit(): void {
    this.data = data;
    this.groupOptions = { showDropArea: false, columns: ['CustomerID', 'ShipCity'] };
  }

  onSwitchChange(args: ChangeEventArgs): void {
    (this.grid as GridComponent).groupSettings.showDropArea = !!args.checked;
  }
}
```

To toggle grouped column visibility, change `groupSettings.showGroupedColumn` the same way.

## Reorder Grouped Columns

Grouped columns follow the order in which they were added, and that order sets the hierarchy. Set `groupSettings.allowReordering` to `true` to let users drag the grouped column badges into a new order. The grid rebuilds the hierarchy.

```typescript
public groupSettings: GroupSettingsModel = { columns: ['ShipCity'], allowReordering: true };
```

## Sort Grouped Columns Descending

Groups sort ascending by default. To start descending, set `sortSettings.columns` for the grouped field. Provide `SortService` and set `allowSorting`.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, GroupService, GroupSettingsModel, SortService, SortSettingsModel } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [GroupService, SortService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]="data" [allowGrouping]="true" [allowSorting]="true"
                [sortSettings]="sortOptions" [groupSettings]="groupOptions" height="267px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="90"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="100"></e-column>
      <e-column field="ShipCity" headerText="Ship City" width="100"></e-column>
      <e-column field="ShipName" headerText="Ship Name" width="120"></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public groupOptions?: GroupSettingsModel;
  public sortOptions?: SortSettingsModel;

  ngOnInit(): void {
    this.data = data;
    this.groupOptions = { columns: ['CustomerID'] };
    this.sortOptions = { columns: [{ field: 'CustomerID', direction: 'Descending' }] };
  }
}
```

## Group with Paging

With paging, aggregates and item counts cover only the current page by default. Set `groupSettings.disablePageWiseAggregates` to `false` to calculate them across all pages. With remote data this sends two requests: one for the grouped data and one for the aggregates and total counts.

## Group by Format

Grouping uses raw values by default. For numeric and date columns, set `[enableGroupByFormat]="true"` on the column to group by the formatted value, such as month and year (`yMMM`) or currency (`C2`).

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, GroupService, GroupSettingsModel } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [GroupService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]="data" [allowGrouping]="true" [groupSettings]="groupOptions" height="340px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="90"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="100"></e-column>
      <e-column field="OrderDate" headerText="Order Date" format="yMMM" [enableGroupByFormat]="true" width="100"></e-column>
      <e-column field="Freight" headerText="Freight" format="C2" [enableGroupByFormat]="true" width="80"></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public groupOptions?: GroupSettingsModel;

  ngOnInit(): void {
    this.data = data;
    this.groupOptions = { showDropArea: false, columns: ['OrderDate', 'Freight'] };
  }
}
```

## Show Grouped Rows Based on Page Size

`pageSize` counts data rows, not group rows. To page by group, customize the `generateQuery` method of the Data prototype so the query pages the grouped rows.

## Collapse Groups at Initial Render

Call `groupCollapseAll()` (or `groupModule.collapseAll()`) once from the `dataBound` event. Use a flag so it runs only on first render.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { GridComponent, GridModule, GroupService } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [GroupService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid #grid [dataSource]="data" [allowGrouping]="true" [groupSettings]="groupOptions"
                (dataBound)="dataBound()" height="300px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="90"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="100"></e-column>
      <e-column field="ShipCity" headerText="Ship City" width="100"></e-column>
      <e-column field="ShipName" headerText="Ship Name" width="110"></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public initial = true;
  public groupOptions?: object;
  @ViewChild('grid') public grid?: GridComponent;

  ngOnInit(): void {
    this.data = data;
    this.groupOptions = { columns: ['ShipCity'] };
  }

  dataBound(): void {
    if (this.initial) {
      (this.grid as GridComponent).groupCollapseAll();
      this.initial = false;
    }
  }
}
```

Collapsing every group takes time on large data. For large data sets, use lazy-load grouping. The same advice applies to `groupExpandAll`.

## Group and Ungroup Externally

Call `groupColumn(fieldName)` and `ungroupColumn(fieldName)` on the grid. This example picks the column from a DropDownList.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { DropDownListAllModule, DropDownListComponent } from '@syncfusion/ej2-angular-dropdowns';
import { GridComponent, GridModule, GroupService, GroupSettingsModel } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule, ButtonModule, DropDownListAllModule],
  providers: [GroupService],
  standalone: true,
  selector: 'app-root',
  template: `
    <div style="display: flex">
      <label style="padding: 5px 5px 0 0">Column name:</label>
      <ejs-dropdownlist #dropdown index="0" width="120" [dataSource]="columns" [fields]="field"></ejs-dropdownlist>
    </div>
    <button style="margin-top: 5px" ejs-button cssClass="e-outline" (click)="groupColumn()">Group column</button>
    <button style="margin-top: 5px" ejs-button cssClass="e-outline" (click)="unGroupColumn()">Ungroup column</button>
    <ejs-grid #grid style="padding: 10px" [dataSource]="data" [allowGrouping]="true" [groupSettings]="groupOptions" height="250px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="90"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="100"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="100"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="120"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public groupOptions?: GroupSettingsModel;
  @ViewChild('grid') public grid?: GridComponent;
  @ViewChild('dropdown') public dropDown?: DropDownListComponent;
  public columns: object[] = [
    { text: 'CustomerID', value: 'CustomerID' },
    { text: 'OrderID', value: 'OrderID' },
    { text: 'Ship City', value: 'ShipCity' },
    { text: 'Ship Name', value: 'ShipName' }
  ];
  public field: object = { text: 'text', value: 'value' };

  ngOnInit(): void {
    this.data = data;
    this.groupOptions = { showDropArea: false, columns: ['CustomerID', 'ShipCity'] };
  }

  groupColumn(): void {
    (this.grid as GridComponent).groupColumn((this.dropDown as DropDownListComponent).value as string);
  }

  unGroupColumn(): void {
    (this.grid as GridComponent).ungroupColumn((this.dropDown as DropDownListComponent).value as string);
  }
}
```

## Expand or Collapse Externally

### All groups

`groupExpandAll()` and `groupCollapseAll()` open or close every group.

```typescript
onSwitchChange(args: ChangeEventArgs): void {
  if (args.checked) {
    (this.grid as GridComponent).groupCollapseAll();
  } else {
    (this.grid as GridComponent).groupExpandAll();
  }
}
```

### One group

`groupModule.expandCollapseRows(element)` toggles one caption row. Find the caption rows with `getContentTable().querySelectorAll('.e-recordplusexpand, .e-recordpluscollapse')`, pick one by index, and pass it in.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { GridComponent, GridModule, GroupService, GroupSettingsModel } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule, FormsModule, ButtonModule],
  providers: [GroupService],
  standalone: true,
  selector: 'app-root',
  template: `
    <div style="display:flex">
      <input type="number" [(ngModel)]="groupedRowIndex" placeholder="Enter grouped row index" />
      <button ejs-button (click)="onExpandCollapseButtonClick()">Collapse or Expand Row</button>
    </div>
    <p style="color:red">{{ message }}</p>
    <ejs-grid #grid [dataSource]="data" [allowGrouping]="true" [groupSettings]="groupSettings" height="240px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="90" [allowGrouping]="false"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="100"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="100" [allowGrouping]="false"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="120" [allowGrouping]="false"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public groupSettings?: GroupSettingsModel;
  public groupedRowIndex = 0;
  public message = '';
  @ViewChild('grid') public grid?: GridComponent;

  ngOnInit(): void {
    this.data = data;
    this.groupSettings = { columns: ['CustomerID'] };
  }

  onExpandCollapseButtonClick(): void {
    const grid = this.grid as GridComponent;
    const groupedRows = Array.from(
      grid.getContentTable().querySelectorAll('.e-recordplusexpand, .e-recordpluscollapse')
    );
    if (this.groupedRowIndex >= 0 && this.groupedRowIndex < groupedRows.length) {
      this.message = '';
      grid.groupModule.expandCollapseRows(groupedRows[this.groupedRowIndex]);
    } else {
      this.message = 'The index exceeds the number of grouped rows. Enter a valid index.';
    }
  }
}
```

## Expand Groups by Level

By default, the Grid renders every group expanded. Use `groupSettings.defaultExpanded` to open groups only down to a level. A level starts at `1` for the first grouped column.

| `defaultExpanded` value | Result |
|---|---|
| `1`, `2`, ... | Expands all groups down to that level. Deeper groups stay collapsed. |
| `-1` | Expands all groups. |
| `0` | Collapses all groups. |

The example groups by `ShipCountry` and `ShipCity`. With `defaultExpanded: 1`, the `ShipCountry` groups open and the `ShipCity` groups stay collapsed.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, GroupService, GroupSettingsModel } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-group-default-expanded-grid',
  standalone: true,
  imports: [GridModule],
  providers: [GroupService],
  template: `
    <ejs-grid [dataSource]='data' [allowGrouping]='true' [groupSettings]='groupSettings' height='400'>
      <e-columns>
        <e-column field='OrderID' headerText='Order ID' textAlign='Right' width='120'></e-column>
        <e-column field='CustomerName' headerText='Customer Name' width='160'></e-column>
        <e-column field='ShipCity' headerText='Ship City' width='140'></e-column>
        <e-column field='ShipCountry' headerText='Ship Country' width='140'></e-column>
        <e-column field='Freight' headerText='Freight' textAlign='Right' width='120'></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class GroupDefaultExpandedGridComponent implements OnInit {
  public data: object[] = [
    { OrderID: 10248, CustomerName: 'Ana Trujillo', ShipCity: 'Reims', ShipCountry: 'France', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'Martin Sommer', ShipCity: 'Münster', ShipCountry: 'Germany', Freight: 11.61 },
    { OrderID: 10250, CustomerName: 'Thomas Hardy', ShipCity: 'Rio de Janeiro', ShipCountry: 'Brazil', Freight: 65.83 },
    { OrderID: 10251, CustomerName: 'Elizabeth Lincoln', ShipCity: 'Lyon', ShipCountry: 'France', Freight: 41.34 }
  ];

  public groupSettings: GroupSettingsModel = { columns: ['ShipCountry', 'ShipCity'], defaultExpanded: 1 };

  ngOnInit(): void {}
}
```

### Expand groups with a callback

`groupSettings.isGroupOpenByDefault` takes a callback. The Grid calls it for each group caption row. Return `true` to open the group and `false` to keep it closed. The argument gives `field`, `key` and `level`. Group keys are unique only within their parent, so check `level` together with `key`.

```typescript
import { Component } from '@angular/core';
import { GridModule, GroupService, GroupSettingsModel } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-group-callback-grid',
  standalone: true,
  imports: [GridModule],
  providers: [GroupService],
  template: `
    <ejs-grid [dataSource]='data' [allowGrouping]='true' [groupSettings]='groupSettings' height='400'>
      <e-columns>
        <e-column field='ProductID' headerText='Product ID' textAlign='Right' width='120'></e-column>
        <e-column field='ProductName' headerText='Product Name' width='150'></e-column>
        <e-column field='Category' headerText='Category' width='140'></e-column>
        <e-column field='Region' headerText='Region' width='130'></e-column>
        <e-column field='UnitPrice' headerText='Unit Price' textAlign='Right' width='120'></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class GroupCallbackGridComponent {
  public data: object[] = [
    { ProductID: 1, ProductName: 'Chai', Category: 'Beverages', Region: 'North', UnitPrice: 18 },
    { ProductID: 2, ProductName: 'Chang', Category: 'Beverages', Region: 'South', UnitPrice: 19 },
    { ProductID: 3, ProductName: 'Aniseed Syrup', Category: 'Condiments', Region: 'North', UnitPrice: 10 }
  ];

  public groupSettings: GroupSettingsModel = {
    columns: ['Category', 'Region'],
    isGroupOpenByDefault: (args: { level: number; key: string }) => args.level === 1 && args.key === 'Beverages'
  };
}
```

> When `isGroupOpenByDefault` is set, it takes precedence over `defaultExpanded` for the groups it runs on.

### Keep the caption row visible

Set `groupSettings.enableSticky` to `true` to pin the caption row of the current group to the top of the content area while the user scrolls. The Grid needs a fixed `height` for this to work.

### Collapse or expand after rendering

The Grid also offers these methods for changes made after the first render:

- `groupCollapseAll()` and `groupExpandAll()` open or close every group at every level.
- `groupModule.collapseAll()` is the same collapse, called through the group module.
- `groupModule.expandCollapseRows(element)` toggles one caption row.

To collapse everything on first render instead of using `defaultExpanded`, call a collapse method once from `dataBound`. The example below does this, then lets the user open and close groups with buttons.

```typescript
import { Component, ViewChild } from '@angular/core';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { GridComponent, GridModule, GroupService, GroupSettingsModel } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-group-initial-state-grid',
  standalone: true,
  imports: [GridModule, ButtonModule],
  providers: [GroupService],
  template: `
    <button ejs-button (click)="expandAll()">Expand all</button>
    <button ejs-button (click)="collapseAll()">Collapse all</button>
    <ejs-grid #grid [dataSource]="data" [allowGrouping]="true" [groupSettings]="groupSettings"
              (dataBound)="onDataBound()" height="300px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="90"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="100"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="100"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class GroupInitialStateGridComponent {
  @ViewChild('grid') public grid?: GridComponent;

  public data: object[] = [
    { OrderID: 10248, CustomerID: 'VINET', ShipCity: 'Reims', ShipName: 'Vins et alcools' },
    { OrderID: 10249, CustomerID: 'TOMSP', ShipCity: 'Münster', ShipName: 'Toms Spezialitäten' },
    { OrderID: 10250, CustomerID: 'HANAR', ShipCity: 'Rio de Janeiro', ShipName: 'Hanari Carnes' },
    { OrderID: 10251, CustomerID: 'VICTE', ShipCity: 'Lyon', ShipName: 'Victuailles en stock' }
  ];

  public groupSettings: GroupSettingsModel = { columns: ['CustomerID', 'ShipCity'] };

  private initialCollapseDone = false;

  // dataBound fires on every refresh. The flag limits the collapse to the first render.
  public onDataBound(): void {
    if (!this.initialCollapseDone) {
      this.grid?.groupCollapseAll();
      this.initialCollapseDone = true;
    }
  }

  public expandAll(): void {
    this.grid?.groupExpandAll();
  }

  public collapseAll(): void {
    this.grid?.groupCollapseAll();
  }
}
```

For one group only, use `groupModule.expandCollapseRows()` with the caption element. See [Expand or Collapse Externally](#expand-or-collapse-externally) for the query that finds the caption rows.

Collapsing every group costs time on large data. For large data sets, use lazy-load grouping instead. See [Lazy-Load Grouping](#lazy-load-grouping).

## Clear Grouping

`clearGrouping()` removes every grouped column.

```typescript
onExternalGroup(): void {
  (this.grid as GridComponent).clearGrouping();
}
```

## Grouping Events

- `actionBegin`: fires before grouping starts. Set `args.cancel = true` to stop it. `args.requestType` is `'grouping'` and `args.columnName` is the field.
- `actionComplete`: fires after grouping completes.

This example blocks grouping on `OrderID`.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, GroupEventArgs, GroupService, GroupSettingsModel } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [GroupService],
  standalone: true,
  selector: 'app-root',
  template: `
    <p style="color:red">{{ message }}</p>
    <ejs-grid [dataSource]="data" [allowGrouping]="true" [groupSettings]="groupSettings"
      (actionBegin)="actionBegin($event)" (actionComplete)="actionComplete($event)" height="260px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="90"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="100"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="100"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="120"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public groupSettings?: GroupSettingsModel;
  public message = '';

  ngOnInit(): void {
    this.data = data;
  }

  actionBegin(args: GroupEventArgs): void {
    if (args.requestType === 'grouping' && args.columnName === 'OrderID') {
      args.cancel = true;
      this.message = `${args.requestType} action is cancelled for ${args.columnName} column`;
    }
  }

  actionComplete(args: GroupEventArgs): void {
    this.message = args.requestType === 'grouping'
      ? `${args.requestType} action completed for ${args.columnName} column`
      : '';
  }
}
```

## Lazy-Load Grouping

Lazy load grouping renders only the top-level group caption rows, collapsed. The Grid fetches child rows when a user expands a group. This keeps large grouped data sets fast.

Set `groupSettings.enableLazyLoading` to `true` and provide `GroupService` and `LazyLoadGroupService`. Without `LazyLoadGroupService` there is no error, and grouping runs without lazy loading.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, GroupService, GroupSettingsModel, LazyLoadGroupService, PageService } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [PageService, GroupService, LazyLoadGroupService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]='data' [allowPaging]='true' [allowGrouping]='true' [groupSettings]='groupSettings' height='242px'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' textAlign='Right' width='90'></e-column>
      <e-column field='ProductName' headerText='Product Name' width='100'></e-column>
      <e-column field='ProductID' headerText='Product ID' textAlign='Right' width='80'></e-column>
      <e-column field='CustomerName' headerText='Customer Name' width='120'></e-column>
    </e-columns>
  </ejs-grid>`
})
export class App implements OnInit {
  public data?: object[];
  public groupSettings: GroupSettingsModel = { enableLazyLoading: true, columns: ['ProductName', 'CustomerName'] };

  ngOnInit(): void {
    this.data = data;
  }
}
```

### With infinite scrolling

Initially only collapsed top-level captions render. Expanding a group fetches its child rows. Infinite scrolling loads more rows when the scrollbar reaches the end. Set `enableInfiniteScrolling` to `true`, provide `InfiniteScrollService`, and set `height`. The property is optional.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, GroupService, GroupSettingsModel, InfiniteScrollService, LazyLoadGroupService } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [LazyLoadGroupService, GroupService, InfiniteScrollService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]="data" [enableInfiniteScrolling]="true" [allowGrouping]="true" [groupSettings]="groupSettings" height="290px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="90"></e-column>
      <e-column field="ProductName" headerText="Product Name" width="100"></e-column>
      <e-column field="ProductID" headerText="Product ID" textAlign="Right" width="80"></e-column>
      <e-column field="CustomerName" headerText="Customer Name" width="120"></e-column>
    </e-columns>
  </ejs-grid>`
})
export class App implements OnInit {
  public data?: object[];
  public groupSettings: GroupSettingsModel = { enableLazyLoading: true, columns: ['ProductName', 'CustomerName'] };

  ngOnInit(): void {
    this.data = data;
  }
}
```

### With virtual scrolling

Virtual scrolling loads a buffered subset of rows. Set `enableVirtualization` to `true`, provide `VirtualScrollService`, and set `height`.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, GroupService, GroupSettingsModel, LazyLoadGroupService, VirtualScrollService } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [LazyLoadGroupService, GroupService, VirtualScrollService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]="data" [enableVirtualization]="true" [allowGrouping]="true" [groupSettings]="groupSettings" height="290px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="90"></e-column>
      <e-column field="ProductName" headerText="Product Name" width="100"></e-column>
      <e-column field="ProductID" headerText="Product ID" width="80"></e-column>
      <e-column field="CustomerName" headerText="Customer Name" width="120"></e-column>
    </e-columns>
  </ejs-grid>`
})
export class App implements OnInit {
  public data?: object[];
  public groupSettings: GroupSettingsModel = { enableLazyLoading: true, columns: ['ProductName', 'CustomerName'] };

  ngOnInit(): void {
    this.data = data;
  }
}
```

### Server-side handling

For remote data, use the `UrlAdaptor` of `DataManager`. Besides the normal request, the Grid sends two extra values:

| Property | Meaning |
|---|---|
| `isLazyLoad` | `true` for a lazy load request. It separates lazy load grouping from default grouping. |
| `onDemandGroupInfo` | The expanded group's `level`, `skip`, `take` and the filter for its child records. |

Read both from the `DataManagerRequest` model on the server. For best performance, group the data first and sort it afterwards.

Example ASP.NET Core handler that covers search, filter, sort, paging and lazy load grouping:

```csharp
public IActionResult UrlDatasource([FromBody] DataManagerRequest dm)
{
    IEnumerable groupedData = null;
    IEnumerable<Customers> DataSource = customers;
    DataOperations operation = new DataOperations();

    if (dm.Search != null && dm.Search.Count > 0)
    {
        DataSource = operation.PerformSearching(DataSource, dm.Search);
    }
    if (dm.Where != null && dm.Where.Count > 0)
    {
        DataSource = operation.PerformFiltering(DataSource, dm.Where, dm.Where[0].Condition);
    }
    int count = DataSource.Cast<Customers>().Count();
    if (dm.IsLazyLoad == false && dm.Sorted != null && dm.Sorted.Count > 0)
    {
        DataSource = operation.PerformSorting(DataSource, dm.Sorted);
    }
    if (dm.IsLazyLoad == false && dm.Skip != 0)
    {
        DataSource = operation.PerformSkip(DataSource, dm.Skip);
    }
    if (dm.IsLazyLoad == false && dm.Take != 0)
    {
        DataSource = operation.PerformTake(DataSource, dm.Take);
    }
    if (dm.IsLazyLoad)
    {
        groupedData = operation.PerformGrouping<Customers>(DataSource, dm);
        groupedData = operation.PerformSorting(groupedData, dm);
        if (dm.OnDemandGroupInfo != null && dm.Group.Count() == dm.OnDemandGroupInfo.Level)
        {
            count = groupedData.Cast<Customers>().Count();
        }
        else
        {
            count = groupedData.Cast<Group>().Count();
        }
        groupedData = operation.PerformSkip(groupedData, dm.OnDemandGroupInfo == null ? dm.Skip : dm.OnDemandGroupInfo.Skip);
        groupedData = operation.PerformTake(groupedData, dm.OnDemandGroupInfo == null ? dm.Take : dm.OnDemandGroupInfo.Take);
    }
    return dm.RequiresCounts ? Json(new { result = groupedData == null ? DataSource : groupedData, count = count }) : Json(DataSource);
}
```

## Limitations

- Only `UrlAdaptor` and `JsonAdaptor` are supported.
- The browser's element height limit caps how many records the Grid can load.
- Not compatible with batch editing, row template, print, row drag and drop in a collapsed group, the `expandAll` method, column virtualization, hierarchy grid, detail template, and row or cell spanning.
- Programmatic selection is not supported.
- Drag selection, cell selection and row selection do not work on collapsed groups.
- The clipboard does not work while groups are collapsed.
- Grouping is not compatible with the autofill feature.

## See Also

- Exporting grouped records
- Lazy load grouping
- Group and caption aggregates
- Aggregates overview
