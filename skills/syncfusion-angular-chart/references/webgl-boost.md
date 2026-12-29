# WebGL Boost Reference

This reference covers the WebGL Boost settings for the Angular Chart.

> WebGL Boost requires version 36.1.28 or later of `@syncfusion/ej2-angular-charts`.

## Enabling Boost

Boost has three parts. All three are needed.

1. Add `BoostService` from `@syncfusion/ej2-angular-charts` to the component `providers`.
2. Set `boostSettings.enable` to `true`.
3. Use a boostable series with at least `boostThreshold` points.

## boostSettings

```typescript
public boostSettings: Object = {
  enable: true,
  seriesThreshold: 50,
  useGPUTranslation: true,
  chunkSize: 3000,
  pixelRatio: null
};
```

| Property | Default | Meaning |
|----------|---------|---------|
| `enable` | `false` | Turns Boost on. Required. |
| `seriesThreshold` | `50` | When the chart has at least this many series, every boostable series is boosted. |
| `useGPUTranslation` | `true` | Uses GPU translation for the Line and Scatter fast path. |
| `chunkSize` | `3000` | Number of points processed per frame when the hover index is built. A value of 0 or less uses 3000. |
| `pixelRatio` | `null` | Canvas pixel ratio. `null` uses `window.devicePixelRatio`. |

## Series boostThreshold

`boostThreshold` is set on each series. It defaults to `5000`.

| Value | Effect |
|-------|--------|
| `5000` (default) | Boost the series when it has at least 5000 points. |
| `0` | Never boost this series. |
| Other number | Boost the series when it has at least that many points. |

```html
<e-series [dataSource]="data" type="Scatter" [boostThreshold]="10000"></e-series>
```

## Boostable Series Types

Line, StepLine, Spline, Scatter, Column, Bar, Area, StepArea, SplineArea, RangeColumn, Hilo, RangeArea, RangeStepArea, SplineRangeArea, Bubble, Candle, HiloOpenClose, Histogram, Waterfall, Pareto, StackingColumn, StackingColumn100, StackingBar, StackingBar100, StackingArea, StackingArea100, StackingStepArea, StackingLine, StackingLine100, MultiColoredLine, MultiColoredArea.

## Series That Stay in SVG

- Trendlines and indicators
- Stock charts
- `enableCanvas`
- PolarRadar charts
- `pointColorMapping`
- Visible marker data labels
- `showNormalDistribution`
- Category, datetime-category and logarithmic x-axes
- Y-axes that are not Double
- Some drag and error-bar cases

## Typed Array Data

For large numeric data, bind one object of columns instead of an array of row objects. The chart reads the typed arrays directly, so no object is created for each point.

```typescript
public data: Object = this.createData(1000000);

private createData(count: number): Object {
  const x = new Float64Array(count);
  const y = new Float64Array(count);
  for (let i = 0; i < count; i++) {
    x[i] = i;
    y[i] = Math.sin(i / 500);
  }
  return { x, y };
}
```

```html
<e-series [dataSource]="data" xName="x" yName="y" type="Line"></e-series>
```

- `xName` and `yName` are the names of the columns in the object.
- Every property of the object must be an array or a typed array. If the lengths differ, the shortest column sets the row count.
- For a `DateTime` axis, store milliseconds since the epoch.
- Use `NaN` for an empty value.

## Events

### boostStateChanged

Fires when a series moves between SVG and WebGL.

```typescript
public onBoostStateChanged(args: any): void {
  console.log(args.series.name, args.isBoosted, args.reason);
}
```

| Argument | Meaning |
|----------|---------|
| `series` | The series that changed state. |
| `isBoosted` | `true` when the series is drawn with WebGL. |
| `reason` | One of `Disabled`, `UnsupportedFeature`, `BelowThreshold`, `Threshold`, `SeriesThreshold`, `NoWebGL`, `ContextLost`, `GPUMemory`. |

### boostFallback

Fires when the chart falls back to SVG, or when it draws fewer points to stay within the GPU memory budget.

```typescript
public onBoostFallback(args: any): void {
  console.warn(args.reason, args.message);
}
```

| Argument | Meaning |
|----------|---------|
| `reason` | One of `NoWebGL`, `ContextLost`, `GPUMemory`. |
| `message` | A text description of the fallback. |

The chart stays usable in every case. See [Fallback Behaviour](#fallback-behaviour).

## Fallback Behaviour

- **No WebGL:** The browser has no WebGL support. All series use SVG.
- **Context lost:** The browser drops the WebGL context. The chart falls back to SVG and stays usable.
- **GPU memory:** The data exceeds the GPU memory budget. The chart draws fewer points and stays on WebGL.

## Interaction and Export

- Hover, tooltip, crosshair, selection, highlight, legend selection and point drag work on boosted series.
- Export and print include the WebGL snapshot.

## Level of Detail

Level of detail applies only when all of these hold:

- The series type is Line.
- The data is sorted by x.
- The data has no gaps.
- The data has at least 20000 rows.

## Full Example

```typescript
import { Component } from '@angular/core';
import {
  ChartModule,
  LineSeriesService,
  BoostService
} from '@syncfusion/ej2-angular-charts';

@Component({
  selector: 'app-webgl-full',
  standalone: true,
  imports: [ChartModule],
  providers: [LineSeriesService, BoostService],
  template: `
    <ejs-chart
      [primaryXAxis]="primaryXAxis"
      [primaryYAxis]="primaryYAxis"
      [boostSettings]="boostSettings"
      (boostStateChanged)="onBoostStateChanged($event)"
      (boostFallback)="onBoostFallback($event)">
      <e-series-collection>
        <e-series [dataSource]="data" xName="x" yName="y" type="Line" [boostThreshold]="5000" name="Signal"></e-series>
      </e-series-collection>
    </ejs-chart>
  `
})
export class WebglFullComponent {
  public primaryXAxis: Object = { valueType: 'Double' };
  public primaryYAxis: Object = { valueType: 'Double' };

  public boostSettings: Object = {
    enable: true,
    seriesThreshold: 50,
    useGPUTranslation: true,
    chunkSize: 3000,
    pixelRatio: null
  };

  public data: Object[] = Array.from({ length: 50000 }, (_, i) => ({
    x: i,
    y: Math.sin(i / 200) * 100
  }));

  public onBoostStateChanged(args: any): void {
    console.log(args.series.name, args.isBoosted, args.reason);
  }

  public onBoostFallback(args: any): void {
    console.warn(args.reason, args.message);
  }
}
```
