# Smart Labels Reference

This reference covers the Smart Labels settings for the Angular Chart. Use it with the main skill file.

## Enable Smart Labels

Smart Labels need two settings: the chart-level switch and a series-level action. The series data label is `marker.dataLabel`. The `dataLabel` property belongs to `MarkerSettings`, and the series exposes it as `marker`.

```typescript
public marker: Object = {
  dataLabel: {
    visible: true,
    labelIntersectAction: 'RelocateVertically'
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

## Label Intersect Actions

| Action | Effect |
|--------|--------|
| `None` | No collision handling. Labels can overlap. This is the default. |
| `Hide` | A colliding label is not drawn. |
| `Trim` | A colliding label is shortened to fit. |
| `RelocateVertically` | A colliding label moves up or down to a free position. |
| `RelocateHorizontally` | A colliding label moves left or right to a free position. |

## Placement Rules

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

## Excluded Series and Modes

- `StackingColumn`, `StackingColumn100`, `StackingBar` and `StackingBar100` keep the regular stacking path. Smart Labels do not apply to them.
- PolarRadar charts do not use Smart Labels.
- Accumulation charts (pie, funnel, pyramid) have their own `enableSmartLabels`, which defaults to `true`. Read the accumulation chart skill for those settings.

## Interaction and Dynamic Data

- In Point and Cluster selection modes, highlight and selection apply to Smart Labels that have shapes.
- `addPoint`, `removePoint` and `setData` re-place pending labels after the redraw. No extra call is needed for the label placement.
- The Angular way to call these methods on a series is unverified in this repository. Check the `syncfusion-angular-chart` skill's live data section before you write that code.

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

## Unverified Items

- The Angular wrapper binding for `[enableSmartLabels]` and `[marker]` follows the pattern used in the chart skill. Confirm it against the installed wrapper version.
- The `marker` input on `<e-series>` as the carrier of `dataLabel` is taken from the source path (`Series.marker`, then `MarkerSettings.dataLabel`). Confirm the Angular binding in the installed wrapper.
