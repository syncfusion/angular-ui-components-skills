# Sorting

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Single Column Sorting](#single-column-sorting)
- [Multi-Column Sorting](#multi-column-sorting)
- [Custom Sort](#custom-sort)
- [Sort Events](#sort-events)
- [Prevent Sorting and Sort Order](#prevent-sorting-and-sort-order)
- [Custom Sort Comparer](#custom-sort-comparer)
- [Nulls Always at Bottom](#nulls-always-at-bottom)
- [Touch Interaction](#touch-interaction)
- [Foreign Key Column Sorting](#foreign-key-column-sorting)
- [Culture-Based Sorting](#culture-based-sorting)
- [Custom Sort Icon](#custom-sort-icon)
- [Sort Columns Externally](#sort-columns-externally)

## When to Use This Skill

Use this skill when you need to:
- **Sort grid data** — Reorder rows based on column values
- **Single column sort** — Sort by clicking column header
- **Multi-column sort** — Sort by multiple columns at once
- **Custom sort logic** — Implement custom comparison functions
- **Programmatic sorting** — Apply sorting via code/API
- **Sort events** — Hook into sort start/complete events
- **Ascending/descending** — Control sort direction
- **Allow/disallow sorts** — Enable sorting on specific columns

## Overview

Sorting reorders grid rows based on column values. Users can sort by clicking column headers, or you can apply sorting programmatically.

## Single Column Sorting

Inject `SortService` in the component `providers` array. Without it, sorting does not work. Each header click toggles the order. Add `[allowMultiSorting]="true"` to the grid for Ctrl+click multi-column sorting. The `sortSettings.columns` property sets the initial sort and overrides user sorting at load.

Enable sorting with clickable headers:

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-sort-grid',
  template: `
    <ejs-grid [dataSource]="data" [allowSorting]="true">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150" 
                  [allowSorting]="true"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
        <e-column field="OrderDate" headerText="Order Date" type="date" format="yMd" width="130"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class SortGridComponent {
  data = [
    { OrderID: 10250, CustomerName: 'HANAR', Freight: 65.83, OrderDate: new Date(1996, 7, 16) },
    { OrderID: 10248, CustomerName: 'VINET', Freight: 32.38, OrderDate: new Date(1996, 6, 4) },
    { OrderID: 10249, CustomerName: 'TOMSP', Freight: 11.61, OrderDate: new Date(1996, 6, 5) }
  ];
}
```

## Multi-Column Sorting

Sort by multiple columns simultaneously:

```typescript
import { Component } from '@angular/core';
import { SortSettingsModel } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-multisort-grid',
  template: `
    <p style="padding: 10px; color: #666;">Tip: Hold Ctrl and click columns to sort by multiple columns. Hold Shift and click a header to clear that column's sort.</p>
    <ejs-grid [dataSource]="data" 
              [allowSorting]="true"
              [sortSettings]="sortSettings">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class MultiSortGridComponent {
  sortSettings: SortSettingsModel = {
    columns: [
      { field: 'ShipCity', direction: 'Ascending' },
      { field: 'CustomerName', direction: 'Ascending' }
    ]
  };

  data = [
    { OrderID: 10248, CustomerName: 'VINET', ShipCity: 'Reims', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', ShipCity: 'München', Freight: 11.61 },
    { OrderID: 10250, CustomerName: 'HANAR', ShipCity: 'Rio de Janeiro', Freight: 65.83 },
    { OrderID: 10251, CustomerName: 'VICTE', ShipCity: 'Rio de Janeiro', Freight: 41.34 }
  ];
}
```

## Custom Sort

Apply custom sort order for specific scenarios:

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent } from '@syncfusion/ej2-angular-grids';
import { DataManager, Predicate } from '@syncfusion/ej2-data';

@Component({
  selector: 'app-custom-sort-grid',
  template: `
    <button (click)="sortByFreight()">Sort by Freight (Descending)</button>
    <button (click)="sortByCustom()">Custom Sort (City, then Name)</button>
    <button (click)="clearSort()">Clear Sort</button>
    
    <ejs-grid #grid [dataSource]="data" [allowSorting]="true">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class CustomSortGridComponent {
  @ViewChild('grid') grid!: GridComponent;

  data = [
    { OrderID: 10248, CustomerName: 'VINET', ShipCity: 'Reims', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', ShipCity: 'München', Freight: 11.61 },
    { OrderID: 10250, CustomerName: 'HANAR', ShipCity: 'Rio de Janeiro', Freight: 65.83 }
  ];

  sortByFreight() {
    this.grid.sortByColumn('Freight', 'Descending', true);
  }

  sortByCustom() {
    this.grid.sortByColumn('ShipCity', 'Ascending', true);
    this.grid.sortByColumn('CustomerName', 'Ascending', false);
  }

  clearSort() {
    this.grid.clearSorting();
  }
}
```

## Sort Events

Handle sort operations with events:

```typescript
import { Component } from '@angular/core';
import { SortEventArgs } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-sort-events-grid',
  template: `
    <div style="padding: 10px; background-color: #f0f0f0;">
      <p>Last Sort: {{ lastSort }}</p>
    </div>
    <ejs-grid [dataSource]="data" 
              [allowSorting]="true"
              (actionComplete)="onSortComplete($event)">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class SortEventsGridComponent {
  lastSort = 'None';

  data = [
    { OrderID: 10248, CustomerName: 'VINET' },
    { OrderID: 10250, CustomerName: 'HANAR' },
    { OrderID: 10249, CustomerName: 'TOMSP' }
  ];

  onSortComplete(args: SortEventArgs) {
    console.log('Sort complete:', args);
    this.lastSort = `Column: ${args.columnName}, Direction: ${args.direction}`;
  }
}
```

## Prevent Sorting and Sort Order

Set `[allowSorting]="false"` on a column to exclude it. The default cycle is ascending, descending, then none (third click clears the sort).

```typescript
import { Component } from '@angular/core';
import { GridModule, SortService } from '@syncfusion/ej2-angular-grids';

@Component({
  imports: [GridModule],
  providers: [SortService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]="data" [allowSorting]="true" height="315px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="90"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="100" [allowSorting]="false"></e-column>
      <e-column field="ShipCity" headerText="Ship City" width="100"></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent {
  public data = [
    { OrderID: 10248, CustomerID: 'VINET', ShipCity: 'Reims' },
    { OrderID: 10249, CustomerID: 'TOMSP', ShipCity: 'Münster' }
  ];
}
```

## Custom Sort Comparer

Define `sortComparer` on a column to replace the default comparison. It works like the `Array.sort` comparer: return a negative number, 0, or a positive number.

```typescript
import { Component } from '@angular/core';
import { GridModule, SortService } from '@syncfusion/ej2-angular-grids';

@Component({
  imports: [GridModule],
  providers: [SortService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]="data" [allowSorting]="true" height="315px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="90"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="100" [sortComparer]="sortComparer"></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent {
  public data = [
    { OrderID: 10248, CustomerID: 'VINET' },
    { OrderID: 10249, CustomerID: 'TOMSP' }
  ];
  public sortComparer = (reference: string, comparer: string): number =>
    reference < comparer ? -1 : reference > comparer ? 1 : 0;
}
```

## Nulls Always at Bottom

By default, nulls appear at the top in descending order and at the bottom in ascending order. To keep them at the bottom in both directions, capture the direction in `actionBegin` and use it inside `sortComparer`.

```typescript
import { Component } from '@angular/core';
import { GridModule, SortEventArgs, SortService } from '@syncfusion/ej2-angular-grids';

let action: string;

@Component({
  imports: [GridModule],
  providers: [SortService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]="data" [allowSorting]="true" (actionBegin)="actionBegin($event)" height="300px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
      <e-column field="OrderDate" headerText="Order Date" format="yMd" [sortComparer]="sortComparer" width="120"></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent {
  public data = [
    { OrderID: 1, OrderDate: new Date(1996, 6, 4) },
    { OrderID: 2, OrderDate: null },
    { OrderID: 3, OrderDate: new Date(1996, 6, 5) }
  ];
  actionBegin(args: SortEventArgs) {
    if (args.requestType === 'sorting') {
      action = (args as any).direction;
    }
  }
  sortComparer(reference: any, comparer: any) {
    const asc = action === 'Ascending';
    if (reference === null) { return asc ? 1 : -1; }
    if (comparer === null) { return asc ? -1 : 1; }
    return reference - comparer;
  }
}
```

## Touch Interaction

On touch devices, tapping a header sorts the column and shows a popup. Tap the popup, then tap other headers to add them to a multi-column sort. Both `allowSorting` and `allowMultiSorting` must be `true` for the popup to appear.

## Foreign Key Column Sorting

Set `foreignKeyField`, `foreignKeyValue`, and the column `dataSource`, and provide `ForeignKeyService`.

- Local data: the grid sorts by the displayed `foreignKeyValue` text.
- Remote data: the grid sends the `foreignKeyField` name in the request (for OData, `$orderby=EmployeeID`). The server must sort by the foreign text and return the rows.

```typescript
import { Component } from '@angular/core';
import { ForeignKeyService, GridModule, SortService } from '@syncfusion/ej2-angular-grids';

@Component({
  imports: [GridModule],
  providers: [SortService, ForeignKeyService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]="data" [allowSorting]="true" height="315px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="90"></e-column>
      <e-column field="CustomerID" headerText="Customer" foreignKeyValue="ContactName"
                foreignKeyField="CustomerID" [dataSource]="customerData" width="100"></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent {
  public data = [{ OrderID: 10248, CustomerID: 'VINET' }, { OrderID: 10249, CustomerID: 'TOMSP' }];
  public customerData = [
    { CustomerID: 'VINET', ContactName: 'Paul Henriot' },
    { CustomerID: 'TOMSP', ContactName: 'Karin Josephs' }
  ];
}
```

## Culture-Based Sorting

Set the grid `locale` (for example `'ar'`), load the CLDR data with `loadCldr`, and call `setCulture`. Then give each column a `sortComparer` that accepts `(reference, comparer, sortOrder)` and use `Intl.Collator` for strings. Numbers and dates compare by value. Note the comparer reverses the result for `'Ascending'` in the official sample, so test both directions.

```typescript
public sortComparer = (reference: any, comparer: any, sortOrder: 'Ascending' | 'Descending') => {
  if (typeof reference === 'number' && typeof comparer === 'number') {
    return sortOrder === 'Ascending' ? comparer - reference : reference - comparer;
  }
  const result = new Intl.Collator(undefined, { sensitivity: 'variant', usage: 'sort' })
    .compare(String(reference), String(comparer));
  return sortOrder === 'Ascending' ? -result : result;
};
```

In `ngOnInit`, call `setCulture('ar')`, `setCurrencyCode('QAR')`, and `loadCldr(...)` from `@syncfusion/ej2-base` with the ca-gregorian, currencies, numbers, numberingSystems, and timeZoneNames JSON files. Bind `locale="ar"` on `<ejs-grid>`.

## Custom Sort Icon

Override the default icon classes in global CSS (or with `ViewEncapsulation.None`):

```css
.e-grid .e-icon-ascending::before { content: '\e306'; }
.e-grid .e-icon-descending::before { content: '\e304'; }
```

## Sort Columns Externally

The grid methods are `sortColumn(columnName, direction, isMultiSort)`, `removeSortColumn(columnName)`, and `clearSorting()`. Pass `true` as the third argument to keep existing sorts.

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent, GridModule, SortService } from '@syncfusion/ej2-angular-grids';

@Component({
  imports: [GridModule],
  providers: [SortService],
  standalone: true,
  selector: 'app-root',
  template: `
    <button (click)="add()">Add sort on Freight</button>
    <button (click)="remove()">Remove ShipName sort</button>
    <button (click)="clear()">Clear sorting</button>
    <ejs-grid #grid [dataSource]="data" [allowSorting]="true" [sortSettings]="sortOptions" height="200px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="90"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="120"></e-column>
        <e-column field="Freight" headerText="Freight" format="C2" width="80"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') grid!: GridComponent;
  public sortOptions = { columns: [{ field: 'ShipName', direction: 'Ascending' }] };
  public data = [
    { OrderID: 1, ShipName: 'Vins', Freight: 32.38 },
    { OrderID: 2, ShipName: 'Toms', Freight: 11.61 }
  ];
  add() { this.grid.sortColumn('Freight', 'Descending', true); }
  remove() { this.grid.removeSortColumn('ShipName'); }
  clear() { this.grid.clearSorting(); }
}
```

Use `actionBegin` with `args.cancel = true` when `args.requestType === 'sorting'` to block a sort, and `actionComplete` to react after it.
