# Data Labels

## Table of Contents

- [Overview](#overview)
  - [API Reference](#api-reference)
- [Enable Data Labels](#enable-data-labels)
  - [Basic Data Labels](#basic-data-labels)
  - [Data Label Configuration](#data-label-configuration)
- [Label Positioning](#label-positioning)
  - [Position Options](#position-options)
  - [Example Top-Positioned Labels](#example-top-positioned-labels)
  - [Example Auto-Positioned Labels](#example-auto-positioned-labels)
- [Handling Overlapping Data Labels](#handling-overlapping-data-labels)
- [Label Formatting](#label-formatting)
  - [Format Numeric Values](#format-numeric-values)
  - [Decimal Places](#decimal-places)
- [Custom Templates](#custom-templates)
  - [HTML Template](#html-template)
  - [Conditional Formatting](#conditional-formatting)
- [Visibility Control](#visibility-control)
  - [Hide Specific Labels](#hide-specific-labels)
  - [Show Labels Only for MaxMin Values](#show-labels-only-for-maxmin-values)
- [Data Label Styling](#data-label-styling)
  - [Font and Color](#font-and-color)
  - [Background and Border](#background-and-border)
- [Common Patterns](#common-patterns)
  - [Pattern 1 Simple Value Labels](#pattern-1-simple-value-labels)
  - [Pattern 2 Currency Values](#pattern-2-currency-values)
  - [Pattern 3 Percentage Labels](#pattern-3-percentage-labels)
  - [Pattern 4 Combined Labels](#pattern-4-combined-labels)
- [Performance Considerations](#performance-considerations)
- [Accessibility Notes](#accessibility-notes)


## Overview

### API Reference
📄 **Read:** [references/api-reference.md](references/api-reference.md)


Data labels display values directly on chart points, making exact values immediately visible without hovering.

## Enable Data Labels

### Basic Data Labels

Enable labels for all data points:

```typescript
import { Component } from '@angular/core';
import { Chart3DAllModule } from '@syncfusion/ej2-angular-charts';

@Component({
  selector: 'app-data-labels',
  standalone: true,
  imports: [Chart3DAllModule],
  template: `
    <ejs-chart3d [primaryXAxis]='primaryXAxis'>
      <e-chart3d-series-collection>
        <e-chart3d-series 
          [dataSource]="data" 
          xName="month" 
          yName="sales" 
          type="Column"
          [dataLabel]="dataLabel">
        </e-chart3d-series>
      </e-chart3d-series-collection>
    </ejs-chart3d>
  `
})
export class DataLabelsComponent {
  data = [
    { month: 'Jan', sales: 40 },
    { month: 'Feb', sales: 50 },
    { month: 'Mar', sales: 45 }
  ];

  dataLabel = {
    visible: true
  };

  primaryXAxis = {
    valueType: 'Category'
  }
}
```

### Data Label Configuration

```typescript
dataLabel = {
    visible: true,
    position: 'Top',      // Position
    font: { size: '14px' } // Font size
};
```

## Label Positioning

### Position Options

Available positions for data labels:

- `Top`: Positions the label at the top of the data point.
- `Middle`: Positions the label at the center of the data point.
- `Bottom`: Positions the label at the bottom of the data point.

### Example: Top-Positioned Labels

```typescript
dataLabel = {
    visible: true,
    position: 'Top'
};
```

### Example: Auto-Positioned Labels

```typescript
dataLabel = {
    visible: true,
    position: 'Auto'  // Optimally placed to avoid overlap
};
```

## Handling Overlapping Data Labels

Use the `labelIntersectAction` property to specify how overlapping data labels are handled.

The following options are available:

- `None`: Displays all data labels without adjusting their positions, even when they overlap.
- `RelocateVertically`: Relocates overlapping data labels vertically.
- `RelocateHorizontally`: Relocates overlapping data labels horizontally.

The `RelocateVertically` and `RelocateHorizontally` options enable the Smart Data Label feature and are supported only for the `StackingColumn` and `StackingBar` series. They improve readability by relocating overlapping data labels and connecting them to their corresponding data points using connector lines.

Use the `smartLabelSettings` property to customize the appearance and position of relocated data labels. The following settings are available:

- `background`: Specifies the background color of the relocated data label.
- `pointerShape`: Specifies the shape of the pointer connecting the relocated label to its data point.
- `border`: Customizes the color, width, and dash array of the relocated data label border.
- `connectorLineStyle`: Customizes the color and width of the connector line.
- `offset`: Specifies the distance by which the data label is relocated. This property is applicable only when `labelIntersectAction` is set to `RelocateVertically`.

To relocate overlapping data labels vertically, set `labelIntersectAction` to `RelocateVertically`:

```typescript
dataLabel = {
  visible: true,
  position: 'Middle',
  labelIntersectAction: 'RelocateVertically',
  smartLabelSettings: {
    background: '#ffffff',
    pointerShape: 'Arrow',
    border: {
      color: '#808080',
      width: 1,
      dashArray: '2,2'
    },
    connectorLineStyle: {
      color: '#808080',
      width: 1
    },
    offset: 10
  }
};
```

To relocate overlapping data labels horizontally, set `labelIntersectAction` to `RelocateHorizontally`:

```typescript
dataLabel = {
  visible: true,
  position: 'Middle',
  labelIntersectAction: 'RelocateHorizontally',
  smartLabelSettings: {
    background: '#ffffff',
    pointerShape: 'Arrow',
    border: {
      color: '#808080',
      width: 1,
      dashArray: '2,2'
    },
    connectorLineStyle: {
      color: '#808080',
      width: 1
    }
  }
};
```

The following example demonstrates how to relocate overlapping data labels vertically in a stacking column chart:

```typescript
import { Component } from '@angular/core';
import { Chart3DAllModule } from '@syncfusion/ej2-angular-charts';

@Component({
  selector: 'app-container',
  standalone: true,
  imports: [Chart3DAllModule],
  template: `
    <ejs-chart3d id="container" height="260px" [primaryXAxis]="primaryXAxis" [primaryYAxis]="primaryYAxis" [enableRotation]="enableRotation" [rotation]="rotation" [tilt]="tilt" [depth]="depth" title="Quarterly Sales">
      <e-chart3d-series-collection>
        <e-chart3d-series [dataSource]="chartData" type="StackingColumn" xName="quarter" yName="productA" name="Product A" [dataLabel]="dataLabel"></e-chart3d-series>
        <e-chart3d-series [dataSource]="chartData" type="StackingColumn" xName="quarter" yName="productB" name="Product B" [dataLabel]="dataLabel"></e-chart3d-series>
        <e-chart3d-series [dataSource]="chartData" type="StackingColumn" xName="quarter" yName="productC" name="Product C" [dataLabel]="dataLabel"></e-chart3d-series>
        <e-chart3d-series [dataSource]="chartData" type="StackingColumn" xName="quarter" yName="productD" name="Product D" [dataLabel]="dataLabel"></e-chart3d-series>
        <e-chart3d-series [dataSource]="chartData" type="StackingColumn" xName="quarter" yName="productE" name="Product E" [dataLabel]="dataLabel"></e-chart3d-series>
        <e-chart3d-series [dataSource]="chartData" type="StackingColumn" xName="quarter" yName="productF" name="Product F" [dataLabel]="dataLabel"></e-chart3d-series>
      </e-chart3d-series-collection>
    </ejs-chart3d>
  `
})
export class AppComponent {
  public chartData: Object[] = [
    { quarter: 'Q1', productA: 1.1, productB: 1.2, productC: 1.1, productD: 1.2, productE: 1.1, productF: 1.2 },
    { quarter: 'Q2', productA: 1.2, productB: 1.1, productC: 1.2, productD: 1.1, productE: 1.2, productF: 1.1 },
    { quarter: 'Q3', productA: 1.1, productB: 1.1, productC: 1.2, productD: 1.2, productE: 1.1, productF: 1.2 },
    { quarter: 'Q4', productA: 1.2, productB: 1.2, productC: 1.1, productD: 1.1, productE: 1.2, productF: 1.1 }
  ];
  public primaryXAxis: Object = { valueType: 'Category', title: 'Quarter' };
  public primaryYAxis: Object = { title: 'Sales', minimum: 0, maximum: 8, interval: 1 };
  public dataLabel: Object = {
    visible: true,
    position: 'Middle',
    format: 'Value: {value}',
    font: { size: '14px' },
    labelIntersectAction: 'RelocateVertically',
    smartLabelSettings: {
      background: '#ffffff',
      pointerShape: 'Arrow',
      border: { color: '#808080', width: 1, dashArray: '2,2' },
      connectorLineStyle: { color: '#808080', width: 1, dashArray: '2,2' },
      offset: 10
    }
  };
  public enableRotation: boolean = true;
  public rotation: number = 7;
  public tilt: number = 10;
  public depth: number = 100;
}
```

> **Note:** Smart data labels are supported only for the `StackingColumn` and `StackingBar` series. The `offset` property is applicable only when `labelIntersectAction` is set to `RelocateVertically`.

## Label Formatting

### Format Numeric Values

```typescript
@Component({
  template: `
    <ejs-chart3d [primaryXAxis]='primaryXAxis'>
      <e-chart3d-series-collection>
        <e-chart3d-series 
          [dataSource]="data" 
          xName="x" 
          yName="y" 
          type="Column"
          [dataLabel]="dataLabel">
        </e-chart3d-series>
      </e-chart3d-series-collection>
    </ejs-chart3d>
  `
})
export class FormattedLabelsComponent {
  data = [
    { x: 'A', y: 1000 },
    { x: 'B', y: 1500 }
  ];

  primaryXAxis = {
    valueType: 'Category'
  }

  dataLabel = {
      visible: true,
      format: '${value}',  // Currency
      // OR
      format: '{value}%',  // Percentage
      // OR
      format: '{value}K'   // Thousands
    }
}
```

### Decimal Places

```typescript
dataLabel = {
    visible: true,
    format: '{value:N2}'  // 2 decimal places
};
```

## Custom Templates

### HTML Template

Create custom label appearance:

```typescript
@Component({
  template: `
    <ejs-chart3d [primaryXAxis]='primaryXAxis'>
      <e-chart3d-series-collection>
        <e-chart3d-series 
          [dataSource]="data" 
          xName="x" 
          yName="y" 
          type="Column"
          [dataLabel]="dataLabel">
        </e-chart3d-series>
      </e-chart3d-series-collection>
    </ejs-chart3d>
  `
})
export class TemplateLabelsComponent {
  data = [
    { x: 'A', y: 100, category: 'High' },
    { x: 'B', y: 50, category: 'Medium' }
  ];

  primaryXAxis = {
    valueType: 'Category'
  }

  dataLabel = {
      visible: true,
      template: '<div><b>${x}</b>: ${y}</div>'
    }
}
```

### Conditional Formatting

Display labels only for specific values:

```typescript
dataLabel = {
    visible: true,
    format: '{value}',
    // Only show labels for values > 50
    textMappingName: 'category'
};
```

## Visibility Control

### Hide Specific Labels

```typescript
data = [
  { month: 'Jan', sales: 40, showLabel: true },
  { month: 'Feb', sales: 50, showLabel: false },
  { month: 'Mar', sales: 45, showLabel: true }
];

dataLabel = {
    visible: true
};
```

### Show Labels Only for Max/Min Values

```typescript
@Component({
  template: `
    <ejs-chart3d [primaryXAxis]='primaryXAxis'>
      <e-chart3d-series-collection>
        <e-chart3d-series 
          [dataSource]="data" 
          xName="month" 
          yName="sales" 
          type="Column"
          [dataLabel]="dataLabel">
        </e-chart3d-series>
      </e-chart3d-series-collection>
    </ejs-chart3d>
  `
})
export class MinMaxLabelsComponent {
  data = [
    { month: 'Jan', sales: 40 },
    { month: 'Feb', sales: 80 },  // Max
    { month: 'Mar', sales: 45 },
    { month: 'Apr', sales: 20 }   // Min
  ];

  primaryXAxis = {
    valueType: 'Category'
  }

  dataLabel = {
      visible: true,
      format: '{value}',
      name: 'sales'
    }
}
```

## Data Label Styling

### Font and Color

```typescript
dataLabel = {
    visible: true,
    font: {
      fontFamily: 'Arial',
      fontStyle: 'Normal',
      fontWeight: '600',
      size: '14px',
      color: '#0066cc'
    }
};
```

### Background and Border

```typescript
dataLabel = {
    visible: true,
    border: {
      color: '#999',
      width: 1
    },
    fill: '#fff9e6',
    opacity: 0.8
};
```

## Common Patterns

### Pattern 1: Simple Value Labels

For bar and column charts showing quantities:

```typescript
dataLabel = {
    visible: true,
    position: 'Top',
    format: '{value}'
};
```

### Pattern 2: Currency Values

For financial data:

```typescript
dataLabel = {
    visible: true,
    position: 'Top',
    format: '${value}',
    font: { size: '12px' }
};
```

### Pattern 3: Percentage Labels

For composition charts:

```typescript
dataLabel = {
    visible: true,
    position: 'Middle',
    format: '{value}%'
};
```

### Pattern 4: Combined Labels

Show both category and value:

```typescript
dataLabel = {
    visible: true,
    format: '${x}: ${value}',
    position: 'Top'
};
```

## Performance Considerations

- **Many Points:** Hide labels or use sparse positioning
- **Small Charts:** Use smaller font sizes
- **Dense Data:** Use Auto position for collision avoidance
- **Mobile:** Consider label visibility at smaller screen sizes

## Accessibility Notes

Data labels improve readability by:
- Eliminating need to read axis values
- Making exact values clear
- Supporting users with vision challenges

Ensure:
- Sufficient contrast ratio (4.5:1 minimum)
- Font size readable (12px minimum)
- Labels don't overlap critically
