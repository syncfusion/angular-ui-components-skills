---
name: syncfusion-angular-stock-chart
description: Implement Syncfusion Angular Stock Chart component for displaying financial data and OHLC charts. Use this skill whenever users need to create stock charts, display candlestick or OHLC data, add technical indicators, implement date range selection, or work with time-series financial visualization. Includes series types, axis customization, interactive features, and export capabilities.
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
  category: "Data Visualization"
---

# Implementing Stock Chart

The Stock Chart component is a specialized visualization for displaying financial data over time, including OHLC (Open, High, Low, Close) data, technical indicators, and interactive range selection. Perfect for stock market analysis, cryptocurrency tracking, and any time-series financial data visualization.

## When to Use This Skill

- **Financial Data Visualization:** Display stock prices, cryptocurrency prices, or forex data over time
- **OHLC Charts:** Render candlestick, bar, or line data for price movements
- **Technical Analysis:** Add moving averages, Bollinger Bands, RSI, MACD, and other indicators
- **Date Range Selection:** Allow users to select specific time periods with range or period selectors
- **Interactive Exploration:** Implement crosshairs, tooltips, and dynamic series switching
- **Real-time Updates:** Handle live data feeds with automatic chart updates
- **Export & Sharing:** Generate PNG, SVG, PDF exports or print charts
- **Multi-series Analysis:** Compare multiple financial instruments on the same chart

## Component Overview

Stock Chart is built on Syncfusion's Chart component with specialized features:
- **7 Series Types:** Line, Spline, Area, HiLo, HiLoOpenClose, Hollow Candle, Candle
- **Technical Indicators:** MA, BB, RSI, MACD, Stochastic, and more
- **Interactive Controls:** Range selector, period selector, crosshair, tooltips
- **DateTime Axes:** Automatically handles dates, supports zooming and panning
- **Export Ready:** PNG, SVG, PDF, and print capabilities
- **Standalone Architecture:** Works with Angular 19+ standalone components

## Documentation and Navigation Guide

### API Reference
📄 **Read:** [references/api-reference.md](references/api-reference.md)

### Getting Started & Setup
📄 **Read:** [references/getting-started.md](references/getting-started.md)
- Installing @syncfusion/ej2-angular-charts package
- Initial module imports and providers
- Creating your first stock chart
- Binding data from JSON, API, or DataManager
- Verifying the setup works

### Series Configuration
📄 **Read:** [references/series-types.md](references/series-types.md)
- Understanding 7 series types (Candle, HiLo, Line, Area, etc.)
- When to use each series type for different data
- Configuring series properties and colors
- Switching between series types dynamically
- Multi-series charts

### Axis Customization
📄 **Read:** [references/axis-customization.md](references/axis-customization.md)
- DateTime axis for time-series data
- Numeric and logarithmic axes
- Axis labels, titles, and ranges
- Crosshair and tooltip configuration
- Range zooming and panning

### Legend and Styling
📄 **Read:** [references/legend.md](references/legend.md)
- Enabling and positioning legends
- Legend alignment and sizing
- Custom icon shapes
- Toggling series visibility
- Legend interaction patterns

### Interactive Features
📄 **Read:** [references/interactive-features.md](references/interactive-features.md)
- Range selector (select date ranges)
- Period selector (1M, 3M, 6M, 1Y shortcuts)
- Data labels and formatting
- Tooltip customization
- Crosshair display and interaction
- Events and user actions

### Technical Indicators
📄 **Read:** [references/technical-indicators.md](references/technical-indicators.md)
- Adding technical indicators (MA, BB, RSI, MACD, etc.)
- Indicator calculation parameters
- Multiple indicators on same chart
- Customizing indicator colors and style
- Removing or toggling indicators

### Export and Print
📄 **Read:** [references/export-print.md](references/export-print.md)
- Exporting chart as PNG, SVG, PDF
- Print preview functionality
- Saving exported files
- Batch exporting multiple charts

### Advanced Features & Optimization
📄 **Read:** [references/advanced-features.md](references/advanced-features.md)
- Live data updates and real-time refresh
- Accessibility (WCAG, ARIA, keyboard navigation)
- Internationalization and localization
- Trend lines and annotations
- Performance optimization for large datasets

### Live Stock Chart (addPoint & setData)

> **Heads up**: When loading historical data, use `series.setData()` in the chart's `onChartLoaded()` event, not by re-assigning the template binding. Angular's one-way `[dataSource]` binding doesn't re-evaluate from inside event handlers. Also note: `setData()` skips Angular's change-detection cycle (so it's cheaper than re-binding `[dataSource]`), but it still walks the entire array and triggers a full re-render — so the win is avoiding the property-setter overhead, not algorithmic efficiency. It's O(n), not O(1).
📄 **Read:** [references/live-stockchart.md](references/live-stockchart.md)
- Real-time tick streaming pattern for OHLC candles
- Using `series.addPoint()` to append a new candle
- Using `series.setData()` to update the in-progress candle
- Lifecycle wiring (`loaded` to start, `destroy` to stop)
- Animation tuning and cleanup best practices

## Quick Start

### Minimal Stock Chart Setup

```typescript
import { Component, ViewEncapsulation } from '@angular/core';
import { ChartAllModule, StockChartAllModule } from '@syncfusion/ej2-angular-charts';

@Component({
    imports: [ChartAllModule, StockChartAllModule],
    standalone: true,
    selector: 'app-stock-chart',
    template: `
        <ejs-stockchart id='stockchart-container' [dataSource]='data'>
            <e-stockchart-series-collection>
                <e-stockchart-series [dataSource]='data' type='Candle' 
                    xName='x' high='high' low='low' 
                    open='open' close='close'>
                </e-stockchart-series>
            </e-stockchart-series-collection>
        </ejs-stockchart>
    `,
    encapsulation: ViewEncapsulation.None
})
export class StockChartComponent {
    data: any[] = [
        { x: new Date(2023, 0, 1), open: 100, high: 105, low: 95, close: 102 },
        { x: new Date(2023, 0, 2), open: 102, high: 108, low: 100, close: 105 },
        { x: new Date(2023, 0, 3), open: 105, high: 110, low: 103, close: 108 }
    ];
}
```

## Common Patterns

### Pattern 1: Candlestick Chart with DateTime Axis
Render OHLC data as candlesticks with automatic date formatting on the x-axis.

```typescript
<ejs-stockchart>
    <e-stockchart-series-collection>
        <e-stockchart-series type='Candle' xName='date' 
            high='high' low='low' open='open' close='close'>
        </e-stockchart-series>
    </e-stockchart-series-collection>
</ejs-stockchart>
```

**When:** Displaying stock OHLC data, analyzing price patterns  
**Why:** Candlesticks show open/close relationship at a glance

### Pattern 2: Multiple Series with Range Selector
Compare different indicators or instruments with date range selection.

```typescript
<ejs-stockchart [rangeSelector]='{ periods: [{text: "1M", interval: 1, intervalType: "Months"}, 
    {text: "1Y", interval: 1, intervalType: "Years"}] }'>
    <e-stockchart-series-collection>
        <e-stockchart-series type='Candle'></e-stockchart-series>
        <e-stockchart-series type='Line'></e-stockchart-series>
    </e-stockchart-series-collection>
</ejs-stockchart>
```

**When:** Users need to view different time windows, analyzing trends  
**Why:** Rapid period switching improves exploration efficiency

### Pattern 3: Add Technical Indicator
Display a moving average overlay on price data.

```typescript
<ejs-stockchart>
    <e-stockchart-series-collection>
        <e-stockchart-series type='Candle'></e-stockchart-series>
    </e-stockchart-series-collection>
    <e-indicators>
        <e-indicator type='Sma' field='close' period='14' seriesName='SMA'></e-indicator>
    </e-indicators>
</ejs-stockchart>
```

**When:** Adding moving averages, RSI, or other technical analysis  
**Why:** Indicators help identify trends and signals

### Pattern 4: Interactive Crosshair and Tooltip
Enable detailed value inspection on hover.

```typescript
<ejs-stockchart [crosshair]='{ enable: true, lineType: "Vertical" }' 
    [tooltip]='{ enable: true }'>
    <e-stockchart-series-collection>
        <e-stockchart-series type='Candle'></e-stockchart-series>
    </e-stockchart-series-collection>
</ejs-stockchart>
```

**When:** Users need precise value inspection  
**Why:** Reduces cognitive load, enables data discovery

### Pattern 5: Live Stock Chart with addPoint and setData
Stream OHLC ticks into the chart. Use `addPoint` to append a new one-minute candle
and `setData` to refresh the current in-progress candle. Start the tick in the
`loaded` event and stop it in `ngOnDestroy` / the chart's `destroy` event.

```typescript
import { Component, ViewChild, OnDestroy, OnInit } from '@angular/core';
import { StockChartComponent, StockChartSeries, StockChartAllModule } from '@syncfusion/ej2-angular-charts';

@Component({
  selector: 'app-live-stock',
  standalone: true,
  imports: [StockChartAllModule],
  providers: [CandleSeriesService, DateTimeService, LastValueLabelService],
  template: `
    <ejs-stockchart #stock id="live-stock"
      [primaryXAxis]='primaryXAxis' [primaryYAxis]='primaryYAxis'
      [periods]='periods' (loaded)='startLiveFeed()' (destroyed)='stopLiveFeed()'>
      <e-stockchart-series-collection>
        <e-stockchart-series [dataSource]='stockData' type='Candle'
          xName='x' open='open' high='high' low='low' close='close' volume='volume'>
        </e-stockchart-series>
      </e-stockchart-series-collection>
    </ejs-stockchart>
  `,
})
export class LiveStockComponent implements OnDestroy {
  @ViewChild('stock') public stock?: StockChartComponent;
  public stockData: any[] = [/* initial history */];
  public primaryXAxis: any = { valueType: 'DateTime' };
  public primaryYAxis: any = {};
  public periods: any[] = [
    { text: '1h', interval: 1, intervalType: 'Hours', selected: true },
    { text: 'All' },
  ];

  private socket?: WebSocket;
  private ticksPerCandle = 10;
  private tickIndex = 0;

  startLiveFeed(): void {
    this.stopLiveFeed();
    this.tickIndex = 0;

    // Open a WebSocket to the live feed. Replace URL + message handling
    // with your provider's API (Finnhub, Alpaca, Binance, etc.).
    this.socket = new WebSocket('wss://stream.example.com/v1/prices/AAPL');
    this.socket.onmessage = (event) => {
      const tick = JSON.parse(event.data) as { price: number; ts: number };
      this.applyTick(tick.price, new Date(tick.ts));
    };
    this.socket.onerror = (err) => console.error('Live feed error', err);
  }

  stopLiveFeed(): void {
    // Safety cleanup from destroyed event
    if (this.socket && this.socket.readyState <= WebSocket.OPEN) {
      this.socket.close();
    }
    this.socket = undefined;
  }

  ngOnDestroy(): void {
    // Safety net: prevents memory leaks from lingering sockets/intervals
    this.stopLiveFeed();
  }

  private applyTick(price: number, ts: Date): void {
    const series = this.stock?.series?.[0] as StockChartSeries | undefined;
    if (!series) { return; }
    const isNewCandle = this.tickIndex > 0 && this.tickIndex % this.ticksPerCandle === 0;

    if (isNewCandle) {
      const next = this.buildNewCandle(this.stockData[this.stockData.length - 1], ts);
      this.stockData.push(next);
      // Append a brand-new candle with 100ms animation duration for smooth visual feedback
      series.addPoint(next, 100);
    } else {
      this.updateLastCandle(this.stockData[this.stockData.length - 1], price);
      // Update the in-progress candle with 0ms animation (instant refresh, no flicker).
      // setData skips Angular's change-detection cycle but is still O(n) — the win is
      // avoiding the [dataSource] property-setter overhead, not algorithmic speedup.
      series.setData(this.stockData, 0);
    }
    this.tickIndex++;
  }

  private buildNewCandle(prev: any, ts: Date): any {
    // One candle-period later, opens at prev.close
    return { x: ts, open: prev.close, high: prev.close, low: prev.close, close: prev.close, volume: 0 };
  }

  private updateLastCandle(prev: any, price: number): void {
    // New high/low/close on the same x; volume accumulates
    prev.high = Math.max(prev.high, price);
    prev.low = Math.min(prev.low, price);
    prev.close = price;
    prev.volume = (prev.volume ?? 0) + 1;
  }
}
```

**When:** Streaming WebSocket / polling-API feeds, real-time price dashboards, crypto tickers  
**Why:** `addPoint` / `setData` only touch the affected data — far cheaper than re-binding `[dataSource]` on every tick because they skip Angular's change-detection cycle. (They are still O(n), not O(1) — the win is avoiding the property-setter overhead, not algorithmic speedup.) See [references/live-stockchart.md](references/live-stockchart.md) for the full implementation, lifecycle wiring, animation tuning, and a class-API variant.

## Key Props

### Series Configuration
- `type`: Series rendering type (Candle, Line, Area, HiLo, etc.)
- `xName`: Data field for x-axis (dates)
- `high`, `low`, `open`, `close`: OHLC data fields
- `dataSource`: Array of data points or DataManager

### Chart Display
- `height`, `width`: Chart dimensions
- `title`: Chart title
- `legendSettings`: Legend positioning and appearance
- `tooltip`: Value display on hover
- `crosshair`: Crosshair display and behavior

### Interactive Features
- `rangeSelector`: Date range selection buttons
- `periodSelector`: Quick period buttons (1M, 1Y, etc.)
- `zoomSettings`: Chart zooming configuration
- `chartArea`: Chart drawing area dimensions

### Axis Configuration
- `primaryXAxis`: X-axis (typically date/time)
- `primaryYAxis`: Y-axis (price values)
- `secondaryYAxis`: Optional secondary Y-axis for indicators

## Common Use Cases

### Use Case 1: Stock Analysis Dashboard
Display multiple stocks side-by-side with range selector for comparing performance over different periods. Technical indicators (MA, RSI) help identify trend strength.

### Use Case 2: Real-time Cryptocurrency Tracker
Update chart data every few seconds as new price candles form. Live range selector updates to include latest data. Tooltip shows real-time bid/ask spread.

### Use Case 3: Historical Data Analysis
Load complete historical dataset (months/years). Zoom/pan allows detailed inspection of specific periods. Export functionality lets users save analysis.

### Use Case 4: Multi-indicator Technical Analysis
Overlay multiple technical indicators on same price chart. Independent axes for different value ranges. Toggle indicators on/off via legend interaction.
