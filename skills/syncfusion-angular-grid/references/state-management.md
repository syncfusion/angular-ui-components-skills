# State Management

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Enable Persistence](#enable-persistence)
- [Persisted Settings](#persisted-settings)
- [Restore Initial Grid State](#restore-initial-grid-state)
- [Restore to Specific State Version](#restore-to-specific-state-version)
- [Restore to Previous State](#restore-to-previous-state)
- [Maintain Custom Query in Persistent State](#maintain-custom-query-in-persistent-state)
- [Observables Binding with State Persistence](#observables-binding-with-state-persistence)
- [Get or Set Local Storage Value](#get-or-set-local-storage-value)
- [Prevent Columns from Persisting](#prevent-columns-from-persisting)
- [Add to Persist](#add-to-persist)

## When to Use This Skill

Use this skill when you need to:
- Keep grid state across browser refreshes and navigation in the same session
- Reset a persisted grid to its initial state
- Save and restore named state versions
- Save and restore state with your own buttons
- Keep a custom query or observable binding working with persistence
- Exclude columns from persistence, or persist templates and header text

## Overview

Set `enablePersistence` to `true` and the grid saves its state in the browser `localStorage`. The state survives page reloads.

> **Security warning:** `localStorage` stores data unencrypted. Never persist passwords, tokens, personal data, payment data or other secrets in grid state. Persist UI state only, such as page number, sort order, column visibility and filters. Keep sensitive data in server-side session storage.

## Enable Persistence

```html
<ejs-grid [dataSource]="data" [enablePersistence]="true"></ejs-grid>
```

The storage key is the component name plus the component ID. A grid with ID `OrderDetails` is stored as `gridOrderDetails`. Give the grid a fixed `id`.

## Persisted Settings

| Setting | Persisted | Ignored |
|---------|-----------|---------|
| `pageSettings` | `currentPage`, `pageCount`, `pageSize`, `pageSizes`, `totalRecordsCount` | `template`, `enableQueryString` |
| `groupSettings` | `allowReordering`, `columns`, `disablePageWiseAggregates`, `enableLazyLoading`, `showDropArea`, `showGroupedColumn`, `showToggleButton`, `showUngroupButton` | `captionTemplate` |
| `columns` | `allowEditing`, `allowFiltering`, `allowGrouping`, `allowReordering`, `allowResizing`, `allowSearching`, `allowSorting`, `autoFit`, `disableHtmlEncode`, `enableGroupByFormat`, `field`, `foreignKeyField`, `index`, `showColumnMenu`, `showInColumnChooser`, `sortDirection`, `type`, `uid`, `visible`, `width` | `clipMode`, `commands`, `customAttributes`, `dataSource`, `defaultValue`, `displayAsCheckBox`, `edit` template, `editType`, `filter`, `filterBarTemplate`, `filterTemplate`, `foreignKeyValue`, `format`, `formatter`, `freeze`, `headerTemplate`, `headerText`, `headerTextAlign`, `headerValueAccessor`, `hideAtMedia`, `isFrozen`, `isIdentity`, `isPrimaryKey`, `lockColumn`, `maxWidth`, `minWidth`, `sortComparer`, `template`, `textAlign`, `validationRules`, `valueAccessor` |
| `sortSettings` | all | none |
| `filterSettings` | all | none |
| `searchSettings` | all | none |
| `selectedRowIndex` | only the last selected row index | none |

## Restore Initial Grid State

Two ways reset a grid even when persistence is on.

### Change the component ID

A new ID makes the grid a new instance with default settings.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { FilterService, GridComponent, GridModule, GroupService, PageService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, ButtonModule],
  providers: [GroupService, FilterService, PageService],
  template: `
    <button ejs-button id="restore" (click)="clickHandler()">Restore to initial state</button>
    <ejs-grid #grid [id]="gridId" [dataSource]="data" [enablePersistence]="true"
              [allowPaging]="true" [allowFiltering]="true" height="210px">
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
  @ViewChild('grid') public grid?: GridComponent;
  public gridId?: string = 'OrderDetails';

  ngOnInit(): void {
    this.data = []; // load your orders here
  }

  clickHandler() {
    this.gridId = 'OrderDetails' + Math.floor(Math.random() * 10);
    location.reload();
  }
}
```

### Clear local storage

Turn persistence off, clear the stored value, destroy the grid and reload.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { FilterService, GridComponent, GridModule, GroupService, PageService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, ButtonModule],
  providers: [GroupService, FilterService, PageService],
  template: `
    <button ejs-button id="restore" cssClass="e-primary" (click)="clickHandler()">Restore to initial state</button>
    <ejs-grid #grid id="OrderDetails" [dataSource]="data" [enablePersistence]="true"
              [allowPaging]="true" [allowFiltering]="true" height="210px">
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
  @ViewChild('grid') public grid?: GridComponent;

  ngOnInit(): void {
    this.data = []; // load your orders here
  }

  clickHandler() {
    const grid = this.grid as GridComponent;
    grid.enablePersistence = false;
    window.localStorage.setItem('gridOrderDetails', ''); // component name + component ID
    grid.destroy();
    location.reload();
  }
}
```

## Restore to Specific State Version

1. Import `enableVersionBasedPersistence` from `@syncfusion/ej2-base`.
2. Call `enableVersionBasedPersistence(true)`.
3. Set `enablePersistence` on the grid.
4. Set `ej2StatePersistenceVersion` to the version name.

The key becomes the storage key plus the version. If a state exists for the version, `setProperties` restores it. Otherwise `getPersistData` saves the current state under that version.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { FilterService, GridComponent, GridModule, GroupService, PageService, ReorderService, SortService } from '@syncfusion/ej2-angular-grids';
import { enableVersionBasedPersistence } from '@syncfusion/ej2-base';

enableVersionBasedPersistence(true);

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, ButtonModule],
  providers: [FilterService, PageService, GroupService, SortService, ReorderService],
  template: `
    <h4 id="message">{{ message }}</h4>
    @for (v of versions; track v) {
      <button ejs-button [id]="'restore' + v" (click)="clickHandler('v.' + v)">Version {{ v }}</button>
    }
    <ejs-grid #grid id="OrderDetails" [dataSource]="data" [enablePersistence]="true"
              [ej2StatePersistenceVersion]="gridversion" [allowPaging]="true" [allowFiltering]="true"
              [allowReordering]="true" [allowSorting]="true" [allowGrouping]="true" height="160px">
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
  @ViewChild('grid') public grid?: GridComponent;
  public message?: string;
  public gridversion?: string = 'v.0';
  public versions: number[] = [1, 2, 3];

  ngOnInit(): void {
    this.data = []; // load your orders here
  }

  clickHandler(version: string) {
    const grid = this.grid as GridComponent;
    grid.ej2StatePersistenceVersion = version;
    const persisted = window.localStorage.getItem('gridOrderDetails' + grid.ej2StatePersistenceVersion) as string;
    if (persisted) {
      grid.setProperties(JSON.parse(persisted));
      this.message = 'Grid state restored to ' + version;
    } else {
      window.localStorage.setItem('gridOrderDetails' + grid.ej2StatePersistenceVersion, grid.getPersistData());
    }
  }
}
```

## Restore to Previous State

Save the state with `getPersistData` and `localStorage.setItem`. Restore it with `getItem` and `setProperties`. The key is component name plus ID, here `gridOrders`.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { EditService, FilterService, GridComponent, GridModule, GroupService, PageService, SortService, ToolbarService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, ButtonModule],
  providers: [GroupService, ToolbarService, SortService, EditService, FilterService, PageService],
  template: `
    <button ejs-button cssClass="e-success" (click)="save()">Save</button>
    <button ejs-button cssClass="e-danger" (click)="restore()">Restore</button>
    <div id="message">{{ message }}</div>
    <ejs-grid #Orders id="Orders" [dataSource]="data" [allowPaging]="true" [allowSorting]="true"
              [allowFiltering]="true" [allowGrouping]="true" [editSettings]="editSettings"
              [groupSettings]="groupOptions" [filterSettings]="filterOptions" [toolbar]="toolbar"
              [pageSettings]="pageSettings" [enablePersistence]="true" height="200" (actionBegin)="actionBegin()">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="140" textAlign="Right" isPrimaryKey="true"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="140"></e-column>
        <e-column field="Freight" headerText="Freight" width="140" format="C2" textAlign="Right"></e-column>
        <e-column field="ShipCountry" headerText="Ship Country" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public groupOptions?: object;
  public pageSettings?: object;
  public editSettings?: object;
  public filterOptions?: object;
  public toolbar?: string[];
  @ViewChild('Orders') public grid?: GridComponent;
  public message?: string;

  ngOnInit(): void {
    this.data = []; // load your orders here
    this.groupOptions = { showGroupedColumn: false, columns: ['ShipCountry'] };
    this.filterOptions = { type: 'Menu' };
    this.pageSettings = { pageCount: 5 };
    this.editSettings = { allowEditing: true };
    this.toolbar = ['Edit', 'Update', 'Cancel'];
  }

  actionBegin() {
    this.message = '';
  }

  save() {
    const persistData = (this.grid as GridComponent).getPersistData();
    window.localStorage.setItem('gridOrders', persistData);
    this.message = 'Grid state saved.';
  }

  restore() {
    const value = window.localStorage.getItem('gridOrders') as string;
    const state = JSON.parse(value);
    if (state) {
      (this.grid as GridComponent).setProperties(state);
      this.message = 'Previous grid state restored.';
    } else {
      this.message = 'No saved state found.';
    }
  }
}
```

## Maintain Custom Query in Persistent State

The grid resets its query params on every load, so custom params are lost after a reload. Add them again in `actionBegin` with `query.addParams`.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { FilterService, GridComponent, GridModule, GroupService, PageService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [GroupService, FilterService, PageService],
  template: `
    <ejs-grid #Orders [dataSource]="data" [enablePersistence]="true" [allowPaging]="true"
              [allowFiltering]="true" height="210px" (actionBegin)="actionBegin()">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
        <e-column field="EmployeeID" headerText="Employee ID" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  @ViewChild('Orders') public grid?: GridComponent;

  ngOnInit(): void {
    this.data = []; // load your orders here
  }

  actionBegin() {
    (this.grid as GridComponent).query.addParams('dataSource', 'data');
  }
}
```

## Observables Binding with State Persistence

With an observable data source, persistence restores the grid settings but you must send the initial state to the service yourself. In the `created` event:

1. Get the query with `getDataModule().generateQuery()`.
2. Convert it with `getStateEventArgument` from `@syncfusion/ej2-grids`.
3. Pass the state to the service.

Later actions go through `dataStateChange` as usual.

```typescript
import { AsyncPipe } from '@angular/common';
import { Component, ViewChild } from '@angular/core';
import { DataStateChangeEventArgs, FilterService, GridComponent, GridModule, GroupService, PageService, SortService } from '@syncfusion/ej2-angular-grids';
import { getStateEventArgument } from '@syncfusion/ej2-grids';
import { Observable } from 'rxjs';
import { OrdersService } from './order.service';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, AsyncPipe],
  providers: [GroupService, SortService, FilterService, PageService],
  template: `
    <ejs-grid #persistGrid height="170" id="persistGrid" [dataSource]="data | async" [enablePersistence]="true"
              [allowPaging]="true" [pageSettings]="pageSettings" [allowSorting]="true" [sortSettings]="sortSettings"
              [allowFiltering]="true" [filterSettings]="filterSettings" [allowGrouping]="true"
              [groupSettings]="groupSettings" (created)="created()" (dataStateChange)="dataStateChange($event)">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  @ViewChild('persistGrid', { static: true }) grid!: GridComponent;
  public data: Observable<DataStateChangeEventArgs>;
  public pageSettings = { pageSize: 12, currentPage: 2 };
  public sortSettings = { columns: [{ field: 'OrderID', direction: 'Descending' }] };
  public filterSettings = {
    columns: [{ field: 'CustomerID', matchCase: false, operator: 'startswith', predicate: 'and', value: 'A' }]
  };
  public groupSettings = { columns: ['ShipCity'] };

  constructor(private service: OrdersService) {
    this.data = service;
  }

  public created(): void {
    const queries = this.grid.getDataModule().generateQuery(); // initial query from the grid
    const state = getStateEventArgument(queries);              // state object for the service
    this.service.execute(state);
  }

  public dataStateChange(state: DataStateChangeEventArgs): void {
    this.service.execute(state);
  }
}
```

The service extends `Subject<DataStateChangeEventArgs>`. `execute(state)` calls `getData(state)`, which builds an OData query and pushes `{ result, count }` to subscribers:

```typescript
import { Injectable } from '@angular/core';
import { DataStateChangeEventArgs, Sorts } from '@syncfusion/ej2-angular-grids';
import { Observable, Subject } from 'rxjs';
import { map } from 'rxjs/operators';

@Injectable({ providedIn: 'root' })
export class OrdersService extends Subject<DataStateChangeEventArgs> {
  private BASE_URL = 'https://services.odata.org/V4/Northwind/Northwind.svc/Orders';

  public execute(state: any): void {
    this.getData(state).subscribe((x) => super.next(x));
  }

  protected getData(state: DataStateChangeEventArgs): Observable<DataStateChangeEventArgs> {
    const pageQuery = `$skip=${state.skip}&$top=${state.take}`;
    let sortQuery = '';
    let filterQuery = '';
    if (state.sorted && state.sorted.length) {
      const orderby = (state.sorted as Sorts[])
        .map((obj) => {
          const direction = (obj.direction ?? 'Ascending').toLowerCase();
          return direction === 'descending' ? `${obj.name} desc` : obj.name;
        })
        .reverse()
        .join(',');
      sortQuery = `&$orderby=${orderby}`;
    }
    if (state.where) {
      filterQuery = `&$filter=` + state.where.map((obj) =>
        obj.predicates
          .map((p) => p.operator === 'equal'
            ? `${p.field} eq ${p.value}`
            : `${p.operator}(tolower(${p.field}),'${p.value}')`)
          .reverse()
          .join(' and '));
    }
    return this.fetchData(`${this.BASE_URL}?${pageQuery}${sortQuery}${filterQuery}&$count=true`).pipe(
      map((response: any) => ({ result: response['value'], count: response['@odata.count'] } as DataStateChangeEventArgs))
    );
  }

  private fetchData(url: string): Observable<any> {
    return new Observable((observer) => {
      fetch(url)
        .then((response) => {
          if (!response.ok) { throw new Error('Network response was not ok'); }
          return response.json();
        })
        .then((data) => { observer.next(data); observer.complete(); })
        .catch((error) => observer.error(error));
    });
  }
}
```

## Get or Set Local Storage Value

With persistence on, the grid model is in `window.localStorage` under component name plus ID.

```typescript
// get the grid model
const value = window.localStorage.getItem('gridOrders') as string;
const model: object = JSON.parse(value);

// set the grid model
window.localStorage.setItem('gridOrders', JSON.stringify(model));
```

## Prevent Columns from Persisting

Grouping, paging, filtering, sorting and columns persist by default. To skip some, override `addOnPersist` in `dataBound` and remove the key from the list. This example stops `columns` from persisting, so added or removed columns are not restored.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ButtonAllModule } from '@syncfusion/ej2-angular-buttons';
import { Column, FilterService, GridComponent, GridModule, GroupService, PageService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, ButtonAllModule],
  providers: [GroupService, FilterService, PageService],
  template: `
    <button ejs-button id="add" (click)="addColumn()">Add Columns</button>
    <button ejs-button id="remove" (click)="removeColumn()">Remove Columns</button>
    <ejs-grid #grid id="Orders" [dataSource]="data" [enablePersistence]="true" [allowPaging]="true"
              height="210px" (dataBound)="dataBound()">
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
  @ViewChild('grid') public grid?: GridComponent;

  ngOnInit(): void {
    this.data = []; // load your orders here
  }

  dataBound() {
    const cloned = (this.grid as any).addOnPersist;
    (this.grid as any).addOnPersist = function (key: any) {
      key = key.filter((item: string) => item !== 'columns');
      return cloned.call(this, key);
    };
  }

  addColumn() {
    const obj = { field: 'Freight', headerText: 'Freight', width: 120 };
    ((this.grid as GridComponent).columns as Column[]).push(obj as Column);
    (this.grid as GridComponent).refreshColumns();
  }

  removeColumn() {
    (this.grid as GridComponent).columns.pop();
    (this.grid as GridComponent).refreshColumns();
  }
}
```

## Add to Persist

### Add a new column to persisted columns

Push the column to `grid.columns`, then call `refreshColumns()`.

```typescript
addColumn() {
  const obj = { field: 'Freight', headerText: 'Freight', width: 120 };
  ((this.grid as GridComponent).columns as Column[]).push(obj as Column);
  (this.grid as GridComponent).refreshColumns();
}
```

Do not add new columns with `e-column` directives at initialization when you want them merged with the persisted list. The persisted list replaces them.

### Persist column template, header template and header text

Persistence ignores `template`, `headerText`, `headerTemplate`, `formatter` and `valueAccessor` because the application defines them. To keep them, read `getPersistData()`, copy those properties from `getColumns()` into the persisted columns, and store the result. On restore, call `setProperties` with it.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ButtonAllModule } from '@syncfusion/ej2-angular-buttons';
import { Column, FilterService, GridComponent, GridModule, GroupService, PageService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, ButtonAllModule],
  providers: [GroupService, FilterService, PageService],
  template: `
    <div id="message">{{ message }}</div>
    <button ejs-button id="save" (click)="save()">Save column settings</button>
    <button ejs-button id="restore" (click)="restore()">Restore column settings</button>
    <ejs-grid #Grid id="Orders" [dataSource]="data" [enablePersistence]="true" [allowPaging]="true"
              [allowFiltering]="true" height="210px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"
                  headerTemplate="<button>HeaderTemplate</button>"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  @ViewChild('Grid') public grid?: GridComponent;
  public message: string = '';
  public persistedGridSettings?: object;

  ngOnInit(): void {
    this.data = []; // load your orders here
  }

  save() {
    this.persistedGridSettings = JSON.parse((this.grid as GridComponent).getPersistData());
    const gridColumns = Object.assign([], (this.grid as GridComponent).getColumns());
    (this.persistedGridSettings as any).columns.forEach((persistedColumn: Column) => {
      const column = gridColumns.find((col: Column) => col.field === persistedColumn.field);
      if (column) {
        persistedColumn.headerText = 'Text Changed';
        persistedColumn.template = (column as Column).template;
        persistedColumn.headerTemplate = (column as Column).headerTemplate;
      }
    });
    window.localStorage.setItem('gridOrders1', JSON.stringify(this.persistedGridSettings));
    this.grid?.setProperties(this.persistedGridSettings as object);
    this.message = 'Saved the headerText, template column, and headerTemplate properties in the persisted settings';
  }

  restore() {
    const savedSettings = window.localStorage.getItem('gridOrders1');
    if (savedSettings) {
      this.grid?.setProperties(JSON.parse(savedSettings));
      this.message = 'Restored the headerText, template column, and headerTemplate';
    } else {
      this.message = 'No saved settings found.';
    }
  }
}
```
