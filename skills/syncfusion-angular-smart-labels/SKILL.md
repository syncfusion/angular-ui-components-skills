---
name: syncfusion-angular-smart-labels
description: Implement Smart Labels in the Syncfusion Angular Chart to avoid overlapping data labels on cartesian series. Use this skill when users ask about data label collisions, overlapping labels, label relocation, label connector lines, enableSmartLabels, labelIntersectAction, smartLabelSettings, RelocateVertically, RelocateHorizontally, hiding labels that overlap other series, or label placement in ejs-chart for Angular.
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
  category: "Data Visualization"
---

# Implementing Smart Labels in Angular Chart

Smart Labels move, hide or trim data labels of cartesian series when they collide. The chart keeps each label at its default position when that position is free. When it is not, the chart tries other positions, draws a connector line to the point, or does not draw the label.

## When to Use This Skill

- **Overlapping labels:** Dense columns, bars or scatter points produce labels that overlap each other
- **Label relocation:** Move colliding labels vertically or horizontally, with connector lines
- **Label hiding:** Hide labels that collide with other labels or with other series
- **Label styling:** Give relocated labels a background, a border, or a connector line style
- **Dynamic data:** Re-place labels after `addPoint`, `removePoint` or `setData`

## Component Overview

Smart Labels have two levels of setting:

- **Chart level:** `enableSmartLabels` turns the collision logic on for the whole chart.
- **Series level:** `marker.dataLabel` holds the series data label settings. Its `labelIntersectAction` chooses the action for the series, and its `smartLabelSettings` styles relocated labels.

The series data label is `marker.dataLabel`, not `dataLabel` directly on the series. The `dataLabel` property belongs to `MarkerSettings`, and the series exposes that object as `marker`.

Smart Labels apply to cartesian series only. See the notes for the excluded types.

## API Reference

| Property | Level | Type | Default | Purpose |
|----------|-------|------|---------|---------|
| `enableSmartLabels` | Chart | boolean | `false` | Turns on collision avoidance for cartesian data labels |
| `marker.dataLabel` | Series | DataLabelSettings | - | Data label settings for the series |
| `marker.dataLabel.labelIntersectAction` | Series | string | `'None'` | `'None'`, `'Hide'`, `'Trim'`, `'RelocateVertically'` or `'RelocateHorizontally'` |
| `marker.dataLabel.smartLabelSettings` | Series | SmartLabelSettings | - | Styling for relocated labels |
| `smartLabelSettings.background` | Series | string | `null` | Background colour. A label with a background or border is drawn as a shape |
| `smartLabelSettings.border` | Series | object | width `1` | Border `color` and `width` |
| `smartLabelSettings.connectorLineStyle` | Series | object | - | Connector line `color`, `width`, `dashArray`. Use `color: 'transparent'` or `width: 0` to hide it |
| `smartLabelSettings.pointerShape` | Series | string | `'Arrow'` | `'Arrow'` or `'None'` |
| `smartLabelSettings.offset` | Series | number | `0.5` | Value from 0 to 1. Documented for `RelocateVertically` |
| `smartLabelSettings.seriesOverlapAction` | Series | string | `'None'` | `'None'` or `'Hide'`. `'Hide'` hides labels that overlap any series element other than their own point's column or bar |

## Quick Start

Import the chart and the series services in the standalone component, as in the `syncfusion-angular-chart` skill. Bind the series label settings through `marker`.

```typescript
import { Component } from '@angular/core';
import {
  ChartModule,
  ColumnSeriesService,
  CategoryService,
  DataLabelService
} from '@syncfusion/ej2-angular-charts';

@Component({
  selector: 'app-smart-labels',
  standalone: true,
  imports: [ChartModule],
  providers: [ColumnSeriesService, CategoryService, DataLabelService],
  template: `
    <ejs-chart [primaryXAxis]="primaryXAxis" [enableSmartLabels]="true">
      <e-series-collection>
        <e-series
          [dataSource]="data"
          xName="x"
          yName="y"
          type="Column"
          [marker]="marker">
        </e-series>
      </e-series-collection>
    </ejs-chart>
  `
})
export class AppComponent {
  public primaryXAxis: Object = { valueType: 'Category' };

  public marker: Object = {
    dataLabel: {
      visible: true,
      labelIntersectAction: 'RelocateVertically',
      smartLabelSettings: {
        pointerShape: 'Arrow',
        connectorLineStyle: { color: '#888888', width: 1 }
      }
    }
  };

  public data: Object[] = [
    { x: 'Jan', y: 35 },
    { x: 'Feb', y: 33 },
    { x: 'Mar', y: 34 },
    { x: 'Apr', y: 32 }
  ];
}
```

## Common Patterns

### Pattern 1: Hide colliding labels

```typescript
public marker: Object = {
  dataLabel: {
    visible: true,
    labelIntersectAction: 'Hide'
  }
};
```

**When:** Labels are secondary and a missing label is acceptable.

### Pattern 2: Hide labels that overlap another series

```typescript
public marker: Object = {
  dataLabel: {
    visible: true,
    labelIntersectAction: 'RelocateVertically',
    smartLabelSettings: { seriesOverlapAction: 'Hide' }
  }
};
```

**When:** A label sits on top of a line or another column and hides useful data.

### Pattern 3: Range series labels

Range series (`RangeArea`, `SplineRangeArea`, `RangeStepArea`, `RangeColumn`) place the upper label above the range and the lower label below it. On an inverted axis the sides swap.

## Notes and Pitfalls

- **Chart-level switch is required.** Setting `labelIntersectAction` alone does nothing without `[enableSmartLabels]="true"`.
- **Use the `marker` path.** Writing `dataLabel` directly on the series does not apply these settings. Put the settings under `marker.dataLabel`.
- **Default is `false`.** The API documentation for `enableSmartLabels` lists `true`, but the source default is `false`. Set it explicitly.
- **Excluded series.** Smart Labels do not apply to `StackingColumn`, `StackingColumn100`, `StackingBar` and `StackingBar100`. These keep the regular stacking path. Smart Labels also do not apply to PolarRadar charts.
- **Accumulation charts.** Pie, funnel and pyramid charts have their own `enableSmartLabels` (default `true`). Their settings are in the accumulation chart skill.
- **Connector lines.** A label gets a connector line only when it moves more than 12 px from its anchor.
- **Unplaced labels.** A label with no free position is not drawn. Use `Trim` or a larger chart if this hides needed data.
- **Highlight and selection.** In Point and Cluster modes, highlight and selection apply to Smart Labels that have shapes.
- **Dynamic data.** `addPoint`, `removePoint` and `setData` re-place pending labels after the redraw. Call them on the series, as shown in the `syncfusion-angular-chart` skill.
- **Angular wrapper.** This skill shows the bindings as the Angular wrapper uses them. Confirm the `[enableSmartLabels]` and `[marker]` bindings against the installed `@syncfusion/ej2-angular-charts` version before shipping.

## Reference Documentation

For the full property list, the placement rules, and the full set of examples, read [references/smart-labels.md](references/smart-labels.md).
