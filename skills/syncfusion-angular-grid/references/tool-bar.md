# Toolbar

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Mandatory Rules](#mandatory-rules)
- [Enable the Toolbar](#enable-the-toolbar)
- [Built-in Toolbar Items](#built-in-toolbar-items)
- [Custom Toolbar](#custom-toolbar)
- [Toolbar Events](#toolbar-events)
- [Enable or Disable Toolbar Items](#enable-or-disable-toolbar-items)
- [Toolbar at the Bottom of the Grid](#toolbar-at-the-bottom-of-the-grid)
- [Customize Toolbar Buttons with CSS](#customize-toolbar-buttons-with-css)

## When to Use This Skill

Use this skill when you need to:
- **Add a toolbar** with buttons and controls
- **Use built-in items** such as Add, Edit, Delete, Print, Search, Expand, Collapse
- **Add custom buttons** for application-specific actions
- **Handle toolbar clicks** with the `toolbarClick` event
- **Enable or disable items** at run time
- **Move the toolbar** to the bottom of the grid
- **Style toolbar buttons** with CSS

## Overview

The toolbar gives quick access to common grid operations such as adding, editing and deleting records, searching, printing, and exporting to Excel, CSV or PDF. The `toolbar` property accepts an array of built-in item names (strings) or an array of `ItemModel` objects for custom items. A mix of both is allowed.

## Mandatory Rules

### Rule 1: Inject ToolbarService

The toolbar does not render unless `ToolbarService` is in the component `providers`. Edit items also need `EditService`, export items need `ExcelExportService`/`PdfExportService`, and Expand/Collapse need `GroupService`.

### Rule 2: Give the grid an `id` when you compare toolbar item ids

Toolbar item ids follow the convention `<gridId>_<itemName>`, for example `Grid_Expand` or `Grid_excelexport` (item name in lower case for most built-in items). Set an explicit `id` on `<ejs-grid>` so the ids are predictable in `toolbarClick`.

Wrong: no `id`, so the id prefix is generated and the comparison is fragile.

```html
<ejs-grid [dataSource]="data" [toolbar]="['ExcelExport']" (toolbarClick)="onToolbarClick($event)">
```

Correct:

```html
<ejs-grid #grid id="Grid" [dataSource]="data" [toolbar]="['ExcelExport']" (toolbarClick)="onToolbarClick($event)">
```

```typescript
onToolbarClick(args: ClickEventArgs): void {
  if (args.item.id === 'Grid_excelexport') {
    this.grid.excelExport();
  }
}
```

## Enable the Toolbar

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, ToolbarItems, ToolbarService } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [ToolbarService],
  standalone: true,
  selector: 'app-root',
  template: `
    <ejs-grid [dataSource]="data" height="270px" [toolbar]="toolbar">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="90"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="100"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="100"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="120"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public toolbar?: ToolbarItems[];

  ngOnInit(): void {
    this.data = data;
    this.toolbar = ['Print', 'Search'];
  }
}
```

## Built-in Toolbar Items

```typescript
import { Component } from '@angular/core';
import {
  GridModule, ToolbarItems, ToolbarService, EditService, PageService,
  ExcelExportService, PdfExportService
} from '@syncfusion/ej2-angular-grids';

@Component({
  imports: [GridModule],
  providers: [ToolbarService, EditService, PageService, ExcelExportService, PdfExportService],
  standalone: true,
  selector: 'app-toolbar-grid',
  template: `
    <ejs-grid id="Grid" [dataSource]="data" [toolbar]="toolbarItems"
              [editSettings]="editSettings" [allowPaging]="true"
              [allowExcelExport]="true" [allowPdfExport]="true">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" [isPrimaryKey]="true" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class ToolbarGridComponent {
  public editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Normal' };

  public toolbarItems: ToolbarItems[] = [
    'Add', 'Edit', 'Delete', 'Update', 'Cancel',
    'Search', 'ExcelExport', 'PdfExport', 'Print'
  ];

  public data = [
    { OrderID: 10248, CustomerName: 'VINET', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', Freight: 11.61 },
    { OrderID: 10250, CustomerName: 'HANAR', Freight: 65.83 }
  ];
}
```

## Custom Toolbar

A `toolbarTemplate` replaces the whole toolbar with your own markup.

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent, GridModule, EditService, ToolbarService, ExcelExportService } from '@syncfusion/ej2-angular-grids';

@Component({
  imports: [GridModule],
  providers: [ToolbarService, EditService, ExcelExportService],
  standalone: true,
  selector: 'app-custom-toolbar-grid',
  template: `
    <ng-template #toolbarTemplate>
      <div style="display: flex; gap: 10px; padding: 8px; flex-wrap: wrap;">
        <button (click)="onAdd()" class="custom-btn">Add Order</button>
        <button (click)="onRefresh()" class="custom-btn">Refresh</button>
        <button (click)="onExport()" class="custom-btn">Export to Excel</button>
        <button (click)="onDelete()" class="custom-btn">Delete Selected</button>
        <input type="text" placeholder="Quick search..." (keyup)="onSearch($event)"
               style="padding: 6px; width: 200px;">
      </div>
    </ng-template>

    <ejs-grid #grid id="Grid" [dataSource]="data" [toolbarTemplate]="toolbarTemplate"
              [editSettings]="editSettings" [allowExcelExport]="true"
              [selectionSettings]="{ type: 'Multiple' }">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" [isPrimaryKey]="true" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `,
  styles: [`
    .custom-btn { padding: 6px 12px; background-color: #2196F3; color: white;
                  border: none; border-radius: 4px; cursor: pointer; font-size: 14px; }
    .custom-btn:hover { background-color: #0b7dda; }
  `]
})
export class CustomToolbarGridComponent {
  @ViewChild('grid') grid!: GridComponent;

  public editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Normal' };

  public data = [
    { OrderID: 10248, CustomerName: 'VINET', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', Freight: 11.61 },
    { OrderID: 10250, CustomerName: 'HANAR', Freight: 65.83 }
  ];

  onAdd() { this.grid.addRecord(); }
  onRefresh() { this.grid.refresh(); }
  onExport() { this.grid.excelExport(); }
  onDelete() {
    this.grid.deleteRecord();
  }
  onSearch(event: Event) {
    this.grid.search((event.target as HTMLInputElement).value);
  }
}
```

## Toolbar Events

`toolbarClick` fires for each item click. Compare `args.item.id` with `<gridId>_<itemName>`.

```typescript
import { Component } from '@angular/core';
import { GridModule, ToolbarService, EditService } from '@syncfusion/ej2-angular-grids';
import { ClickEventArgs } from '@syncfusion/ej2-navigations';

@Component({
  imports: [GridModule],
  providers: [ToolbarService, EditService],
  standalone: true,
  selector: 'app-toolbar-events-grid',
  template: `
    <p>Last action: {{ lastAction }}</p>
    <ejs-grid id="Grid" [dataSource]="data"
              [toolbar]="['Add', 'Edit', 'Delete', 'Search', 'Print']"
              [editSettings]="editSettings"
              (toolbarClick)="onToolbarClick($event)">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" [isPrimaryKey]="true" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class ToolbarEventsGridComponent {
  public lastAction = 'None';
  public editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true };
  public data = [
    { OrderID: 10248, CustomerName: 'VINET' },
    { OrderID: 10249, CustomerName: 'TOMSP' }
  ];

  onToolbarClick(args: ClickEventArgs): void {
    this.lastAction = args.item.text || args.item.id || '';
  }
}
```

## Enable or Disable Toolbar Items

Call `toolbarModule.enableItems(ids, isEnable)` on the grid instance. The first argument is an array of item ids in the `<gridId>_<itemName>` form; the second is `true` to enable or `false` to disable. The Expand and Collapse items are built-in toolbar items for grouped grids; they do nothing by themselves, so handle them in `toolbarClick` with `groupModule.expandAll()` and `collapseAll()`.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ChangeEventArgs, SwitchModule } from '@syncfusion/ej2-angular-buttons';
import { GridComponent, GridModule, GroupService, GroupSettingsModel, PageService, ToolbarService } from '@syncfusion/ej2-angular-grids';
import { ClickEventArgs } from '@syncfusion/ej2-navigations';
import { data } from './datasource';

@Component({
  imports: [GridModule, SwitchModule],
  providers: [ToolbarService, PageService, GroupService],
  standalone: true,
  selector: 'app-root',
  template: `
    <div>
      <label style="padding: 10px 10px">Disable toolbar items</label>
      <ejs-switch id="switch" (change)="onSwitchChange($event)"></ejs-switch>
    </div>
    <ejs-grid id="Grid" #grid [dataSource]="data" height="200px" [allowGrouping]="true"
              [groupSettings]="groupOptions" [toolbar]="toolbar" (toolbarClick)="clickHandler($event)">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="90"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="100"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="100"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="120"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public toolbar?: string[];
  public groupOptions?: GroupSettingsModel;

  @ViewChild('grid') public grid?: GridComponent;

  ngOnInit(): void {
    this.data = data;
    this.toolbar = ['Expand', 'Collapse'];
    this.groupOptions = { columns: ['CustomerID'] };
  }

  clickHandler(args: ClickEventArgs): void {
    // Item id = grid id + '_' + toolbar item name.
    if (args.item.id === 'Grid_Collapse') {
      (this.grid as GridComponent).groupModule.collapseAll();
    }
    if (args.item.id === 'Grid_Expand') {
      (this.grid as GridComponent).groupModule.expandAll();
    }
  }

  onSwitchChange(args: ChangeEventArgs): void {
    // checked = true disables the items.
    (this.grid as GridComponent).toolbarModule.enableItems(['Grid_Collapse', 'Grid_Expand'], !args.checked);
  }
}
```

## Toolbar at the Bottom of the Grid

The toolbar renders at the top by default. Handle the `created` event and move the `.e-toolbar` element to the end of the grid element. This keeps actions visible without scrolling back up.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { GridComponent, GridModule, PageService, ToolbarItems, ToolbarService } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [ToolbarService, PageService],
  standalone: true,
  selector: 'app-root',
  template: `
    <ejs-grid id="Grid" #grid [dataSource]="data" [toolbar]="toolbar" (created)="created()" height="200px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" type="number" isPrimaryKey="true" width="90"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" type="string" width="100"></e-column>
        <e-column field="Freight" headerText="Freight" textAlign="Right" type="number" format="C2" width="80"></e-column>
        <e-column field="OrderDate" headerText="Order Date" textAlign="Right" type="date" format="yMd" width="100"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public toolbar?: ToolbarItems[];

  @ViewChild('grid') public grid?: GridComponent;

  ngOnInit(): void {
    this.data = data;
    this.toolbar = ['Print', 'Search'];
  }

  created(): void {
    const toolbar = (this.grid as GridComponent).element.querySelector('.e-toolbar');
    (this.grid as GridComponent).element.appendChild(toolbar as HTMLElement);
  }
}
```

## Customize Toolbar Buttons with CSS

Style the built-in buttons with the `.e-tbar-btn` class. Put the rule in a global stylesheet, or use `ViewEncapsulation.None`, because the toolbar is rendered by the Syncfusion component and emulated encapsulation will not match it.

```css
.e-grid .e-toolbar .e-tbar-btn .e-icons,
.e-grid .e-toolbar .e-toolbar-items .e-toolbar-item .e-tbar-btn {
    background: #add8e6;
}
```

This changes the background of the Add, Edit, Delete, Update and Cancel buttons in a grid with `toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel']`, `editSettings` allowing edit/add/delete, and `EditService` and `ToolbarService` provided.
