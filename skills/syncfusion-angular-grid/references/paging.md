# Paging

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Enable Pagination](#enable-pagination)
- [Page Settings](#page-settings)
- [Page Size Dropdown](#page-size-dropdown)
- [Page Size, Page Count and Current Page](#page-size-page-count-and-current-page)
- [Pager Template](#pager-template)
- [Programmatic Navigation and Pager Methods](#programmatic-navigation-and-pager-methods)
- [Pager at the Top](#pager-at-the-top)
- [Query String](#query-string)
- [Paging Events](#paging-events)
- [Pager Component Events](#pager-component-events)

## When to Use This Skill

Use this skill when you need to:
- **Display large datasets** — Split data into manageable pages
- **Improve performance** — Load and display only current page
- **User navigation** — Provide page navigation controls
- **Configure pager** — Set page size, positioning, and behavior
- **Handle paging events** — Respond to page changes
- **Custom paging** — Implement server-side pagination
- **Pager styling** — Customize pager appearance

## Overview

Paging displays a limited number of rows per page and provides navigation controls. This improves performance and user experience with large datasets.

> **CSS Requirement:** The Pager (page number buttons, navigation arrows, page-size dropdown) relies on `@syncfusion/ej2-angular-grids/styles/material.css`. If this import is missing from your CSS file, the pager will render without any styling. Always include the full set of CSS imports — see [Getting Started CSS Imports](getting-started.md#css-imports) for the complete list.

## Enable Pagination

Inject `PageService` in `providers` and set `allowPaging` to `true`. The pager renders at the bottom of the grid.

Enable paging with default settings:

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-paging-grid',
  template: `
    <ejs-grid [dataSource]="data" [allowPaging]="true">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class PagingGridComponent {
  data = [
    { OrderID: 10248, CustomerName: 'VINET', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', Freight: 11.61 },
    // ... more data
  ];
}
```

## Page Settings

Configure pagination with custom settings:

```typescript
import { Component } from '@angular/core';
import { PageSettingsModel } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-page-settings-grid',
  template: `
    <ejs-grid [dataSource]="data" 
              [allowPaging]="true"
              [pageSettings]="pageSettings">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class PageSettingsGridComponent {
  pageSettings: PageSettingsModel = {
    pageSize: 15,              // Rows per page
    pageCount: 5,              // Page buttons to show
    currentPage: 1,            // Initial page
    enableQueryString: true    // Query string support
  };

  data = [
    { OrderID: 10248, CustomerName: 'VINET', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', Freight: 11.61 },
    // ... 100+ more entries
  ];
}
```

## Page Size Dropdown

Set `pageSizes` to show a dropdown in the pager. Use `true` for the default list or an array of strings for custom options:

```typescript
import { Component } from '@angular/core';
import { PageSettingsModel } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-pager-modes-grid',
  template: `
    <p>Dropdown with custom page sizes</p>
    <ejs-grid [dataSource]="data" 
              [allowPaging]="true"
              [pageSettings]="pageSettings">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class PagerModesGridComponent {
  pageSettings: PageSettingsModel = {
    pageSize: 12,
    pageSizes: ['5', '10', '12', '20', '50', 'All']  // Dropdown options; 'All' renders every record on one page
  };

  data = [
    { OrderID: 10248, CustomerName: 'VINET' },
    { OrderID: 10249, CustomerName: 'TOMSP' },
    // ... more data
  ];
}
```

`pageSizes` accepts a boolean or an array of strings. Setting it to `true` shows a dropdown with `['All', '5', '10', '15', '20']`. The `All` option renders all records on one page. Use `pageSizes: ['5', '10', '15', '20', 'All']` for custom options.

> Add `providers: [PageService]` to the component. Without it the pager does not render.

### pageSettings defaults

| Property | Purpose | Default |
|---|---|---|
| `pageSize` | Rows per page | 12 |
| `pageCount` | Page links shown in the pager | 8 |
| `currentPage` | Active page | 1 |
| `pageSizes` | Page size dropdown (`true` or string array) | false |
| `enableQueryString` | Adds the current page to the URL as a query string, so users can bookmark or share a page | false |

## Page Size, Page Count and Current Page

Change `pageSettings` properties at run time to update the pager. The grid re-renders on each change.

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent, GridModule, PageService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [PageService],
  template: `
    <button (click)="update()">Size 5, count 3, page 2</button>
    <button (click)="toggleQuery()">Toggle query string</button>
    <ejs-grid #grid [dataSource]="data" [allowPaging]="true" height="250">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') grid?: GridComponent;
  data = Array.from({ length: 100 }, (_, i) => ({ OrderID: 10000 + i, CustomerID: 'C' + i }));

  update(): void {
    const g = this.grid as GridComponent;
    g.pageSettings.pageSize = 5;
    g.pageSettings.pageCount = 3;
    g.pageSettings.currentPage = 2;
  }
  toggleQuery(): void {
    const g = this.grid as GridComponent;
    g.pageSettings.enableQueryString = !g.pageSettings.enableQueryString;
  }
}
```

## Pager Template

Replace the default pager with `#pagerTemplate`. The template context (`let-data`) exposes `currentPage`, `pageSize`, `pageCount`, `totalPages` and `totalRecordsCount`.

```typescript
import { Component, ViewEncapsulation } from '@angular/core';
import { GridModule, PageService, PageSettingsModel } from '@syncfusion/ej2-angular-grids';
import { NumericTextBoxModule, ChangeEventArgs } from '@syncfusion/ej2-angular-inputs';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, NumericTextBoxModule],
  providers: [PageService],
  encapsulation: ViewEncapsulation.None,
  template: `
    <ejs-grid [dataSource]="data" [allowPaging]="true" [pageSettings]="pageSettings">
      <ng-template #pagerTemplate let-data>
        <div class="e-pagertemplate">
          <ejs-numerictextbox format="###.##" step="1" min="1" [max]="data.totalPages"
            [value]="data.currentPage" (change)="change($event)" width="200px"></ejs-numerictextbox>
          <span class="e-pagenomsg" style="margin-left:30px">
            {{ data.currentPage }} of {{ data.totalPages }} pages ({{ data.totalRecordsCount }} items)
          </span>
        </div>
      </ng-template>
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  data = Array.from({ length: 60 }, (_, i) => ({ OrderID: 10000 + i, CustomerID: 'C' + i }));
  pageSettings: PageSettingsModel = { pageSize: 5 };
  change(args: ChangeEventArgs): void {
    this.pageSettings = { ...this.pageSettings, currentPage: args.value as number };
  }
}
```

## Programmatic Navigation and Pager Methods

- `grid.pagerModule.goToPage(n)` moves to page `n`.
- `grid.getPager()` returns the pager `HTMLElement` for custom styling or DOM changes.
- `grid.calculatePageSizeByParentHeight(height)` returns a page size that fits the given parent height. Assign it to `pageSettings.pageSize` to avoid empty space or extra scrolling.

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent, GridModule, PageService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [PageService],
  template: `
    <button (click)="go()">Go to page 3</button>
    <button (click)="fit()">Fit page size to 400px</button>
    <ejs-grid #grid [dataSource]="data" [allowPaging]="true">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') grid?: GridComponent;
  data = Array.from({ length: 100 }, (_, i) => ({ OrderID: 10000 + i, CustomerID: 'C' + i }));

  go(): void {
    (this.grid as GridComponent).pagerModule.goToPage(3);
  }
  fit(): void {
    const g = this.grid as GridComponent;
    g.pageSettings.pageSize = g.calculatePageSizeByParentHeight('400');
    console.log(g.getPager());
  }
}
```

## Pager at the Top

The pager renders at the bottom by default. Move the `.e-gridpager` element in `dataBound` on first load. Insert it before the group drop area, the toolbar or the header, whichever exists.

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent, GridModule, PageService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [PageService],
  template: `
    <ejs-grid #grid [dataSource]="data" [allowPaging]="true" [pageSettings]="{ pageSizes: true, pageSize: 12 }"
              height="268px" (dataBound)="dataBound()">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') grid?: GridComponent;
  data = Array.from({ length: 100 }, (_, i) => ({ OrderID: 10000 + i, CustomerID: 'C' + i }));
  private first = true;

  dataBound(): void {
    if (!this.first) { return; }
    this.first = false;
    const g = this.grid as any;
    const pager = g.element.querySelector('.e-gridpager');
    let top;
    if (g.allowGrouping || g.toolbar) {
      top = g.allowGrouping
        ? g.element.querySelector('.e-groupdroparea')
        : g.element.querySelector('.e-toolbar');
    } else {
      top = g.element.querySelector('.e-gridheader');
    }
    g.element.insertBefore(pager, top);
  }
}
```

## Query String

Set `pageSettings.enableQueryString` to `true` to add the current page to the URL as a query string. This keeps the page state and makes a page easy to share. This example toggles it with a switch:

```typescript
import { Component, ViewChild } from '@angular/core';
import { SwitchModule } from '@syncfusion/ej2-angular-buttons';
import { GridComponent, GridModule, PageService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, SwitchModule],
  providers: [PageService],
  template: `
    <div style="padding: 20px 0">
      <label>Enable/Disable Query String</label>
      <ejs-switch id="switch" [(checked)]="enableQuery" (change)="toggleQueryString()"></ejs-switch>
    </div>
    <ejs-grid #grid [dataSource]="data" [allowPaging]="true">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="90"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') grid?: GridComponent;
  enableQuery = false;
  data = Array.from({ length: 60 }, (_, i) => ({ OrderID: 10000 + i, CustomerID: 'C' + i }));

  toggleQueryString(): void {
    (this.grid as GridComponent).pageSettings.enableQueryString = this.enableQuery;
  }
}
```

## Paging Events

Respond to page changes:

```typescript
import { Component } from '@angular/core';
import { PageEventArgs } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-paging-events-grid',
  template: `
    <div style="padding: 10px; background-color: #f0f0f0;">
      <p>Current Page: {{ currentPage }}, Total Pages: {{ totalPages }}</p>
    </div>
    <ejs-grid [dataSource]="data" 
              [allowPaging]="true"
              [pageSettings]="{ pageSize: 10 }"
              (actionComplete)="onPageChanged($event)">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class PagingEventsGridComponent {
  currentPage = 1;
  totalPages = 1;

  data = [
    { OrderID: 10248, CustomerName: 'VINET' },
    { OrderID: 10249, CustomerName: 'TOMSP' },
    // ... more data (50+ rows)
  ];

  onPageChanged(args: PageEventArgs) {
    if (args.requestType === 'paging') {
      console.log('Page changed to:', args.currentPage);
      this.currentPage = args.currentPage || 1;
    }
  }
}
```

The grid has two main events for paging:

- `actionBegin` fires before a paging action, such as a page change or page size change. Use it to customize or control the action.
- `actionComplete` fires after the action finishes. Use it to update the UI.

Both receive `PageEventArgs`. For paging, `requestType` is `'paging'`. The documented examples read `currentPage` in both events and `previousPage` in `actionBegin`. Check `requestType` first, because the same events fire for sorting, filtering and editing. The source page does not document cancelling a page change through `args.cancel`, so this file does not recommend it.

This example shows a message before and after a page change:

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { GridComponent, GridModule, PageEventArgs, PageService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [PageService],
  template: `
    <p id="message1">{{ message1 }}</p>
    <p id="message">{{ message }}</p>
    <ejs-grid #grid [dataSource]="data" [allowPaging]="true" [pageSettings]="initialPage"
              (actionBegin)="onActionBegin($event)" (actionComplete)="onActionComplete($event)">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="90"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
        <e-column field="Freight" headerText="Freight" textAlign="Right" format="C2" width="90"></e-column>
        <e-column field="OrderDate" headerText="Order Date" textAlign="Right" format="yMd" width="120"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public initialPage?: object;
  @ViewChild('grid') grid?: GridComponent;
  public message?: string;
  public message1?: string;

  ngOnInit(): void {
    this.data = Array.from({ length: 60 }, (_, i) => ({
      OrderID: 10000 + i, CustomerID: 'C' + i, Freight: 10 + i, OrderDate: new Date(1996, 6, 4 + (i % 20))
    }));
    this.initialPage = { pageSize: 5 };
  }

  onActionBegin({ requestType, currentPage, previousPage }: PageEventArgs) {
    if (requestType === 'paging') {
      this.message = (currentPage as string) > (previousPage as string)
        ? `You are going to switch to page ${parseInt(currentPage as string, 10) + 1}`
        : `You are going to switch to page ${previousPage}`;
    }
  }

  onActionComplete(args: PageEventArgs) {
    if (args.requestType === 'paging') {
      this.message1 = 'Now you are in page ' + args.currentPage;
    }
  }
}
```

The message logic above follows the source sample. Its page numbers are not reliable in every case, so use `args.currentPage` in `actionComplete` when you need the final page.

## Pager Component Events

During paging, the pager component raises three events:

- `created`: the pager is created.
- `click`: a numeric item in the pager is clicked.
- `dropDownChanged`: a page size is chosen in the page size dropdown.

The source page names these events but gives no argument types or sample. Check the Pager API before relying on their arguments.

## See Also

- Group with paging
- Changing the loading indicator in the Angular Grid
