# Tool Panel (Side Bar) in the Angular Grid

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Enable the Tool Panel](#enable-the-tool-panel)
- [Required Services](#required-services)
- [Tool Panel Settings](#tool-panel-settings)
- [Columns and Filters Panels](#columns-and-filters-panels)
- [Edit Panel](#edit-panel)
- [Custom Panel](#custom-panel)

## When to Use This Skill

Use the tool panel when users need column visibility, filters, bulk edits or custom content in a side bar inside the Grid. Each panel opens from a tab button on the side bar. Click a button to open or switch panels. Click the active button to collapse the side bar.

## Enable the Tool Panel

Set `enableToolPanel` to `true`, then list the panels in `toolPanelSettings.toolPanels`. The built-in panels are `Columns`, `Filters` and `Edit`. A `Custom` panel renders your own template.

Each entry in `toolPanels` is a panel name such as `'Columns'`, or an object. In the object form, built-in panels need only `type`. `id` and `headerText` are optional. A `Custom` panel also needs `template`.

> **CRITICAL:** The tool panel needs `SideBarService` in `providers`, in addition to the services for each panel you use. A missing service causes no error. The panel or its features just do not work.

## Required Services

| Panel | Services to provide | Extra settings |
|---|---|---|
| `Columns` | `SideBarService`, `ColumnChooserService` | None |
| `Columns` with reordering | Add `ReorderService` | `allowReordering` on the Grid and in `columnChooserSettings` |
| `Columns` with row groups and values areas | Add `GroupService` and `AggregateService` | `allowGrouping` on the Grid |
| `Filters` | `SideBarService`, `FilterService` | `allowFiltering` |
| `Edit` | `SideBarService`, `EditService`, `SelectionService` | See [Edit Panel](#edit-panel) |
| `Custom` | `SideBarService` | A `template` |

## Tool Panel Settings

| Property | Description |
|---|---|
| `toolPanels` | Panels shown in the side bar, in order. |
| `position` | `Left` or `Right`. |
| `type` | `Push` opens the side bar beside the Grid and shrinks the Grid content. `Over` opens it on top of the Grid content without resizing it. |
| `width` | Side bar width in pixels. |

## Columns and Filters Panels

The Columns panel lists the columns with checkboxes. Clear a checkbox to hide a column. The Filters panel lists every filterable column. Expand a column, set the filter and apply it.

**Reorder columns.** Set `allowReordering` to `true` on the Grid and in `columnChooserSettings`, and provide `ReorderService`. A drag handle appears beside each column. Drag a column up or down to move it in the Grid.

**Group and aggregate by drag and drop.** With `GroupService`, `AggregateService` and `allowGrouping`, the Columns panel also shows two drop areas:
- **Row Groups:** drop a column to group the Grid by it. Remove it to ungroup.
- **Values:** drop a column to add an aggregate for it. Pick the aggregate type, such as Sum or Average, from the menu on the item.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, FilterService, ReorderService, ColumnChooserService, GroupService, AggregateService, SideBarService } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [FilterService, ReorderService, ColumnChooserService, GroupService, AggregateService, SideBarService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]='data' height='320px' [enableToolPanel]='true' [toolPanelSettings]='toolPanelSettings'
               [allowFiltering]='true' [allowGrouping]='true' [allowReordering]='true' [columnChooserSettings]='columnChooserSettings'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' width='140' textAlign='Right'></e-column>
      <e-column field='CustomerID' headerText='Customer ID' width='140'></e-column>
      <e-column field='ShipCity' headerText='Ship City' width='140'></e-column>
      <e-column field='ShipCountry' headerText='Ship Country' width='140'></e-column>
      <e-column field='Freight' headerText='Freight' width='140' textAlign='Right' format='C2'></e-column>
    </e-columns>
  </ejs-grid>`
})
export class App implements OnInit {
  public data?: object[];
  public toolPanelSettings?: object;
  public columnChooserSettings?: object;

  ngOnInit(): void {
    this.data = data;
    this.toolPanelSettings = { position: 'Right', width: 300, toolPanels: ['Columns', 'Filters'] };
    this.columnChooserSettings = { allowReordering: true };
  }
}
```

## Edit Panel

The Edit panel changes a value on all selected rows at once. Select rows, change a value in the panel, and the change applies to every selected row.

Requirements:
- `editSettings.allowEditing` is `true`.
- One column has `isPrimaryKey` set.
- `selectionSettings.type` is `Multiple`.
- `'Edit'` is in `toolPanels`.
- `EditService`, `SelectionService` and `SideBarService` are in `providers`.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, EditService, SelectionService, ColumnChooserService, SideBarService } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [EditService, SelectionService, ColumnChooserService, SideBarService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]='data' height='320px' [enableToolPanel]='true' [toolPanelSettings]='toolPanelSettings'
               [editSettings]='editSettings' [selectionSettings]='selectionSettings'>
    <e-columns>
      <e-column field='EmployeeID' headerText='Employee ID' width='140' textAlign='Right' [isPrimaryKey]='true'></e-column>
      <e-column field='Name' headerText='Name' width='140'></e-column>
      <e-column field='Title' headerText='Title' width='140'></e-column>
      <e-column field='Country' headerText='Country' width='140'></e-column>
      <e-column field='Salary' headerText='Salary' width='140' textAlign='Right' format='C0'></e-column>
    </e-columns>
  </ejs-grid>`
})
export class App implements OnInit {
  public data?: object[];
  public toolPanelSettings?: object;
  public editSettings?: object;
  public selectionSettings?: object;

  ngOnInit(): void {
    this.data = data;
    this.toolPanelSettings = { position: 'Right', width: 300, toolPanels: ['Edit', 'Columns'] };
    this.editSettings = { allowEditing: true, mode: 'Normal' };
    this.selectionSettings = { type: 'Multiple' };
  }
}
```

## Custom Panel

Add an object with `type: 'Custom'` and put the content in `template`. `id` and `headerText` are optional.

```typescript
this.toolPanelSettings = {
  position: 'Left',
  width: 300,
  toolPanels: [
    'Columns',
    { type: 'Custom', template: '#customPanelTemplate' }
  ]
};
```

Full example:

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, ColumnChooserService, SideBarService } from '@syncfusion/ej2-angular-grids';

@Component({
  imports: [GridModule],
  providers: [ColumnChooserService, SideBarService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]='data' height='320px' [enableToolPanel]='true' [toolPanelSettings]='toolPanelSettings'>
    <e-columns>
      <e-column field='ProductID' headerText='Product ID' width='140' textAlign='Right'></e-column>
      <e-column field='ProductName' headerText='Product Name' width='140'></e-column>
      <e-column field='UnitPrice' headerText='Unit Price' width='140' textAlign='Right' format='C2'></e-column>
    </e-columns>
  </ejs-grid>`
})
export class App implements OnInit {
  public data?: object[];
  public toolPanelSettings?: object;

  ngOnInit(): void {
    this.data = [
      { ProductID: 101, ProductName: 'Chai', UnitPrice: 18.0 },
      { ProductID: 102, ProductName: 'Chang', UnitPrice: 19.5 }
    ];
    this.toolPanelSettings = {
      position: 'Left',
      width: 300,
      toolPanels: ['Columns', { type: 'Custom', template: '#customPanelTemplate' }]
    };
  }
}
```

The `template` value is a selector for an element that holds the panel markup. Provide `ColumnChooserService` and `SideBarService` when the Columns panel is also in use.
