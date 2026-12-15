# Clipboard

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Enable Copy/Paste](#enable-copypaste)
- [Copy with Formatting](#copy-with-formatting)
- [Copy with External Buttons](#copy-with-external-buttons)
- [AutoFill](#autofill)
- [Paste](#paste)
- [Limitations](#limitations)

## When to Use This Skill

Use this skill when you need to:
- **Copy selected rows or cells** to the system clipboard for other applications
- **Copy with headers** using a keyboard shortcut or the `copy` method
- **Trigger copy from buttons** for users who do not know the shortcuts
- **Fill cells by dragging** with AutoFill
- **Paste clipboard content** into selected cells in Batch edit mode

## Overview

The grid copies selected rows or cells to the system clipboard. Copy needs no extra service. Set `dataSource` and `selectionSettings`.

| Keys | Action |
|------|--------|
| Ctrl + C | Copy selected rows or cells |
| Ctrl + Shift + H | Copy selected rows or cells with the header |
| Ctrl + V | Paste into selected cells (see Paste) |

## Enable Copy/Paste

Select rows or cells, then press Ctrl + C.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, SelectionSettingsModel } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  template: `
    <ejs-grid [dataSource]="data" height="272px" [selectionSettings]="selectionOptions">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="90"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="100"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="100"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="130"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public selectionOptions?: SelectionSettingsModel;

  ngOnInit(): void {
    this.data = [
      { OrderID: 10248, CustomerID: 'VINET', ShipCity: 'Reims', ShipName: 'Vins et alcools Chevalier' },
      { OrderID: 10249, CustomerID: 'TOMSP', ShipCity: 'Münster', ShipName: 'Toms Spezialitäten' }
    ];
    this.selectionOptions = { type: 'Multiple' };
  }
}
```

## Copy with Formatting

Press Ctrl + Shift + H to copy the selection together with the column headers. In code, call `copy(true)` (next section).

## Copy with External Buttons

Call the grid `copy` method. Its optional `withHeader` argument (boolean) includes column headers.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { GridComponent, GridModule, SelectionSettingsModel } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, ButtonModule],
  template: `
    <button ejs-button id="copy" cssClass="e-outline" (click)="copy()">Copy</button>
    <button ejs-button id="copyHeader" cssClass="e-outline" (click)="copyHeader()" style="margin-left:10px">CopyHeader</button>
    <ejs-grid #grid id="grid" [dataSource]="data" height="280px" [selectionSettings]="selectionOptions">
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
  public selectionOptions?: SelectionSettingsModel;
  @ViewChild('grid') public grid?: GridComponent;

  ngOnInit(): void {
    this.data = [
      { OrderID: 10248, CustomerID: 'VINET', ShipCity: 'Reims', ShipName: 'Vins et alcools Chevalier' },
      { OrderID: 10249, CustomerID: 'TOMSP', ShipCity: 'Münster', ShipName: 'Toms Spezialitäten' }
    ];
    this.selectionOptions = { type: 'Multiple' };
  }

  copy() {
    (this.grid as GridComponent).copy();
  }

  copyHeader() {
    (this.grid as GridComponent).copy(true);
  }
}
```

## AutoFill

AutoFill copies values from a selected cell range into target cells when you drag the fill handle.

1. Select the cells to copy.
2. Hover over the bottom-right corner of the selection to show the autofill icon.
3. Drag the icon over the target cells.
4. Release the mouse button. The source values fill the targets.

Set `enableAutoFill` to `true`. AutoFill requires selection `mode: 'Cell'`, `cellSelectionMode: 'Box'` and edit `mode: 'Batch'`.

```typescript
import { Component, OnInit } from '@angular/core';
import { EditService, EditSettingsModel, GridModule, PageService, SelectionSettingsModel, SortService, ToolbarItems, ToolbarService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService, SortService, PageService],
  template: `
    <ejs-grid [dataSource]="data" height="272px" [enableAutoFill]="true" [editSettings]="editSettings"
              [toolbar]="toolbar" [selectionSettings]="selectionOptions">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" isPrimaryKey="true" [visible]="false" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
        <e-column field="ShipCountry" headerText="Ship Country" width="150"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public selectionOptions?: SelectionSettingsModel;
  public editSettings?: EditSettingsModel;
  public toolbar?: ToolbarItems[];

  ngOnInit(): void {
    this.data = [
      { OrderID: 10248, CustomerID: 'VINET', ShipCity: 'Reims', ShipCountry: 'France', ShipName: 'Vins et alcools Chevalier' },
      { OrderID: 10249, CustomerID: 'TOMSP', ShipCity: 'Münster', ShipCountry: 'Germany', ShipName: 'Toms Spezialitäten' }
    ];
    this.selectionOptions = { type: 'Multiple', cellSelectionMode: 'Box', mode: 'Cell' };
    this.editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Batch' };
    this.toolbar = ['Add', 'Update', 'Cancel'];
  }
}
```

## Paste

Paste clipboard content into selected cells, within the grid or from an external application.

1. Select the cells to copy.
2. Press Ctrl + C.
3. Select the target cells.
4. Press Ctrl + V.

Paste requires selection `mode: 'Cell'`, `cellSelectionMode: 'Box'` and Batch editing. Use the same configuration as the AutoFill example (without `enableAutoFill`).

## Limitations

- AutoFill and paste do not convert strings to number or date types. Dragging string cells onto number cells shows `NaN`. Dragging them onto date cells leaves the cells empty. Match the data types first.
- AutoFill only copies a selected range. It does not generate non-linear or sequential series.
- With virtual scrolling, infinite scrolling or column virtualization, AutoFill applies only to cells in the viewport.
