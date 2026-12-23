# Empty Points (Null y and Null x Values)

This reference covers empty point handling on Cartesian charts in Syncfusion Angular Chart (EJ2 36.1.1): the `mode` setting for empty **y** values, the `xValueMode` and `xValueText` settings for empty **x** values, and how `mode: 'Drop'` removes categories from a Category axis.

## Table of Contents
- [Where the Settings Go](#where-the-settings-go)
- [Property Table](#property-table)
- [mode: Empty y Values](#mode-empty-y-values)
- [xValueMode: Empty x Values](#xvaluemode-empty-x-values)
- [How mode and xValueMode Interact](#how-mode-and-xvaluemode-interact)
- [Category Axis Only](#category-axis-only)
- [mode Drop Removes Categories](#mode-drop-removes-categories)
- [Complete Sample](#complete-sample)
- [Expected Output](#expected-output)
- [Updating at Runtime](#updating-at-runtime)
- [Removing the Settings](#removing-the-settings)
- [Common Mistakes](#common-mistakes)
- [API Links](#api-links)

## Where the Settings Go

All empty point settings live on the series: `series[].emptyPointSettings`, type `EmptyPointSettingsModel` (imported from `@syncfusion/ej2-angular-charts`). They are not axis or chart properties.

```html
<e-series [dataSource]="data" type="Column" xName="month" yName="sales" [emptyPointSettings]="emptyPoint"></e-series>
```

No extra module is needed. You still need the series service (for example `ColumnSeriesService`) and `CategoryService` for a Category axis.

## Property Table

| Property | Type | Default | Values | Applies to |
|---|---|---|---|---|
| `mode` | `EmptyPointMode` | `'Gap'` | `'Gap'`, `'Zero'`, `'Drop'`, `'Average'` | Points whose **y** is `null`, `undefined` or `NaN` |
| `xValueMode` | `EmptyXValueMode` | `'Gap'` | `'Gap'`, `'Drop'`, `'Show'` | Points whose **x** is `null` or `undefined` (Category axis only) |
| `xValueText` | `string` | `''` | Any text | Axis label for null-x points; used only when `xValueMode` is `'Show'` |
| `fill` | `string` | `''` | Any CSS color | Fill of empty points |
| `border` | `BorderModel` | `{ color: '', width: 0 }` | Border settings | Border of empty points |

## mode: Empty y Values

| Value | Behaviour |
|---|---|
| `'Gap'` (default) | The point is not drawn and the series breaks at it. |
| `'Zero'` | The point is drawn with y = 0. |
| `'Average'` | The point is drawn with the average of its neighbours. |
| `'Drop'` | The point is hidden and not joined to its neighbours. On a Category or DateTimeCategory axis the category can also be removed (see [mode Drop Removes Categories](#mode-drop-removes-categories)). |

## xValueMode: Empty x Values

These values only take effect when `primaryXAxis.valueType` is `'Category'`.

| Value | Behaviour |
|---|---|
| `'Gap'` (default) | All null-x points share one blank category slot. The series breaks there and the points are not drawn. This is the same as earlier versions, so existing charts do not change. |
| `'Drop'` | Null-x points are removed. No category slot is created. |
| `'Show'` | Null-x points are drawn with their y-values in one category labelled `xValueText`. All null-x points on the axis share that category. |

Details for `'Show'`:
- If `xValueText` is empty, the axis label is blank.
- The tooltip shows `xValueText` as the x value. A shared tooltip lists every null-x point in that category.
- The point aria-label and `${point.x}` in `accessibility.accessibilityDescriptionFormat` use `xValueText`. If `xValueText` is empty they show `null` or `undefined`.

## How mode and xValueMode Interact

| xValueMode | Effect of `mode` on a null-x point |
|---|---|
| `'Gap'` | `mode` does not apply. |
| `'Drop'` | `mode` does not apply. |
| `'Show'` | If the null-x point also has an empty y, it follows `mode`. Its `xValueText` category is kept even with `mode: 'Drop'`. |

## Category Axis Only

- `xValueMode` and `xValueText` work only when `primaryXAxis.valueType` is `'Category'`.
- On Double, DateTime, DateTimeCategory and Logarithmic axes they are ignored. A null-x point is skipped and the line stays continuous.
- They are not available for Polar, Radar, Chart3D, AccumulationChart or StockChart.
- They are not available on technical indicators. In EJ2 36.1.1 `emptyPointSettings` exists on `Series` only.

## mode Drop Removes Categories

On a Category or DateTimeCategory axis, `mode: 'Drop'` works like this:
- The empty-y point is hidden and is not joined to its neighbours.
- A category is removed from the axis only when **every** visible series with `mode: 'Drop'` on that axis is empty there. One valid value in any of those series keeps the category.
- The remaining categories close up. No blank slot is left.
- For side-by-side Column, Bar, RangeColumn, StackingColumn and StackingBar series, the remaining columns in a category close the gap and are centred on it. A series with `mode` `'Gap'`, `'Zero'` or `'Average'` keeps its slot.
- Category removal does not happen when the axis has `isIndexed: true`, in Polar or Radar series, or in StockChart.
- Switching back to `mode: 'Gap'` and calling `dataBind()` restores the categories.

## Complete Sample

```typescript
import { Component, ViewChild } from '@angular/core';
import {
  ChartModule,
  ChartComponent,
  ColumnSeriesService,
  CategoryService,
  TooltipService,
  EmptyPointSettingsModel
} from '@syncfusion/ej2-angular-charts';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [ChartModule],
  providers: [ColumnSeriesService, CategoryService, TooltipService],
  template: `
    <button (click)="useDrop()">Drop null x</button>
    <button (click)="useShow()">Show null x</button>
    <ejs-chart #chart id="chart-container" [primaryXAxis]="primaryXAxis" [tooltip]="tooltip" title="Monthly Sales">
      <e-series-collection>
        <e-series
          [dataSource]="data"
          type="Column"
          xName="month"
          yName="sales"
          name="Sales"
          [emptyPointSettings]="emptyPoint">
        </e-series>
      </e-series-collection>
    </ejs-chart>
  `
})
export class AppComponent {
  @ViewChild('chart') public chart?: ChartComponent;

  public data: Object[] = [
    { month: 'Jan', sales: 35 },
    { month: null, sales: 28 },
    { month: 'Mar', sales: 34 },
    { month: 'Apr', sales: null },
    { month: 'May', sales: 40 }
  ];

  public primaryXAxis: Object = { valueType: 'Category' };
  public tooltip: Object = { enable: true };

  public emptyPoint: EmptyPointSettingsModel = {
    mode: 'Gap',
    xValueMode: 'Show',
    xValueText: 'Unknown',
    fill: '#9e9e9e'
  };

  // Option 1: assign a new object (Angular change detection updates the series).
  public useShow(): void {
    this.emptyPoint = { mode: 'Gap', xValueMode: 'Show', xValueText: 'Unknown', fill: '#9e9e9e' };
  }

  // Option 2: set the property on the chart instance and call dataBind().
  public useDrop(): void {
    if (this.chart) {
      this.chart.series[0].emptyPointSettings!.xValueMode = 'Drop';
      this.chart.dataBind();
    }
  }
}
```

## Expected Output

Column series on a Category axis with the sample data above:

| mode | xValueMode | xValueText | Axis labels | Columns |
|---|---|---|---|---|
| Gap | Gap | – | Jan, (blank), Mar, Apr, May | Jan, Mar, May |
| Gap | Show | 'Unknown' | Jan, Unknown, Mar, Apr, May | Jan, Unknown (28), Mar, May |
| Gap | Drop | – | Jan, Mar, Apr, May | Jan, Mar, May |
| Drop | Show | 'Unknown' | Jan, Unknown, Mar, May | Jan, Unknown (28), Mar, May |

## Updating at Runtime

- Assign a new object to the bound property, as in `useShow()` above.
- Or set `chart.series[0].emptyPointSettings.xValueMode` through `@ViewChild` and call `chart.dataBind()`, as in `useDrop()`. The categories are rebuilt.
- `addPoint` and `removePoint` work with null-x points.

## Removing the Settings

To return to the default behaviour, set the values back to their defaults:

```typescript
this.emptyPoint = { mode: 'Gap', xValueMode: 'Gap', xValueText: '' };
```

Or remove the `[emptyPointSettings]` binding from `<e-series>`. The defaults (`mode: 'Gap'`, `xValueMode: 'Gap'`) then apply.

## Common Mistakes

| Mistake | Fix |
|---|---|
| Putting `xValueMode` on `primaryXAxis` or directly on `<e-series>` | Put it inside `emptyPointSettings`. |
| Using `xValueMode` on a Double, DateTime, DateTimeCategory or Logarithmic axis | Use `valueType: 'Category'`. On other axes it is ignored. |
| Setting `xValueText` without `xValueMode: 'Show'` | `xValueText` is used only with `'Show'`. |
| Forgetting `CategoryService` in `providers` | Add `CategoryService` together with the series service. |
| Expecting `mode` to affect null-x points in `'Gap'` or `'Drop'` | `mode` applies to null-x points only with `xValueMode: 'Show'`. |
| Expecting `mode: 'Drop'` to remove a category while another Drop series has a value there | A category is removed only when every visible Drop series is empty there. |

## API Links

- [EmptyPointSettingsModel](https://ej2.syncfusion.com/angular/documentation/api/chart/emptyPointSettingsModel/) (lists `mode`, `fill`, `border`; `xValueMode` and `xValueText` are not yet listed there)
- [EmptyPointMode](https://ej2.syncfusion.com/angular/documentation/api/chart/emptyPointMode/)
- [Series emptyPointSettings](https://ej2.syncfusion.com/angular/documentation/api/chart/seriesModel/#emptypointsettings)
- [Axis valueType](https://ej2.syncfusion.com/angular/documentation/api/chart/axisModel/#valuetype)
