# Tables in the Angular Modern Rich Text Editor

How to load tables, insert them from the grid, dialog, slash menu or code, edit them with the table quick toolbar
(rows, columns, headers, merge/split, cell background, alignment, styles, properties dialogs), configure
`tableSettings`, and drive every table command from `commands().table()` or the command events.

## Table of Contents
- [Required extension and items](#required-extension-and-items)
- [Insert a table](#insert-a-table)
- [tableSettings reference](#tablesettings-reference)
- [Table quick toolbar](#table-quick-toolbar)
- [Rows and columns](#rows-and-columns)
- [Header row and header column](#header-row-and-header-column)
- [Merge and split cells](#merge-and-split-cells)
- [Cell background color](#cell-background-color)
- [Cell alignment](#cell-alignment)
- [Table styles](#table-styles)
- [Table properties and cell properties dialogs](#table-properties-and-cell-properties-dialogs)
- [Column resize](#column-resize)
- [Delete a table](#delete-a-table)
- [commands().table() reference](#commandstable-reference)
- [Command names in beforeCommandExecute / commandExecuted](#command-names-in-beforecommandexecute--commandexecuted)
- [Keyboard shortcut](#keyboard-shortcut)
- [Common use cases](#common-use-cases)
- [Pitfalls and troubleshooting](#pitfalls-and-troubleshooting)

## Required extension and items

| What | Value |
| --- | --- |
| Extension | `tableExtension` (included in `standardExtension`, **not** in `basicExtension`) |
| Toolbar item | `'Table'` (not in the default toolbar; add it) |
| Quick toolbar | `quickToolbarSettings.table` |
| Slash command item | `'Table'` (in the default slash items; needs `slashCommandExtension`) |
| Command builder | `this.rteObj.commands().table()` |
| Shortcut action | `table` (default `ctrl+shift+e`, Cmd+Shift+E on macOS) |

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, basicExtension, tableExtension, ToolbarSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [extensions]="extensions" [toolbarSettings]="toolbarSettings"></ejs-richtexteditor-ui>`
})
export class AppComponent {
    public extensions = [basicExtension, tableExtension];
    public toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'Table'] };
}
```

With `[extensions]="[standardExtension]"` the table extension is loaded, but you still must add `'Table'` to
`toolbarSettings.items` - presets never change the toolbar.

Theme CSS:

```css
@import '../node_modules/@syncfusion/ej2-tailwind3-theme/styles/richtexteditor-ui/index.css';
```

## Insert a table

| Entry point | Behavior |
| --- | --- |
| **Table** toolbar button | Opens a grid popup (10 columns x 3 rows of cells). Point to a size and click to insert. |
| Ctrl+Shift+E / Cmd+Shift+E | Opens the **Insert Table** dialog. |
| Slash menu (`/` then **Table**) | Opens the **Insert Table** dialog. |
| Insert Table dialog | Number inputs: columns 1-50 (default 3), rows 1-100 (default 3). The grid popup also has an entry that opens this dialog. `beforeDialogOpen` reports `args.source === 'InsertTable'`. |
| Code | `commands().table().insertTable({ rows, columns, withHeaderRow })` |

`insertTable` payload (`InsertTablePayload`):

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `rows` | `number` | yes | Row count |
| `columns` | `number` | yes | Column count |
| `withHeaderRow` | `boolean` | no | Makes the first row a header row |

```ts
import { Component, ViewChild } from '@angular/core';
import {
    RichTextEditorUIComponent, RichTextEditorUIModule, basicExtension, tableExtension, ToolbarSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `
        <button (click)="insertTable()">Insert 3 x 4 table</button>
        <ejs-richtexteditor-ui #editor [extensions]="extensions" [toolbarSettings]="toolbarSettings"></ejs-richtexteditor-ui>`
})
export class AppComponent {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;
    public extensions = [basicExtension, tableExtension];
    public toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'Table'] };

    public insertTable(): void {
        this.rteObj.commands().table().insertTable({ rows: 3, columns: 4, withHeaderRow: true }).apply();
    }
}
```

## tableSettings reference

Source: `src/richtexteditor-ui/model/table-settings.ts`. `TableSettingsModel` is not exported from the package
index; type it as `RichTextEditorUIModel['tableSettings']`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `resize` | `boolean` | `true` | Shows column resize drag handles on tables. `false` turns column resizing off. |

That is the only table setting. There are no settings for default width, default styles, max rows/columns, or
table CSS classes; use the patterns in [Common use cases](#common-use-cases) instead.

## Table quick toolbar

When the cursor is in a table, the table quick toolbar opens.

Default `quickToolbarSettings.table`:
`['Row', 'Column', '|', 'CellBackgroundColor', 'Align', 'VerticalAlign', 'Styles', '|', 'Remove']`

All valid items (`TableQuickToolbarItem`):

| Item | Control | What it does | Command(s) raised |
| --- | --- | --- | --- |
| `Row` | dropdown | Insert row before / after, delete row; hosts the **Header Row** switch | `insertRowBefore`, `insertRowAfter`, `deleteRow`, `toggleHeaderRow` |
| `Column` | dropdown | Insert column left / right, delete column; hosts the **Header Column** switch | `insertColumnBefore`, `insertColumnAfter`, `deleteColumn`, `toggleHeaderColumn` |
| `Header` | button | Toggles the header row | `toggleHeaderRow` |
| `ColumnHeader` | button | Toggles the header column | `toggleHeaderColumn` |
| `CellBackgroundColor` | color picker | Background color of the selected cells | `tableCellBackground` |
| `Align` | dropdown | Horizontal alignment: left, center, right, justify | `setTableCellHorizontalAlign` |
| `VerticalAlign` | dropdown | Vertical alignment: top, middle, bottom | `setTableCellVerticalAlign` |
| `Styles` | dropdown | Toggles **Dashed Borders** / **Alternate Rows** | `toggleTableStyle` |
| `MergeCells` | split button | Merge selected cells; merge right/left/above/below; horizontal/vertical split | `mergeCells`, `splitCell` |
| `CellProperties` | button | Opens the Cell Properties dialog | `tableCellProperties` |
| `TableProperties` | button | Opens the Table Properties dialog | `setTableProperties` |
| `Remove` | button | Deletes the table | `deleteTable` |
| `'|'` | separator | - | - |

Custom items (`CustomToolbarItem`) are also accepted in this array; see the toolbar reference.

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, basicExtension, tableExtension, RichTextEditorUIModel, ToolbarSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [extensions]="extensions" [toolbarSettings]="toolbarSettings"
        [quickToolbarSettings]="quickToolbarSettings"></ejs-richtexteditor-ui>`
})
export class AppComponent {
    public extensions = [basicExtension, tableExtension];
    public toolbarSettings: ToolbarSettingsModel = { items: ['Table'] };
    // Full table toolbar: everything the editor supports.
    public quickToolbarSettings: RichTextEditorUIModel['quickToolbarSettings'] = {
        table: ['Row', 'Column', '|', 'MergeCells', 'CellBackgroundColor', 'Align', 'VerticalAlign', '|',
            'CellProperties', 'TableProperties', 'Styles', '|', 'Remove']
    };
}
```

## Rows and columns

```ts
// `this.rteObj` is the RichTextEditorUIComponent instance; the cursor must be inside a table cell.
this.rteObj.commands().table().insertRowBefore().apply();
this.rteObj.commands().table().insertRowAfter().apply();
this.rteObj.commands().table().deleteRow().apply();
this.rteObj.commands().table().insertColumnLeft().apply();   // command name: insertColumnBefore
this.rteObj.commands().table().insertColumnRight().apply();  // command name: insertColumnAfter
this.rteObj.commands().table().deleteColumn().apply();
```

## Header row and header column

The **Header Row** switch (in the `Row` dropdown) and **Header Column** switch (in the `Column` dropdown) turn the
first row / first column into header cells (`<th>`). The standalone `Header` and `ColumnHeader` items do the same as
buttons.

```ts
this.rteObj.commands().table().toggleHeaderRow().apply();
this.rteObj.commands().table().toggleHeaderColumn().apply();
```

## Merge and split cells

Add `'MergeCells'` to `quickToolbarSettings.table`. Its split button:

- **Merge Cells** - merges the selected (multi-cell) range.
- **Merge Right / Merge Left / Merge Above / Merge Below** - merges the current cell with its neighbor.
- **Horizontal Split / Vertical Split** - splits the current (merged) cell.

Options are disabled when the cells cannot be merged or split.

There is **no** `commands().table()` method for merge or split. They run as the `mergeCells`
(`{ direction?: 'top' | 'right' | 'bottom' | 'left' }`) and `splitCell`
(`{ direction?: 'horizontal' | 'vertical' }`) commands, which you can observe or cancel in `(beforeCommandExecute)`.

## Cell background color

`CellBackgroundColor` applies a background color to the selected cells.

```ts
this.rteObj.commands().table().cellBackground('#E0F2FE').apply();
```

## Cell alignment

```ts
this.rteObj.commands().table().horizontalAlign('center').apply(); // 'left' | 'center' | 'right' | 'justify'
this.rteObj.commands().table().verticalAlign('middle').apply();   // 'top' | 'middle' | 'bottom'
```

## Table styles

The `Styles` dropdown toggles two styles on the whole table:

- **Dashed Borders** (`toggleTableStyle` with `{ style: 'dashedBorders' }`)
- **Alternate Rows** (`toggleTableStyle` with `{ style: 'alternateRows' }`)

A style stays on the table when rows or columns are added. No `commands().table()` method exists for styles.

## Table properties and cell properties dialogs

**Table Properties** (`'TableProperties'` item): width, background color, cell padding, cell spacing, border width
(0-10 px), border style and border color for the whole table. Applied as one undo step through the
`setTableProperties` command. Dialog events report `args.source === 'TableProperties'`.

**Cell Properties** (`'CellProperties'` item): width and height (with units), cell padding, background color,
horizontal and vertical alignment, border width, style and color for the selected cells. Fields showing
"Mixed Values" are left as they are; only the fields you change are applied (`tableCellProperties` command,
value `Record<string, string | null>`). Dialog events report `args.source === 'Table'`.

Neither dialog has a command builder method.

## Column resize

Users drag column borders to resize columns. Turn it off with `tableSettings.resize: false`.

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, basicExtension, tableExtension, RichTextEditorUIModel, ToolbarSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [extensions]="extensions" [toolbarSettings]="toolbarSettings"
        [tableSettings]="tableSettings"></ejs-richtexteditor-ui>`
})
export class AppComponent {
    public extensions = [basicExtension, tableExtension];
    public toolbarSettings: ToolbarSettingsModel = { items: ['Table'] };
    public tableSettings: RichTextEditorUIModel['tableSettings'] = { resize: false };
}
```

Resize events: the component events `resizeStart`, `resizing` and `resizeStop` are raised for **image and video**
resizing and for the editor resize grip (`resizeExtension`). Table column resizing does **not** raise them in this
version, so you cannot cancel or observe a column drag through those events.

`resize` is read when the table extension is bound (editor creation). Set it in the initial bindings; changing it at
runtime is not guaranteed to update an already-rendered editor. To change it, destroy and re-create the component
(for example with `@if (show)` / `*ngIf`).

## Delete a table

Click `Remove` in the table quick toolbar, or:

```ts
this.rteObj.commands().table().remove().apply(); // command name: deleteTable
```

## commands().table() reference

`commands().table()` returns a `TableCommandBuilder`. Call one configuring method, then `apply()`
(returns `Promise<CommandExecutedEventArgs>`). The cursor or selection must be in a table for all but `insertTable`.

| Builder method | Arguments | Command name raised |
| --- | --- | --- |
| `insertTable(payload)` | `{ rows: number; columns: number; withHeaderRow?: boolean }` | `insertTable` |
| `insertRowBefore()` | - | `insertRowBefore` |
| `insertRowAfter()` | - | `insertRowAfter` |
| `deleteRow()` | - | `deleteRow` |
| `insertColumnLeft()` | - | `insertColumnBefore` |
| `insertColumnRight()` | - | `insertColumnAfter` |
| `deleteColumn()` | - | `deleteColumn` |
| `toggleHeaderRow()` | - | `toggleHeaderRow` |
| `toggleHeaderColumn()` | - | `toggleHeaderColumn` |
| `cellBackground(color)` | `string` | `tableCellBackground` |
| `horizontalAlign(value)` | `'left' \| 'center' \| 'right' \| 'justify'` | `setTableCellHorizontalAlign` |
| `verticalAlign(value)` | `'top' \| 'middle' \| 'bottom'` | `setTableCellVerticalAlign` |
| `remove()` | - | `deleteTable` |
| `apply()` | - | runs the configured command |

Not available as builder methods: merge, split, table styles, table properties, cell properties. These are UI-only
(quick toolbar / dialogs).

## Command names in beforeCommandExecute / commandExecuted

Every table action goes through the command pipeline. `args.command` is one of:
`insertTable`, `insertRowBefore`, `insertRowAfter`, `deleteRow`, `insertColumnBefore`, `insertColumnAfter`,
`deleteColumn`, `toggleHeaderRow`, `toggleHeaderColumn`, `tableCellBackground`, `setTableCellVerticalAlign`,
`setTableCellHorizontalAlign`, `deleteTable`, `toggleTableStyle`, `mergeCells`, `splitCell`,
`tableCellProperties`, `setTableProperties`.

`args.source` is `'dialog'` for the grid popup / Insert Table dialog / properties dialogs, `'quickToolbar'` for the
header switches, and `'api'` for `commands()` calls.

## Keyboard shortcut

| Action key | Default | Behavior |
| --- | --- | --- |
| `table` | `ctrl+shift+e` (Cmd+Shift+E on macOS) | Opens the Insert Table dialog |

Override: `[keyBindings]="keyBindings"` with `public keyBindings: RichTextEditorUIModel['keyBindings'] = { table: 'ctrl+alt+t' };`.
`keyBindings` is a top-level input, not part of `toolbarSettings`.

## Common use cases

### Limit table size

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, standardExtension, BeforeCommandExecuteEventArgs, ToolbarSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [extensions]="extensions" [toolbarSettings]="toolbarSettings"
        (beforeCommandExecute)="onBeforeCommandExecute($event)"></ejs-richtexteditor-ui>`
})
export class AppComponent {
    public extensions = [standardExtension];
    public toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'Table'] };

    public onBeforeCommandExecute(args: BeforeCommandExecuteEventArgs): void {
        if (args.command === 'insertTable') {
            args.value = {
                ...args.value,
                rows: Math.min(args.value.rows, 20),
                columns: Math.min(args.value.columns, 8)
            };
        }
        if (args.command === 'insertColumnAfter' || args.command === 'insertColumnBefore') {
            // Example policy hook: cancel when your own check says the table is too wide.
            // args.cancel = true;
        }
    }
}
```

### Always insert tables with a header row

```ts
public onBeforeCommandExecute(args: BeforeCommandExecuteEventArgs): void {
    if (args.command === 'insertTable') {
        args.value = { ...args.value, withHeaderRow: true };
    }
}
```

### Prevent users from deleting tables

```ts
public onBeforeCommandExecute(args: BeforeCommandExecuteEventArgs): void {
    if (args.command === 'deleteTable' && args.isInteracted) {
        args.cancel = true;
    }
}
```

Also remove `'Remove'` from `quickToolbarSettings.table`. Users can still delete a table by selecting the content
and pressing Delete; that is not a `deleteTable` command.

### Minimal, read-friendly table toolbar

```ts
public quickToolbarSettings: RichTextEditorUIModel['quickToolbarSettings'] = {
    table: ['Row', 'Column', '|', 'Header', 'ColumnHeader', '|', 'Remove']
};
```

### Fixed-layout tables (no column dragging)

`[tableSettings]="{ resize: false }"` (or a typed class field) and leave out `'TableProperties'` /
`'CellProperties'` from the quick toolbar.

### Build a table from a button outside the editor, then format it

```ts
public async createPricingTable(): Promise<void> {
    await this.rteObj.commands().table().insertTable({ rows: 4, columns: 3, withHeaderRow: true }).apply();
    await this.rteObj.commands().table().cellBackground('#F1F5F9').apply();
}
```

### Insert a table with predefined content

There is no API to fill cells. Insert HTML instead:

```ts
this.rteObj.commands().insertContent()
    .content('<table><tbody><tr><th>Plan</th><th>Price</th></tr><tr><td>Basic</td><td>$10</td></tr></tbody></table>')
    .apply();
```

Unsupported attributes in that HTML are dropped by the schema.

## Pitfalls and troubleshooting

- **No Table button**: add `'Table'` to `toolbarSettings.items` and load `tableExtension` (or `standardExtension`).
  `basicExtension` alone has no tables.
- **Quick toolbar shows nothing**: check `quickToolbarSettings.enable` is not `false` and that
  `quickToolbarSettings.table` contains items.
- **Merge items missing**: `MergeCells`, `CellProperties`, `TableProperties`, `Header` and `ColumnHeader` are not in
  the default quick toolbar; add them.
- **Wrong builder names**: `insertColumnLeft()` / `insertColumnRight()` (builder) map to the command names
  `insertColumnBefore` / `insertColumnAfter` (events). There is no `insertColumnBefore()` builder method,
  no `mergeCells()`, `splitCell()`, `tableProperties()` builder method.
- **`resizeStart` never fires for tables**: expected; it fires for images, videos and the editor grip only.
- **`this.rteObj` is undefined**: the `@ViewChild` is set after the view is created. Use it in `ngAfterViewInit`, the
  `(created)` event, or a click handler, not in the constructor.
- **Old API names do not exist**: no `SlashCommandService`/`Table` provider, `'CreateTable'` toolbar string,
  `tableSettings.width`, `tableSettings.styles`, `executeCommand('insertTable')`. Use
  `'Table'`, `tableExtension`, `(beforeCommandExecute)`/`(commandExecuted)` and `commands().table()`.
