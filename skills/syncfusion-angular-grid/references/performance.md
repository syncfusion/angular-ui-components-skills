# Performance Optimization in Angular Grid

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Paging](#paging)
- [Row Virtualization and Infinite Scrolling](#row-virtualization-and-infinite-scrolling)
- [Column Virtualization](#column-virtualization)
- [Browser Height Limit in Virtual Scrolling](#browser-height-limit-in-virtual-scrolling)
- [Custom Content Rendering](#custom-content-rendering)
- [Optimized Resources with CRG](#optimized-resources-with-crg)
- [Update Cell Values Without Server Calls](#update-cell-values-without-server-calls)
- [Server-Side Operations with Data Adaptors](#server-side-operations-with-data-adaptors)
- [Large Dataset Serialization Errors](#large-dataset-serialization-errors)
- [Multiple Grids and Change Detection](#multiple-grids-and-change-detection)
- [Excel Export Limits](#excel-export-limits)

## When to Use This Skill

Use this skill when you need to:
- **Load large datasets** without slowing the page
- **Choose between** paging, virtual scrolling and infinite scrolling
- **Render many columns** with column virtualization
- **Render images or complex cells** efficiently
- **Update live data** without server round trips
- **Order server-side operations** correctly
- **Fix slow pages with several grids** by using OnPush change detection
- **Export large data** without hitting Excel limits

## Overview

The grid renders one DOM element per displayed cell. Binding 10 rows and 10 columns creates 100 DOM elements. Performance work therefore means limiting how many rows and columns render at once. The sections below list each technique and when to use it.

## Paging

Paging renders only the current page, which reduces the DOM load. Provide `PageService` and set `allowPaging`.

```typescript
import { Component } from '@angular/core';
import { GridModule, PageService } from '@syncfusion/ej2-angular-grids';

@Component({
  imports: [GridModule],
  providers: [PageService],
  standalone: true,
  selector: 'app-root',
  template: `
    <ejs-grid [dataSource]="data" [allowPaging]="true" [pageSettings]="pageSettings">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  public data: object[] = [];
  public pageSettings = { pageSize: 12 };
}
```

## Row Virtualization and Infinite Scrolling

Both techniques suit large datasets and reduce rendering cost.

- **Virtual scrolling** renders only the rows in the viewport and loads more as the user scrolls. Total data size has little effect on scroll smoothness. Set `enableVirtualization` and provide `VirtualScrollService`.
- **Infinite scrolling** loads on demand. When the scrollbar reaches the end of the vertical scroller, the grid fetches the next block. It avoids a long initial load. Set `enableInfiniteScrolling` and provide `InfiniteScrollService`.

Both need a fixed grid `height`.

```typescript
import { Component } from '@angular/core';
import { GridModule, VirtualScrollService } from '@syncfusion/ej2-angular-grids';

@Component({
  imports: [GridModule],
  providers: [VirtualScrollService],
  standalone: true,
  selector: 'app-root',
  template: `
    <ejs-grid [dataSource]="data" [enableVirtualization]="true" height="500px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  public data: object[] = [];
}
```

For infinite scrolling, swap in `InfiniteScrollService` and `[enableInfiniteScrolling]="true"`. See the virtual-scroll and infinite-scroll references for feature limits and remote data.

## Column Virtualization

Column virtualization renders only the columns in the viewport and lets the user scroll horizontally to the rest. Use it for grids with many columns. Combine it with row virtualization when you have both many rows and many columns: the grid then loads only visible rows and columns. Set `enableColumnVirtualization` together with `enableVirtualization`, and provide `VirtualScrollService`.

```html
<ejs-grid [dataSource]="data" [enableVirtualization]="true"
          [enableColumnVirtualization]="true" height="500px">
  <e-columns>
    <e-column *ngFor="let col of columns" [field]="col.field" [headerText]="col.headerText" width="120"></e-column>
  </e-columns>
</ejs-grid>
```

## Browser Height Limit in Virtual Scrolling

Browsers cap the scrollable height. The limit varies by browser and is roughly 10 million to 33 million pixels. A dataset large enough to exceed it cannot scroll fully with virtualization. Use server-side paging or split the data into segments.

## Custom Content Rendering

To show images or other complex content in a column, use a column template. Do not modify cells in `rowDataBound` or `queryCellInfo`. Those events run for every row and cell, which slows rendering and can leave elements in memory (memory leaks).

```html
<e-column field="Photo" headerText="Photo" width="100">
  <ng-template #template let-data>
    <img [src]="data.Photo" alt="Employee photo" width="32" height="32" />
  </ng-template>
</e-column>
```

## Optimized Resources with CRG

Loading the complete `ej2.min.js` script brings in every Syncfusion component and slows initial load. Use the Custom Resource Generator (CRG) to select only the components and modules you need. It produces scripts and CSS files for your application and reduces bundle size. This applies to script-based setups. In an Angular CLI project, import only the modules you use (for example `GridModule` and the services you provide).

## Update Cell Values Without Server Calls

For live data, call `setCellValue` to update a cell in the UI without a database round trip. The grid refreshes the cell immediately and keeps the data consistent.

```typescript
this.grid.setCellValue(10248, 'Freight', 42.5); // primary key value, field name, new value
```

The grid needs a column marked `isPrimaryKey="true"`.

## Server-Side Operations with Data Adaptors

The grid supports the OData, ODataV4, WebAPI and URL adaptors for server-side operations and CRUD. When you process data on the server, apply the operations in this order:

1. Filtering
2. Sorting
3. Aggregates
4. Paging
5. Grouping

This order keeps results consistent across combinations of operations.

## Large Dataset Serialization Errors

A large payload between client and server can fail with a `MaxJsonLength` error. Raise the limit on the server.

Web.config:

```xml
<configuration>
  <system.web.extensions>
    <scripting>
      <webServices>
        <jsonSerialization maxJsonLength="25000000"/>
      </webServices>
    </scripting>
  </system.web.extensions>
</configuration>
```

Server-side serializer:

```csharp
var serializer = new JavaScriptSerializer { MaxJsonLength = Int32.MaxValue };
```

## Multiple Grids and Change Detection

Slowness in pages with several grids and templates usually comes from Angular's default change detection, not from the grid. With many DOM elements, change detection triggered by every DOM event costs time.

- `Default` uses `CheckAlways`: change detection runs for all components continuously.
- `OnPush` uses `CheckOnce`: it runs only when specific updates occur (input change, event from the component, or an explicit request).

Set `OnPush` on the component that hosts the grids:

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { GridModule } from '@syncfusion/ej2-angular-grids';

@Component({
  imports: [GridModule],
  standalone: true,
  selector: 'app-grid',
  templateUrl: './grid.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class GridComponent {
  public data: object[] = [];
}
```

With `OnPush`, changes made outside an input or template event do not refresh the view. Call `ChangeDetectorRef.markForCheck()` after such updates. See the Angular documentation on OnPush change detection, `ApplicationRef` and change detection.

## Excel Export Limits

An Excel worksheet holds at most 1,048,576 records, so Excel is not suitable for millions of records. Export large datasets as CSV or another format built for large volumes. For data above the Excel limit, export in chunks or process the export on the server.
