# Getting Started with the Angular Data Grid

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Prerequisites](#prerequisites)
- [Quick Start with the Syncfusion CLI](#quick-start-with-the-syncfusion-cli)
- [Manual Setup with the Angular CLI](#manual-setup-with-the-angular-cli)
- [Install the Grid Package](#install-the-grid-package)
- [Add the Theme CSS](#add-the-theme-css)
- [Add the Grid Component](#add-the-grid-component)
- [Run the Application](#run-the-application)
- [Angular Version Support](#angular-version-support)
- [Browser Support](#browser-support)
- [Module Injection](#module-injection)
- [Register the License](#register-the-license)
- [Troubleshooting](#troubleshooting)

## When to Use This Skill

Use this reference to:
- Create a new Angular app that shows a Syncfusion Grid.
- Add the Grid package, theme CSS and a first grid to an existing app.
- Pick the Grid package version that matches an Angular version.
- Fix an unstyled grid or a trial license warning.

## Prerequisites

- Node.js 24 or later (LTS recommended).
- The Syncfusion CLI, for the quick start path.
- Angular 12 or later. Angular 19 and later use standalone components by default, and the examples below use them.

## Quick Start with the Syncfusion CLI

The Syncfusion CLI creates an Angular app that already contains a Grid.

```bash
npm install -g @syncfusion/syncfusion-cli
```

Non-interactive mode takes the settings as arguments:

```bash
sf new syncfusion-angular-app --framework angular --template grid
```

Interactive mode asks for each setting. Run `sf` and choose:

```bash
√ Project name? ... syncfusion-angular-app
√ Choose Framework: » Angular
√ Choose Template: » Grid
√ Choose Theme: » Material3
√ Choose Style Format: » CSS
√ Would you like to integrate the Syncfusion MCP Server (AI Assistant) into this project? ... no
√ Would you like to install Syncfusion Component Skills for AI-powered development? ... no
√ Install dependencies and start app now? ... no
```

The CLI generates a template app. Replace the template code with your own after generation. Then install and run:

```bash
cd syncfusion-angular-app
npm install
ng serve
```

## Manual Setup with the Angular CLI

Install the Angular CLI and create the app:

```bash
npm install -g @angular/cli
ng new syncfusion-angular-app
cd syncfusion-angular-app
```

- Pick a stylesheet format when prompted. CSS is the default. Use `ng new syncfusion-angular-app --style=scss` for SCSS.
- Choose the server-side rendering (SSR) option and the AI tool (or none) that fit the project.

File names depend on the Angular version:

| Angular version | Component files |
|---|---|
| 19 and earlier | `app.component.ts`, `app.component.html`, `app.component.css` |
| 20 and later | `app.ts`, `app.html`, `app.css` |

## Install the Grid Package

```bash
npm install @syncfusion/ej2-angular-grids --save
```

## Add the Theme CSS

Install the Material 3 theme package:

```bash
npm install @syncfusion/ej2-material3-theme --save
```

Import the Grid theme in `src/styles.css`:

```css
@import "../node_modules/@syncfusion/ej2-material3-theme/styles/grid/index.css";
```

For other themes, see the Syncfusion themes documentation.

## Add the Grid Component

Import `GridModule` in the component's `imports` array and add `<ejs-grid>` to the template.

**src/app/app.ts**
```typescript
import { Component } from '@angular/core';
import { GridModule } from '@syncfusion/ej2-angular-grids';

const data: object[] = [
  { OrderID: 10248, CustomerName: 'Ana Trujillo', OrderDate: new Date(2025, 0, 12), ShipCountry: 'France', Freight: 32.38 },
  { OrderID: 10249, CustomerName: 'Martin Sommer', OrderDate: new Date(2025, 0, 15), ShipCountry: 'Germany', Freight: 11.61 },
  { OrderID: 10250, CustomerName: 'Thomas Hardy', OrderDate: new Date(2025, 1, 5), ShipCountry: 'Brazil', Freight: 65.83 },
  { OrderID: 10251, CustomerName: 'Elizabeth Lincoln', OrderDate: new Date(2025, 1, 18), ShipCountry: 'France', Freight: 41.34 },
  { OrderID: 10252, CustomerName: 'Victoria Ashworth', OrderDate: new Date(2025, 2, 10), ShipCountry: 'Belgium', Freight: 51.30 },
  { OrderID: 10253, CustomerName: 'Martine Rance', OrderDate: new Date(2025, 2, 22), ShipCountry: 'Brazil', Freight: 58.17 }
];

@Component({
  imports: [GridModule],
  standalone: true,
  selector: 'app-root',
  template: `
    <ejs-grid [dataSource]='data'>
      <e-columns>
        <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=90></e-column>
        <e-column field='CustomerName' headerText='Customer Name' width=100></e-column>
        <e-column field='OrderDate' headerText='Order Date' textAlign='Right' format='yMd' width=100></e-column>
        <e-column field='Freight' headerText='Freight' textAlign='Right' format='C2' width=120></e-column>
        <e-column field='ShipCountry' headerText='Ship Country' width=100></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class App {
  public data: object[] = data;
}
```

**src/main.ts**
```typescript
import { bootstrapApplication } from '@angular/platform-browser';
import { appConfig } from './app/app.config';
import { App } from './app/app';

bootstrapApplication(App, appConfig)
  .catch((err) => console.error(err));
```

In Angular 19 and earlier, the class is `AppComponent` in `app.component.ts`. Change the import in `main.ts` to match.

## Run the Application

```bash
ng serve --open
```

## Angular Version Support

Use at least this Grid package version for each Angular version:

| Angular version | Minimum `@syncfusion/ej2-angular-grids` version |
|---|---|
| 22 | 34.1.29 |
| 21 | 31.1.17 |
| 20 | 29.2.8 |
| 19 | 26.1.35 |
| 18 | 25.2.3 |
| 17 | 23.2.4 |
| 16 | 21.1.39 |
| 15 | 20.4.38 |
| 14 | 20.2.36 |
| 13 | 19.4.38 and above |
| 12 | 19.3.43 |

## Browser Support

| Browser | Supported versions |
|---|---|
| Google Chrome (including Android and iOS) | Latest 2 versions |
| Mozilla Firefox | Latest version |
| Microsoft Edge | Latest 2 versions |
| Apple Safari (including iOS) | Latest 2 versions |

## Module Injection

Each Grid feature lives in its own service. Add a feature's service to the component `providers` array to turn the feature on. A missing service causes no error: the feature or method silently does nothing. See [modules.md](modules.md) for dependencies and bundle size advice.

| Feature | Service |
|---|---|
| Paging | `PageService` |
| Sorting | `SortService` |
| Filtering | `FilterService` |
| Advanced filtering | `AdvancedFilterService` |
| Grouping | `GroupService` |
| Lazy load grouping | `LazyLoadGroupService` |
| Editing | `EditService` |
| Formula | `FormulaService` |
| Aggregates | `AggregateService` |
| Column chooser | `ColumnChooserService` |
| Column menu | `ColumnMenuService` |
| Command column | `CommandColumnService` |
| Context menu | `ContextMenuService` |
| Detail row | `DetailRowService` |
| Foreign key | `ForeignKeyService` |
| Resize | `ResizeService` |
| Reorder | `ReorderService` |
| Row drag and drop | `RowDDService` |
| Virtual scrolling | `VirtualScrollService` |
| Infinite scrolling | `InfiniteScrollService` |
| Toolbar | `ToolbarService` |
| Tool panel (side bar) | `SideBarService` |
| Excel export | `ExcelExportService` |
| PDF export | `PdfExportService` |

This example turns on paging, sorting, filtering, editing and the toolbar:

**src/app/app.ts**
```typescript
import { Component, OnInit } from '@angular/core';
import { FilterService, GridModule, PageService, PageSettingsModel, SortService, EditService, ToolbarService, FilterSettingsModel, EditSettingsModel, ToolbarItems } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [PageService, SortService, FilterService, EditService, ToolbarService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]='data' [allowPaging]="true" [allowSorting]="true" [pageSettings]="pageSettings" [editSettings]='editSettings'
                  [toolbar]='toolbar' [allowFiltering]="true" [filterSettings]='filterSettings'>
              <e-columns>
                <e-column field='OrderID' headerText='Order ID' isPrimaryKey='true' [validationRules]='orderIDRules' textAlign='Right' width=90></e-column>
                <e-column field='CustomerName' headerText='Customer Name' [validationRules]='customerIDRules' width=100></e-column>
                <e-column field='Freight' headerText='Freight' format='C2' editType='numericedit' width=120></e-column>
                <e-column field='OrderDate' headerText='Order Date' format='yMd' editType='datepickeredit' width=100></e-column>
                <e-column field='ShipCountry' headerText='Ship Country' editType='dropdownedit' width=100></e-column>
              </e-columns>
            </ejs-grid>`
})
export class App implements OnInit {
  public data?: object[];
  public pageSettings?: PageSettingsModel;
  public filterSettings?: FilterSettingsModel;
  public editSettings?: EditSettingsModel;
  public toolbar?: ToolbarItems[];
  public orderIDRules?: object;
  public customerIDRules?: object;

  ngOnInit(): void {
    this.data = data;
    this.pageSettings = { pageSize: 6 };
    this.filterSettings = { type: 'CheckBox' };
    this.editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Normal' };
    this.toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
    this.orderIDRules = { required: true, number: true };
    this.customerIDRules = { required: true };
  }
}
```

**src/app/datasource.ts**
```typescript
export let data: Object[] = [
  { OrderID: 10248, CustomerName: 'Ana Trujillo', OrderDate: new Date(2025, 0, 12), ShipCountry: 'France', Freight: 32.38 },
  { OrderID: 10249, CustomerName: 'Martin Sommer', OrderDate: new Date(2025, 0, 15), ShipCountry: 'Germany', Freight: 11.61 },
  { OrderID: 10250, CustomerName: 'Thomas Hardy', OrderDate: new Date(2025, 1, 5), ShipCountry: 'Brazil', Freight: 65.83 },
  { OrderID: 10251, CustomerName: 'Elizabeth Lincoln', OrderDate: new Date(2025, 1, 18), ShipCountry: 'France', Freight: 41.34 },
  { OrderID: 10252, CustomerName: 'Victoria Ashworth', OrderDate: new Date(2025, 2, 10), ShipCountry: 'Belgium', Freight: 51.30 },
  { OrderID: 10253, CustomerName: 'Martine Rance', OrderDate: new Date(2025, 2, 22), ShipCountry: 'Brazil', Freight: 58.17 },
  { OrderID: 10254, CustomerName: 'John Smith', OrderDate: new Date(2025, 3, 3), ShipCountry: 'USA', Freight: 23.45 },
  { OrderID: 10255, CustomerName: 'Emily Johnson', OrderDate: new Date(2025, 3, 15), ShipCountry: 'Canada', Freight: 45.67 }
];
```

`isPrimaryKey` on the key column is required for editing. Without it, edits fail with no error.

## Register the License

The Grid needs a valid license key. Without one, the app shows a trial warning. Call `registerLicense()` from `@syncfusion/ej2-base` in `main.ts` before bootstrapping. Read the key from a build-time setting, and keep it out of source control. See the `syncfusion-angular-license` skill for the full steps.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Grid has no styling | The theme CSS is not imported | Add the `@import` line to `src/styles.css`. |
| Pager, toolbar or dialog looks unstyled | The theme package is missing or the import path is wrong | Reinstall `@syncfusion/ej2-material3-theme` and check the path. |
| Trial license warning | No license key is registered | Call `registerLicense()` with a valid key. |
| A feature or method does nothing | Its service is not in `providers` | Add the service from the Module Injection table. |
