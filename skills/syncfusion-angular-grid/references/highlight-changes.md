# Highlight Changes

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Enable Flashing Cells](#enable-flashing-cells)
- [Customize Flash Settings](#customize-flash-settings)
- [Programmatically Flash Cells](#programmatically-flash-cells)
- [Customize Highlight Appearance](#customize-highlight-appearance)
- [Related APIs](#related-apis)
- [Troubleshooting](#troubleshooting)

## When to Use This Skill

Use this skill when you need to:
- **Flash on update** — Briefly flash a cell when its value changes
- **Live dashboards** — Let users follow frequent updates without comparing old and new values
- **Tune the flash** — Change color, flash duration, or fade duration
- **Flash on demand** — Flash rows, columns, or cells without a data change
- **Brand the flash** — Override the highlight colors and timing in CSS

## Overview

Highlight changes flashes a cell for a short time when its value changes. The flash stays visible for a set time, then fades back to the normal appearance. The effect draws attention to updates in real-time dashboards, monitoring screens, and financial grids.

The grid flashes a cell after `setCellValue`, `setRowData`, and a saved edit. Set `enableHighlightOnDataChange` to turn it on. The `flashCells` method flashes cells on demand, with no data change.

## Enable Flashing Cells

Set `[enableHighlightOnDataChange]="true"` on the grid. Provide `HighlightService` in `providers`. The grid finds the changed row by its primary key, so one column must set `[isPrimaryKey]="true"`. Without a primary key the grid cannot locate the row, and the flash does not appear.

The following example updates the prices of three symbols with a button. Each changed cell flashes.

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent, GridModule, HighlightService } from '@syncfusion/ej2-angular-grids';
import { stockData } from './datasource';

@Component({
  imports: [GridModule],
  providers: [HighlightService],
  standalone: true,
  selector: 'app-highlight-grid',
  template: `
    <div class="controls">
      <button class="e-btn" (click)="updatePrices()">Update prices</button>
    </div>
    <ejs-grid #grid id="Grid" [dataSource]="data" height="300" [enableHighlightOnDataChange]="true">
      <e-columns>
        <e-column field="Symbol" headerText="Symbol" width="110" [isPrimaryKey]="true"></e-column>
        <e-column field="Company" headerText="Company" width="180"></e-column>
        <e-column field="Price" headerText="Price" width="120" format="C2" textAlign="Right"></e-column>
        <e-column field="Volume" headerText="Volume" width="140" format="N0" textAlign="Right"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class HighlightGridComponent {
  @ViewChild('grid') grid!: GridComponent;
  data = stockData;

  updatePrices(): void {
    const symbols = ['AAPL', 'NVDA', 'TSLA'];
    symbols.forEach((symbol) => {
      // setCellValue takes the primary key value, the field name, and the new value.
      this.grid.setCellValue(symbol, 'Price', +(100 + Math.random() * 150).toFixed(2));
    });
  }
}
```

Bootstrap the standalone component in `main.ts`:

```typescript
import { bootstrapApplication } from '@angular/platform-browser';
import { HighlightGridComponent } from './app/highlight-grid.component';

bootstrapApplication(HighlightGridComponent).catch((err) => console.error(err));
```

### Column-level setting

`enableHighlightOnDataChange` also applies to a column. Set it to `false` on a column to stop flashing for that column while the grid keeps flashing for the others.

```html
<e-column field="Volume" headerText="Volume" width="140" format="N0" textAlign="Right"
          [enableHighlightOnDataChange]="false"></e-column>
```

## Customize Flash Settings

Bind `highlightSettings` to control the flash. It takes three properties.

| Property | Default | Description |
|---|---|---|
| `color` | Theme color | Color of the highlight. An empty value uses the theme color. |
| `flashDuration` | `500` | Milliseconds the highlight stays fully visible before the fade starts. |
| `fadeDuration` | `1000` | Milliseconds the highlight takes to fade back to the normal look. |

The following example binds the settings from the component. The inputs change the color and timings, and **Apply settings** writes them to the grid. Use `Number()` on the input values because input fields return strings.

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent, GridModule, HighlightService, HighlightSettingsModel } from '@syncfusion/ej2-angular-grids';
import { stockData } from './datasource';

@Component({
  imports: [GridModule],
  providers: [HighlightService],
  standalone: true,
  selector: 'app-highlight-settings-grid',
  template: `
    <div class="controls">
      <label>Color <input #color type="color" value="#ffb347"></label>
      <label>Flash duration (ms) <input #flash type="number" value="500" min="0" step="100"></label>
      <label>Fade duration (ms) <input #fade type="number" value="1000" min="0" step="100"></label>
      <button class="e-btn" (click)="applySettings(color.value, flash.value, fade.value)">Apply settings</button>
      <button class="e-btn" (click)="updatePrices()">Update prices</button>
    </div>
    <ejs-grid #grid id="Grid" [dataSource]="data" height="300"
              [enableHighlightOnDataChange]="true" [highlightSettings]="highlightSettings">
      <e-columns>
        <e-column field="Symbol" headerText="Symbol" width="110" [isPrimaryKey]="true"></e-column>
        <e-column field="Company" headerText="Company" width="180"></e-column>
        <e-column field="Price" headerText="Price" width="120" format="C2" textAlign="Right"></e-column>
        <e-column field="Volume" headerText="Volume" width="140" format="N0" textAlign="Right"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class HighlightSettingsGridComponent {
  @ViewChild('grid') grid!: GridComponent;
  data = stockData;

  highlightSettings: HighlightSettingsModel = { color: '#ffb347', flashDuration: 500, fadeDuration: 1000 };

  applySettings(color: string, flash: string, fade: string): void {
    this.grid.highlightSettings.color = color;
    this.grid.highlightSettings.flashDuration = Number(flash);
    this.grid.highlightSettings.fadeDuration = Number(fade);
  }

  updatePrices(): void {
    ['AAPL', 'NVDA', 'TSLA'].forEach((symbol) => {
      this.grid.setCellValue(symbol, 'Price', +(100 + Math.random() * 150).toFixed(2));
    });
  }
}
```

Set the settings on the component before the grid renders for a fixed style. Change them through `this.grid.highlightSettings` at runtime, as the example does.

## Programmatically Flash Cells

Call `flashCells` to flash cells without a data change. It works even when `enableHighlightOnDataChange` is `false`. Pass an options object with these properties. Omit any property to use the default.

| Option | Meaning | Default when omitted |
|---|---|---|
| `rowNodes` | Rows to flash. Accepts row indexes, row elements, row objects, or row data. | All rows. |
| `columns` | Field names of the columns to flash. | All columns. |
| `highlightSettings` | Flash settings for this call only. Overrides the grid settings. | Grid `highlightSettings`. |

The example below flashes the selected row, one column, or specific cells. Selection is needed for the first button.

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent, GridModule, HighlightService, SelectionService } from '@syncfusion/ej2-angular-grids';
import { riskData } from './datasource';

@Component({
  imports: [GridModule],
  providers: [HighlightService, SelectionService],
  standalone: true,
  selector: 'app-flash-cells-grid',
  template: `
    <div class="controls">
      <button class="e-btn" (click)="flashRows()">Flash selected row</button>
      <button class="e-btn" (click)="flashColumn()">Flash Exposure column</button>
      <button class="e-btn" (click)="flashSpecificCells()">Flash cells</button>
    </div>
    <ejs-grid #grid id="Grid" [dataSource]="data" height="300" [allowSelection]="true">
      <e-columns>
        <e-column field="Account" headerText="Account" width="110" [isPrimaryKey]="true"></e-column>
        <e-column field="Desk" headerText="Desk" width="150"></e-column>
        <e-column field="Rating" headerText="Rating" width="100"></e-column>
        <e-column field="Exposure" headerText="Exposure" width="140" format="C0" textAlign="Right"></e-column>
        <e-column field="Risk" headerText="Risk level" width="110"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class FlashCellsGridComponent {
  @ViewChild('grid') grid!: GridComponent;
  data = riskData;

  flashRows(): void {
    const rows = this.grid.getSelectedRowIndexes();
    if (rows.length) {
      this.grid.flashCells({ rowNodes: rows });
    }
  }

  flashColumn(): void {
    this.grid.flashCells({ columns: ['Exposure'] });
  }

  flashSpecificCells(): void {
    // Rows 0 and 2, columns Rating and Exposure.
    this.grid.flashCells({ rowNodes: [0, 2], columns: ['Rating', 'Exposure'] });
  }
}
```

To flash with a different look for one call, pass `highlightSettings` in the same options object, for example `{ columns: ['Exposure'], highlightSettings: { color: '#ef4444' } }`.

## Customize Highlight Appearance

The grid adds the `e-grid-cell-changed` class to a flashed cell and the `e-grid-row-changed` class to a flashed row. It also sets CSS variables on the cell. Override the variables for brand colors and timing. Put the override in a global stylesheet or in the component with `::ng-deep` if the grid uses emulated encapsulation.

| CSS variable | Controls |
|---|---|
| `--e-grid-change-highlight-color` | Color of the highlight on a changed cell. |
| `--e-grid-highlight-flash-duration` | How long the highlight stays visible before the fade. |
| `--e-grid-highlight-fade-duration` | How long the fade back to normal takes. |

The example below applies brand colors with CSS. The class names let you target flashed cells and rows directly.

```css
/* styles.css (global) */
#Grid {
  --e-grid-change-highlight-color: #0ea5e9;
  --e-grid-highlight-flash-duration: 300ms;
  --e-grid-highlight-fade-duration: 1500ms;
}

/* Target flashed cells and rows directly. */
#Grid .e-grid-cell-changed {
  font-weight: 600;
}

#Grid .e-grid-row-changed {
  box-shadow: inset 3px 0 0 #0ea5e9;
}
```

The `#Grid` selector matches the `id="Grid"` set on the `ejs-grid` in the earlier examples. Change the selector to match your grid id.

## Related APIs

### Properties

| Property | Description |
|---|---|
| `enableHighlightOnDataChange` | Turns flashing on for the grid. Set it on a column to turn it off for that column. Default `false` for the grid. |
| `highlightSettings` | Color, flash duration, and fade duration of the highlight. |
| `isPrimaryKey` | Marks the column that identifies each row. The grid uses it to find the changed row. |

### Methods

| Method | Description |
|---|---|
| `flashCells` | Flashes the given rows, columns, or cells with no data change. With no options it flashes all rows and columns. |
| `setCellValue` | Updates one cell by primary key value and field name. The cell flashes when highlighting is on. |
| `setRowData` | Updates a row by primary key value. Changed cells in the row flash when highlighting is on. |

For cell-level behavior, see [cell.md](cell.md).

## Troubleshooting

| Problem | Cause and fix |
|---|---|
| No flash after `setCellValue`. | `enableHighlightOnDataChange` is not `true`, or `HighlightService` is missing from `providers`. Add both. |
| The flash never appears even with the setting on. | No column has `[isPrimaryKey]="true"`. The grid cannot find the row without a primary key. |
| `setCellValue` changes the data but nothing flashes for one column. | That column sets `[enableHighlightOnDataChange]="false"`. Remove it or set it to `true`. |
| `flashCells` does nothing. | The `rowNodes` or `columns` values do not match any row or field. Check the field names and row indexes. |
| The flash duration looks wrong. | Input values are strings. Convert them with `Number()` before you assign them to `highlightSettings`. |
| Brand colors in CSS have no effect. | The selector is too specific or does not reach the grid. Use a global stylesheet, or `::ng-deep` for emulated encapsulation. |
| `setRowData` changes no cells. | The row data does not include the primary key value, so the grid cannot match the row. Include the key in the object you pass. |
