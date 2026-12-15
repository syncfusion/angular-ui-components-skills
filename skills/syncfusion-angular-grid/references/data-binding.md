# Data Binding

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Data Source Selection Rule](#️-data-source-selection-rule--choose-the-right-approach)
- [Local Data Binding](#local-data-binding)
- [Remote Data Binding](#remote-data-binding)
- [DataManager Configuration](#datamanager-configuration)
- [Custom Binding with SSRM](#custom-binding-with-ssrm)
- [Dynamic Data Updates](#dynamic-data-updates)
  - [Refresh the data source with setProperties](#refresh-the-data-source-with-setproperties)
  - [Loading indicator](#loading-indicator)
  - [Change the data source, columns or both](#change-the-data-source-columns-or-both)
  - [Prevent local time zone conversion for date columns](#prevent-local-time-zone-conversion-for-date-columns)
  - [Set custom headers with a custom adaptor](#set-custom-headers-with-a-custom-adaptor)
  - [Immutable mode](#immutable-mode)
  - [Real-time sync with SignalR](#real-time-sync-with-signalr)
  - [Bind data from an Excel file](#bind-data-from-an-excel-file)
  - [Bind data and run CRUD with Fetch](#bind-data-and-run-crud-with-fetch)
  - [Bind data and run CRUD with AJAX](#bind-data-and-run-crud-with-ajax)

## When to Use This Skill

Use this skill when you need to:
- **Bind local data** — Display static arrays or client-side data in the grid
- **Bind remote data** — Connect grid to REST APIs or server endpoints
- **Configure DataManager** — Set up data sources with adaptors and parameters
- **Implement dynamic updates** — Update grid data in response to user actions
- **Handle API responses** — Transform and bind API data to grid
- **Server-side operations** — Configure filtering, sorting, paging on server
- **Real-time data** — Update grid with new data from backend
- **Data source strategies** — Choose between local array and remote DataManager

## Overview

Data binding connects your data source to the grid. Syncfusion Grid supports multiple data binding approaches to handle various scenarios from static arrays to complex API integration.

## ⚠️ Data Source Selection Rule — Choose the Right Approach

**Always default to local array data unless the prompt explicitly mentions a remote API, REST endpoint, or server-side data source.**

| Scenario | Use | How |
|----------|-----|-----|
| Prompt provides sample data, static list, or does NOT mention an API | **Local array** | `[dataSource]="data"` where `data` is a plain JS array |
| Prompt explicitly mentions REST API, remote endpoint, server-side, or URL | **DataManager** | `dataManager = new DataManager({ url: '...', adaptor: new UrlAdaptor() })` |

- ✅ **Local array**: Used when data is hardcoded, provided inline, or when no remote source is mentioned. No imports from `@syncfusion/ej2-data` needed.
- ✅ **DataManager**: Used **only** when the prompt explicitly mentions connecting to a REST API, remote URL, or server-side data source.
- ❌ **Never** use `DataManager` with a remote URL when the prompt asks for local/static data — it will cause data not to load because the URL does not exist.

## Local Data Binding

Bind local array data directly to the grid:

```typescript
import { Component } from '@angular/core';

interface Employee {
  EmployeeID: number;
  FirstName: string;
  LastName: string;
  Salary: number;
}

@Component({
  selector: 'app-grid',
  template: `
    <ejs-grid [dataSource]="employees">
      <e-columns>
        <e-column field="EmployeeID" headerText="ID" width="100"></e-column>
        <e-column field="FirstName" headerText="First Name" width="120"></e-column>
        <e-column field="LastName" headerText="Last Name" width="120"></e-column>
        <e-column field="Salary" headerText="Salary" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class GridComponent {
  employees: Employee[] = [
    { EmployeeID: 1, FirstName: 'Nancy', LastName: 'Davolio', Salary: 60000 },
    { EmployeeID: 2, FirstName: 'Andrew', LastName: 'Fuller', Salary: 97000 },
    { EmployeeID: 3, FirstName: 'Janet', LastName: 'Leverling', Salary: 63000 }
  ];
}
```

## Remote Data Binding

### Remote DataManager Quick Checklist

> **Only use DataManager when the prompt explicitly mentions a REST API, remote endpoint, or server-side data. For local/static data use a plain array.**

1. Import `DataManager` and the appropriate adaptor from `@syncfusion/ej2-data`
2. **Always replace the `url` with the actual API endpoint** — never leave a placeholder or demo URL
3. **Match `field` names on `e-column` exactly to the JSON property names returned by the API** — any mismatch causes empty columns
4. Choose the correct adaptor based on your API response shape:
   - `UrlAdaptor` → API returns `{ result: [...], count: N }`
   - `WebApiAdaptor` → API returns a plain array or `{ value: [...], Count: N }`
5. For paging with `UrlAdaptor`, the API **must** return a `count` field with the total record count — without it the pager shows incorrect page numbers
6. Add `[loadingIndicator]="{ indicatorType: 'Spinner' }"` or `'Shimmer'` **only when** the prompt asks for a loading indicator or the scenario explicitly involves async API fetching — never add it for local data
7. With `UrlAdaptor`, all operations (filter, search, sort, page) are **automatically sent server-side** — inject `FilterService`, `SearchService`, `SortService`, `PageService` services as normal; no custom query logic needed
8. For server-side error handling use the `actionFailure` event.

Fetch data from an API or server:

```typescript
import { Component, OnInit } from '@angular/core';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';
import { Query } from '@syncfusion/ej2-data';

@Component({
  selector: 'app-remote-grid',
  template: `
    <ejs-grid [dataSource]="dataManager">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class RemoteGridComponent implements OnInit {
  public dataManager: DataManager = new DataManager({
    url: 'url',
    adaptor: new UrlAdaptor(),
    crossDomain: true
  });

  ngOnInit() {
    // DataManager will automatically fetch data
  }
}
```

## DataManager Configuration

### Choosing the Right Adaptor

| Adaptor | Use When | Expected API Response |
|---------|----------|-----------------------|
| `UrlAdaptor` | Your API is built to work with Syncfusion DataManager | `{ result: [...], count: N }` |
| `WebApiAdaptor` | Standard Web API returning plain arrays or OData-like responses | `{ value: [...], Count: N }` or plain array |
| `ODataAdaptor` | OData v3 service | OData XML/JSON format |
| `ODataV4Adaptor` | OData v4 service | OData v4 JSON format |
| `JsonAdaptor` | Local array already in memory | Plain JS array |

> ⚠️ **If data is not loading**, the most common causes are:
> 1. **Wrong URL** — the `url` is a placeholder or demo URL, not your real API
> 2. **Wrong adaptor** — your API returns a plain array but you are using `UrlAdaptor` (use `WebApiAdaptor` instead)
> 3. **Wrong field names** — `field` values on `<e-column>` don't match JSON property names returned by the API
> 4. **Missing `count`** — `UrlAdaptor` requires the response to include `"count"` for paging to work

Configure DataManager with custom settings for advanced scenarios:

```typescript
import { Component } from '@angular/core';
import { DataManager, ODataV4Adaptor, Query } from '@syncfusion/ej2-data';

@Component({
  selector: 'app-custom-data-grid',
  template: `
    <ejs-grid [dataSource]="dataManager" [allowPaging]="true">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="OrderDate" headerText="Order Date" type="date" format="yMd" width="130"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class CustomDataGridComponent {
  public dataManager: DataManager = new DataManager({
    url: 'url',
    adaptor: new ODataV4Adaptor(),
    pageSize: 12
  });
}
```

## Custom Binding with SSRM

Use custom binding (Server-Side Row Model) when the application controls every data request, for example with an external API or Redux. The grid does not call the server itself. It raises events, and the app returns `{ result, count }`.

- `result` — the records for the current view.
- `count` — the total record count of the whole dataset. Paging depends on it.

Events:
- `dataStateChange` — raised for paging, sorting, filtering, searching and grouping. Read the state, fetch data, and assign the new `{ result, count }` to `dataSource`.
- `dataSourceChanged` — raised for CRUD (`add`, `edit`, `delete`). Check `args.action || args.requestType`, call the server, then call `endEdit()`.

> `dataStateChange` does **not** fire on first render. Load the first page in `ngOnInit`.

If the server follows a standard protocol, use `DataManager` with `UrlAdaptor`, `WebApiAdaptor`, `ODataV4Adaptor` or `GraphQLAdaptor` instead. Those send grid actions without any event handling.

| Aspect | Client-side processing | Server-side (custom binding) |
|--------|------------------------|------------------------------|
| Data in browser | Complete dataset | Current page or block |
| Operations run | In the browser | On the server |
| Suitable size | Small to medium | Large (100k+ records) |
| Network | One request on load | One request per grid action |

### Mapping state to a Query

Build a `Query` from the `dataStateChange` state, then run it with `executeLocal` (when the full array is fetched) or translate it to your API parameters. Set `query.isCountRequired = true` so `executeLocal` returns `count`.

| State property | Query call |
|----------------|-----------|
| `state.search` (`[{ fields, key }]`) | `query.search(key, fields)` |
| `state.where` | for each `action.queries` entry with `fn === 'onWhere'`: `query.where(e)` |
| `state.filter.columns` (initial filter) | `query.where(field, operator, value)` |
| `state.sorted` (`name`/`field`, `direction`) | `query.sortBy(name, direction)` |
| `state.group` (array, or `.columns` initially) | `query.group(column)` |
| `state.skip` / `state.take` | `query.page(skip / take + 1, take)`; first page: `query.page(1, take)` |

Group actions also need the sort query handled in the service. In the component, `grid.getDataModule().generateQuery()` returns the grid's current query.

### Async pipe pattern

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { CommonModule } from '@angular/common';
import { Observable } from 'rxjs';
import { Query } from '@syncfusion/ej2-data';
import {
  GridAllModule, GridComponent, PageService, SortService, FilterService,
  SearchService, GroupService, EditService, ToolbarService,
  DataStateChangeEventArgs, DataSourceChangedEventArgs
} from '@syncfusion/ej2-angular-grids';
import { CrudService } from './crud.service';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [CommonModule, GridAllModule],
  providers: [PageService, SortService, FilterService, SearchService, GroupService, EditService, ToolbarService, CrudService],
  template: `
    <ejs-grid #grid [dataSource]="data | async" [allowPaging]="true" [allowSorting]="true"
      [allowFiltering]="true" [editSettings]="editSettings" [toolbar]="toolbar"
      (dataStateChange)="dataStateChange($event)" (dataSourceChanged)="dataSourceChanged($event)">
      <e-columns>
        <e-column field="id" headerText="Order ID" width="90" isPrimaryKey="true"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="100"></e-column>
        <e-column field="ProductName" headerText="Product Name" width="160"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: Observable<any>;
  public toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel', 'Search'];
  public editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true };
  @ViewChild('grid') grid!: GridComponent;
  constructor(public crudService: CrudService) {}

  ngOnInit(): void {
    this.data = this.crudService.state$;
    // dataStateChange does not fire on first render, so load the first page here
    this.crudService.execute({ skip: 0, take: 12 }, new Query());
  }

  dataStateChange(state: DataStateChangeEventArgs): void {
    const query = this.grid.getDataModule().generateQuery();
    this.crudService.execute(state, query);
  }

  dataSourceChanged(state: DataSourceChangedEventArgs): void {
    switch (state.action || state.requestType) {
      case 'add':
        this.crudService.addRecord(state).subscribe(() => (state as any).endEdit());
        break;
      case 'edit':
        this.crudService.updateRecord(state).subscribe(() => (state as any).endEdit());
        break;
      case 'delete':
        this.crudService.deleteRecord(state).subscribe(() => (state as any).endEdit());
        break;
    }
  }
}
```

Service (a `BehaviorSubject` pushes each result to the async pipe):

```typescript
import { Injectable } from '@angular/core';
import { HttpClient, HttpHeaders } from '@angular/common/http';
import { BehaviorSubject, Observable, map } from 'rxjs';
import { DataManager, Query } from '@syncfusion/ej2-data';
import { DataSourceChangedEventArgs } from '@syncfusion/ej2-angular-grids';

const httpOptions = { headers: new HttpHeaders({ 'Content-Type': 'application/json' }) };

@Injectable({ providedIn: 'root' })
export class CrudService {
  private url = 'api/customers';
  private stateSubject = new BehaviorSubject<any>(null);
  public state$ = this.stateSubject.asObservable();
  constructor(private http: HttpClient) {}

  execute(state: any, action: any): void {
    this.getAllData(state, action).subscribe(d => this.stateSubject.next(d));
  }

  getAllData(state: any, action: any): Observable<any> {
    const query = new Query();
    if (state.search?.length) { const { fields, key } = state.search[0]; query.search(key, fields); }
    if (state.where) {
      action.queries.forEach((q: any) => { if (q.fn === 'onWhere') query.where(q.e); });
    }
    if (state.filter?.columns?.length) {
      state.filter.columns.forEach((c: any) => query.where(c.field, c.operator, c.value));
    }
    if (state.sorted?.length) {
      state.sorted.forEach((s: any) => query.sortBy(s.name || s.field, s.direction));
    }
    const groups = state.group?.length ? state.group : state.group?.columns;
    groups?.forEach((c: string) => query.group(c));
    if (state.take && state.skip) query.page(state.skip / state.take + 1, state.take);
    else if (state.skip === 0 && state.take) query.page(1, state.take);
    query.isCountRequired = true;

    return this.http.get<any[]>(this.url).pipe(
      map(rows => {
        const r: any = new DataManager(rows).executeLocal(query);
        return { result: r.result, count: r.count };
      })
    );
  }

  addRecord(s: DataSourceChangedEventArgs) { return this.http.post(this.url, s.data, httpOptions); }
  updateRecord(s: DataSourceChangedEventArgs) { return this.http.put(this.url, s.data, httpOptions); }
  deleteRecord(s: any) { return this.http.delete(`${this.url}/${s.data[0].id}`, httpOptions); }
}
```

> Set `isPrimaryKey="true"` on the key column. Without it, edit and delete act on the first row. Use the same grid instance for all actions.

Without the async pipe, see [Without the async pipe](#without-the-async-pipe) below. The state-to-query mapping is the same.

### Lazy load grouping

Lazy load grouping loads a group's child records only when the group expands. Set `groupSettings.enableLazyLoading = true`, and pass the initial state from `ngOnInit`:

```typescript
this.groupOptions = { columns: ['ProductName'], enableLazyLoading: true };
const state = { skip: 0, take: 12, group: this.groupOptions };
this.crudService.execute(state, new Query());
```

Add the lazy-load keys to the query:

```typescript
if (state.isLazyLoad) {
  query.lazyLoad.push({ key: 'isLazyLoad', value: true });
  if (state.onDemandGroupInfo) {
    query.lazyLoad.push({ key: 'onDemandGroupInfo', value: state.action.lazyLoadQuery });
  }
}
// initial grouping with lazy load
if (state.group && state.group.enableLazyLoading) {
  query.lazyLoad.push({ key: 'isLazyLoad', value: true });
}
```

### Export all records with server paging

By default export covers only the current page. In `toolbarClick`, fetch every record, then pass it as `dataSource` in the export properties.

```typescript
toolbarClick(args: ClickEventArgs): void {
  const state: any = { action: {}, skip: 0, take: this.grid.pageSettings.totalRecordsCount };
  if (args.item.text === 'PDF Export') {
    this.grid.showSpinner();
    state.action.isPdfExport = true;
    this.service.getData(state).subscribe((e: any) => {
      const props: PdfExportProperties = { dataSource: e.result };
      this.grid.pdfExport(props);
    });
  } else if (args.item.text === 'Excel Export') {
    this.grid.showSpinner();
    state.action.isExcelExport = true;
    this.service.getData(state).subscribe((e: any) => {
      const props: ExcelExportProperties = { dataSource: e.result };
      this.grid.excelExport(props);
    });
  }
}

exportComplete(): void { this.grid.hideSpinner(); } // bind to (pdfExportComplete) and (excelExportComplete)
```

Set `[allowPdfExport]="true"` and `[allowExcelExport]="true"`. Use `getData` (not `execute`) so the grid does not rebind to the full set.

### Without the async pipe

Subscribe to the service state in the component and assign each emission to a plain property bound to `[dataSource]`. The `dataStateChange` and `dataSourceChanged` handlers and the service stay the same as in the async pipe pattern. Unsubscribe in `ngOnDestroy` to avoid leaks.

```typescript
import { Component, OnDestroy, OnInit, ViewChild } from '@angular/core';
import { Subscription } from 'rxjs';
import { Query } from '@syncfusion/ej2-data';
import {
  GridAllModule, GridComponent, PageService, SortService, FilterService, SearchService,
  EditService, ToolbarService, DataStateChangeEventArgs, DataSourceChangedEventArgs
} from '@syncfusion/ej2-angular-grids';
import { CrudService } from './crud.service';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridAllModule],
  providers: [PageService, SortService, FilterService, SearchService, EditService, ToolbarService, CrudService],
  template: `
    <ejs-grid #grid [dataSource]="data" [allowPaging]="true" [editSettings]="editSettings" [toolbar]="toolbar"
      (dataStateChange)="dataStateChange($event)" (dataSourceChanged)="dataSourceChanged($event)">
      <e-columns>
        <e-column field="id" headerText="Order ID" width="90" isPrimaryKey="true"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="100"></e-column>
        <e-column field="ProductName" headerText="Product Name" width="160"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit, OnDestroy {
  public data?: object;
  public toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
  public editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true };
  private sub?: Subscription;
  @ViewChild('grid') grid!: GridComponent;
  constructor(private crudService: CrudService) {}

  ngOnInit(): void {
    this.sub = this.crudService.state$.subscribe(d => { if (d) { this.data = d; } });
    this.crudService.execute({ skip: 0, take: 12 }, new Query());
  }

  dataStateChange(state: DataStateChangeEventArgs): void {
    this.crudService.execute(state, this.grid.getDataModule().generateQuery());
  }

  dataSourceChanged(state: DataSourceChangedEventArgs): void {
    const done = () => (state as any).endEdit();
    switch (state.action || state.requestType) {
      case 'add': this.crudService.addRecord(state).subscribe(done); break;
      case 'edit': this.crudService.updateRecord(state).subscribe(done); break;
      case 'delete': this.crudService.deleteRecord(state).subscribe(done); break;
    }
  }

  ngOnDestroy(): void { this.sub?.unsubscribe(); }
}
```

Use the same `CrudService` as above. Export all records works the same way: `getData(state)` returns the full set for `dataSource` in the export properties.

### Sending additional parameters to the server

Bind a `Query` to the grid's `query` property. Build it with `addParams`. Pass it to the service on every `dataStateChange`, and read `query.params` when you build the request.

```typescript
import { Component, Injectable, OnInit } from '@angular/core';
import { CommonModule } from '@angular/common';
import { HttpClient } from '@angular/common/http';
import { map, Observable, Subject } from 'rxjs';
import { Query } from '@syncfusion/ej2-data';
import { DataStateChangeEventArgs, DataResult, Sorts, GridModule, PageService, SortService } from '@syncfusion/ej2-angular-grids';

@Injectable()
export class DataService extends Subject<DataStateChangeEventArgs> {
  private BASE_URL = 'https://services.odata.org/V4/Northwind/Northwind.svc/Orders';
  constructor(private http: HttpClient) { super(); }

  public execute(state: any, query: any): void {
    this.getData(state, query).subscribe(x => super.next(x));
  }

  public getData(state: DataStateChangeEventArgs, additionalParam: any): Observable<DataStateChangeEventArgs> {
    const pageQuery = `$skip=${state.skip}&$top=${state.take}`;
    let sortQuery = '';
    if ((state.sorted || []).length) {
      sortQuery = `&$orderby=` + state.sorted?.map((obj: Sorts) =>
        obj.direction === 'descending' ? `${obj.name} desc` : obj.name).reverse().join(',');
    }
    const customQuery = `&${additionalParam.params[0].key}=${additionalParam.params[0].value}`;
    return this.http
      .get(`${this.BASE_URL}?${pageQuery}${sortQuery}${customQuery}&$count=true`)
      .pipe(map((response: any) => (<DataResult>{
        result: response['value'],
        count: parseInt(response['@odata.count'], 10)
      })));
  }
}

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [CommonModule, GridModule],
  providers: [PageService, SortService, DataService],
  template: `<ejs-grid [dataSource]='data | async' [query]="query" allowPaging='true' allowSorting='true'
               [pageSettings]='pageOptions' (dataStateChange)='dataStateChange($event)' height='250px'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' width='90' textAlign='Right'></e-column>
      <e-column field='CustomerID' headerText='Customer Name' width='100'></e-column>
      <e-column field='ShipCountry' headerText='Ship Country' width='100'></e-column>
      <e-column field='Freight' headerText='Freight' format='C2' textAlign='Right' width='100'></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: Observable<DataStateChangeEventArgs>;
  public pageOptions?: object;
  public query?: Query;
  constructor(public service: DataService) { this.data = service; }

  public dataStateChange(state: DataStateChangeEventArgs): void {
    this.service.execute(state, this.query);
  }

  public ngOnInit(): void {
    this.pageOptions = { pageSize: 10, pageCount: 4 };
    this.query = new Query().addParams('Syncfusion_Angular_Grid', 'true');
    this.service.execute({ skip: 0, take: 10 }, this.query);
  }
}
```

This sample needs `provideHttpClient()` in `app.config.ts`.

### Custom binding with caching

Set `infiniteScrollSettings.enableCache` to `true` with `enableInfiniteScrolling`. The grid stores fetched blocks on the client and reuses them. `dataStateChange` fires only when the requested block is not in the cache. This cuts requests and keeps scrolling smooth on large data sets.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { CommonModule } from '@angular/common';
import { Observable } from 'rxjs';
import { Query } from '@syncfusion/ej2-data';
import {
  GridAllModule, GridComponent, InfiniteScrollService, SortService, FilterService, SearchService,
  EditService, ToolbarService, DataStateChangeEventArgs, DataSourceChangedEventArgs
} from '@syncfusion/ej2-angular-grids';
import { CrudService } from './crud.service';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [CommonModule, GridAllModule],
  providers: [InfiniteScrollService, SortService, FilterService, SearchService, EditService, ToolbarService, CrudService],
  template: `
    <ejs-grid #grid [dataSource]="data | async" enableInfiniteScrolling="true"
      [infiniteScrollSettings]="infiniteScrollOptions" allowSorting="true" allowFiltering="true"
      [sortSettings]="sortOptions" [filterSettings]="filterOptions" [editSettings]="editSettings" [toolbar]="toolbar"
      (dataStateChange)="dataStateChange($event)" (dataSourceChanged)="dataSourceChanged($event)" height="150px">
      <e-columns>
        <e-column field="id" headerText="Order ID" width="90" textAlign="Right" isPrimaryKey="true"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="100"></e-column>
        <e-column field="ProductID" headerText="Product ID" width="100"></e-column>
        <e-column field="ProductName" headerText="Product Name" width="160"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: Observable<any>;
  public toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel', 'Search'];
  public editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true };
  public infiniteScrollOptions = { enableCache: true };
  public filterOptions = { columns: [{ field: 'CustomerName', matchCase: false, operator: 'startswith', predicate: 'and', value: 'Maria' }] };
  public sortOptions = { columns: [{ field: 'ProductID', direction: 'Descending' }] };
  @ViewChild('grid') grid!: GridComponent;
  constructor(public crudService: CrudService) {}

  ngOnInit(): void {
    this.data = this.crudService.state$;
    const state = { skip: 0, take: 36, filter: this.filterOptions, sorted: this.sortOptions };
    this.crudService.execute(state, new Query());
  }

  dataStateChange(state: DataStateChangeEventArgs): void {
    this.crudService.execute(state, this.grid.getDataModule().generateQuery());
  }

  dataSourceChanged(state: DataSourceChangedEventArgs): void {
    const done = () => (state as any).endEdit();
    switch (state.action || state.requestType) {
      case 'add': this.crudService.addRecord(state).subscribe(done); break;
      case 'edit': this.crudService.updateRecord(state).subscribe(done); break;
      case 'delete': this.crudService.deleteRecord(state).subscribe(done); break;
    }
  }
}
```

The service is the `CrudService` shown earlier. For the initial filter and sort state it also needs the `state.filter.columns` and `state.sorted.columns` branches.

### Offline mode

With remote data, every grid action goes to the server. Set `offline: true` on the `DataManager` to load all records once and run paging, sorting, grouping, filtering and editing in the browser.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, PageService, GroupService, SortService } from '@syncfusion/ej2-angular-grids';
import { DataManager, ODataAdaptor } from '@syncfusion/ej2-data';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [PageService, GroupService, SortService],
  template: `<ejs-grid [dataSource]='data' [allowPaging]='true' [allowGrouping]='true' [allowSorting]='true' [pageSettings]='pageOptions'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=120></e-column>
      <e-column field='CustomerID' headerText='Customer ID' width=150></e-column>
      <e-column field='ShipCity' headerText='Ship City' width=150></e-column>
      <e-column field='ShipName' headerText='Ship Name' width=150></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: DataManager;
  public pageOptions = { pageSize: 7 };

  ngOnInit(): void {
    this.data = new DataManager({
      url: 'https://js.syncfusion.com/demos/ejServices/Wcf/Northwind.svc/Orders?$top=7',
      adaptor: new ODataAdaptor(),
      offline: true
    });
  }
}
```

### Fetch result from a DataManager query using an external button

To control when data loads, call `executeQuery` on a `DataManager` and assign `result` to the grid yourself.

```typescript
import { Component, OnInit } from '@angular/core';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { GridModule, PageService } from '@syncfusion/ej2-angular-grids';
import { DataManager, Query, ReturnOption, WebApiAdaptor } from '@syncfusion/ej2-data';

const SERVICE_URI: string = 'https://services.syncfusion.com/angular/production/';

interface Order { OrderID: number; CustomerID: string; Freight: number; OrderDate: string; }

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, ButtonModule],
  providers: [PageService],
  template: `
    <div style="padding-bottom:20px">
      <button ejs-button (click)="executeQuery()">Execute Query</button>
    </div>
    <p *ngIf="statusMessage" style="text-align:center;color:red">{{ statusMessage }}</p>
    <ejs-grid [dataSource]='result' allowPaging='true'>
      <e-columns>
        <e-column field='OrderID' headerText='Order ID' width='120' textAlign='Right'></e-column>
        <e-column field='CustomerID' headerText='Customer ID' width='160'></e-column>
        <e-column field='EmployeeID' headerText='Employee ID' width='120' textAlign='Right'></e-column>
        <e-column field='Freight' headerText='Freight' width='150' format="C2" textAlign='Right'></e-column>
        <e-column field='ShipCountry' headerText='Ship Country' width='150'></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public statusMessage = '';
  public getData!: DataManager;
  public result: Order[] = [];

  public ngOnInit(): void {
    this.getData = new DataManager({ url: SERVICE_URI + 'api/Orders', adaptor: new WebApiAdaptor() });
  }

  public executeQuery(): void {
    this.statusMessage = 'Fetching data...';
    this.getData.executeQuery(new Query()).then((e: ReturnOption) => {
      this.result = e.result as Order[];
      this.statusMessage = `Data fetched successfully! Total Records: ${this.result.length}`;
    }).catch(() => {
      this.statusMessage = 'Error fetching data!';
    });
  }
}
```

Add `NgIf` (or `CommonModule`) to `imports` for the `*ngIf`.

### Handling CRUD without the async pipe

The CRUD handlers are the same as with the async pipe. Only the data flow changes: the component subscribes to `state$`, stores each value in `data`, and calls `endEdit()` after each server call. The server calls are:

```typescript
addRecord(state: DataSourceChangedEventArgs) { return this.http.post(this.url, state.data, httpOptions); }
updateRecord(state: DataSourceChangedEventArgs) { return this.http.put(this.url, state.data, httpOptions); }
deleteRecord(state: any) { return this.http.delete(`${this.url}/${state.data[0].id}`, httpOptions); }
```

> Set `isPrimaryKey` on the key column. Without it, edit and delete run on the first row.

## Dynamic Data Updates

Update grid data dynamically by modifying the data source:

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent } from '@syncfusion/ej2-angular-grids';

interface Order {
  OrderID: number;
  CustomerName: string;
  TotalAmount: number;
}

@Component({
  selector: 'app-dynamic-grid',
  template: `
    <button (click)="addOrder()">Add Order</button>
    <button (click)="updateOrder()">Update First Order</button>
    <button (click)="deleteOrder()">Delete Last Order</button>
    
    <ejs-grid #grid [dataSource]="orders">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="TotalAmount" headerText="Total Amount" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class DynamicGridComponent {
  @ViewChild('grid') grid!: GridComponent;
  orders: Order[] = [
    { OrderID: 10248, CustomerName: 'VINET', TotalAmount: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', TotalAmount: 11.61 }
  ];

  addOrder() {
    const newOrder: Order = {
      OrderID: 10250,
      CustomerName: 'HANAR',
      TotalAmount: 65.83
    };
    this.orders = [...this.orders, newOrder];
  }

  updateOrder() {
    if (this.orders.length > 0) {
      this.orders[0].TotalAmount = 100;
      this.orders = [...this.orders]; // Trigger change detection
    }
  }

  deleteOrder() {
    if (this.orders.length > 0) {
      this.orders.pop();
      this.orders = [...this.orders]; // Trigger change detection
    }
  }
}
```

### Refresh the data source with setProperties

Changing an item inside the bound array does not refresh the grid. Mutate the array, then call `setProperties` with the same array so the grid re-renders without a page reload.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { GridComponent, GridModule, PageService } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, ButtonModule],
  providers: [PageService],
  template: `
    <button ejs-button (click)="changeDatasource()">Refresh Datasource</button>
    <ejs-grid #grid [dataSource]="data" [height]="280">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="90"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
        <e-column field="Freight" headerText="Freight" textAlign="Right" format="C2" width="90"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="120"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  @ViewChild('grid') public grid!: GridComponent;

  ngOnInit(): void { this.data = data; }

  changeDatasource(): void {
    const record = { OrderID: Math.floor(10000 + Math.random() * 90000), CustomerID: 'VINET', ShipCity: 'Reims', Freight: 32.38 };
    (this.grid.dataSource as object[]).unshift(record);        // add; use splice(index, 1) to delete
    this.grid.setProperties({ dataSource: this.grid.dataSource as object[] });
  }
}
```

### Loading indicator

`loadingIndicator.indicatorType` accepts `Spinner` (default) or `Shimmer`. Add it only when data loads asynchronously. After you change the type at run time, call `refreshColumns()` to apply it.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ChangeEventArgs, DropDownListAllModule } from '@syncfusion/ej2-angular-dropdowns';
import { FilterService, GridComponent, GridModule, PageService, SortService } from '@syncfusion/ej2-angular-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, DropDownListAllModule],
  providers: [PageService, SortService, FilterService],
  template: `
    <ejs-dropdownlist index="0" width="120" [dataSource]="ddlData" [fields]="fields" (change)="valueChange($event)"></ejs-dropdownlist>
    <ejs-grid #grid height="200" [dataSource]="data" [allowPaging]="true" [allowSorting]="true"
      [allowFiltering]="true" [pageSettings]="pageSettings" [loadingIndicator]="loadingIndicator">
      <e-columns>
        <e-column field="EmployeeID" headerText="Employee ID" width="130" textAlign="Right"></e-column>
        <e-column field="Employees" headerText="Employee Name" width="145"></e-column>
        <e-column field="Designation" headerText="Designation" width="130"></e-column>
        <e-column field="CurrentSalary" headerText="Current Salary" width="140" format="C2" textAlign="Right"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: DataManager;
  public loadingIndicator: any = { indicatorType: 'Spinner' };
  public pageSettings = { pageCount: 3 };
  @ViewChild('grid') public grid!: GridComponent;
  public fields = { text: 'value', value: 'id' };
  public ddlData = [{ id: 'Spinner', value: 'Spinner' }, { id: 'Shimmer', value: 'Shimmer' }];

  ngOnInit(): void {
    this.data = new DataManager({ url: 'https://services.syncfusion.com/angular/production/api/UrlDatasource', adaptor: new UrlAdaptor() });
  }

  valueChange(args: ChangeEventArgs): void {
    this.grid.loadingIndicator.indicatorType = args.value === 'Shimmer' ? 'Shimmer' : 'Spinner';
    this.grid.refreshColumns();
  }
}
```

For local data, call `showSpinner()` in `load` and set `dataSource` in `created`, or call `showSpinner()` and `hideSpinner()` around your own load:

```typescript
onLoadData(): void {
  this.grid.showSpinner();
  setTimeout(() => {
    this.grid.dataSource = data;
    this.grid.hideSpinner();
  }, 1000);
}
```

### Change the data source, columns or both

`changeDataSource(dataSource?, columns?)` replaces the data, the columns or both without a page reload. It resets sorting, filtering, grouping, aggregation and searching. State persistence does not support it. For remote data, pass a `DataManager` as the first argument.

| Goal | Call |
|------|------|
| Change data and columns | `grid.changeDataSource(data, newColumns)` |
| Change columns only | `grid.changeDataSource(null, columns)` — fields missing from the data render empty cells |
| Change data only | `grid.changeDataSource(employeeData)` — with no columns given, the grid auto-generates them |

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { GridComponent, GridModule, PageService, SortService, FilterService, GroupService } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, ButtonModule],
  providers: [PageService, SortService, FilterService, GroupService],
  template: `
    <button ejs-button (click)="next()">Change datasource and column</button>
    <ejs-grid #grid [dataSource]="data" allowPaging="true" [pageSettings]="pageSettings">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" textAlign="Right" width="120"></e-column>
        <e-column field="Freight" headerText="Freight" textAlign="Right" width="120"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public pageSettings = { pageSize: 5, pageCount: 3 };
  public count = 0;
  @ViewChild('grid') public grid!: GridComponent;

  public newColumn = [
    { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 125 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 125 },
    { field: 'OrderDate', headerText: 'Order Date', width: 130, format: 'yMd', textAlign: 'Right' },
    { field: 'Freight', headerText: 'Freight', width: 120, textAlign: 'Right' }
  ];

  ngOnInit(): void { this.data = data; }

  next(): void {
    this.count += 100;
    this.grid.changeDataSource(data.slice(0, this.count + 100), this.newColumn as Object[]);
  }
}
```

### Prevent local time zone conversion for date columns

The grid converts date values to the client's time zone. To show dates as the server sent them, set `DataUtil.serverTimezoneOffset`. A value of `0` stops the conversion. Set it in the `load` event so it applies before each render. After you change it, call `freezeRefresh()` to re-render with the new offset.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { CheckBoxComponent, CheckBoxModule } from '@syncfusion/ej2-angular-buttons';
import { DropDownListModule } from '@syncfusion/ej2-angular-dropdowns';
import { GridComponent, GridModule } from '@syncfusion/ej2-angular-grids';
import { DataManager, DataUtil, WebApiAdaptor } from '@syncfusion/ej2-data';
import { ChangeEventArgs } from '@syncfusion/ej2-dropdowns';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, DropDownListModule, CheckBoxModule],
  template: `
    <ejs-dropdownlist id="timezone" width="150" [dataSource]="timeZones" index="0" (change)="onTimezoneChange($event)"></ejs-dropdownlist>
    <ejs-checkbox #timezoneCheckbox label="Prevent Timezone Conversion" (change)="onCheckboxChange()"></ejs-checkbox>
    <ejs-grid #grid [dataSource]="data" height="250px" (load)="onLoad()">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="140"></e-column>
        <e-column field="OrderDate" headerText="Order Date" textAlign="Right" width="140"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  @ViewChild('grid') grid!: GridComponent;
  @ViewChild('timezoneCheckbox') timezoneCheckbox!: CheckBoxComponent;
  public data!: DataManager;
  public selectedTimezone = -12;
  public timeZones = [
    { value: -12, text: '-12:00 UTC' }, { value: -5, text: '-05:00 UTC' }, { value: 0, text: '+00:00 UTC' },
    { value: 5.5, text: '+05:30 UTC' }, { value: 9, text: '+09:00 UTC' }, { value: 14, text: '+14:00 UTC' }
  ];

  ngOnInit(): void {
    this.data = new DataManager({
      url: 'https://services.syncfusion.com/js/production/api/orders',
      adaptor: new WebApiAdaptor(),
      crossDomain: true
    });
  }

  onLoad(): void {
    DataUtil.serverTimezoneOffset = this.timezoneCheckbox.checked ? 0 : this.selectedTimezone;
  }

  onTimezoneChange(event: ChangeEventArgs): void {
    this.selectedTimezone = Number(event.itemData.value);
    this.grid.freezeRefresh();
  }

  onCheckboxChange(): void { this.grid.freezeRefresh(); }
}
```

The doc sample lists every offset from -12 to +14. This one lists a subset.

### Set custom headers with a custom adaptor

Extend `WebApiAdaptor` and override `beforeSend` to add headers such as auth tokens to every request. Call `super.beforeSend` first, then set headers on `xhr.headers`.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule } from '@syncfusion/ej2-angular-grids';
import { DataManager, WebApiAdaptor } from '@syncfusion/ej2-data';

class CustomAdaptor extends WebApiAdaptor {
  override beforeSend(args: any, xhr: any, settings: any) {
    xhr.withCredentials = true;
    super.beforeSend(args, xhr, settings);
    xhr.headers.set('Syncfusion', true); // Assign custom headers here.
  }
}

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  template: `<ejs-grid [dataSource]="data" height="270px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="120" textAlign="Right"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="160"></e-column>
      <e-column field="Freight" headerText="Freight" width="150" format="C2" textAlign="Right"></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: DataManager;
  ngOnInit(): void {
    this.data = new DataManager({ url: 'https://services.syncfusion.com/angular/production/api/Orders', adaptor: new CustomAdaptor() });
  }
}
```

### Immutable mode

Set `[enableImmutableMode]="true"` to re-render only added or changed rows when the data source changes. The grid compares rows by primary key, so mark one column `isPrimaryKey`. Assign a new array (`[...rows]`) when you change data.

- Enabled: `rowDataBound` and `queryCellInfo` fire only for new or changed rows.
- Disabled: they fire for every row, new and existing.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { GridComponent, GridModule, PageService, RowDataBoundEventArgs } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, ButtonModule],
  providers: [PageService],
  template: `
    <button ejs-button (click)="addRow()">Add row</button>
    <button ejs-button (click)="deleteRow()">Delete row</button>
    <div>{{ message }}</div>
    <ejs-grid #grid [dataSource]="rowData" [enableImmutableMode]="true" allowPaging="true"
      [pageSettings]="{ pageSize: 50 }" height="350" (rowDataBound)="rowDataBound($event)">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" width="120" textAlign="Right"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
        <e-column field="Freight" headerText="Freight" width="120"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="120"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public rowData: any[] = [];
  public message = '';
  @ViewChild('grid') public grid!: GridComponent;

  ngOnInit(): void {
    this.rowData = data as any[];
    this.message = `Initial rows rendered: ${this.rowData.length}`;
  }

  rowDataBound(args: RowDataBoundEventArgs): void {
    // Runs only for new rows while immutable mode is on.
    (args.row as HTMLElement).style.backgroundColor = (args.data as any).isNewlyAdded ? 'rgb(210, 226, 129)' : '';
  }

  addRow(): void {
    const record = { OrderID: Math.floor(10000 + Math.random() * 90000), CustomerID: 'HANAR', Freight: 12.5, ShipName: 'Island Trading', isNewlyAdded: true };
    this.rowData = [record, ...this.rowData];
    this.message = '1 row rendered after the add action';
  }

  deleteRow(): void {
    this.rowData = this.rowData.slice(1);
    this.message = '1 row removed after the delete action';
  }
}
```

Immutable mode does not support: frozen rows and columns, grouping, row template, detail template, hierarchy grid, scrolling, virtual scrolling, infinite scrolling, column reordering, row and column spanning, PDF export, Excel export and print, column resizing, drag and drop, column template, column chooser, clipboard, AutoFit, filtering.

### Real-time sync with SignalR

SignalR pushes a message to every connected client after a save or delete, and each client refreshes its grid. The grid uses `UrlAdaptor` with `insertUrl`, `updateUrl` and `removeUrl`.

1. Install the client package: `npm install @microsoft/signalr --save`.
2. Create a hub on the server:

```csharp
using Microsoft.AspNetCore.SignalR;

namespace SignalRChat.Hubs
{
    public class ChatHub : Hub
    {
        public async Task SendMessage(string message)
        {
            await Clients.All.SendAsync("ReceiveMessage", message);
        }
    }
}
```

3. In `Program.cs`, call `builder.Services.AddSignalR()`, add a CORS policy that allows credentials (`AllowAnyMethod().AllowAnyHeader().AllowCredentials().SetIsOriginAllowed(_ => true)`), call `app.UseCors("CORSPolicy")`, and map the hub with `app.MapHub<ChatHub>("/chatHub")`. Set `PropertyNamingPolicy = null` in the JSON options so property names stay PascalCase.
4. Add a controller with `UrlDatasource`, `Update`, `Insert` and `Delete` actions. `UrlDatasource` reads `skip`, `take`, `where` and `requiresCounts` from the body and returns `{ result, count }` when counts are required. `Update`, `Insert` and `Delete` take `CRUDModel<OrdersDetails>` with `value` or `key`.
5. Connect from the component. Replace `****` with your server port.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { EditEventArgs, EditSettingsModel, EditService, GridComponent, GridModule, PageService, ToolbarItems, ToolbarService } from '@syncfusion/ej2-angular-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';
import { HubConnection } from '@microsoft/signalr';
import * as signalR from '@microsoft/signalr';

@Component({
  selector: 'app-fetch-data',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService, PageService],
  template: `
    <ejs-grid #grid [dataSource]="data" (actionComplete)="actionComplete($event)" (created)="created()"
      [editSettings]="editSettings" [toolbar]="toolbar" allowPaging="true" height="320">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" width="150"></e-column>
        <e-column field="CustomerID" headerText="Customer Name" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150" textAlign="Right"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class FetchDataComponent implements OnInit {
  @ViewChild('grid') public grid?: GridComponent;
  public data?: DataManager;
  public editSettings?: EditSettingsModel;
  public toolbar?: ToolbarItems[];
  private connection!: HubConnection;

  ngOnInit(): void {
    this.data = new DataManager({
      url: 'https://localhost:****/Home/UrlDatasource',
      updateUrl: 'https://localhost:****/Home/Update',
      insertUrl: 'https://localhost:****/Home/Insert',
      removeUrl: 'https://localhost:****/Home/Delete',
      adaptor: new UrlAdaptor()
    });
    this.connection = new signalR.HubConnectionBuilder().withUrl('https://localhost:****/ChatHub').build();
    this.editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Normal' };
    this.toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
  }

  created(): void {
    // Refresh this grid when any client sends a message.
    this.connection.on('ReceiveMessage', () => {
      (this.grid as GridComponent).refresh();
    });
    this.connection.start()
      .then(() => this.connection.invoke('SendMessage', 'refreshPages'))
      .catch((err: Error) => console.error('SignalR error:', err.toString()));
  }

  actionComplete(args: EditEventArgs): void {
    if (args.requestType === 'save' || args.requestType === 'delete') {
      this.connection.invoke('SendMessage', 'refreshPages').catch((err: Error) => console.error(err.toString()));
    }
  }
}
```

### Bind data from an Excel file

Read the file with the Uploader's `change` event, parse it with the `xlsx` library, and assign the JSON rows to `dataSource`. The grid has no columns defined, so it generates them from the row fields. Install the parser with `npm install xlsx`.

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridModule, GridComponent } from '@syncfusion/ej2-angular-grids';
import { UploaderModule, UploaderComponent, RemovingEventArgs } from '@syncfusion/ej2-angular-inputs';
import { DialogModule, DialogComponent } from '@syncfusion/ej2-angular-popups';
import * as XLSX from 'xlsx';

interface CustomFile { type: string; rawFile: Blob; }

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, UploaderModule, DialogModule],
  template: `
    <label>Browse an Excel file to load into the grid</label>
    <ejs-uploader [asyncSettings]="path" (removing)="onRemove($event)" (change)="onSuccess($event)"></ejs-uploader>
    <ejs-grid #grid></ejs-grid>
    <ejs-dialog #dialog width="350" [visible]="false" header="Alert" content="Invalid JSON" showCloseIcon="true"></ejs-dialog>`
})
export class AppComponent {
  @ViewChild('grid') public gridObj?: GridComponent;
  @ViewChild('dialog') public dialog?: DialogComponent;
  public path: Object = {
    saveUrl: 'https://services.syncfusion.com/angular/production/api/FileUploader/Save',
    removeUrl: 'https://services.syncfusion.com/angular/production/api/FileUploader/Remove'
  };

  parseExcel(file: CustomFile): void {
    if (file && file.type === 'xlsx') {
      const reader = new FileReader();
      reader.onload = (e) => {
        const workbook = XLSX.read((<any>e.target).result, { type: 'array' });
        workbook.SheetNames.forEach((sheetName: string) => {
          const rows = XLSX.utils.sheet_to_json(workbook.Sheets[sheetName]);
          if (Array.isArray(rows) && rows.length > 0) {
            (this.gridObj as GridComponent).dataSource = rows;
          } else {
            (this.dialog as DialogComponent).content = 'Invalid JSON';
            this.dialog?.show();
          }
        });
      };
      reader.readAsArrayBuffer(file.rawFile);
    } else {
      (this.dialog as DialogComponent).content = 'Please upload only .xlsx format';
      this.dialog?.show();
    }
  }

  public onSuccess(args: { file: CustomFile[] }): void {
    if (args.file) { this.parseExcel(args.file[0]); }
  }

  public onRemove(args: RemovingEventArgs): void {
    (this.gridObj as GridComponent).dataSource = [''];
    (this.gridObj as GridComponent).columns = [];
  }
}
```

### Bind data and run CRUD with Fetch

Load data with `fetch` and assign it to `dataSource`. For CRUD, cancel the default action in `actionBegin`, call your endpoint, then re-trigger the grid action. Re-triggering (`endEdit` or `deleteRecord`) fires `actionBegin` again, so a `flag` skips the second pass. `actionComplete` resets the flag.

```typescript
import { Component, ViewChild } from '@angular/core';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { EditEventArgs, EditService, EditSettingsModel, GridComponent, GridModule, PageService, ToolbarItems, ToolbarService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, ButtonModule],
  providers: [EditService, ToolbarService, PageService],
  template: `
    <button ejs-button (click)="click()">Bind data via Fetch</button>
    <ejs-grid #grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar" allowPaging="true" height="320"
      (actionBegin)="actionBegin($event)" (actionComplete)="actionComplete($event)">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" width="150"></e-column>
        <e-column field="CustomerID" headerText="Customer Name" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150" textAlign="Right"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') public grid!: GridComponent;
  public data?: object[];
  public editSettings: EditSettingsModel = { allowEditing: true, allowAdding: true, allowDeleting: true };
  public toolbar: ToolbarItems[] = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
  public flag = false;
  private host = 'https://localhost:****/Home'; // Use your server port instead of ****

  click(): void {
    fetch(`${this.host}/Getdata`, { method: 'POST', headers: { 'Content-Type': 'application/json' } })
      .then(response => response.json())
      .then(data => { this.grid.dataSource = data; })
      .catch(error => console.error('Error fetching data:', error));
  }

  actionBegin(e: EditEventArgs): void {
    if (this.flag) { return; }
    const action = (e as any).action;
    const isSave = e.requestType === 'save' && (action === 'add' || action === 'edit');
    if (isSave) {
      e.cancel = true;
      fetch(`${this.host}/${action === 'add' ? 'Insert' : 'Update'}`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ value: (e as any).data })
      })
        .then(response => response.json())
        .then(() => { this.flag = true; this.grid.endEdit(); })
        .catch(error => { this.flag = false; console.error('Save failed:', error); });
    } else if (e.requestType === 'delete') {
      e.cancel = true;
      fetch(`${this.host}/Delete`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ key: (e as any).data[0][this.grid.getPrimaryKeyFieldNames()[0]] })
      })
        .then(response => response.json())
        .then(() => { this.flag = true; this.grid.deleteRecord(); })
        .catch(error => { this.flag = false; console.error('Delete failed:', error); });
    }
  }

  actionComplete(e: EditEventArgs): void {
    if (e.requestType === 'save' || e.requestType === 'delete') {
      this.flag = false;
    }
  }
}
```

Server actions in the docs: `Getdata()` returns all records. `Insert(OrdersDetails value)` inserts at index 0. `Update(OrdersDetails value)` copies the fields onto the record with the same `OrderID`. `Delete(int key)` removes by `OrderID`.

### Bind data and run CRUD with AJAX

The flow matches Fetch. Use `Ajax` from `@syncfusion/ej2-base` and its `onSuccess` and `onFailure` callbacks. Set `allowFiltering` on the grid if you need it.

```typescript
import { Ajax } from '@syncfusion/ej2-base';

click(): void {
  const ajax = new Ajax('https://localhost:****/Home/Getdata', 'POST'); // Use your server port instead of ****
  ajax.send();
  ajax.onSuccess = (data: string) => {
    this.grid.dataSource = JSON.parse(data);
  };
}

actionBegin(e: EditEventArgs): void {
  if (this.flag) { return; }
  const action = (e as any).action;
  if (e.requestType === 'save' && (action === 'add' || action === 'edit')) {
    e.cancel = true;
    const ajax = new Ajax({
      url: `https://localhost:****/Home/${action === 'add' ? 'Insert' : 'Update'}`,
      type: 'POST',
      contentType: 'application/json; charset=utf-8',
      data: JSON.stringify({ value: (e as any).data })
    });
    ajax.onSuccess = () => { this.flag = true; this.grid.endEdit(); };
    ajax.onFailure = () => { this.flag = false; };
    ajax.send();
  } else if (e.requestType === 'delete') {
    e.cancel = true;
    const ajax = new Ajax({
      url: 'https://localhost:****/Home/Delete',
      type: 'POST',
      contentType: 'application/json; charset=utf-8',
      data: JSON.stringify({ key: (e as any).data[0][this.grid.getPrimaryKeyFieldNames()[0]] })
    });
    ajax.onSuccess = () => { this.flag = true; this.grid.deleteRecord(); };
    ajax.onFailure = () => { this.flag = false; };
    ajax.send();
  }
}

actionComplete(e: EditEventArgs): void {
  if (e.requestType === 'save' || e.requestType === 'delete') { this.flag = false; }
}
```

The server `Insert` and `Update` actions take `[FromBody] CRUDModel<OrdersDetails>` and read `value.value`. To show a spinner while an AJAX load runs, call `showSpinner()` in `load` and set `dataSource` from `onSuccess` in `created`.
