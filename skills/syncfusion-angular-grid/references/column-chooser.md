# Column Chooser in the Angular Grid

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Enable the Column Chooser](#enable-the-column-chooser)
- [Hide a Column from the Chooser](#hide-a-column-from-the-chooser)
- [Open the Chooser from Code](#open-the-chooser-from-code)
- [Change the Dialog Size](#change-the-dialog-size)
- [Search Options](#search-options)
- [Sort or Limit the Chooser List](#sort-or-limit-the-chooser-list)
- [Diacritics](#diacritics)
- [Templates and Custom Visibility](#templates-and-custom-visibility)
- [Column Chooser in the Tool Panel](#column-chooser-in-the-tool-panel)

## When to Use This Skill

Use the column chooser to let users show or hide columns from a dialog with checkboxes.

## Enable the Column Chooser

1. Provide `ColumnChooserService`.
2. Set `showColumnChooser` to `true`.
3. Add `'ColumnChooser'` to the `toolbar`, which also needs `ToolbarService`.

The dialog shows each column's header text, or the field name when a column has no header text.

```typescript
import { Component, OnInit } from '@angular/core';
import { ColumnChooserService, GridModule, ToolbarItems, ToolbarService } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [ToolbarService, ColumnChooserService],
  standalone: true,
  selector: 'app-root',
  template: `<ejs-grid [dataSource]='data' [toolbar]='toolbarOptions' height='272px' [showColumnChooser]='true'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' width='120' textAlign='Right'></e-column>
      <e-column field='OrderDate' headerText='Order Date' width='130' format='yMd' textAlign='Right'></e-column>
      <e-column field='Freight' headerText='Freight' width='120' format='C2' textAlign='Right'></e-column>
      <e-column field='ShipCountry' headerText='Ship Country' width='150'></e-column>
      <e-column field='ShipCity' headerText='Ship City' [visible]='false' width='150'></e-column>
    </e-columns>
  </ejs-grid>`
})
export class App implements OnInit {
  public data?: object[];
  public toolbarOptions?: ToolbarItems[];

  ngOnInit(): void {
    this.data = data;
    this.toolbarOptions = ['ColumnChooser'];
  }
}
```

## Hide a Column from the Chooser

Set `[showInColumnChooser]="false"` on a column to keep it always visible. Set it on each `<e-column>` separately. At least one column must stay visible, so users can show and hide the others.

## Open the Chooser from Code

Call `openColumnChooser(x, y)` on the Grid's `columnChooserModule`. The two numbers are the X and Y position of the dialog.

```typescript
show() {
  this.grid?.columnChooserModule.openColumnChooser(100, 40);
}
```

## Change the Dialog Size

Override the dialog size with CSS:

```css
.e-grid .e-dialog.e-ccdlg {
  height: 500px;
  width: 200px;
}
.e-grid .e-ccdlg .e-cc-contentdiv {
  height: 200px;
  width: 230px;
}
```

## Search Options

Set these on `columnChooserSettings`:

| Property | Default | Description |
|---|---|---|
| `operator` | `startsWith` | Search match type. Use `'contains'` for matches anywhere in the name. |
| `enableSearching` | `true` | `false` hides the search box. |

```typescript
this.columnChooserSettings = { operator: 'contains' };
```

Set `enableSearching: false` to hide the search box. It can be changed at runtime with `grid.columnChooserSettings.enableSearching = false`.

## Sort or Limit the Chooser List

Handle `beforeOpenColumnChooser` and change its arguments. The change affects only the dialog, not the grid layout.

```typescript
onBeforeOpenColumnChooser(args: any): void {
  args.sortDirection = 'Ascending';                          // 'None' | 'Ascending' | 'Descending'
  args.selectedColumns = ['CustomerID', 'Freight', 'ShipCountry']; // list only these fields
}
```

Use `sortDirection` to order a long list alphabetically. Use `selectedColumns` to show only the columns users need.

## Diacritics

Set `columnChooserSettings = { ignoreAccent: true }` to make the search treat accented characters as significant. By default accents are ignored.

## Templates and Custom Visibility

Three `columnChooserSettings` templates replace parts of the dialog:

| Template | Replaces | Default |
|---|---|---|
| `headerTemplate` | Dialog header | "Choose Column" |
| `template` | Checkbox list | Checkbox list |
| `footerTemplate` | Footer | OK and Cancel buttons |

In Angular, declare them as `ng-template` children of `ejs-grid` with the reference names `#columnChooserSettingsTemplate` (receives the grid as `let-data`, so `data.columns` lists the columns), `#columnChooserSettingsHeaderTemplate` and `#columnChooserSettingsFooterTemplate`.

```html
<ng-template #columnChooserSettingsFooterTemplate>
  <button ejs-button (click)="apply()">Apply</button>
  <button ejs-button (click)="close()">Close</button>
</ng-template>
```

With a custom template you apply visibility yourself:

```typescript
apply() {
  this.grid.columnChooserModule.changeColumnVisibility({
    visibleColumns: ['Order ID', 'Freight'],   // header texts
    hiddenColumns: ['Ship City']
  });
}
close() { this.grid.columnChooserModule.hideDialog(); }
```

The docs example renders a TreeView in `template` to group columns under parent nodes and builds both arrays from the checked nodes.

## Column Chooser Modes

`columnChooserSettings.mode` is `'Default'` (changes apply on OK) or `'Immediate'` (changes apply on each check, optionally delayed by `immediateModeDelay`). This comes from the existing skill and was not on the page re-read here.

## Column Chooser in the Tool Panel

The Columns panel of the tool panel reuses `ColumnChooserService`. See [tool-panel.md](tool-panel.md).
