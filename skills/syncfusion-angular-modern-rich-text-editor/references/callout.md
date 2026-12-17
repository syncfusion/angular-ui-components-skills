# Callouts

## Table of Contents
- [Overview](#overview)
- [Available types](#available-types)
- [Configuring callouts](#configuring-callouts)
- [Commands support](#commands-support)
- [API Reference](#api-reference)
  - [CalloutCommandBuilder](#calloutcommandbuilder)

---

## Overview

Callouts highlight a block of text with a status indicator. The Modern Rich Text Editor ships five callout variants — `Info`, `Success`, `Warning`, `Error`, and `Note` — each available through two public surfaces: the `Callout` split-button toolbar item (which exposes all five variants together) and the slash-command popup (which exposes each variant as its own entry). The variants cannot be wired as separate top-level toolbar buttons; the public `callout` command only fires through the `Callout` split-button child or through a slash-command selection.

## Available types

| Variant | Slash-command entry |
| --- | --- |
| Info | `Info` |
| Success | `Success` |
| Warning | `Warning` |
| Error | `Error` |
| Note | `Note` |

All five variants funnel through the same `callout` command with a `CalloutCommand` payload (`{ callout: 'info' | 'success' | 'warning' | 'error' | 'note' }`).

## Configuring callouts

Add the `Callout` split-button to expose all five variants through a single toolbar control. To surface the variants through the slash-command popup, configure [`slashCommandSettings`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/index-default#slashcommandsettings) and list the matching entries in [`slashCommandSettings.items`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/slashcommandsettings#items).

```ts
import { Component } from '@angular/core';
import { RichTextEditorUIModule, ToolbarSettingsModel, SlashCommandSettingsModel, standardExtension } from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    templateUrl: './app.component.html'
})
export class App {
    public extensions: Object[] = [standardExtension];
    public placeholder: string = 'Type / for slash commands...';
    public toolbarSettings: ToolbarSettingsModel = {
        items: [
            'Bold', 'Italic', 'Underline', '|',
            'Callout',
            '|',
            'Undo', 'Redo'
        ]
    };
    public slashCommandSettings: SlashCommandSettingsModel = {
        items: [
            'Info', 'Success', 'Warning', 'Error', 'Note'
        ]
    };
}
```

```html
<ejs-richtexteditor-ui
    [extensions]="extensions"
    [placeholder]="placeholder"
    [toolbarSettings]="toolbarSettings"
    [slashCommandSettings]="slashCommandSettings">
</ejs-richtexteditor-ui>
```

## Commands support

The `callout` command accepts a `CalloutCommand` payload (`{ callout: 'info' | 'success' | 'warning' | 'error' | 'note' }`). The following table shows how every public surface dispatches the same command with the matching variant.

| Public surface | Identifier | Dispatched command | Payload `callout` |
| --- | --- | --- | --- |
| Toolbar split-button | `Callout` (child: `CalloutInfo`) | `callout` | `'info'` |
| Toolbar split-button | `Callout` (child: `CalloutSuccess`) | `callout` | `'success'` |
| Toolbar split-button | `Callout` (child: `CalloutWarning`) | `callout` | `'warning'` |
| Toolbar split-button | `Callout` (child: `CalloutError`) | `callout` | `'error'` |
| Toolbar split-button | `Callout` (child: `CalloutNote`) | `callout` | `'note'` |
| Slash command | `Info` | `callout` | `'info'` |
| Slash command | `Success` | `callout` | `'success'` |
| Slash command | `Warning` | `callout` | `'warning'` |
| Slash command | `Error` | `callout` | `'error'` |
| Slash command | `Note` | `callout` | `'note'` |

The callout-variant children `CalloutInfo`, `CalloutSuccess`, `CalloutWarning`, `CalloutError`, and `CalloutNote` are also accepted as identifiers in the Text Quick Toolbar array — see [toolbar.md](toolbar.md).

Callouts need `calloutExtension` (part of `standardExtension`). Slash command is also an extension: if `slashCommandExtension` is not loaded, the slash-command popup is not available even when `slashCommandSettings.items` is set. See [features.md](features.md) for the full slash command setup.

For the other block formats see [block-quote.md](block-quote.md), [codeblock.md](codeblock.md), [collapsible.md](collapsible.md), and [toolbar.md](toolbar.md).

---

## API Reference

### CalloutCommandBuilder

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/calloutcommandbuilder>

Builder for the callout command. Sets the callout variant (info | warning | error | success | note) before dispatching the toggle to the headless editor.

#### Methods

- `callout(variant: 'info' | 'success' | 'warning' | 'error' | 'note'): this` — Set the callout variant. Returns `this`.
- `apply(): void` — Execute the callout command with set options. Returns `void`.
