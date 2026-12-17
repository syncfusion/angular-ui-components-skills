# Lists

## Table of Contents
- [Overview](#overview)
- [List Types Overview](#list-types-overview)
- [Setup and Required Extensions](#setup-and-required-extensions)
- [Toolbar Items](#toolbar-items)
- [listSettings Properties](#listsettings-properties)
- [Configuring List Items in Toolbar](#configuring-list-items-in-toolbar)
- [Common Commands](#common-commands)
- [NumberFormat List](#numberformat-list)
  - [Supported Number Formats](#supported-number-formats)
  - [Default Formats](#default-formats)
  - [Custom List Items (`numberFormatListItems`)](#custom-list-items-numberformatlistitems)
  - [Commands Support](#commands-support-1)
- [BulletFormat List](#bulletformat-list)
  - [Supported Bullet Styles](#supported-bullet-styles)
  - [Default Styles](#default-styles)
- [Checklist](#checklist)
  - [Checkbox Shape (`checklistType`)](#checkbox-shape-checklisttype)
  - [Commands Support](#commands-support-2)
- [Nested Lists](#nested-lists)
- [Slash Command and Markdown Triggers](#slash-command-and-markdown-triggers)
- [Intercepting List Commands](#intercepting-list-commands)
- [Keyboard shortcuts (lists & indentation)](#keyboard-shortcuts-lists--indentation)
- [Common Use Cases](#common-use-cases)
- [Pitfalls and Troubleshooting](#pitfalls-and-troubleshooting)
- [API Reference](#api-reference)
  - [BulletFormatList](#bulletformatlist)
  - [BulletFormatListItem](#bulletformatlistitem)
  - [NumberFormatList](#numberformatlist)
  - [NumberFormatListItem](#numberformatlistitem)
  - [CustomFormatListItem](#customformatlistitem)
  - [ListCommandBuilder](#listcommandbuilder)
  - [ListStyleCommandBuilder](#liststylecommandbuilder)
  - [ChecklistCommandBuilder](#checklistcommandbuilder)
  - [ListSettings](#listsettings)
  - [ListSettingsModel](#listsettingsmodel)

---

## Overview

The List feature in the Rich Text Editor enables users to create and format different types of lists for organizing and presenting content. Lists provide structured ways to display information and improve content readability. The Rich Text Editor supports three primary list types: numbered (NumberFormat), bulleted (BulletFormat), and checklist items.

**Note:** List format items are configured in the toolbar item configuration. Refer to the [Toolbar](toolbar.md) reference for toolbar setup instructions.

## List Types Overview

The Rich Text Editor provides three distinct list types, each designed for different content organization needs:

| List Type | Purpose | Use Case |
| --- | --- | --- |
| **NumberFormat List** | Ordered lists with numeric formatting | Step-by-step instructions, sequences, ranked items |
| **BulletFormat List** | Unordered lists with bullet markers | Key points, feature lists, general items |
| **Checklist** | Interactive checkbox items | Task lists, requirements, verification items |

## Setup and Required Extensions

| Feature | Extension | Preset |
| --- | --- | --- |
| Numbered / bulleted lists, list style dropdowns | `listExtension` | basic (default) |
| Checklist (task list) | `checklistExtension` **plus** `listExtension` | standard |
| Tab / Shift+Tab nesting, `Indent` / `Outdent` items | `indentOutdentExtension` | standard |
| Slash command list items | `slashCommandExtension` | standard |

- Features load through the `[extensions]` input. A non-empty array replaces the default `basicExtension`, so include a preset: `[basicExtension, checklistExtension]`. Do not use `[checklistExtension]` alone.
- Import extensions from `@syncfusion/ej2-angular-richtexteditor-ui` (it re-exports the core package).
- Loading an extension does not add toolbar items; add them to `toolbarSettings.items`. Items whose extension is missing are dropped with a console warning.

## Toolbar Items

| Item | Type | Description | Extension |
| --- | --- | --- | --- |
| `NumberedList` | button | Toggles a numbered list | `listExtension` |
| `BulletList` | button | Toggles a bulleted list | `listExtension` |
| `NumberFormatList` | split button | Numbered list + dropdown of number styles | `listExtension` |
| `BulletFormatList` | split button | Bulleted list + dropdown of bullet styles | `listExtension` |
| `Checklist` | button | Toggles a checklist | `checklistExtension` + `listExtension` |

The default toolbar already has `NumberFormatList` and `BulletFormatList`. Classic names `OrderedList` / `UnorderedList` do not exist.

## listSettings Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `numberFormatListItems` | `NumberFormatListItem[]` | 6 number styles | Entries of the `NumberFormatList` dropdown |
| `bulletFormatListItems` | `BulletFormatListItem[]` | 3 bullet styles | Entries of the `BulletFormatList` dropdown |
| `checklistType` | `'Circle' \| 'Square'` | `'Square'` | Checkbox marker shape |

Each entry is a built-in style string (for example `'disc'`) or a `{ text, listType }` object. `listSettings` can change at runtime and the dropdown refreshes. Only the nine built-in styles are applied; other CSS values (`lower-latin`, custom counter styles) are ignored, and extra fields such as `id` / `command` are ignored by the toolbar.

## Configuring List Items in Toolbar

To configure which list format options appear in the toolbar, use the toolbar item configuration. List items are configured through the [`listSettings`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/listSettings) property when setting up toolbar items.

```ts
public toolbarSettings: ToolbarSettingsModel = {
    items: [
        'NumberFormatList',  // Displays configured number formats
        'BulletFormatList',  // Displays configured bullet styles
        'Checklist'          // Displays checklist button
    ]
};
public listSettings: RichTextEditorUIModel['listSettings'] = {
    numberFormatListItems: [
        { text: 'Decimal', listType: 'decimal' },
        { text: 'Roman', listType: 'upper-roman' }
    ],
    bulletFormatListItems: [
        { text: 'Disc', listType: 'disc' },
        { text: 'Circle', listType: 'circle' }
    ],
    checklistType: 'Square'
};
```

```html
<ejs-richtexteditor-ui
    [toolbarSettings]="toolbarSettings"
    [listSettings]="listSettings">
</ejs-richtexteditor-ui>
```

## Common Commands

All list operations use the following commands:
- **`numberedList()`** - Toggle a numbered list
- **`bulletList()`** - Toggle a bulleted list
- **`toggleTaskList()`** - Toggle a checklist (event command name `checklist`)
- **`setListStyle()`** - Change the current list style (`.listType(style)`)
- **`indent()` / `outdent()`** - Nest or lift a list item (needs `indentOutdentExtension`)

```ts
// Create a bullet list
this.rteObj.commands().bulletList().apply();

// Numbered list with a style
this.rteObj.commands().numberedList().options({ listType: 'upper-alpha' }).apply();

// Change the style of the current list
this.rteObj.commands().setListStyle().listType('lower-roman').apply();

// Toggle checklist
this.rteObj.commands().toggleTaskList().apply();
```

## NumberFormat List

The NumberFormat List feature enables users to create and manage ordered lists with numeric markers. Numbered lists are essential for presenting sequential information, step-by-step instructions, ranked items, and any content that requires a specific order.

### Supported Number Formats

The Rich Text Editor supports the following numbering formats for ordered lists:

**Available Numbering Formats:**
- `'decimal'` - Standard numeric (1, 2, 3, ...)
- `'lower-alpha'` - Lowercase alphabetic (a, b, c, ...)
- `'upper-alpha'` - Uppercase alphabetic (A, B, C, ...)
- `'lower-roman'` - Lowercase Roman numerals (i, ii, iii, ...)
- `'upper-roman'` - Uppercase Roman numerals (I, II, III, ...)
- `'lower-greek'` - Lowercase Greek letters (α, β, γ, ...)

### Default Formats

By default, the Rich Text Editor provides six standard number formats accessible from the toolbar dropdown:
- Number
- Lower Greek
- Lower Roman
- Upper Alpha
- Lower Alpha
- Upper Roman

The following example demonstrates how to add the number format list in toolbar of the Angular Modern Rich Text Editor.

```ts
import { Component } from '@angular/core';
import { RichTextEditorUIModule, ToolbarSettingsModel, RichTextEditorUIModel } from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    templateUrl: './app.component.html'
})
export class App {
    public placeholder: string = 'Type something ...';
    public toolbarSettings: ToolbarSettingsModel = {
        items: ['NumberFormatList']
    };
}
```

```html
<ejs-richtexteditor-ui
    [placeholder]="placeholder"
    [toolbarSettings]="toolbarSettings">
</ejs-richtexteditor-ui>
```

### Custom List Items (`numberFormatListItems`)

You can customize which number formats are available in the toolbar by modifying the [`numberFormatListItems`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/listSettings#numberFormatListItems) property. This allows you to define a subset of supported formats or add custom ones tailored to your application's needs.

**Property:** `listSettings.numberFormatListItems`

The following example demonstrates how to customize the number format list in the Angular Modern Rich Text Editor.

```ts
import { Component } from '@angular/core';
import { RichTextEditorUIModule, ToolbarSettingsModel, RichTextEditorUIModel } from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    templateUrl: './app.component.html'
})
export class App {
    public placeholder: string = 'Type something ...';
    public toolbarSettings: ToolbarSettingsModel = {
        items: ['NumberFormatList']
    };
    public listSettings: RichTextEditorUIModel['listSettings'] = {
        numberFormatListItems: [
            { text: 'Decimal', listType: 'decimal' },
            { text: 'Roman', listType: 'upper-roman' },
            { text: 'Alpha', listType: 'upper-alpha' }
        ]
    };
}
```

```html
<ejs-richtexteditor-ui
    [placeholder]="placeholder"
    [toolbarSettings]="toolbarSettings"
    [listSettings]="listSettings">
</ejs-richtexteditor-ui>
```

### Commands Support

Commands provide programmatic control over NumberFormat List operations. Use these commands to create, modify, and manage numbered lists within the editor.

#### Create Numbered List

**Command:** `numberedList`

**Description:** Inserts a numbered list at the current cursor position or applies numbering to selected content.

**Options:**
- `listType` (optional) - Specify the numbering format (e.g., `'decimal'`, `'lower-roman'`, `'upper-alpha'`)

**Example:**

```ts
// Insert a numbered list with default decimal format
this.rteObj.commands().numberedList().apply();
```

#### Change Number Format

**Command:** `setListStyle`

**Description:** Changes the numbering format of an existing numbered list (the list is created if needed).

**Options:**
- `.listType(style)` (required) - The new numbering format to apply

**Available Formats:**
- `'decimal'` - Standard numbering (1, 2, 3, ...)
- `'lower-alpha'` - Lowercase letters (a, b, c, ...)
- `'upper-alpha'` - Uppercase letters (A, B, C, ...)
- `'lower-roman'` - Lowercase Roman numerals (i, ii, iii, ...)
- `'upper-roman'` - Uppercase Roman numerals (I, II, III, ...)
- `'lower-greek'` - Greek letters (α, β, γ, ...)

**Example:**

```ts
// Change current list to Uppercase letters
this.rteObj.commands().setListStyle().listType('upper-alpha').apply();
```

## BulletFormat List

The BulletFormat List feature enables users to create and manage unordered lists with bullet markers. Bulleted lists are ideal for presenting key points, feature lists, and any content that does not require a specific order.

### Supported Bullet Styles

The Rich Text Editor supports the following bullet styles for unordered lists:

**Available Bullet Styles:**
- `'disc'` - Filled circle bullet (●)
- `'circle'` - Hollow circle bullet (○)
- `'square'` - Square bullet (■)

### Default Styles

By default, the Rich Text Editor provides three standard bullet styles accessible from the toolbar dropdown:
- Disc
- Circle
- Square

The following example demonstrates how to add the bullet format list in toolbar of the Angular Modern Rich Text Editor.

```ts
import { Component } from '@angular/core';
import { RichTextEditorUIModule, ToolbarSettingsModel, RichTextEditorUIModel } from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    templateUrl: './app.component.html'
})
export class App {
    public placeholder: string = 'Type something ...';
    public toolbarSettings: ToolbarSettingsModel = {
        items: ['BulletFormatList']
    };
}
```

```html
<ejs-richtexteditor-ui
    [placeholder]="placeholder"
    [toolbarSettings]="toolbarSettings">
</ejs-richtexteditor-ui>
```

## Checklist

The Checklist feature enables users to create and manage interactive checkbox lists within the Rich Text Editor. Checklists are ideal for task management, requirements tracking, and scenarios where items need to be marked as complete or incomplete.

### Checkbox Shape (`checklistType`)

The `checklistType` property defines the visual shape of checkboxes in checklist items.

**Property Name:** `listSettings.checklistType`

**Available Shapes:**
- `'Square'` - Square-shaped checkbox (□ / ☑) — **default**
- `'Circle'` - Circular checkbox (○ / ◉)

```ts
// Create a Rich Text Editor with default square checkboxes
public toolbarSettings: ToolbarSettingsModel = {
    items: ['Checklist']
};

// Use circular checkboxes
public listSettings: RichTextEditorUIModel['listSettings'] = {
    checklistType: 'Circle'
};

// Change checkbox shape at runtime
public useSquare(): void {
    this.rteObj.listSettings.checklistType = 'Square';
}
```

### Commands Support

Commands provide programmatic control over Checklist operations. Use these commands to create, modify, and manage checklists within the editor.

#### Create Checklist

**Command:** `toggleTaskList` (event command name `checklist`; there is no `taskList()` or `checklist()` builder)

**Description:** Inserts a checklist at the current cursor position or applies checklist formatting to the selected content. If the selected content is already formatted as a checklist, executing the same command again removes the checklist formatting and reverts it to a normal paragraph.

```ts
this.rteObj.commands().toggleTaskList().apply();
```

Checklist items are saved as `<li data-type="taskItem">`. Checklists need `checklistExtension` **plus** `listExtension` (see [Setup and Required Extensions](#setup-and-required-extensions)).

> `listSettings.checklistType` exists in the model (default `'Square'`), but the visual effect of `'Circle'` could not be verified in the source snapshot.

## Nested Lists

Press <kbd>Tab</kbd> in a list item to nest it and <kbd>Shift</kbd> + <kbd>Tab</kbd> to lift it. These are the `indents` / `outdents` key bindings registered by `indentOutdentExtension` (included in `standardExtension`). The `Indent` / `Outdent` toolbar items and `commands().indent()` / `outdent()` do the same. To disable the keys, clear them with the top-level `keyBindings` input: `[keyBindings]="{ indents: '', outdents: '' }"`.

```ts
import { Component } from '@angular/core';
import { RichTextEditorUIModule, basicExtension, indentOutdentExtension, ToolbarSettingsModel } from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [extensions]="extensions" [toolbarSettings]="toolbarSettings" [value]="value"></ejs-richtexteditor-ui>`
})
export class App {
    public extensions = [basicExtension, indentOutdentExtension];
    public toolbarSettings: ToolbarSettingsModel = {
        items: ['NumberFormatList', 'BulletFormatList', '|', 'Outdent', 'Indent']
    };
    public value: string = '<ol><li><p>Parent</p><ol><li><p>Child</p></li></ol></li></ol>';
}
```

## Slash Command and Markdown Triggers

With `slashCommandExtension` (in `standardExtension`), the slash items `NumberedList`, `BulletList` and `Checklist` (the last also needs `checklistExtension`) are available and are in the default `slashCommandSettings.items`. There is no `slashCommandSettings.enable` property.

```ts
public slashCommandSettings: SlashCommandSettingsModel = {
    items: ['Paragraph', 'Heading 2', 'NumberedList', 'BulletList', 'Checklist']
};
```

```html
<ejs-richtexteditor-ui [extensions]="extensions" [slashCommandSettings]="slashCommandSettings"></ejs-richtexteditor-ui>
```

Auto-format (`interactionSettings.enableAutoFormat`, default `true`): `1. ` at the start of a paragraph starts a numbered list; `- ` or `* ` starts a bulleted list. Disabling it also disables heading/quote/code auto-format.

## Intercepting List Commands

Use the `beforeCommandExecute` and `commandExecuted` outputs.

```ts
import { BeforeCommandExecuteEventArgs, CommandExecutedEventArgs } from '@syncfusion/ej2-angular-richtexteditor-ui';

public onBeforeCommand(args: BeforeCommandExecuteEventArgs): void {
    // Force numbered lists to use upper-roman
    if (args.command === 'numberedList' && !args.value?.listType) {
        args.value = { ...(args.value || {}), listType: 'upper-roman' };
    }
    // Disallow checklists
    if (args.command === 'checklist') {
        args.cancel = true;
    }
}

public onCommandExecuted(args: CommandExecutedEventArgs): void {
    if (args.command === 'setListStyle') {
        console.log('List style now', args.value.listType, args.status);
    }
}
```

```html
<ejs-richtexteditor-ui [extensions]="extensions"
    (beforeCommandExecute)="onBeforeCommand($event)"
    (commandExecuted)="onCommandExecuted($event)"></ejs-richtexteditor-ui>
```

## Keyboard shortcuts (lists & indentation)

| Action | Windows / Linux | macOS | Description |
| :--- | :--- | :--- | :--- |
| **Ordered List** | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>O</kbd> | <kbd>⌘</kbd> + <kbd>Shift</kbd> + <kbd>O</kbd> | Inserts or toggles a numbered list. |
| **Unordered List** | <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>O</kbd> | <kbd>⌘</kbd> + <kbd>Option</kbd> + <kbd>O</kbd> | Inserts or toggles a bulleted list. |
| **Checklist** | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>7</kbd> | <kbd>⌘</kbd> + <kbd>Shift</kbd> + <kbd>7</kbd> | Inserts or toggles an interactive checklist. |
| **Indent** | <kbd>Tab</kbd> | <kbd>Tab</kbd> | Increases the indentation level of a list item or text. |
| **Outdent** | <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Shift</kbd> + <kbd>Tab</kbd> | Decreases the indentation level of a list item or text. |

`keyBindings` keys: `ordered-list`, `unordered-list`, `checklist`, `indents`, `outdents`. `keyBindings` is a top-level input, for example `[keyBindings]="{ 'ordered-list': 'ctrl+alt+n', 'unordered-list': '' }"`. The `checklist` shortcut is in the default bindings, but no extension in the source registers it, so treat it as unverified.

## Common Use Cases

- **To-do editor**: `[basicExtension, checklistExtension]`, toolbar `['Checklist', 'BulletList', '|', 'Bold']`.
- **Outline numbering**: `numberFormatListItems` of `decimal`, `lower-alpha`, `lower-roman` plus `indentOutdentExtension`; apply a style per level with `setListStyle().listType(...)`.
- **One bullet style**: `bulletFormatListItems: ['disc']` with the plain `BulletList` button.
- **Convert to steps button**: select paragraphs, then `this.rteObj.commands().numberedList().options({ listType: 'decimal' }).apply()`. Prevent the button's mousedown from stealing the selection (`(mousedown)="$event.preventDefault()"`).
- **Stop typed `1. ` / `- ` lists**: `[interactionSettings]="{ enableAutoFormat: false }"`.

## Pitfalls and Troubleshooting

| Symptom | Cause / Fix |
| --- | --- |
| `Checklist` item missing (console: `"task-list" extension is not loaded`) | Add `checklistExtension` |
| Checklist toggles nothing | `listExtension` missing; use a preset or add it |
| `OrderedList` / `UnorderedList` ignored | Use `NumberedList`, `BulletList`, `NumberFormatList`, `BulletFormatList` |
| Custom style (`lower-latin`) does nothing | Only the nine built-in styles apply |
| Tab does not nest | Load `indentOutdentExtension` (or `standardExtension`); do not clear `keyBindings.indents` |
| `commands().checklist()` / `taskList()` undefined | Use `commands().toggleTaskList()` |
| `providers: [SlashCommandService]` | Do not exist; use `[extensions]`, `beforeCommandExecute` and `commands()` |

---

## API Reference

### BulletFormatList

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/bulletformatlist>

Reusable definition of a bulleted (unordered) list style. Mirrors the CSS `list-style-type` value of the same name and is the canonical mapping consumed by the toolbar layer when rendering a "Bullet List" dropdown.

#### Properties

- `command: string` — Editor command name dispatched when the entry is selected.
- `id: string` — Stable identifier used by the toolbar renderer.
- `listType: BulletListType` — Underlying list-style type passed to the headless editor.
- `text: string` — Display label shown in the toolbar dropdown.

---

### BulletFormatListItem

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/bulletformatlistitem>

Members:

- `BulletListType`
- `CustomFormatListItem`

---

### NumberFormatList

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/numberformatlist>

Reusable definition of a numbered (ordered) list style. Mirrors the CSS `list-style-type` value of the same name and is the canonical mapping consumed by the toolbar layer when rendering a "Numbered List" dropdown.

#### Properties

- `command: string` — Editor command name dispatched when the entry is selected.
- `id: string` — Stable identifier used by the toolbar renderer.
- `listType: NumberListType` — Underlying list-style type passed to the headless editor.
- `text: string` — Display label shown in the toolbar dropdown.

---

### NumberFormatListItem

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/numberformatlistitem>

Members:

- `NumberListType`
- `CustomFormatListItem`

---

### CustomFormatListItem

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/customformatlistitem>

Custom dropdown item.

#### Properties

- `listType: string` — Custom CSS `list-style-type` value.
- `text: string` — Text displayed in dropdown.

---

### ListCommandBuilder

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/listcommandbuilder>

Builder for list commands (`numberedList`, `bulletList`).

#### Methods

- `options(opts: Partial): this` — Set list options. Parameter `opts`: the list command options. Returns `this`.
- `apply(): void` — Execute the list command with set options. Returns `void`.

---

### ListStyleCommandBuilder

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/liststylecommandbuilder>

Builder for list style command.

#### Methods

- `listType(styleType: string): this` — Set the list style type. Parameter `styleType`: the list style type to set. Returns `this`.
- `apply(): void` — Execute the list style command with set options. Returns `void`.

---

### ChecklistCommandBuilder

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/checklistcommandbuilder>

Builder for checklist command.

#### Methods

- `apply(): void` — Execute the checklist command. Returns `void`.

---

### ListSettings

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/listsettings>

#### Properties

- `bulletFormatListItems: BulletFormatListItem[]` — Defines the items displayed in the `BulletFormatList` dropdown. Defaults to `BulletFormatLists`.
- `checklistType: 'Circle' | 'Square'` — Checkbox shape of checklist items. Defaults to `'Square'`.
- `checklistType: 'Circle' | 'Square'` — Checkbox shape of checklist items.
- `numberFormatListItems: NumberFormatListItem[]` — Defines the items displayed in the `NumberFormatList` dropdown. Defaults to `NumberFormatLists`.

---

### ListSettingsModel

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/listsettingsmodel>

Interface for a class `ListSettings`.

#### Properties

- `bulletFormatListItems: BulletFormatListItem[]` — Defines the items displayed in the `BulletFormatList` dropdown.
- `checklistType: 'Circle' | 'Square'` — Checkbox shape of checklist items.
- `numberFormatListItems: NumberFormatListItem[]` — Defines the items displayed in the `NumberFormatList` dropdown.
