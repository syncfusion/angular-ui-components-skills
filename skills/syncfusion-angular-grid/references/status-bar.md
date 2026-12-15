# Status Bar

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Enable the Status Bar](#enable-the-status-bar)
- [Built-in Panels](#built-in-panels)
- [Aggregates Panel](#aggregates-panel)
- [Value Formatting](#value-formatting)
- [Custom Panel](#custom-panel)
- [Access a Panel with getStatusPanel](#access-a-panel-with-getstatuspanel)
- [Troubleshooting](#troubleshooting)

## When to Use This Skill

Use this skill when you need to:
- **Show row counts** — Display total, filtered, or selected row counts below the grid
- **Show selection totals** — Display Avg, Min, Max, or Sum of the selected cells
- **Format panel values** — Change how a count or aggregate is displayed
- **Add custom information** — Render your own text or element in a panel
- **Read a panel at runtime** — Get a rendered panel by its key

## Overview

The Status Bar is an area under the grid that shows live grid information. Set `enableStatusBar` to `true` and describe the panels in `statusBarSettings.items`. Each item has a `key`, a `type`, and a `position`. The grid updates the panels when data, filtering, or selection changes.

Each panel is registered under its `key`. Use that key with `getStatusPanel(key)` to reach the panel at runtime.

## Enable the Status Bar

Set `[enableStatusBar]="true"` and list the panels in `[statusBarSettings]`. Provide `StatusBarService` in `providers`. Without it the panels do not render, and no error appears.

Each item in `statusBarSettings.items` takes these properties:

| Property | Purpose |
|---|---|
| `key` | Unique name for the panel. Used by `getStatusPanel(key)`. |
| `type` | Built-in type (`TotalRowCount`, `FilteredRowCount`, `TotalAndFilteredRowCount`, `SelectedRowCount`, `SelectedCellAggregates`) or `Custom`. |
| `position` | `Left`, `Center`, or `Right`. Sets the section of the Status Bar where the panel renders. |
| `statusPanelParams` | Optional settings for the panel, such as `aggregateFunctions`, `valueFormatter`, or `template`. |

The following example shows two panels on the right side. The grid pre-selects three rows on the first data bound so the selected count is visible.

```typescript
import { Component, ViewChild } from '@angular/core';
import {
  FilterService, FilterSettingsModel, GridComponent, GridModule,
  SelectionService, SortService, StatusBarService
} from '@syncfusion/ej2-angular-grids';
import { bookingData } from './datasource';

@Component({
  imports: [GridModule],
  providers: [FilterService, StatusBarService, SelectionService, SortService],
  standalone: true,
  selector: 'app-status-bar-grid',
  template: `
    <ejs-grid #grid [dataSource]="data" [enableStatusBar]="true" [statusBarSettings]="statusBarSettings"
              [allowFiltering]="true" [filterSettings]="filterSettings" [allowSorting]="true"
              [allowSelection]="true" [selectionSettings]="selectionSettings"
              [dataBound]="onDataBound" height="320px">
      <e-columns>
        <e-column field="BookingID" headerText="Booking ID" width="120" textAlign="Left" [isPrimaryKey]="true"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="160"></e-column>
        <e-column field="PropertyArea" headerText="Property Area" width="140"></e-column>
        <e-column field="BookingDate" headerText="Booking Date" width="140" format="yMd" textAlign="Right"></e-column>
        <e-column field="Location" headerText="Location" width="140"></e-column>
        <e-column field="PaymentAmount" headerText="Payment Amount" width="140" format="C2" textAlign="Right"></e-column>
        <e-column field="PaymentStatus" headerText="Payment Status" width="140"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class StatusBarGridComponent {
  @ViewChild('grid') grid!: GridComponent;
  data = bookingData;
  private isInitial = true;

  filterSettings: FilterSettingsModel = {
    type: 'Excel',
    columns: [{ field: 'PaymentStatus', operator: 'equal', value: 'Paid' }]
  };

  selectionSettings = { mode: 'Row', type: 'Multiple' };

  statusBarSettings = {
    items: [
      { key: 'filteredTotalRows', type: 'TotalAndFilteredRowCount', position: 'Right' },
      { key: 'selectedCount', type: 'SelectedRowCount', position: 'Right' }
    ]
  };

  // Arrow function keeps `this` bound to the component.
  onDataBound = (): void => {
    if (this.isInitial) {
      this.grid.selectRows([0, 2, 5]);
      this.isInitial = false;
    }
  };
}
```

Bootstrap the standalone component in `main.ts`:

```typescript
import { bootstrapApplication } from '@angular/platform-browser';
import { StatusBarGridComponent } from './app/status-bar-grid.component';

bootstrapApplication(StatusBarGridComponent).catch((err) => console.error(err));
```

## Built-in Panels

The grid reads each item in `statusBarSettings.items` and renders the matching panel in its `position` section.

| Type | Shows |
|---|---|
| `TotalRowCount` | Total number of rows in the grid. |
| `FilteredRowCount` | Number of rows after filtering. |
| `TotalAndFilteredRowCount` | Total and filtered row counts together. |
| `SelectedRowCount` | Number of selected rows. |
| `SelectedCellAggregates` | Aggregate values for the selected cells. Needs cell selection. |

Use `Left`, `Center`, and `Right` positions to spread panels across the bar. Give every panel a unique `key`. Two panels with the same key cannot be reached separately through `getStatusPanel`.

## Aggregates Panel

`SelectedCellAggregates` shows aggregate values for the selected numeric cells. The panel needs cell selection. Set `selectionSettings.mode` to `'Cell'` and select several cells. Set the functions to show in `statusPanelParams.aggregateFunctions`. The panel updates as the selection changes.

The following example shows `Avg`, `Max`, and `Max` for the selected cells. Add the `Selection`, `Filter`, `Sort`, and `Page` services that the grid uses. The `StatusBarService` provider is required.

```typescript
import { Component } from '@angular/core';
import {
  FilterService, FilterSettingsModel, GridModule, PageService,
  SelectionService, SortService, StatusBarService
} from '@syncfusion/ej2-angular-grids';
import { groceryProducts } from './datasource';

@Component({
  imports: [GridModule],
  providers: [FilterService, StatusBarService, PageService, SelectionService, SortService],
  standalone: true,
  selector: 'app-status-aggregates-grid',
  template: `
    <ejs-grid [dataSource]="data" [enableStatusBar]="true" [statusBarSettings]="statusBarSettings"
              [allowFiltering]="true" [filterSettings]="filterSettings" [allowSorting]="true"
              [allowPaging]="true" [allowSelection]="true" [selectionSettings]="selectionSettings"
              height="320px">
      <e-columns>
        <e-column field="ProductID" headerText="Product ID" width="120" textAlign="Right" [isPrimaryKey]="true"></e-column>
        <e-column field="ProductName" headerText="Product Name" width="160"></e-column>
        <e-column field="Category" headerText="Category" width="140"></e-column>
        <e-column field="PurchasePrice" headerText="Purchase Price" width="140" format="C2" textAlign="Right"></e-column>
        <e-column field="SellingPrice" headerText="Selling Price" width="140" format="C2" textAlign="Right"></e-column>
        <e-column field="AvailableStock" headerText="Available Stock" width="150" textAlign="Right"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class StatusAggregatesGridComponent {
  data = groceryProducts;
  filterSettings: FilterSettingsModel = { type: 'Excel' };

  // Cell selection is required for SelectedCellAggregates.
  selectionSettings = { mode: 'Cell', type: 'Multiple', cellSelectionMode: 'Box' };

  statusBarSettings = {
    items: [
      {
        key: 'selectedAgg',
        type: 'SelectedCellAggregates',
        position: 'Center',
        statusPanelParams: { aggregateFunctions: ['Avg', 'Max', 'Max'] }
      },
      { key: 'totalRows', type: 'TotalRowCount', position: 'Right' }
    ]
  };
}
```

Pick the functions that suit the numeric columns. The docs example mixes `Avg`, `Max`, and `Max`. Use any combination that reads clearly for the user.

## Value Formatting

Use `valueFormatter` in `statusPanelParams` to change how a panel shows its value. The formatter receives `{ value }` and returns a string. Use it for locale output, currency, or a unit suffix.

The formatter below uses `toLocaleString()`, so the count gets locale separators. It also appends a unit. Change the suffix to suit your data. Define the formatter as an arrow function property so the object literal can refer to it.

```typescript
import { Component } from '@angular/core';
import {
  FilterService, FilterSettingsModel, GridModule,
  SelectionService, SortService, StatusBarService
} from '@syncfusion/ej2-angular-grids';
import { bookingData } from './datasource';

@Component({
  imports: [GridModule],
  providers: [FilterService, StatusBarService, SelectionService, SortService],
  standalone: true,
  selector: 'app-status-format-grid',
  template: `
    <ejs-grid [dataSource]="data" [enableStatusBar]="true" [statusBarSettings]="statusBarSettings"
              [allowFiltering]="true" [filterSettings]="filterSettings" [allowSorting]="true"
              [allowSelection]="true" [selectionSettings]="selectionSettings" height="320px">
      <e-columns>
        <e-column field="BookingID" headerText="Booking ID" width="120" textAlign="Left" [isPrimaryKey]="true"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="160"></e-column>
        <e-column field="PropertyArea" headerText="Property Area" width="140"></e-column>
        <e-column field="PaymentAmount" headerText="Payment Amount" width="140" format="C2" textAlign="Right"></e-column>
        <e-column field="PaymentStatus" headerText="Payment Status" width="140"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class StatusFormatGridComponent {
  data = bookingData;
  filterSettings: FilterSettingsModel = { type: 'Excel' };
  selectionSettings = { mode: 'Row', type: 'Multiple' };

  // Receives { value } from the panel and returns the text to show.
  statusBarValueFormatter = (params: { value: number }): string =>
    params.value.toLocaleString() + ' K';

  statusBarSettings = {
    items: [
      {
        key: 'totalRows',
        type: 'TotalRowCount',
        position: 'Left',
        statusPanelParams: { valueFormatter: this.statusBarValueFormatter }
      },
      { key: 'selectedCount', type: 'SelectedRowCount', position: 'Center' }
    ]
  };
}
```

## Custom Panel

Use `type: 'Custom'` for a panel that shows your own content. Set `statusPanelParams.template` to a function. The grid calls it with a context object and inserts the returned `HTMLElement` into the bar. The context gives the grid counts, such as `totalCount` and `selectedCount`.

Return a plain DOM element created with `document.createElement`. The template is a plain function, not an Angular template, so it cannot use Angular bindings. Read every value from the context argument.

```typescript
import { Component } from '@angular/core';
import {
  FilterService, FilterSettingsModel, GridModule,
  SelectionService, SortService, StatusBarService
} from '@syncfusion/ej2-angular-grids';
import { groceryProducts } from './datasource';

@Component({
  imports: [GridModule],
  providers: [FilterService, StatusBarService, SelectionService, SortService],
  standalone: true,
  selector: 'app-status-custom-grid',
  template: `
    <ejs-grid [dataSource]="data" [enableStatusBar]="true" [statusBarSettings]="statusBarSettings"
              [allowFiltering]="true" [filterSettings]="filterSettings" [allowSorting]="true"
              [allowSelection]="true" [selectionSettings]="selectionSettings" height="320px">
      <e-columns>
        <e-column field="ProductID" headerText="Product ID" width="120" textAlign="Right" [isPrimaryKey]="true"></e-column>
        <e-column field="ProductName" headerText="Product Name" width="160"></e-column>
        <e-column field="Category" headerText="Category" width="140"></e-column>
        <e-column field="SellingPrice" headerText="Selling Price" width="140" format="C2" textAlign="Right"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class StatusCustomGridComponent {
  data = groceryProducts;
  filterSettings: FilterSettingsModel = { type: 'Excel' };
  selectionSettings = { mode: 'Row', type: 'Multiple' };

  statusBarSettings = {
    items: [
      {
        key: 'custom',
        type: 'Custom',
        position: 'Right',
        statusPanelParams: {
          template: (context: { totalCount: number }): HTMLElement => {
            const panel = document.createElement('div');
            panel.textContent = 'Total Data Count: ' + context.totalCount;
            panel.style.color = '#2563eb';
            return panel;
          }
        }
      },
      {
        key: 'selectionCount',
        type: 'Custom',
        position: 'Center',
        statusPanelParams: {
          template: (context: { selectedCount: number }): HTMLElement => {
            const panel = document.createElement('div');
            panel.textContent = 'Selected Rows: ' + context.selectedCount;
            panel.style.color = '#ef4444';
            return panel;
          }
        }
      }
    ]
  };
}
```

## Access a Panel with getStatusPanel

Call `getStatusPanel(key)` on the grid instance to reach a rendered panel by the `key` you set in `statusBarSettings.items`. Get the grid with `@ViewChild`, as described in [programmatic-api.md](programmatic-api.md). Call it after the grid renders, for example in `ngAfterViewInit` or in a `dataBound` handler.

```typescript
import { AfterViewInit, Component, ViewChild } from '@angular/core';
import { GridComponent, GridModule, StatusBarService } from '@syncfusion/ej2-angular-grids';
import { bookingData } from './datasource';

@Component({
  imports: [GridModule],
  providers: [StatusBarService],
  standalone: true,
  selector: 'app-status-access-grid',
  template: `
    <ejs-grid #grid [dataSource]="data" [enableStatusBar]="true" [statusBarSettings]="statusBarSettings" height="320px">
      <e-columns>
        <e-column field="BookingID" headerText="Booking ID" width="120" [isPrimaryKey]="true"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="160"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class StatusAccessGridComponent implements AfterViewInit {
  @ViewChild('grid') grid!: GridComponent;
  data = bookingData;

  statusBarSettings = {
    items: [{ key: 'totalRows', type: 'TotalRowCount', position: 'Right' }]
  };

  ngAfterViewInit(): void {
    // Returns the rendered panel registered under the key 'totalRows'.
    const panel = this.grid.getStatusPanel('totalRows');
    console.log('Total rows panel:', panel);
  }
}
```

## Troubleshooting

| Problem | Cause and fix |
|---|---|
| The Status Bar does not appear. | `enableStatusBar` is not `true`, or `StatusBarService` is missing from `providers`. Add both. |
| A panel is missing. | The `type` is misspelled, or the item is not inside `statusBarSettings.items`. Check the spelling against the built-in list. |
| `SelectedCellAggregates` shows nothing. | Cell selection is off. Set `selectionSettings.mode` to `'Cell'` and select cells. Row selection does not feed this panel. |
| `aggregateFunctions` has no effect. | The values are not in `statusPanelParams`. Put the array under `statusPanelParams.aggregateFunctions`, not on the item itself. |
| `getStatusPanel(key)` returns nothing. | The call ran before the grid rendered, or the key does not match an item. Call it in `ngAfterViewInit` and compare the key with `statusBarSettings.items`. |
| The formatter output is not used. | `valueFormatter` is set on the item instead of inside `statusPanelParams`. Move it. |
| A custom panel shows `[object HTMLDivElement]` or no text. | The template returned something other than a DOM element. Return an `HTMLElement` from `document.createElement`. |
| Panel values look stale. | The panel updates on data, filter, and selection changes. If a value looks wrong, check that the change went through the grid (for example, `[dataSource]` or grid methods) and not directly into a copy of the array. |
