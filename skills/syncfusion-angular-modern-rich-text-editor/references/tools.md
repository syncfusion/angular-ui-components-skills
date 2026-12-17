# Editor Tools: Find and Replace, Print, Source Code, Word Count, Full Screen, Resize, Import and Export

Utility features of the Angular Modern Rich Text Editor. Each tool is a separate extension (all of them are inside `standardExtension`, none are in `basicExtension`) plus, usually, a toolbar item string. Loading an extension does not add its toolbar item: add the item to `toolbarSettings.items` yourself.

## Table of Contents
- [Quick Reference](#quick-reference)
- [Find and Replace](#find-and-replace)
- [Print](#print)
- [Source Code View](#source-code-view)
- [Word and Character Count](#word-and-character-count)
- [Full-Screen Mode](#full-screen-mode)
- [Resizable Editor](#resizable-editor)
- [Import and Export](#import-and-export)
- [Combined Example](#combined-example)
- [Common Use Cases](#common-use-cases)
- [Pitfalls and Troubleshooting](#pitfalls-and-troubleshooting)

---

## Quick Reference

| Tool | Extension | Toolbar item(s) | Settings | Programmatic API (`rteObj.ui...`) | Command names (for `beforeCommandExecute`) | Default shortcut (`keyBindings` key) |
| --- | --- | --- | --- | --- | --- | --- |
| Find and replace | `findReplaceExtension` | `FindReplace` | none | none | none (use `beforeDialogOpen`, `source: 'FindReplace'`) | Ctrl+F (`find`), Ctrl+H (`replace`) |
| Print | `printExtension` | `Print` | none | `ui.print()` | `print` | none |
| Source code view | `sourceCodeExtension` | `SourceCode` | follows `valueFormat` | `ui.sourceCode.show() / hide() / toggle()` | `showSourceCode`, `hideSourceCode` | Ctrl+Shift+H (`source-code`) |
| Word / character count | `counterExtension` | none (footer status) | `counterSettings` | `ui.counter.getCharacterCount() / getWordCount()` | none | none |
| Full screen | `fullScreenExtension` | `FullScreen` | `fullScreenMode` | `ui.fullScreen.enter() / exit() / toggle()` | `enterFullScreen`, `exitFullScreen` | Ctrl+Shift+F (`full-screen`), Esc exits |
| Resize | `resizeExtension` | none (resize handle) | `resizeSettings` | none | none | none |
| Import / export | `importExportExtension` | `Import`, `Export`, `ImportWord`, `ImportHTML`, `ImportMarkdown`, `ExportWord`, `ExportPDF`, `ExportHTML`, `ExportMarkdown` | `importExportSettings` | `ui.importExport.exportPdf() / exportWord() / exportHtml() / exportMarkdown()` | `importWord`, `importHtml`, `importMarkdown`, `exportWord`, `exportPdf`, `exportHtml`, `exportMarkdown` | none |

All imports come from `@syncfusion/ej2-angular-richtexteditor-ui`, which re-exports `@syncfusion/ej2-richtexteditor-ui`. On macOS, `ctrl` in a binding maps to Cmd automatically.

In the examples, `rteObj` is the component instance: `@ViewChild('editor') public rteObj!: RichTextEditorUIComponent;`. Use it after `ngAfterViewInit` (or the `(created)` output).

Note: these tools are not methods of the command builder (`commands()`); there is no `commands().print()` or `commands().fullScreen()`. Use `rteObj.ui.*`. The command names above exist only as `args.command` values in the `(beforeCommandExecute)` / `(commandExecuted)` outputs.

`ui.sourceCode`, `ui.fullScreen`, `ui.importExport` and `ui.counter` are `undefined` when their extension is not loaded; use optional chaining. `ui.print()` instead throws an `Error` when `printExtension` is not loaded or the editor is not initialized.

---

## Find and Replace

Searches the content, highlights every match, and replaces one match or all matches.

- Extension: `findReplaceExtension`
- Toolbar item: `FindReplace`
- Open: toolbar button, Ctrl+F (find) or Ctrl+H (replace). A short single-line selection pre-fills the Find box.
- No settings object and no `ui.*` API.

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, basicExtension, findReplaceExtension, EditorExtension, ToolbarSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [extensions]="extensions" [toolbarSettings]="toolbarSettings"></ejs-richtexteditor-ui>`
})
export class App {
    public extensions: EditorExtension[] = [basicExtension, findReplaceExtension];
    public toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'FindReplace'] };
}
```

Keyboard inside the dialog:

| Action | Keys |
| --- | --- |
| Next match | Enter or Down Arrow |
| Previous match | Shift+Enter or Up Arrow |
| Close | Esc |
| Match case toggle | Alt+C |
| Whole word toggle | Alt+W |
| Find in selection toggle | Alt+L |

Behavior:
- The counter shows "1 of 5"; search wraps from the end back to the start.
- **Replace** replaces the active match and moves to the next; **Replace All** replaces every match as one undo step.
- In a read-only editor the dialog opens and search works, but Replace controls are disabled.

Change the shortcuts with the top-level `keyBindings` input:

```ts
import { RichTextEditorUIModel } from '@syncfusion/ej2-angular-richtexteditor-ui';

public keyBindings: RichTextEditorUIModel['keyBindings'] = { find: 'ctrl+shift+f', replace: 'ctrl+alt+h' };
```

```html
<ejs-richtexteditor-ui [extensions]="extensions" [keyBindings]="keyBindings"></ejs-richtexteditor-ui>
```

Caution: `ctrl+shift+f` is the default `full-screen` key and `ctrl+shift+h` the default `source-code` key. If you load those extensions, reassign or clear the conflicting action too (a duplicate binding among the formatting actions throws `Duplicate editor key binding detected`).

Prevent opening / closing: handle `(beforeDialogOpen)` / `(beforeDialogClose)` and set `args.cancel = true` when `args.source === 'FindReplace'`.

---

## Print

- Extension: `printExtension`
- Toolbar item: `Print`
- API: `rteObj.ui.print()` (works in read-only and disabled editors; must be called from a user gesture because browsers only open print windows in response to user actions)
- Command: `print` (cancel in `(beforeCommandExecute)`)
- The editor cannot tell whether the user printed or cancelled in the browser dialog.

```ts
import { Component, ViewChild } from '@angular/core';
import {
    RichTextEditorUIModule, RichTextEditorUIComponent, basicExtension, printExtension, EditorExtension,
    ToolbarSettingsModel, BeforeCommandExecuteEventArgs
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `
        <button (click)="print()">Print</button>
        <ejs-richtexteditor-ui #editor [extensions]="extensions" [toolbarSettings]="toolbarSettings"
            (beforeCommandExecute)="onBeforeCommand($event)"></ejs-richtexteditor-ui>`
})
export class App {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;

    public extensions: EditorExtension[] = [basicExtension, printExtension];
    public toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'Print'] };

    public print(): void {
        this.rteObj.ui.print();
    }

    // Block printing an empty document.
    public onBeforeCommand(args: BeforeCommandExecuteEventArgs): void {
        if (args.command === 'print' && this.rteObj.getText().trim() === '') {
            args.cancel = true;
        }
    }
}
```

---

## Source Code View

Replaces the editing area with the source of the content so users can inspect or edit it.

- Extension: `sourceCodeExtension`
- Toolbar item: `SourceCode`
- Shortcut: Ctrl+Shift+H (`source-code`), press again to return
- API: `rteObj.ui.sourceCode?.show()`, `.hide()`, `.toggle()`
- Commands: `showSourceCode`, `hideSourceCode` (value `{ source: string }`, the edited source)

Source format follows `valueFormat`:

| `valueFormat` | Source shown |
| --- | --- |
| `'json'` (default) | Formatted JSON of the document |
| `'html'` | Formatted HTML |
| `'markdown'` | Markdown (requires `markdownExtension`; without it, HTML is shown) |

Applying changes:
- When the view closes, the edited source is parsed and applied; undo reverts the whole edit in one step.
- Unsupported or unsafe content (`<script>`, `on*` attributes, `javascript:` links) is removed and the user sees a notice.
- Invalid source (for example a JSON syntax error) keeps the view open and shows the error with its location; content is unchanged.
- In a read-only editor the view opens read-only.

```ts
import { Component, ViewChild } from '@angular/core';
import {
    RichTextEditorUIModule, RichTextEditorUIComponent, basicExtension, sourceCodeExtension, EditorExtension,
    ToolbarSettingsModel, BeforeCommandExecuteEventArgs
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `
        <button (click)="toggleSource()">Toggle source</button>
        <ejs-richtexteditor-ui #editor valueFormat="html" [extensions]="extensions" [toolbarSettings]="toolbarSettings"
            (beforeCommandExecute)="onBeforeCommand($event)"></ejs-richtexteditor-ui>`
})
export class App {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;

    public extensions: EditorExtension[] = [basicExtension, sourceCodeExtension];
    public toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'SourceCode'] };

    public toggleSource(): void {
        this.rteObj.ui.sourceCode?.toggle();
    }

    // Example: reject source edits that contain an <iframe>.
    public onBeforeCommand(args: BeforeCommandExecuteEventArgs): void {
        if (args.command === 'hideSourceCode' && /<iframe/i.test(args.value.source)) {
            args.cancel = true;
        }
    }
}
```

---

## Word and Character Count

Shows a live word and character count at the bottom right of the editor.

- Extension: `counterExtension`
- No toolbar item
- API: `rteObj.ui.counter?.getCharacterCount()`, `.getWordCount()` (return `0` if unavailable)

### counterSettings (`CounterSettingsModel`)

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `characters` | `CounterUnitSettings` | `{ enable: true, limit: -1, autoTrim: true }` | Character counter |
| `words` | `CounterUnitSettings` | `{ enable: true, limit: -1, autoTrim: true }` | Word counter |

`CounterUnitSettings`:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enable` | `boolean` | `true` | Shows this count in the footer |
| `limit` | `number` | `-1` | Maximum count; negative means no limit. When set, the footer shows `count / limit` |
| `autoTrim` | `boolean` | `true` | Trims content that exceeds the limit (the source documents it for programmatically set content) |

The count turns to a warning state above 85% of the limit and to an error state above 90%. When both units are disabled, the footer is hidden but the API still returns counts.

```ts
import { Component, ViewChild } from '@angular/core';
import {
    RichTextEditorUIModule, RichTextEditorUIComponent, basicExtension, counterExtension, EditorExtension,
    CounterSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `
        <ejs-richtexteditor-ui #editor [extensions]="extensions" [counterSettings]="counterSettings"></ejs-richtexteditor-ui>
        <button (click)="submit()">Submit</button>`
})
export class App {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;

    public extensions: EditorExtension[] = [basicExtension, counterExtension];
    public counterSettings: CounterSettingsModel = {
        characters: { limit: 500, autoTrim: true },
        words: { limit: 100 }
    };

    public submit(): void {
        const chars: number = this.rteObj.ui.counter?.getCharacterCount() ?? 0;
        if (chars > 500) {
            alert('Too long');
            return;
        }
        console.log(this.rteObj.getHtml());
    }
}
```

Show only the character count: `counterSettings: CounterSettingsModel = { words: { enable: false } }`.

---

## Full-Screen Mode

Expands the editor to fill the browser window. Content, selection and undo history are kept; the page behind does not scroll while active.

- Extension: `fullScreenExtension`
- Toolbar item: `FullScreen`
- Shortcut: Ctrl+Shift+F (`full-screen`) to enter, Esc to leave
- API: `rteObj.ui.fullScreen?.enter()`, `.exit()`, `.toggle()` (enter/exit do nothing if already in that state)
- Commands: `enterFullScreen`, `exitFullScreen`

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `fullScreenMode` | `'fullView' \| 'document'` (`FullScreenMode`) | `'fullView'` | `'fullView'`: content uses the full window width. `'document'`: content shown as a centered page. Can change while in full screen |

```ts
import { Component, ViewChild } from '@angular/core';
import {
    RichTextEditorUIModule, RichTextEditorUIComponent, basicExtension, fullScreenExtension, EditorExtension,
    ToolbarSettingsModel, BeforeCommandExecuteEventArgs, RichTextEditorUIModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `
        <button (click)="expand()">Expand</button>
        <ejs-richtexteditor-ui #editor fullScreenMode="document" [extensions]="extensions"
            [toolbarSettings]="toolbarSettings" [keyBindings]="keyBindings"
            (beforeCommandExecute)="onBeforeCommand($event)"></ejs-richtexteditor-ui>`
})
export class App {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;

    public extensions: EditorExtension[] = [basicExtension, fullScreenExtension];
    public toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'FullScreen'] };
    public keyBindings: RichTextEditorUIModel['keyBindings'] = { 'full-screen': 'ctrl+shift+g' };

    public expand(): void {
        this.rteObj.ui.fullScreen?.toggle();
    }

    // Do not allow full screen on narrow screens.
    public onBeforeCommand(args: BeforeCommandExecuteEventArgs): void {
        if (args.command === 'enterFullScreen' && window.innerWidth < 600) {
            args.cancel = true;
        }
    }
}
```

The full-screen shortcut does nothing while the editor is disabled or read-only.

---

## Resizable Editor

Shows a resize handle so users can drag the editor to a new size.

- Extension: `resizeExtension`
- No toolbar item

### resizeSettings (`ResizeSettingsModel`)

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `direction` | `'vertical' \| 'horizontal' \| 'both'` (`ResizeDirection`) | `'vertical'` | Axes the user can resize |
| `minWidth` | `number \| string` | `null` | Minimum width (px number or CSS length) |
| `maxWidth` | `number \| string` | `null` | Maximum width |
| `minHeight` | `number \| string` | `null` | Minimum height |
| `maxHeight` | `number \| string` | `null` | Maximum height |

### Resize events

| Event (template output) | Args type | Fields | Notes |
| --- | --- | --- | --- |
| `(resizeStart)` | `ResizeStartEventArgs` | `element`, `width`, `height`, `cancel` | Set `cancel = true` to stop the resize |
| `(resizing)` | `ResizingEventArgs` | `element`, `width`, `height`, `originalWidth`, `originalHeight` | Fires continuously while dragging |
| `(resizeStop)` | `ResizeStopEventArgs` | `element`, `width`, `height`, `originalWidth`, `originalHeight` | After the drag ends |

`width` / `height` are the current pixel size; `original*` the size when the resize began. The same events are also raised when the user resizes an image or video in the content; check `args.element` if you only care about the editor.

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, basicExtension, resizeExtension, EditorExtension, ResizeSettingsModel,
    ResizeStopEventArgs
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `
        <ejs-richtexteditor-ui [extensions]="extensions" [resizeSettings]="resizeSettings"
            [height]="height" (resizeStop)="onResizeStop($event)"></ejs-richtexteditor-ui>`
})
export class App {
    public extensions: EditorExtension[] = [basicExtension, resizeExtension];
    public resizeSettings: ResizeSettingsModel = {
        direction: 'both', minHeight: 200, maxHeight: 800, minWidth: 400, maxWidth: '100%'
    };
    private savedHeight: string | null = localStorage.getItem('editorHeight');
    public height: number = this.savedHeight ? Number(this.savedHeight) : 300;

    public onResizeStop(args: ResizeStopEventArgs): void {
        localStorage.setItem('editorHeight', String(args.height));
    }
}
```

---

## Import and Export

- Extension: `importExportExtension`
- Toolbar items:

| Format | Import item | Export item | Server needed |
| --- | --- | --- | --- |
| Word | `ImportWord` | `ExportWord` | Yes (`serviceUrl`) |
| PDF | not supported | `ExportPDF` | Yes (`serviceUrl`) |
| HTML | `ImportHTML` (`.html`, `.htm`) | `ExportHTML` | No (browser) |
| Markdown | `ImportMarkdown` (`.md`, needs `markdownExtension`) | `ExportMarkdown` | No (browser) |
| All formats in one dropdown | `Import` | `Export` | |

Word import accepts `.doc, .docx, .rtf, .dot, .dotx, .docm, .dotm`.

Note: the user guide says imported content is "loaded"; the source inserts imported HTML/Markdown/Word content at the current selection (through `insertContent`). To replace the whole document, select all first, or load the file yourself and assign `value`.

### importExportSettings (`ImportExportSettingsModel`)

| Sub-setting | Model | Properties (default) |
| --- | --- | --- |
| `importWord` | `ImportWordSettingsModel` | `serviceUrl` (`null`) |
| `exportWord` | `ExportWordSettingsModel` | `serviceUrl` (`null`), `fileName` (`'Sample.docx'`), `stylesheets` (`null`), `inlineCss` (`null`) |
| `exportPDF` | `ExportPDFSettingsModel` | `serviceUrl` (`null`), `fileName` (`'Sample.pdf'`), `stylesheets` (`null`), `inlineCss` (`null`) |
| `exportHTML` | `ExportHTMLSettingsModel` | `fileName` (`'Sample.html'`), `stylesheets` (`null`), `inlineCss` (`null`) |
| `exportMarkdown` | `ExportMarkdownSettingsModel` | `fileName` (`'Sample.md'`) |

- `stylesheets`: CSS sources (CSS text, a local path or a CDN URL) written into the `style` attribute of each exported element, in order; later entries override earlier ones. `null` uses the built-in content styles.
- `inlineCss`: CSS text applied after all `stylesheets`.
- The file extension is appended to `fileName` if missing.
- Without a `serviceUrl`, Word import / Word and PDF export show a "not configured" message.

### Service contract (Word/PDF)

- Word import: the file is uploaded (multipart, ej2 Uploader) to `importWord.serviceUrl`. The response may be JSON `{ "html": "..." }` or `{ "content": "..." }`, or a raw HTML string.
- Word/PDF export: a `POST` with `Content-Type: application/json` and body `{ html: string, formData?: object[] }` to the `serviceUrl`; the returned file is downloaded as `fileName`.

### Events

| Event (template output) | Args | Use |
| --- | --- | --- |
| `(wordImporting)` | `FileUploadingEventArgs` (ej2 Uploader uploading args: `fileData`, `customFormData`, `currentRequest` (XMLHttpRequest), `cancel`) | Add auth headers to the Word upload, or set `cancel = true` |
| `(documentExporting)` | `ExportingEventArgs`: `name`, `exportType` (`'Word' \| 'PDF'`), `currentRequest?: { [key: string]: string }[]`, `customFormData?: { [key: string]: Object }[]` | Add request headers (`currentRequest`) and extra body data (`customFormData`) for Word/PDF export |
| `(beforeCommandExecute)` | `command` is one of `importWord`, `importHtml`, `importMarkdown`, `exportWord`, `exportPdf`, `exportHtml`, `exportMarkdown` | Cancel, or change `args.value.html` / `args.value.markdown` / `args.value.fileName` for exports |

`args.value` per command: `importWord` `{ file?: File }`; `importHtml` `{ file?: File; html?: string }`; `importMarkdown` `{ file?: File; markdown?: string }`; `exportWord` / `exportPdf` / `exportHtml` `{ html: string; fileName: string }`; `exportMarkdown` `{ markdown: string; fileName: string }`.

### Programmatic export

```ts
this.rteObj.ui.importExport?.exportPdf();
this.rteObj.ui.importExport?.exportWord();
this.rteObj.ui.importExport?.exportHtml();
this.rteObj.ui.importExport?.exportMarkdown();
```

There is no programmatic import method on `ui.importExport`; imports are user-initiated through the toolbar items (they open a file picker). To import from code, read the file yourself and assign `value` or call `this.rteObj.commands().insertContent().content(html).apply()`.

### Full example with authentication

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, basicExtension, importExportExtension, markdownExtension, EditorExtension,
    ImportExportSettingsModel, ToolbarSettingsModel, ExportingEventArgs, FileUploadingEventArgs,
    BeforeCommandExecuteEventArgs
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `
        <ejs-richtexteditor-ui [extensions]="extensions" [importExportSettings]="importExportSettings"
            [toolbarSettings]="toolbarSettings"
            (wordImporting)="onWordImporting($event)"
            (documentExporting)="onDocumentExporting($event)"
            (beforeCommandExecute)="onBeforeCommand($event)"></ejs-richtexteditor-ui>`
})
export class App {
    public extensions: EditorExtension[] = [basicExtension, importExportExtension, markdownExtension];
    public importExportSettings: ImportExportSettingsModel = {
        importWord: { serviceUrl: 'https://example.com/api/document/import' },
        exportWord: { serviceUrl: 'https://example.com/api/document/exportword', fileName: 'Report.docx' },
        exportPDF: { serviceUrl: 'https://example.com/api/document/exportpdf', fileName: 'Report.pdf' },
        exportHTML: { fileName: 'Article', inlineCss: 'body { font-family: Georgia; }' }
    };
    public toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'Import', 'Export'] };

    private getToken(): string {
        return sessionStorage.getItem('token') || '';
    }

    public onWordImporting(args: FileUploadingEventArgs): void {
        args.currentRequest.setRequestHeader('Authorization', 'Bearer ' + this.getToken());
    }

    public onDocumentExporting(args: ExportingEventArgs): void {
        args.currentRequest = [{ Authorization: 'Bearer ' + this.getToken() }];
        args.customFormData = [{ userId: 'u1' }];
    }

    public onBeforeCommand(args: BeforeCommandExecuteEventArgs): void {
        if (args.command === 'exportHtml') {
            args.value.fileName = 'Article-' + new Date().toISOString().slice(0, 10) + '.html';
        }
    }
}
```

---

## Combined Example

A "document editor" setup with all tools, using `standardExtension` (which contains every extension in this file):

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, standardExtension, EditorExtension, ToolbarSettingsModel, CounterSettingsModel,
    ResizeSettingsModel, ImportExportSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `
        <ejs-richtexteditor-ui [extensions]="extensions" [toolbarSettings]="toolbarSettings"
            [counterSettings]="counterSettings" [resizeSettings]="resizeSettings"
            [importExportSettings]="importExportSettings" fullScreenMode="document" [height]="500"></ejs-richtexteditor-ui>`
})
export class App {
    public extensions: EditorExtension[] = [standardExtension];
    public toolbarSettings: ToolbarSettingsModel = {
        items: ['Undo', 'Redo', '|', 'Bold', 'Italic', 'Underline', '|', 'Formats', 'BulletFormatList',
            'NumberFormatList', '|', 'FindReplace', 'SourceCode', 'Print', 'Import', 'Export', '|', 'FullScreen']
    };
    public counterSettings: CounterSettingsModel = { characters: { limit: 20000 } };
    public resizeSettings: ResizeSettingsModel = { direction: 'vertical', minHeight: 300, maxHeight: 1200 };
    public importExportSettings: ImportExportSettingsModel = {
        exportPDF: { serviceUrl: '/api/document/exportpdf' },
        exportWord: { serviceUrl: '/api/document/exportword' },
        importWord: { serviceUrl: '/api/document/import' }
    };
}
```

---

## Common Use Cases

- **Distraction-free writing**: `fullScreenExtension` + `fullScreenMode="document"` + a "Focus mode" button calling `rteObj.ui.fullScreen?.enter()`.
- **Tweet / SMS length limit**: `counterExtension` with `[counterSettings]="{ characters: { limit: 280 }, words: { enable: false } }"` (declare it as a class field); check `rteObj.ui.counter?.getCharacterCount()` before submit.
- **Developer power users edit raw HTML**: `sourceCodeExtension` + `valueFormat="html"` + `SourceCode` item; validate edits in `(beforeCommandExecute)` for `hideSourceCode`.
- **Export to PDF with server auth**: `exportPDF.serviceUrl` + `(documentExporting)` setting `args.currentRequest = [{ Authorization: ... }]`. For the token, inject a service with `inject()`.
- **Branded HTML export**: `exportHTML.stylesheets` / `inlineCss`, and rename via `(beforeCommandExecute)` (`exportHtml`).
- **Print only non-empty documents**: cancel `print` in `(beforeCommandExecute)` when `getText().trim() === ''`.
- **Remember editor height**: `resizeExtension` + save `args.height` in `(resizeStop)`, restore via `[height]`.
- **Keep Ctrl+F for the browser's own find**: clear it with `[keyBindings]="{ find: '' }"` (declare it as a class field).

---

## Pitfalls and Troubleshooting

| Symptom | Cause / Fix |
| --- | --- |
| Toolbar item does not appear; console warns `toolbar item "X" was ignored because the "..." extension is not loaded` | Load the matching extension (or `standardExtension`) |
| Extension loaded but no button | Extensions do not add toolbar items; add the item string to `toolbarSettings.items` |
| `ui.fullScreen` / `ui.sourceCode` / `ui.counter` / `ui.importExport` is `undefined` | Extension not loaded |
| `ui.print()` throws | `printExtension` not loaded, or editor not yet rendered (call it after `ngAfterViewInit`) |
| Word import / Word / PDF export shows "not configured" | Set the `serviceUrl` in `importExportSettings` |
| `ImportMarkdown` / `ExportMarkdown` does nothing useful | Load `markdownExtension` |
| Imported file is inserted in the middle of existing text | Imports insert at the current selection; select all or assign `value` to replace |
| Ctrl+Shift+F opens find instead of full screen (or vice versa) | Conflicting custom `keyBindings`; give each action a unique key |
| `resizeStop` fires when resizing an image | Same events are used for media resize; filter by `args.element` |
| Changing `keyBindings` at runtime is unreliable | There is no runtime handler for `keyBindings`; most shortcuts are registered when the editor renders. Set them up front (destroy and re-create the component with `@if` / `*ngIf` to change them) |
