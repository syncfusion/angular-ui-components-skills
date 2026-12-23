# Axis Break in Angular Charts

Axis breaks collapse an unused or large empty range on an axis into a small visual gap. Use them when a few values are much larger than the rest, so smaller values stay readable on the same chart.

## Table of Contents

- [Properties](#properties)
- [Basic Configuration](#basic-configuration)
- [Break Line Types](#break-line-types)
- [Appearance Customization](#appearance-customization)
- [Repeating Axis Breaks](#repeating-axis-breaks)
- [DateTime Axis](#datetime-axis)
- [Best Practices](#best-practices)
- [Common Issues](#common-issues)

## Properties

Configure breaks through the `breaks` array on an axis such as `primaryXAxis` or `primaryYAxis`. No extra module needs to be injected.

| Property | Type | Default | Description |
|---|---|---|---|
| `enable` | boolean | `false` | Enables the break. When `false`, the range stays on the axis. |
| `start` | number / Date / string | `null` | Start of the hidden range. On a DateTime axis it accepts a `Date`, an ISO string, or a timestamp. |
| `end` | number / Date / string | `null` | End of the hidden range. Must be greater than `start`. |
| `gap` | number | `10` | Width in pixels of the gap between the two axis segments. `0` joins the segments with only the marker lines. |
| `lineType` | `'Wave'` \| `'ZigZag'` \| `'Straight'` \| `'Curve'` \| `'None'` | `'Wave'` | Shape of the two marker lines at the edges of the gap. |
| `amplitude` | number | `4` | Height in pixels of a wave or zigzag. Ignored for `Straight`, `Curve`, and `None`. |
| `frequency` | number | `null` | Number of waves or zigzag peaks across the plot area. When `null`, one cycle per 20 px is used. |
| `fill` | string | `null` | Fill color of the gap. `null` or transparent removes the gap: the series is clipped and the chart background covers labels and markers. When set, the fill is drawn above the series at `opacity`. |
| `opacity` | number | `0.9` | Opacity of the gap fill. Applies only when `fill` is set. |
| `border` | `{ color, width }` | `{ color: null, width: 1 }` | Stroke of the marker lines. A `null` color uses the theme's axis line color. |
| `isRepeat` | boolean | `false` | Repeats the break at a fixed interval. |
| `repeatEvery` | number | `null` | Interval between repeats in axis units. On a DateTime axis the value is in milliseconds. |
| `repeatUntil` | number | `null` | Last value at which a repeat may start. When `null`, the break repeats up to the axis maximum. |

## Basic Configuration

Set `enable`, `start`, `end`, and `gap` on a break.

```typescript
import { Component, OnInit } from '@angular/core';
import { ChartModule, CategoryService, ColumnSeriesService, LegendService, TooltipService } from '@syncfusion/ej2-angular-charts';

@Component({
  imports: [ChartModule],
  providers: [CategoryService, ColumnSeriesService, LegendService, TooltipService],
  standalone: true,
  selector: 'app-container',
  template: `<ejs-chart id="chart-container" [title]='title' [primaryXAxis]='primaryXAxis' [primaryYAxis]='primaryYAxis' [legendSettings]='legendSettings' [tooltip]='tooltip'>
    <e-series-collection>
      <e-series [dataSource]='chartData' type='Column' xName='month' yName='sales' name='Sales' fill='#4F46E5'></e-series>
    </e-series-collection>
  </ejs-chart>`
})
export class AppComponent implements OnInit {
  public primaryXAxis?: Object;
  public primaryYAxis?: Object;
  public chartData?: Object[];
  public title?: string;
  public legendSettings?: Object;
  public tooltip?: Object;

  ngOnInit(): void {
    this.chartData = [
      { month: 'Jan', sales: 20 },
      { month: 'Feb', sales: 35 },
      { month: 'Mar', sales: 90 },
      { month: 'Apr', sales: 110 },
      { month: 'May', sales: 130 },
      { month: 'Jun', sales: 145 }
    ];
    this.primaryXAxis = { valueType: 'Category', title: 'Month' };
    this.primaryYAxis = {
      title: 'Sales',
      minimum: 0,
      maximum: 150,
      interval: 20,
      breaks: [
        { enable: true, start: 40, end: 80, gap: 12 }
      ]
    };
    this.title = 'Axis Break';
    this.legendSettings = { visible: false };
    this.tooltip = { enable: true };
  }
}
```

The remaining examples show only the `primaryYAxis` object; the component, providers, and series stay the same.

## Break Line Types

Use `lineType`, `amplitude`, and `frequency` to shape the marker lines.

```typescript
this.primaryYAxis = {
  title: 'Sales',
  minimum: 0,
  maximum: 150,
  interval: 20,
  breaks: [
    {
      enable: true,
      start: 40,
      end: 80,
      gap: 12,
      lineType: 'ZigZag',   // 'Wave' | 'ZigZag' | 'Straight' | 'Curve' | 'None'
      amplitude: 6,
      frequency: 10
    }
  ]
};
```

## Appearance Customization

Use `fill`, `opacity`, and `border` to style the gap and its marker lines.

```typescript
this.primaryYAxis = {
  title: 'Sales',
  minimum: 0,
  maximum: 150,
  interval: 20,
  breaks: [
    {
      enable: true,
      start: 40,
      end: 80,
      gap: 12,
      lineType: 'Wave',
      fill: '#FCE7F3',
      opacity: 0.9,
      border: { color: '#FF4081', width: 2 }
    }
  ]
};
```

## Repeating Axis Breaks

Use `isRepeat`, `repeatEvery`, and `repeatUntil` to repeat a break at a fixed interval. The example hides 30–40, 70–80, 110–120, and so on up to `repeatUntil`.

```typescript
this.primaryYAxis = {
  title: 'Sales',
  minimum: 0,
  maximum: 150,
  interval: 20,
  breaks: [
    {
      enable: true,
      start: 30,
      end: 40,
      gap: 8,
      isRepeat: true,
      repeatEvery: 40,
      repeatUntil: 120
    }
  ]
};
```

## DateTime Axis

On a `DateTime` axis, `start` and `end` accept a `Date`, an ISO string, or a timestamp. `repeatEvery` is in milliseconds.

```typescript
this.primaryXAxis = {
  valueType: 'DateTime',
  breaks: [
    { enable: true, start: new Date(2024, 0, 10), end: new Date(2024, 0, 20), gap: 10 }
  ]
};
```

## Best Practices

- Always set `enable: true`; the default is `false`.
- Keep `end` greater than `start`, and keep the range inside the axis `minimum` and `maximum`.
- Set `fill` when readers should still see the content behind the gap; leave it `null` to cut the range out cleanly.
- Pass `border.color` explicitly when the theme's axis line color has low contrast with the `fill`.
- Break only ranges that hold no data points, so no values are hidden.

## Common Issues

| Symptom | Cause | Fix |
|---|---|---|
| No break appears | `enable` is `false`, or `start`/`end` is `null` | Set `enable: true` with numeric `start` and `end`. |
| Break is ignored | `end` is not greater than `start` | Swap or correct the values. |
| Marker lines are flat | `lineType` is `Straight` or `None`, or `amplitude` is `0` | Use `Wave` or `ZigZag` with an `amplitude` above `0`. |
| Repeats do not appear | `isRepeat` is `false` or `repeatEvery` is `null` | Set both; `repeatEvery` is in milliseconds on DateTime axes. |

## See Also

- [Axes and Layout](axes-and-layout.md)
