# Smart Labels Reference

This reference covers the Smart Labels settings for the Angular Chart.

## Enable Smart Labels

Set `enableSmartLabels` on the chart and make the series data labels visible. The series data label is `marker.dataLabel`. The `dataLabel` property belongs to `MarkerSettings`, and the series exposes it as `marker`.

```typescript
public marker: Object = {
  dataLabel: {
    visible: true
  }
};
```

```html
<ejs-chart [enableSmartLabels]="true">
  <e-series-collection>
    <e-series [dataSource]="data" xName="x" yName="y" type="Column" [marker]="marker"></e-series>
  </e-series-collection>
</ejs-chart>
```

`enableSmartLabels` is `false` by default. Set it to `true` for the labels to avoid collisions.

## How Relocation Works

The series type decides which setting relocates its labels.

| Series | Setting that relocates labels | Result |
|--------|-------------------------------|--------|
| `StackingColumn`, `StackingColumn100`, `StackingBar`, `StackingBar100` | `labelIntersectAction` set to `RelocateVertically` or `RelocateHorizontally`. `enableSmartLabels` is not required. | Overlapping labels move in the chosen direction. |
| Other cartesian series | `enableSmartLabels` set to `true` on the chart. | The chart searches for a free position around the point, whatever the `labelIntersectAction` value. |

- On the four stacking types, `enableSmartLabels: true` also relocates overlapping labels. They move horizontally unless `labelIntersectAction` is `RelocateVertically`.
- On other series, `RelocateVertically` and `RelocateHorizontally` do not move labels unless `enableSmartLabels` is `true`.
- `enableSmartLabels` requires version 35.2.12 or later. Relocation on the stacking types requires 35.1.37 or later.

## Label Intersect Actions

| Action | Effect |
|--------|--------|
| `None` | Overlapping labels are all drawn. |
| `Hide` | Default. A label that overlaps another label is not drawn. |
| `Rotate90` | Overlapping labels are rotated by 90 degrees. |
| `RelocateVertically` | Moves overlapping labels up or down on the stacking column and bar types. |
| `RelocateHorizontally` | Moves overlapping labels left or right on the stacking column and bar types. |

When `enableSmartLabels` is `true`, every other cartesian series uses the [placement rules](#placement-rules) instead of this value.

## Placement Rules

These rules apply to series other than the four stacking types when `enableSmartLabels` is `true`.

1. A label keeps its default position when that position is free.
2. Otherwise the chart searches the positions Top, Bottom, Left, Right, Outer and Inner. Each search step uses a larger offset.
3. A relocated label gets a connector line when the gap between the label and its point is more than 12 px.
4. A label with a background or border colour is drawn as a shape with 4 px padding.
5. A label with no free position is not drawn.

## smartLabelSettings

```typescript
public marker: Object = {
  dataLabel: {
    visible: true,
    labelIntersectAction: 'RelocateVertically',
    smartLabelSettings: {
      background: '#ffffff',
      border: { color: '#666666', width: 1 },
      connectorLineStyle: { color: '#666666', width: 1, dashArray: '4,2' },
      pointerShape: 'Arrow',
      offset: 0.5,
      seriesOverlapAction: 'None'
    }
  }
};
```

| Property | Default | Notes |
|----------|---------|-------|
| `background` | `null` | Any CSS colour. Setting it makes the label a shape. |
| `border.color` | - | Border colour. |
| `border.width` | `1` | Border width in px. |
| `connectorLineStyle.color` | - | Set `'transparent'` to hide the line. |
| `connectorLineStyle.width` | - | Set `0` to hide the line. |
| `connectorLineStyle.dashArray` | - | Dash pattern such as `'4,2'`. |
| `pointerShape` | `'Arrow'` | `'None'` removes the pointer at the end of the connector. |
| `offset` | `0.5` | Value from 0 to 1. Documented for `RelocateVertically`. |
| `seriesOverlapAction` | `'None'` | `'Hide'` hides a label that overlaps any series element. The column or bar of the label's own point is excluded. |

## Range Series

For `RangeArea`, `SplineRangeArea`, `RangeStepArea` and `RangeColumn`:

- The upper label is placed above the range.
- The lower label is placed below the range.
- On an inverted axis, these sides swap.

## Stacking, Polar and Accumulation Charts

- `StackingColumn`, `StackingColumn100`, `StackingBar`, `StackingBar100`: use `labelIntersectAction` to relocate their labels. See [How Relocation Works](#how-relocation-works).
- PolarRadar charts do not relocate labels.
- Accumulation charts (pie, funnel, pyramid) have their own `enableSmartLabels`, which defaults to `true`. Read the accumulation chart skill for those settings.

## Interaction and Dynamic Data

- In Point and Cluster selection modes, highlight and selection apply to Smart Labels that have shapes.
- `addPoint`, `removePoint` and `setData` re-place pending labels after the redraw. No extra call is needed for the label placement.

## Example: Relocated Labels with Connector Lines

```typescript
import { Component } from '@angular/core';
import {
  ChartModule,
  ColumnSeriesService,
  CategoryService,
  DataLabelService
} from '@syncfusion/ej2-angular-charts';

@Component({
  selector: 'app-smart-label-demo',
  standalone: true,
  imports: [ChartModule],
  providers: [ColumnSeriesService, CategoryService, DataLabelService],
  template: `
    <ejs-chart [primaryXAxis]="primaryXAxis" [primaryYAxis]="primaryYAxis" [enableSmartLabels]="true">
      <e-series-collection>
        <e-series [dataSource]="data" xName="x" yName="y" type="Column" [marker]="marker"></e-series>
      </e-series-collection>
    </ejs-chart>
  `
})
export class SmartLabelDemoComponent {
  public primaryXAxis: Object = { valueType: 'Category' };
  public primaryYAxis: Object = { minimum: 0, maximum: 50 };

  public marker: Object = {
    dataLabel: {
      visible: true,
      labelIntersectAction: 'RelocateVertically',
      smartLabelSettings: {
        background: '#ffffff',
        border: { color: '#999999', width: 1 },
        connectorLineStyle: { color: '#999999', width: 1 },
        pointerShape: 'Arrow',
        seriesOverlapAction: 'Hide'
      }
    }
  };

  public data: Object[] = [
    { x: 'Jan', y: 35 },
    { x: 'Feb', y: 34 },
    { x: 'Mar', y: 33 },
    { x: 'Apr', y: 32 },
    { x: 'May', y: 31 }
  ];
}
```
