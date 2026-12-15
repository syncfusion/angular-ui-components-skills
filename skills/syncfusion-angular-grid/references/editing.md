# Editing

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Critical Rules](#critical-rules)
- [Edit Types](#edit-types)
- [Inline Editing](#inline-editing)
- [Dialog Editing](#dialog-editing)
  - [Dialog Editing Setup](#dialog-editing-setup)
  - [Customize the Edit Dialog](#customize-the-edit-dialog)
  - [Show or Hide Columns in the Dialog](#show-or-hide-columns-in-the-dialog)
  - [Dialog Template (Custom Form)](#dialog-template-custom-form)
  - [Wizard-Like Dialog](#wizard-like-dialog)
  - [Customize the Dialog Footer](#customize-the-dialog-footer)
- [Batch Editing](#batch-editing)
- [Cell Editing](#cell-editing)
- [Edit Templates](#edit-templates)
- [Validation](#validation)
- [Persisting Changes](#persisting-changes)
- [Undo/Redo](#undoredo)
  - [Undo/Redo with Toolbar (Normal Mode)](#undoredo-with-toolbar-normal-mode)
  - [Undo/Redo with Keyboard Shortcuts](#undoredo-with-keyboard-shortcuts)
  - [Undo/Redo for Batch Editing](#undoredo-for-batch-editing)
  - [Limit the Undo/Redo Stack](#limit-the-undoredo-stack)
- [Cancel Cell Editing Based on Condition](#cancel-cell-editing-based-on-condition)
- [Single-Click Cell Editing](#single-click-cell-editing)
- [Editing Behaviors and Shortcuts](#editing-behaviors-and-shortcuts)
- [Disable Editing for Columns, Rows and Cells](#disable-editing-for-columns-rows-and-cells)
- [Custom Delete Confirmation Dialog](#custom-delete-confirmation-dialog)
- [Boolean Column Single-Click Toggle](#boolean-column-single-click-toggle)
- [Enum Column Edit Template](#enum-column-edit-template)
- [Complex Column Editing](#complex-column-editing)
- [Foreign Key Column Editing](#foreign-key-column-editing)
- [Prevent Duplicate Rows](#prevent-duplicate-rows)
- [External CRUD Operations](#external-crud-operations)
- [External Form Editing](#external-form-editing)
- [Always-Editable Template Column](#always-editable-template-column)
- [Batch Editing Advanced Scenarios](#batch-editing-advanced-scenarios)
  - [Update a Dependent Column](#update-a-dependent-column)
  - [New Row at the Bottom](#new-row-at-the-bottom)
  - [Confirmation Dialog](#confirmation-dialog)
  - [Immediate Save](#immediate-save)
  - [Single-Click and Arrow-Key Navigation](#single-click-and-arrow-key-navigation)
  - [Disable a Specific Cell](#disable-a-specific-cell)
- [Troubleshooting](#troubleshooting)

## When to Use This Skill

Use this skill when you need to:
- **Enable inline editing** — Allow users to edit cells directly in the grid
- **Dialog-based editing** — Open dialog forms for editing row data
- **Batch editing** — Allow multiple row edits before saving
- **Validation** — Validate data before saving with error handling
- **Custom edit templates** — Create specialized edit forms for complex data
- **CRUD operations** — Add, update, and delete records through the grid
- **Edit mode control** — Manage edit mode entry and exit
- **Data persistence** — Save edited data to backend services
- **Edit events** — Hook into before/after edit lifecycle events
- **Primary key requirement** — Ensure proper data manipulation with primary keys

## Overview

Grid supports multiple editing modes to add, update, and delete records. Configure edit types and validation rules to match your requirements.

## Critical Rules

#### Rule 1: Primary Key Required for Data Manipulation Methods

Data manipulation methods (`addRecord()`, `deleteRecord()`, `setCellValue()`, etc.) **fail silently** without a primary key. Always mark one column as primary key.

```typescript
// ❌ WRONG - Editing methods fail silently
<e-column field="OrderID"></e-column>
<e-column field="CustomerName"></e-column>

// ✅ CORRECT - Mark ID column as primary key
<e-column field="OrderID" [isPrimaryKey]="true" width="100"></e-column>
<e-column field="CustomerName" width="150"></e-column>

// Now these methods work:
this.gridComponent.addRecord(newData);        // ✅ Works
this.gridComponent.deleteRecord('OrderID', record);  // ✅ Works
this.gridComponent.setCellValue(rowIndex, 'Freight', 500);  // ✅ Works
```

Why? Grid uses the primary key to identify which row to update or delete. Without it, there's no way to map changes back to the data source.

#### Rule 2: Edit Methods Require editSettings Configuration

Edit methods like `addRecord()`, `updateRecord()`, `deleteRecord()` **fail silently** without proper configuration. Must:
1. Set `[editSettings]` with `allowAdding: true`, `allowEditing: true`, `allowDeleting: true`
2. Inject `EditService` in `providers`

```typescript
// ❌ WRONG - addRecord() fails silently
import { Component } from '@angular/core';
import { GridComponent } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-grid',
  template: `<ejs-grid [dataSource]="data"></ejs-grid>`
})
export class GridComponent {
  data = [...];
  
  addNewRecord() {
    this.gridComponent.addRecord({ OrderID: 10251, CustomerName: 'NEW' });  // ❌ Fails silently
  }
}

// ✅ CORRECT - Full setup required
import { Component, ViewChild } from '@angular/core';
import { GridComponent, EditService, ToolbarService } from '@syncfusion/ej2-angular-grids';
import { EditSettingsModel, ToolbarItems } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-grid',
  template: `
    <ejs-grid #grid 
      [dataSource]="data" 
      [editSettings]="editSettings"
      [toolbar]="toolbarItems">
      <e-columns>
        <e-column field="OrderID" [isPrimaryKey]="true" width="100"></e-column>
        <e-column field="CustomerName" width="150"></e-column>
        <e-column field="Freight" type="number" width="100"></e-column>
      </e-columns>
    </ejs-grid>
  `,
  providers: [EditService, ToolbarService]  // ✅ MUST inject EditService
})
export class GridComponent {
  @ViewChild('grid') gridComponent!: GridComponent;
  
  editSettings: EditSettingsModel = {
    allowAdding: true,    // ✅ Enable add
    allowEditing: true,   // ✅ Enable edit
    allowDeleting: true,  // ✅ Enable delete
    mode: 'Normal'        // 'Normal' (inline), 'Dialog', 'Batch'
  };

  toolbarItems: ToolbarItems[] = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
  data = [...];
  
  addNewRecord() {
    this.gridComponent.addRecord({ OrderID: 10251, CustomerName: 'NEW' });  // ✅ Works
  }
}
```

---

## Edit Types

Grid offers three main edit types:

```typescript
import { Component } from '@angular/core';
import { EditSettingsModel, ToolbarItems } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-edit-types-grid',
  template: `
    <ejs-grid [dataSource]="data" 
              [editSettings]="editSettings"
              [toolbar]="toolbarItems"
              [allowPaging]="true">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" [isPrimaryKey]="true" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class EditTypesGridComponent {
  editSettings: EditSettingsModel = {
    allowEditing: true,
    allowAdding: true,
    allowDeleting: true,
    mode: 'Normal'  // 'Normal' (inline), 'Dialog', 'Batch'
  };

  toolbarItems: ToolbarItems[] = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];

  data = [
    { OrderID: 10248, CustomerName: 'VINET', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', Freight: 11.61 }
  ];
}
```

## Inline Editing

Edit cells directly in the grid:

```typescript
import { Component } from '@angular/core';
import { EditSettingsModel } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-inline-edit-grid',
  template: `
    <ejs-grid [dataSource]="data" 
              [editSettings]="editSettings"
              [toolbar]="['Add', 'Edit', 'Delete', 'Update', 'Cancel']">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" [isPrimaryKey]="true" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class InlineEditGridComponent {
  editSettings: EditSettingsModel = {
    allowEditing: true,
    allowAdding: true,
    mode: 'Normal'  // Inline edit
  };

  data = [
    { OrderID: 10248, CustomerName: 'VINET', ShipCity: 'Reims', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', ShipCity: 'München', Freight: 11.61 }
  ];
}
```

## Dialog Editing

Edit records in a modal dialog:

```typescript
import { Component } from '@angular/core';
import { EditSettingsModel, DialogEditEventArgs } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-dialog-edit-grid',
  template: `
    <ejs-grid [dataSource]="data" 
              [editSettings]="editSettings"
              [toolbar]="['Add', 'Edit', 'Delete', 'Update', 'Cancel']"
              (actionBegin)="onActionBegin($event)">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" [isPrimaryKey]="true" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class DialogEditGridComponent {
  editSettings: EditSettingsModel = {
    allowEditing: true,
    allowAdding: true,
    mode: 'Dialog'  // Dialog edit mode
  };

  data = [
    { OrderID: 10248, CustomerName: 'VINET', ShipCity: 'Reims', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', ShipCity: 'München', Freight: 11.61 }
  ];

  onActionBegin(args: any) {
    if (args.requestType === 'save') {
      console.log('Saving record:', args.data);
    }
  }
}
```

### Dialog Editing Setup

Set `editSettings.mode` to `Dialog`. The grid opens a modal form for the row, so users edit all fields at once and the grid stays locked until the dialog closes. Inject `EditService` and `ToolbarService`. Column `editType` and `validationRules` apply to the dialog fields.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, EditService, ToolbarService, EditSettingsModel, ToolbarItems } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService],
  template: `
    <ejs-grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar" height="273px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" [validationRules]="orderIDRules"
                  isPrimaryKey="true" width="100"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" [validationRules]="customerIDRules" width="120"></e-column>
        <e-column field="Freight" headerText="Freight" textAlign="Right" editType="numericedit"
                  [validationRules]="freightRules" width="120" format="C2"></e-column>
        <e-column field="ShipCountry" headerText="Ship Country" editType="dropdownedit" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data: object[] = [
    { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38, ShipCountry: 'France' },
    { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61, ShipCountry: 'Germany' }
  ];
  public editSettings?: EditSettingsModel;
  public toolbar?: ToolbarItems[];
  public orderIDRules = { required: true, number: true };
  public customerIDRules = { required: true };
  public freightRules = { min: 1, max: 1000 };

  ngOnInit(): void {
    this.editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Dialog' };
    this.toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
  }
}
```

### Customize the Edit Dialog

Handle `actionComplete` and read the `dialog` property of the event args. The `requestType` value tells you which action fired:

| requestType | Meaning |
|-------------|---------|
| `beginEdit` | Editing an existing record |
| `add` | Creating a new record |
| `save` | Saving a new or existing record |
| `delete` | Deleting a record |

You can change the header, close icon, height and width. Change button text through `L10n.load` with the `SaveButton` and `CancelButton` keys. `dialog` is not in the event type, so cast to `any`. The dialog has a `max-height` calculated from the window height (about 658px on a 1920 x 1080 screen).

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, EditService, ToolbarService, EditEventArgs, EditSettingsModel, ToolbarItems } from '@syncfusion/ej2-angular-grids';
import { L10n } from '@syncfusion/ej2-base';

L10n.load({
  'en-US': { grid: { SaveButton: 'Submit', CancelButton: 'Discard' } }
});

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService],
  template: `
    <ejs-grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar"
              (actionComplete)="actionComplete($event)" height="273px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" [validationRules]="{ required: true, number: true }" width="100"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" [validationRules]="{ required: true }" width="120"></e-column>
        <e-column field="Freight" headerText="Freight" editType="numericedit" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data: object[] = [
    { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38 },
    { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61 }
  ];
  public editSettings?: EditSettingsModel;
  public toolbar?: ToolbarItems[];

  ngOnInit(): void {
    this.editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Dialog' };
    this.toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
  }

  actionComplete(args: EditEventArgs): void {
    if (args.requestType === 'beginEdit' || args.requestType === 'add') {
      const dialog = (args as any).dialog;
      dialog.showCloseIcon = false;
      dialog.height = 300;
      dialog.width = 300;
      dialog.header = args.requestType === 'beginEdit'
        ? 'Edit Record of ' + (args.rowData as any)['CustomerID']
        : 'New Customer';
    }
  }
}
```

### Show or Hide Columns in the Dialog

Change `column.visible` in `actionBegin` to show fields only while editing or adding. Reset them on `save`. In this example `CustomerID` starts hidden and shows in the dialog, while `ShipCountry` is hidden during edit.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { GridModule, GridComponent, Column, EditService, ToolbarService, EditEventArgs, EditSettingsModel, ToolbarItems } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService],
  template: `
    <ejs-grid #grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar"
              (actionBegin)="actionBegin($event)" height="273px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" width="100"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" [visible]="false" [validationRules]="{ required: true }" width="120"></e-column>
        <e-column field="Freight" headerText="Freight" editType="numericedit" format="C2" width="120"></e-column>
        <e-column field="ShipCountry" headerText="Ship Country" editType="dropdownedit" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  @ViewChild('grid') grid!: GridComponent;
  public data: object[] = [
    { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38, ShipCountry: 'France' },
    { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61, ShipCountry: 'Germany' }
  ];
  public editSettings?: EditSettingsModel;
  public toolbar?: ToolbarItems[];

  ngOnInit(): void {
    this.editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Dialog' };
    this.toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
  }

  private setVisibility(customer: boolean, country: boolean | null): void {
    for (const col of this.grid.columns as Column[]) {
      if (col.field === 'CustomerID') { col.visible = customer; }
      else if (col.field === 'ShipCountry' && country !== null) { col.visible = country; }
    }
  }

  actionBegin(args: EditEventArgs): void {
    if (args.requestType === 'beginEdit') { this.setVisibility(true, false); }
    else if (args.requestType === 'add') { this.setVisibility(true, null); }
    else if (args.requestType === 'save') { this.setVisibility(false, true); }
  }
}
```

### Dialog Template (Custom Form)

Define the whole dialog form with `<ng-template #editSettingsTemplate let-data>` inside `ejs-grid`. Bind fields with `ngModel` and `name` attributes. `data.isAdd` is `true` when adding, so use it to lock the key field on edit. Set `editSettings.mode` to `Dialog`. The grid still validates through the Angular form you build.

### Wizard-Like Dialog

Split a long form into steps with a dialog template. Steps:

1. Set `mode: 'Dialog'` and use `#editSettingsTemplate`.
2. Show one section per step with `[hidden]="currentTab !== n"`.
3. Add Previous, Next and Save buttons. Next is disabled while the step is invalid.
4. In `actionComplete`, clear the grid's own rules (`form.ej2_instances[0].rules = {}`), hide the default footer buttons and reset `currentTab`.
5. Call `grid.endEdit()` from Save only when the Angular form is valid.

Hide the default footer with your own CSS, for example `.hide-default-buttons .e-footer-content { display: none; }` (the class name is your choice).

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { CommonModule } from '@angular/common';
import { FormsModule, NgForm } from '@angular/forms';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';
import { GridModule, GridComponent, EditService, ToolbarService, DialogEditEventArgs, EditSettingsModel, ToolbarItems } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [CommonModule, FormsModule, GridModule, ButtonModule],
  providers: [EditService, ToolbarService],
  template: `
    <ejs-grid #grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar"
              (actionComplete)="actionComplete($event)" height="273px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="120" isPrimaryKey="true"></e-column>
        <e-column field="CustomerID" headerText="Customer Name" width="120"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="120"></e-column>
        <e-column field="ShipCountry" headerText="Ship Country" width="150"></e-column>
      </e-columns>
      <ng-template #editSettingsTemplate let-data>
        <form #orderForm="ngForm">
          <div [hidden]="currentTab !== 0">
            <div class="e-float-input">
              <input [(ngModel)]="data.OrderID" name="OrderID" required [disabled]="!data.isAdd" #OrderID="ngModel" />
              <span class="e-float-line"></span>
              <label class="e-float-text e-label-top">Order ID</label>
            </div>
            <label class="e-error" *ngIf="OrderID.invalid && (OrderID.dirty || OrderID.touched)">*Order ID is required</label>
            <div class="e-float-input">
              <input [(ngModel)]="data.CustomerID" name="CustomerID" required #CustomerID="ngModel" />
              <span class="e-float-line"></span>
              <label class="e-float-text e-label-top">Customer Name</label>
            </div>
            <label class="e-error" *ngIf="CustomerID.invalid && (CustomerID.dirty || CustomerID.touched)">*Customer Name is required</label>
          </div>
          <div [hidden]="currentTab !== 1">
            <div class="e-float-input">
              <input [(ngModel)]="data.ShipCity" name="ShipCity" required #ShipCity="ngModel" />
              <span class="e-float-line"></span>
              <label class="e-float-text e-label-top">Ship City</label>
            </div>
            <div class="e-float-input">
              <input [(ngModel)]="data.ShipCountry" name="ShipCountry" />
              <span class="e-float-line"></span>
              <label class="e-float-text e-label-top">Ship Country</label>
            </div>
          </div>
          <div style="margin-top: 16px">
            <button ejs-button type="button" *ngIf="currentTab > 0" (click)="previous()">Previous</button>
            <button ejs-button type="button" *ngIf="currentTab < 1" [disabled]="OrderID.invalid || CustomerID.invalid"
                    (click)="next()" style="float: right">Next</button>
            <button ejs-button type="button" *ngIf="currentTab === 1" [disabled]="ShipCity.invalid"
                    (click)="save()" style="float: right">Save</button>
          </div>
        </form>
      </ng-template>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  @ViewChild('grid') grid!: GridComponent;
  public data: object[] = [
    { OrderID: 10248, CustomerID: 'VINET', ShipCity: 'Reims', ShipCountry: 'France' },
    { OrderID: 10249, CustomerID: 'TOMSP', ShipCity: 'Münster', ShipCountry: 'Germany' }
  ];
  public editSettings?: EditSettingsModel;
  public toolbar?: ToolbarItems[];
  public currentTab = 0;

  ngOnInit(): void {
    this.editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Dialog' };
    this.toolbar = ['Add', 'Edit', 'Delete'];
  }

  actionComplete(args: DialogEditEventArgs): void {
    if (args.requestType === 'beginEdit' || args.requestType === 'add') {
      (args as any).form.ej2_instances[0].rules = {};            // turn off grid validation
      (args.dialog as any).element.classList.add('hide-default-buttons');
      this.currentTab = 0;
    }
  }
  next(): void { this.currentTab++; }
  previous(): void { this.currentTab--; }
  save(): void { this.grid.endEdit(); }
}
```

Put the CSS rule in global `styles.css`. The dialog renders outside the component, so component-scoped styles do not reach it.

### Customize the Dialog Footer

Replace `dialog.buttons` in `actionComplete`. Each button has a `buttonModel` and a `click` handler. Use `closeEdit()` to cancel and `endEdit()` to save.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { GridModule, GridComponent, EditService, ToolbarService, EditEventArgs, EditSettingsModel, ToolbarItems } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService],
  template: `
    <ejs-grid #grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar"
              (actionComplete)="actionComplete($event)" height="273px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" width="100"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" [validationRules]="{ required: true }" width="120"></e-column>
        <e-column field="Freight" headerText="Freight" editType="numericedit" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  @ViewChild('grid') grid!: GridComponent;
  public data: object[] = [{ OrderID: 10248, CustomerID: 'VINET', Freight: 32.38 }];
  public editSettings?: EditSettingsModel;
  public toolbar?: ToolbarItems[];

  ngOnInit(): void {
    this.editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Dialog' };
    this.toolbar = ['Add', 'Edit', 'Delete'];
  }

  actionComplete(args: EditEventArgs): void {
    if (args.requestType === 'beginEdit' || args.requestType === 'add') {
      (args as any).dialog.buttons = [
        { buttonModel: { content: 'Discard', cssClass: 'e-primary' }, click: () => this.grid.editModule.closeEdit() },
        { buttonModel: { content: 'Submit', cssClass: 'e-success' }, click: () => this.grid.editModule.endEdit() }
      ];
    }
  }
}
```

## Batch Editing

Edit multiple rows before saving:

```typescript
import { Component } from '@angular/core';
import { EditSettingsModel } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-batch-edit-grid',
  template: `
    <ejs-grid [dataSource]="data" 
              [editSettings]="editSettings"
              [toolbar]="['Add', 'Delete', 'Update', 'Cancel']">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" [isPrimaryKey]="true" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class BatchEditGridComponent {
  editSettings: EditSettingsModel = {
    allowEditing: true,
    allowAdding: true,
    allowDeleting: true,
    mode: 'Batch'  // Batch edit mode
  };

  data = [
    { OrderID: 10248, CustomerName: 'VINET', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', Freight: 11.61 }
  ];
}
```

### Cell Editing

Cell editing allows users to modify individual cells inline by clicking and updating values directly within the grid. It is the fastest way to update data, enabling quick edits with a single click and immediate saving.

```typescript
import { Component } from '@angular/core';
import { EditSettingsModel, EditService, ToolbarService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-cell-edit-grid',
  providers: [EditService, ToolbarService],
  template: `
    <ejs-grid [dataSource]="data" 
              [editSettings]="editSettings"
              [toolbar]="['Add', 'Delete', 'Update', 'Cancel']">

      <e-columns>
        <e-column field="OrderID" headerText="Order ID" [isPrimaryKey]="true" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" format="C2" width="120"></e-column>
      </e-columns>

    </ejs-grid>
  `
})
export class CellEditGridComponent {

  editSettings: EditSettingsModel = {
    allowEditing: true,
    allowAdding: true,
    allowDeleting: true,
    mode: 'Cell' //Cell edit mode
  };

  data = [
    { OrderID: 10248, CustomerName: 'VINET', Freight: 32.38 },
    { OrderID: 10249, CustomerName: 'TOMSP', Freight: 11.61 }
  ];
}
```


## Edit Templates

Use custom templates for editing:

```typescript
import { Component } from '@angular/core';
import { EditSettingsModel } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-edit-template-grid',
  template: `
    <ejs-grid [dataSource]="data" 
              [editSettings]="editSettings"
              [toolbar]="['Add', 'Edit', 'Update', 'Cancel']">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" [isPrimaryKey]="true" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
        
        <!-- Custom edit template -->
        <e-column field="Freight" headerText="Freight" width="120">
          <ng-template #editTemplate let-data>
            <input type="number" step="0.01" [(ngModel)]="data.Freight" class="e-field">
          </ng-template>
        </e-column>
        
        <!-- Dropdown template -->
        <e-column field="Status" headerText="Status" width="120">
          <ng-template #editTemplate let-data>
            <select [(ngModel)]="data.Status" class="e-field">
              <option value="Pending">Pending</option>
              <option value="Completed">Completed</option>
              <option value="Cancelled">Cancelled</option>
            </select>
          </ng-template>
        </e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class EditTemplateGridComponent {
  editSettings: EditSettingsModel = {
    allowEditing: true,
    allowAdding: true,
    mode: 'Normal'
  };

  data = [
    { OrderID: 10248, CustomerName: 'VINET', Freight: 32.38, Status: 'Pending' },
    { OrderID: 10249, CustomerName: 'TOMSP', Freight: 11.61, Status: 'Completed' }
  ];
}
```

## Validation

Always match the validation rule to the column's data type. Using the wrong rule causes incorrect validation messages (e.g., applying `min`/`max` to a string column shows a number-based message like "ShipName must be at least 3" instead of "must have at least 3 characters").

Add validation rules to edited cells:

```typescript
import { Component } from '@angular/core';
import { EditSettingsModel } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-validation-grid',
  template: `
    <ejs-grid [dataSource]="data" 
              [editSettings]="editSettings"
              [toolbar]="['Add', 'Edit', 'Delete', 'Update', 'Cancel']">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" [isPrimaryKey]="true" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"
                  [validationRules]="{ required: true, minLength: 3 }"></e-column>
        <e-column field="Freight" headerText="Freight" type="number" width="120"
                  [validationRules]="{ required: true, min: 0, max: 1000 }"></e-column>
        <e-column field="OrderDate" headerText="Order Date" type="date" width="130"
                  [validationRules]="{ required: true }"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class ValidationGridComponent {
  editSettings: EditSettingsModel = {
    allowEditing: true,
    allowAdding: true,
    mode: 'Normal'
  };

  data = [
    { OrderID: 10248, CustomerName: 'VINET', Freight: 32.38, OrderDate: new Date(1996, 6, 4) },
    { OrderID: 10249, CustomerName: 'TOMSP', Freight: 11.61, OrderDate: new Date(1996, 6, 5) }
  ];
}
```

### Validation Rules Reference

| Rule | Applies to | Description | Example |
|------|-----------|-------------|---------|
| `required` | All types | Field must not be empty | `{ required: true }` |
| `minLength` | **String only** | Minimum character count | `{ minLength: 3 }` |
| `maxLength` | **String only** | Maximum character count | `{ maxLength: 50 }` |
| `min` | **Number only** | Minimum numeric value | `{ min: 0 }` |
| `max` | **Number only** | Maximum numeric value | `{ max: 10000 }` |

## Persisting Changes

Save changes to a server:

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent, EditSettingsModel, ActionEventArgs } from '@syncfusion/ej2-angular-grids';
import { HttpClient } from '@angular/common/http';

@Component({
  selector: 'app-persist-edit-grid',
  template: `
    <ejs-grid #grid
              [dataSource]="data" 
              [editSettings]="editSettings"
              [toolbar]="['Add', 'Edit', 'Delete', 'Update', 'Cancel']"
              (actionComplete)="onActionComplete($event)">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" [isPrimaryKey]="true" width="100"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="150"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class PersistEditGridComponent {
  @ViewChild('grid') grid!: GridComponent;

  editSettings: EditSettingsModel = {
    allowEditing: true,
    allowAdding: true,
    allowDeleting: true,
    mode: 'Normal'
  };

  data = [
    { OrderID: 10248, CustomerName: 'VINET' },
    { OrderID: 10249, CustomerName: 'TOMSP' }
  ];

  constructor(private http: HttpClient) { }

  onActionComplete(args: ActionEventArgs) {
    if (args.requestType === 'save') {
      // Send to server API
      this.http.post('api/orders', args.data).subscribe(
        (result) => {
          console.log('Data saved successfully:', result);
        },
        (error) => {
          console.error('Error saving data:', error);
        }
      );
    }
  }
}
```

## Undo/Redo

Undo and redo revert and reapply edit actions: cell edits, row additions and row deletions. They work in Normal (inline), Dialog, Batch and Cell editing modes.

Set `editSettings.enableUndoRedo` to `true` to turn the feature on. The grid then records each edit action in an undo stack and a redo stack. Undo moves the last action from the undo stack to the redo stack. Redo moves it back.
Two ways to trigger undo and redo:

- **Toolbar items**: add `'Undo'` and `'Redo'` to the `toolbar` array. Both buttons are disabled when there is nothing to undo or redo.
- **Keyboard shortcuts**: Ctrl+Z undoes, and Ctrl+Y or Ctrl+Shift+Z redoes. On macOS, use Cmd. The shortcuts work without the toolbar items.

Each stack holds at most `editSettings.undoRedoLimit` actions (default `20`). When the stack is full, the oldest action is removed.

### Undo/Redo with Toolbar (Normal Mode)

This example uses Normal (inline) editing. The toolbar shows Undo and Redo. The stack keeps the last 10 actions.

```typescript
import { Component } from '@angular/core';
import {
  EditService,
  EditSettingsModel,
  GridModule,
  ToolbarItems,
  ToolbarService
} from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-undo-redo-toolbar-grid',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService],
  template: `
    <ejs-grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar" height="273px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="120" textAlign="Right" [isPrimaryKey]="true"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="140"></e-column>
        <e-column field="Freight" headerText="Freight" width="120" editType="numericedit" format="C2" textAlign="Right"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class UndoRedoToolbarGridComponent {
  public data: object[] = [
    { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38 },
    { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61 },
    { OrderID: 10250, CustomerID: 'HANAR', Freight: 65.83 }
  ];

  public editSettings: EditSettingsModel = {
    allowEditing: true,
    allowAdding: true,
    allowDeleting: true,
    mode: 'Normal',
    enableUndoRedo: true,
    undoRedoLimit: 10
  };

  public toolbar: ToolbarItems[] = ['Add', 'Edit', 'Delete', 'Update', 'Cancel', 'Undo', 'Redo'];
}
```

### Undo/Redo with Keyboard Shortcuts

Keyboard shortcuts do not need the toolbar items. This example leaves `Undo` and `Redo` out of the toolbar. Edit a row, press Ctrl+Z to undo the change, and press Ctrl+Y to redo it. Use Cmd on macOS.

```typescript
import { Component } from '@angular/core';
import {
  EditService,
  EditSettingsModel,
  GridModule,
  ToolbarItems,
  ToolbarService
} from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-undo-redo-keyboard-grid',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService],
  template: `
    <ejs-grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar" height="273px">
      <e-columns>
        <e-column field="EmployeeID" headerText="Employee ID" width="120" textAlign="Right" [isPrimaryKey]="true"></e-column>
        <e-column field="Name" headerText="Name" width="160"></e-column>
        <e-column field="Department" headerText="Department" width="140"></e-column>
        <e-column field="Salary" headerText="Salary" width="120" editType="numericedit" format="C0" textAlign="Right"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class UndoRedoKeyboardGridComponent {
  public data: object[] = [
    { EmployeeID: 1, Name: 'Davolio', Department: 'Sales', Salary: 45000 },
    { EmployeeID: 2, Name: 'Fuller', Department: 'Marketing', Salary: 52000 },
    { EmployeeID: 3, Name: 'Leverling', Department: 'Support', Salary: 48000 }
  ];

  public editSettings: EditSettingsModel = {
    allowEditing: true,
    allowAdding: true,
    allowDeleting: true,
    mode: 'Normal',
    enableUndoRedo: true
  };

  // No 'Undo' or 'Redo' items: the keyboard shortcuts still work.
  public toolbar: ToolbarItems[] = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
}
```

### Undo/Redo in Dialog and Cell Modes

Set `mode` to `'Dialog'` or `'Cell'` and keep `enableUndoRedo: true`. The toolbar items and shortcuts behave the same as in Normal mode.

```typescript
public editSettings: EditSettingsModel = {
  allowEditing: true,
  allowAdding: true,
  allowDeleting: true,
  mode: 'Dialog',
  enableUndoRedo: true
};
```

### Undo/Redo for Batch Editing

Batch mode keeps changes pending until the user saves. Set `enableBatchUndoRedo` to `true` as well. The guide states that Undo and Redo stay available after a batch save only when this property is `true`.

| Property | Purpose |
|---|---|
| `enableUndoRedo` | Turns undo and redo on for all edit modes. |
| `enableBatchUndoRedo` | Turns undo and redo on for batch changes, including after the batch save. |

```typescript
import { Component } from '@angular/core';
import {
  GridModule,
  EditService,
  ToolbarService,
  PageService
} from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-grid-undo-redo',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService, PageService],
  template: `
    <ejs-grid
      [dataSource]="data"
      [editSettings]="editSettings"
      [allowPaging]="true"
      [toolbar]="toolbarOptions"
      height="265">

      <e-columns>
        <e-column field="ID" headerText="ID" width="120" textAlign="Right" [isPrimaryKey]="true"></e-column>
        <e-column field="VendorA" headerText="Vendor A (units)" width="160" textAlign="Right" editType="numericedit"></e-column>
      </e-columns>

    </ejs-grid>
  `
})
export class AppComponent {
  public editSettings = {
    allowEditing: true,
    allowAdding: true,
    allowDeleting: true,
    mode: 'Batch',
    enableUndoRedo: true,
    enableBatchUndoRedo: true
  };
  public toolbarOptions = ['Add', 'Delete', 'Update', 'Cancel', 'Undo', 'Redo'];
  public data = [
    { ID: 1, VendorA: 10 },
    { ID: 2, VendorA: 25 },
    { ID: 3, VendorA: 15 }
  ];
}

```

### Limit the Undo/Redo Stack

`editSettings.undoRedoLimit` sets the maximum number of actions kept in the undo stack and in the redo stack. The default is `20`. When a stack reaches the limit, the oldest action is removed. Raise the limit to allow more steps back. Lower it to save memory on large edit sessions. The limit applies to every edit mode, not only batch.

```typescript
import { Component } from '@angular/core';
import { EditService, EditSettingsModel, GridModule, ToolbarItems, ToolbarService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-undo-limit-grid',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService],
  template: `
    <ejs-grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar" height="273px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="120" textAlign="Right" [isPrimaryKey]="true"></e-column>
        <e-column field="Freight" headerText="Freight" width="120" editType="numericedit" format="C2"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class UndoLimitGridComponent {
  public data: object[] = [
    { OrderID: 10248, Freight: 32.38 },
    { OrderID: 10249, Freight: 11.61 }
  ];

  // Keep the last 50 actions. Without undoRedoLimit, the default is 20.
  public editSettings: EditSettingsModel = {
    allowEditing: true,
    mode: 'Normal',
    enableUndoRedo: true,
    undoRedoLimit: 50
  };

  public toolbar: ToolbarItems[] = ['Edit', 'Update', 'Cancel', 'Undo', 'Redo'];
}
```

## Cancel Cell Editing Based on Condition

Cancel the edit operations for particular a cell based on specific conditions.

```typescript
import { Component } from '@angular/core';
import { GridModule, EditService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-grid',
  standalone: true,
  imports: [GridModule],
  providers: [EditService],
  template: `
    <ejs-grid
      [dataSource]="data"
      [editSettings]="editSettings"
      (actionBegin)="onActionBegin($event)">

      <!-- columns -->

    </ejs-grid>
  `
})
export class AppComponent {

  public editSettings = { mode: 'Cell', allowEditing: true };
  public onActionBegin(args: any): void {
    if (args.requestType === 'beginEdit') {

      // Prevent editing completed orders
      if (args.rowData['Status'] === 'Completed') {
        args.cancel = true;
        alert('Cannot edit completed orders');
      }

      // Prevent editing specific column
      if (args.columnName === 'OrderID') {
        args.cancel = true;
      }
    }
  }
  public data = [
    { OrderID: 10248, Status: 'Completed' },
    { OrderID: 10249, Status: 'Pending' }
  ];
}
```

## Single-Click Cell Editing

Enable cell editing with a single click instead of double-click:

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridComponent, GridModule, EditService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-grid',
  standalone: true,
  imports: [GridModule],
  providers: [EditService],
  template: `
    <ejs-grid
      #grid
      [dataSource]="data"
      [editSettings]="editSettings"
      (click)="onClick($event)">

      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="120" textAlign="Right" [isPrimaryKey]="true"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="180"></e-column>
        <e-column field="Freight" headerText="Freight" width="120" textAlign="Right" format="C2" editType="numericedit"></e-column>
        <e-column field="Status" headerText="Status" width="150"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class AppComponent {

  @ViewChild('grid') public grid!: GridComponent;

  public editSettings = { mode: 'Cell', allowEditing: true };

  public onClick(args: any): void {
    const target = args.target;

    if (target.classList.contains('e-rowcell')) {
      const rowIndex = parseInt(target.getAttribute('data-index'), 10);
      const colIndex = parseInt(target.getAttribute('aria-colindex'), 10) - 1;

      this.grid.editModule.editCell(
        rowIndex,
        this.grid.getColumnByIndex(colIndex).field
      );
    }
  }

  public data = [
    { OrderID: 10248, CustomerName: 'VINET', Freight: 32.38, Status: 'Pending' },
    { OrderID: 10249, CustomerName: 'TOMSP', Freight: 11.61, Status: 'Completed' },
    { OrderID: 10250, CustomerName: 'HANAR', Freight: 65.83, Status: 'Pending' },
    { OrderID: 10251, CustomerName: 'VICTE', Freight: 41.34, Status: 'Processing' }
  ];
}
```

## Editing Behaviors and Shortcuts

- Double-click a row, or select it and click `Edit`, to start editing. `Add` and `Delete` toolbar items add and remove records.
- The `Insert` key adds a new row. The `Delete` key deletes the selected row.
- `columns.isIdentity="true"` makes a column read-only while editing or adding. Use it for auto-generated IDs.
- `columns.isPrimaryKey="true"` also disables editing on that column. Edit the key only if you remove the flag.
- Set `columns.allowEditing="false"` to make any other column read-only.
- Without `isPrimaryKey`, edit and delete work only for the first row. See [Troubleshooting](#troubleshooting).

## Disable Editing for Columns, Rows and Cells

Static column: `<e-column field="OrderID" [allowEditing]="false"></e-column>`.

Runtime column: get the column with `getColumnByField` and set `allowEditing`. This example lets the user pick which column is read-only.

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridModule, GridComponent, Column, EditService, ToolbarService } from '@syncfusion/ej2-angular-grids';
import { DropDownListModule, ChangeEventArgs } from '@syncfusion/ej2-angular-dropdowns';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, DropDownListModule],
  providers: [EditService, ToolbarService],
  template: `
    <ejs-dropdownlist [dataSource]="columns" [fields]="fields" index="0" width="150"
                      (change)="onChange($event)"></ejs-dropdownlist>
    <ejs-grid #grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar" height="220px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
        <e-column field="Freight" headerText="Freight" editType="numericedit" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') grid!: GridComponent;
  data = [
    { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38 },
    { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61 }
  ];
  editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true };
  toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
  columns = [
    { text: 'Customer ID', value: 'CustomerID' },
    { text: 'Freight', value: 'Freight' }
  ];
  fields = { text: 'text', value: 'value' };
  current?: Column;

  onChange(args: ChangeEventArgs): void {
    if (this.current) { this.current.allowEditing = true; }   // restore previous column
    this.current = this.grid.getColumnByField(args.value as string) as Column;
    this.current.allowEditing = false;
  }
}
```

Single row: set `args.cancel = true` in `actionBegin` when `requestType === 'beginEdit'` (see [Cancel Cell Editing Based on Condition](#cancel-cell-editing-based-on-condition)).
Single cell in Batch/Cell mode: set `args.cancel = true` in the `cellEdit` event.

## Custom Delete Confirmation Dialog

Set `showDeleteConfirmDialog: true` in `editSettings` to ask before deleting. Change the button and message text with `L10n.load` using the keys `OKButton`, `CancelButton` and `ConfirmDelete`. Change header or icon in `toolbarClick` through `grid.editModule.dialogObj` (not typed, so cast to `any`).

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridModule, GridComponent, EditService, ToolbarService } from '@syncfusion/ej2-angular-grids';
import { ClickEventArgs, Item } from '@syncfusion/ej2-angular-navigations';
import { L10n } from '@syncfusion/ej2-base';

L10n.load({
  'en-US': {
    grid: {
      OKButton: 'YES',
      CancelButton: 'Discard',
      ConfirmDelete: 'Are you sure you want to delete the selected record?'
    }
  }
});

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService],
  template: `
    <ejs-grid #grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar"
              (toolbarClick)="toolbarClick($event)" height="250px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') grid!: GridComponent;
  data = [{ OrderID: 10248, CustomerID: 'VINET' }, { OrderID: 10249, CustomerID: 'TOMSP' }];
  editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, showDeleteConfirmDialog: true };
  toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];

  toolbarClick(args: ClickEventArgs): void {
    if ((args.item as Item).text === 'Delete') {
      const dialog = (this.grid.editModule as any).dialogObj;
      dialog.header = 'Delete Confirmation Dialog';
      dialog.showCloseIcon = true;
    }
  }
}
```

## Boolean Column Single-Click Toggle

In Normal mode a boolean column needs two steps (edit, then toggle). Render a CheckBox in the column `template` and call `updateRow` on change so one click saves the value.

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridModule, GridComponent, EditService, ToolbarService } from '@syncfusion/ej2-angular-grids';
import { CheckBoxModule } from '@syncfusion/ej2-angular-buttons';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, CheckBoxModule],
  providers: [EditService, ToolbarService],
  template: `
    <ejs-grid #grid [dataSource]="data" [editSettings]="editSettings" height="250px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" width="120"></e-column>
        <e-column field="Verified" headerText="Verified" width="90">
          <ng-template #template let-data>
            <ejs-checkbox [(checked)]="data.Verified" (change)="onVerifiedChange(data)"></ejs-checkbox>
          </ng-template>
        </e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') grid!: GridComponent;
  data = [{ OrderID: 10248, Verified: true }, { OrderID: 10249, Verified: false }];
  editSettings = { allowEditing: true };

  onVerifiedChange(rowData: any): void {
    const index = this.grid.getRowIndexByPrimaryKey(rowData.OrderID);
    this.grid.updateRow(index, rowData);
  }
}
```

## Enum Column Edit Template

Use a DropDownList in `editTemplate` so users pick only valid enum values. Copy the row in `actionBegin` (`beginEdit`/`add`) and write the chosen value back on `save`.

```typescript
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { GridModule, EditService, ToolbarService, SaveEventArgs } from '@syncfusion/ej2-angular-grids';
import { DropDownListModule } from '@syncfusion/ej2-angular-dropdowns';

export enum Feedback { Positive = 0, Negative = 1 }

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, FormsModule, DropDownListModule],
  providers: [EditService, ToolbarService],
  template: `
    <ejs-grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar"
              (actionBegin)="actionBegin($event)" height="250px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" width="90"></e-column>
        <e-column field="FeedbackDetails" headerText="Feedback" width="120">
          <ng-template #editTemplate let-data>
            <ejs-dropdownlist [(ngModel)]="orderData.FeedbackDetails" [dataSource]="enumValues"
                              popupHeight="150px"></ejs-dropdownlist>
          </ng-template>
        </e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  data = [{ OrderID: 1, FeedbackDetails: 'Positive' }, { OrderID: 2, FeedbackDetails: 'Negative' }];
  editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true };
  toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
  orderData: any = {};
  enumValues = Object.keys(Feedback).filter(k => isNaN(Number(k)));

  actionBegin(args: SaveEventArgs): void {
    if (args.requestType === 'beginEdit' || args.requestType === 'add') {
      this.orderData = Object.assign({}, args.rowData);
    }
    if (args.requestType === 'save') {
      (args.data as any)['FeedbackDetails'] = this.orderData['FeedbackDetails'];
    }
  }
}
```

## Complex Column Editing

For nested fields such as `Name.FirstName`, a custom edit input must use `___` (three underscores) instead of the dot in its `name` and `id`. The grid maps the input back to the nested property.

```typescript
import { Component } from '@angular/core';
import { GridModule, EditService, ToolbarService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService],
  template: `
    <ejs-grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar" height="295px">
      <e-columns>
        <e-column field="EmployeeID" headerText="Employee ID" isPrimaryKey="true" width="120"></e-column>
        <e-column field="Name.FirstName" headerText="First Name" width="200">
          <ng-template #editTemplate let-data>
            <input class="e-input" type="text" name="Name___FirstName" id="Name___FirstName"
                   [value]="data.Name.FirstName" />
          </ng-template>
        </e-column>
        <e-column field="Title" headerText="Title" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  data = [{ EmployeeID: 1, Name: { FirstName: 'Nancy' }, Title: 'Sales Rep' }];
  editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true };
  toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
}
```

## Foreign Key Column Editing

A foreign key column edits with a DropDownList by default. Replace it through `editTemplate`, for example with a ComboBox. Inject `ForeignKeyService`, and copy the chosen key back in `actionBegin`.

```typescript
import { Component } from '@angular/core';
import { GridModule, EditService, ToolbarService, ForeignKeyService, PageService, SaveEventArgs } from '@syncfusion/ej2-angular-grids';
import { ComboBoxModule } from '@syncfusion/ej2-angular-dropdowns';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, ComboBoxModule],
  providers: [EditService, ToolbarService, ForeignKeyService, PageService],
  template: `
    <ejs-grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar"
              (actionBegin)="actionBegin($event)" height="220">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" width="120"></e-column>
        <e-column field="EmployeeID" headerText="Employee Name" foreignKeyValue="FirstName"
                  [dataSource]="employees" width="150">
          <ng-template #editTemplate let-data>
            <ejs-combobox [(value)]="orderData.EmployeeID" [dataSource]="employees" [fields]="fields"></ejs-combobox>
          </ng-template>
        </e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  data = [{ OrderID: 10248, EmployeeID: 1 }, { OrderID: 10249, EmployeeID: 6 }];
  employees = [{ EmployeeID: 1, FirstName: 'Nancy' }, { EmployeeID: 6, FirstName: 'Andrew' }];
  fields = { text: 'FirstName', value: 'EmployeeID' };
  editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true };
  toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
  orderData: any = {};

  actionBegin(args: SaveEventArgs): void {
    if (args.requestType === 'beginEdit' || args.requestType === 'add') {
      this.orderData = Object.assign({}, args.rowData);
    }
    if (args.requestType === 'save') {
      (args.data as any)['EmployeeID'] = this.orderData['EmployeeID'];
    }
  }
}
```

## Prevent Duplicate Rows

Write a validation function that returns `false` when the value already exists, and pass it as the `min` rule with an error message. Add the rule to the form only during `save`, validate, then remove it. Set `args.cancel = true` if validation fails. The check skips the row being edited, so unchanged keys do not fail.

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridModule, GridComponent, EditService, ToolbarService } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService],
  template: `
    <ejs-grid #grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar"
              (actionBegin)="actionBegin($event)" height="273">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" isPrimaryKey="true" width="100"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" [validationRules]="{ required: true }" width="120"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') grid!: GridComponent;
  data = [{ OrderID: 10248, CustomerID: 'VINET' }, { OrderID: 10249, CustomerID: 'TOMSP' }];
  editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Normal' as const };
  toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];

  orderIdUnique = (args: any): boolean =>
    (this.grid.dataSource as any[]).every(d =>
      d['OrderID'] + '' !== args['value'] ||
      d['OrderID'] === (this.grid as any).editModule.editModule.args.rowData['OrderID']);

  orderIDRules = {
    required: true,
    min: [this.orderIdUnique, 'The entered value already exists in OrderID. Enter a unique value.']
  };

  actionBegin(args: any): void {
    if (args.requestType === 'save') {
      const form = this.grid.editModule.formObj;
      form.addRules('OrderID', this.orderIDRules);
      if (!form.validate()) { args.cancel = true; }
      form.removeRules('OrderID');
    }
  }
}
```

For server-side checks, call `grid.editModule.formObj.validate()` in the fetch success handler to show the grid tooltip.

## External CRUD Operations

Drive editing from a toolbar outside the grid with these methods:

| Method | Purpose |
|--------|---------|
| `addRecord()` | Open an add form, or insert the record passed in |
| `startEdit()` | Edit the selected row |
| `deleteRecord()` | Delete the selected row |
| `endEdit()` | Save the row in edit state |
| `closeEdit()` | Cancel editing |

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridModule, GridComponent, EditService } from '@syncfusion/ej2-angular-grids';
import { ToolbarModule } from '@syncfusion/ej2-angular-navigations';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, ToolbarModule],
  providers: [EditService],
  template: `
    <ejs-toolbar (clicked)="onClick($event)">
      <e-items>
        <e-item text="Add" id="add"></e-item>
        <e-item text="Edit" id="edit"></e-item>
        <e-item text="Delete" id="delete"></e-item>
        <e-item text="Update" id="update"></e-item>
        <e-item text="Cancel" id="cancel"></e-item>
      </e-items>
    </ejs-toolbar>
    <ejs-grid #grid [dataSource]="data" [editSettings]="editSettings" height="220px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') grid!: GridComponent;
  data = [{ OrderID: 10248, CustomerID: 'VINET' }, { OrderID: 10249, CustomerID: 'TOMSP' }];
  editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true };

  onClick(args: any): void {
    switch (args.item.id) {
      case 'add': this.grid.addRecord(); break;
      case 'edit': this.grid.startEdit(); break;
      case 'delete': this.grid.deleteRecord(); break;
      case 'update': this.grid.endEdit(); break;
      case 'cancel': this.grid.closeEdit(); break;
    }
  }
}
```

## External Form Editing

Fill a form from `rowSelected` and write it back with `updateRow`. Copy the data (`{ ...args.data }`) so unsaved form edits do not change the grid.

```typescript
import { Component, ViewChild } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { GridModule, GridComponent, EditService, RowSelectEventArgs } from '@syncfusion/ej2-angular-grids';
import { TextBoxModule, NumericTextBoxModule } from '@syncfusion/ej2-angular-inputs';
import { ButtonModule } from '@syncfusion/ej2-angular-buttons';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, FormsModule, TextBoxModule, NumericTextBoxModule, ButtonModule],
  providers: [EditService],
  template: `
    <ejs-textbox placeholder="Customer ID" [(value)]="selected.CustomerID"></ejs-textbox>
    <ejs-numerictextbox placeholder="Freight" [(value)]="selected.Freight"></ejs-numerictextbox>
    <button ejs-button (click)="save()">Save</button>
    <ejs-grid #grid [dataSource]="data" [editSettings]="editSettings" (rowSelected)="rowSelected($event)">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
        <e-column field="Freight" headerText="Freight" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') grid!: GridComponent;
  data = [{ OrderID: 10248, CustomerID: 'VINET', Freight: 32.38 }, { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61 }];
  editSettings = { allowEditing: true };
  selected: any = {};

  rowSelected(args: RowSelectEventArgs): void { this.selected = { ...(args.data as object) }; }

  save(): void {
    const index = this.grid.getSelectedRowIndexes()[0];
    this.grid.updateRow(index, this.selected);
  }
}
```

## Always-Editable Template Column

Render an `<input>` in a column `template`. Listen for `keyup` in `created`, find the row with `parentsUntil`, and call `updateRow`. If the template column has a `field`, the input value is stored in that field.

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridModule, GridComponent, EditService, parentsUntil } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService],
  template: `
    <ejs-grid #grid [dataSource]="data" [editSettings]="editSettings" height="315px" (created)="created()">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" width="120"></e-column>
        <e-column field="Freight" headerText="Receipt Amount" width="150">
          <ng-template #template let-data>
            <input class="custemp" type="text" style="width: 100%" [value]="data.Freight" />
          </ng-template>
        </e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') grid!: GridComponent;
  data = [{ OrderID: 10248, Freight: 32.38 }, { OrderID: 10249, Freight: 11.61 }];
  editSettings = { allowEditing: true };

  created(): void {
    this.grid.element.addEventListener('keyup', (e: Event) => {
      const target = e.target as HTMLInputElement;
      if (target.classList.contains('custemp')) {
        const row = parentsUntil(target, 'e-row') as HTMLElement;
        const rowData = (this.grid.getRowObjectFromUID(row.getAttribute('data-uid') as string) as any).data;
        rowData.Freight = target.value;
        this.grid.updateRow((row as any)['rowIndex'], rowData);
      }
    });
  }
}
```

## Batch Editing Advanced Scenarios

Batch mode: double-click a cell to edit. Save with the toolbar `Update` button or `batchSave()`.

**Control add, edit and delete.** Cancel each operation in its own event:

| Operation | Event | Cancel |
|-----------|-------|--------|
| Edit | `cellEdit` (`CellEditArgs`) | `args.cancel = true` |
| Add | `beforeBatchAdd` (`BeforeBatchAddArgs`) | `args.cancel = true` |
| Delete | `beforeBatchDelete` (`BeforeBatchDeleteArgs`) | `args.cancel = true` |

```typescript
import { Component } from '@angular/core';
import { GridModule, EditService, ToolbarService, CellEditArgs, BeforeBatchAddArgs, BeforeBatchDeleteArgs } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService],
  template: `
    <ejs-grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar" height="240px"
              (cellEdit)="cellEdit($event)" (beforeBatchAdd)="beforeBatchAdd($event)"
              (beforeBatchDelete)="beforeBatchDelete($event)">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" width="100"></e-column>
        <e-column field="Role" headerText="Role" width="120"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  data = [{ OrderID: 1, Role: 'Admin' }, { OrderID: 2, Role: 'User' }];
  editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Batch' as const };
  toolbar = ['Add', 'Delete', 'Update', 'Cancel'];
  isAddable = true;

  cellEdit(args: CellEditArgs): void { if ((args.rowData as any)['Role'] === 'Admin') { args.cancel = true; } }
  beforeBatchAdd(args: BeforeBatchAddArgs): void { if (!this.isAddable) { args.cancel = true; } }
  beforeBatchDelete(args: BeforeBatchDeleteArgs): void { if ((args.rowData as any)['Role'] === 'Admin') { args.cancel = true; } }
}
```

### Update a Dependent Column

Batch mode only. Use the column `edit` params (`create`, `read`, `write`, `destroy`). In `write`, find the row with `getRowInfo(args.row).rowIndex`, then call `updateCell(rowIndex, 'TotalCost', value)` from the editor's `change` callback. Cancel editing of the computed column in `cellEdit`.

```typescript
import { Component, ViewChild } from '@angular/core';
import { GridModule, GridComponent, EditService, ToolbarService, IEditCell, CellEditArgs } from '@syncfusion/ej2-angular-grids';
import { NumericTextBox, ChangeEventArgs } from '@syncfusion/ej2-inputs';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService],
  template: `
    <ejs-grid #grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar" height="273px"
              (cellEdit)="cellEdit($event)">
      <e-columns>
        <e-column field="ProductID" headerText="Product ID" isPrimaryKey="true" width="100"></e-column>
        <e-column field="UnitPrice" headerText="Unit Price" [edit]="priceParams" format="C2" width="150"></e-column>
        <e-column field="UnitsInStock" headerText="Units In Stock" width="150"></e-column>
        <e-column field="TotalCost" headerText="Total Cost" format="C2" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent {
  @ViewChild('grid') grid!: GridComponent;
  data = [{ ProductID: 1, UnitPrice: 10, UnitsInStock: 5, TotalCost: 50 }];
  editSettings = { allowEditing: true, mode: 'Batch' as const };
  toolbar = ['Update', 'Cancel'];
  private elem!: HTMLElement;
  private obj!: NumericTextBox;

  priceParams: IEditCell = {
    create: () => (this.elem = document.createElement('input')),
    read: () => this.obj.value,
    destroy: () => this.obj.destroy(),
    write: (args: any) => {
      const rowData = args.rowData;
      const rowIndex = this.grid.getRowInfo(args.row).rowIndex as number;
      this.obj = new NumericTextBox({
        value: rowData[args.column.field],
        change: (e: ChangeEventArgs) =>
          this.grid.updateCell(rowIndex, 'TotalCost', (e.value as number) * rowData['UnitsInStock'])
      });
      this.obj.appendTo(this.elem);
    }
  };

  cellEdit(args: CellEditArgs): void { if (args.columnName === 'TotalCost') { args.cancel = true; } }
}
```



### New Row at the Bottom

Set `editSettings.newRowPosition` to `Bottom` to add new records after the last row. The default is `Top`. It works in Normal and Batch modes.

- With `Bottom`, pressing Tab in the last cell of a new row creates another new row below it, so users can enter many records from the keyboard.
- With `Top`, a blank row appears at the top. After saving, the record appears at the end of the grid.
- With paging, the saved row moves to the last page. This holds for local and remote data.
- With scrolling, Tab can add rows beyond the visible area.

This example switches the position at runtime from a DropDownList.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { GridModule, GridComponent, EditService, ToolbarService, PageService, EditSettingsModel, NewRowPosition, ToolbarItems } from '@syncfusion/ej2-angular-grids';
import { DropDownListModule, ChangeEventArgs } from '@syncfusion/ej2-angular-dropdowns';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, DropDownListModule],
  providers: [EditService, ToolbarService, PageService],
  template: `
    <label>Select new row position:</label>
    <ejs-dropdownlist index="0" width="100" [dataSource]="positionData" (change)="changePosition($event)"></ejs-dropdownlist>
    <ejs-grid #grid [dataSource]="data" [allowPaging]="true" [editSettings]="editSettings" [toolbar]="toolbar">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="120" textAlign="Right" isPrimaryKey="true"
                  [validationRules]="{ required: true, number: true }"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="120" [validationRules]="{ required: true }"></e-column>
        <e-column field="Freight" headerText="Freight" width="120" format="C2" textAlign="Right" editType="numericedit"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  @ViewChild('grid') grid!: GridComponent;
  public data: object[] = [
    { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38 },
    { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61 }
  ];
  public editSettings?: EditSettingsModel;
  public toolbar: ToolbarItems[] = ['Add', 'Delete', 'Update', 'Cancel'];
  public positionData = [{ text: 'Top', value: 'Top' }, { text: 'Bottom', value: 'Bottom' }];

  ngOnInit(): void {
    this.editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Batch', newRowPosition: 'Top' };
  }
  changePosition(args: ChangeEventArgs): void {
    this.grid.editSettings.newRowPosition = args.value as NewRowPosition;
  }
}
```

### Confirmation Dialog

In Batch mode the grid asks for confirmation when the user clicks Update, clicks Cancel, or deletes a row. `editSettings.showConfirmDialog` controls it. The default is `true`. The property takes effect only when `mode` is `Batch`. Set it to `false` to remove these prompts.

`showDeleteConfirmDialog` is a separate setting. When `true`, a delete confirmation appears when the user clicks Delete or presses the Delete key. Its default is `false`.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { GridModule, GridComponent, EditService, ToolbarService, EditSettingsModel, ToolbarItems } from '@syncfusion/ej2-angular-grids';
import { SwitchModule } from '@syncfusion/ej2-angular-buttons';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, SwitchModule],
  providers: [EditService, ToolbarService],
  template: `
    <div>
      <label>Show confirmation dialog</label>
      <ejs-switch [(checked)]="showConfirm" (change)="toggleConfirm()"></ejs-switch>
    </div>
    <div>
      <label>Show delete confirmation dialog</label>
      <ejs-switch [(checked)]="showDeleteConfirm" (change)="toggleDeleteConfirm()"></ejs-switch>
    </div>
    <ejs-grid #grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar" height="220px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" isPrimaryKey="true" width="100"
                  [validationRules]="{ required: true, number: true }"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" [validationRules]="{ required: true }" width="120"></e-column>
        <e-column field="Freight" headerText="Freight" editType="numericedit" format="C2" width="120"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  @ViewChild('grid') grid!: GridComponent;
  public data: object[] = [
    { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38 },
    { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61 }
  ];
  public editSettings?: EditSettingsModel;
  public toolbar: ToolbarItems[] = ['Add', 'Delete', 'Update', 'Cancel'];
  public showConfirm = true;
  public showDeleteConfirm = false;

  ngOnInit(): void {
    this.editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Batch' };
  }
  toggleConfirm(): void { this.grid.editSettings.showConfirmDialog = this.showConfirm; }
  toggleDeleteConfirm(): void { this.grid.editSettings.showDeleteConfirmDialog = this.showDeleteConfirm; }
}
```

### Immediate Save

Save each cell as soon as the user finishes editing it. Call `editModule.batchSave()` from the `cellSaved` event and hide the Update and Cancel buttons from the toolbar.

By default `batchSave()` shows the confirmation dialog. Set `showConfirmDialog: false` (Batch mode only) so the save runs without a prompt. Without that setting, every cell edit opens a dialog.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { GridModule, GridComponent, EditService, ToolbarService, PageService, CellSaveArgs, EditSettingsModel, ToolbarItems } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService, PageService],
  template: `
    <ejs-grid #grid [dataSource]="data" [allowPaging]="true" [editSettings]="editSettings" [toolbar]="toolbar"
              (cellSaved)="cellSaved($event)" height="220px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="140" textAlign="Right" isPrimaryKey="true"
                  [validationRules]="{ required: true, number: true }"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="140" [validationRules]="{ required: true }"></e-column>
        <e-column field="Freight" headerText="Freight" width="140" format="C2" textAlign="Right" editType="numericedit"></e-column>
        <e-column field="OrderDate" headerText="Order Date" width="160" editType="datetimepickeredit"
                  [format]="{ type: 'dateTime', format: 'M/d/y hh:mm a' }" textAlign="Right"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  @ViewChild('grid') grid!: GridComponent;
  public data: object[] = [
    { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38, OrderDate: new Date(1996, 6, 4) },
    { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61, OrderDate: new Date(1996, 6, 5) }
  ];
  public editSettings?: EditSettingsModel;
  public toolbar: ToolbarItems[] = ['Add', 'Delete'];

  ngOnInit(): void {
    this.editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, showConfirmDialog: false, mode: 'Batch' };
  }
  cellSaved(args: CellSaveArgs): void {
    this.grid.editModule.batchSave();
  }
}
```

### Single-Click and Arrow-Key Navigation

By default in Batch mode, double-click starts editing, Tab moves to the next cell and Enter moves to the cell in the next row. For single-click editing, add a `click` listener to the content table in `created` and call `editCell(rowIndex, field)`. For arrow keys, add a `keydown` listener in `load`. Work out the target cell from the key code and call `editCell` for it. The left-arrow branch skips the primary key column, which is not editable.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { GridModule, GridComponent, EditService, ToolbarService, PageService, EditSettingsModel, ToolbarItems } from '@syncfusion/ej2-angular-grids';
import { isNullOrUndefined } from '@syncfusion/ej2-base';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService, PageService],
  template: `
    <ejs-grid #grid [dataSource]="data" height="220px" [allowPaging]="true" [enableHover]="false"
              [editSettings]="editSettings" [toolbar]="toolbar" (created)="created()" (load)="load()">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" isPrimaryKey="true" [visible]="false" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" [validationRules]="{ required: true }" width="120"></e-column>
        <e-column field="Freight" headerText="Freight" format="C2" textAlign="Right" [validationRules]="{ min: 1, max: 1000 }" width="150"></e-column>
        <e-column field="ShipCountry" headerText="Ship Country" [validationRules]="{ required: true }" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  @ViewChild('grid') grid!: GridComponent;
  public data: object[] = [
    { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38, ShipCountry: 'France' },
    { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61, ShipCountry: 'Germany' }
  ];
  public editSettings?: EditSettingsModel;
  public toolbar: ToolbarItems[] = ['Add', 'Delete', 'Update', 'Cancel'];

  ngOnInit(): void {
    this.editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Batch' };
  }

  created = () => {
    this.grid.getContentTable().addEventListener('click', (e) => {
      const target = e.target as HTMLElement;
      if (target.classList.contains('e-rowcell')) { this.editACell(target); }
    });
  };

  load = () => {
    this.grid.element.addEventListener('keydown', (e: KeyboardEvent) => {
      const td = (e.target as HTMLElement).closest('td') as HTMLTableCellElement;
      if (!td) { return; }
      const tr = td.closest('tr') as HTMLTableRowElement;
      const colIndex = parseInt(td.getAttribute('aria-colindex') as string, 10) - 1;
      if (e.keyCode === 39 && !isNullOrUndefined(td.nextSibling)) {
        this.editACell(td.nextSibling as HTMLElement);
      }
      if (e.keyCode === 37 && !isNullOrUndefined(td.previousSibling)) {
        const prev = td.previousSibling as HTMLElement;
        const prevCol = this.grid.getColumnByIndex(parseInt(prev.getAttribute('aria-colindex') as string, 10) - 1);
        if (!prevCol.isPrimaryKey) { this.editACell(prev); }
      }
      if (e.keyCode === 40 && !isNullOrUndefined(tr.nextSibling)) {
        this.editACell((tr.nextSibling as HTMLElement).querySelectorAll('td')[colIndex]);
      }
      if (e.keyCode === 38 && !isNullOrUndefined(tr.previousSibling)) {
        this.editACell((tr.previousSibling as HTMLElement).querySelectorAll('td')[colIndex]);
      }
    });
  };

  editACell(cell: HTMLElement): void {
    const rowIndex = parseInt(cell.getAttribute('index') as string, 10);
    const field = this.grid.getColumnByIndex(parseInt(cell.getAttribute('aria-colindex') as string, 10) - 1).field;
    this.grid.editModule.editCell(rowIndex, field);
  }
}
```

### Disable a Specific Cell

Handle `cellEdit` and set `args.cancel = true` when the cell should stay read-only. `args.value` is the cell value, `args.rowData` the row and `args.columnName` the field. This example blocks any cell whose value is `France`.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, EditService, ToolbarService, CellEditArgs, EditSettingsModel, ToolbarItems } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService],
  template: `
    <ejs-grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar"
              (cellEdit)="cellEdit($event)" height="273px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" isPrimaryKey="true" width="100"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" [validationRules]="{ required: true }" width="120"></e-column>
        <e-column field="Freight" headerText="Freight" editType="numericedit" format="C2" width="120"></e-column>
        <e-column field="ShipCountry" headerText="Ship Country" editType="dropdownedit" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data: object[] = [
    { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38, ShipCountry: 'France' },
    { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61, ShipCountry: 'Germany' }
  ];
  public editSettings?: EditSettingsModel;
  public toolbar: ToolbarItems[] = ['Add', 'Delete', 'Update', 'Cancel'];

  ngOnInit(): void {
    this.editSettings = { allowAdding: true, allowEditing: true, allowDeleting: true, mode: 'Batch' };
  }
  cellEdit(args: CellEditArgs): void {
    if (args.value === 'France') { args.cancel = true; }
  }
}
```

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Edit or delete works only for the first row | No primary key | Set `isPrimaryKey="true"` on the unique column |
| Primary key cell not editable | `isPrimaryKey` disables editing | Expected; remove the flag only if the key must change |
| `addRecord`/`startEdit` do nothing | `EditService` missing or `editSettings` flags off | Add `EditService` to `providers` and enable `allowAdding`/`allowEditing` |
