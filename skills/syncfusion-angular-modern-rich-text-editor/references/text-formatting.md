# Text Formatting in Angular Modern Rich Text Editor

Inline (character-level) formatting for `RichTextEditorUIComponent` (`<ejs-richtexteditor-ui>`): bold/italic/underline/strikethrough, subscript/superscript, inline code, text case, font family, font size, font color, background (highlight) color, line height, clear formatting and the format painter. Every feature is an extension; a toolbar item is dropped (with a console warning) when its extension is not loaded.

## Table of Contents
- [Setup Rules That Apply to Every Feature](#setup-rules-that-apply-to-every-feature)
- [Feature Map](#feature-map)
- [Inline Formats (Bold, Italic, Underline, Strikethrough, Inline Code)](#inline-formats-bold-italic-underline-strikethrough-inline-code)
- [Subscript and Superscript](#subscript-and-superscript)
- [Uppercase and Lowercase](#uppercase-and-lowercase)
- [Font Family](#font-family)
- [Font Size](#font-size)
- [Font Color and Background Color](#font-color-and-background-color)
- [Line Height](#line-height)
- [Clear Formatting](#clear-formatting)
- [Format Painter](#format-painter)
- [Applying Formats from Code](#applying-formats-from-code)
- [Intercepting Formatting Commands](#intercepting-formatting-commands)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Common Use Cases](#common-use-cases)
- [Pitfalls and Troubleshooting](#pitfalls-and-troubleshooting)

## Setup Rules That Apply to Every Feature

- Import the component and module from `@syncfusion/ej2-angular-richtexteditor-ui`. That package re-exports everything from `@syncfusion/ej2-richtexteditor-ui`, so extensions (`basicExtension`, `fontColorExtension`...), model types and event arg types also import from it.
- Theme CSS (in `src/styles.css`):
  ```css
  @import '../node_modules/@syncfusion/ej2-tailwind3-theme/styles/richtexteditor-ui/index.css';
  ```
- With no `extensions` input (or an empty array) the editor loads `basicExtension`. As soon as you pass a non-empty `extensions` array it **replaces** the default, so always include `basicExtension` (or `standardExtension`) next to individual extensions: `[basicExtension, fontColorExtension]`.
- Features load through the `extensions` input (`[extensions]="extensions"`). There is no service provider to add.
- Loading an extension does **not** add its toolbar item. Add the item string to `toolbarSettings.items` (or `quickToolbarSettings.text`).
- Declare settings objects and extension arrays as typed class fields and bind them with property binding (`[toolbarSettings]="toolbarSettings"`).
- Settings types: use exported models where they exist (`ToolbarSettingsModel`, `FontColorModel`, `BackgroundColorModel`, `ClearFormatSettingsModel`, `FormatPainterSettingsModel`). For `fontFamily`, `fontSize`, `lineHeight` use `RichTextEditorUIModel['fontFamily']` etc. (no standalone `FontFamilyModel` export is listed in the public model index; the UG samples use the indexed type).
- Components below are standalone and use `imports: [RichTextEditorUIModule]`.

## Feature Map

| Feature | Toolbar item | Extension | In preset | Command builder |
| --- | --- | --- | --- | --- |
| Bold | `Bold` | `boldExtension` | basic | `bold()` |
| Italic | `Italic` | `italicExtension` | basic | `italic()` |
| Underline | `Underline` | `underlineExtension` | basic | `underline()` |
| Strikethrough | `Strikethrough` | `strikeThroughExtension` | basic | `strikethrough()` |
| Inline code | `InlineCode` | `inlineCodeExtension` | basic | `inlineCode()` |
| Subscript | `Subscript` | `subscriptExtension` | standard | `subscript()` |
| Superscript | `Superscript` | `superscriptExtension` | standard | `superscript()` |
| Uppercase | `UpperCase` | `toUpperCaseExtension` | standard | `uppercase()` |
| Lowercase | `LowerCase` | `toLowerCaseExtension` | standard | `lowercase()` |
| Font family | `FontName` | `fontFamilyExtension` | standard | `fontName().family(...)` |
| Font size | `FontSize` | `fontSizeExtension` | standard | `fontSize().size(...)` |
| Font color | `FontColor` | `fontColorExtension` | standard | `fontColor().color(...)` |
| Background color | `BackgroundColor` | `backgroundColorExtension` | standard | `backgroundColor().color(...)` |
| Line height | `LineHeight` | `lineHeightExtension` | standard | `lineHeight().lineHeight(...)` |
| Clear format | `ClearFormat` | `clearFormatExtension` | standard | `clearFormat()` |
| Format painter | `FormatPainter` | `formatPainterExtension` | standard | `copyFormat()`, `pasteFormat()`, `stopFormatPainter()`, `clearCopiedFormat()` |

Note the casing traps: the toolbar item is `Strikethrough` but the extension is `strikeThroughExtension`; the toolbar items are `UpperCase` / `LowerCase` but the extensions are `toUpperCaseExtension` / `toLowerCaseExtension` and the commands are `uppercase()` / `lowercase()`; the font family toolbar item is `FontName` and its command is `fontName()`.

The default toolbar (basic preset) is: `Undo, Redo, |, Bold, Italic, Underline, Strikethrough, |, Formats, Quote, |, NumberFormatList, BulletFormatList, |, Link, |, HorizontalLine, InlineCode`.

## Inline Formats (Bold, Italic, Underline, Strikethrough, Inline Code)

These are in `basicExtension`, so the default editor already has them. `InlineCode` renders the selection in a monospace font for short code fragments; use a code block for multi-line code (see `block-formatting.md`).

```ts
import { Component } from '@angular/core';
import { RichTextEditorUIModule, ToolbarSettingsModel } from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [toolbarSettings]="toolbarSettings" [value]="value"></ejs-richtexteditor-ui>`
})
export class AppComponent {
    public toolbarSettings: ToolbarSettingsModel = {
        items: ['Bold', 'Italic', 'Underline', 'Strikethrough', '|', 'InlineCode']
    };
    public value: string = '<p>Select some text and press <strong>Ctrl+B</strong>.</p>';
}
```

### Inline formats in the quick toolbar

The text quick toolbar appears next to a text selection. `quickToolbarSettings.text` defaults to `null`, which means no text quick toolbar is rendered until you set items.

```ts
import { Component } from '@angular/core';
import { RichTextEditorUIModule, RichTextEditorUIModel } from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [quickToolbarSettings]="quickToolbarSettings"></ejs-richtexteditor-ui>`
})
export class AppComponent {
    public quickToolbarSettings: RichTextEditorUIModel['quickToolbarSettings'] = {
        text: ['Bold', 'Italic', 'Underline', '|', 'Formats', 'Link']
    };
}
```

### Markdown-style auto-format

With `interactionSettings.enableAutoFormat` (default `true`), typing Markdown syntax such as `**text**` applies the format. Bind `[interactionSettings]="{ enableAutoFormat: false }"` (or a class field) to keep the characters as plain text.

## Subscript and Superscript

Load `subscriptExtension` and `superscriptExtension` (both in `standardExtension`) and add `Subscript` / `Superscript`.

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, basicExtension, subscriptExtension, superscriptExtension,
    ToolbarSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [extensions]="extensions" [toolbarSettings]="toolbarSettings" [value]="value"></ejs-richtexteditor-ui>`
})
export class AppComponent {
    public extensions = [basicExtension, subscriptExtension, superscriptExtension];
    public toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'Subscript', 'Superscript'] };
    public value: string = '<p>H2O and x2</p>';
}
```

## Uppercase and Lowercase

`UpperCase` and `LowerCase` change the characters of the selected text itself (not a CSS `text-transform` style), so the change is permanent and survives export.

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, basicExtension, toUpperCaseExtension, toLowerCaseExtension,
    ToolbarSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [extensions]="extensions" [toolbarSettings]="toolbarSettings"></ejs-richtexteditor-ui>`
})
export class AppComponent {
    public extensions = [basicExtension, toUpperCaseExtension, toLowerCaseExtension];
    public toolbarSettings: ToolbarSettingsModel = { items: ['UpperCase', 'LowerCase'] };
}
```

## Font Family

Extension: `fontFamilyExtension`. Toolbar item: `FontName`. Property: `fontFamily`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `string` | `null` | Width of the dropdown in the toolbar |
| `items` | `FontFamilyItem[]` | Default, Arial, Helvetica, Times New Roman, Courier New | Dropdown entries |

`FontFamilyItem`: `{ text: string; id?: string; command?: string; value?: string }`. `text` is shown in the dropdown, `value` is the CSS font family applied. An item with `value: 'Default'` removes the font family so the text inherits the editor font.

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, basicExtension, fontFamilyExtension, RichTextEditorUIModel,
    ToolbarSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [extensions]="extensions" [fontFamily]="fontFamily" [toolbarSettings]="toolbarSettings"></ejs-richtexteditor-ui>`
})
export class AppComponent {
    public fontFamily: RichTextEditorUIModel['fontFamily'] = {
        width: '160px',
        items: [
            { text: 'Default', value: 'Default' },
            { text: 'Segoe UI', value: 'Segoe UI' },
            { text: 'Roboto', value: 'Roboto' },
            { text: 'Georgia', value: 'Georgia' },
            { text: 'Monospace', value: 'Consolas, "Courier New", monospace' }
        ]
    };
    public extensions = [basicExtension, fontFamilyExtension];
    public toolbarSettings: ToolbarSettingsModel = { items: ['FontName', '|', 'Bold', 'Italic'] };
}
```

To use a web font, load it on the page first (for example a `<link>` to the font stylesheet in `index.html`), then add it to `items`.

## Font Size

Extension: `fontSizeExtension`. Toolbar item: `FontSize`. Property: `fontSize`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `string` | `null` | Width of the dropdown in the toolbar |
| `items` | `FontSizeItem[]` | Default, 8, 10, 12, 14, 16, 18, 24 (values in `px`) | Dropdown entries |

`FontSizeItem`: `{ text: string; id?: string; command?: string; value?: string }`. `value` must include a CSS unit (for example `'14px'`). `value: 'Default'` removes the size.

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, basicExtension, fontFamilyExtension, fontSizeExtension,
    RichTextEditorUIModel, ToolbarSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [extensions]="extensions" [fontSize]="fontSize" [toolbarSettings]="toolbarSettings"></ejs-richtexteditor-ui>`
})
export class AppComponent {
    public fontSize: RichTextEditorUIModel['fontSize'] = {
        width: '80px',
        items: [
            { text: 'Default', value: 'Default' },
            { text: '12', value: '12px' },
            { text: '16', value: '16px' },
            { text: '20', value: '20px' },
            { text: '32', value: '32px' }
        ]
    };
    public extensions = [basicExtension, fontFamilyExtension, fontSizeExtension];
    public toolbarSettings: ToolbarSettingsModel = { items: ['FontName', 'FontSize'] };
}
```

## Font Color and Background Color

Extensions: `fontColorExtension`, `backgroundColorExtension`. Toolbar items: `FontColor`, `BackgroundColor`. Properties: `fontColor` (`FontColorModel`) and `backgroundColor` (`BackgroundColorModel`). Both open a split-button color picker; clicking the main part of the button applies the current color.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `default` | `string` | `'#DC2626'` (font) / `'#FFF7C7'` (background) | Color applied by the main button |
| `mode` | `'Palette' \| 'Picker'` | `'Palette'` | Preset swatches or a full color picker |
| `columns` | `number` | `5` | Swatches per row in the palette |
| `preset` | `{ [key: string]: string[] }` | `{ Custom: [25 colors] }` | Named palettes (key = group label) |
| `modeSwitcher` | `boolean` | `false` | Shows a button to switch palette/picker |
| `showRecentColors` | `boolean` | `true` | Shows recently used colors |

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, basicExtension, fontColorExtension, backgroundColorExtension,
    FontColorModel, BackgroundColorModel, ToolbarSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [extensions]="extensions" [fontColor]="fontColor"
        [backgroundColor]="backgroundColor" [toolbarSettings]="toolbarSettings"></ejs-richtexteditor-ui>`
})
export class AppComponent {
    public fontColor: FontColorModel = {
        default: '#1D4ED8',
        columns: 4,
        modeSwitcher: true,
        preset: { Brand: ['#1D4ED8', '#0F766E', '#B45309', '#BE123C', '#111827', '#6B7280', '#FFFFFF', '#000000'] }
    };
    public backgroundColor: BackgroundColorModel = { mode: 'Picker', showRecentColors: false };
    public extensions = [basicExtension, fontColorExtension, backgroundColorExtension];
    public toolbarSettings: ToolbarSettingsModel = { items: ['Bold', '|', 'FontColor', 'BackgroundColor'] };
}
```

## Line Height

Extension: `lineHeightExtension`. Toolbar item: `LineHeight`. Property: `lineHeight`. Applies to whole paragraphs (all blocks in the selection), not to characters.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `supportAllValues` | `boolean` | `false` | Shows a line height from loaded/pasted content that is not in `items` as a `Custom: {value}` entry |
| `items` | `LineHeightItem[]` | Default, 1, 1.15, 1.5, 2, 2.5, 3 | Dropdown entries |

`LineHeightItem`: `{ text: string; id?: string; command?: string; value?: string }`. `value` is a unitless multiplier string; `'Default'` clears the line height.

Note: the source only applies the closed set `'1' | '1.15' | '1.5' | '2' | '2.5' | '3'` (and `'Default'` to clear). Any other value (for example `'1.6'` or `'24px'`) is silently ignored. You can rename these values (`text`) and choose a subset, but you cannot add new values. (The UG sample "Relaxed = 1.6" does not take effect.)

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, basicExtension, lineHeightExtension, RichTextEditorUIModel,
    ToolbarSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [extensions]="extensions" [lineHeight]="lineHeight" [toolbarSettings]="toolbarSettings"></ejs-richtexteditor-ui>`
})
export class AppComponent {
    // Only '1', '1.15', '1.5', '2', '2.5', '3' and 'Default' are applied by the editor.
    public lineHeight: RichTextEditorUIModel['lineHeight'] = {
        supportAllValues: true,
        items: [
            { text: 'Default', value: 'Default' },
            { text: 'Single', value: '1' },
            { text: 'Relaxed', value: '1.5' },
            { text: 'Double', value: '2' }
        ]
    };
    public extensions = [basicExtension, lineHeightExtension];
    public toolbarSettings: ToolbarSettingsModel = { items: ['Formats', '|', 'LineHeight'] };
}
```

## Clear Formatting

Extension: `clearFormatExtension`. Toolbar item: `ClearFormat`. Command: `clearFormat()`. Shortcut: Ctrl + Shift + R.

`clearFormatSettings` (`ClearFormatSettingsModel`) decides what is removed. It is read every time the command runs, so runtime changes apply immediately.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `clearInlineFormat` | `boolean` | `true` | Removes inline marks: bold, italic, underline, strikethrough, font family/size, font/background color |
| `clearBlockFormat` | `boolean` | `false` | Turns headings, blockquotes, alignment, indentation and lists back into plain paragraphs |
| `clearProtectedFormat` | `boolean` | `false` | Also removes marks that are normally kept, such as hyperlinks. Only effective when `clearInlineFormat` is also `true` |

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, basicExtension, clearFormatExtension, ClearFormatSettingsModel,
    ToolbarSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [extensions]="extensions" [clearFormatSettings]="clearFormatSettings"
        [toolbarSettings]="toolbarSettings"></ejs-richtexteditor-ui>`
})
export class AppComponent {
    public clearFormatSettings: ClearFormatSettingsModel = {
        clearInlineFormat: true,
        clearBlockFormat: true,     // also reset headings, quotes, lists, alignment
        clearProtectedFormat: false // keep links
    };
    public extensions = [basicExtension, clearFormatExtension];
    public toolbarSettings: ToolbarSettingsModel = { items: ['Formats', 'Bold', 'Italic', '|', 'ClearFormat'] };
}
```

Note: the `ClearFormatSettings.clearInlineFormat` doc comment in source lists "hyperlinks" among the removed marks, while `clearProtectedFormat` says hyperlinks are preserved unless it is `true`. The extension passes `ignoreClearable: clearProtectedFormat`, so treat links as kept by default.

## Format Painter

Extension: `formatPainterExtension` (in `standardExtension`). Toolbar item: `FormatPainter`.

How users use it:
1. Put the cursor in text that has the wanted formatting and click **Format Painter**.
2. Select the target text. The formatting is applied on pointer-up and the painter turns off (once mode).
3. Double-click **Format Painter** for sticky mode (apply to many selections); click it again to stop. While active, the toolbar item is pressed (`aria-pressed="true"`) and the editor shows a brush cursor.

### formatPainterSettings

`formatPainterSettings` (`FormatPainterSettingsModel`) is **read once when the editor is created**; changing it later has no effect.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `include` | `FormatPainterFilterModel` | `{}` | Narrows what is copied/applied. A missing part allows everything eligible |
| `exclude` | `FormatPainterFilterModel` | `{}` | Removes marks/blocks/attributes from copying |

`FormatPainterFilterModel`:

| Field | Type | Description |
| --- | --- | --- |
| `marks` | `string[]` | Mark names, such as `bold`, `italic`, `textStyle` |
| `blocks` | `string[]` | Block node names, such as `heading`, `blockquote`; `'*'` matches every block |
| `attributes` | `Record<string, string[]>` | Attribute keys per mark/block, such as `{ textStyle: ['color'] }` |

The `link`, `commentThread` and `trackedDeletion` marks are always excluded, whatever you configure.

### Events

| Event | Args type | Fields |
| --- | --- | --- |
| `formatPainterStateChange` | `FormatPainterStateChangeEventArgs` | `name`, `previousMode`, `mode` (`'idle' \| 'once' \| 'sticky'`), `hasCopiedFormat` |
| `formatPainted` | `FormatPaintedEventArgs` | `name`, `ranges` (`{ from, to }[]`), `marks` (`string[]`), `blockApplied`, `mode` |

`formatPainted` reports the attempt, not a committed change: a rejected or empty paste can still raise it.

Bind them as template outputs: `(formatPainterStateChange)` and `(formatPainted)`.

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, standardExtension, FormatPainterSettingsModel,
    FormatPainterStateChangeEventArgs, FormatPaintedEventArgs, ToolbarSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `
        <div>Format painter: {{ mode }}</div>
        <ejs-richtexteditor-ui
            [extensions]="extensions"
            [toolbarSettings]="toolbarSettings"
            [formatPainterSettings]="formatPainterSettings"
            (formatPainterStateChange)="onStateChange($event)"
            (formatPainted)="onPainted($event)"></ejs-richtexteditor-ui>`
})
export class AppComponent {
    public mode: string = 'idle';
    // Copy inline styles only (no block formats), and never copy font size.
    public formatPainterSettings: FormatPainterSettingsModel = {
        exclude: { blocks: ['*'], attributes: { textStyle: ['fontSize'] } }
    };
    public extensions = [standardExtension];
    public toolbarSettings: ToolbarSettingsModel = {
        items: ['Bold', 'Italic', 'FontColor', 'BackgroundColor', '|', 'FormatPainter', 'ClearFormat']
    };

    public onStateChange(args: FormatPainterStateChangeEventArgs): void {
        this.mode = args.mode;
    }

    public onPainted(args: FormatPaintedEventArgs): void {
        console.log('Painted marks:', args.marks, 'block applied:', args.blockApplied);
    }
}
```

### Format painter commands

| Builder | Description |
| --- | --- |
| `copyFormat(mode?)` | Copies the formatting at the cursor. `mode`: `'once'` (default), `'sticky'` or `'none'` |
| `pasteFormat()` | Applies the copied formatting to the selection |
| `stopFormatPainter()` | Turns the painter off |
| `clearCopiedFormat()` | Discards the copied formatting |

Note: `copyFormat` takes the mode as a method argument (`copyFormat('sticky')`), not as a chained setter. The `'none'` mode exists in source (copy without activating paint mode) but is not documented in the UG.

Keyboard: Alt + Shift + C copies the formatting at the cursor without turning on paint mode; Alt + Shift + V applies it to the selection. These two are fixed in the extension and are not part of `keyBindings`.

## Applying Formats from Code

Get the component with `@ViewChild` and call `commands()` on it (the component instance is the editor). Use it after `ngAfterViewInit` / `(created)`. Each builder's `apply()` returns `Promise<CommandExecutedEventArgs>` (check `status`: `'success' | 'noop' | 'cancelled' | 'aborted' | 'failed'`). Commands act on the current selection; the matching extension must be loaded.

```ts
import { Component, ViewChild } from '@angular/core';
import {
    RichTextEditorUIComponent, RichTextEditorUIModule, standardExtension, CommandExecutedEventArgs
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `
        <button (mousedown)="$event.preventDefault()" (click)="highlight()">Highlight selection</button>
        <ejs-richtexteditor-ui #editor [extensions]="extensions"></ejs-richtexteditor-ui>`
})
export class AppComponent {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;
    public extensions = [standardExtension];

    public async highlight(): Promise<void> {
        await this.rteObj.commands().bold().apply();
        await this.rteObj.commands().fontColor().color('#1D4ED8').apply();
        await this.rteObj.commands().backgroundColor().color('#FFF7C7').apply();
        const result: CommandExecutedEventArgs = await this.rteObj.commands().fontSize().size('20px').apply();
        console.log(result.command, result.status);
    }
}
```

Full list of builder calls for this area (all verified in `command-builder.ts`):

```ts
this.rteObj.commands().bold().apply();
this.rteObj.commands().italic().apply();
this.rteObj.commands().underline().apply();
this.rteObj.commands().strikethrough().apply();
this.rteObj.commands().subscript().apply();
this.rteObj.commands().superscript().apply();
this.rteObj.commands().inlineCode().apply();
this.rteObj.commands().uppercase().apply();
this.rteObj.commands().lowercase().apply();
this.rteObj.commands().fontName().family('Georgia').apply();      // 'Default' clears
this.rteObj.commands().fontSize().size('20px').apply();           // 'Default' clears
this.rteObj.commands().fontColor().color('#1D4ED8').apply();
this.rteObj.commands().backgroundColor().color('#FFF7C7').apply();
this.rteObj.commands().lineHeight().lineHeight('1.5').apply();    // 'Default' clears
this.rteObj.commands().clearFormat().apply();
this.rteObj.commands().copyFormat('sticky').apply();
this.rteObj.commands().pasteFormat().apply();
this.rteObj.commands().stopFormatPainter().apply();
this.rteObj.commands().clearCopiedFormat().apply();
```

Tip: a toolbar button outside the editor steals focus. If a command seems to do nothing, make sure the editor selection still exists (use `(mousedown)="$event.preventDefault()"` on the external button, as above).

## Intercepting Formatting Commands

`beforeCommandExecute` fires before every command (toolbar, keyboard, quick toolbar, slash, API) and can cancel it or change `value`; `commandExecuted` fires after. Command names in these events are the internal names: `bold`, `italic`, `underline`, `strikethrough`, `subscript`, `superscript`, `inlineCode`, `uppercase`, `lowercase`, `setFontFamily`, `setFontSize`, `fontColor`, `backgroundColor`, `setLineHeight`, `clearFormat`, `copyFormat`, `pasteFormat`, `stopFormatPainter`, `clearCopiedFormat`.

Note: the builder `fontName()` raises `setFontFamily`, `fontSize()` raises `setFontSize`, `lineHeight()` raises `setLineHeight`.

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, standardExtension, BeforeCommandExecuteEventArgs
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [extensions]="extensions" (beforeCommandExecute)="onBeforeCommand($event)"></ejs-richtexteditor-ui>`
})
export class AppComponent {
    public extensions = [standardExtension];
    private readonly allowedColors: string[] = ['#000000', '#1D4ED8', '#DC2626'];

    public onBeforeCommand(args: BeforeCommandExecuteEventArgs): void {
        // Block underline everywhere.
        if (args.command === 'underline') {
            args.cancel = true;
        }
        // Only allow brand colors.
        if (args.command === 'fontColor' && this.allowedColors.indexOf(args.value.color.toUpperCase()) === -1) {
            args.cancel = true;
        }
        // Cap font size at 32px.
        if (args.command === 'setFontSize' && parseInt(args.value.size, 10) > 32) {
            args.value = { size: '32px' };
        }
    }
}
```

## Keyboard Shortcuts

| `keyBindings` key | Default (Windows) | Action | Needs |
| --- | --- | --- | --- |
| `bold` | Ctrl + B | Bold | `boldExtension` |
| `italic` | Ctrl + I | Italic | `italicExtension` |
| `underline` | Ctrl + U | Underline | `underlineExtension` |
| `strikethrough` | Ctrl + Shift + S | Strikethrough | `strikeThroughExtension` |
| `inlinecode` | Ctrl + E | Inline code | `inlineCodeExtension` |
| `subscript` | Ctrl + = | Subscript | `subscriptExtension` |
| `superscript` | Ctrl + Shift + = | Superscript | `superscriptExtension` |
| `uppercase` | Ctrl + Shift + U | Uppercase | `toUpperCaseExtension` |
| `lowercase` | Ctrl + Shift + L | Lowercase | `toLowerCaseExtension` |
| `clear-format` | Ctrl + Shift + R | Clear format | `clearFormatExtension` |
| (fixed) | Alt + Shift + C / Alt + Shift + V | Copy / apply format | `formatPainterExtension` |

On macOS `ctrl` maps to Cmd. Font family, font size, colors and line height have no default shortcuts.

Rebind or remove with the top-level `keyBindings` input (`EditorKeyBindingMap`); unspecified actions keep their defaults, an empty string removes a shortcut:

```ts
// component class
public keyBindings: EditorKeyBindingMap = { strikethrough: 'ctrl+alt+s', 'clear-format': '' };
```

```html
<ejs-richtexteditor-ui [keyBindings]="keyBindings"></ejs-richtexteditor-ui>
```

Note: with `alignmentExtension` loaded, Ctrl+E would also be center-align in the headless layer; the editor routes it to inline code while `inlinecode` is bound to Ctrl+E.

## Common Use Cases

**Minimal "comment box" editor (bold, italic, link only)**

```ts
public toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'Link'] };
```

```html
<ejs-richtexteditor-ui [toolbarSettings]="toolbarSettings"></ejs-richtexteditor-ui>
```

The basic preset is enough.

**Brand-restricted typography**: offer only brand fonts and sizes, a brand color palette, and hide recent colors.

```ts
public fontFamily: RichTextEditorUIModel['fontFamily'] = {
    items: [{ text: 'Default', value: 'Default' }, { text: 'Inter', value: 'Inter, sans-serif' }]
};
public fontSize: RichTextEditorUIModel['fontSize'] = {
    items: [{ text: 'Body', value: '16px' }, { text: 'Large', value: '20px' }, { text: 'Small', value: '13px' }]
};
public fontColor: FontColorModel = {
    default: '#0F172A', columns: 3, showRecentColors: false,
    preset: { Brand: ['#0F172A', '#2563EB', '#DC2626', '#16A34A', '#F59E0B', '#FFFFFF'] }
};
public extensions = [basicExtension, fontFamilyExtension, fontSizeExtension, fontColorExtension];
```

**"Mark as important" button** that applies bold + red + yellow highlight from outside the editor: chain `bold()`, `fontColor().color('#DC2626')`, `backgroundColor().color('#FEF08A')` as in [Applying Formats from Code](#applying-formats-from-code).

**Reset pasted content to plain paragraphs**: bind `clearFormatSettings = { clearInlineFormat: true, clearBlockFormat: true, clearProtectedFormat: true }`, select all and run `this.rteObj.commands().clearFormat().apply()`.

**Format painter that copies only colors**: `formatPainterSettings = { include: { marks: ['textStyle'], attributes: { textStyle: ['color', 'backgroundColor'] } }, exclude: { blocks: ['*'] } }`. Attribute names inside `textStyle` (`color`, `fontSize`, ...) follow the headless schema; `fontSize` is confirmed by the UG sample, other attribute names were not verified in this source.

**Show the active format painter state in your own UI**: handle `(formatPainterStateChange)` and store `args.mode` in a component field (example above).

## Pitfalls and Troubleshooting

| Symptom | Cause / Fix |
| --- | --- |
| Toolbar item missing, console says `toolbar item "X" was ignored because the "..." extension is not loaded` | Add the extension to `extensions` |
| Bold/italic stopped working after adding `extensions` | A non-empty `extensions` replaces the default; include `basicExtension` or `standardExtension` |
| Custom line height value does nothing | Only `1, 1.15, 1.5, 2, 2.5, 3` (and `Default`) are applied |
| `formatPainterSettings` change at runtime ignored | Read only at creation; destroy and re-create the component with `@if (show)` / `*ngIf` to apply |
| Links survive Clear Format | By design; set `clearProtectedFormat: true` (with `clearInlineFormat: true`) |
| Headings/lists survive Clear Format | `clearBlockFormat` defaults to `false` |
| Command from an external button does nothing | Editor lost its selection; prevent focus loss on the button, or check `status === 'noop'` in the returned promise |
| `StrikeThrough` / `SuperScript` / `Alignments` items from the classic editor not recognized | Modern names are `Strikethrough`, `Superscript`, `Subscript`, `Alignment` |
| Old classic-editor events or a service provider used for features | Not in this editor; use `(beforeCommandExecute)` / `(commandExecuted)` and the `extensions` input |
