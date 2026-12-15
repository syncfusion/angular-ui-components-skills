# Context Menu

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Basic Context Menu](#basic-context-menu)
- [Default Items by Area](#default-items-by-area)
- [Custom Context Menu](#custom-context-menu)
- [Show the Menu on Left Click](#show-the-menu-on-left-click)
- [Enable or Disable Items](#enable-or-disable-items)
- [Show or Hide Items](#show-or-hide-items)
- [Common Pitfalls](#common-pitfalls)

## When to Use This Skill

Use this skill when you need to:
- **Right-click menu options** — Provide context menu for grid operations
- **Custom context menus** — Define custom menu items for specific actions
- **Row operations** — Implement Copy, Edit, Delete, and custom row actions
- **Column operations** — Add column-specific context menu items
- **Conditional menu items** — Show/hide menu items based on context
- **Keyboard accessibility** — Ensure menu works with keyboard navigation
- **Multi-row operations** — Apply batch operations via context menu

## Overview

Context menu provides right-click options for grid operations. Customize menu items for editing, copying, and other actions.

## Basic Context Menu

Set `contextMenuItems` and provide `ContextMenuService`. Without the service the menu does not appear. Each item also needs the service of its feature: `EditService` for Edit, Delete, Save and Cancel, `PageService` for the pager items, `SortService` for sorting, `GroupService` for Group and Ungroup, `ResizeService` for AutoFit, and the export services for export items. Set `allowPdfExport` and `allowExcelExport` to `true` for the export items.

The menu opens on right-click in three areas: header, content and pager. Items depend on the clicked area.

```typescript
import { Component } from '@angular/core';
import { GridModule, ContextMenuService, EditService, EditSettingsModel } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-context-menu-grid',
  standalone: true,
  imports: [GridModule],
  providers: [ContextMenuService, EditService],
  template: `
    <ejs-grid [dataSource]="data" [editSettings]="editSettings"
              [contextMenuItems]="['Copy', 'Edit', 'Delete']">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" [isPrimaryKey]="true" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class ContextMenuGridComponent {
  editSettings: EditSettingsModel = { allowEditing: true, allowDeleting: true };
  data = [
    { OrderID: 10248, CustomerName: 'VINET', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', Freight: 11.61 },
    { OrderID: 10250, CustomerName: 'HANAR', Freight: 65.83 }
  ];
}
```

## Default Items by Area

`ContextMenuItem` is the type for the built-in item names. `ContextMenuItemModel` is the type for custom item objects.

| Area | Items |
|---|---|
| Header | `AutoFit` (fit the column to its content), `AutoFitAll` (fit all columns), `Group`, `Ungroup`, `SortAscending`, `SortDescending` |
| Content | `Edit`, `Delete`, `Save`, `Cancel`, `Copy`, `PdfExport`, `ExcelExport`, `CsvExport` |
| Pager | `FirstPage`, `PrevPage`, `LastPage`, `NextPage` |

`Edit` and `Delete` act on the selected record. `Save` and `Cancel` apply while a row is in edit state. `Copy` copies the selected records to the clipboard.

## Custom Context Menu

Set `contextMenuItems` to an array that mixes built-in names and `ContextMenuItemModel` objects (`text`, `id`, `target`). Handle clicks in `contextMenuClick` and compare `args.item.id`.

The `target` selector decides which area shows the item. Use `.e-content` for the content area. Omit `target` to follow the default for the area.

Example: add a "Copy with headers" item that calls `copy(true)`. The second parameter of `copy` includes the column headers.

```typescript
this.contextMenuItems = [{ text: 'Copy with headers', target: '.e-content', id: 'copywithheader' }];

contextMenuClick(args: MenuEventArgs): void {
  if (args.item.id === 'copywithheader') {
    this.grid.copy(true);
  }
}
```

Full example with several custom items:

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridModule, GridComponent, ContextMenuService, EditService, ContextMenuClickEventArgs } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-custom-context-menu-grid',
  standalone: true,
  imports: [GridModule],
  providers: [ContextMenuService, EditService],
  template: `
    <ejs-grid #grid [dataSource]="data" 
              [contextMenuItems]="contextMenuItems"
              [editSettings]="editSettings"
              (contextMenuClick)="onContextMenuClick($event)">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" [isPrimaryKey]="true" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Status" headerText="Status" width="120"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class CustomContextMenuGridComponent {
  @ViewChild('grid') grid!: GridComponent;

  editSettings = {
    allowEditing: true,
    allowAdding: true,
    allowDeleting: true,
    mode: 'Normal'
  };

  contextMenuItems = [
    { text: 'Copy', target: '.e-content', id: 'grid_copy' },
    { text: 'Edit', target: '.e-content', id: 'grid_edit' },
    { text: 'Delete', target: '.e-content', id: 'grid_delete' },
    { text: 'Mark as Completed', target: '.e-content', id: 'custom_complete' },
    { text: 'View Details', target: '.e-content', id: 'custom_details' }
  ];

  data = [
    { OrderID: 10248, CustomerName: 'VINET', Status: 'Pending', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', Status: 'In Progress', Freight: 11.61 },
    { OrderID: 10250, CustomerName: 'HANAR', Status: 'Completed', Freight: 65.83 }
  ];

  onContextMenuClick(args: ContextMenuClickEventArgs) {
    console.log('Context menu clicked:', args.item);
    
    if ((args.item as any).id === 'custom_complete') {
      this.markAsCompleted();
    } else if ((args.item as any).id === 'custom_details') {
      this.viewDetails();
    }
  }

  markAsCompleted() {
    const selectedRowIndex = this.grid.getSelectedRowIndexes()[0];
    if (selectedRowIndex !== undefined) {
      const recordObject = this.grid.getCurrentViewRecords()[selectedRowIndex];
      recordObject.Status = 'Completed';
      this.grid.refresh();
    }
  }

  viewDetails() {
    const selectedRowIndex = this.grid.getSelectedRowIndexes()[0];
    if (selectedRowIndex !== undefined) {
      const recordObject = this.grid.getCurrentViewRecords()[selectedRowIndex];
      console.log('View details for:', recordObject);
    }
  }
}
```

## Show the Menu on Left Click

Open the menu from a click handler and stop the right-click open. Three steps:

1. In `ngAfterViewInit`, attach an `onclick` handler to the grid element. Store the event and call `contextMenuModule.contextMenu.open(y, x)` with the page coordinates.
2. In the grid `created` event, override the context menu `beforeOpen`. Cancel the native right-click open (`which === 3`).
3. In the same override, set `args.event` to the stored click event and call `contextMenuBeforeOpen(args)` so the grid builds the items for the clicked area.

```typescript
import { Component, OnInit, AfterViewInit, ViewChild } from '@angular/core';
import { GridModule, GridComponent, ContextMenuItem, ContextMenuService, PageService, SortService,
         ExcelExportService, PdfExportService, PageSettingsModel } from '@syncfusion/ej2-angular-grids';
import { BeforeOpenCloseMenuEventArgs } from '@syncfusion/ej2-navigations';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [ContextMenuService, PageService, SortService, ExcelExportService, PdfExportService],
  template: `<ejs-grid #grid id="Grid" [dataSource]="data" [allowPaging]="true" [pageSettings]="pageSettings"
               [allowSorting]="true" [allowExcelExport]="true" [allowPdfExport]="true"
               [contextMenuItems]="contextMenuItems" (created)="created()">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="90" textAlign="Right" [isPrimaryKey]="true"></e-column>
      <e-column field="CustomerID" headerText="Customer Name" width="100"></e-column>
      <e-column field="ShipCountry" headerText="Ship Country" width="100"></e-column>
      <e-column field="ShipCity" headerText="Ship City" width="100"></e-column>
    </e-columns>
  </ejs-grid>`
})
export class AppComponent implements OnInit, AfterViewInit {
  @ViewChild('grid') grid!: GridComponent;
  data: object[] = [];   // assign your data
  values: any;
  contextMenuItems: ContextMenuItem[] = ['SortAscending', 'SortDescending', 'FirstPage', 'PrevPage',
                                         'LastPage', 'NextPage', 'PdfExport', 'ExcelExport'];
  pageSettings: PageSettingsModel = { pageSize: 8 };

  ngOnInit(): void { /* load data */ }

  ngAfterViewInit(): void {
    document.getElementById('Grid')!.onclick = (event: MouseEvent) => {
      this.values = event;
      this.grid.contextMenuModule.contextMenu.open(event.pageY + pageYOffset, event.pageX + pageXOffset);
    };
  }

  created(): void {
    this.grid.contextMenuModule.contextMenu.beforeOpen = (args: BeforeOpenCloseMenuEventArgs) => {
      if (args.event instanceof MouseEvent && args.event.which === 3) {
        args.cancel = true;
      }
      args.event = this.values;
      (this.grid as any).contextMenuModule.contextMenuBeforeOpen(args);
    };
  }
}
```

## Enable or Disable Items

Call `enableItems(items, enable)` on `grid.contextMenuModule.contextMenu`. Pass the item text. Use `false` to disable and `true` to enable.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { SwitchModule, ChangeEventArgs } from '@syncfusion/ej2-angular-buttons';
import { GridModule, GridComponent, ContextMenuItem, ContextMenuService, EditService, EditSettingsModel, PageService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, SwitchModule],
  providers: [ContextMenuService, PageService, EditService],
  template: `<label>Disable Copy</label>
    <ejs-switch (change)="switchChange($event)"></ejs-switch>
    <ejs-grid #grid [dataSource]="data" [allowPaging]="true" height="260px"
              [contextMenuItems]="contextMenuItems" [editSettings]="editing">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="90" textAlign="Right" [isPrimaryKey]="true"></e-column>
        <e-column field="CustomerID" headerText="Customer Name" width="100"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  @ViewChild('grid') grid!: GridComponent;
  data: object[] = [];   // assign your data
  contextMenuItems: ContextMenuItem[] = ['Copy', 'Edit', 'Delete'];
  editing: EditSettingsModel = { allowAdding: true, allowDeleting: true, allowEditing: true };

  ngOnInit(): void { /* load data */ }

  switchChange(args: ChangeEventArgs): void {
    this.grid.contextMenuModule.contextMenu.enableItems(['Copy'], !args.checked);
  }
}
```

## Show or Hide Items

Call `hideItems(items)` or `showItems(items)` on the same object. The doc example passes the displayed texts `'Edit Record'` and `'Delete Record'`. Pass the text the menu shows for the item.

```typescript
switchChange(args: ChangeEventArgs): void {
  const menu = this.grid.contextMenuModule.contextMenu;
  if (args.checked) {
    menu.hideItems(['Edit Record', 'Delete Record']);
  } else {
    menu.showItems(['Edit Record', 'Delete Record']);
  }
}
```

Use the same component setup as the enable and disable example.

## Common Pitfalls

- Forgetting `ContextMenuService`: the menu never opens.
- Missing the feature service (for example `EditService`) or the `allow*` flag: the item shows but does nothing, or is absent.
- Using `.e-gridcontent` as `target`: use `.e-content`, as the official examples do.
- Calling `contextMenuModule` before the grid is created: call it from an event such as `created` or after view init.
