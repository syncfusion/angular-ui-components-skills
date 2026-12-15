# Command Column in Angular Grid

The command column adds CRUD action buttons (Edit, Delete, Save, Cancel) or custom buttons to each row. Users edit, delete and save a row from inside the grid, and you handle custom buttons through the `commandClick` event.

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Enable Command Column](#enable-command-column)
- [Built-in Commands](#built-in-commands)
- [Custom Command Column](#custom-command-column)
- [Command Events](#command-events)
- [Conditional Commands](#conditional-commands)
- [Styling Commands](#styling-commands)
- [Troubleshooting](#troubleshooting)

## When to Use This Skill

Use this skill when you need to:
- **Add row-level action buttons** such as Edit, Delete, Save and Cancel
- **Edit or delete from the row** instead of using the toolbar
- **Add custom buttons** that run your own logic, such as a Details dialog
- **Respond to button clicks** with `commandClick`
- **Show different buttons by role or row data**
- **Style the buttons** with CSS classes and icons

## Enable Command Column

Set the column `commands` property to an array of `CommandModel`. Add `CommandColumnService` and `EditService` to the component `providers`. The service runs the command logic. Without it, the buttons do not render.

```typescript
import { Component } from '@angular/core';
import { GridModule, EditService, CommandColumnService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, CommandColumnService],
  template: `<ejs-grid [dataSource]="data">
    <!-- columns -->
  </ejs-grid>`
})
export class AppComponent {
  public data: object[] = [];
}
```

Built-in command types:

| Command | Action |
|---------|--------|
| `Edit` | Starts inline editing for the row |
| `Delete` | Removes the row |
| `Save` | Saves the changes made to the edited row |
| `Cancel` | Discards the changes and leaves edit mode |

## Built-in Commands

Define all four commands in one column. While a row is in edit mode, the grid shows Save and Cancel and hides Edit and Delete. Otherwise it shows Edit and Delete. Enable `allowEditing` and `allowDeleting` in `editSettings`, and mark one column as the primary key.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, EditService, CommandColumnService, CommandModel, EditSettingsModel } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, CommandColumnService],
  template: `
    <ejs-grid [dataSource]="data" [editSettings]="editSettings" height="310px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" isPrimaryKey="true" width="100"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
        <e-column field="Freight" headerText="Freight" textAlign="Right" editType="numericedit" width="120" format="C2"></e-column>
        <e-column field="ShipCountry" headerText="Ship Country" editType="dropdownedit" width="150"></e-column>
        <e-column headerText="Commands" width="120" [commands]="commands"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data: object[] = [
    { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38, ShipCountry: 'France' },
    { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61, ShipCountry: 'Germany' }
  ];
  public editSettings?: EditSettingsModel;
  public commands?: CommandModel[];

  ngOnInit(): void {
    this.editSettings = { allowEditing: true, allowDeleting: true };
    this.commands = [
      { type: 'Edit', buttonOption: { cssClass: 'e-flat', iconCss: 'e-edit e-icons' } },
      { type: 'Delete', buttonOption: { cssClass: 'e-flat', iconCss: 'e-delete e-icons' } },
      { type: 'Save', buttonOption: { cssClass: 'e-flat', iconCss: 'e-update e-icons' } },
      { type: 'Cancel', buttonOption: { cssClass: 'e-flat', iconCss: 'e-cancel-icon e-icons' } }
    ];
  }
}
```

To show only some actions, list only those types. For example, `[{ type: 'Edit' }, { type: 'Delete' }]` gives Edit and Delete. Add Save and Cancel too if rows must be saved from the command column.

## Custom Command Column

A command without a `type` is a custom button. Set its label with `buttonOption.content` and handle the click in `commandClick`. `args.rowData` holds the clicked row. The example opens a dialog that shows extra row details.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { CommonModule } from '@angular/common';
import { GridModule, GridComponent, EditService, CommandColumnService, CommandModel, CommandClickEventArgs, EditSettingsModel } from '@syncfusion/ej2-angular-grids';
import { DialogModule } from '@syncfusion/ej2-angular-popups';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, DialogModule, CommonModule],
  providers: [EditService, CommandColumnService],
  template: `
    <ejs-grid #grid [dataSource]="data" [editSettings]="editSettings" (commandClick)="commandClick($event)" height="310px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" isPrimaryKey="true" width="100"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
        <e-column field="Freight" headerText="Freight" textAlign="Right" editType="numericedit" width="120" format="C2"></e-column>
        <e-column field="ShipCountry" headerText="Ship Country" editType="dropdownedit" width="150"></e-column>
        <e-column headerText="Commands" width="140" [commands]="commands"></e-column>
      </e-columns>
    </ejs-grid>
    <ejs-dialog header="Row Information" [content]="dialogContent" showCloseIcon="true" width="400px"
                [visible]="dialogVisible" (close)="dialogClose()">
      <ng-template #dialogContent>
        <ng-container *ngIf="rowData">
          <p><b>Ship Name:</b> {{ rowData.ShipName }}</p>
          <p><b>Ship Postal Code:</b> {{ rowData.ShipPostalCode }}</p>
          <p><b>Ship Address:</b> {{ rowData.ShipAddress }}</p>
        </ng-container>
      </ng-template>
    </ejs-dialog>`
})
export class AppComponent implements OnInit {
  @ViewChild('grid') grid!: GridComponent;
  public data: object[] = [
    { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38, ShipCountry: 'France',
      ShipName: 'Vins et alcools Chevalier', ShipPostalCode: '51100', ShipAddress: '59 rue de l\'Abbaye' },
    { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61, ShipCountry: 'Germany',
      ShipName: 'Toms Spezialitäten', ShipPostalCode: '44087', ShipAddress: 'Luisenstr. 48' }
  ];
  public editSettings?: EditSettingsModel;
  public commands?: CommandModel[];
  public rowData: any;
  public dialogVisible = false;

  ngOnInit(): void {
    this.editSettings = { allowEditing: true, allowDeleting: true };
    this.commands = [{ buttonOption: { content: 'Details', cssClass: 'e-flat' } }];
  }

  commandClick(args: CommandClickEventArgs): void {
    this.rowData = args.rowData;
    if (this.rowData) { this.dialogVisible = true; }
  }

  dialogClose(): void { this.dialogVisible = false; }
}
```

## Command Events

`commandClick` fires when any command button is clicked. Its args (`CommandClickEventArgs`) include:

| Property | Content |
|----------|---------|
| `rowData` | Data object of the clicked row |
| `target` | The clicked button element |
| `commandColumn` | The `CommandModel` of the clicked button, with `type` and `buttonOption` |
| `cancel` | Set to `true` to stop the action |

When a grid mixes built-in and custom buttons, tell them apart with `args.commandColumn.type` and `buttonOption.content`.

```typescript
import { Component } from '@angular/core';
import { GridModule, EditService, CommandColumnService, CommandModel, CommandClickEventArgs } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, CommandColumnService],
  template: `
    <ejs-grid [dataSource]="data" [editSettings]="{ allowEditing: true, allowDeleting: true }"
              (commandClick)="onCommand($event)">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" width="100"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
        <e-column headerText="Actions" width="200" [commands]="commands"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  public data: object[] = [{ OrderID: 10248, CustomerID: 'VINET' }, { OrderID: 10249, CustomerID: 'TOMSP' }];
  public commands: CommandModel[] = [
    { type: 'Edit', buttonOption: { cssClass: 'e-flat' } },
    { type: 'Delete', buttonOption: { cssClass: 'e-flat' } },
    { type: 'Save', buttonOption: { cssClass: 'e-flat' } },
    { type: 'Cancel', buttonOption: { cssClass: 'e-flat' } },
    { buttonOption: { content: 'Archive', cssClass: 'e-flat' } }
  ];

  onCommand(args: CommandClickEventArgs): void {
    const type = args.commandColumn?.type;
    if (type) {
      console.log(`Built-in ${type} on`, args.rowData);
    } else {
      console.log(`Custom "${args.commandColumn?.buttonOption?.content}" on`, args.rowData);
    }
  }
}
```

You can also give a custom command its own handler with `buttonOption.click`. It runs for that button only.

## Conditional Commands

The `commands` array is the same for every row. To change buttons per row or per user, use one of these approaches.

**By user role.** Build the `commands` array once in `ngOnInit` from the role. Do not call a function in the binding, because Angular would recreate the array on every change detection. Treat the role as a display hint only. Enforce permissions on the server.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, EditService, CommandColumnService, CommandModel } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, CommandColumnService],
  template: `
    <ejs-grid [dataSource]="data" [editSettings]="{ allowEditing: true, allowDeleting: true }">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" width="100"></e-column>
        <e-column field="CustomerID" headerText="Customer" width="120"></e-column>
        <e-column headerText="Actions" width="200" [commands]="commands"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data: object[] = [{ OrderID: 10248, CustomerID: 'VINET' }];
  public userRole: 'admin' | 'user' = 'user';   // from your auth service
  public commands: CommandModel[] = [];

  ngOnInit(): void {
    this.commands = this.userRole === 'admin'
      ? [
          { type: 'Edit', buttonOption: { cssClass: 'e-flat' } },
          { type: 'Delete', buttonOption: { cssClass: 'e-flat' } },
          { buttonOption: { content: 'Audit', cssClass: 'e-flat', click: (e: any) => console.log('Audit', e) } }
        ]
      : [
          { type: 'Edit', buttonOption: { cssClass: 'e-flat' } },
          { buttonOption: { content: 'View', cssClass: 'e-flat', click: (e: any) => console.log('View', e) } }
        ];
  }
}
```

**By row data.** Use a column template with `*ngIf` and call grid methods yourself. This replaces the built-in command column, so you handle the actions in code.

```typescript
import { Component, ViewChild } from '@angular/core';
import { CommonModule } from '@angular/common';
import { GridModule, GridComponent, EditService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, CommonModule],
  providers: [EditService],
  template: `
    <ejs-grid #grid [dataSource]="data" [editSettings]="editSettings">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" width="100"></e-column>
        <e-column field="Status" headerText="Status" width="120"></e-column>
        <e-column headerText="Actions" width="220">
          <ng-template #template let-data>
            <button class="e-btn e-small" (click)="editRow(data)">Edit</button>
            <button *ngIf="data.Status !== 'Completed'" class="e-btn e-small e-danger" (click)="deleteRow(data)">Delete</button>
            <button *ngIf="data.Status === 'Pending'" class="e-btn e-small e-success" (click)="complete(data)">Complete</button>
          </ng-template>
        </e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') grid!: GridComponent;
  public data: any[] = [
    { OrderID: 10248, Status: 'Pending' },
    { OrderID: 10249, Status: 'Completed' }
  ];
  public editSettings = { allowEditing: true, allowDeleting: true, mode: 'Dialog' as const };

  private select(row: any): void {
    this.grid.selectRow(this.grid.getRowIndexByPrimaryKey(row.OrderID));
  }
  editRow(row: any): void { this.select(row); this.grid.startEdit(); }
  deleteRow(row: any): void { this.select(row); this.grid.deleteRecord(); }
  complete(row: any): void { row.Status = 'Completed'; this.grid.refresh(); }
}
```

## Styling Commands

`buttonOption` takes `cssClass`, `iconCss`, `content` and `click`. Use the built-in `e-icons` classes for icons. Add `e-flat`, `e-outline`, `e-primary`, `e-success`, `e-danger`, `e-warning` or `e-info` for the button look, and `e-small` for a smaller size.

```typescript
import { Component } from '@angular/core';
import { GridModule, EditService, CommandColumnService, CommandModel } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, CommandColumnService],
  template: `
    <ejs-grid [dataSource]="data" [editSettings]="{ allowEditing: true, allowDeleting: true }">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" width="100"></e-column>
        <e-column headerText="Actions" width="200" [commands]="commands"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  public data: object[] = [{ OrderID: 10248 }, { OrderID: 10249 }];
  public commands: CommandModel[] = [
    { type: 'Edit', buttonOption: { cssClass: 'e-flat e-outline', iconCss: 'e-icons e-edit' } },
    { type: 'Delete', buttonOption: { cssClass: 'e-flat e-danger', iconCss: 'e-icons e-delete' } },
    { buttonOption: { content: 'Archive', cssClass: 'e-flat e-warning' } }
  ];
}
```

For custom rules, add a class to `cssClass` and style it in global `styles.css`:

```css
.e-grid .e-unboundcell .e-btn.my-command { padding: 4px 8px; font-size: 12px; }
.e-grid .e-unboundcell .e-btn.my-command:hover { opacity: 0.8; }
```

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Buttons do not appear | `CommandColumnService` missing | Add it to `providers` |
| Edit or Delete does nothing | `allowEditing` or `allowDeleting` is off, or `EditService` is missing | Set both in `editSettings` and add `EditService` |
| Edit or Delete hits the wrong row | No primary key | Set `isPrimaryKey="true"` on the unique column |
| Cannot tell custom from built-in click | Both raise `commandClick` | Check `args.commandColumn.type` (empty for custom) |
| Buttons identical on every row | `commands` is column-wide | Use a column template with `*ngIf` |
