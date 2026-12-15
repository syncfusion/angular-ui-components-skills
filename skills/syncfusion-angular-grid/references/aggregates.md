# Aggregates

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Basic Aggregates](#basic-aggregates)
- [Footer Aggregates](#footer-aggregates)
- [Footer Aggregates with Column Virtualization](#footer-aggregates-with-column-virtualization)
- [Custom Aggregates](#custom-aggregates)
- [Group Aggregates](#group-aggregates)
- [Built-in Aggregate Types](#built-in-aggregate-types)
- [Where Values Are Shown](#where-values-are-shown)
- [Template Syntax with ng-template](#template-syntax-with-ng-template)
- [Multiple Aggregates for a Column](#multiple-aggregates-for-a-column)
- [Related Topics](#related-topics)

## When to Use This Skill

Use this skill when you need to:
- **Display summary statistics** — Show sum, average, count, min, max for numeric columns
- **Financial reporting** — Display totals, subtotals, and aggregate calculations for financial data
- **Group summaries** — Show aggregates at group level with expandable group rows
- **Footer summaries** — Display aggregate totals at the bottom of the grid
- **Custom aggregation** — Implement custom aggregate functions beyond built-in ones
- **Multi-level aggregation** — Combine aggregates across multiple grouping levels
- **Analytics display** — Present statistical summaries alongside detailed data
- **Budget tracking** — Calculate running totals, spend summaries, and variance calculations

## Overview

Aggregates display summary information (sum, average, count, etc.) for numeric columns. Use them for financial data, statistics, and analytics.

## Basic Aggregates

Display aggregate summary rows:

```typescript
import { Component } from '@angular/core';
import { GridModule, AggregateService, PageService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-aggregates-grid',
  standalone: true,
  imports: [GridModule],
  providers: [AggregateService, PageService],
  template: `
    <ejs-grid [dataSource]="data" [allowPaging]="true">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Quantity" headerText="Quantity" type="number" width="100"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
      
      <e-aggregates>
        <e-aggregate>
          <e-columns>
            <e-column field="Quantity" type="Sum" footerTemplate="Total: ${Sum}"></e-column>
            <e-column field="Freight" type="Sum" footerTemplate="Total: ${Sum}"></e-column>
          </e-columns>
        </e-aggregate>
      </e-aggregates>
    </ejs-grid>
  `
})
export class AggregatesGridComponent {
  data = [
    { OrderID: 10248, CustomerName: 'VINET', Quantity: 5, Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', Quantity: 10, Freight: 11.61 },
    { OrderID: 10250, CustomerName: 'HANAR', Quantity: 8, Freight: 65.83 }
  ];
}
```

## Footer Aggregates

Display aggregate values in footer rows:

```typescript
import { Component } from '@angular/core';
import { GridModule, AggregateService, PageService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-footer-aggregate-grid',
  standalone: true,
  imports: [GridModule],
  providers: [AggregateService, PageService],
  template: `
    <ejs-grid [dataSource]="data" [allowPaging]="true">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Quantity" headerText="Quantity" type="number" width="100"></e-column>
        <e-column field="UnitPrice" headerText="Unit Price" type="number" format="C2" width="120"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
      
      <e-aggregates>
        <e-aggregate>
          <e-columns>
            <e-column field="Quantity" type="Sum" footerTemplate="Sum: ${Sum}"></e-column>
            <e-column field="Quantity" type="Average" footerTemplate="Avg: ${Average}"></e-column>
            <e-column field="Freight" type="Sum" footerTemplate="Total: ${Sum}"></e-column>
          </e-columns>
        </e-aggregate>
      </e-aggregates>
    </ejs-grid>
  `
})
export class FooterAggregateGridComponent {
  data = [
    { OrderID: 10248, CustomerName: 'VINET', Quantity: 5, UnitPrice: 10, Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', Quantity: 10, UnitPrice: 15, Freight: 11.61 },
    { OrderID: 10250, CustomerName: 'HANAR', Quantity: 8, UnitPrice: 12, Freight: 65.83 }
  ];
}
```

## Custom Aggregates

Create custom aggregate functions:

```typescript
import { Component } from '@angular/core';
import { GridModule, AggregateService, PageService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-custom-aggregate-grid',
  standalone: true,
  imports: [GridModule],
  providers: [AggregateService, PageService],
  template: `
    <ejs-grid [dataSource]="data" [allowPaging]="true">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Quantity" headerText="Quantity" type="number" width="100"></e-column>
        <e-column field="UnitPrice" headerText="Unit Price" type="number" format="C2" width="120"></e-column>
      </e-columns>
      
      <e-aggregates>
        <e-aggregate>
          <e-columns>
            <e-column field="Quantity" type="Custom" 
                      footerTemplate="Median: ${Custom}" [customAggregate]="medianValue">
            </e-column>
          </e-columns>
        </e-aggregate>
      </e-aggregates>
    </ejs-grid>
  `
})
export class CustomAggregateGridComponent {
  data = [
    { OrderID: 10248, CustomerName: 'VINET', Quantity: 5, UnitPrice: 10 },
    { OrderID: 10249, CustomerName: 'TOMSP', Quantity: 10, UnitPrice: 15 },
    { OrderID: 10250, CustomerName: 'HANAR', Quantity: 8, UnitPrice: 12 },
    { OrderID: 10251, CustomerName: 'VICTE', Quantity: 12, UnitPrice: 20 }
  ];

  // Custom aggregate: Median value
  medianValue(data: any[]): number {
    const values = data
      .map((item: any) => item.Quantity)
      .sort((a, b) => a - b);
    const mid = Math.floor(values.length / 2);
    return values.length % 2 ? values[mid] : (values[mid - 1] + values[mid]) / 2;
  }
}
```
## Footer Aggregates with Column Virtualization

Column virtualization renders only visible columns to improve performance. Footer aggregates calculate on the entire dataset and stay visible while scrolling horizontally.

### Simple Setup

```typescript
import { Component } from '@angular/core';
import {
  GridModule,
  AggregateService,
  PageService,
  VirtualScrollService
} from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-aggregates-grid',
  standalone: true,
  imports: [GridModule],
  providers: [AggregateService, PageService, VirtualScrollService],
  template: `
    <ejs-grid [dataSource]="data" [allowPaging]="true" [enableColumnVirtualization]="true">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Quantity" headerText="Quantity" type="number" width="100"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
      
      <e-aggregates>
        <e-aggregate>
          <e-columns>
            <e-column field="Quantity" type="Sum" footerTemplate="Total: ${Sum}"></e-column>
            <e-column field="Freight" type="Sum" footerTemplate="Total: ${Sum}"></e-column>
          </e-columns>
        </e-aggregate>
      </e-aggregates>
    </ejs-grid>
  `
})
export class AggregatesGridComponent {
  data = [
    { OrderID: 10248, CustomerName: 'VINET', Quantity: 5, Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', Quantity: 10, Freight: 11.61 },
    { OrderID: 10250, CustomerName: 'HANAR', Quantity: 8, Freight: 65.83 }
  ];
}
```

### Key Points

- **Enable column virtualization:** Set `[enableColumnVirtualization]="true"`
- **Inject VirtualScroll module:** Add `VirtualScrollService` to providers
- **Aggregates work normally:** Define footer aggregates as usual
- **Scrolling:** Footer stays visible and shows correct aggregate values

## Built-in Aggregate Types

Set `type` on an aggregate column. The template variable uses the type name in lower case with the template syntax below (`data.sum`, `data.truecount`), or `${Sum}` in string templates.

| Type | Result |
|------|--------|
| `Sum` | Total of all values |
| `Average` | Mean of all values |
| `Min` | Smallest value |
| `Max` | Largest value |
| `Count` | Number of records |
| `TrueCount` | Number of true values |
| `FalseCount` | Number of false values |

Pass an array of types to show several values for one column (see Multiple Aggregates).

## Where Values Are Shown

By default, aggregate values appear in the footer, group footer and group caption cells. Choose the location with these properties:

- `footerTemplate`: grid footer cell.
- `groupFooterTemplate`: group footer cell.
- `groupCaptionTemplate`: group caption cell.

Directives used to configure aggregates:

- `e-aggregates`: root container for all aggregate definitions.
- `e-aggregate`: one aggregate row. It can hold several columns.
- `e-columns`: wraps the aggregate column definitions.
- `e-column`: one aggregate for a `field` and `type`. `format` formats number and date values.

Inject `AggregateService` in `providers` to enable the feature. Group aggregates also need `GroupService`.

Data source behavior:
- Local data: values are calculated over the whole loaded dataset.
- Remote data with paging: footer values cover only the records on the current page.

## Template Syntax with ng-template

This example shows a group footer sum and a group caption max with `ng-template`. Template names are `#footerTemplate`, `#groupFooterTemplate` and `#groupCaptionTemplate`. The context variable holds the value under the type name (`data.sum`, `data.max`).

```typescript
import { Component, OnInit } from '@angular/core';
import { AggregateService, GridModule, GroupService, GroupSettingsModel, PageService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [AggregateService, GroupService, PageService],
  template: `
    <ejs-grid [dataSource]="data" height="290px" [allowGrouping]="true" [allowPaging]="true" [groupSettings]="groupOptions">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
        <e-column field="OrderDate" headerText="Order Date" format="yMd" width="120"></e-column>
        <e-column field="Freight" format="C2" width="150"></e-column>
        <e-column field="ShipCountry" headerText="Ship Country" width="150"></e-column>
      </e-columns>
      <e-aggregates>
        <e-aggregate>
          <e-columns>
            <e-column field="Freight" type="sum">
              <ng-template #groupFooterTemplate let-data>Sum: {{ data.sum }}</ng-template>
            </e-column>
            <e-column field="Freight" type="max">
              <ng-template #groupCaptionTemplate let-data>Max: {{ data.max }}</ng-template>
            </e-column>
          </e-columns>
        </e-aggregate>
      </e-aggregates>
    </ejs-grid>
  `
})
export class AppComponent implements OnInit {
  public data?: Object[];
  public groupOptions: GroupSettingsModel = { showDropArea: false, columns: ['ShipCountry'] };

  ngOnInit(): void {
    this.data = []; // load your orders here
  }
}
```

To format dates in a footer, import `CommonModule` and use the pipe: `Max: {{ data.max | date: 'dd/MM/yyyy' }}`. For boolean columns use `type="truecount"` and read `data.truecount`.

## Multiple Aggregates for a Column

Set `type` to an array to show several values in one cell. Use the `aggregates` property instead of directives:

```typescript
import { Component, OnInit } from '@angular/core';
import { AggregateService, GridModule, GroupService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [AggregateService, GroupService],
  template: `
    <ejs-grid [dataSource]="data" height="280px" [allowPaging]="true" [aggregates]="aggregates">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
        <e-column field="Freight" format="C2" width="150"></e-column>
        <e-column field="ShipCountry" headerText="Ship Country" width="150"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class AppComponent implements OnInit {
  public data?: Object[];
  public aggregates = [
    {
      columns: [
        {
          type: ['Sum', 'Max', 'Min'],
          field: 'Freight',
          columnName: 'Freight',
          format: 'C2',
          footerTemplate: 'Sum: ${Sum}, Min:${Min}, Max:${Max}'
        }
      ]
    }
  ];

  ngOnInit(): void {
    this.data = []; // load your orders here
  }
}
```

## Related Topics

The source page links to separate docs for custom aggregates, reactive aggregates, and group and caption aggregates. The Custom Aggregates and column virtualization sections above are not covered by the aggregates overview page. Check them against those pages before relying on them.

## Group Aggregates

Display aggregates within grouped rows:

```typescript
import { Component } from '@angular/core';
import { GridModule, GroupSettingsModel, GroupService, AggregateService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-group-aggregate-grid',
  standalone: true,
  imports: [GridModule],
  providers: [GroupService, AggregateService],
  template: `
    <ejs-grid [dataSource]="data" 
              [allowGrouping]="true"
              [groupSettings]="groupSettings">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
        <e-column field="Quantity" headerText="Quantity" type="number" width="100"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
      
      <e-aggregates>
        <e-aggregate>
          <e-columns>
            <e-column field="Quantity" type="Sum" groupFooterTemplate="Total: ${Sum}"></e-column>
            <e-column field="Freight" type="Sum" groupFooterTemplate="Total: ${Sum}"></e-column>
          </e-columns>
        </e-aggregate>
      </e-aggregates>
    </ejs-grid>
  `
})
export class GroupAggregateGridComponent {
  groupSettings: GroupSettingsModel = {
    columns: ['ShipCity']
  };

  data = [
    { OrderID: 10248, CustomerName: 'VINET', ShipCity: 'Reims', Quantity: 5, Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', ShipCity: 'München', Quantity: 10, Freight: 11.61 },
    { OrderID: 10250, CustomerName: 'HANAR', ShipCity: 'Rio de Janeiro', Quantity: 8, Freight: 65.83 },
    { OrderID: 10251, CustomerName: 'VICTE', ShipCity: 'Rio de Janeiro', Quantity: 12, Freight: 41.34 }
  ];
}
```

> Template prop determines where the aggregate appears in the group:
> - `groupFooterTemplate` → rendered in the **footer row** of each group (below group rows)
> - `groupCaptionTemplate` → rendered in the **caption row** of each group (at the top of the group)
> - `footerTemplate` → rendered in the **overall grid footer** (not per group — do not use this for group summaries)
