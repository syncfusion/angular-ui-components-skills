# Columns

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Column Properties](#column-properties)
- [Column Types](#column-types)
- [Number and date formats](#number-and-date-formats)
- [Text alignment](#text-alignment)
- [AutoFit](#autofit)
- [Show or hide columns](#show-or-hide-columns)
- [Lock and per-column switches](#lock-and-per-column-switches)
- [Accessing columns](#accessing-columns)
- [Updating column definitions](#updating-column-definitions)
- [Adding and removing columns](#adding-and-removing-columns)
- [Refreshing columns](#refreshing-columns)
- [Responsive columns](#responsive-columns)
- [Column Rendering](#column-rendering)
- [Column Chooser](#column-chooser)
- [Column Menu](#column-menu)
- [Column Resizing](#column-resizing)
- [Column Reorder](#column-reorder)
- [Column Templates, Headers and Spanning](#column-templates-headers-and-spanning)
- [Foreign Key Column](#foreign-key-column)
- [Troubleshooting](#troubleshooting)

## When to Use This Skill

Use this skill when you need to:
- **Define grid structure** — Map data fields to grid columns with appropriate types
- **Configure column properties** — Set widths, alignment, sorting, filtering capabilities
- **Format column data** — Display numbers as currency, dates with specific formats
- **Create column templates** — Customize column content with HTML templates
- **Implement foreign keys** — Display related data from lookup tables in columns
- **Render custom content** — Use templates for complex column visualizations
- **Control column visibility** — Show/hide columns based on conditions
- **Set column types** — Specify string, number, date, boolean types for proper handling
- **Enable column chooser** — Allow users to show or hide columns dynamically via UI controls

## Overview

Columns define the structure and presentation of your grid data. Each column maps to a field in your data source and controls how that data is displayed, formatted, and interacted with.

## Column Properties

Basic column configuration with essential properties:

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-column-grid',
  template: `
    <ejs-grid [dataSource]="data">
      <e-columns>
        <e-column field="EmployeeID" headerText="ID" [isPrimaryKey]="true" 
                  width="100" type="number"></e-column>
        <e-column field="FirstName" headerText="First Name" width="120" 
                  [allowSorting]="true" [allowFiltering]="true"></e-column>
        <e-column field="LastName" headerText="Last Name" width="120"></e-column>
        <e-column field="Title" headerText="Title" width="150" 
                  [customClass]="'custom-title'"></e-column>
        <e-column field="HireDate" headerText="Hire Date" type="date" 
                  format="yMd" width="130"></e-column>
        <e-column field="Salary" headerText="Salary" type="number" 
                  format="C2" width="120" [textAlign]="'Right'"></e-column>
        <e-column field="Verified" headerText="Verified" type="boolean" 
                  width="100"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class ColumnGridComponent {
  data = [
    { EmployeeID: 1, FirstName: 'Nancy', LastName: 'Davolio', Title: 'Sales Representative', 
      HireDate: new Date(1992, 4, 1), Salary: 60000, Verified: true },
    { EmployeeID: 2, FirstName: 'Andrew', LastName: 'Fuller', Title: 'Vice President Sales', 
      HireDate: new Date(1992, 8, 14), Salary: 97000, Verified: true }
  ];
}
```

**Key column properties:**
- `field` — Maps to data source field
- `headerText` — Display column header
- `width` — Column width (px or %)
- `type` — Data type (string, number, date, boolean, datetime)
- `format` — Display format (C2 for currency, yMd for date)
- `isPrimaryKey` — Mark as primary key
- `allowSorting` — Enable/disable sorting
- `allowFiltering` — Enable/disable filtering
- `textAlign` — Align content (Left, Right, Center)

## Column Types

Grid supports various data types with automatic formatting:

```typescript
<ejs-grid [dataSource]="data">
  <e-columns>
    <!-- String column -->
    <e-column field="Name" headerText="Name" type="string" width="120"></e-column>
    
    <!-- Number column -->
    <e-column field="Quantity" headerText="Quantity" type="number" 
              [format]="numberFormat" width="100"></e-column>
    
    <!-- Date column -->
    <e-column field="OrderDate" headerText="Order Date" type="date" 
              format="yMd" width="130"></e-column>
    
    <!-- DateTime column -->
    <e-column field="CreatedAt" headerText="Created At" type="datetime" 
              format="g" width="180"></e-column>
    
    <!-- Boolean column: text by default, checkbox with displayAsCheckBox -->
    <e-column field="IsActive" headerText="Active" type="boolean"
              [displayAsCheckBox]="true" width="100"></e-column>

    <!-- Checkbox column: row selection checkboxes, not data -->
    <e-column type="checkbox" width="60"></e-column>
  </e-columns>
</ejs-grid>
```

Define `numberFormat` in the component as an object, for example `numberFormat = { format: '##.0000' };`. There is no `customFormat` column property in the user guide. Custom formats go through `format`.

### Type inference

- If `type` is not set, the grid reads the type from the first record. A `null`, `undefined` or empty first value cannot be inferred and defaults to `string`. Set `type` explicitly in that case, or filter and edit dialogs use the wrong editor.
- `boolean` holds true/false data and stays editable. `displayAsCheckBox` only applies to boolean columns.
- `checkbox` adds a row selection column. It defaults to multiple selection.
- Use `dateTime` (the docs examples write `type='dateTime'` and `type: 'dateTime'`) for date plus time values.
- To hide the checkbox in fully blank rows, clear the cell in `rowDataBound` when every value in the row is null or empty.

### Width, minWidth and maxWidth

| Width value | Result |
|---|---|
| `100` | Fixed pixel width. |
| `'25%'` | Share of the grid width. |
| `'auto'` | Fits the widest cell. Long content is truncated with an ellipsis. |
| not set | Free space is shared equally among columns without a width. |

If combined widths exceed the grid width, a horizontal scrollbar appears. Set `minWidth` and `maxWidth` to limit user resizing (see [Column Resizing](#column-resizing)).

### Number and date formats

| Format | Meaning |
|---|---|
| `N2` | Number, 2 decimals. |
| `C2` | Currency, 2 decimals. |
| `P` / `P2` | Percentage. Input 0.2 shows as 20%. |
| `yMd` | Date skeleton. |
| `{ type: 'date', format: 'dd/MM/yyyy' }` | Custom date. |
| `{ type: 'dateTime', format: 'dd/MM/yyyy hh:mm a' }` | Custom date and time. |
| `{ type: 'date', skeleton: 'short' }` | Skeleton object. |
| `{ format: '##.0000' }` | Custom number: `0` digit or zero, `#` digit if present, `;` splits positive/negative/zero. |

Custom date symbols: `G` era, `yyyy` year, `MM` month, `EEEE` weekday name, `dd` day, `hh`/`HH` 12/24-hour, `mm` minutes, `ss` seconds, `fff` milliseconds, `a` AM/PM, `z` time zone, and single quotes for literal text (`"'Date:' yyyy-MM-dd"`). Example: `{ type: 'date', format: "EEE, MMM d, ''yy" }`. Number specifiers: `0`, `#`, `.`, `%`, `$`, `;` and quoted literals such as `"####.## '@'"`. The `format` value must match the column type.

Formats use the en-US culture by default. For another culture, call `loadCldr`, `setCulture` and `setCurrencyCode` from `@syncfusion/ej2-base` and set the grid `[locale]`. Inside a column template, `format` has no effect. Use Angular pipes such as `{{ data.OrderDate | date:'dd/MMM/yyyy' }}`.

To localize a date column, set the grid `[locale]` (for example `'es-AR'`) and a `format` such as `{ type: 'date', format: 'yyyy-MMM-dd' }`. Call `setCulture('es-AR')`, `setCurrencyCode('ARS')` and `loadCldr(...)` first, with the CLDR JSON for `ca-gregorian`, `currencies`, `numbers` and `timeZoneNames`.

## Text alignment

`textAlign` (`Left`, `Center`, `Right`, `Justify`) aligns cell content only. Use `headerTextAlign` for the header.

## AutoFit

AutoFit sizes columns to their widest content. It needs `ResizeService` in `providers`.

- Users: set `[allowResizing]="true"` and double-click the resizer on a header edge.
- Code: call `autoFitColumns` after data renders.

```typescript
dataBound() {
  this.grid.autoFitColumns(['ShipAddress', 'ShipName']); // named columns
  // this.grid.autoFitColumns();                         // all columns
  // this.grid.autoFitColumns(['Inventor'], 1, 3);       // measure rows 1 to 3 only
}
```

- Re-fit after column chooser changes: call `autoFitColumns()` in `actionComplete` when `requestType === 'columnstate'` (lowercase in the docs example).
- `[autoFit]="true"` on the grid keeps the declared widths and does not stretch columns to fill spare space. A column with no width still fills the grid.

## Show or hide columns

- `[visible]="false"` hides a column in the UI only. Data stays in the source. After changing `column.visible` at runtime, call `grid.refreshColumns()`.
- `grid.hideColumns('CustomerID', 'field')` and `grid.showColumns('Customer ID', 'headerText')` hide or show by field or header text. The first argument can be an array.
- At least one column must stay visible.

## Lock and per-column switches

`[lockColumn]="true"` keeps a column first and stops it being reordered. It needs `ReorderService` and `allowReordering`.

Each column can turn features off with `allowEditing`, `allowFiltering`, `allowGrouping`, `allowSorting`, `allowReordering`, `allowResizing` and `allowSearching`. A column switch only applies when the grid-level feature is on.

`customAttributes` (for example `{ class: 'customcss' }`) adds attributes to header and cells. Style them with `.e-grid .e-rowcell.customcss` and `.e-grid .e-headercell.customcss`.

## Accessing columns

| Method | Returns |
|---|---|
| `getColumns()` | All columns. |
| `getVisibleColumns()` | Visible columns. |
| `getColumnByField('Name')` | One column by field. |
| `getColumnByUid(uid)` | One column by uid. |
| `getForeignKeyColumns()` | Foreign key columns. |
| `getColumnFieldNames()` | Field names. |

After changing a column property, call `refreshColumns()`.

## Updating column definitions

Change properties on the column objects, then call `refreshColumns()` to apply them.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { ColumnModel, GridComponent, GridModule, TextAlign } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule, ButtonModule],
  standalone: true,
  selector: 'app-root',
  template: `<button ejs-button cssClass="e-info" (click)='updateColumns()'>Update Columns</button>
    <ejs-grid #grid [dataSource]='data'>
      <e-columns>
        <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=90></e-column>
        <e-column field='CustomerID' headerText='Customer ID' width=120></e-column>
        <e-column field='Freight' headerText='Freight' textAlign='Right' format='C2' width=90></e-column>
        <e-column field='OrderDate' headerText='Order Date' textAlign='Right' format='yMd' width=120></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  @ViewChild('grid') grid?: GridComponent;

  ngOnInit(): void {
    this.data = data;
  }

  updateColumns(): void {
    const grid = this.grid!;
    const cols = grid.getColumns() as ColumnModel[];
    cols[0].textAlign = 'Center' as TextAlign;
    cols[0].width = 100; // a number, not a string
    cols[2].visible = false;
    cols[1].customAttributes = { class: 'customcss' };
    grid.refreshColumns();
  }
}
```

## Adding and removing columns

Add columns with `push` on `grid.columns`. Remove them with `pop` (last column) or `splice` (a specific column). Call `refreshColumns()` after each change.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { ColumnModel, GridComponent, GridModule } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule, ButtonModule],
  standalone: true,
  selector: 'app-root',
  template: `<button ejs-button cssClass="e-info" (click)='addColumns()'>Add Column</button>
    <button ejs-button cssClass="e-info" (click)='deleteColumns()'>Delete Column</button>
    <ejs-grid #grid [dataSource]='data' [height]='280'>
      <e-columns>
        <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=90></e-column>
        <e-column field='CustomerID' headerText='Customer ID' width=120></e-column>
        <e-column field='Freight' headerText='Freight' textAlign='Right' format='C2' width=90></e-column>
        <e-column field='ShipCity' headerText='Ship City' width=120></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  @ViewChild('grid') public grid?: GridComponent;

  ngOnInit(): void {
    this.data = data;
  }

  addColumns(): void {
    const grid = this.grid!;
    (grid.columns as ColumnModel[]).push(
      { field: 'EmployeeID', headerText: 'EmployeeID', width: 120 },
      { field: 'OrderDate', headerText: 'Order Date', width: 120, type: 'date', format: 'yMd' }
    );
    grid.refreshColumns();
  }

  deleteColumns(): void {
    this.grid!.columns.pop();
    this.grid!.refreshColumns();
  }
}
```

## Refreshing columns

`grid.refreshColumns()` re-renders the columns after you change column objects, for example width, visibility or alignment. Use `refreshHeader()` when only header text changed.

## Responsive columns

`hideAtMedia` takes a media query. The column shows while the query matches and hides when it does not.

| Column | `hideAtMedia` | Result |
|---|---|---|
| Order ID | `(min-width: 700px)` | Hidden when the window is narrower than 700px. |
| Customer ID | `(max-width: 700px)` | Shown only at 700px or less. |
| Freight | `(min-width: 500px)` | Hidden below 500px. |
| Order Date | not set | Always shown. |

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]='data' height='315px'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=120 hideAtMedia='(min-width: 700px)'></e-column>
      <e-column field='CustomerID' headerText='Customer ID' width=140 hideAtMedia='(max-width: 700px)'></e-column>
      <e-column field='Freight' headerText='Freight' textAlign='Right' format='C' width=120 hideAtMedia='(min-width: 500px)'></e-column>
      <e-column field='OrderDate' headerText='Order Date' textAlign='Right' format='yMd' width=140></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  ngOnInit(): void {
    this.data = data;
  }
}
```

## Column Rendering

Control how columns are rendered and displayed:

```typescript
<ejs-grid [dataSource]="data" [columns]="columns">
  <!-- Columns can be dynamically created -->
</ejs-grid>
```

```typescript
export class DynamicColumnGridComponent {
  columns = [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { 
      field: 'OrderDate', 
      headerText: 'Order Date', 
      type: 'date',
      format: 'yMd',
      width: 130 
    },
    { 
      field: 'Freight', 
      headerText: 'Freight', 
      type: 'number',
      format: 'C2',
      width: 120 
    }
  ];
  
  data = [
    { OrderID: 10248, CustomerName: 'VINET', OrderDate: new Date(1996, 6, 4), Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', OrderDate: new Date(1996, 6, 5), Freight: 11.61 }
  ];
}
```

### Column Chooser

See [column-chooser.md](column-chooser.md) and [Column Menu](#column-menu) for full coverage. Allow users to show/hide columns dynamically:

```typescript
import { Component } from '@angular/core';
import { GridModule, ColumnChooserService, ColumnMenuService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-grid',
  standalone: true,
  imports: [GridModule],
  providers: [ColumnChooserService, ColumnMenuService],
  template: `
    <ejs-grid 
      [dataSource]="data"
      [toolbar]="['ColumnChooser']"
      [showColumnMenu]="true"
      [showColumnChooser]="true">

      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerID" headerText="Customer" width="120"></e-column>
        <e-column field="OrderDate" headerText="Order Date" width="130"></e-column>
      </e-columns>

    </ejs-grid>
  `
})
export class AppComponent {

  public data = [
    { OrderID: 10248, CustomerID: 'VINET', OrderDate: new Date(1996, 6, 4) },
    { OrderID: 10249, CustomerID: 'TOMSP', OrderDate: new Date(1996, 6, 5) },
    { OrderID: 10250, CustomerID: 'HANAR', OrderDate: new Date(1996, 6, 8) }
  ];

}
```

#### Column Chooser Modes

The Grid supports two column chooser modes that control how visibility changes are applied:

**Mode 1: Default Mode**
Changes apply only after clicking the "OK" button in the column chooser dialog:

```typescript
import { Component } from '@angular/core';
import { GridModule, ColumnChooserService, ToolbarService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-grid',
  standalone: true,
  imports: [GridModule],
  providers: [ColumnChooserService, ToolbarService],
  template: `
    <ejs-grid
      [dataSource]="data"
      [toolbar]="['ColumnChooser']"
      [showColumnChooser]="true"
      [columnChooserSettings]="{ mode: 'Default' }">

      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
      </e-columns>

    </ejs-grid>
  `
})
export class AppComponent {
  public data = [
    { OrderID: 10248, CustomerName: 'VINET' },
    { OrderID: 10249, CustomerName: 'TOMSP' },
    { OrderID: 10250, CustomerName: 'HANAR' }
  ];
}
```

**Mode 2: Immediate Mode**
Column visibility changes apply automatically when checked/unchecked without clicking OK:

```typescript
import { Component } from '@angular/core';
import {
  GridModule,
  ColumnChooserService,
  ToolbarService
} from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-grid',
  standalone: true,
  imports: [GridModule],
  providers: [ColumnChooserService, ToolbarService],
  template: `
    <ejs-grid
      [dataSource]="data"
      [toolbar]="['ColumnChooser']"
      [showColumnChooser]="true"
      [columnChooserSettings]="columnChooserSettings">

      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
      </e-columns>

    </ejs-grid>
  `
})
export class AppComponent {
  public columnChooserSettings = {
    mode: 'Immediate',
    immediateModeDelay: 500
  };
  public data = [
    { OrderID: 10248, CustomerName: 'VINET' },
    { OrderID: 10249, CustomerName: 'TOMSP' },
    { OrderID: 10250, CustomerName: 'HANAR' }
  ];
}
```

#### Hide Specific Column from Chooser

Prevent certain columns from appearing in the column chooser:

```typescript
<e-column 
  field="OrderID" 
  headerText="Order ID" 
  width="100" 
  [showInColumnChooser]="false">
</e-column>

```

## Column Menu

### Enable the Column Menu

1. Provide `ColumnMenuService`, plus the service of every feature you want in the menu (`SortService`, `GroupService`, `FilterService`).
2. Set `showColumnMenu` to `true`.

```typescript
@Component({
  imports: [GridModule],
  standalone: true,
  providers: [SortService, GroupService, FilterService, PageService, ColumnMenuService],
  selector: 'app-root',
  template: `<ejs-grid [dataSource]='data' allowPaging='true' allowGrouping='true'
      allowSorting='true' allowFiltering='true' showColumnMenu='true'
      [groupSettings]='groupOptions' [filterSettings]='filterSettings'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' width='140' textAlign='Right'></e-column>
      <e-column field='CustomerID' headerText='Customer Name'></e-column>
      <e-column field='Freight' headerText='Freight' format='C2' textAlign='Right'></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent {
  data = data;
  groupOptions = { showGroupedColumn: true };
  filterSettings = { type: 'CheckBox' };
}
```

### Default Items

| Item | Action |
|---|---|
| `SortAscending` | Sort the column ascending. |
| `SortDescending` | Sort the column descending. |
| `Group` | Group by the column. |
| `Ungroup` | Remove the grouping. |
| `AutoFit` | Fit this column to its content. |
| `AutoFitAll` | Fit all columns. |
| `ColumnChooser` | Open the column chooser. |
| `Filter` | Filter UI that follows `filterSettings.type` (`Menu`, `CheckBox`, `Excel`). |

Pass a string array to `columnMenuItems` to choose which defaults appear.

### Turn Off the Menu for One Column

Set `[showColumnMenu]="false"` on the `e-column`. The other columns keep their menu.

### Add Custom Items

`columnMenuItems` takes strings (built-in items) and objects with `text`, `id` and `iconCss`. Handle the click in `columnMenuClick` and identify the item by `id`. A list containing only custom items replaces the defaults.

```typescript
columnMenuItems = [{ text: 'Clear Sorting', id: 'gridclearsorting' }];

columnMenuClick(args: MenuEventArgs) {
  if ((args as any).item.id === 'gridclearsorting') {
    this.grid.clearSorting();
  }
}
```

```html
<ejs-grid #grid [dataSource]='data' allowSorting='true' showColumnMenu='true'
  [columnMenuItems]='columnMenuItems' (columnMenuClick)='columnMenuClick($event)'>
```

### Sub-menus

Give an item an `items` array. Sub-menus nest to any depth and can sit next to built-in items.

```typescript
columnMenuItems = [
  'SortAscending', 'SortDescending', 'Group', 'Ungroup', 'Filter',
  { text: 'Sub Menu', items: [
    { text: 'Option 1', id: 'option1' },
    { text: 'Nested Sub Menu', items: [{ text: 'Nested Option 1', id: 'nestedoption1' }] }
  ]}
];
```

### Hide Items per Column

In `columnMenuOpen`, set `hide = true` on the items to remove for the current column. `args.column` is the column whose menu is opening.

```typescript
columnMenuOpen(args: ColumnMenuOpenEventArgs) {
  for (const item of (args as any).items) {
    if (item.text === 'Filter' && (args as any).column.field === 'OrderID') {
      (item as ColumnMenuItemModel).hide = true;
    }
  }
}
```

### Change the Menu Icon

Override the icon glyph with CSS and load the icon stylesheet (for example `https://cdn.syncfusion.com/ej2/ej2-icons/styles/material3.css`):

```css
.e-grid .e-columnheader .e-icons.e-columnmenu::before {
  content: "\e99a";
}
```

### Events

| Event | Fires |
|---|---|
| `columnMenuOpen` | Before the menu opens. Use it to hide items. |
| `columnMenuClick` | When an item is clicked. `args.item.id` identifies it. |


## Column Resizing

### Enable Resizing

1. Provide `ResizeService` in `providers`.
2. Set `[allowResizing]="true"` on the grid.

Drag the right edge of a header to resize. The width updates during the drag. In RTL mode, drag the left edge. A column's `width` sets its initial size, and user resizing overrides it.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, ResizeService } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [ResizeService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]='data' [allowResizing]='true' height='315px'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=100></e-column>
      <e-column field='CustomerID' headerText='Customer ID' width=120></e-column>
      <e-column field='ShipCity' headerText='Ship City' width=100></e-column>
      <e-column field='ShipName' headerText='Ship Name' width=80></e-column>
      <e-column field='ShipCountry' headerText='Ship Country' textAlign='Right' width=100></e-column>
      <e-column field='ShipAddress' headerText='Ship Address' width=120></e-column>
      <e-column field='Freight' headerText='Freight' width=80></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  ngOnInit(): void {
    this.data = data;
  }
}
```

### Limit Resizing

`minWidth` and `maxWidth` (pixels) bound the drag range. They apply only to user resizing, not to window resizing. They override any drag outside the range.

```html
<ejs-grid [dataSource]='data' [allowResizing]='true' height='315px'>
  <e-columns>
    <e-column field='OrderID' headerText='Order ID' textAlign='Right' minWidth=100 width=150 maxWidth=250></e-column>
    <e-column field='ShipName' headerText='Ship Name' minWidth=150 width=200 maxWidth=300></e-column>
    <e-column field='ShipCountry' headerText='Ship Country' minWidth=120 width=150 maxWidth=280></e-column>
  </e-columns>
</ejs-grid>
```

### Disable Resizing for a Column

Set `[allowResizing]="false"` on the column. It overrides the grid setting for that column. You can also cancel a resize in `resizeStart` with `args.cancel = true`.

```html
<ejs-grid [dataSource]='data' [allowResizing]='true' height='315px'>
  <e-columns>
    <e-column field='OrderID' headerText='Order ID' width=100></e-column>
    <e-column field='CustomerID' headerText='Customer ID' [allowResizing]="false" width=120></e-column>
    <e-column field='ShipCity' headerText='Ship City' width=100></e-column>
  </e-columns>
</ejs-grid>
```

### Resize Stacked Header Columns

Dragging the right edge of a stacked header resizes all its child columns together. The children keep their proportional widths. Set `allowResizing: false` on a child to exclude it.

```typescript
import { Component, OnInit } from '@angular/core';
import { ColumnModel, GridModule, ResizeService } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [ResizeService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]='data' [allowResizing]='true' height='295px'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' width='100' textAlign="Center" minWidth=10></e-column>
      <e-column headerText='Order Details' [columns]='orderColumns'></e-column>
      <e-column headerText='Ship Details' [columns]='shipColumns'></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public orderColumns?: ColumnModel[];
  public shipColumns?: ColumnModel[];

  ngOnInit(): void {
    this.data = data;
    this.orderColumns = [
      { field: 'OrderDate', headerText: 'Order Date', format: 'yMd', width: 120, textAlign: 'Right', minWidth: 10 },
      { field: 'Freight', headerText: 'Freight ($)', width: 100, format: 'C1', textAlign: 'Right', minWidth: 10 }
    ];
    this.shipColumns = [
      { field: 'ShipCity', headerText: 'Ship City', width: 100, minWidth: 10, allowResizing: false },
      { field: 'ShipCountry', headerText: 'Ship Country', width: 120, minWidth: 10 }
    ];
  }
}
```

### Resize Modes

`resizeSettings.mode` (type `ResizeMode`) controls how space is shared after a resize.

| Mode | Behavior | Use when |
|---|---|---|
| `Normal` | Widths stay fixed. Empty space shows on the right when columns are narrower than the grid. A horizontal scrollbar appears when they are wider. | You need exact widths. |
| `Auto` | Columns expand or shrink proportionally to fit the grid. | The grid must always fill its container. |

With `autoFit` true, `Normal` mode keeps leftover empty space and `Auto` mode ignores it.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ChangeEventArgs, DropDownListAllModule } from '@syncfusion/ej2-angular-dropdowns';
import { GridComponent, GridModule, ResizeMode, ResizeService } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule, DropDownListAllModule],
  providers: [ResizeService],
  standalone: true,
  selector: 'app-root',
  template: `
  <div style="display: flex">
    <label style="padding: 5px 5px 5px 0"> Change the resize mode: </label>
    <ejs-dropdownlist index="0" width="150" [dataSource]="ddlData" (change)="valueChange($event)"></ejs-dropdownlist>
  </div>
  <ejs-grid #grid style="padding: 5px 5px" [dataSource]='data' [allowResizing]='true' height='290px'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=100></e-column>
      <e-column field='CustomerID' headerText='Customer ID' width=120></e-column>
      <e-column field='ShipCity' headerText='Ship City' width=100></e-column>
      <e-column field='Freight' headerText='Freight' width=80></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  @ViewChild('grid') public grid?: GridComponent;
  public ddlData: object[] = [
    { text: 'Normal', value: 'Normal' },
    { text: 'Auto', value: 'Auto' },
  ];

  ngOnInit(): void {
    this.data = data;
  }

  valueChange(args: ChangeEventArgs): void {
    (this.grid as GridComponent).resizeSettings.mode = (args.value as ResizeMode);
  }
}
```

### Touch Interaction

1. Tap the right edge of the header cell.
2. A floating handler appears on the column's right border.
3. Drag the handler left or right.
4. Release to apply the width.

### Keyboard Resizing

When a resize handle has focus, press `Alt + →` to decrease the width and `Alt + ←` to increase it (as the docs state). `resizeSettings.resizeStep` sets the change per key press.

```html
<ejs-grid [dataSource]='data' [allowResizing]='true' height='290px'>
  <e-columns>
    <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=100></e-column>
    <e-column field='CustomerID' headerText='Customer ID' width=120></e-column>
  </e-columns>
</ejs-grid>
```

### Resize Columns Externally

1. Set `width` on the column from `getColumnByField` or `getColumnByUid`.
2. Call `refreshColumns()`. Without it the grid does not show the new width.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { DropDownListAllModule, DropDownListComponent } from '@syncfusion/ej2-angular-dropdowns';
import { GridComponent, GridModule, ResizeService } from '@syncfusion/ej2-angular-grids';
import { TextBoxModule } from '@syncfusion/ej2-angular-inputs';
import { data } from './datasource';

@Component({
  imports: [GridModule, DropDownListAllModule, TextBoxModule, ButtonModule],
  providers: [ResizeService],
  standalone: true,
  selector: 'app-root',
  template: `
    <div style="display:flex;">
      <label style="padding: 5px 5px 5px 0">Change the field: </label>
      <ejs-dropdownlist #dropdown index="0" width="120" [fields]="field" [dataSource]="ddlData"></ejs-dropdownlist>
    </div>
    <div>
      <label style="padding: 5px 5px 0 0">Enter the width: </label>
      <ejs-textbox #textbox required placeholder="Enter new width" width="120"></ejs-textbox>
      <button ejs-button cssClass="e-outline" (click)="onExternalResize()">Resize</button>
    </div>
    <ejs-grid #grid style="padding: 5px 5px" [dataSource]='data' [allowResizing]='true' height='230px'>
      <e-columns>
        <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=100></e-column>
        <e-column field='CustomerID' headerText='Customer ID' width=120></e-column>
        <e-column field='Freight' headerText='Freight' width=80></e-column>
        <e-column field='ShipCountry' headerText='Ship Country' textAlign='Right' width=100></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public field: object = { text: 'text', value: 'value' };
  @ViewChild('grid') public grid?: GridComponent;
  @ViewChild('dropdown') public dropDown?: DropDownListComponent;
  @ViewChild('textbox') public textbox?: any;
  public ddlData: object[] = [
    { text: 'OrderID', value: 'OrderID' },
    { text: 'CustomerID', value: 'CustomerID' },
    { text: 'Freight', value: 'Freight' },
    { text: 'ShipCountry', value: 'ShipCountry' },
  ];

  ngOnInit(): void {
    this.data = data;
  }

  onExternalResize() {
    (this.grid as GridComponent).getColumnByField((this.dropDown as DropDownListComponent).value as string).width = this.textbox.element.value;
    (this.grid as GridComponent).refreshColumns();
  }
}
```

### Resize Events

| Event | Fires | Cancelable | Use |
|---|---|---|---|
| `resizeStart` | On mouse or touch down on the handle. | Yes (`args.cancel = true`) | Block specific columns. |
| `resizing` | Continuously during the drag. | No | Live feedback. Keep it light, it fires many times per second. |
| `resizeStop` | On release. | No | Save widths, apply styles. |

`ResizeArgs` carries the column, the old and new width, and the original DOM event. The example blocks `OrderID`, shows a message, and styles the resized column on stop.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { GridModule, ResizeService, GridComponent, ResizeArgs, Column } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [ResizeService],
  standalone: true,
  selector: 'app-root',
  template: `
  <div style="margin-left:180px"><p style="color:red;" id="message">{{ message }}</p></div>
  <ejs-grid #grid [dataSource]='data' [allowResizing]='true' [enableHover]='false' height='315px'
            (resizeStart)="resizeStart($event)" (resizing)="resizing($event)" (resizeStop)="resizeStop($event)">
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=100></e-column>
      <e-column field='CustomerID' headerText='Customer ID' width=120></e-column>
      <e-column field='ShipCity' headerText='Ship City' width=100></e-column>
      <e-column field='ShipName' headerText='Ship Name' width=80></e-column>
      <e-column field='ShipCountry' headerText='Ship Country' textAlign='Right' width=100></e-column>
      <e-column field='ShipAddress' headerText='Ship Address' width=120></e-column>
      <e-column field='Freight' headerText='Freight' width=80></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public message?: string;
  @ViewChild('grid') public grid?: GridComponent;

  ngOnInit(): void {
    this.data = data;
  }

  resizeStart(args: ResizeArgs) {
    this.message = `resizeStart event triggered`;
    if ((args.column as Column).field === 'OrderID') {
      args.cancel = true;
    }
  }

  resizing(args: ResizeArgs) {
    this.message = `resizing event triggered`;
  }

  resizeStop(args: ResizeArgs) {
    this.message = `resizeStop event triggered`;
    const headerCell = (this.grid as GridComponent).getColumnHeaderByField((args.column as Column).field);
    headerCell.classList.add('customcss');
    const columnCells = (this.grid as GridComponent)
      .getContentTable()
      .querySelectorAll(`[data-colindex="${(args.column as Column).index}"]`);
    for (let i = 0; i < columnCells.length; i++) {
      (columnCells[i] as HTMLElement).style.backgroundColor = 'rgb(43, 195, 226)';
    }
  }
}
```


## Column Reorder

### Enable Reordering

1. Provide `ReorderService` in `providers`.
2. Set `[allowReordering]="true"`.

Users select a header, drag it, and drop it at the new position. The column data moves with the header, so update any code that depends on column order. `lockColumn` keeps a column first and unmovable (see [Lock and per-column switches](#lock-and-per-column-switches)).

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, ReorderService } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [ReorderService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]='data' [allowReordering]='true' height='315px'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=100></e-column>
      <e-column field='CustomerID' headerText='Customer ID' width=120></e-column>
      <e-column field='ShipCity' headerText='Ship City' width=100></e-column>
      <e-column field='ShipName' headerText='Ship Name' width=80></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  ngOnInit(): void {
    this.data = data;
  }
}
```

### Prevent Reordering for a Column

Set `[allowReordering]="false"` on the column.

```html
<e-column field='ShipCity' headerText='Ship City' width=100 [allowReordering]='false'></e-column>
```

### Reorder Methods

The grid-level `allowReordering` must be `true` for all methods.

| Method | Signature | Moves |
|---|---|---|
| `reorderColumnByIndex` | `(fromIndex: number, toIndex: number)` | The column at `fromIndex` to `toIndex`. |
| `reorderColumnByTargetIndex` | `(fieldName: string \| string[], toIndex: number)` | One or more columns, by field, to an index. |
| `reorderColumns` | `(fromFName: string \| string[], toFName: string)` | Columns placed before the column `toFName`. |
| `reorderColumnByModel` | `(fromColumn: Column, toColumn: Column)` | A column object before another. Use it for stacked headers and column groups. |

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { Column, ColumnModel, GridComponent, GridModule, ReorderService } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule, ButtonModule],
  providers: [ReorderService],
  standalone: true,
  selector: 'app-root',
  template: `
  <button ejs-button cssClass="e-info" (click)='byIndex()'>By index</button>
  <button ejs-button cssClass="e-info" (click)='byTargetIndex()'>By target index (single)</button>
  <button ejs-button cssClass="e-info" (click)='byTargetIndexMany()'>By target index (multiple)</button>
  <button ejs-button cssClass="e-info" (click)='byField()'>By field</button>
  <button ejs-button cssClass="e-info" (click)='byFieldMany()'>By field (multiple)</button>
  <button ejs-button cssClass="e-info" (click)='byModel()'>By model</button>
  <button ejs-button cssClass="e-info" (click)='byModelChild()'>Stacked child by model</button>
  <ejs-grid #grid [dataSource]='data' [allowReordering]='true' height='268px'>
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="100"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
      <e-column field="Freight" headerText="Freight" format="C2" width="120" textAlign="Right"></e-column>
      <e-column headerText="Order Details" textAlign="Center" [columns]="orderColumns"></e-column>
      <e-column headerText="Ship Details" textAlign="Center" [columns]="shipColumns"></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  @ViewChild('grid') public gridObj?: GridComponent;
  public orderColumns: ColumnModel[] = [];
  public shipColumns: ColumnModel[] = [];

  ngOnInit(): void {
    this.data = data;
    this.orderColumns = [
      { field: 'OrderDate', headerText: 'Order Date', format: 'yMd', width: 150 },
      { field: 'EmployeeID', headerText: 'Employee ID', width: 150, textAlign: 'Right' }
    ];
    this.shipColumns = [
      { field: 'ShipName', headerText: 'Ship Name', width: 150 },
      { field: 'ShipCountry', headerText: 'Ship Country', width: 150 }
    ];
  }

  byIndex(): void {
    this.gridObj!.reorderColumnByIndex(1, 3); // index 1 to index 3
  }
  byTargetIndex(): void {
    this.gridObj!.reorderColumnByTargetIndex('OrderID', 3);
  }
  byTargetIndexMany(): void {
    this.gridObj!.reorderColumnByTargetIndex(['OrderID', 'CustomerID'], 3);
  }
  byField(): void {
    this.gridObj!.reorderColumns('Freight', 'OrderID'); // Freight goes before OrderID
  }
  byFieldMany(): void {
    this.gridObj!.reorderColumns(['Freight', 'CustomerID'], 'OrderID');
  }
  // Move the "Order Details" stacked header before "Customer ID".
  byModel(): void {
    this.gridObj!.reorderColumnByModel(this.gridObj!.columns[3] as Column, this.gridObj!.columns[1] as Column);
  }
  // Move "Ship Country" before "Ship Name" inside "Ship Details".
  byModelChild(): void {
    const shipDetails = this.gridObj!.columns[4] as Column;
    this.gridObj!.reorderColumnByModel(shipDetails.columns?.[1] as Column, shipDetails.columns?.[0] as Column);
  }
}
```

`reorderColumnByIndex`, `reorderColumns` and `reorderColumnByTargetIndex` suit flat column lists. Use `reorderColumnByModel` for stacked headers.

### Reorder Events

| Event | Fires |
|---|---|
| `columnDragStart` | When a header drag starts. |
| `columnDrag` | Continuously while dragging. `args.target` is the element under the pointer. |
| `columnDrop` | When the header is dropped. |

The example blocks `OrderID` from moving, reports the target index while dragging, and highlights dropped columns.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { GridModule, ReorderService, GridComponent, ColumnDragEventArgs, Column } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [ReorderService],
  standalone: true,
  selector: 'app-root',
  template: `<p id='message'>{{ message }}</p>
  <ejs-grid #grid [dataSource]='data' [allowReordering]='true' height='280px' [enableHover]='false'
            (columnDragStart)="columnDragStart($event)" (columnDrag)="columnDrag($event)" (columnDrop)="columnDrop($event)">
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=100></e-column>
      <e-column field='CustomerID' headerText='Customer ID' width=120></e-column>
      <e-column field='ShipCity' headerText='Ship City' width=100></e-column>
      <e-column field='ShipRegion' headerText='Ship Region' width=100></e-column>
      <e-column field='ShipName' headerText='Ship Name' width=120></e-column>
    </e-columns>
  </ejs-grid>`,
  styles: [`
    #message { text-align: center; color: rgb(255, 0, 0); }
    ::ng-deep .e-grid .e-headercell.customcss, ::ng-deep .e-grid .e-rowcell.customcss { background-color: rgb(43, 195, 226); }
  `]
})
export class AppComponent implements OnInit {
  public data?: object[];
  public message: string = '';
  @ViewChild('grid') public gridObj?: GridComponent;

  ngOnInit(): void {
    this.data = data;
  }

  columnDragStart({ column }: ColumnDragEventArgs) {
    this.message = `columnDragStart event triggered`;
    if ((column as Column).field == 'OrderID') {
      this.gridObj!.getColumnByField((column as Column).field).allowReordering = false;
    }
  }

  columnDrag({ column, target }: ColumnDragEventArgs) {
    const index = (target as Element).getAttribute('data-colIndex');
    if (index) {
      this.message = `columnDrag event is triggered. ${(column as Column).headerText} column is dragged to index ${index}`;
    }
  }

  columnDrop({ column }: ColumnDragEventArgs) {
    this.message = `columnDrop event triggered`;
    if ((column as Column).allowReordering == true) {
      this.gridObj!.getColumnByField((column as Column).field).customAttributes = { class: 'customcss' };
    }
  }
}
```

## Column Templates, Headers and Spanning

### Column Template

`<ng-template #template let-data>` inside `e-column` replaces the default cell content. `data` is the row object.

A template column does not support sorting, filtering or editing by itself. Set `field` on the column to use grid actions with it.

#### Image and hyperlink

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule } from '@syncfusion/ej2-angular-grids';
import { employeeData } from './datasource';

@Component({
  imports: [GridModule],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]='data' height='315px'>
    <e-columns>
      <e-column headerText='Employee Image' width='150' textAlign='Center'>
        <ng-template #template let-data>
          <img src="https://ej2.syncfusion.com/angular/demos/assets/grid/images/{{data.EmployeeID}}.png" alt="{{data.EmployeeID}}"/>
        </ng-template>
      </e-column>
      <e-column field='LastName' headerText='Last Name' width=150></e-column>
      <e-column field='FirstName' headerText='First Name' width=150>
        <ng-template #template let-data>
          <a href="#" (click)="onClick($event, data.FirstName)">{{data.FirstName}}</a>
        </ng-template>
      </e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  ngOnInit(): void {
    this.data = employeeData;
  }
  onClick(event: MouseEvent, firstName: string) {
    window.open('https://www.google.com/search?q=' + firstName);
  }
}
```

Write a meaningful `alt` value for screen readers.

#### Other components in a column

Put any Syncfusion component inside the template and import its module. Bind inputs to `data`.

```typescript
import { Component, OnInit } from '@angular/core';
import { DropDownListModule } from '@syncfusion/ej2-angular-dropdowns';
import { GridModule } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule, DropDownListModule],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]='data' [height]='300'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=90></e-column>
      <e-column field='Freight' headerText='Freight' textAlign='Right' format='C2' width=90></e-column>
      <e-column headerText='Order Status' width='200'>
        <ng-template #template let-data>
          <ejs-dropdownlist [value]='data.OrderStatus' width="100" [dataSource]='dropData' [popupHeight]='150' [popupWidth]='150'></ejs-dropdownlist>
        </ng-template>
      </e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public dropData?: string[];
  ngOnInit(): void {
    this.data = data;
    this.dropData = ['Order Placed', 'Processing', 'Delivered'];
  }
}
```

The same pattern renders `ejs-chiplist` (`[text]="data.FirstName"`), `ejs-progressbar` (`[id]='data.OrderID' type='Linear' [value]='data.Freight'`) and `ejs-radiobutton` (`[checked]="data.OrderStatus === 'Pending'"`; give the group a shared `name`). A ColorPicker works the same way. Read the selection from `grid.getSelectedRows()` in its `change` handler. To edit with custom components, set `editSettings` (for example `{ allowEditing: true, mode: 'Normal' }`).

A Sparkline cannot be bound in the template. Render a placeholder `<div id="spkline{{griddata.EmployeeID}}">`, then create `new Sparkline({...}).appendTo('#spkline' + id)` in the grid `created` event, inside a short `setTimeout`:

```typescript
import { Component, ViewChild } from '@angular/core';
import { Sparkline } from '@syncfusion/ej2-angular-charts';
import { GridComponent, GridModule } from '@syncfusion/ej2-angular-grids';
import { employeeData } from './datasource';

@Component({
  imports: [GridModule],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid #grid [dataSource]='data' height='315px' (created)="renderGridSparkline()">
    <e-columns>
      <e-column field='EmployeeID' headerText='Employee ID' textAlign='Right' width=90></e-column>
      <e-column field='FirstName' headerText='First Name' width=150></e-column>
      <e-column headerText='Employee Performance Rating' width='280'>
        <ng-template #template let-griddata>
          <div id="spkline{{griddata.EmployeeID}}"></div>
        </ng-template>
      </e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent {
  public data?: object[] = employeeData;
  @ViewChild('grid') grid?: GridComponent;
  public lineData: number[][] = [
    [0, 6, -4, 1, -3, 2, 5], [5, -4, 6, 3, -1, 2, 0], [6, 4, 0, 3, -2, 5, 1],
    [4, -6, 3, 0, 1, -2, 5], [3, 5, -6, -4, 0, 1, 2], [1, -3, 4, -2, 5, 0, 6],
    [2, 4, 0, -3, 5, -6, 1], [5, 4, -6, 3, 1, -2, 0], [0, -6, 4, 1, -3, 2, 5],
    [6, 4, 0, -3, 2, -5, 1]
  ];

  public renderGridSparkline(): void {
    setTimeout(() => {
      const length = this.grid!.getDataRows().length;
      for (let i = 1; i <= length; i++) {
        new Sparkline({
          height: '50px', width: '90%', lineWidth: 2, valueType: 'Numeric',
          fill: '#3C78EF', dataSource: this.lineData[i - 1]
        }).appendTo('#spkline' + i);
      }
    }, 100);
  }
}
```

#### Conditional template

Use `*ngIf` with an `else` template. Import `CommonModule`. Keep conditions simple to limit render cost.

```typescript
import { CommonModule } from '@angular/common';
import { Component, OnInit } from '@angular/core';
import { GridModule } from '@syncfusion/ej2-angular-grids';
import { categoryData } from './datasource';

@Component({
  imports: [CommonModule, GridModule],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]='data' height='315px'>
    <e-columns>
      <e-column headerText='Discontinued' width='150' textAlign='Center'>
        <ng-template #template let-data>
          <div *ngIf="data.Discontinued; else elseblock"><input type="checkbox" checked></div>
        </ng-template>
        <ng-template #elseblock><input type="checkbox"></ng-template>
      </e-column>
      <e-column field='ProductID' headerText='Product ID' width=150></e-column>
      <e-column field='ProductName' headerText='Product Name' width=150></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  ngOnInit(): void {
    this.data = categoryData;
  }
}
```

#### Row object from a template click

Pass `data` to a handler: `<button (click)="showDetails(data)">View</button>`. The handler gets the whole row object, so you can open a dialog or call a service.

#### Helper functions and pipes

Call component methods inside the template (`{{ formatCurrency(data.Freight) }}`) or use Angular pipes (`{{ data.OrderDate | date:'dd/MMM/yyyy' }}`, `currency`, `decimal`, `percent`). The column `format` property has no effect inside a template, so format in the template. Methods work only inside `ng-template`.

#### Add a template column at runtime

Declare the templates as `ng-template` children of `e-columns` and read them with `@ViewChild`. Push a column that references them, then refresh.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { DropDownListModule } from '@syncfusion/ej2-angular-dropdowns';
import { Column, ColumnModel, GridComponent, GridModule } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule, ButtonModule, DropDownListModule],
  standalone: true,
  selector: 'app-root',
  template: `
  <button ejs-button cssClass="e-outline" (click)="addTemplateColumn()">Add Column</button>
  <ejs-grid style="margin-top: 5px" #grid [dataSource]='dataSet' height='300px'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' width=80></e-column>
      <e-column field='CustomerID' headerText='Customer Name' width=100></e-column>
      <e-column field='Freight' headerText='Freight' width=80></e-column>
      <ng-template let-data #template>
        <ejs-dropdownlist [dataSource]="dataSet" [value]="data.ShipCountry" [fields]='fields' index=0></ejs-dropdownlist>
      </ng-template>
      <ng-template #headerTemplate let-data>
        <div><span class="e-icons e-location"></span> Ship Country</div>
      </ng-template>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent implements OnInit {
  public dataSet?: object[];
  @ViewChild('grid') public grid!: GridComponent;
  @ViewChild('template') public template!: object;
  @ViewChild('headerTemplate') public headerTemplate!: object;
  public fields: Object = { text: 'ShipCountry', value: 'ShipCountry' };

  public addTemplateColumn() {
    const column = { field: 'ShipCountry', headerText: 'Ship Country', width: 100,
                     headerTemplate: this.headerTemplate, template: this.template };
    this.grid.columns.push(column as Column & string & ColumnModel);
    this.grid.refreshColumns();
  }

  ngOnInit(): void {
    this.dataSet = data;
  }
}
```

#### Aria labels on template cells

The grid adds an `aria-label` to template cells (value, "is template cell", header name). With many template columns this costs render time. Set `templateOptions` to `{ enableAriaLabel: false }` on non-critical columns and keep `true` where screen readers need it.

```html
<e-column headerText='Employee Image' width='150' [templateOptions]="imageTemplateOptions">...</e-column>
<e-column field='FirstName' headerText='First Name' [templateOptions]="nameTemplateOptions">...</e-column>
```

```typescript
this.imageTemplateOptions = { enableAriaLabel: true };
this.nameTemplateOptions = { enableAriaLabel: false };
```

### Header Text and Header Template

`headerText` sets the header label. If you omit it, the grid shows the `field` name. A column with neither renders an empty header.

`headerTemplate` renders any HTML or component in the header cell.

```typescript
import { Component, OnInit } from '@angular/core';
import { DropDownListAllModule } from '@syncfusion/ej2-angular-dropdowns';
import { ChangeEventArgs, SwitchModule } from '@syncfusion/ej2-angular-buttons';
import { GridModule } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule, DropDownListAllModule, SwitchModule],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]="data" height="315px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="140">
        <ng-template #headerTemplate let-data>
          <div><span class="e-icon-userlogin e-icons employee"></span> Customer ID</div>
        </ng-template>
      </e-column>
      <e-column field="Freight" headerText="Freight" format="C" width="120">
        <ng-template #headerTemplate let-data>
          <ejs-dropdownlist index="0" width="130" [dataSource]="dropdownData"></ejs-dropdownlist>
        </ng-template>
      </e-column>
      <e-column field="OrderDate" textAlign="Right" format="yMd" width="140">
        <ng-template #headerTemplate let-data>
          <ejs-switch (change)="onSwitchToggle($event)"></ejs-switch>
          <label style="padding-left: 10px">{{ headerText }}</label>
        </ng-template>
      </e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data: Object[] = [];
  public dropdownData: string[] = [];
  public headerText: string = 'Order Date';

  ngOnInit() {
    this.data = data;
    this.dropdownData = ['Freight', 'Shipment', 'Cargo'];
  }
  onSwitchToggle(args: ChangeEventArgs) {
    this.headerText = args.checked ? 'Purchase Date' : 'Order Date';
  }
}
```

### Stacked Headers

Set `[columns]` on a parent `e-column` that has only `headerText`. The child `ColumnModel[]` becomes sub-headers. Parents and children both accept `headerTemplate`. In a parent template, `let-column` exposes `column.headerText`.

```typescript
import { Component, OnInit } from '@angular/core';
import { DropDownListAllModule } from '@syncfusion/ej2-angular-dropdowns';
import { ColumnModel, GridModule, PageService } from '@syncfusion/ej2-angular-grids';
import { orderDetails } from './datasource';

@Component({
  imports: [GridModule, DropDownListAllModule],
  providers: [PageService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]="data" allowPaging="true">
    <e-columns>
      <e-column field="OrderID" width="120" textAlign="Center">
        <ng-template #headerTemplate let-data>
          <a href="#" aria-label="View Order ID">OrderID</a>
        </ng-template>
      </e-column>
      <e-column headerText="Order Details" [columns]="orderColumns">
        <ng-template #headerTemplate let-data>
          <ejs-dropdownlist index="0" [dataSource]="dropdownData"></ejs-dropdownlist>
        </ng-template>
      </e-column>
      <e-column headerText="Ship Details" [columns]="shipColumns">
        <ng-template #headerTemplate let-column>
          <span>{{ column.headerText }}</span>
        </ng-template>
      </e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: Object[] = [];
  public orderColumns?: ColumnModel[];
  public shipColumns?: ColumnModel[];
  public dropdownData?: string[];

  ngOnInit(): void {
    this.data = orderDetails;
    this.orderColumns = [
      { field: 'OrderDate', headerText: 'Order Date', format: 'yMd', width: 130, textAlign: 'Right', minWidth: 10 },
      { field: 'Freight', headerText: 'Freight ($)', width: 120, format: 'C1', textAlign: 'Right', minWidth: 10 },
    ];
    this.shipColumns = [
      { field: 'ShippedDate', headerText: 'Shipped Date', format: 'yMd', textAlign: 'Right', width: 150, minWidth: 10 },
      { field: 'ShipCountry', headerText: 'Ship Country', width: 150, minWidth: 10 },
    ];
    this.dropdownData = ['Order Details', 'Order Information'];
  }
}
```

Resizing and reordering of stacked headers: see [Column Resizing](#column-resizing) and [Column Reorder](#column-reorder).

### Header Alignment and Text Wrap

`headerTextAlign` (`Left` default, `Center`, `Right`, `Justify`) aligns header text only. `textAlign` aligns the cell content. `headerTextAlign` also applies to stacked sub-headers. After changing it at runtime, call `refreshHeader()`.

```typescript
changeAlignment(args: ChangeEventArgs): void {
  this.grid!.columns.forEach((col) => {
    (col as Column).headerTextAlign = args.value as TextAlign;
  });
  this.grid!.refreshHeader();
}
```

Wrapping: set `[allowTextWrap]="true"` and `textWrapSettings.wrapMode`.

| `wrapMode` | Wraps |
|---|---|
| `Both` (default) | Header and content. |
| `Header` | Header text only. |
| `Content` | Cell content only. |

```html
<ejs-grid #grid [dataSource]='data' allowPaging='true' allowTextWrap='true' [textWrapSettings]='{ wrapMode: "Header" }' height='240'>
  <e-columns>
    <e-column field='Inventor' headerText='Inventor Name' width='180'></e-column>
    <e-column field='NumberofPatentFamilies' headerText="Number of Patent Families" width='180'></e-column>
  </e-columns>
</ejs-grid>
```

Without a column `width`, wrapping follows the grid width. Header text with no spaces does not wrap. For cells with HTML tags, use `template` and `headerTemplate`. Switch modes at runtime with `grid.textWrapSettings.wrapMode = 'Both'`.

#### Header height

CSS: `.e-grid .e-headercell { height: 130px; }`. In code, use `getHeaderContent()` (or `getHeaderTable()`) and set the height on each `.e-headercell`:

```typescript
changeHeaderHeight(height: string): void {
  this.grid!.getHeaderContent().querySelectorAll('.e-headercell').forEach((cell: Element) => {
    (cell as HTMLElement).style.height = height;
  });
}
```

The header cannot go below the default 42px.

#### Rotate header text

1. Add CSS: `.orientation .e-headercelldiv { transform: rotate(90deg); }`
2. Set `[customAttributes]="{ class: 'orientation' }"` on the column.
3. In the grid `created` event, set every `.e-headercell` height to `document.querySelector('.orientation > div').scrollWidth + 'px'` so the rotated text fits.

### Change Header Text at Runtime

Update the column object, then call `refreshHeader()`.

```typescript
changeHeaderText(): void {
  const column = this.grid!.getColumnByField(this.dropdown!.value as string);
  column.headerText = this.textbox!.element.value;
  this.grid!.refreshHeader();
}
```

Lookup methods for the column or its header element:

| Method | Returns |
|---|---|
| `getColumnByField`, `getColumnByUid`, `getColumnByIndex` | Column object. Set `headerText`. |
| `getColumnHeaderByField`, `getColumnHeaderByIndex`, `getColumnHeaderByUid` | Header element. Set `textContent`. Use the UID form for template-only columns without a field. |
| `getColumnIndexByField`, `getColumnIndexByUid` | Column index. |
| `getHeaderContent`, `getHeaderTable` | Header container and table elements. |

UIDs are generated and can change when the grid refreshes. Do not hard-code them.

To rename all columns, loop `grid.columns`, set `headerText`, then call `refreshHeader()`.

#### headerValueAccessor

`headerValueAccessor` is a callback `(field: string, column: ColumnModel)` that runs every time a header renders. Use it only to change header text. Use `headerCellInfo` for DOM work. Set it per column or on all columns.

```typescript
public headerValueAccessor = (field: string, column: ColumnModel): void => {
  if (this.textbox?.value?.trim() && column.field === this.dropdown!.value) {
    column.headerText = this.textbox.value;
  }
};
```

```html
<e-column field="OrderID" headerText="Order ID" [headerValueAccessor]="headerValueAccessor" width="120"></e-column>
```

Call `grid.refreshHeader()` to re-run it.

### Style and Access Headers

- CSS: `.e-grid .e-headercell { background-color: #a2d6f4; color: rgb(3, 2, 2); }`.
- Per column: `[customAttributes]="{ class: 'custom' }"` with `.e-grid .e-headercell.custom { background-color: rgb(43, 205, 226); }`.
- Methods: in `dataBound`, call `getColumnHeaderByIndex(0)` or `getColumnHeaderByField('CustomerName')` and set `.style`.
- Event: `headerCellInfo` fires per header cell. `args.cell.column.field` identifies the column and `args.node` is the element.

```typescript
import { Cell, Column, HeaderCellInfoEventArgs } from '@syncfusion/ej2-grids';

onHeaderCellInfo(args: HeaderCellInfoEventArgs) {
  if ((args.cell as Cell<Column>).column.field == 'OrderDate') {
    (args.node as Element).classList.add('customcss');
  }
}
```

Tooltips: wrap the grid in `<ejs-tooltip target=".e-headertext" (beforeRender)="beforeRender($event)">` and set `tooltip.content` from `args.target.innerText`. Import `TooltipAllModule`.

### Translate Headers with ngx-translate

Two options:

- `headerText`: use `headerText="{{ 'Line' | translate }}"`. After `translate.use(lang)`, call `grid.refreshHeader()` (the docs wait 500 ms with `setTimeout`).
- `headerTemplate`: put `{{ 'Line' | translate }}` inside `<ng-template #headerTemplate>`. This updates without `refreshHeader()`.

Register `TranslateModule.forRoot` with a `TranslateHttpLoader` (`./assets/i18n/`, `.json`) and add one JSON file per language, for example `{ "Line": "Linie", "Start": "Startpunkt" }` in `de.json`. The docs use `NgModule` with `HttpClientModule`. In a standalone app, provide the equivalent in `bootstrapApplication`.

### Column Spanning

Set `args.colSpan` in the `queryCellInfo` event to merge a cell with the next ones. The merged cell covers `colSpan` columns, starting at the current column. Set `gridLines="Both"` to make the merge visible.

```typescript
import { Component } from '@angular/core';
import { Column, GridModule, QueryCellInfoEventArgs } from '@syncfusion/ej2-angular-grids';
import { columnSpanData } from './datasource';

@Component({
  imports: [GridModule],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]='data' height='auto' width='auto' gridLines='Both' [allowTextWrap]='true'
                       (queryCellInfo)='queryCellInfo($event)'>
    <e-columns>
      <e-column field='EmployeeID' headerText='Employee ID' width='150' textAlign="Right" isPrimaryKey=true></e-column>
      <e-column field='EmployeeName' headerText='Employee Name' width='200'></e-column>
      <e-column field='9:00' headerText='9:00 AM' width='120'></e-column>
      <e-column field='9:30' headerText='9:30 AM' width='120'></e-column>
      <e-column field='10:00' headerText='10:00 AM' width='120'></e-column>
      <e-column field='10:30' headerText='10:30 AM' width='120'></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent {
  public data: object[] = columnSpanData;

  queryCellInfo(args: QueryCellInfoEventArgs): void {
    const field = (args.column as Column).field;
    if ((args.data as any).EmployeeID === 10001 && field === '9:00') {
      args.colSpan = 2; // 9:00 and 9:30 become one cell
    }
    if ((args.colSpan as number) > 1) {
      (args.cell as HTMLElement).style.border = '1px solid red'; // optional border color
    }
  }
}
```

The event fires before the cell is appended, so you can also style the spanned cell there.

#### enableColumnSpan

Set `[enableColumnSpan]="true"` on the grid to merge adjacent cells that hold the same value, with no event code. Set `[enableColumnSpan]="false"` on a column to exclude it.

```html
<ejs-grid [dataSource]="shiftPlanData" gridLines="Both" [allowSorting]="true" [enableColumnSpan]="true"
          [allowTextWrap]="true" [textWrapSettings]="{ wrapMode: 'Content' }" height="315" width="auto">
  <e-columns>
    <e-column field="Name" headerText="Doctor Name" width="170" textAlign="Center" freeze="Left"></e-column>
    <e-column field="Time9AM" headerText="9:00 AM" width="120" textAlign="Center" [allowSorting]="false"></e-column>
    <e-column field="Time10AM" headerText="10:00 AM" width="120" textAlign="Center" [allowSorting]="false"></e-column>
  </e-columns>
</ejs-grid>
```

This example needs `FreezeService` and `SortService` in `providers`.

#### Limitations

- `queryCellInfo` spanning: not supported with virtual scrolling, infinite scrolling, grouping or autofill. `updateCell` does not support it.
- `enableColumnSpan`: not supported with virtualization, infinite scrolling, lazy load grouping, row drag and drop, column virtualization, detail template, editing, export, foreign key or hierarchy grid.

### Not Covered by the Source Pages

This section does not describe `clipMode`, `valueAccessor` or `disableHtmlEncode`. `headerValueAccessor` is covered above.

## Foreign Key Column

### Foreign key overview

A foreign key column shows related data from a second data source. The grid reads the key in the main row, finds the matching record in the foreign data source, and renders a chosen field of that record. Users see names, not numeric keys.

Three column properties control the lookup:

| Property | Purpose |
|----------|---------|
| `dataSource` | The foreign data source (array or `DataManager`). |
| `foreignKeyField` | The field in the foreign data source that matches the key in the grid. Defaults to `field`. |
| `foreignKeyValue` | The field in the foreign data source to display. |


### Enable the Foreign Key Column

**Step 1: Inject `ForeignKeyService`.**

Add the service to the `providers` array of the component (standalone) or module.

```typescript
import { ForeignKeyService } from '@syncfusion/ej2-angular-grids';

@NgModule({
  providers: [ForeignKeyService]
})
export class AppModule { }
```

**Step 2: Define the column.**

```html
<e-column field='EmployeeID' headerText='Employee ID'
          foreignKeyValue='FirstName' foreignKeyField='EmployeeID'
          [dataSource]='employeesData'></e-column>
```

`foreignKeyField` names the matching field in the foreign data source. `foreignKeyValue` names the field to display.


### Bind Local Data

In this example:
- The main data (orders) holds `EmployeeID` values such as 1, 2, 3.
- The foreign data (employees) holds `EmployeeID` and `FirstName`.
- The grid shows the first name instead of the ID. An order with `EmployeeID: 1` shows the matching employee name, for example "Nancy".

If `foreignKeyField` is not set, the column uses `field`.

**app.component.ts**

```typescript
import { data, employeeData } from './datasource';
import { Component, OnInit } from '@angular/core';
import { ForeignKeyService, GridModule } from '@syncfusion/ej2-angular-grids';

@Component({
  imports: [GridModule],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid #grid [dataSource]='data' [height]='315'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=100></e-column>
      <e-column field='EmployeeID' headerText='Employee Name' width=120
                foreignKeyValue='FirstName' [dataSource]='employeeData'></e-column>
      <e-column field='Freight' headerText='Freight' textAlign='Right' width=80></e-column>
      <e-column field='ShipCity' headerText='Ship City' width=130></e-column>
    </e-columns>
  </ejs-grid>`,
  providers: [ForeignKeyService]
})
export class AppComponent implements OnInit {
  public data?: object[];
  public employeeData?: object[];

  ngOnInit(): void {
    this.data = data;
    this.employeeData = employeeData;
  }
}
```

**main.ts**

```typescript
import { bootstrapApplication } from '@angular/platform-browser';
import { AppComponent } from './app.component';
import 'zone.js';
bootstrapApplication(AppComponent).catch((err) => console.error(err));
```

The later examples use the same `main.ts`.


### Bind Remote Data

Assign a `DataManager` instance to the column `dataSource` and set the endpoint in its `url`. The grid then fetches the foreign data from the service. This example uses `ODataV4Adaptor`.

```typescript
import { Component, OnInit } from '@angular/core';
import { ForeignKeyService, GridModule } from '@syncfusion/ej2-angular-grids';
import { DataManager, ODataV4Adaptor } from '@syncfusion/ej2-data';

@Component({
  imports: [GridModule],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid #grid [dataSource]='data' [height]='315'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=100></e-column>
      <e-column field='EmployeeID' headerText='Employee Name' width=120
                foreignKeyValue='FirstName' foreignKeyField='EmployeeID'
                [dataSource]='employeeData'></e-column>
      <e-column field='Freight' headerText='Freight' textAlign='Right' width=80></e-column>
      <e-column field='ShipCity' headerText='Ship City' width=130></e-column>
    </e-columns>
  </ejs-grid>`,
  providers: [ForeignKeyService]
})
export class AppComponent implements OnInit {
  public data?: DataManager;
  public employeeData?: DataManager;

  ngOnInit(): void {
    this.data = new DataManager({
      url: 'https://services.odata.org/V4/Northwind/Northwind.svc/Orders/',
      adaptor: new ODataV4Adaptor(),
      crossDomain: true,
    });
    this.employeeData = new DataManager({
      url: 'https://services.odata.org/V4/Northwind/Northwind.svc/Employees/',
      adaptor: new ODataV4Adaptor(),
      crossDomain: true,
    });
  }
}
```

With remote data, the grid sorts and groups by `foreignKeyField`, not `foreignKeyValue`. If `foreignKeyField` is not set, it uses `field`.


### Edit Template in a Foreign Key Column

The grid renders a DropDownList to edit a foreign key column. To use another component, set the column `edit` property. It takes an object with four callbacks:

| Callback | Role |
|----------|------|
| `create` | Creates the input element when editing starts. |
| `write` | Initializes the component with the current value. |
| `read` | Returns the selected value when editing ends. |
| `destroy` | Destroys the component when editing ends. |

This example renders an AutoComplete for `EmployeeID`. The `read` callback converts the selected name back to the employee ID, so the data source stores the key and not the name.

```typescript
import { data, employeeData } from './datasource';
import { Component, OnInit } from '@angular/core';
import { AutoComplete } from '@syncfusion/ej2-angular-dropdowns';
import { Column, EditService, EditSettingsModel, ForeignKeyService, GridModule, IEditCell, ToolbarService } from '@syncfusion/ej2-angular-grids';
import { createElement } from '@syncfusion/ej2-base';
import { DataManager, Query } from '@syncfusion/ej2-data';

@Component({
  imports: [GridModule],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid #grid [dataSource]='data' [height]='270' [editSettings]='editoption' [toolbar]='toolbar'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' isPrimaryKey='true' textAlign='Right' width=100></e-column>
      <e-column field='EmployeeID' headerText='Employee Name' width=120
                foreignKeyValue='FirstName' [dataSource]='employeeData' [edit]='edit'></e-column>
      <e-column field='Freight' headerText='Freight' textAlign='Right' width=80></e-column>
      <e-column field='ShipCity' headerText='Ship City' width=130></e-column>
    </e-columns>
  </ejs-grid>`,
  providers: [ForeignKeyService, EditService, ToolbarService]
})
export class AppComponent implements OnInit {
  public data?: object[];
  public employeeData?: ForeignKeyDataType[];
  public editoption: EditSettingsModel = { allowEditing: true };
  public autoComplete?: AutoComplete;
  toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];

  public edit: IEditCell = {
    create: () => { // Create the input element.
      return createElement('input');
    },
    read: () => { // Return the edited value to the data source.
      const EmployeeID = 'EmployeeID';
      const acValue = (this.autoComplete as AutoComplete).value as string | number | boolean | Date | null | undefined;
      const value = new DataManager(this.employeeData as ForeignKeyDataType[])
        .executeLocal(new Query().where('FirstName', 'equal', acValue));
      return value.length ? (value[0] as ForeignKeyDataType)[EmployeeID] : null; // Convert the display value to the key.
    },
    destroy: () => { // Destroy the custom component.
      (this.autoComplete as AutoComplete).destroy();
    },
    write: (args: {
      rowData: object, column: Column, foreignKeyData: ForeignKeyDataType[],
      element: HTMLTableCellElement
    }) => {
      this.autoComplete = new AutoComplete({
        dataSource: this.employeeData as unknown as { [key: string]: Object }[],
        fields: { value: args.column.foreignKeyValue },
        value: args.foreignKeyData[0].FirstName
      });
      this.autoComplete.appendTo(args.element as HTMLTableCellElement);
    }
  };

  ngOnInit(): void {
    this.data = data;
    this.employeeData = employeeData as ForeignKeyDataType[];
  }
}

interface ForeignKeyDataType {
  EmployeeID: number,
  FirstName: string,
  LastName: string
}
```


### Customize the Filter UI

By default, a foreign key column filters with an AutoComplete. Set the column `filter` property to replace it. Its `ui` object needs three callbacks:

| Callback | Role |
|----------|------|
| `ui.create` | Creates the filter input element. |
| `ui.write` | Initializes the component with the current filter value. |
| `ui.read` | Reads the value and applies the filter. |

This example uses a DropDownList that shows `FirstName` as text and `EmployeeID` as value.

```typescript
import { data, fEmployeeData } from './datasource';
import { Component, OnInit, ViewChild } from '@angular/core';
import { DropDownList } from '@syncfusion/ej2-angular-dropdowns';
import { FilterService, FilterSettingsModel, ForeignKeyService, GridComponent, GridModule, IFilter, IFilterCreate, IFilterRead, IFilterWrite } from '@syncfusion/ej2-angular-grids';
import { createElement } from '@syncfusion/ej2-base';
import { DataManager } from '@syncfusion/ej2-data';

@Component({
  imports: [GridModule],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid #grid [dataSource]='data' [height]='315' [allowFiltering]='true'
                       [filterSettings]='filteroption'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=100></e-column>
      <e-column field='EmployeeID' headerText='Employee Name' width=120
                foreignKeyValue='FirstName' [dataSource]='employeeData' [filter]='filter'></e-column>
      <e-column field='Freight' headerText='Freight' textAlign='Right' width=80></e-column>
      <e-column field='ShipCity' headerText='Ship City' width=130></e-column>
    </e-columns>
  </ejs-grid>`,
  providers: [ForeignKeyService, FilterService]
})
export class AppComponent implements OnInit {
  public data?: object[];
  @ViewChild('grid')
  public grid?: GridComponent;
  public employeeData?: object[];
  public dropInstance?: DropDownList;
  public filteroption: FilterSettingsModel = { type: 'Menu' };

  public filter: IFilter = {
    ui: {
      create: (args: IFilterCreate): void => {
        const flValInput: HTMLElement = createElement('input', { className: 'flm-input' });
        if (!args.target) { return; }
        args.target.appendChild(flValInput);
        this.dropInstance = new DropDownList({
          dataSource: new DataManager(fEmployeeData),
          fields: { text: 'FirstName', value: 'EmployeeID' },
          placeholder: 'Select a value',
          popupHeight: '200px'
        });
        this.dropInstance.appendTo(flValInput);
      },
      write: (args: IFilterWrite): void => {
        (this.dropInstance as DropDownList).text = args.filteredValue as string || '';
      },
      read: (args: IFilterRead): void => {
        if (!args.column || !args.column.field) { return; }
        const field: string = args.column.field as string;
        const operator: string = args.operator ?? 'equal';
        const value: string = (this.dropInstance as DropDownList).text ?? '';
        (this.grid as GridComponent).filterByColumn(field, operator, value);
      }
    }
  };

  ngOnInit(): void {
    this.data = data;
    this.employeeData = fEmployeeData;
  }
}
```


### Filter Bar Template

Use `filterBarTemplate` to put a custom component in the filter bar row.

- **Filter bar:** an input below each column header.
- **Filter menu:** a popup with advanced options.

In this example, the filter bar holds a DropDownList. Choosing a name filters the column. Choosing "All" clears the filter.

```typescript
import { data, fEmployeeData } from './datasource';
import { Component, OnInit, ViewChild } from '@angular/core';
import { ChangeEventArgs, DropDownList } from '@syncfusion/ej2-angular-dropdowns';
import { FilterService, ForeignKeyService, GridComponent, GridModule, IFilterCreate, IFilterUI, IFilterWrite } from '@syncfusion/ej2-angular-grids';
import { createElement } from '@syncfusion/ej2-base';
import { DataManager } from '@syncfusion/ej2-data';

@Component({
  imports: [GridModule],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid #grid [dataSource]='data' [height]='260' [allowFiltering]='true'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=100></e-column>
      <e-column field='EmployeeID' headerText='Employee Name' width=120
                foreignKeyValue='FirstName' [dataSource]='employeeData' [filterBarTemplate]='filter'></e-column>
      <e-column field='ShipCity' headerText='Ship City' width=130></e-column>
    </e-columns>
  </ejs-grid>`,
  providers: [ForeignKeyService, FilterService]
})
export class AppComponent implements OnInit {
  public data?: object[];
  @ViewChild('grid')
  public grid?: GridComponent;
  public employeeData?: object[];

  public filter: IFilterUI = {
    create: (args: IFilterCreate): HTMLElement => {
      return createElement('input', { className: 'flm-input' });
    },
    write: (args: IFilterWrite): void => {
      fEmployeeData.splice(0, 0, { FirstName: 'All' }); // Entry used to clear the filter.
      const dropInstance: DropDownList = new DropDownList({
        dataSource: new DataManager(fEmployeeData),
        fields: { text: 'FirstName' },
        placeholder: 'Select a value',
        popupHeight: '200px',
        index: 0,
        change: (e: ChangeEventArgs) => {
          if (e.value !== 'All' && e.value != null) {
            const filterValue: string = String(e.value);
            (this.grid as GridComponent).filterByColumn('EmployeeID', 'equal', filterValue);
          } else {
            (this.grid as GridComponent).removeFilteredColsByField('EmployeeID');
          }
        }
      });
      dropInstance.appendTo((args as any).element as HTMLTableCellElement);
    }
  };

  ngOnInit(): void {
    this.data = data;
    this.employeeData = fEmployeeData;
  }
}
```


### Aggregation in a Foreign Key Column

Built-in aggregates (sum, average, count) do not work on foreign key columns, because the displayed values come from another source. Use a custom aggregate instead:

1. Define the foreign key column.
2. Write a custom aggregate function.
3. Set it in `customAggregate` on the aggregate column.

In this example, `customAggregateFn` calls `getForeignData` to get the related record for each row. It counts the rows where `FirstName` is "Margaret". The footer template shows the result through `data.Custom`.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ForeignKeyService, AggregateService, getForeignData, CustomSummaryType, AggregateColumnModel, GridComponent, GridModule, Column } from '@syncfusion/ej2-angular-grids';
import { data, employeeData } from './datasource';
import { getValue } from '@syncfusion/ej2-base';

@Component({
  imports: [GridModule],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid #grid [dataSource]='data' [height]='280'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=100></e-column>
      <e-column field='EmployeeID' headerText='Employee Name' width=120
                foreignKeyValue='FirstName' [dataSource]='employeeData'></e-column>
      <e-column field='Freight' headerText='Freight' textAlign='Right' width=80></e-column>
      <e-column field='ShipCity' headerText='Ship City' width=130></e-column>
    </e-columns>
    <e-aggregates>
      <e-aggregate>
        <e-columns>
          <e-column field="EmployeeID" type="Custom" [customAggregate]='customAggregateFn'>
            <ng-template #footerTemplate let-data>
              Count of Margaret: {{data.Custom}}
            </ng-template>
          </e-column>
        </e-columns>
      </e-aggregate>
    </e-aggregates>
  </ejs-grid>`,
  providers: [ForeignKeyService, AggregateService]
})
export class AppComponent implements OnInit {
  public data?: object[];
  @ViewChild('grid')
  public grid?: GridComponent;
  public employeeData?: object[];

  // Custom aggregate for the foreign key column.
  public customAggregateFn: CustomSummaryType = (customData: object, column: AggregateColumnModel) => {
    let count = 0;
    data.forEach((dObj) => {
      count = getValue('FirstName',
        getForeignData((this.grid as GridComponent).getColumnByField((column as Column).field), dObj)[0]) === 'Margaret'
        ? count + 1 : count;
    });
    return count;
  };

  ngOnInit(): void {
    this.data = data;
    this.employeeData = employeeData;
  }
}
```


### Foreign Key Value in a Column Template

The `template` property of a foreign key column accepts an HTML element or a function that returns one. Use it to add formatting, styling, or links around the value. The template receives the row data and the foreign key data.

```typescript
import { customerData, orderDetails } from './datasource';
import { CommonModule } from '@angular/common';
import { Component, OnInit } from '@angular/core';
import { ForeignKeyService, GridModule } from '@syncfusion/ej2-angular-grids';

@Component({
  standalone: true,
  imports: [CommonModule, GridModule],
  providers: [ForeignKeyService],
  selector: 'app-root',
  template: `
    <ejs-grid #grid id="Grid" [dataSource]="data" height="320px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="120" textAlign="Right"></e-column>
        <e-column field="CustomerID" headerText="Customer Name" width="150"
                  foreignKeyField="CustomerID" foreignKeyValue="ContactName" [dataSource]="customerData">
          <ng-template #template let-data let-foreignKeyData>
            <a href="javascript:void(0)" (click)="navToAccount(data.OrderID, $event)"></a>
          </ng-template>
        </e-column>
        <e-column field="Freight" headerText="Freight" width="100" textAlign="Right" format="C2"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="170"></e-column>
        <e-column field="ShipCountry" headerText="Ship Country" width="150"></e-column>
      </e-columns>
    </ejs-grid>`,
})
export class AppComponent implements OnInit {
  public data?: object[];
  public customerData?: object[];

  public ngOnInit(): void {
    this.data = orderDetails;
    this.customerData = customerData;
  }

  public navToAccount(Id: string, e: Event): void {
    window.history.pushState('', 'changed', `../Account/AccountDetail.cshtml?custid=0&accountId=${Id}`);
  }
}
```


### Multiple Foreign Key Columns

A grid can hold several foreign key columns, each with its own data source, and they work with editing. Here "Customer Name" shows `ContactName` from `customerData`, and "Ship City" shows `City` from `employeeData`.

```typescript
import { customerData, employeeData, orderDetails } from './datasource';
import { Component, OnInit } from '@angular/core';
import { EditService, EditSettingsModel, ForeignKeyService, GridModule, ToolbarService } from '@syncfusion/ej2-angular-grids';

@Component({
  imports: [GridModule],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid #grid [dataSource]='orderDetails' [height]='270' [editSettings]='editoption' [toolbar]='toolbar'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' isPrimaryKey='true' textAlign='Right' width=100></e-column>
      <e-column field='CustomerID' headerText='Customer Name' width=170
                foreignKeyValue='ContactName' [dataSource]='customerData'></e-column>
      <e-column field='Freight' headerText='Freight' editType='numericedit' textAlign='Right' width=130 format='C2'></e-column>
      <e-column field='EmployeeID' headerText='Ship City' width=150
                foreignKeyValue='City' [dataSource]='employeeData'></e-column>
      <e-column field='ShipCountry' headerText='Ship Country' width='150'></e-column>
    </e-columns>
  </ejs-grid>`,
  providers: [ForeignKeyService, EditService, ToolbarService]
})
export class AppComponent implements OnInit {
  public orderDetails?: object[];
  public customerData?: object[];
  public employeeData?: object[];
  public editoption: EditSettingsModel = { allowEditing: true, allowAdding: true, allowDeleting: true };
  toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];

  ngOnInit(): void {
    this.orderDetails = orderDetails;
    this.customerData = customerData;
    this.employeeData = employeeData;
  }
}
```


### Edit Template with Remote Data

This example uses an Angular front end and an ASP.NET Core back end. An AutoComplete edits the `EmployeeID` column. Both the grid data and the employee data load from the API.

**Step 1.** In Visual Studio, create an Angular and ASP.NET Core project named `EditTemplate`.

**Step 2.** Create a basic Angular Grid by following the Getting Started guide.

**Step 3.** Define the grid in `src/app.component.html`:

```html
<ejs-grid #grid [dataSource]='data' [height]='260' [editSettings]='editSettings' [toolbar]='toolbar' allowPaging="true">
  <e-columns>
    <e-column field='OrderID' headerText='Order ID' isPrimaryKey="true" textAlign='Right' width=100></e-column>
    <e-column field='EmployeeID' headerText='Employee Name' width=120 foreignKeyField='EmployeeID'
              foreignKeyValue='FirstName' [dataSource]='employeeData' [edit]='daParams'></e-column>
    <e-column field='Freight' headerText='Freight' editType="numericedit" format="C2" textAlign='Right' width=80></e-column>
    <e-column field='ShipCity' headerText='Ship City' width=130></e-column>
  </e-columns>
</ejs-grid>
```

**Step 4.** Import the theme in `styles.css`:

```css
@import "../node_modules/@syncfusion/ej2-material3-theme/styles/grid/index.css";
```

**Step 5.** Implement the component in `app.component.ts`. The `read` callback returns the employee ID of the selected item, and `write` fills the AutoComplete with the current name.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { GridComponent, EditSettingsModel, ToolbarItems, IEditCell } from '@syncfusion/ej2-angular-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';
import { AutoComplete } from '@syncfusion/ej2-dropdowns';

interface Employee {
  employeeID: number;
  firstName: string;
}

interface GridRowData {
  customerID?: string;
  employeeID?: number;
  firstName?: string;
}

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
})
export class AppComponent implements OnInit {
  @ViewChild('grid') public grid?: GridComponent;
  public autoCompleteInstance?: AutoComplete;
  public data?: DataManager;
  public employeeData?: DataManager;
  public editSettings?: EditSettingsModel;
  public toolbar?: ToolbarItems[];
  public daParams?: IEditCell;
  public inpuElement?: HTMLElement;

  ngOnInit(): void {
    this.editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Normal' };
    this.toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
    this.data = new DataManager({
      url: 'https://localhost:****/api/Grid',
      insertUrl: 'https://localhost:****/api/Grid/Insert',
      updateUrl: 'https://localhost:****/api/Grid/Update',
      removeUrl: 'https://localhost:****/api/Grid/Remove',
      adaptor: new UrlAdaptor(),
      crossDomain: true,
    }); // Replace **** with the server port.
    // employeeData is the foreign key data source.
    this.employeeData = new DataManager({
      url: 'https://localhost:****/api/grid/employees',
      adaptor: new UrlAdaptor(),
      crossDomain: true,
    }); // Replace **** with the server port.
    this.daParams = {
      create: this.createCustomerIDFunction,
      read: this.readCustomerIDFunction,
      destroy: this.destroyCustomerIDFunction,
      write: this.writeCustomerIDFunction
    };
  }

  public createCustomerIDFunction = (): HTMLElement => {
    this.inpuElement = document.createElement('input');
    return this.inpuElement;
  }

  public destroyCustomerIDFunction = (): void => {
    this.autoCompleteInstance?.destroy();
  }

  public readCustomerIDFunction = (): number => {
    return (this.autoCompleteInstance as any).itemData.employeeID;
  }

  public writeCustomerIDFunction = (args: { rowData: GridRowData; foreignKeyData?: Employee[] }): void => {
    const selectedValue =
      args.foreignKeyData && args.foreignKeyData.length > 0
        ? args.foreignKeyData[0]['firstName']
        : '';
    this.autoCompleteInstance = new AutoComplete({
      value: selectedValue,
      dataSource: this.employeeData,
      fields: { value: 'firstName' },
    });
    this.autoCompleteInstance?.appendTo(this.inpuElement);
  }
}
```

**Step 6.** Create `Controllers/GridController.cs`. It handles search, filter, sort, and paging, and serves the employees and CRUD endpoints.

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Syncfusion.EJ2.Base;
using EditTemplate.Server.Models;

namespace EditTemplate.Server.Controllers
{
    [ApiController]
    public class GridController : Controller
    {
        [HttpGet("employees")]
        public ActionResult<List<Employee>> GetEmployees()
        {
            return Employee.GetAllEmployees();
        }

        [HttpPost]
        [Route("api/[controller]")]
        public object Post([FromBody] DataManagerRequest DataManagerRequest)
        {
            // Retrieve data from the data source (for example, a database).
            IQueryable<OrdersDetails> DataSource = GetOrderData().AsQueryable();
            QueryableOperation queryableOperation = new QueryableOperation();
            // Searching.
            if (DataManagerRequest.Search != null && DataManagerRequest.Search.Count > 0)
            {
                DataSource = queryableOperation.PerformSearching(DataSource, DataManagerRequest.Search);
            }
            // Filtering.
            if (DataManagerRequest.Where != null && DataManagerRequest.Where.Count > 0)
            {
                DataSource = queryableOperation.PerformFiltering(DataSource, DataManagerRequest.Where, DataManagerRequest.Where[0].Condition);
            }
            // Sorting.
            if (DataManagerRequest.Sorted != null && DataManagerRequest.Sorted.Count > 0)
            {
                DataSource = queryableOperation.PerformSorting(DataSource, DataManagerRequest.Sorted);
            }
            // Total record count.
            int totalRecordsCount = DataSource.Count();
            // Paging.
            if (DataManagerRequest.Skip != 0)
            {
                DataSource = queryableOperation.PerformSkip(DataSource, DataManagerRequest.Skip);
            }
            if (DataManagerRequest.Take != 0)
            {
                DataSource = queryableOperation.PerformTake(DataSource, DataManagerRequest.Take);
            }
            return new { result = DataSource, count = totalRecordsCount };
        }

        [HttpPost]
        [Route("api/[controller]/employees")]
        public ActionResult<List<Employee>> employees()
        {
            return Employee.GetAllEmployees();
        }

        [HttpGet]
        [Route("api/[controller]")]
        public List<OrdersDetails> GetOrderData()
        {
            var data = OrdersDetails.GetAllRecords().ToList();
            return data;
        }

        [HttpPost]
        [Route("api/[controller]/Insert")]
        public void Insert([FromBody] CRUDModel<OrdersDetails> newRecord)
        {
            if (newRecord.value != null)
            {
                OrdersDetails.GetAllRecords().Insert(0, newRecord.value);
            }
        }

        // Updates an existing record.
        [HttpPost]
        [Route("api/[controller]/Update")]
        public void Update([FromBody] CRUDModel<OrdersDetails> Order)
        {
            var updatedOrder = Order.value;
            if (updatedOrder != null)
            {
                var data = OrdersDetails.GetAllRecords().FirstOrDefault(or => or.OrderID == updatedOrder.OrderID);
                if (data != null)
                {
                    data.OrderID = updatedOrder.OrderID;
                    data.CustomerID = updatedOrder.CustomerID;
                    data.ShipCity = updatedOrder.ShipCity;
                    data.ShipCountry = updatedOrder.ShipCountry;
                }
            }
        }

        public class CRUDModel<T> where T : class
        {
            public string? action { get; set; }
            public string? keyColumn { get; set; }
            public object? key { get; set; }
            public T? value { get; set; }
            public List<T>? added { get; set; }
            public List<T>? changed { get; set; }
            public List<T>? deleted { get; set; }
            public IDictionary<string, object>? @params { get; set; }
        }
    }
}
```

The grid sets `removeUrl` to `api/Grid/Remove`. Add a matching `Remove` action if the sample must delete rows.

**Step 7.** Create `Models/OrdersDetails.cs` with the order and employee models. The sample below keeps the structure and shortens the seed data. Add more employees as needed.

```csharp
namespace EditTemplate.Server.Models
{
    public class OrdersDetails
    {
        private static List<OrdersDetails> order = new List<OrdersDetails>();

        public OrdersDetails() { }

        public OrdersDetails(
            int OrderID, string CustomerId, int EmployeeId, double Freight, bool Verified,
            DateTime OrderDate, string ShipCity, string ShipName, string ShipCountry,
            DateTime ShippedDate, string ShipAddress)
        {
            this.OrderID = OrderID;
            this.CustomerID = CustomerId;
            this.EmployeeID = EmployeeId;
            this.Freight = Freight;
            this.ShipCity = ShipCity;
            this.Verified = Verified;
            this.OrderDate = OrderDate;
            this.ShipName = ShipName;
            this.ShipCountry = ShipCountry;
            this.ShippedDate = ShippedDate;
            this.ShipAddress = ShipAddress;
        }

        public static List<OrdersDetails> GetAllRecords()
        {
            if (order.Count == 0)
            {
                int code = 10000;
                List<Employee> employees = Employee.GetAllEmployees();
                int employeeCount = employees.Count;

                for (int i = 1; i < 10; i++)
                {
                    order.Add(new OrdersDetails(code++, "ALFKI", employees[(code + 0) % employeeCount].EmployeeID, 2.3 * i, false, new DateTime(1991, 05, 15), "Berlin", "Simons bistro", "Denmark", new DateTime(1996, 7, 16), "Kirchgasse 6"));
                    order.Add(new OrdersDetails(code++, "ANATR", employees[(code + 1) % employeeCount].EmployeeID, 3.3 * i, true, new DateTime(1990, 04, 04), "Madrid", "Queen Cozinha", "Brazil", new DateTime(1996, 9, 11), "Avda. Azteca 123"));
                    order.Add(new OrdersDetails(code++, "ANTON", employees[(code + 2) % employeeCount].EmployeeID, 4.3 * i, true, new DateTime(1957, 11, 30), "Cholchester", "Frankenversand", "Germany", new DateTime(1996, 10, 7), "Carrera 52 con Ave. Bolivar #65-98 Llano Largo"));
                    order.Add(new OrdersDetails(code++, "BLONP", employees[(code + 3) % employeeCount].EmployeeID, 5.3 * i, false, new DateTime(1930, 10, 22), "Marseille", "Ernst Handel", "Austria", new DateTime(1996, 12, 30), "Magazinweg 7"));
                    order.Add(new OrdersDetails(code++, "BOLID", employees[(code + 4) % employeeCount].EmployeeID, 6.3 * i, true, new DateTime(1953, 02, 18), "Tsawassen", "Hanari Carnes", "Switzerland", new DateTime(1997, 12, 3), "1029 - 12th Ave. S."));
                }
            }
            return order;
        }

        public int? OrderID { get; set; }
        public string? CustomerID { get; set; }
        public int? EmployeeID { get; set; }
        public double? Freight { get; set; }
        public string? ShipCity { get; set; }
        public bool? Verified { get; set; }
        public DateTime OrderDate { get; set; }
        public string? ShipName { get; set; }
        public string? ShipCountry { get; set; }
        public DateTime ShippedDate { get; set; }
        public string? ShipAddress { get; set; }
    }

    public class Employee
    {
        public int EmployeeID { get; set; }
        public string? FirstName { get; set; }
        public string? LastName { get; set; }
        public string? Department { get; set; }
        public string? Email { get; set; }
        public string? PhoneNumber { get; set; }

        public static List<Employee> GetAllEmployees()
        {
            return new List<Employee>
            {
                new Employee { EmployeeID = 1, FirstName = "John", LastName = "Doe", Department = "Sales", Email = "john@example.com", PhoneNumber = "123-456-7890" },
                new Employee { EmployeeID = 2, FirstName = "David", LastName = "Smith", Department = "Marketing", Email = "david@example.com", PhoneNumber = "987-654-3210" },
                new Employee { EmployeeID = 3, FirstName = "Maria", LastName = "Gonzalez", Department = "HR", Email = "maria@example.com", PhoneNumber = "456-789-0123" },
                new Employee { EmployeeID = 4, FirstName = "Sophia", LastName = "Brown", Department = "Finance", Email = "sophia@example.com", PhoneNumber = "321-654-0987" },
                new Employee { EmployeeID = 5, FirstName = "James", LastName = "Wilson", Department = "IT", Email = "james@example.com", PhoneNumber = "654-321-7654" }
            };
        }
    }
}
```

**Step 8.** Enable CORS in `Program.cs` so the Angular app can call the API:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddCors(options =>
{
    options.AddDefaultPolicy(builder =>
    {
        builder.AllowAnyOrigin().AllowAnyMethod().AllowAnyHeader();
    });
});

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
var app = builder.Build();
app.UseCors();
app.UseDefaultFiles();
app.UseStaticFiles();
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}
app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();
app.MapFallbackToFile("/index.html");
app.Run();
```


### Limitations and Notes

- If `foreignKeyField` is not set, the column uses `field`.
- With remote data, sorting and grouping use `foreignKeyField`, not `foreignKeyValue`.
- Built-in aggregates do not apply to foreign key columns. Use `customAggregate`.
- Always provide `ForeignKeyService`. Add `EditService`, `FilterService`, `AggregateService`, or `ToolbarService` for the matching feature.


## Troubleshooting

| Problem | Cause and fix |
|---------|---------------|
| Menu has no Sort, Group or Filter items. | The grid feature (`allowSorting`, `allowGrouping`, `allowFiltering`) or its service is missing. |
| No menu icon on a column. | That column has `showColumnMenu` set to `false`. |
| Custom column menu item does nothing. | The `id` in `columnMenuClick` does not match the item `id`. |
| The column shows raw IDs. | `ForeignKeyService` is not in `providers`, or `foreignKeyValue` does not match a field in the foreign data. Check both. |
| The column is empty. | `foreignKeyField` does not match the key in the foreign data. Align the field names. |
| Edited value saves a name, not an ID. | A custom `edit.read` returns the display text. Return the key field instead. |
| Remote sort or group order looks wrong. | The grid sorts by `foreignKeyField`. Sort by the key or adjust the server query. |
| Footer aggregate is blank. | Set `type="Custom"` and `customAggregate`, and read the result from `data.Custom`. |
