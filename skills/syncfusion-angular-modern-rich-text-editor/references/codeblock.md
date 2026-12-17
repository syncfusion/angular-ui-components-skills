# Code Block

## Table of Contents
- [Overview](#overview)
- [Commands support](#commands-support)
- [Configuration example](#configuration-example)
- [Keyboard shortcut](#keyboard-shortcut)
- [Code block settings](#code-block-settings)
- [API Reference](#api-reference)
  - [CodeBlockCommandBuilder](#codeblockcommandbuilder)

---

## Overview

A code block inserts a `<pre>` element at the current selection and tags it with a language identifier for syntax highlighting. Code blocks are reached through the `CodeBlock` built-in toolbar identifier in the Modern Rich Text Editor. There is no slash-command entry for the code block; users reach it through the toolbar or through the `codeBlock` command.

## Commands support

The `codeBlock` command accepts a `CodeBlockCommand` payload (`{ language: string }`). The `language` value is the language identifier applied to the block — common values include `"javascript"`, `"typescript"`, `"html"`, `"css"`, `"python"`, and `"plaintext"`. An empty string applies a plain code block with no specific language annotation.

| Command | Payload | Toolbar item | Keyboard shortcut |
| --- | --- | --- | --- |
| `codeBlock` | `CodeBlockCommand` (`{ language: string }`) | `CodeBlock` | `Ctrl+Shift+B` (Windows) / `⌘ ⇧ B` (macOS) |

## Configuration example

Add the `CodeBlock` toolbar item next to the other block-format buttons to expose the command.

```ts
import { Component } from '@angular/core';
import { RichTextEditorUIModule, ToolbarSettingsModel, standardExtension } from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    templateUrl: './app.component.html'
})
export class App {
    public extensions: Object[] = [standardExtension];
    public placeholder: string = 'Insert code snippets...';
    public toolbarSettings: ToolbarSettingsModel = {
        items: [
            'Bold', 'Italic', 'Underline', '|',
            'Formats', 'Alignment', '|',
            'CodeBlock', 'Quote', 'HorizontalLine', '|',
            'Undo', 'Redo'
        ]
    };
}
```

```html
<ejs-richtexteditor-ui
    [extensions]="extensions"
    [placeholder]="placeholder"
    [toolbarSettings]="toolbarSettings">
</ejs-richtexteditor-ui>
```

`CodeBlock` needs `codeBlockExtension`, which is part of `standardExtension` but not `basicExtension`. Without it the toolbar item is dropped with a dev-mode warning. The `CodeBlock` item is also accepted in the Text Quick Toolbar array — see [toolbar.md](toolbar.md).

## Keyboard shortcut

| Action | Windows / Linux | macOS | Description |
| :--- | :--- | :--- | :--- |
| **Code Block** | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>B</kbd> | <kbd>⌘</kbd> + <kbd>Shift</kbd> + <kbd>B</kbd> | Converts the block into a preformatted code snippet. |

The default shortcut (`ctrl+shift+b`) can be overridden with the top-level `keyBindings` input (not `toolbarSettings.keyBindings`):

```ts
public keyBindings: { [key: string]: string } = {
    link: 'ctrl+alt+k',
    image: 'ctrl+alt+i',
    'code-block': 'ctrl+shift+c'
};
```

```html
<ejs-richtexteditor-ui [extensions]="extensions" [toolbarSettings]="toolbarSettings" [keyBindings]="keyBindings"></ejs-richtexteditor-ui>
```

Modifiers and key values are separated with a `+` symbol. Supported modifier tokens are `ctrl`, `shift`, `alt`, and `meta`. The editor updates the toolbar button tooltips and accessibility attributes to match. Shortcuts do nothing when the editor is disabled, `readOnly` is true, or the selection is outside the editor. See [toolbar.md](toolbar.md) for the full set of built-in shortcuts.

## Code block settings

`codeBlockSettings` configures the language dropdown and copy button shown on each code block header.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `defaultLanguage` | `string` | `'plaintext'` | Language applied to new code blocks without an explicit language. Existing language values are preserved. |
| `languages` | `CodeBlockLanguage[]` (`{ language, label }`) | `[]` | Dropdown options on each header. When empty, the module falls back to the exported `codeBlockList`. Unlisted language values in loaded content are preserved. |
| `languageChange` | `EmitType<CodeBlockLanguageChangeEventArgs>` | — | Raised once after a block's language changes (dropdown, API, undo/redo). Non-cancelable; cancel through `beforeCommandExecute`. |

`CodeBlockLanguageChangeEventArgs` has `language`, `previousLanguage`, `code` (plain text), `codeBlock` (the block element) and an optional `isInteracted` (`true` for a dropdown selection, `false` for API, undo/redo or initial sync). `codeBlockList` is an exported list of ready-made languages (plaintext, C, C#, C++, CSS, Diff, HTML, Java, JavaScript, PHP, Python, Ruby, SQL, TypeScript, XML).

```ts
import { Component } from '@angular/core';
import { RichTextEditorUIModule, ToolbarSettingsModel, CodeBlockSettingsModel, CodeBlockLanguageChangeEventArgs, standardExtension, codeBlockList } from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    templateUrl: './app.component.html'
})
export class App {
    public extensions: Object[] = [standardExtension];
    public toolbarSettings: ToolbarSettingsModel = { items: ['CodeBlock', 'Quote', '|', 'Undo', 'Redo'] };
    public codeBlockSettings: CodeBlockSettingsModel = {
        defaultLanguage: 'typescript',
        languages: codeBlockList,
        languageChange: (args: CodeBlockLanguageChangeEventArgs): void => {
            console.log(args.previousLanguage, '->', args.language);
        }
    };
}
```

```html
<ejs-richtexteditor-ui
    [extensions]="extensions"
    [toolbarSettings]="toolbarSettings"
    [codeBlockSettings]="codeBlockSettings">
</ejs-richtexteditor-ui>
```

The editor does not colour code itself; use `languageChange` to decorate `args.codeBlock` or to run a highlighter on a read-only preview. The `codeBlockLanguage` and `codeBlockCopy` commands back the dropdown and copy button.

For the other block formats see [block-quote.md](block-quote.md), [callout.md](callout.md), [collapsible.md](collapsible.md), and [toolbar.md](toolbar.md).

---

## API Reference

### CodeBlockCommandBuilder

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/codeblockcommandbuilder>

Builder for code block command.

#### Methods

- `language(lang: string): this` — Set the code language. Parameter `lang`: The language code to set (e.g. `'javascript'`, `'typescript'`, `'html'`, `'css'`, `'python'`, `'plaintext'`). Returns `this`.
- `apply(): void` — Execute the code block command with set options. Returns `void`.
