# Row Drag and Drop in the Angular Grid

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Enable Row Drag and Drop](#enable-row-drag-and-drop)
- [Drag Within the Grid](#drag-within-the-grid)
- [Drag to Another Grid](#drag-to-another-grid)
- [Drag to a Custom Component](#drag-to-a-custom-component)
- [Hide the Drag Icons](#hide-the-drag-icons)
- [Events](#events)
- [Limitations](#limitations)

## When to Use This Skill

Use row drag and drop to reorder rows, move rows between two grids, or drop rows into another component such as a TreeView.

## Enable Row Drag and Drop

1. Provide `RowDDService` and `SelectionService`.
2. Set `allowRowDragAndDrop` to `true` on the source grid.
3. Set `selectionSettings.type` to `Multiple` so users can drag several rows at once.
4. Set `rowDropSettings.targetID` when the drop target is another component.

Inject `RowDDService` in the `providers` array of the component. The service handles all drag and drop work. Without it the feature does not run.

Key capabilities:
- Reorder rows within the same grid.
- Move rows between grid instances.
- Drag rows to custom Angular components.
- Customize drag behavior with events and settings.
- Hide drag icons.

## Drag Within the Grid

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, PageService, RowDDService, SelectionService, SelectionSettingsModel } from '@syncfusion/ej2-angular-grids';
import { orderDetails } from './datasource';

@Component({
  imports: [GridModule],
  providers: [PageService, SelectionService, RowDDService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]='data' [allowRowDragAndDrop]='true' [selectionSettings]='selectionOptions' height='335'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' width='120' textAlign='Right'></e-column>
      <e-column field='CustomerID' headerText='Customer ID' width='120'></e-column>
      <e-column field='Freight' headerText='Freight' width='120' format='C2' textAlign='Right'></e-column>
      <e-column field='ShipCity' headerText='Ship City' width='130'></e-column>
    </e-columns>
  </ejs-grid>`
})
export class App implements OnInit {
  public data?: object[];
  public selectionOptions?: SelectionSettingsModel;

  ngOnInit(): void {
    this.data = orderDetails;
    this.selectionOptions = { type: 'Multiple' };
  }
}
```

## Drag to Another Grid

Set `allowRowDragAndDrop` to `true` on the source grid. Set `rowDropSettings.targetID` to the `id` of the destination grid. In this sample both grids point to each other, so rows move in both directions.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, PageService, RowDDService, RowDropSettingsModel, SelectionService, SelectionSettingsModel } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [PageService, SelectionService, RowDDService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid id='Grid' [dataSource]='data' [allowRowDragAndDrop]='true'
               [rowDropSettings]='rowDropOptions' [selectionSettings]='selectionOptions'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=120></e-column>
      <e-column field='CustomerID' headerText='Customer ID' width=150></e-column>
      <e-column field='ShipCity' headerText='Ship City' width=150></e-column>
      <e-column field='ShipName' headerText='Ship Name' width=150></e-column>
    </e-columns>
  </ejs-grid>
  <ejs-grid id='DestGrid' [dataSource]='destGridData' [allowRowDragAndDrop]='true'
    [rowDropSettings]='destRowDropOptions' [selectionSettings]='selectionOptions'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=120></e-column>
      <e-column field='CustomerID' headerText='Customer ID' width=150></e-column>
      <e-column field='ShipCity' headerText='Ship City' width=150></e-column>
      <e-column field='ShipName' headerText='Ship Name' width=150></e-column>
    </e-columns>
  </ejs-grid>`
})
export class App implements OnInit {
  public data?: object[];
  public destGridData?: object[];
  public rowDropOptions?: RowDropSettingsModel;
  public destRowDropOptions?: RowDropSettingsModel;
  public selectionOptions?: SelectionSettingsModel;

  ngOnInit(): void {
    this.data = data;
    this.destGridData = [];
    this.rowDropOptions = { targetID: 'DestGrid' };
    this.destRowDropOptions = { targetID: 'Grid' };
    this.selectionOptions = { type: 'Multiple' };
  }
}
```

> Row drag and drop is not supported with virtual scrolling or frozen rows and columns. Inject `RowDDService` in `providers`.

## Drag to a Custom Component

Set `allowRowDragAndDrop` and put the target component's `id` in `rowDropSettings.targetID`. `rowDrop` fires on every drop on the target, whether or not it succeeds. Check where the row landed, set `args.cancel` to `true` to stop the default action, then add the rows to the target and delete them from the grid. The docs describe the target as a custom component. The sample below uses a TreeGrid.

This example moves rows from a Grid into a TreeGrid (`@syncfusion/ej2-angular-treegrid`):

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { GridComponent, GridModule, PageService, RowDDService, RowDragEventArgs, SelectionService } from '@syncfusion/ej2-angular-grids';
import { TreeGridAllModule, TreeGridComponent } from '@syncfusion/ej2-angular-treegrid';
import { isNullOrUndefined } from '@syncfusion/ej2-base';
import { sampleGridData } from './datasource';

@Component({
  imports: [GridModule, TreeGridAllModule],
  providers: [PageService, SelectionService, RowDDService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid #grid id='Grid' [dataSource]='sourceData' [allowPaging]="true" [allowSelection]="true"
               [allowRowDragAndDrop]="true" [selectionSettings]="selectionOptions" [rowDropSettings]="srcDropOptions"
               (rowDrop)='onRowDrop($event)' [editSettings]="gridEditSettings">
    <e-columns>
      <e-column field='taskID' headerText='Task ID' textAlign='Right' width=90></e-column>
      <e-column field='taskName' headerText='Task Name' width=180></e-column>
      <e-column field='startDate' headerText='Start Date' textAlign='Right' format='yMd' width=120></e-column>
      <e-column field='duration' headerText='Duration' textAlign='Right' width=80></e-column>
    </e-columns>
  </ejs-grid>
  <ejs-treegrid #treegrid id='TreeGrid' childMapping='subtasks' [editSettings]='treeGridEditSettings'>
    <e-columns>
      <e-column field='taskID' headerText='Task ID' textAlign='Right' width=90></e-column>
      <e-column field='taskName' headerText='Task Name' width=180></e-column>
      <e-column field='startDate' headerText='Start Date' textAlign='Right' format='yMd' width=90></e-column>
      <e-column field='duration' headerText='Duration' textAlign='Right' width=80></e-column>
    </e-columns>
  </ejs-treegrid>`
})
export class App implements OnInit {
  @ViewChild('grid') gridObject!: GridComponent;
  @ViewChild('treegrid') treeGridObject!: TreeGridComponent;
  public sourceData: Object[] = [];
  public selectionOptions?: Object;
  public srcDropOptions?: Object;
  public gridEditSettings?: Object;
  public treeGridEditSettings?: Object;

  ngOnInit(): void {
    this.sourceData = sampleGridData;
    this.selectionOptions = { type: 'Multiple' };
    this.srcDropOptions = { targetID: 'TreeGrid' };
    this.gridEditSettings = { allowDeleting: true };
    this.treeGridEditSettings = { allowAdding: true, allowEditing: true };
  }

  onRowDrop(args: RowDragEventArgs) {
    if ((args.target as Element).closest('.e-treegrid')) {
      args.cancel = true;
      const rowIndex = !isNullOrUndefined((args.target as Element).closest('.e-row'))
        ? ((args.target as HTMLElement).closest('.e-row') as any).rowIndex
        : 0;
      for (let i = 0; i < (args.data as Object[]).length; i++) {
        this.treeGridObject.addRecord((args.data as Object[])[i], rowIndex);
        this.gridObject.deleteRecord('taskID', (args.data as Object[])[i]);
      }
    }
  }
}
```

## Hide the Drag Icons

The Grid shows a drag icon on each row by default. To hide the icons, set `rowDropSettings.targetID` to the Grid's own `id`. Then handle `rowDrop`: set `args.cancel` to `true` and call `reorderRows` yourself.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { GridComponent, GridModule, RowDDService, RowDragEventArgs, SelectionService } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [SelectionService, RowDDService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid #grid id="Grid" [dataSource]="data" [allowRowDragAndDrop]="true"
               [selectionSettings]="selectOptions" [rowDropSettings]="rowDropOptions" (rowDrop)="rowDrop($event)">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="120" textAlign="Right"></e-column>
      <e-column field="CustomerID" headerText="Customer Name" width="130"></e-column>
      <e-column field="OrderDate" headerText="Order Date" width="120" format="yMd" textAlign="Right"></e-column>
      <e-column field="Freight" headerText="Freight" width="120" format="C2" textAlign="Right"></e-column>
      <e-column field="ShipCity" headerText="Ship City" width="130"></e-column>
    </e-columns>
  </ejs-grid>`
})
export class App implements OnInit {
  public data: Object[] = [];
  public selectOptions?: Object;
  public rowDropOptions?: object;
  @ViewChild('grid') public grid?: GridComponent;

  ngOnInit(): void {
    this.data = data;
    this.selectOptions = { type: 'Multiple' };
    this.rowDropOptions = { targetID: 'Grid' };
  }

  rowDrop(args: RowDragEventArgs): void {
    args.cancel = true;
    const value = [];
    for (let r = 0; r < (args.rows as Element[]).length; r++) {
      value.push((args.fromIndex as number) + r);
    }
    (this.grid as GridComponent).reorderRows(value, args.dropIndex as number);
  }
}
```

> Enable selection so users can select rows before dragging. For several rows, set `selectionSettings.type` to `Multiple`.

## Events

| Event | When it fires |
|---|---|
| `rowDragStartHelper` | The user clicks the drag icon or a row. Set `args.cancel` to `true` to block the drag for certain rows. |
| `rowDragStart` | Dragging begins. Use it to initialize drag logic. |
| `rowDrag` | Continuously while a row is dragged. Use it for live feedback. |
| `rowDrop` | A row is dropped on a target. Use it for custom drop handling. |

### Event sample

`rowDragStartHelper` cancels the drag for order 10248. `rowDragStart` cancels every drag in this sample, so remove that line to let drags continue. `rowDrag` marks the dragged rows. `rowDrop` reorders the rows.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { GridComponent, GridModule, RowDDService, RowDragEventArgs, SelectionService } from '@syncfusion/ej2-angular-grids';
import { orderDetails } from './datasource';

@Component({
  imports: [GridModule],
  providers: [SelectionService, RowDDService],
  standalone: true,
  selector: 'app-root',
  template: `<p style="color:red; text-align:center" id="message">{{ message }}</p>
  <ejs-grid #grid id="Grid" [dataSource]="data" [allowPaging]="true" [allowRowDragAndDrop]="true"
    [selectionSettings]="selectOptions" (rowDragStartHelper)="rowDragStartHelper($event)"
    (rowDragStart)="rowDragStart($event)" (rowDrag)="rowDrag($event)" (rowDrop)="rowDrop($event)">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="120" textAlign="Right"></e-column>
      <e-column field="CustomerID" headerText="Customer Name" width="130"></e-column>
      <e-column field="OrderDate" headerText="Order Date" width="120" format="yMd" textAlign="Right"></e-column>
      <e-column field="Freight" headerText="Freight" width="120" format="C2" textAlign="Right"></e-column>
    </e-columns>
  </ejs-grid>`
})
export class App implements OnInit {
  public data: Object[] = [];
  public selectOptions?: Object;
  public message?: string;
  @ViewChild('grid') public grid!: GridComponent;

  ngOnInit(): void {
    this.data = orderDetails;
    this.selectOptions = { type: 'Multiple' };
  }

  rowDragStartHelper(args: RowDragEventArgs): void {
    this.message = 'rowDragStartHelper event triggered';
    if (((args.data as any[])[0]).OrderID === 10248) {
      args.cancel = true;
    }
  }

  rowDragStart(args: RowDragEventArgs): void {
    this.message = 'rowDragStart event triggered';
    args.cancel = true;
  }

  rowDrag(args: RowDragEventArgs): void {
    this.message = 'rowDrag event triggered';
    (args.rows as Element[]).forEach((row: Element) => row.classList.add('drag-limit'));
  }

  rowDrop(args: RowDragEventArgs): void {
    this.message = 'rowDrop event triggered';
    const value = [];
    for (let r = 0; r < (args.rows as Element[]).length; r++) {
      value.push((args.fromIndex as number) + r);
    }
    this.grid.reorderRows(value, args.dropIndex as number);
  }
}
```

Define a `.drag-limit` CSS class in your stylesheet to style the dragged rows.

## Limitations

Row drag and drop does not work with:
- Row template
- Detail template
- Hierarchy grid
- Row pinning
- Virtual scrolling beyond the grid viewport

Also, per the docs note, it is not supported with virtual scrolling or frozen rows and columns.

## See Also

- Sorting data in the Syncfusion Grid
- Filtering data in the Syncfusion Grid
