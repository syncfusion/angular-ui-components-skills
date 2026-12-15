# DOM Virtualization in Angular Grid

## Table of Contents
- [Rules](#rules)
- [What is DOM Virtualization](#what-is-dom-virtualization)
- [When to Use](#when-to-use)
- [Quick Start](#quick-start)
- [Basic Setup](#basic-setup)
- [Configuration](#configuration)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

## Rules

>   **Fixed Height Required** — You must set a fixed `height` on the Grid. Virtualization cannot work without knowing the viewport size.

>   **Don't Mix with Pagination** — Use either virtualization OR pagination, not both.

## What is DOM Virtualization

Only show rows the user can see right now. Hide all other rows.

Instead of creating 100,000 HTML elements for 100,000 rows, virtualization only creates elements for rows visible on screen (~30-50 rows). When the user scrolls, the Grid removes old rows and adds new ones.

**Without virtualization:**
- 100,000 rows = 100,000 DOM elements
- Browser must render all of them
- Slow and uses lots of memory

**With virtualization:**
- 100,000 rows = only ~50 DOM elements at a time
- Browser renders only visible rows
- Fast scrolling and less memory used

## When to Use

**Use virtualization when:**
- ✅ You have 1,000+ rows of data
- ✅ All data is already loaded in memory (not fetched from server)
- ✅ User needs to scroll through data quickly

## Quick Start

The simplest way to enable virtualization:

```typescript
import { Component } from '@angular/core';
import {
  GridModule,
  DomVirtualizationService
} from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-grid',
  standalone: true,
  imports: [GridModule],
  providers: [DomVirtualizationService],
  template: `
    <ejs-grid
      [dataSource]="data"
      [enableDomVirtualization]="true"
      height="500">
      <e-columns>
        <e-column field="EmployeeID" headerText="ID" width="80"></e-column>
        <e-column field="Name" headerText="Name" width="150"></e-column>
      </e-columns>

    </ejs-grid>
  `
})
export class AppComponent {
  public data = [
    { EmployeeID: 1, Name: 'John', Department: 'HR' },
    { EmployeeID: 2, Name: 'Sarah', Department: 'IT' }
  ];
}
```
**Three required steps:**
1. Set `height="500"` - Grid needs a fixed height to know how many rows to show
2. Add `[enableDomVirtualization]="true"` - Turns on virtualization
3. Add `providers: [DomVirtualizationService]` - Loads the virtualization module

## Basic Setup

### Simple Example with 100,000 Rows

```typescript
import { Component } from '@angular/core';
import {
  GridModule,
  DomVirtualizationService
} from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-grid',
  standalone: true,
  imports: [GridModule],
  providers: [DomVirtualizationService],
  template: `
    <ejs-grid
      [dataSource]="largeData"
      [enableDomVirtualization]="true"
      height="600">

      <e-columns>
        <e-column field="id" headerText="ID" width="80"></e-column>
        <e-column field="name" headerText="Name" width="200"></e-column>
      </e-columns>

    </ejs-grid>
  `
})
export class AppComponent {

  public largeData = Array.from({ length: 100000 }, (_, i) => ({
    id: i + 1,
    name: `Employee ${i + 1}`,
    salary: Math.floor(Math.random() * 100000)
  }));

}
```

## Configuration

### Basic Setup (Works for Most Cases)

```typescript
import { Component } from '@angular/core';
import {
  GridModule,
  DomVirtualizationService
} from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-grid',
  standalone: true,
  imports: [GridModule],
  providers: [DomVirtualizationService],
  template: `
    <ejs-grid
      [dataSource]="data"
      [enableDomVirtualization]="true"
      height="500">

      <e-columns>
        <e-column field="id" headerText="ID" width="80"></e-column>
        <e-column field="name" headerText="Name" width="150"></e-column>
      </e-columns>

    </ejs-grid>
  `
})
export class AppComponent {

  public data = [
    { id: 1, name: 'John' },
    { id: 2, name: 'Sarah' }
  ];

}
```

### Faster: Add Fixed Row Height

For best performance with large datasets, set all rows to the same height:

```typescript
import { Component } from '@angular/core';
import {
  GridModule,
  DomVirtualizationService
} from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-grid',
  standalone: true,
  imports: [GridModule],
  providers: [DomVirtualizationService],
  template: `
    <ejs-grid
      [dataSource]="data"
      [enableDomVirtualization]="true"
      height="500"
      [rowHeight]="40">

      <e-columns>
        <e-column field="id" headerText="ID" width="80"></e-column>
        <e-column field="name" headerText="Name" width="150"></e-column>
      </e-columns>

    </ejs-grid>
  `
})
export class AppComponent {
  public data = [
    { id: 1, name: 'John' },
    { id: 2, name: 'Sarah' }
  ];

}
```

**Why fixed height is faster:** Grid doesn't need to calculate row heights while scrolling.

### Custom: Adjust Buffer Size

Buffer = extra rows rendered above/below visible area (default is 5)

```typescript
import { Component } from '@angular/core';
import {
  GridModule,
  DomVirtualizationService
} from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-grid',
  standalone: true,
  imports: [GridModule],
  providers: [DomVirtualizationService],
  template: `
    <ejs-grid
      [dataSource]="data"
      [enableDomVirtualization]="true"
      [domVirtualizationSettings]="{ rowBuffer: 10 }"
      height="500">

      <e-columns>
        <e-column field="id" headerText="ID" width="80"></e-column>
        <e-column field="name" headerText="Name" width="150"></e-column>
      </e-columns>

    </ejs-grid>
  `
})
export class AppComponent {

  public data = [
    { id: 1, name: 'John' },
    { id: 2, name: 'Sarah' }
  ];

}
```

**When to adjust buffer:**
- **Increase (10-15):** Smoother scrolling on slow devices (uses more memory)
- **Decrease (2-3):** Save memory on devices with limited RAM

## Common Settings

| Setting | What It Does | Example | Notes |
|---------|-------------|---------|-------|
| `height` | Viewport height | `height={600}` | **Required** - must be in pixels |
| `enableDomVirtualization` | Turn on virtualization | `true` | **Required** |
| `rowHeight` | Row height in pixels | `rowHeight={40}` | Use fixed height for best performance |
| `domVirtualizationSettings={{ rowBuffer: 5 }}` | Extra rows above/below | `rowBuffer: 5` | Higher = smoother but uses more memory |

## Troubleshooting

### Problem: Scrolling feels choppy/laggy

**Causes & Solutions:**
1. **Complex column templates** → Simplify them (remove heavy components)
2. **Row height not fixed** → Use `rowHeight={40}`
3. **Buffer too small** → Increase `rowBuffer: 8`

```tsx
<ejs-grid
  [enableDomVirtualization]="true"
  [domVirtualizationSettings]="{ rowBuffer: 8 }"
  [rowHeight]="40"
  height="500">
</ejs-grid>
```

### Problem: Seeing white gaps when scrolling fast

**Cause:** Buffer size too small

**Solution:**
```tsx
<ejs-grid
  [enableDomVirtualization]="true"
  [domVirtualizationSettings]="{ rowBuffer: 10 }"
  height="500">
</ejs-grid>
```

### Problem: Virtualization not working

**Cause:** Missing fixed height

**Solution:**
```tsx
<GridComponent enableDomVirtualization={true} height={500}>
  <ColumnsDirective>
    <ColumnDirective field="id" headerText="ID" width="80" />
  </ColumnsDirective>
  <Inject services={[DomVirtualization]} />
</GridComponent>
```

### Problem: Grid is too slow with 100,000+ rows

**Solutions (in order):**
1. Use fixed `rowHeight` (biggest impact)
2. Simplify column templates
3. Reduce buffer size if memory is low

```typescript
import { Component } from '@angular/core';
import {
  GridModule,
  DomVirtualizationService
} from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-grid',
  standalone: true,
  imports: [GridModule],
  providers: [DomVirtualizationService],
  template: `
    <ejs-grid
      [dataSource]="data"
      [enableDomVirtualization]="true"
      [rowHeight]="40"
      [domVirtualizationSettings]="{ rowBuffer: 5 }"
      height="600">

      <e-columns>
        <e-column field="id" headerText="ID" width="80"></e-column>
        <e-column field="name" headerText="Name" width="150"></e-column>
      </e-columns>

    </ejs-grid>
  `
})
export class AppComponent {

  public data = [
    { id: 1, name: 'John' },
    { id: 2, name: 'Sarah' }
  ];

}
```