# Validation in Angular Grid

Data validation ensures that information entered or modified in the grid follows specific validation rules, preventing errors and maintaining accuracy. The Angular Grid component provides built-in validation support through the `FormValidator` component. Rules are defined per column and checked when the user saves a record.

For basic grid editing setup, see [editing.md](editing.md).

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Column Validation](#column-validation)
  - [Built-in Rules](#built-in-rules)
- [Custom Validation](#custom-validation)
  - [Custom Validation Based on Dropdown Change](#custom-validation-based-on-dropdown-change)
  - [Custom Validation for Numeric Columns](#custom-validation-for-numeric-columns)
- [Dynamically Add or Remove Validation Rules](#dynamically-add-or-remove-validation-rules-from-the-form)
- [Change the Position of Validation Error Messages](#change-the-position-of-validation-error-messages)
- [Show Custom Error Message for Failed CRUD Actions](#show-custom-error-message-for-failed-crud-actions)
- [Troubleshooting](#troubleshooting)

## When to Use This Skill

Use this skill when you need to:
- **Validate user input** before saving
- **Mark fields as required** or limit their length and range
- **Write custom rules** for business logic, including rules that depend on other columns
- **Add or remove rules** at run time
- **Move or style error messages**
- **Show server errors** when a CRUD action fails

## Column Validation

Set the `validationRules` property on each column. When the user saves, the grid runs the rules through `FormValidator`. Invalid data shows an error message under the field and blocks the save. Rules work in Normal, Dialog and Batch edit modes.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, EditService, ToolbarService, PageService, EditSettingsModel, ToolbarItems } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService, PageService],
  template: `
    <ejs-grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar" height="273">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" isPrimaryKey="true"
                  [validationRules]="orderIDRules" width="100"></e-column>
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
  public orderIDRules: object = { required: true };
  public customerIDRules: object = { required: true, minLength: 3 };
  public freightRules: object = { required: true, min: 1, max: 1000 };

  ngOnInit(): void {
    this.editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Normal' };
    this.toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
  }
}
```

### Built-in Rules

Match the rule to the column type. A number rule on a string column gives a wrong message.

| Rule | Use on | Example |
|------|--------|---------|
| `required` | Any column | `{ required: true }` |
| `number` | Numeric input | `{ number: true }` |
| `minLength` / `maxLength` | Strings | `{ minLength: 3 }` |
| `min` / `max` | Numbers | `{ min: 1, max: 1000 }` |

A rule value can also be an array of `[value, 'message']` to set the error text, for example `minLength: [5, 'At least 5 characters']`.

## Custom Validation

Pass `[function, 'message']` as a rule value. The function receives `args` (with `args.value`) and returns `true` when the value is valid. This example requires a Customer ID of at least 5 characters.

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, EditService, ToolbarService, EditSettingsModel, ToolbarItems } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService],
  template: `
    <ejs-grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar" height="273">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" isPrimaryKey="true"
                  [validationRules]="orderIDRules" width="100"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" [validationRules]="customerIDRules" width="120"></e-column>
        <e-column field="Freight" headerText="Freight" textAlign="Right" editType="numericedit"
                  [validationRules]="freightRules" width="120" format="C2"></e-column>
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
  public orderIDRules: object = { required: true };
  public customerIDRules?: object;
  public freightRules: object = { required: true, min: 1, max: 1000 };

  public customFn = (args: { [key: string]: string }): boolean => args['value'].length >= 5;

  ngOnInit(): void {
    this.editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Normal' };
    this.toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
    this.customerIDRules = { required: true, minLength: [this.customFn, 'Need at least 5 letters'] };
  }
}
```

### Custom Validation Based on Dropdown Change

A rule can depend on another column. Here the valid Salary range depends on the selected Role. The flow:

1. Store the selected role in the Role dropdown `change` callback.
2. In `actionBegin`, store the row's current role so editing an existing row starts with the right range.
3. In `load`, set the Salary rule to a function that checks the range for the stored role.
4. Update the rule's message text in the change callback so the error matches the role.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { GridModule, GridComponent, EditService, ToolbarService, EditEventArgs, EditSettingsModel, IEditCell, ToolbarItems } from '@syncfusion/ej2-angular-grids';
import { Query } from '@syncfusion/ej2-data';
import { ChangeEventArgs } from '@syncfusion/ej2-inputs';

const jobRole = [{ role: 'TeamLead' }, { role: 'Manager' }, { role: 'Engineer' }, { role: 'Sales' }, { role: 'Support' }];
const salaryDetails = [6000, 17000, 18000, 26000, 25000, 40000, 35000, 55000, 65000].map(salary => ({ salary }));

const ranges: { [role: string]: { min: number; max: number } } = {
  Sales: { min: 5000, max: 15000 },
  Support: { min: 15000, max: 19000 },
  Engineer: { min: 25000, max: 30000 },
  TeamLead: { min: 30000, max: 50000 },
  Manager: { min: 50000, max: 70000 }
};

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService],
  template: `
    <ejs-grid #grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar"
              (load)="load()" (actionBegin)="actionBegin($event)" height="273px">
      <e-columns>
        <e-column field="EmployeeID" headerText="Employee ID" textAlign="Right" isPrimaryKey="true" width="120"></e-column>
        <e-column field="Role" headerText="Role" width="120" editType="dropdownedit" [edit]="roleParams"></e-column>
        <e-column field="Salary" headerText="Salary" textAlign="Right" editType="dropdownedit" width="160" [edit]="salaryParams"></e-column>
        <e-column field="Address" headerText="Address" [validationRules]="{ required: true }" width="160"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  @ViewChild('grid') grid!: GridComponent;
  public data: object[] = [
    { EmployeeID: 1, Role: 'Sales', Salary: 6000, Address: 'Berlin' },
    { EmployeeID: 2, Role: 'Manager', Salary: 55000, Address: 'Madrid' }
  ];
  public editSettings: EditSettingsModel = { allowEditing: true, allowAdding: true, allowDeleting: true };
  public toolbar: ToolbarItems[] = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
  public roleParams?: IEditCell;
  public salaryParams?: IEditCell;
  private role = '';

  ngOnInit(): void {
    this.roleParams = {
      params: {
        query: new Query(),
        dataSource: jobRole,
        fields: { value: 'role', text: 'role' },
        allowFiltering: true,
        change: this.roleChange.bind(this)
      }
    };
    this.salaryParams = {
      params: {
        query: new Query(),
        dataSource: salaryDetails,
        fields: { value: 'salary', text: 'salary' },
        allowFiltering: true,
        change: this.salaryChange.bind(this)
      }
    };
  }

  private message(role: string): string {
    const r = ranges[role];
    return r ? `Please enter valid ${role} Salary >= ${r.min} and < ${r.max}` : 'Please select a role first';
  }

  roleChange(args: ChangeEventArgs): void {
    this.role = String(args.value);
    const formObj = (this.grid.editModule.formObj.element as any)['ej2_instances'][0];
    formObj.rules['Salary']['required'][1] = this.message(this.role);
  }

  salaryChange(args: ChangeEventArgs): void {
    // Re-run validation when the salary changes
    (this.grid.editModule.formObj.element as any)['ej2_instances'][0].validate();
  }

  isSalaryValid = (args: { value: string }): boolean => {
    const salary = parseInt(args.value, 10);
    const r = ranges[this.role];
    const valid = !!r && salary >= r.min && salary < r.max;
    if (!valid) {
      const formObj = (this.grid.editModule.formObj.element as any)['ej2_instances'][0];
      formObj.rules['Salary']['required'][1] = this.message(this.role);
    }
    return valid;
  };

  load(): void {
    this.grid.getColumnByField('Salary').validationRules = {
      required: [this.isSalaryValid, 'Please enter valid salary']
    };
  }

  actionBegin(args: EditEventArgs): void {
    this.role = (args.rowData as any)?.['Role'] ?? '';
  }
}
```

### Custom Validation for Numeric Columns

Use a custom function when the built-in `min`/`max` messages do not fit. To show the error as soon as the value changes (and not only on save), call `validate()` on the edit form from the editor's `change` callback. Keep a reference to the form from `actionComplete` (`args.form`).

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, EditService, ToolbarService, PageService, EditEventArgs } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService, PageService],
  template: `
    <ejs-grid [dataSource]="data" [allowPaging]="true" [editSettings]="editSettings" [toolbar]="toolbar"
              [pageSettings]="pageSettings" (actionComplete)="onActionComplete($event)" height="220px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="140" textAlign="Right" isPrimaryKey="true"
                  [validationRules]="orderIDRules"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="140" [validationRules]="customerIDRules"></e-column>
        <e-column field="Freight" headerText="Freight" width="140" format="C2" textAlign="Right"
                  editType="numericedit" [validationRules]="freightRules" [edit]="edit"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data: object[] = [
    { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38 },
    { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61 }
  ];
  public editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, newRowPosition: 'Top' as const };
  public toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
  public pageSettings = { pageCount: 5 };
  public orderIDRules = { required: true, number: true };
  public customerIDRules = { required: true };
  public freightRules?: object;
  public edit?: object;
  private formElement?: HTMLFormElement;

  isMaxValid = (args: { [key: string]: number }): boolean => args['value'] <= 1000;
  isMinValid = (args: { [key: string]: number }): boolean => args['value'] >= 1;

  ngOnInit(): void {
    this.freightRules = {
      required: true,
      maxLength: [this.isMaxValid, 'Please enter a value less than 1000'],
      minLength: [this.isMinValid, 'Please enter a value greater than 1']
    };
    this.edit = { params: { change: this.onChange.bind(this) } };
  }

  onActionComplete(args: EditEventArgs): void {
    if (args.requestType === 'beginEdit' || args.requestType === 'add') {
      this.formElement = args.form;
    }
  }

  onChange(): void {
    (this.formElement as any)['ej2_instances'][0].validate();
  }
}
```

The sample uses `maxLength` and `minLength` as carriers for the custom functions. Any rule key accepts `[function, message]`.

## Dynamically Add or Remove Validation Rules from the Form

Call `formObj.addRules(fieldName, rules)` on `grid.editModule.formObj` after the edit form exists, which is in `actionComplete` for `beginEdit` or `add`. Call `removeRules(fieldName)` to remove them. The field name is the input's `name` attribute, which equals the column field. The example adds a minimum length rule to Customer ID only while a checkbox is checked.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { CheckBoxModule, CheckBoxComponent } from '@syncfusion/ej2-angular-buttons';
import { GridModule, GridComponent, EditService, ToolbarService, EditEventArgs, EditSettingsModel, ToolbarItems } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, CheckBoxModule],
  providers: [EditService, ToolbarService],
  template: `
    <ejs-checkbox #checkbox label="Enable validation rule for Customer ID" [checked]="true"></ejs-checkbox>
    <ejs-grid #grid [dataSource]="data" [editSettings]="editSettings" [toolbar]="toolbar" height="273"
              (actionComplete)="actionComplete($event)">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" isPrimaryKey="true"
                  [validationRules]="{ required: true }" width="100"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
        <e-column field="Freight" headerText="Freight" textAlign="Right" [validationRules]="{ min: 1, max: 1000 }"
                  editType="numericedit" width="120" format="C2"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  @ViewChild('grid') grid!: GridComponent;
  @ViewChild('checkbox') checkbox!: CheckBoxComponent;
  public data: object[] = [
    { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38 },
    { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61 }
  ];
  public editSettings?: EditSettingsModel;
  public toolbar?: ToolbarItems[];

  ngOnInit(): void {
    this.editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Normal' };
    this.toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
  }

  actionComplete(args: EditEventArgs): void {
    if (args.requestType === 'beginEdit' || args.requestType === 'add') {
      const formObj = this.grid.editModule.formObj;
      if (this.checkbox.checked) {
        formObj.addRules('CustomerID', {
          required: true,
          minLength: [5, 'Customer ID should have a minimum length of 5 characters']
        });
      } else {
        formObj.removeRules('CustomerID');
      }
    }
  }
}
```

## Change the Position of Validation Error Messages

Error messages appear below the input by default. Assign `formObj.customPlacement` in `actionComplete` to move them. First call the grid's own placement function (`valErrorPlacement`) so the error element is created, then set its `position`, `left` and `top`. This example puts the message on the left of the field in a Dialog-mode grid.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { GridModule, GridComponent, EditService, ToolbarService, PageService, EditEventArgs, getObject } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, ToolbarService, PageService],
  template: `
    <ejs-grid #grid [dataSource]="data" (actionComplete)="onActionComplete($event)" [allowPaging]="true"
              [pageSettings]="pageSettings" [editSettings]="editSettings" [toolbar]="toolbar" height="250px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="120" textAlign="Right"
                  [validationRules]="{ required: true, number: true }" isPrimaryKey="true"></e-column>
        <e-column field="CustomerID" headerText="Customer Name" width="120" [validationRules]="{ required: true }"></e-column>
        <e-column field="Freight" headerText="Freight" width="120" format="C2" textAlign="Right"
                  editType="numericedit" [validationRules]="{ required: true }"></e-column>
        <e-column field="ShipCountry" headerText="Ship Country" width="150" editType="dropdownedit"
                  [validationRules]="{ required: true }" [edit]="editparams"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  @ViewChild('grid') grid!: GridComponent;
  public data: object[] = [
    { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38, ShipCountry: 'France' },
    { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61, ShipCountry: 'Germany' }
  ];
  public editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Dialog' as const };
  public toolbar = ['Add', 'Edit', 'Delete'];
  public pageSettings = { pageCount: 5 };
  public editparams = { params: { popupHeight: '200px' } };

  ngOnInit(): void {}

  onActionComplete(args: EditEventArgs): void {
    if (args.requestType === 'beginEdit' || args.requestType === 'add') {
      const valueError = getObject('valErrorPlacement', this.grid.editModule).bind(this.grid.editModule);
      this.grid.editModule.formObj.customPlacement = (input: HTMLInputElement, error: HTMLElement) => {
        valueError(input, error);
        const element = document.getElementById(input.name + '_Error') as HTMLElement;
        const tooltipWidth = element.offsetWidth;
        const inputElement = document.querySelector('#' + this.grid.element.id + input.name)
          || document.querySelector('#' + input.name);
        const inputPosition = (inputElement as Element).getBoundingClientRect();
        element.style.left = (inputPosition.left - tooltipWidth - 16) + 'px';   // left of the field
        element.style.top = inputPosition.top + 'px';
        element.style.position = 'fixed';
      };
    }
  }
}
```

## Show Custom Error Message for Failed CRUD Actions

When the server rejects an insert, update or delete, the grid raises `actionFailure`. The event args hold the fetch response in `args.error[0].error`. Read it with `.json()` and bind the message to a template element.

The server must return a non-2xx status with a JSON body, such as `return BadRequest(new { message = "Duplicate values cannot be inserted." });` in ASP.NET Core.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { CommonModule } from '@angular/common';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';
import { GridModule, GridComponent, EditService, ToolbarService, PageService, EditSettingsModel, ToolbarItems, FailureEventArgs } from '@syncfusion/ej2-angular-grids';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule, CommonModule],
  providers: [EditService, ToolbarService, PageService],
  template: `
    <div *ngIf="errorMessage" class="error-message">{{ errorMessage }}</div>
    <ejs-grid #grid [dataSource]="data" (actionFailure)="onActionFailure($event)" [allowPaging]="true"
              height="320" [toolbar]="toolbar" [editSettings]="editSettings">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" textAlign="Right" width="150"></e-column>
        <e-column field="CustomerID" headerText="Customer Name" width="150"></e-column>
        <e-column field="Freight" headerText="Freight" format="C2" width="150" textAlign="Right"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
      </e-columns>
    </ejs-grid>`,
  styles: [`.error-message { color: #dc3545; padding: 8px 0; }`]
})
export class AppComponent implements OnInit {
  @ViewChild('grid') grid!: GridComponent;
  public data?: DataManager;
  public editSettings?: EditSettingsModel;
  public toolbar?: ToolbarItems[];
  public errorMessage = '';

  ngOnInit(): void {
    this.data = new DataManager({
      url: 'https://localhost:xxxx/api/grid',            // Replace with your endpoint
      insertUrl: 'https://localhost:xxxx/api/grid/Insert',
      updateUrl: 'https://localhost:xxxx/api/grid/Update',
      removeUrl: 'https://localhost:xxxx/api/grid/Remove',
      adaptor: new UrlAdaptor()
    });
    this.editSettings = { allowAdding: true, allowDeleting: true, allowEditing: true, mode: 'Normal' };
    this.toolbar = ['Add', 'Update', 'Delete', 'Cancel'];
  }

  onActionFailure(args: FailureEventArgs): void {
    (args as any).error?.[0]?.error?.json()
      .then((body: any) => { this.errorMessage = body.message; })
      .catch(() => { this.errorMessage = 'Error occurred, but message could not be retrieved.'; });
  }
}
```

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Message reads "must be at least 3" on a text column | `min` used on a string column | Use `minLength` for strings, `min` for numbers |
| `formObj` is undefined | Accessed before the edit form exists | Use it inside `actionComplete` for `beginEdit` or `add` |
| Rule added with `addRules` has no effect | Field name does not match the input `name` | Use the column `field` name |
| Dependent rule shows stale message | Message not updated after the other column changed | Update `formObj.rules[field].required[1]` in the other column's `change` callback |
| `actionFailure` message is empty | Server did not return a JSON body | Return a JSON object with a `message` property |
