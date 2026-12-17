# Table Configuration & Properties

## Table of Contents
- [Overview](#overview)
- [Supported Actions](#supported-actions)
  - [Table Insertion](#table-insertion)
    - [Insert Table (Toolbar & Slash Command)](#insert-table-toolbar--slash-command)
    - [Insert Table Dialog](#insert-table-dialog)
  - [Row Operations](#row-operations)
    - [Insert Row Before](#insert-row-before)
    - [Insert Row After](#insert-row-after)
    - [Delete Row](#delete-row)
  - [Column Operations](#column-operations)
    - [Insert Column Before](#insert-column-before)
    - [Insert Column After](#insert-column-after)
    - [Delete Column](#delete-column)
  - [Header Management](#header-management)
    - [Toggle Header Row](#toggle-header-row)
  - [Cell Formatting](#cell-formatting)
    - [Cell Background Color](#cell-background-color)
    - [Horizontal Alignment](#horizontal-alignment)
    - [Vertical Alignment](#vertical-alignment)
  - [Table Deletion](#table-deletion)
    - [Delete Table](#delete-table)
- [Properties](#properties)
  - [tableSettings](#tablesettings)
  - [Quick Toolbar Items](#quick-toolbar-items)
  - [Table Commands from Code](#table-commands-from-code)
  - [Column Resize Notes](#column-resize-notes)
  - [Pitfalls](#pitfalls)
  - [Keyboard Shortcuts](#keyboard-shortcuts)
- [API Reference](#api-reference)
  - [TableQuickToolbarItem](#tablequicktoolbaritem)
  - [TableSettings](#tablesettings)
  - [TableSettingsModel](#tablesettingsmodel)

---

## Overview

The Modern Rich Text Editor provides comprehensive table functionality that allows users to create, edit, and format tables within editor content. Tables can be inserted through multiple methods, and offer extensive configuration options for rows, columns, headers, cell formatting, and alignment. This reference document describes all supported table actions and configurable properties.

## Supported Actions

### Table Insertion

#### Insert Table (Toolbar & Slash Command)

Insert a new table into the editor content.

**Access Methods:**
- Toolbar button: **Table**
- Slash command: **/table**
- Keyboard shortcut: **Ctrl+Shift+E**

**Interactive Table Popup Grid:**
- Displays a **3×10 grid** for quick table selection
- Hover over cells to preview table dimensions (e.g., "3 x 2")
- Click to insert table with selected rows and columns
- Includes "Insert Table" button to open detailed dialog

#### Insert Table Dialog

- Allows custom specification of rows and columns
- Row range: 1–100
- Column range: 1–50
- Optional header row configuration

### Row Operations

#### Insert Row Before

Insert a new row above the current row in the table.

Access via Quick Toolbar → **Row** dropdown menu.

#### Insert Row After

Insert a new row below the current row in the table.

Access via Quick Toolbar → **Row** dropdown menu.

#### Delete Row

Remove the current row from the table.

Access via Quick Toolbar → **Row** dropdown menu.

### Column Operations

#### Insert Column Before

Insert a new column to the left of the current column.

Access via Quick Toolbar → **Column** dropdown menu.

#### Insert Column After

Insert a new column to the right of the current column.

Access via Quick Toolbar → **Column** dropdown menu.

#### Delete Column

Remove the current column from the table.

Access via Quick Toolbar → **Column** dropdown menu.

### Header Management

#### Toggle Header Row

Enable or disable the table header row, which applies distinct formatting to the first row.

Access via Quick Toolbar → **Header** button.

### Cell Formatting

#### Cell Background Color

Set or modify the background color of selected table cells.

Access via Quick Toolbar → **CellBackgroundColor** (color picker).

#### Horizontal Alignment

Set the text alignment within cells: **Left**, **Center**, **Right**, or **Justify**.

Access via Quick Toolbar → **Align** dropdown menu.

#### Vertical Alignment

Set the vertical alignment of cell content: **Top**, **Middle**, or **Bottom**.

Access via Quick Toolbar → **VerticalAlign** dropdown menu.

### Table Deletion

#### Delete Table

Remove the entire table from the editor content.

Access via Quick Toolbar → **Remove** button.

## Properties

### tableSettings

Use the [`tableSettings`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/tableSettings) property to configure the default behavior and interaction settings of the Modern Rich Text Editor.

**Available Properties**

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `resize` | `boolean` | `true` | Enables or disables table resize drag handles. |

**Angular Configuration Example:**

```ts
public toolbarSettings: ToolbarSettingsModel = {
    items: ['Table']
};
public tableSettings: RichTextEditorUIModel['tableSettings'] = {
    resize: true
};
```

```html
<ejs-richtexteditor-ui
    [extensions]="extensions"
    [toolbarSettings]="toolbarSettings"
    [tableSettings]="tableSettings">
</ejs-richtexteditor-ui>
```

### Quick Toolbar Items

The Quick Toolbar appears when a table is selected, providing quick access to common table operations. Configure which items appear in the Quick Toolbar using the [`quickToolbarSettings`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/quickToolbarSettings#table) property.

**Available Table Items:**
- `Header` — Toggle header row button
- `ColumnHeader` — Toggle header column button
- `Row` — Dropdown menu (Insert Row Before, Insert Row After, Delete Row, Header Row switch)
- `Column` — Dropdown menu (Insert Column Before, Insert Column After, Delete Column, Header Column switch)
- `CellBackgroundColor` — Color picker for cell background
- `Align` — Dropdown for horizontal alignment (Left, Center, Right, Justify)
- `VerticalAlign` — Dropdown for vertical alignment (Top, Middle, Bottom)
- `Styles` — Dropdown that toggles **Dashed Borders** and **Alternate Rows**
- `MergeCells` — Split button: Merge Cells, Merge Right/Left/Above/Below, Horizontal/Vertical Split
- `CellProperties` — Opens the Cell Properties dialog
- `TableProperties` — Opens the Table Properties dialog
- `Remove` — Delete table button

**Default Configuration:**

```ts
// QuickToolbarSettingsModel is not exported; index the component model instead.
public quickToolbarSettings: RichTextEditorUIModel['quickToolbarSettings'] = {
    table: ['Row', 'Column', '|', 'CellBackgroundColor', 'Align', 'VerticalAlign', 'Styles', '|', 'Remove']
};
```

`Header`, `ColumnHeader`, `MergeCells`, `CellProperties` and `TableProperties` are not in the default list; add them to `quickToolbarSettings.table`.

```ts
public quickToolbarSettings: RichTextEditorUIModel['quickToolbarSettings'] = {
    table: ['Row', 'Column', '|', 'MergeCells', 'CellBackgroundColor', 'Align', 'VerticalAlign', '|',
        'CellProperties', 'TableProperties', 'Styles', '|', 'Remove']
};
```

See [toolbar.md](toolbar.md) for custom quick-toolbar items.

### Required Extension and Items

| What | Value |
| --- | --- |
| Extension | `tableExtension` (in `standardExtension`, **not** in `basicExtension`) |
| Toolbar item | `'Table'` (not in the default toolbar; add it) |
| Slash command item | `'Table'` (in the default slash items; needs `slashCommandExtension`) |
| Shortcut action | `table` (default `ctrl+shift+e`, Cmd+Shift+E on macOS); override with the top-level input `[keyBindings]="{ table: 'ctrl+alt+t' }"` |

Presets never change the toolbar, so add `'Table'` to `toolbarSettings.items` even with `standardExtension`. With `basicExtension` use `[extensions]="[basicExtension, tableExtension]"`.

### Keyboard Shortcuts

Quick keyboard access for common table operations:

| Shortcut | Action |
|----------|--------|
| **Ctrl+Shift+E** | Open Insert Table popup/dialog |
| **Arrow Keys** | Navigate within table grid selector (when popup is open) |
| **Enter** | Insert table with selected dimensions (when popup is open) |
| **Escape** | Close table popup or dialog |

### Table Commands from Code

`this.rteObj.commands().table()` returns a `TableCommandBuilder`. Call one configuring method, then `apply()` (returns `Promise<CommandExecutedEventArgs>`). The cursor must be inside a table for all but `insertTable`.

| Builder method | Arguments | Command name raised |
| --- | --- | --- |
| `insertTable(payload)` | `{ rows: number; columns: number; withHeaderRow?: boolean }` | `insertTable` |
| `insertRowBefore()` / `insertRowAfter()` | - | `insertRowBefore` / `insertRowAfter` |
| `deleteRow()` | - | `deleteRow` |
| `insertColumnLeft()` / `insertColumnRight()` | - | `insertColumnBefore` / `insertColumnAfter` |
| `deleteColumn()` | - | `deleteColumn` |
| `toggleHeaderRow()` / `toggleHeaderColumn()` | - | `toggleHeaderRow` / `toggleHeaderColumn` |
| `cellBackground(color)` | `string` | `tableCellBackground` |
| `horizontalAlign(value)` | `'left' \| 'center' \| 'right' \| 'justify'` | `setTableCellHorizontalAlign` |
| `verticalAlign(value)` | `'top' \| 'middle' \| 'bottom'` | `setTableCellVerticalAlign` |
| `remove()` | - | `deleteTable` |

```ts
this.rteObj.commands().table().insertTable({ rows: 3, columns: 4, withHeaderRow: true }).apply();
this.rteObj.commands().table().insertRowAfter().apply();
this.rteObj.commands().table().cellBackground('#E0F2FE').apply();
this.rteObj.commands().table().horizontalAlign('center').apply();
this.rteObj.commands().table().remove().apply();
```

Merge, split, table styles, table properties and cell properties have no builder method. They are UI-only and run as the `mergeCells` (`{ direction?: 'top' | 'right' | 'bottom' | 'left' }`), `splitCell` (`{ direction?: 'horizontal' | 'vertical' }`), `toggleTableStyle` (`{ style: 'dashedBorders' | 'alternateRows' }`), `setTableProperties` and `tableCellProperties` commands, which you can observe or cancel in `beforeCommandExecute`.

```ts
public onBeforeCommand(args: BeforeCommandExecuteEventArgs): void {
    if (args.command === 'insertTable') {
        args.value = { ...args.value, rows: Math.min(args.value.rows, 20), columns: Math.min(args.value.columns, 8) };
    }
    if (args.command === 'deleteTable' && args.isInteracted) {
        args.cancel = true;
    }
}
```

```html
<ejs-richtexteditor-ui [extensions]="extensions" (beforeCommandExecute)="onBeforeCommand($event)"></ejs-richtexteditor-ui>
```

`args.source` is `'dialog'` for the grid popup and dialogs, `'quickToolbar'` for the header switches and `'api'` for `commands()` calls.

### Column Resize Notes

- `tableSettings.resize` is the only table setting; there is no default width, style or max size setting.
- It is read when the table extension is bound, so set it before the editor is created.
- Table column resizing does not raise `resizeStart`, `resizing` or `resizeStop`; those fire for images, videos and the editor resize grip only.
- To insert a table with content, use `this.rteObj.commands().insertContent().content('<table>...</table>').apply()`; there is no API to fill cells.

### Pitfalls

- No Table button: add `'Table'` to `toolbarSettings.items` and load `tableExtension`.
- Quick toolbar shows nothing: check `quickToolbarSettings.enable` is not `false` and `quickToolbarSettings.table` has items.
- Wrong builder names: use `insertColumnLeft()` / `insertColumnRight()`; there is no `insertColumnBefore()`, `mergeCells()`, `splitCell()` or `tableProperties()` builder method.
- Old API names do not exist: `SlashCommandService` / `providers`, `'CreateTable'`, `tableSettings.width`, `executeCommand('insertTable')`.

The following example demonstrates how to enable table support and perform common table operations such as inserting rows, columns, formatting cells, and managing table content in the Modern Rich Text Editor.

```ts
import { Component } from '@angular/core';
import { RichTextEditorUIModule, basicExtension, tableExtension, ToolbarSettingsModel, RichTextEditorUIModel, BeforeCommandExecuteEventArgs } from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    templateUrl: './app.component.html'
})
export class App {
    public extensions = [basicExtension, tableExtension];
    public placeholder: string = 'Type something ...';
    public toolbarSettings: ToolbarSettingsModel = {
        items: ['Table']
    };
    public tableSettings: RichTextEditorUIModel['tableSettings'] = {
        resize: false
    };
}
```

```html
<ejs-richtexteditor-ui
    [extensions]="extensions"
    [placeholder]="placeholder"
    [toolbarSettings]="toolbarSettings"
    [tableSettings]="tableSettings">
</ejs-richtexteditor-ui>
```
---

## API Reference

### TableQuickToolbarItem

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/tablequicktoolbaritem>

Members:

- `Row`
- `Column`
- `Header`
- `CellBackgroundColor`
- `VerticalAlign`
- `Align`
- `Remove`
- `|`
- `CustomToolbarItem`

---

### TableSettings

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/tablesettings>

Configures the table insertion behavior of the Rich Text Editor.

#### Properties

- `resize: boolean` — Enables table resize drag handles when new tables are inserted into the editor. Defaults to `true`.

---

### TableSettingsModel

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/tablesettingsmodel>

Interface for a class `TableSettings`.

#### Properties

- `resize: boolean` — Enables table resize drag handles when new tables are inserted into the editor.
