# Features — Slash Commands

## Table of Contents
- [Overview](#overview)
- [Enabling the slash command (`slashCommandExtension`)](#enabling-the-slash-command-slashcommandextension)
- [Extension loading (no `SlashCommandService`)](#extension-loading-no-slashcommandservice)
- [Available items](#available-items)
- [Configure slash command items](#configure-slash-command-items)
  - [Restrict, reorder, add, remove](#restrict-reorder-add-remove)
  - [Popup sizing (`popupWidth`, `popupHeight`)](#popup-sizing-popupwidth-popupheight)
  - [Filtering behavior](#filtering-behavior)
- [Add custom slash command items (`ISlashCommandItem`)](#add-custom-slash-command-items-islashcommanditem)
- [Use the `itemSelect` event](#use-the-itemselect-event)
- [Selection and lifecycle behavior](#selection-and-lifecycle-behavior)
- [API Reference](#api-reference)
  - [ISlashCommandItem](#islashcommanditem)
  - [SlashCommandItems](#slashcommanditems)
  - [SlashCommandItemSelectArgs](#slashcommanditemselectargs)
  - [SlashCommandSettings](#slashcommandsettings)
  - [SlashCommandSettingsModel](#slashcommandsettingsmodel)
  - [SlashCommandType](#slashcommandtype)

---

## Overview

The Slash command in the Modern Rich Text Editor provides users with an efficient way to apply formatting, insert elements, and execute custom commands by simply typing the `/` character. This feature enhances the user experience by offering quick access to common editing actions within the editor.

## Enabling the slash command (`slashCommandExtension`)

The slash command is a UI extension (`slashCommandExtension`). It is included in `standardExtension` and is not part of `basicExtension`. Add it to the `extensions` input to turn the feature on. The popup opens when the user types `/` in the editor. There is no `enable` property on `slashCommandSettings`.

```ts
import { Component } from '@angular/core';
import { RichTextEditorUIModule, standardExtension } from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [extensions]="extensions"></ejs-richtexteditor-ui>`
})
export class App {
    public extensions: any[] = [standardExtension];
}
```

To add it to a smaller setup, list it explicitly:

```ts
import { basicExtension, slashCommandExtension } from '@syncfusion/ej2-angular-richtexteditor-ui';

public extensions: any[] = [basicExtension, slashCommandExtension];
```

To turn the feature off, leave `slashCommandExtension` out of `extensions`. The editor works normally without it. The `extensions` input is read once when the editor is created. To change it later, destroy and re-create the component with `@if (show)` or `*ngIf`.

## Extension loading (no `SlashCommandService`)

The old `SlashCommandService` provider (`providers: [SlashCommandService]`) does not exist in the current editor. Features load through the `extensions` input, as shown above. The popup is built when the editor finishes initializing and is removed when the editor is destroyed.

Items contributed by other features (`Link`, `Image`, `Table`, `Emoji`, headings, lists, callouts, and so on) appear only when the extension that provides them is also loaded. For example, `Emoji` needs `emojiExtension` and `Table` needs `tableExtension`. Items whose extension is not loaded are filtered out of the popup.

## Available items

The Slash command ships with a curated set of built-in items. When `items` is not overridden, all of the following are available:

| Item | Type | Dispatches |
| --- | --- | --- |
| `Paragraph` | `Basic Block` | `paragraph` |
| `Emoji` | `Inline` | Opens the emoji picker at the caret (needs `emojiExtension`) |
| `Heading 1` | `Basic Block` | `heading1` |
| `Heading 2` | `Basic Block` | `heading2` |
| `Heading 3` | `Basic Block` | `heading3` |
| `Heading 4` | `Basic Block` | `heading4` |
| `NumberedList` | `Basic Block` | `numberedList` |
| `BulletList` | `Basic Block` | `bulletList` |
| `Checklist` | `Basic Block` | `checklist` |
| `Blockquote` | `Basic Block` | `blockQuote` |
| `Info` | `Basic Block` | `calloutInfo` |
| `Warning` | `Basic Block` | `calloutWarning` |
| `Error` | `Basic Block` | `calloutError` |
| `Success` | `Basic Block` | `calloutSuccess` |
| `Note` | `Basic Block` | `calloutNote` |
| `Collapsible Paragraph` | `Basic Block` | `collapsible` with `triggerType: 'paragraph'` |
| `Collapsible Heading 1` | `Basic Block` | `collapsible` with `level: 1` |
| `Collapsible Heading 2` | `Basic Block` | `collapsible` with `level: 2` |
| `Collapsible Heading 3` | `Basic Block` | `collapsible` with `level: 3` |
| `Collapsible Heading 4` | `Basic Block` | `collapsible` with `level: 4` |
| `Link` | `Inline` | `InsertLink` (provided by `linkExtension`) |
| `Image` | `Media` | `InsertImage` (provided by `imageExtension`) |
| `Table` | `Basic Block` | `InsertTable` (provided by `tableExtension`) |

The `Dispatches` column shows the editor command the item routes through. Built-in items never raise the [`itemSelect`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/slashcommandsettings#itemselect) event for their default action; the editor dispatches the command itself.

`Link`, `Image`, `Table`, and `Emoji` are contributed by their respective extensions. They appear in the popup only when the corresponding extension is also loaded.

## Configure slash command items

The [`items`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/slashcommandsettings#items) property on `slashCommandSettings` controls which items appear in the popup. By default, every built-in item is included. Override `items` to:

- **Restrict** the popup to a subset of built-ins.
- **Reorder** items — the array order is the popup order.
- **Add** custom items alongside or instead of built-ins.
- **Remove** specific groups, for example to hide all `Media` items.

```ts
import { SlashCommandSettingsModel } from '@syncfusion/ej2-angular-richtexteditor-ui';

public slashCommandSettings: SlashCommandSettingsModel = {
    items: ['Paragraph', 'Heading 1', 'Heading 2', 'Heading 3', 'BulletList', 'NumberedList']
};
```

```html
<ejs-richtexteditor-ui [extensions]="extensions" [slashCommandSettings]="slashCommandSettings"></ejs-richtexteditor-ui>
```

### Popup sizing (`popupWidth`, `popupHeight`)

The popup size can be customized through [`popupWidth`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/slashcommandsettings#popupwidth) and [`popupHeight`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/slashcommandsettings#popupheight). Both accept pixel values, numbers (treated as pixels), or CSS strings.

```ts
public slashCommandSettings: SlashCommandSettingsModel = {
    items: ['Paragraph', 'Heading 1', 'Heading 2', 'Heading 3'],
    popupWidth: 250,
    popupHeight: 300
};
```

### Filtering behavior

Items are filtered as the user types after `/`. The popup narrows to items whose `text` or `description` matches the typed query. Backspace restores the full list.

## Add custom slash command items (`ISlashCommandItem`)

Custom items extend the popup with commands the built-in set does not cover. Each custom item is described by an [`ISlashCommandItem`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/islashcommanditem):

| Property | Type | Description |
| --- | --- | --- |
| `text` | `string` | Label shown in the popup. |
| `command` | `string` | Logical name of the command. Used for grouping, identification in the `itemSelect` event, and routing. |
| `iconCss` | `string` | CSS class for the leading icon (for example, `e-icons e-link`). |
| `description` | `string` | Secondary text shown beneath the label. |
| `type` | `string` | Group used to classify the item in the popup. Built-in values are `'Inline'`, `'Basic Block'`, and `'Media'`. Custom strings are allowed. |

A custom item is any element of `items` that is not one of the built-in names listed above. Mixing built-ins and customs in the same array is supported.

```ts
public slashCommandSettings: SlashCommandSettingsModel = {
    items: [
        'Paragraph',
        'Heading 1',
        {
            text: 'Insert Date',
            command: 'insertDate',
            iconCss: 'e-icons e-date',
            description: 'Insert today\u2019s date',
            type: 'Inline'
        },
        {
            text: 'Insert Horizontal Rule',
            command: 'horizontalLine',
            iconCss: 'e-icons e-horizontal-rule',
            description: 'Insert a separator line',
            type: 'Basic Block'
        }
    ]
};
```

When a custom item is selected, the editor does not dispatch any command on its own. Your `itemSelect` handler is responsible for the action.

## Use the `itemSelect` event

The [`itemSelect`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/slashcommandsettings#itemselect) event fires when the user picks an item from the popup. It is a settings-level callback: set it inside the `slashCommandSettings` object, not as a template output. The handler receives [`SlashCommandItemSelectArgs`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/slashcommanditemselectargs) with the following properties:

| Property | Type | Description |
| --- | --- | --- |
| `isInteracted` | `boolean` | `true` when the selection was triggered by user interaction (mouse, keyboard, or touch); `false` for programmatic selection. |
| `item` | `HTMLLIElement` | The selected DOM list item. |
| `itemData` | `ISlashCommandItem` | The data of the selected item, matching the entry declared in `slashCommandSettings.items`. |
| `originalEvent` | `MouseEvent \| KeyboardEvent \| TouchEvent` | The original browser event that triggered the selection. |
| `cancel` | `boolean` | Set to `true` inside the handler to suppress the editor's default command execution. |

The event fires for every selection, including built-in items. For built-in items, the default dispatch happens after the handler returns; setting `cancel` suppresses it. For custom items there is no default dispatch, so the handler is the only place where the action runs.

Use an arrow-function class field so `this` points to the component, and use `@ViewChild` to reach the editor and chain commands on `commands()`.

```ts
import { Component, ViewChild } from '@angular/core';
import {
    RichTextEditorUIModule,
    RichTextEditorUIComponent,
    SlashCommandSettingsModel,
    SlashCommandItemSelectArgs,
    standardExtension
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui #editor [extensions]="extensions" [slashCommandSettings]="slashCommandSettings"></ejs-richtexteditor-ui>`
})
export class App {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;

    public extensions: any[] = [standardExtension];

    public slashCommandSettings: SlashCommandSettingsModel = {
        items: [
            'Paragraph',
            'Heading 1',
            {
                text: 'Inline Code',
                command: 'applyInlineCode',
                iconCss: 'e-icons e-code',
                description: 'Wrap selection in inline code',
                type: 'Inline'
            }
        ],
        itemSelect: (args: SlashCommandItemSelectArgs): void => {
            if (args.itemData.command === 'applyInlineCode') {
                // Take over the action — cancel the default execution.
                args.cancel = true;

                // Run the action through the editor's command pipeline
                // by chaining methods on the `commands()` builder.
                this.rteObj.commands().inlineCode().apply();
            }
        }
    };
}
```

Branching on `args.itemData.command` lets one handler serve many custom items. The `originalEvent` is the underlying `MouseEvent` / `KeyboardEvent` / `TouchEvent` and can be inspected when the action needs to react to the trigger source.

## Selection and lifecycle behavior

- **Caret restoration** — the popup saves the editor's selection when filtering and restores it before the item is selected, so the chosen command always applies to the position where `/` was typed.
- **Filtering** — items are filtered as the user types after `/`. The match is against the item's `text` and `description` fields.
- **Runtime changes** — `items`, `popupWidth` and `popupHeight` can be changed after creation, for example `this.rteObj.slashCommandSettings.popupHeight = '400px'`; the popup updates.
- **Destroy** — when the editor instance is destroyed, the Slash command extension removes its listeners and tears down the popup. No manual cleanup is required.
- **Default labels** — the popup's text and descriptions are taken from the editor's locale. The default English strings are listed in the *Available items* table above.

For the block formats this popup can insert, see [callout.md](callout.md), [collapsible.md](collapsible.md), [block-quote.md](block-quote.md) and [lists.md](lists.md). For the `commands()` builder used in a custom `itemSelect` handler, see [editor-methods.md](editor-methods.md).

---

## API Reference

### ISlashCommandItem

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/islashcommanditem>

Specifies the custom slash command item configuration.

#### Properties

- `command: string` — Specifies the command to execute when the slash command item is clicked.
- `description: string` — Specifies the description to be displayed for the slash command item.
- `iconCss: string` — Specifies the icon class for the slash command item.
- `text: string` — Specifies the text to be displayed in the slash command item.
- `type: string` — Specifies the type of the slash command item. Grouping is done based on this value.

---

### SlashCommandItems

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/slashcommanditems>

Lists the items available in the slash command popup.

Members:

- `Heading 1`
- `Heading 2`
- `Heading 3`
- `Heading 4`
- `Collapsible Paragraph`
- `Collapsible Heading 1`
- `Collapsible Heading 2`
- `Collapsible Heading 3`
- `Collapsible Heading 4`
- `Paragraph`
- `Blockquote`
- `Info`
- `Warning`
- `Error`
- `Success`
- `Note`
- `NumberedList`
- `BulletList`
- `Checklist`
- `Table`
- `Image`
- `Link`
- `Emoji`

---

### SlashCommandItemSelectArgs

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/slashcommanditemselectargs>

Provides detailed information about a `SlashCommandItemSelect` event.

#### Properties

- `cancel: boolean` — Specifies whether to cancel the default action.
- `isInteracted: boolean` — Returns true if the event is triggered by user interaction; otherwise false.
- `item: HTMLLIElement` — Returns the selected list item element of the slash command list.
- `itemData: ISlashCommandItem` — Returns the selected slash command item data.
- `originalEvent: MouseEvent | KeyboardEvent | TouchEvent` — Specifies the original event arguments (MouseEvent, KeyboardEvent, or TouchEvent).

---

### SlashCommandSettings

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/slashcommandsettings>

Configures the slash command settings of the RichTextEditor.

#### Properties

- `items: []` — Defines the items to be displayed in the slash command popup. Defaults to `['Paragraph', 'Emoji', 'Heading 1', 'Heading 2', 'Heading 3', 'Heading 4', 'NumberedList', 'BulletList', 'Checklist', 'Blockquote', 'Table', 'Link', 'Image', 'Collapsible Paragraph', 'Collapsible Heading 1', 'Collapsible Heading 2', 'Collapsible Heading 3', 'Collapsible Heading 4', 'Info', 'Warning', 'Error', 'Success', 'Note']`.
- `popupHeight: string | number` — Specifies the height of the slash command popup. Can be defined in pixels, numbers, or percentages. A numeric value is treated as pixels. Defaults to `'320px'`.
- `popupWidth: string | number` — Specifies the width of the slash command popup. Can be defined in pixels, numbers, or percentages. A numeric value is treated as pixels. Defaults to `'300px'`.

#### Events

- `itemSelect: EmitType<SlashCommandItemSelectArgs>` — Raised when a slash command item is selected from the slash command popup. Set `args.cancel` to `true` inside the handler to prevent the default command execution.

---

### SlashCommandSettingsModel

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/slashcommandsettingsmodel>

Interface for a class `SlashCommandSettings`.

#### Properties

- `items: []` — Defines the items to be displayed in the slash command popup.
- `popupHeight: string | number` — Specifies the height of the slash command popup.
- `popupWidth: string | number` — Specifies the width of the slash command popup.

#### Events

- `itemSelect: EmitType<SlashCommandItemSelectArgs>` — Raised when a slash command item is selected from the slash command popup. Set `args.cancel` to `true` inside the handler to prevent the default command execution.

---

### SlashCommandType

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/slashcommandtype>

Defines the type of the slash command item.

Members:

- `Inline`
- `Basic Block`
- `Media`
