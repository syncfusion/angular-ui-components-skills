# Live Stock Chart (addPoint & setData)

Real-time stock chart updates using incremental data methods instead of full `dataSource` rebinding. This pattern is essential for handling live market feeds, WebSocket streams, and polling-based data sources efficiently.

## Overview

When streaming live price data (tick-by-tick updates), rebinding the entire `dataSource` array on every tick is expensive. The Stock Chart series provides two targeted methods:

- **`addPoint(dataPoint, animationDuration)`** – Append a brand-new candle to the series (fires chart redraw once)
- **`setData(dataArray, animationDuration)`** – Replace the in-progress candle without animation (efficient mid-candle updates)

This pattern minimizes DOM churn and keeps the chart responsive under high-frequency updates.

## Pattern: Streaming Ticks into OHLC Candles

### Setup: Initial Data & Component

Start with historical OHLC data (e.g., the last 30 candles), then stream ticks that either form a new candle or update the current in-progress one.

```typescript
import { Component, ViewChild, OnDestroy } from '@angular/core';
import { StockChartComponent, StockChartAllModule } from '@syncfusion/ej2-angular-charts';

@Component({
  selector: 'app-live-stock',
  standalone: true,
  imports: [StockChartAllModule],
  template: `
    <ejs-stockchart #stock id="live-stock"
      [primaryXAxis]='primaryXAxis'
      (loaded)='onChartLoaded()'
      (destroyed)='stopLiveFeed()'>
      <e-stockchart-series-collection>
        <e-stockchart-series [dataSource]='stockData' type='Candle'
          xName='x' open='open' high='high' low='low' close='close'>
        </e-stockchart-series>
      </e-stockchart-series-collection>
    </ejs-stockchart>
  `
})
export class LiveStockComponent implements OnDestroy {
  @ViewChild('stock') public stock?: StockChartComponent;
  public stockData: any[] = [];
  public primaryXAxis: any = { valueType: 'DateTime' };
  
  private tickInterval: any;
  private isRunning = false;

  onChartLoaded(): void {
    // Initialize with historical data and start streaming
    this.stockData = this.loadHistoricalData();
    const series = this.stock?.series?.[0];
    if (series) {
      series.setData(this.stockData, 0);
    }
    this.startLiveFeed();
  }

  private loadHistoricalData(): any[] {
    // Return array of OHLC objects with structure:
    // { x: Date, open: number, high: number, low: number, close: number }
    return [
      { x: new Date(2026, 8, 25), open: 100, high: 105, low: 98, close: 102 },
      { x: new Date(2026, 8, 26), open: 102, high: 108, low: 101, close: 106 },
      // ... more historical data
    ];
  }

  startLiveFeed(): void {
    if (this.isRunning) return;
    this.isRunning = true;
    
    // Simulate incoming ticks every 100ms
    this.tickInterval = setInterval(() => this.processTick(), 100);
  }

  stopLiveFeed(): void {
    if (this.tickInterval) {
      clearInterval(this.tickInterval);
      this.tickInterval = null;
    }
    this.isRunning = false;
  }

  ngOnDestroy(): void {
    this.stopLiveFeed();
  }

  private processTick(): void {
    const series = this.stock?.series?.[0];
    if (!series) return;

    // Simulate incoming price tick
    const currentPrice = this.generateRandomTick();
    const lastCandle = this.stockData[this.stockData.length - 1];

    // Determine if we should form a new candle or update the current one
    const minuteSinceLastCandle = this.getMinutesSinceCandle(lastCandle.x);
    
    if (minuteSinceLastCandle >= 1) {
      // Form new one-minute candle
      const newCandle = {
        x: new Date(),
        open: currentPrice,
        high: currentPrice,
        low: currentPrice,
        close: currentPrice
      };
      this.stockData.push(newCandle);
      
      // Append the new candle with animation (100ms animation duration)
      series.addPoint(newCandle, 100);
    } else {
      // Update the in-progress candle
      lastCandle.high = Math.max(lastCandle.high, currentPrice);
      lastCandle.low = Math.min(lastCandle.low, currentPrice);
      lastCandle.close = currentPrice;
      
      // Refresh the series data with NO animation (0ms duration)
      // This efficiently updates the chart without re-binding the entire dataSource
      series.setData(this.stockData, 0);
    }
  }

  private generateRandomTick(): number {
    // Simulate a price tick (in real app, would come from WebSocket/API)
    return Math.random() * 200;
  }

  // Example WebSocket wiring — replace URL and message handling with your
  // provider's API (Finnhub, Alpaca, Binance, etc.). In production, drive
  // processTick() from the socket's onmessage handler instead of setInterval.
  // private connectToLiveFeed(): void {
  //   this.stopLiveFeed();
  //   this.socket = new WebSocket('wss://stream.example.com/v1/prices/AAPL');
  //   this.socket.onmessage = (event) => {
  //     const tick = JSON.parse(event.data) as { price: number; ts: number };
  //     this.processTick(tick.price, new Date(tick.ts));
  //   };
  //   this.socket.onerror = (err) => console.error('Live feed error', err);
  // }

  private getMinutesSinceCandle(candleTime: Date): number {
    const now = new Date();
    return (now.getTime() - candleTime.getTime()) / (1000 * 60);
  }
}
```

---

## Performance Notes

**setData() is O(n), not O(1)**: While `setData(array, duration)` is faster than re-binding `[dataSource]` because it skips Angular's change-detection cycle, it still walks the entire array and triggers a full chart re-render. The win is avoiding the property-setter overhead, not algorithmic efficiency.

**Critical**: Initial data must be loaded after chart is ready via `series.setData(data, 0)` in `onChartLoaded()`, NOT by assigning to the template binding — Angular's one-way binding doesn't re-evaluate from inside event handlers.

## Key Methods

### `series.addPoint(dataPoint, animationDuration)`

Appends a new candle to the series with animation.

**Parameters:**
- `dataPoint` (Object): New OHLC point with structure `{ x, open, high, low, close }`
- `animationDuration` (number): Animation duration in milliseconds (typically 100–500 ms for smooth visual feedback)

**When to use:** After a candle period completes (e.g., every minute when transitioning from one one-minute candle to the next)

**Example:**
```typescript
const newCandle = {
  x: new Date(),
  open: 102.5,
  high: 105.0,
  low: 102.0,
  close: 103.5
};
series.addPoint(newCandle, 100); // 100ms animation
```

### `series.setData(dataArray, animationDuration)`

Replaces the entire dataset (typically used to efficiently update only the last candle in-progress).

**Parameters:**
- `dataArray` (Array): Complete data array (or last few rows if only updating end)
- `animationDuration` (number): Animation duration in milliseconds. Use `0` for no animation (common for mid-candle updates)

**When to use:** Mid-candle updates (e.g., updating high/low/close within the current one-minute candle without creating a new one)

**Example:**
```typescript
// Last candle's high/low/close ticked up
lastCandle.high = 105.5;
lastCandle.close = 104.8;

// Refresh the series (0 = instant refresh, no animation)
series.setData(this.stockData, 0);
```

## Event Lifecycle

- **`loaded`** – Chart is rendered and ready. Start the tick stream here.
- **`destroyed`** – Chart is being torn down. Stop the tick stream and clean up intervals.

```typescript
<ejs-stockchart
  (loaded)='startLiveFeed()'
  (destroyed)='stopLiveFeed()'>
  <!-- ... -->
</ejs-stockchart>
```

**Important:** Always clean up timers/intervals in `stopLiveFeed()` to prevent memory leaks.

## Animation Tuning

- **`addPoint(point, 100)`** – Smooth slide-in for new candles; 100ms is a good default
- **`setData(data, 0)`** – Instant refresh for in-progress updates; no animation to avoid flicker
- **`setData(data, 500)`** – Slower animation for emphasis; use sparingly to avoid lag

## Performance Tips

1. **Don't rebind dataSource** – Use `addPoint` / `setData` instead of reassigning `dataSource`
2. **Batch updates** – Process multiple ticks per interval if data arrives in bursts
3. **Trim old data** – For 24/7 feeds, periodically remove candles older than N hours to keep memory stable
4. **Disable animations on fast ticks** – If ticks arrive faster than animation duration, use `setData(..., 0)`

## Cleanup & Memory Management

Always call `stopLiveFeed()` in `ngOnDestroy()` to prevent:
- Timers running after component destruction
- Memory leaks from uncleaned intervals
- Chart update attempts on destroyed component

```typescript
ngOnDestroy(): void {
  this.stopLiveFeed();
}
```

## Full Working Example (Class-based API)

If using the class-based (non-template) Stock Chart API:

```typescript
import { Stock, CandleSeries, DateTime, DateTimeCategory } from '@syncfusion/ej2-charts';

Stock.Inject([CandleSeries, DateTime, DateTimeCategory]);

const chart = new Stock({
  series: [{ type: 'Candle', xName: 'x', open: 'open', high: 'high', low: 'low', close: 'close' }],
  primaryXAxis: { valueType: 'DateTime' }
});

chart.appendTo('#chart');
// Wait for the chart's first render before mutating the series — calling
// addPoint/setData synchronously after appendTo can race the initial paint.
const series = chart.series[0];
const data = loadHistoricalData();

// After some ticks arrive:
const newCandle = { x: new Date(), open: 100, high: 105, low: 98, close: 102 };
series.addPoint(newCandle, 100); // Append with animation

// Update in-progress candle:
data[data.length - 1].close = 103;
series.setData(data, 0); // Refresh instantly
```

## Related Patterns

- **Range Selector:** Combine with `rangeSelector` to let users zoom to recent data
- **Multiple Indicators:** Add technical indicators (MA, RSI, etc.) and they update automatically
- **Export:** Export live data to PNG/PDF with `chart.export()` after updates complete

## WebSocket Source Pattern

For real deployments, drive `processTick()` from a WebSocket `onmessage`
handler instead of a synthetic `setInterval`. This decouples chart updates
from a fixed cadence and lets the feed control timing.

```typescript
private socket?: WebSocket;

connectToLiveFeed(): void {
  this.stopLiveFeed(); // Close any previous socket/interval first
  this.socket = new WebSocket('wss://stream.example.com/v1/prices/AAPL');
  this.socket.onmessage = (event) => {
    const tick = JSON.parse(event.data) as { price: number; ts: number };
    this.processTick(tick.price, new Date(tick.ts));
  };
  this.socket.onerror = (err) => console.error('Live feed error', err);
}

stopLiveFeed(): void {
  if (this.socket && this.socket.readyState <= WebSocket.OPEN) {
    this.socket.close();
  }
  this.socket = undefined;
}
```

Most public providers (Finnhub, Alpaca, Binance, Coinbase) follow the same
shape: open a `wss://` URL, parse each JSON message, and route the price/timestamp
into your candle update logic.
