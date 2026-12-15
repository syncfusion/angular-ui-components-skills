# Scrolling

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Width and Height](#width-and-height)
- [Responsive Parent Container](#responsive-parent-container)
- [Sticky Header](#sticky-header)
- [Scroll to Selected Row](#scroll-to-selected-row)
- [Hide Empty Scrollbar Placeholder](#hide-empty-scrollbar-placeholder)
- [Scrollbar at Top and Bottom](#scrollbar-at-top-and-bottom)
- [Virtual Scrolling](#virtual-scrolling)
- [Column Virtualization](#column-virtualization)
- [Browser Height Limit](#browser-height-limit)
- [Infinite Scrolling](#infinite-scrolling)
- [Infinite Scrolling Settings](#infinite-scrolling-settings)
- [Limitations](#limitations)

## When to Use This Skill

Use this skill when you need to:
- **Handle large datasets** — Efficiently display 10K+ rows with virtual scrolling
- **Virtual scrolling** — Render only visible rows for performance
- **Infinite scrolling** — Load more data as user scrolls down
- **Lazy loading** — Load data on demand during scroll
- **Scrolling events** — Hook into scroll lifecycle
- **Progressive data loading** — Implement pagination through scrolling
- **Memory optimization** — Reduce memory usage with large grids

## Overview

Scrolling modes optimize performance for large datasets. Virtual scrolling renders only visible rows, while infinite scrolling loads more data on scroll.

## Width and Height

Scrollbars appear when content exceeds the grid size. A vertical scrollbar shows when row height exceeds `height`. A horizontal scrollbar shows when column width exceeds `width`. Both default to `auto`.

```typescript
import { Component } from '@angular/core';
import { GridModule } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  template: `
    <ejs-grid [dataSource]="data" height="315" width="400">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  data = Array.from({ length: 50 }, (_, i) => ({ OrderID: 10000 + i, CustomerID: 'C' + i, ShipCity: 'Berlin' }));
}
```

## Responsive Parent Container

Set `height` and `width` to `100%` to fill the parent. The parent must have an explicit height, or the grid cannot size itself.

```html
<div style="height:380px;width:600px">
  <ejs-grid [dataSource]="data" height="100%" width="100%"> ... </ejs-grid>
</div>
```

## Sticky Header

Set `enableStickyHeader` to `true` to keep the header visible while a parent container scrolls. Give the grid no fixed height and put it in a scrolling parent.

```typescript
import { Component } from '@angular/core';
import { GridModule } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  template: `
    <div style="height:350px; overflow:auto">
      <ejs-grid [dataSource]="data" [enableStickyHeader]="true">
        <e-columns>
          <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
          <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
        </e-columns>
      </ejs-grid>
    </div>`
})
export class AppComponent {
  data = Array.from({ length: 80 }, (_, i) => ({ OrderID: 10000 + i, CustomerID: 'C' + i }));
}
```

## Scroll to Selected Row

Select a row with `selectionModule.selectRow(index)`. In `rowSelected`, set the content `scrollTop` to row height times index.

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent, GridModule } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  template: `
    <button (click)="select(80)">Select row 80</button>
    <ejs-grid #grid [dataSource]="data" height="300" (rowSelected)="rowSelected()">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') grid?: GridComponent;
  data = Array.from({ length: 200 }, (_, i) => ({ OrderID: 10000 + i, CustomerID: 'C' + i }));

  select(i: number): void {
    (this.grid as GridComponent).selectionModule.selectRow(i);
  }
  rowSelected(): void {
    const g = this.grid as GridComponent;
    const index = g.getSelectedRowIndexes()[0];
    const rowHeight = (g.getRows()[index] as HTMLElement).scrollHeight;
    (g.getContent().children[0] as HTMLElement).scrollTop = rowHeight * index;
  }
}
```

## Hide Empty Scrollbar Placeholder

When content is shorter than the grid, an empty scrollbar gutter remains. Call `hideScroll()` in `dataBound` to remove it.

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent, GridModule } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  template: `
    <ejs-grid #grid [dataSource]="data" height="315" width="100%" (dataBound)="dataBound()">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') grid?: GridComponent;
  data = [{ OrderID: 10248, CustomerID: 'VINET' }, { OrderID: 10249, CustomerID: 'TOMSP' }];
  dataBound(): void {
    (this.grid as any).hideScroll();
  }
}
```

## Scrollbar at Top and Bottom

Steps: add `<div id="scroller">` above the grid; in `created`, move it above the content; link the `onscroll` events of the scroller and the content; size the scroller to the content table width and update it on window resize.

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent, GridModule } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  template: `
    <div id="scroller" style="width:100%; overflow-x:auto"></div>
    <ejs-grid #grid [dataSource]="data" height="315" width="500" (created)="created()">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="150"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="200"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') grid?: GridComponent;
  data = Array.from({ length: 30 }, (_, i) => ({ OrderID: 10000 + i, CustomerID: 'C' + i, ShipName: 'Name ' + i, ShipCity: 'Berlin' }));

  created(): void {
    const g = this.grid as GridComponent;
    const scroller = document.getElementById('scroller') as HTMLDivElement;
    const content = g.getContent().firstElementChild as HTMLDivElement;
    const table = g.getContentTable() as HTMLTableElement;
    g.element.insertBefore(scroller, content.parentElement);
    scroller.onscroll = () => { content.scrollLeft = scroller.scrollLeft; };
    content.onscroll = () => { scroller.scrollLeft = content.scrollLeft; };
    const setScroller = () => {
      scroller.innerHTML = `<div style="width:${table.offsetWidth}px; height:18px"></div>`;
      scroller.style.height = content.scrollWidth <= content.clientWidth ? '0px' : '18px';
    };
    setScroller();
    window.onresize = setScroller;
  }
}
```

## Virtual Scrolling

Render only visible rows for performance:

Inject `VirtualScrollService`, set `enableVirtualization` to `true` and set a `height`. The grid renders only rows in the viewport and caches loaded data. `pageSettings.pageSize` sets how many records load per request.

```typescript
import { Component } from '@angular/core';
import { GridModule, VirtualScrollService } from '@syncfusion/ej2-angular-grids';

@Component({
  standalone: true,
  imports: [GridModule],
  providers: [VirtualScrollService],
  selector: 'app-virtual-scroll-grid',
  template: `
    <p style="padding: 10px; color: #666;">
      Virtual Scrolling: Efficiently handles thousands of rows
    </p>
    
    <ejs-grid [dataSource]="largeDataSet" 
              [enableVirtualization]="true"
              [pageSettings]="{ pageSize: 50 }"
              height="400">
      <e-columns>
        <e-column field="EmployeeID" headerText="ID" width="100"></e-column>
        <e-column field="FirstName" headerText="First Name" width="150"></e-column>
        <e-column field="LastName" headerText="Last Name" width="150"></e-column>
        <e-column field="Email" headerText="Email" width="200"></e-column>
        <e-column field="Salary" headerText="Salary" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class VirtualScrollGridComponent {
  largeDataSet = this.generateData(5000);

  generateData(count: number) {
    const firstNames = ['Nancy', 'Andrew', 'Janet', 'Margaret', 'Steven'];
    const lastNames = ['Davolio', 'Fuller', 'Leverling', 'Peacock', 'Buchanan'];
    const data = [];

    for (let i = 1; i <= count; i++) {
      data.push({
        EmployeeID: i,
        FirstName: firstNames[Math.floor(Math.random() * firstNames.length)],
        LastName: lastNames[Math.floor(Math.random() * lastNames.length)],
        Email: `emp${i}@example.com`,
        Salary: Math.floor(30000 + Math.random() * 70000)
      });
    }
    return data;
  }
}
```

### Virtual scrolling limitations

- Not compatible with batch editing, detail template, row template, rowspan, autofill or hierarchy grid.
- Copy-paste and drag-and-drop work only on rows in the viewport.
- Cell selection is not supported.
- Template columns with varying row heights are not supported.
- With remote data, group expand/collapse state is not kept.
- Content height is row height times record count, so features that change row height (text wrap) are unsupported. Set a uniform height with `.e-grid .e-row { height: 2em; }`.
- Aggregates and group totals cover only the current view.
- Set a static `height` on the grid or its parent. `100%` works only if the parent has a static height.

## Column Virtualization

Set `enableColumnVirtualization` to `true` and inject `VirtualScrollService`. The grid renders only columns in the viewport. Set every column `width` in pixels. A column without a width gets 200px.

```typescript
import { Component } from '@angular/core';
import { GridModule, VirtualScrollService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-column-virtual-grid',
  standalone: true,
  imports: [GridModule],
  providers: [VirtualScrollService],
  template: `
    <ejs-grid [dataSource]="data" height="290" [enableColumnVirtualization]="true" [pageSettings]="{ pageSize: 50 }">
      <e-columns>
        <e-column field="SNo" headerText="S.No" width="140" isPrimaryKey="true"></e-column>
        <e-column field="FIELD1" headerText="Field 1" width="120" textAlign="Right"></e-column>
        <e-column field="FIELD2" headerText="Field 2" width="120" textAlign="Right"></e-column>
        <!-- define the remaining columns the same way, each with a pixel width -->
      </e-columns>
    </ejs-grid>`
})
export class ColumnVirtualGridComponent {
  fields = Array.from({ length: 30 }, (_, i) => i + 1);
  data = Array.from({ length: 5000 }, (_, i) => {
    const row: any = { SNo: i + 1 };
    this.fields.forEach(n => (row['FIELD' + n] = Math.floor(Math.random() * 1000)));
    return row;
  });
}
```

Limitations:
- Column width must be in pixels, not percent.
- Column selection and fixed (frozen) positioning apply only to the viewport columns and reset when new columns load.
- Cell selection and Ctrl+Home / Ctrl+End are not supported.
- Works with column resize, reorder, auto-fit, print, clipboard and column menu (AutofitAll, Grouping).
- Not compatible with grouping, column spanning, batch editing, stacked header, row template, detail template, hierarchy grid or autofill.

## Browser Height Limit

Virtual content height is record count times `rowHeight`. Browsers cap element height (about 22,369,600px in Chrome and Firefox), so 1,000,000 rows at 30px exceed the cap. Options:

1. Load data in segments (for example 0.5 million rows) with Load Previous/Next Set buttons. Extend `UrlAdaptor.processQuery` to shift the `onPage` page index by the segment offset, and set `args.count` to the segment size in `beforeDataBound`. Filtering and sorting still apply to all data.
2. Lower `rowHeight` to fit more rows under the cap.
3. Use paging instead. Paging works with all other grid features and has no height cap.

## Infinite Scrolling

Inject `InfiniteScrollService`, set `enableInfiniteScrolling` to `true` and set a `height`. The grid loads a new block (`pageSize` rows) when the scrollbar nears the end. Without `pageSize`, the grid calculates it from the viewport and row height. The grid sends no new request when you revisit a loaded page.

```typescript
import { Component } from '@angular/core';
import { GridModule, InfiniteScrollService } from '@syncfusion/ej2-angular-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

@Component({
  selector: 'app-infinite-scroll-grid',
  standalone: true,
  imports: [GridModule],
  providers: [InfiniteScrollService],
  template: `
    <ejs-grid [dataSource]="dataManager" 
              [enableInfiniteScrolling]="true"
              [pageSettings]="{ pageSize: 20 }"
              height="400">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class InfiniteScrollGridComponent {
  dataManager = new DataManager({
    url: 'url',
    adaptor: new UrlAdaptor(),
    crossDomain: true
  });
}
```

## Infinite Scrolling Settings

Configure with `[infiniteScrollSettings]`:

| Property | Default | Purpose |
|---|---|---|
| `initialBlocks` | 3 | Blocks rendered on first load. Each block is one `pageSize`. |
| `enableCache` | false | Reuses loaded blocks and avoids repeat requests. |
| `maxBlocks` | 3 | Maximum cached blocks. The grid drops the oldest block when exceeded. |
| `enableCountLessMode` | false | Keeps requesting blocks when the server returns no total count. |

Change `initialBlocks` or `enableCache` at run time, then call `grid.refresh()`.

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent, GridModule, InfiniteScrollService, InfiniteScrollSettingsModel } from '@syncfusion/ej2-angular-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

@Component({
  selector: 'app-infinite-settings',
  standalone: true,
  imports: [GridModule],
  providers: [InfiniteScrollService],
  template: `
    <button (click)="setBlocks(5)">initialBlocks = 5</button>
    <button (click)="setCache(true)">Enable cache</button>
    <ejs-grid #grid [dataSource]="data" height="300" [enableInfiniteScrolling]="true"
              [pageSettings]="{ pageSize: 50 }" [infiniteScrollSettings]="settings">
      <e-columns>
        <e-column field="EmployeeID" headerText="Employee ID" textAlign="Right" width="100"></e-column>
        <e-column field="Employees" headerText="Employee Name" width="120"></e-column>
        <e-column field="Designation" headerText="Designation" width="100"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class InfiniteSettingsComponent {
  @ViewChild('grid') grid?: GridComponent;
  data = new DataManager({
    url: 'https://services.syncfusion.com/js/production/api/UrlDataSource',
    adaptor: new UrlAdaptor()
  });
  settings: InfiniteScrollSettingsModel = { enableCountLessMode: true, maxBlocks: 4 };

  setBlocks(n: number): void {
    const g = this.grid as GridComponent;
    g.infiniteScrollSettings.initialBlocks = n;
    g.refresh();
  }
  setCache(on: boolean): void {
    const g = this.grid as GridComponent;
    g.infiniteScrollSettings.enableCache = on;
    g.refresh();
  }
}
```

With `enableCountLessMode`, the grid requests blocks until the server returns no more records. Use it for services without a total count.

If a hierarchy grid or detail template is used with infinite scrolling and no `height`, the grid uses 300px. Set `height` explicitly.

## Limitations

- Browser element height limits the number of loadable records.
- Set a static `height` on the grid or parent. `100%` works only if the parent has a static height.
- Copy-paste and drag-and-drop work only on rows in the viewport.
- In cache mode, cell selection is not kept and group records cannot collapse.
- Lazy load grouping does not support cache mode. Infinite scrolling applies only to parent caption rows there.
- Aggregates and group totals cover only the current view. See Group with paging for full totals.
- `selectRow` and `selectRows` are not supported.
- Not compatible with batch editing, row spanning, column spanning, row template, row virtual scrolling or autofill.
- Row drag and drop: in cache mode the grid refreshes if the `tr` count exceeds the cache limit after a drop. With lazy load grouping it always refreshes. With remote data, drops change only the UI. Persist them in the `rowDrop` event, then refresh the grid.
