---
name: syncfusion-angular-webgl
description: Use WebGL Boost to render large datasets in the Syncfusion Angular Chart. Use this skill when users ask about WebGL rendering, GPU acceleration, boosting chart performance, rendering large data sets, boostSettings, boostThreshold, seriesThreshold, useGPUTranslation, chunkSize, pixelRatio, boostStateChanged, boostFallback, or falling back to SVG when WebGL is unavailable in ejs-chart for Angular.
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
  category: "Data Visualization"
---

# Implementing WebGL Boost in Angular Chart

WebGL Boost is an opt-in module that draws large cartesian series with WebGL instead of SVG. The chart keeps SVG for everything else. Boost keeps the same interactions on boosted series: hover, tooltip, crosshair, selection, highlight, legend selection and point drag. If WebGL is not available, the chart falls back to SVG and stays usable.

## When to Use This Skill

- **Large data sets:** Line, scatter or column charts with thousands of points that render slowly in SVG
- **Frame rate:** Charts that update often and need smooth redraws
- **Tuning:** Changing when Boost turns on, or the GPU and pixel settings
- **Fallback handling:** Detecting when a series is drawn with SVG, or when WebGL fails
- **Export:** Exporting or printing a boosted chart

## Component Overview

Boost needs three things:

1. The `Boost` module injected with the chart.
2. `boostSettings.enable` set to `true`.
3. A boostable series type with enough points. Each series compares its point count with `boostThreshold`.

Boost is not used for trendlines and indicators, stock charts, `enableCanvas`, PolarRadar, `pointColorMapping`, visible marker data labels, `showNormalDistribution`, category, datetime-category or logarithmic x-axes, and y-axes that are not Double.

## API Reference

| Property or event | Level | Type | Default | Purpose |
|-------------------|-------|------|---------|---------|
| `boostSettings.enable` | Chart | boolean | `false` | Must be `true` to use WebGL |
| `boostSettings.seriesThreshold` | Chart | number | `50` | When this many series exist, all boostable series are boosted |
| `boostSettings.useGPUTranslation` | Chart | boolean | `true` | GPU translation for the Line and Scatter fast path |
| `boostSettings.chunkSize` | Chart | number | `3000` | Points per frame when building the hover index. A value of 0 or less uses 3000 |
| `boostSettings.pixelRatio` | Chart | number | `null` | Canvas pixel ratio. `null` uses `window.devicePixelRatio` |
| `boostThreshold` | Series | number | `5000` | Point count at which the series is boosted. `0` disables Boost for that series |
| `boostStateChanged` | Event | `(args)` | - | Fires when a series changes between SVG and WebGL. Args: `series`, `isBoosted`, `reason` |
| `boostFallback` | Event | `(args)` | - | Fires when the chart falls back to SVG. Args: `reason`, `message` |

State reasons for `boostStateChanged`: `Disabled`, `UnsupportedFeature`, `BelowThreshold`, `Threshold`, `SeriesThreshold`, `NoWebGL`, `ContextLost`, `GPUMemory`.

Fallback reasons for `boostFallback`: `NoWebGL`, `ContextLost`, `GPUMemory`.

## Quick Start

> **Pending wrapper support.** The Boost properties and events are in the chart source, but they are not yet in `api.json`. The Angular wrapper is generated from `api.json`, so it may not expose `boostSettings`, `boostThreshold`, `boostStateChanged` or `boostFallback`. See the Notes section before using this example.

```typescript
import { Component } from '@angular/core';
import {
  ChartModule,
  LineSeriesService,
  CategoryService,
  DataLabelService
} from '@syncfusion/ej2-angular-charts';

@Component({
  selector: 'app-webgl-chart',
  standalone: true,
  imports: [ChartModule],
  providers: [LineSeriesService, CategoryService, DataLabelService],
  template: `
    <ejs-chart
      [primaryXAxis]="primaryXAxis"
      [boostSettings]="boostSettings"
      (boostStateChanged)="onBoostStateChanged($event)"
      (boostFallback)="onBoostFallback($event)">
      <e-series-collection>
        <e-series
          [dataSource]="data"
          xName="x"
          yName="y"
          type="Line"
          [boostThreshold]="5000">
        </e-series>
      </e-series-collection>
    </ejs-chart>
  `
})
export class WebglChartComponent {
  public primaryXAxis: Object = { valueType: 'Double' };

  public boostSettings: Object = {
    enable: true,
    seriesThreshold: 50,
    useGPUTranslation: true,
    chunkSize: 3000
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

## Common Patterns

### Pattern 1: Boost only large series

Keep `enable` on and set `boostThreshold` per series. Small series stay in SVG.

```html
<e-series [dataSource]="smallData" type="Line" [boostThreshold]="0"></e-series>
<e-series [dataSource]="largeData" type="Line" [boostThreshold]="5000"></e-series>
```

**When:** One series is large and another must keep SVG detail.

### Pattern 2: Track the rendering path

```typescript
public onBoostStateChanged(args: any): void {
  if (args.reason === 'NoWebGL' || args.reason === 'ContextLost') {
    console.warn('Boost unavailable for', args.series.name);
  }
}
```

**When:** You need to report which renderer is in use.

## Notes and Pitfalls

- **Pending wrapper support.** The boost properties and events are not yet in `api.json`. Check the installed `@syncfusion/ej2-angular-charts` typings for `boostSettings` and `boostStateChanged` before you rely on them in Angular. If they are missing, Boost cannot be configured from the Angular template in this version.
- **Module injection.** Boost is an opt-in module. The source exports the `Boost` class, but this skill has not verified the Angular service name to inject for it. Check the installed package for the Angular export before adding it to `providers`.
- **Enable flag.** Injecting the module is not enough. `boostSettings.enable` must be `true`.
- **Event args type.** The source types `boostFallback` reasons as `NoWebGL` or `ContextLost`. The state reasons also include `GPUMemory`. Handle all three in code.
- **Level of detail.** Only Line series that are sorted by x with no gaps, and that have at least 20000 rows, use level of detail.
- **Still SVG.** Trendlines, indicators, stock charts and the other cases listed above stay in SVG. Boost does not change them.
- **Interactions.** Hover, tooltip, crosshair, selection, highlight, legend selection and point drag work on boosted series.
- **Export.** Export and print include the WebGL snapshot.

## Reference Documentation

For the full property reference, the boostable series list and the event details, read [references/webgl-boost.md](references/webgl-boost.md).
