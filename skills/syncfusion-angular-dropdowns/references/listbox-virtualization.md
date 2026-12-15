# ListBox Virtualization

Virtualization lets the ListBox handle large datasets by rendering only the items that fall inside the visible area. As the user scrolls, items are swapped in and out of the DOM. This reduces DOM node count, improves scrolling performance, and lowers memory use.

## Table of Contents

- [How It Works](#how-it-works)
- [Enable Virtualization](#enable-virtualization)
- [Virtualization with Selection and Checkboxes](#virtualization-with-selection-and-checkboxes)
- [Virtualization with Filtering](#virtualization-with-filtering)
- [Programmatic Updates](#programmatic-updates)
- [Troubleshooting](#troubleshooting)

---

## How It Works

- You must inject the `VirtualScroll` module with `ListBoxComponent.Inject(VirtualScroll)` before the ListBox is created. Without it, virtualization does not run.
- `[enableVirtualization]="true"` **and** a fixed `height` must both be set. Without `height`, the ListBox renders every item and virtualization is not applied.
- Scrolling is handled by the engine, so do not add your own scroll container around the ListBox.

## Enable Virtualization

```typescript
import { Component } from '@angular/core';
import { ListBoxModule, ListBoxComponent, VirtualScroll } from '@syncfusion/ej2-angular-dropdowns';

ListBoxComponent.Inject(VirtualScroll);

@Component({
  selector: 'app-large-listbox',
  standalone: true,
  imports: [ListBoxModule],
  templateUrl: './large-listbox.component.html'
})
export class LargeListBoxComponent {
  public largeData: { id: number; name: string }[] = Array.from(
    { length: 100000 },
    (_, i) => ({ id: i + 1, name: `Item ${i + 1}` })
  );
  public fields: Object = { text: 'name', value: 'id' };
}
```

```html
<ejs-listbox
  [dataSource]="largeData"
  [fields]="fields"
  height="300px"
  [enableVirtualization]="true">
</ejs-listbox>
```

## Virtualization with Selection and Checkboxes

Selection works the same way with virtualization on.

```typescript
import { Component } from '@angular/core';
import { ListBoxModule, ListBoxComponent, VirtualScroll, CheckBoxSelection } from '@syncfusion/ej2-angular-dropdowns';

ListBoxComponent.Inject(VirtualScroll);
ListBoxComponent.Inject(CheckBoxSelection);

@Component({
  selector: 'app-large-listbox-checkbox',
  standalone: true,
  imports: [ListBoxModule],
  templateUrl: './large-listbox-checkbox.component.html'
})
export class LargeListBoxCheckboxComponent {
  public largeData: { id: number; name: string }[] = Array.from(
    { length: 100000 },
    (_, i) => ({ id: i + 1, name: `Item ${i + 1}` })
  );
  public fields: Object = { text: 'name', value: 'id' };
  public selectedIds: number[] = [1, 2, 3];
  public selectionSettings: Object = { showCheckbox: true, showSelectAll: true };
}
```

```html
<ejs-listbox
  [dataSource]="largeData"
  [fields]="fields"
  height="300px"
  [enableVirtualization]="true"
  [value]="selectedIds"
  [selectionSettings]="selectionSettings">
</ejs-listbox>
```

`CheckBoxSelection` is needed only for checkboxes. Virtualization needs `VirtualScroll`.

## Virtualization with Filtering

Enable the filter bar as usual. Filtering works with virtualization:

```html
<ejs-listbox
  [dataSource]="largeData"
  [fields]="fields"
  height="300px"
  [enableVirtualization]="true"
  [allowFiltering]="true">
</ejs-listbox>
```

## Programmatic Updates

Use the normal ListBox methods through a template reference or `@ViewChild`. Virtualization updates the view for you.

```typescript
import { Component, ViewChild } from '@angular/core';
import { ListBoxComponent } from '@syncfusion/ej2-angular-dropdowns';

export class LargeListBoxComponent {
  @ViewChild('listbox') listBox!: ListBoxComponent;

  addAndRemove(): void {
    this.listBox.addItems([{ id: 100001, name: 'New item' }]);
    this.listBox.removeItems([{ id: 1, name: 'Item 1' }]);
    this.listBox.selectAll(true);
  }
}
```

```html
<ejs-listbox #listbox
  [dataSource]="largeData"
  [fields]="fields"
  height="300px"
  [enableVirtualization]="true">
</ejs-listbox>
```

Read the full current data with `getDataList()` when you need every item, not only the rendered ones.

## Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| All items render, no virtualization | `VirtualScroll` not injected | Call `ListBoxComponent.Inject(VirtualScroll)` before the component is created |
| All items render, no virtualization | `height` not set | Set a fixed `height`, for example `"300px"` |
| Virtualization has no effect on a short list | List fits the viewport | Expected. Virtualization matters for large lists |
| Checkboxes missing | `CheckBoxSelection` not injected | Call `ListBoxComponent.Inject(CheckBoxSelection)` before the component is created |
| Custom scrolling wrapper breaks scrolling | Extra scroll container around the ListBox | Remove the wrapper and use the ListBox `height` |
