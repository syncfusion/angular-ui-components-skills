# Getting Started with Angular Modern Rich Text Editor

## Table of Contents
- [Prerequisites](#prerequisites)
- [Install the Syncfusion CLI](#install-the-syncfusion-cli)
- [Create a new Angular application using the Syncfusion CLI](#create-a-new-angular-application-using-the-syncfusion-cli)
  - [Non-interactive mode](#non-interactive-mode)
  - [Interactive mode](#interactive-mode)
- [Run the project](#run-the-project)
- [Set up the Angular environment](#set-up-the-angular-environment)
- [Create an Angular application](#create-an-angular-application)
- [Add the Syncfusion Modern Rich Text Editor package](#add-the-syncfusion-modern-rich-text-editor-package)
- [Add the CSS reference](#add-the-css-reference)
- [Add the Modern Rich Text Editor component](#add-the-modern-rich-text-editor-component)
- [Basic configuration](#basic-configuration)
  - [Set Editor content (`value`)](#set-editor-content-value)
  - [Set content format (`valueFormat`)](#set-content-format-valueformat)
  - [Configure toolbar options (`toolbarSettings`)](#configure-toolbar-options-toolbarsettings)
  - [Configure image settings (`imageSettings`)](#configure-image-settings-imagesettings)
  - [Set placeholder text](#set-placeholder-text)
  - [Configure auto-save behavior](#configure-auto-save-behavior)
  - [Load features with extensions](#load-features-with-extensions)
- [Mental model: extensions + toolbar items](#mental-model-extensions--toolbar-items)
- [Full-featured starter](#full-featured-starter)
- [Imperative access with ViewChild](#imperative-access-with-viewchild)
- [Basic setup properties](#basic-setup-properties)
- [Appearance](#appearance)
- [Common use cases](#common-use-cases)
- [Migrating from the classic RichTextEditorComponent](#migrating-from-the-classic-richtexteditorcomponent)
- [Troubleshooting](#troubleshooting)
- [API Reference](#api-reference)
  - [ValueFormat](#valueformat)

---

## Prerequisites

The Syncfusion Angular Modern Rich Text Editor is a WYSIWYG editor that enables users to create, edit, and format rich text content with features like multimedia insertion, lists, and links. This section describes how to create a basic Angular Modern Rich Text Editor component and configure its core features.

- [Node.js 24+](https://nodejs.org/en) (LTS recommended).
- Syncfusion CLI.

## Install the Syncfusion CLI

Install the Syncfusion CLI globally using the following command:

```bash
npm install -g @syncfusion/syncfusion-cli
```

## Create a new Angular application using the Syncfusion CLI

You can create an Angular application using the Syncfusion CLI. The CLI provides two ways to create a project:

### Non-interactive mode

Non-interactive mode allows you to create a project directly using a single command with the required command-line arguments.

```cmd
sf new syncfusion-angular-app --framework angular --template rich-text-editor-ui
```

In this mode, the project configuration is passed directly in the command. The above command creates an Angular application configured with the Syncfusion Modern Rich Text Editor component.

### Interactive mode

Interactive mode guides you through the project creation process with step-by-step prompts.

```cmd
sf
```

When you run the `sf` command, the CLI prompts you to select the required project configuration. To create an Angular application with the Syncfusion Modern Rich Text Editor component, select the following options:

```cmd
√ Project name? ... syncfusion-angular-app
√ Choose Framework: » Angular
√ Choose Template: » Rich Text Editor UI
√ Choose Theme: » Material3
√ Choose Style Format: » CSS
√ Would you like to integrate the Syncfusion MCP Server (AI Assistant) into this project? ... no
√ Would you like to install Syncfusion Component Skills for AI-powered development? ... no
√ Install dependencies and start app now? ... no
```

The above selections generate an Angular application configured with the Syncfusion Modern Rich Text Editor component. You can choose different values for language, theme, style format, MCP setup, and skills installation based on your project requirements.

The Syncfusion CLI creates the project with a predefined template. After the project is generated, you can customize or replace the component code based on your application requirements.

## Run the project

Once the project is created, navigate to the project directory and run the following commands in your terminal.

```cmd
cd syncfusion-angular-app
npm install
ng serve
```

## Set up the Angular environment

This guide uses the Angular CLI to manage Angular applications. It requires Node `24.13.0` or higher. For more information about Angular CLI and its features, refer the [Angular CLI](https://github.com/angular/angular-cli).

> **Note:** For information about supported Angular versions and Syncfusion package compatibility, refer to the [Version Compatibility](https://ej2.syncfusion.com/angular/documentation/upgrade/version-compatibility) documentation.

You can use the [Angular CLI](https://github.com/angular/angular-cli) to set up your Angular applications. To install the Angular CLI, use the following command.

```bash
npm install -g @angular/cli
```

## Create an Angular application

Create a new Angular application using the following Angular CLI command:

```bash
ng new my-app
```

This command will prompt you for a few settings for the new project, such as which stylesheet format to use.

By default, the Angular CLI creates a CSS-based application.

Then the CLI also displays an additional prompt asking whether to enable Server-Side Rendering (SSR) and Static Site Generation (SSG).

For this setup, when prompted for the Server-side rendering (SSR) option, choose the appropriate configuration.

Any preferred option can be selected based on the development workflow or project needs.

Next, navigate to the project folder:

```bash
cd my-app
```

## Add the Syncfusion Modern Rich Text Editor package

All available Essential JS 2 packages are published in the [npmjs.com](https://www.npmjs.com/~syncfusionorg) registry. Install the Modern Rich Text Editor component with the following command:

```bash
npm install @syncfusion/ej2-angular-richtexteditor-ui
```

## Add the CSS reference

Syncfusion provides multiple themes for the Modern Rich Text Editor component. For a complete list of available themes, refer to the [themes packages](https://ej2.syncfusion.com/angular/documentation/appearance/overview#theme-packages).

To apply the [Material 3](https://www.npmjs.com/package/@syncfusion/ej2-material3-theme) theme, install the corresponding theme package by using the following command:

```bash
npm install @syncfusion/ej2-material3-theme
```

The installed theme package includes an `index.css` file that automatically imports all the required dependency styles. Import the following stylesheet into `src/styles.css`.

```css
@import '../node_modules/@syncfusion/ej2-material3-theme/styles/richtexteditor-ui/index.css';
```

## Add the Modern Rich Text Editor component

Modify the template in the `src/app/app.ts` file to render the Modern Rich Text Editor component. Add the Angular Modern Rich Text Editor by using the `<ejs-richtexteditor-ui>` selector in the `template` section of the app.ts file.

```ts
import { Component } from '@angular/core';
import { RichTextEditorUIModule } from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    selector: 'app-root',
    standalone: true,
    templateUrl: './app.component.html'
})
export class App {
}
```

```html
<ejs-richtexteditor-ui placeholder="Type something ..."></ejs-richtexteditor-ui>
```

## Basic configuration

After initializing the Modern Rich Text Editor (see above), configure the properties that define its initial content, content format, toolbar options, image handling behavior, and editing experience. These settings establish the editor's default configuration and provide a foundation for further customization based on application requirements.

```ts
import { Component } from '@angular/core';
import { RichTextEditorUIModule, ToolbarSettingsModel, ImageSettingsModel, RichTextEditorUIModel } from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    templateUrl: './app.component.html'
})
export class App {
    public value: string = '<p>Getting started with the Rich Text Editor UI.</p>';
    public valueFormat: RichTextEditorUIModel['valueFormat'] = 'html';
    public hostUrl: string = 'https://services.syncfusion.com/js/production/';
    public toolbarSettings: ToolbarSettingsModel = {
        items: ['Bold', 'Italic', 'Underline', '|', 'Formats', 'Alignment', '|', 'Link', 'Image', 'Table', '|', 'Undo', 'Redo']
    };
    public imageSettings: ImageSettingsModel = {
        allowedTypes: ['.jpg', '.jpeg', '.png', '.gif', '.bmp', '.webp'],
        maxFileSize: 30000000,
        uploadUrl: this.hostUrl + 'api/RichTextEditor/SaveFile',
        removeUrl: this.hostUrl + 'api/RichTextEditor/DeleteFile',
        imageUrl: this.hostUrl + 'RichTextEditor/'
    };
}
```

```html
<ejs-richtexteditor-ui
    [value]="value"
    [valueFormat]="valueFormat"
    [toolbarSettings]="toolbarSettings"
    [imageSettings]="imageSettings">
</ejs-richtexteditor-ui>
```

### Set Editor content (`value`)

Configure the [`value`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/index-default#value) property to load content when the editor is initialized. This is commonly used to display existing content for editing or to provide starter content.

```ts
public value: string = '<p>Getting started with the Rich Text Editor UI.</p>';
```

Bind it on the component template:

```html
<ejs-richtexteditor-ui [value]="value"></ejs-richtexteditor-ui>
```

### Set content format (`valueFormat`)

Before setting editor content, choose the appropriate [`valueFormat`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/index-default#valueformat). Use `'html'` when working with HTML strings, `'json'` for the editor's structured document model, and `'markdown'` for Markdown text.

```ts
public valueFormat: RichTextEditorUIModel['valueFormat'] = 'html';
```

**Supported values:**

* `'json'` — Uses the structured document model.
* `'html'` — Uses HTML string content.
* `'markdown'` — Uses Markdown text. Requires `markdownExtension` (also in `standardExtension`).

> **Note**: `valueFormat` is set to **`'json'`** by default. Set it to **`'html'`** when loading editor content as an HTML string.

### Configure toolbar options (`toolbarSettings`)

Configure [`toolbarSettings.items`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/toolbarsettings#items) to display only the editing tools required by your application. Keeping the toolbar focused helps simplify the editing experience and reduces unnecessary commands.

```ts
public toolbarSettings: ToolbarSettingsModel = {
    items: ['Bold', 'Italic', 'Underline', '|', 'Formats', 'Alignment', '|', 'Link', 'Image', 'Table', '|', 'Undo', 'Redo']
};
```

See [Toolbar](toolbar.md) for the complete list of available toolbar items, layout types, and the floating toolbar.

### Configure image settings (`imageSettings`)

Configure [`imageSettings`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/index-default#imagesettings) to control how images are uploaded and validated. You can specify accepted file types, file size limits, and server endpoints used for upload and removal operations.

```ts
public hostUrl: string = 'https://services.syncfusion.com/js/production/';
public imageSettings: ImageSettingsModel = {
    allowedTypes: ['.jpg', '.jpeg', '.png', '.gif', '.bmp', '.webp'],
    maxFileSize: 30000000,
    uploadUrl: this.hostUrl + 'api/RichTextEditor/SaveFile',
    removeUrl: this.hostUrl + 'api/RichTextEditor/DeleteFile',
    imageUrl: this.hostUrl + 'RichTextEditor/'
};
```

See [Image](image.md) for the full `imageSettings` matrix, remote upload endpoints, and image quick toolbar.

### Set placeholder text

Use the [`placeholder`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/index-default#placeholder) property to display instructional text when the editor is empty. This helps users understand what content is expected before they start typing.

```html
<ejs-richtexteditor-ui placeholder="Type something."></ejs-richtexteditor-ui>
```

### Configure auto-save behavior

Use `saveInterval` to control how long the editor waits after the user becomes idle before it commits the content to `value` and raises `change`. The value is in milliseconds (default `10000`). Blur flushes a pending change immediately. There is no `enableAutoSave` property.

```ts
public saveInterval: number = 1000;
```

```html
<ejs-richtexteditor-ui [saveInterval]="saveInterval"></ejs-richtexteditor-ui>
```

### Load features with extensions

Features such as the slash-command menu, tables, images and find and replace load through the `extensions` input. There is no `SlashCommandService` provider and no `slashCommandSettings.enable` property; do not add `providers` for the editor.

```ts
import { standardExtension, RichTextEditorUIModel } from '@syncfusion/ej2-angular-richtexteditor-ui';

public extensions: RichTextEditorUIModel['extensions'] = [standardExtension];
```

```html
<ejs-richtexteditor-ui [extensions]="extensions"></ejs-richtexteditor-ui>
```

See [Features](features.md) for slash commands and the other extensions.

## Mental model: extensions + toolbar items

Every feature (table, image, font color, emoji, find and replace, ...) is an **extension**. To use a feature you do two things:

1. Load its extension in `extensions` (a preset such as `standardExtension`, or individual handles such as `tableExtension`).
2. Add its item to `toolbarSettings.items` (and/or quick toolbar or slash menu). A preset does **not** change the toolbar.

If a toolbar item's extension is not loaded, the item is dropped and the console warns:
`RichTextEditorUI: toolbar item "Table" was ignored because the "table" extension is not loaded.`
`extensions` is read once when the component is created; changing it later has no effect. To apply a new list, destroy and re-create the component with `@if` / `*ngIf`.

With no options the editor loads `basicExtension` (bold, italic, underline, strikethrough, headings/paragraph formats, quote, link, numbered/bulleted lists, inline code, horizontal rule) and shows this default toolbar:

```ts
['Undo', 'Redo', '|', 'Bold', 'Italic', 'Underline', 'Strikethrough', '|', 'Formats', 'Quote', '|',
 'NumberFormatList', 'BulletFormatList', '|', 'Link', '|', 'HorizontalLine', 'InlineCode']
```

There is no `Inject` provider list and no `services` list in the modern editor. The Angular package re-exports everything from `@syncfusion/ej2-richtexteditor-ui`, so import every name (extensions, settings models, event-arg types) from `@syncfusion/ej2-angular-richtexteditor-ui`.

## Full-featured starter

A typical "everything" editor: `standardExtension`, a rich toolbar, HTML value, uploads, sizing.

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, standardExtension, ToolbarSettingsModel, ImageSettingsModel,
    ChangeEventArgs, RichTextEditorUIModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `
        <ejs-richtexteditor-ui
            [extensions]="extensions"
            [toolbarSettings]="toolbarSettings"
            [imageSettings]="imageSettings"
            valueFormat="html"
            [(value)]="value"
            placeholder="Type something..."
            height="500"
            [saveInterval]="1000"
            (change)="onChange($event)">
        </ejs-richtexteditor-ui>`
})
export class App {
    public extensions: RichTextEditorUIModel['extensions'] = [standardExtension];
    public toolbarSettings: ToolbarSettingsModel = {
        type: 'Auto',
        enableFloating: true,
        items: [
            'Undo', 'Redo', '|',
            'Formats', 'FontName', 'FontSize', 'LineHeight', '|',
            'Bold', 'Italic', 'Underline', 'Strikethrough', 'Subscript', 'Superscript', 'InlineCode', '|',
            'FontColor', 'BackgroundColor', 'ClearFormat', 'FormatPainter', '|',
            'Alignment', 'NumberFormatList', 'BulletFormatList', 'Checklist', 'Indent', 'Outdent', '|',
            'Link', 'Image', 'Video', 'Audio', 'Table', 'CodeBlock', 'Quote', 'Callout', 'HorizontalLine', 'EmojiPicker', '|',
            'FindReplace', 'SourceCode', 'Print', 'FullScreen'
        ]
    };
    public imageSettings: ImageSettingsModel = {
        allowedTypes: ['.png', '.jpg', '.jpeg', '.webp'],
        maxFileSize: 2000000,
        saveFormat: 'Base64'
    };
    public value: string = '<h2>Welcome</h2><p>Start writing here.</p>';

    public onChange(args: ChangeEventArgs): void {
        // args.value is in the `valueFormat` format (HTML string here).
        console.log(args.action, args.value);
    }
}
```

`standardExtension` also loads: slash command (`/` menu), markdown, paste cleanup, counter (word/character footer), resize, mention, AI Assist, import/export, print. Comments, Track Changes, Version History and Collaboration are **not** in any preset.

For a lighter bundle list only what you need:

```ts
import { basicExtension, tableExtension, imageExtension, ToolbarSettingsModel, RichTextEditorUIModel } from '@syncfusion/ej2-angular-richtexteditor-ui';

public extensions: RichTextEditorUIModel['extensions'] = [basicExtension, tableExtension, imageExtension];
public toolbarSettings: ToolbarSettingsModel = {
    items: ['Undo', 'Redo', '|', 'Bold', 'Italic', 'Underline', '|', 'Formats', '|', 'Link', 'Image', 'Table']
};
```

## Imperative access with ViewChild

The component instance is the editor. Use `@ViewChild` and call methods after `ngAfterViewInit` (or from the `(created)` event).

```ts
import { Component, ViewChild } from '@angular/core';
import { RichTextEditorUIModule, RichTextEditorUIComponent } from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `
        <button (click)="makeBold()">Bold</button>
        <button (click)="insertSignature()">Signature</button>
        <button (click)="logHtml()">Log HTML</button>
        <ejs-richtexteditor-ui #editor></ejs-richtexteditor-ui>`
})
export class App {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;

    public makeBold(): void {
        this.rteObj.commands().bold().apply();
    }
    public insertSignature(): void {
        this.rteObj.commands().insertContent().content('<p>Best regards,<br>The Support Team</p>').apply();
    }
    public logHtml(): void {
        console.log(this.rteObj.getHtml());
    }
}
```

- `commands()` returns a builder; every chain ends with `.apply()`, which returns a `Promise<CommandExecutedEventArgs>`.
- Value getters: `getHtml()`, `getText()`, `getMarkdown()` (needs `markdownExtension`), `getDocument()`.
- Focus: `focusIn()`, `focusOut()`. UI actions: `this.rteObj.ui.print()`, `ui.fullScreen?.enter()`, `ui.sourceCode?.show()`, `ui.counter?.getWordCount()` (each getter is `undefined` when its extension is not loaded).

## Basic setup properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `string \| number` | `'100%'` | Editor width; number = pixels, or any CSS unit |
| `height` | `string \| number` | `'auto'` | Editor height; `'auto'` grows with content |
| `enabled` | `boolean` | `true` | `false` disables input and all toolbar items |
| `readOnly` | `boolean` | `false` | Content can be read/selected but not changed; content-changing toolbar items are disabled |
| `placeholder` | `string` | `''` | Hint text shown while the editor is empty (always-on core feature) |
| `cssClass` | `string` | `''` | Space-separated classes added to the root element |
| `htmlAttributes` | `{ [key: string]: string }` | `{}` | Attributes set on the root element (`title`, `aria-label`, `name`, ...) |
| `enableRtl` | `boolean` | `false` | Right-to-left layout, toolbar and content |
| `locale` | `string` | `'en-US'` | Culture for UI strings |
| `value` | `string \| EditorDocument` | `undefined` | Content in the format named by `valueFormat`; supports two-way binding `[(value)]` |
| `valueFormat` | `'html' \| 'json' \| 'markdown'` | `'json'` | Format of `value` and `change` args; `'markdown'` needs `markdownExtension` |
| `saveInterval` | `number` | `10000` | ms after the last edit before `change` fires (blur flushes immediately) |
| `undoRedoSteps` | `number` | `30` | Undo history depth (always-on core) |
| `undoRedoTimer` | `number` | `300` | ms window that groups adjacent edits into one undo step |
| `enablePersistence` | `boolean` | `false` | Persist editor state in local storage across reloads |
| `enableFormSupport` | `boolean` | `false` | Renders a hidden `<textarea>` that carries the value in HTML form submit; enables `reset()` |
| `extensions` | `EditorExtension[]` | `[]` (loads `basicExtension`) | Features to load; read once at creation |

### Size

```html
<ejs-richtexteditor-ui width="800px" [height]="400"></ejs-richtexteditor-ui>
```

### Disabled and read-only

```ts
public locked: boolean = true;
```

```html
<button (click)="locked = !locked">{{ locked ? 'Edit' : 'Lock' }}</button>
<ejs-richtexteditor-ui [readOnly]="locked" valueFormat="html" value="<p>This content cannot be edited while locked.</p>"></ejs-richtexteditor-ui>
<ejs-richtexteditor-ui [enabled]="false" placeholder="Disabled editor"></ejs-richtexteditor-ui>
```

In read-only mode tools that do not change content still work: source code view opens read-only, find and replace can search but not replace.

### CSS classes and HTML attributes

```ts
public htmlAttributes: RichTextEditorUIModel['htmlAttributes'] = { title: 'Article editor', name: 'article' };
```

```html
<ejs-richtexteditor-ui cssClass="e-custom-editor e-compact" [htmlAttributes]="htmlAttributes"></ejs-richtexteditor-ui>
```

```css
.e-custom-editor { border: 2px solid #4f46e5; }
```

### Placeholder and RTL

```html
<ejs-richtexteditor-ui placeholder="Start typing your release notes..."></ejs-richtexteditor-ui>
<ejs-richtexteditor-ui [enableRtl]="true" locale="ar"></ejs-richtexteditor-ui>
```

## Appearance

### Built-in themes

The editor ships with the Syncfusion themes (Tailwind 3, Fluent 2, Material 3, Bootstrap 5.3, ...). Install a theme package and import its editor stylesheet `styles/richtexteditor-ui/index.css` in `src/styles.css`, as shown in [Add the CSS reference](#add-the-css-reference). Do not import the classic `rich-text-editor/index.css` path.

Some popups (for example the emoji picker) are appended to `document.body`. Import the theme in the global `src/styles.css`, not in a component stylesheet with view encapsulation, so those popups are styled too.

### Theme Studio

Use Syncfusion Theme Studio to change theme colors and download a custom theme that includes the Modern Rich Text Editor; import its `richtexteditor-ui` stylesheet the same way.

### Custom CSS

Scope your overrides with `cssClass`. Because the editor renders its own elements, put the rules in the global `src/styles.css` (or use `::ng-deep` / `ViewEncapsulation.None`):

```html
<ejs-richtexteditor-ui cssClass="e-article-editor"></ejs-richtexteditor-ui>
```

```css
.e-article-editor { border-radius: 8px; }
```

### Tailwind CSS Preflight

Tailwind's Preflight resets list markers, heading sizes and other element styles the editor content relies on. If lists or headings render unstyled inside the editor, exclude the editor content from Preflight or restore those styles inside the editor (for example under your `cssClass`).

## Common use cases

| Need | How |
| --- | --- |
| Comment box, no toolbar | `[toolbarSettings]="{ enable: false }"` with default `basicExtension` |
| Fixed-height scrolling editor | `[height]="400"` (number = px) |
| Store HTML in a database | `valueFormat="html"`, read `args.value` in `(change)`, or `rteObj.getHtml()` on save |
| Store/round-trip Markdown | `[extensions]="[basicExtension, markdownExtension]"` (define as a class field) + `valueFormat="markdown"` |
| Faster `change` notifications | Lower `saveInterval` (e.g. `1000`) |
| Submit inside an HTML `<form>` | `[enableFormSupport]="true"`; the hidden textarea takes its `name` from `htmlAttributes.name` |
| Show word/char count | Load `counterExtension` (or `standardExtension`); configure `counterSettings` |
| Arabic/Hebrew UI | `[enableRtl]="true"` and `locale="ar"` (with translations loaded) |

## Migrating from the classic RichTextEditorComponent

### Package and component

| Classic (`@syncfusion/ej2-angular-richtexteditor`) | Modern (`@syncfusion/ej2-angular-richtexteditor-ui`) |
| --- | --- |
| `RichTextEditorComponent` / `<ejs-richtexteditor>` | `RichTextEditorUIComponent` / `<ejs-richtexteditor-ui>` |
| `providers: [ToolbarService, LinkService, ImageService, HtmlEditorService, QuickToolbarService, TableService, ...]` | `[extensions]="extensions"` with `standardExtension` or individual handles |
| Theme path `styles/rich-text-editor/index.css` | `styles/richtexteditor-ui/index.css` |

```ts
// Before
@Component({ providers: [ToolbarService, LinkService, ImageService, HtmlEditorService, QuickToolbarService, TableService], /* ... */ })

// After
public extensions: RichTextEditorUIModel['extensions'] = [standardExtension];
```

Toolbar, quick toolbar and the editing surface are built in (no `ToolbarService`, `QuickToolbarService`, `HtmlEditorService`).

### Module to extension

| Classic service | Modern extension |
| --- | --- |
| `ToolbarService`, `QuickToolbarService`, `HtmlEditorService` | Built in; nothing to load |
| `LinkService` | `linkExtension` (basic) |
| `ImageService` | `imageExtension` |
| `VideoService` / `AudioService` | `videoExtension` / `audioExtension` |
| `TableService` | `tableExtension` |
| `PasteCleanupService` | `pasteCleanupExtension` |
| `CountService` | `counterExtension` |
| `ResizeService` | `resizeExtension` |
| `EmojiPickerService` | `emojiExtension` |
| `FormatPainterService` | `formatPainterExtension` |
| `SlashMenuService` | `slashCommandExtension` |
| `ImportExportService` | `importExportExtension` |
| `MarkdownEditorService` (editorMode `'Markdown'`) | `markdownExtension` + `valueFormat: 'markdown'` |
| `FileManagerService` | Not available |
| `Mention` component | `mentionExtension` + `mentionSettings` |

### Content loading

- `value` is interpreted using `valueFormat`, whose default is **`'json'`** (an `EditorDocument`). Classic editors stored HTML, so set `valueFormat="html"` when you pass HTML strings.
- Content placed between the component tags is **not** loaded. Use `value`.
- Content is stored as a structured document: HTML elements that no loaded extension supports are not kept.

```html
<ejs-richtexteditor-ui valueFormat="html" value="<p>Sample content</p>"></ejs-richtexteditor-ui>
```

### Toolbar item names

| Classic | Modern |
| --- | --- |
| `StrikeThrough` | `Strikethrough` |
| `SuperScript` | `Superscript` |
| `SubScript` | `Subscript` |
| `CreateLink` | `Link` |
| `CreateTable` | `Table` |
| `Blockquote` | `Quote` |
| `Alignments` | `Alignment` |
| `OrderedList` | `NumberedList` |
| `UnorderedList` | `BulletList` |
| `InsertCode` | `CodeBlock` |
| `ExportPdf` | `ExportPDF` |

Unchanged names that still exist: `Undo`, `Redo`, `Bold`, `Italic`, `Underline`, `Formats`, `FontName`, `FontSize`, `FontColor`, `BackgroundColor`, `LowerCase`, `UpperCase`, `NumberFormatList`, `BulletFormatList`, `Indent`, `Outdent`, `Image`, `Video`, `Audio`, `HorizontalLine`, `ClearFormat`, `FormatPainter`, `EmojiPicker`, `SourceCode`, `FullScreen`, `Print`, `ImportWord`, `ExportWord`, `InlineCode`. Each needs its extension loaded.

### Table quick toolbar items

| Classic | Modern |
| --- | --- |
| `TableRows` | `Row` |
| `TableColumns` | `Column` |
| `TableHeader` | Header Row / Header Column switches inside the `Row` / `Column` dropdowns (also `Header` and `ColumnHeader` items) |
| `BackgroundColor` | `CellBackgroundColor` |
| `Alignments` | `Align` |
| `TableCellVerticalAlign` | `VerticalAlign` |
| `TableRemove` | `Remove` |
| `TableEditProperties` | `TableProperties` |
| `TableCellProperties` | `CellProperties` |

New items: `'Styles'`, `'MergeCells'`. Default table quick toolbar: `['Row', 'Column', '|', 'CellBackgroundColor', 'Align', 'VerticalAlign', 'Styles', '|', 'Remove']`.

Link quick toolbar items are now `'Open'`, `'Copy'`, `'Edit'`, `'Remove'` (classic `'UnLink'` becomes `'Remove'`).

### Properties

| Classic | Modern |
| --- | --- |
| `insertImageSettings` | `imageSettings` |
| `insertImageSettings.saveUrl` | `imageSettings.uploadUrl` |
| `insertImageSettings.path` | `imageSettings.imageUrl` |
| `insertVideoSettings` / `insertAudioSettings` | `videoSettings` (`videoUrl`) / `audioSettings` (`audioUrl`) |
| `slashMenuSettings` | `slashCommandSettings` |
| `emojiPickerSettings` | `emojiSettings` |
| `enableTabKey` | `interactionSettings.enableTabKeyIndent` (default `true`) |
| `showCharCount`, `maxLength` | `counterExtension` + `counterSettings.characters` `{ enable, limit, autoTrim }` (also `counterSettings.words`) |
| `importWord`, `exportWord`, `exportPdf` | `importExportExtension` + `importExportSettings.importWord` / `.exportWord` / `.exportPDF` (also `.exportHTML`, `.exportMarkdown`) |
| `enableResize` | `resizeExtension` + `resizeSettings` |
| `readonly` | `readOnly` |
| `editorMode: 'Markdown'` | `markdownExtension` + `valueFormat: 'markdown'` |
| `keyConfig` | `keyBindings` (e.g. `{ link: 'ctrl+k' }`) |
| `floatingToolbarOffset` | `toolbarSettings.floatingOffset` |
| `toolbarSettings.type` `'Expand'` / `'MultiRow'` / `'Scrollable'` | `'Expanded'` / `'MultiRow'` / `'Scrollable'`, plus `'Auto'` (default) |
| `quickToolbarSettings.showOnRightClick` | Not available |
| `iframeSettings`, `inlineMode`, `fileManagerSettings` | Not available |
| `enterKey`, `shiftEnterKey` | Not available (use `(beforeKeyAction)` to intercept Enter) |

Unchanged: `value`, `placeholder`, `width`, `height`, `enabled`, `cssClass`, `htmlAttributes`, `locale`, `enableRtl`, `enablePersistence`, `saveInterval`, `undoRedoSteps`, `undoRedoTimer`, `fontFamily`, `fontSize`, `fontColor`, `backgroundColor`, `format`, `tableSettings`, `quickToolbarSettings`, `pasteCleanupSettings`, `codeBlockSettings`.

### Events

| Classic | Modern |
| --- | --- |
| `change` | `(change)`, raised after `saveInterval` or on blur, args `value`, `action`, `affectedNodes` |
| `toolbarClick` | `toolbarSettings.itemClicked` |
| `updatedToolbarStatus` | `toolbarSettings.updatedToolbarStatus` |
| `slashMenuItemSelect` | `slashCommandSettings.itemSelect` |
| `imageSelected`, `imageUploading`, `imageUploadSuccess`, `imageUploadFailed`, `imageRemoving`, `beforeImageUpload` | `fileSelected`, `fileUploading`, `fileUploadSuccess`, `fileUploadFailed`, `fileRemoving`, `beforeFileUpload` (shared by image, video, audio) |
| `beforeImageDrop` | `beforeFileDrop` |
| `beforeDialogOpen` / `beforeDialogClose` | Same names (`dialogOpen` / `dialogClose` have no counterpart) |
| `beforeQuickToolbarOpen`, `quickToolbarOpen`, `quickToolbarClose` | Not available |
| `created`, `destroyed`, `focus`, `blur`, `beforePasteCleanup`, `afterPasteCleanup`, `resizeStart`, `resizing`, `resizeStop` | Same names |
| (new) | `selectionChanged`, `beforeKeyAction`, `wordImporting`, `documentExporting`, `beforeSidebarOpen`, `beforeSidebarClose`, `beforeAIPromptSend`, `aiResponseError`, `formatPainterStateChange`, `formatPainted` |

```ts
import { BeforeCommandExecuteEventArgs, CommandExecutedEventArgs } from '@syncfusion/ej2-angular-richtexteditor-ui';

// Before a command runs
public onBeforeCommandExecute(args: BeforeCommandExecuteEventArgs): void {
    if (args.command === 'bold' && args.source === 'keyboard') {
        args.cancel = true;
    }
}

// After a command runs
public onCommandExecuted(args: CommandExecutedEventArgs): void {
    console.log(`${args.command}: ${args.status}`);
}
```

```html
<ejs-richtexteditor-ui (beforeCommandExecute)="onBeforeCommandExecute($event)" (commandExecuted)="onCommandExecuted($event)"></ejs-richtexteditor-ui>
```

### Methods

| Classic | Modern |
| --- | --- |
| `executeCommand('bold')` | `commands().bold().apply()` |
| `executeCommand('insertHTML', html)` | `commands().insertContent().content(html).apply()` |
| `executeCommand('createLink', ...)` | `commands().link().url('https://...').text('Link').apply()` |
| `getHtml()`, `getText()` | Same |
| `focusIn()`, `focusOut()` | Same |
| `print()` | `ui.print()` (needs `printExtension`) |
| `showFullScreen()` | `ui.fullScreen?.enter()` (needs `fullScreenExtension`) |
| `showSourceCode()` | `ui.sourceCode?.show()` (needs `sourceCodeExtension`) |
| `getCharCount()` | `ui.counter?.getCharacterCount()` (needs `counterExtension`) |
| `closeDialog(type)` | `closeDialog(type)` |

### Features that work differently

- Each formatting tool, media type and tool is an extension: load the extension and add its toolbar item.
- Iframe mode, inline (toolbar-less floating) mode, the Markdown editor mode and the File Manager are not part of the modern editor. Use `valueFormat: 'markdown'` for Markdown content.

## Troubleshooting

| Problem | Cause | Fix |
| --- | --- | --- |
| Editor renders without styles | Theme not imported | Add the `@import` to `src/styles.css` |
| Cannot resolve the theme `index.css` | Wrong path or theme not installed | `npm install @syncfusion/ej2-material3-theme`; path must end in `styles/richtexteditor-ui/index.css` |
| `'ejs-richtexteditor-ui' is not a known element` | Component not imported | Add `RichTextEditorUIModule` to the standalone component `imports` |
| `ng serve` fails with a Node version error | Node too old | Install Node.js 24.13.0+ |
| A toolbar item is missing; console says "toolbar item ... was ignored" | Its extension is not loaded | Add the extension (or `standardExtension`) to `extensions` |
| HTML `value` shows as raw text / nothing | `valueFormat` defaults to `'json'` | Set `valueFormat="html"` |
| Changing `extensions` at runtime has no effect | `extensions` is read once at creation | Decide the list up front, or destroy and re-create the component with `@if` / `*ngIf` |
| Popups (emoji picker) unstyled | Theme imported in an encapsulated component stylesheet | Import the theme in the global `src/styles.css` |
| Lists/headings unstyled with Tailwind | Tailwind Preflight resets | Restore the styles inside the editor's `cssClass` |

---

## API Reference

### ValueFormat

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/valueformat>

Allowed value formats.

- `'html'`: value is an HTML string.
- `'json'`: value is an `EditorDocument` object.
- `'markdown'`: value is a Markdown string (needs `markdownExtension`).

Members:

- `html`
- `json`
- `markdown`
