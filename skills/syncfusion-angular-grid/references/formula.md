# Formula Cells in the Angular Grid

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Enable Formulas](#enable-formulas)
- [Formula Settings](#formula-settings)
- [Formula Syntax](#formula-syntax)
- [Cell References](#cell-references)
- [Cell Ranges](#cell-ranges)
- [Built-in Functions](#built-in-functions)
- [Related Topics](#related-topics)

## When to Use This Skill

Use formula cells when a column should hold spreadsheet-style calculations, such as price times quantity, and update when the cells it depends on change.

## Enable Formulas

1. Set `allowFormula` to `true` on each column that holds formulas.
2. Put the formula text in the data source for that column.
3. Provide `FormulaService`. Also provide `EditService` when users edit cells.

Formulas are text that starts with `=`. In the data source, a formula can point at other columns of the same row with `REF(COLUMN("Price"),ROW(1))`:

```typescript
export let productData: Object[] = [
  {
    Id: 1, Product: 'Chai', Category: 'Beverages', Price: 45.25, Quantity: 4,
    GrossAmount: '=REF(COLUMN("Price"),ROW(1))*REF(COLUMN("Quantity"),ROW(1))',
    TaxAmount: '=REF(COLUMN("GrossAmount"),ROW(1))*0.7',
    TotalAmount: '=REF(COLUMN("GrossAmount"),ROW(1))+REF(COLUMN("TaxAmount"),ROW(1))'
  },
  {
    Id: 2, Product: 'Chang', Category: 'Beverages', Price: 22.75, Quantity: 6,
    GrossAmount: '=REF(COLUMN("Price"),ROW(2))*REF(COLUMN("Quantity"),ROW(2))',
    TaxAmount: '=REF(COLUMN("GrossAmount"),ROW(2))*0.7',
    TotalAmount: '=REF(COLUMN("GrossAmount"),ROW(2))+REF(COLUMN("TaxAmount"),ROW(2))'
  }
];
```

```typescript
import { Component, OnInit } from '@angular/core';
import { GridModule, EditService, EditSettingsModel, FormulaService } from '@syncfusion/ej2-angular-grids';
import { productData } from './datasource';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, FormulaService],
  template: `
    <ejs-grid [dataSource]="data" [editSettings]="editSettings" [enableAutoFill]="true"
              [selectionSettings]="selectionSettings" height="272">
      <e-columns>
        <e-column field="Id" headerText="ID" [isPrimaryKey]="true" width="100"></e-column>
        <e-column field="Product" headerText="Product Name" width="180"></e-column>
        <e-column field="Quantity" headerText="Quantity" width="120" textAlign="Right"></e-column>
        <e-column field="Price" headerText="Price Per Unit" width="140" textAlign="Right" editType="numericedit" format="C2"></e-column>
        <e-column field="GrossAmount" headerText="Gross Amount" width="150" [allowFormula]="true" format="C2"></e-column>
        <e-column field="TaxAmount" headerText="Tax Amount" width="130" textAlign="Right" [allowFormula]="true" format="C2"></e-column>
        <e-column field="TotalAmount" headerText="Total Amount" width="150" textAlign="Right" [allowFormula]="true" format="C2"></e-column>
      </e-columns>
    </ejs-grid>
  `
})
export class App implements OnInit {
  public data?: object[];
  public editSettings?: EditSettingsModel;
  public selectionSettings?: Object;

  ngOnInit(): void {
    this.data = productData;
    this.editSettings = { allowEditing: true, mode: 'Cell' };
    this.selectionSettings = { mode: 'Cell', cellSelectionMode: 'Box', type: 'Multiple' };
  }
}
```

`enableAutoFill` lets users drag a fill handle across cells. The page's examples pair it with cell selection in `Box` mode.

## Formula Settings

Configure formulas with the `formulaSettings` property:

| Option | Description |
|---|---|
| `allowBuiltInFunctions` | `true` enables built-in functions such as `SUM`, `AVERAGE`, `MIN`, `MAX`, `IF`, `CONCAT` and `LEN`. `false` allows only operators, references and registered custom functions. |
| `calculationMode` | `Automatic` or `Manual`. |
| `customFunctions` | Registers custom formula functions for business logic. |

With `Automatic`, the Grid recalculates dependent cells as soon as a referenced value changes. With `Manual`, call `refreshFormulas()` after you update the data.

Example of `formulaSettings` in a standalone component:

```typescript
import { Component } from '@angular/core';
import { GridModule, EditService, FormulaService } from '@syncfusion/ej2-angular-grids';
import { productData } from './datasource';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [EditService, FormulaService],
  template: `
    <ejs-grid [dataSource]="data" [formulaSettings]="formulaSettings">
      <e-columns>
        <e-column field="Id" [isPrimaryKey]="true" width="100"></e-column>
        <e-column field="Price" width="120"></e-column>
        <e-column field="Quantity" width="120"></e-column>
        <e-column field="GrossAmount" [allowFormula]="true" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class App {
  public data = productData;
  public formulaSettings = { allowBuiltInFunctions: true, calculationMode: 'Automatic' };
}
```

Notes:
- `allowFormula` needs the formula text in the data source for that column. The `Formula` module is provided through `FormulaService`.
- Relative references change when the Grid data changes. Absolute references (with `$`) stay fixed.
- Add `validationRules` (for example `{ required: true }`) on the non-formula columns, such as `Id` and `Product`, when users edit cells.
- Bootstrap with `bootstrapApplication(App)` in `main.ts`.

## Formula Syntax

- A formula starts with `=`.
- Constants can be numbers (`3.14`, `-7`), text (`"High"`) or logical values (`TRUE`, `FALSE`).
- Operators follow normal spreadsheet precedence. Use parentheses to change the order.

## Cell References

A reference joins a column label and a row number, such as `A1`, `C3` or `AB20`. Use `$` to lock part of a reference:

- `=$A$1` locks the column and the row.
- `=A$1` locks the row.
- `=$A1` locks the column.

```
=B2+C2
=C2*D2
=IF(C2>100, "High", "Low")
=$B$2+$C$2
```

## Cell Ranges

A range joins two references with a colon. `A1:B2` covers every cell from `A1` to `B2`, including both ends.

```
=SUM(B2:B10)
=AVERAGE(C2:C10)
=MAX(D2:D25)
```

## Built-in Functions

Common functions are `SUM`, `PRODUCT`, `AVERAGE`, `MIN`, `MAX`, `COUNT` and `CONCAT`. Each takes cell references, ranges or constants. For example, `=PRODUCT(B2,C2)` multiplies the price by the quantity and updates when either cell changes.

## Related Topics

- Formula reference: list of supported functions (`formula/formula-reference`).
- Formula Editor (`formula/formula-editor`).
- Custom formula functions (`formula/custom-formula`).
- Cell editing (`editing/cell-editing`).
