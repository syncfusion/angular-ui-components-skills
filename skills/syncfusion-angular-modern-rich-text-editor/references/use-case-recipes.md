# Use-Case Recipes for the Angular Modern Rich Text Editor

Complete, copy-ready standalone Angular components for the editor configurations people build most often. Each recipe lists the extensions it needs, the toolbar / slash items it uses, the full code, a short "Why this config" list and "Variations". Combine recipes freely: every feature is an extension handle plus its settings object.

## Table of Contents
- [Ground rules for every recipe](#ground-rules-for-every-recipe)
- [1. Minimal comment / chat input](#1-minimal-comment--chat-input)
- [2. Blog / CMS article editor](#2-blog--cms-article-editor)
- [3. Email composer](#3-email-composer)
- [4. Notes / knowledge-base app (Markdown, auto-save)](#4-notes--knowledge-base-app-markdown-auto-save)
- [5. Full document editor](#5-full-document-editor)
- [6. Collaborative review editor (comments, track changes, version history)](#6-collaborative-review-editor-comments-track-changes-version-history)
- [7. Real-time collaborative editor with Yjs](#7-real-time-collaborative-editor-with-yjs)
- [8. AI writing assistant editor](#8-ai-writing-assistant-editor)
- [9. Read-only viewer / edit-preview toggle](#9-read-only-viewer--edit-preview-toggle)
- [10. Form field with validation and reset](#10-form-field-with-validation-and-reset)
- [11. Custom toolbar button, custom slash item, custom command](#11-custom-toolbar-button-custom-slash-item-custom-command)
- [12. Restricted / locked-down editor](#12-restricted--locked-down-editor)
- [13. Localized RTL editor (Arabic)](#13-localized-rtl-editor-arabic)
- [14. Editor inside a modal or tab](#14-editor-inside-a-modal-or-tab)
- [15. Migrating a classic RichTextEditor screen](#15-migrating-a-classic-richtexteditor-screen)
- [Quick decision table](#quick-decision-table)

## Ground rules for every recipe

- Package: `@syncfusion/ej2-angular-richtexteditor-ui` (component `RichTextEditorUIComponent`, selector `ejs-richtexteditor-ui`, module `RichTextEditorUIModule`). It re-exports everything from `@syncfusion/ej2-richtexteditor-ui`, so extensions, model types, event argument types and `editorDefineExtension` are imported from the Angular package. Theme, once per app (in `styles.css`):
  `@import '../node_modules/@syncfusion/ej2-tailwind3-theme/styles/richtexteditor-ui/index.css';`
- Every recipe is a standalone component: `@Component({ imports: [RichTextEditorUIModule], standalone: true, selector, template })`. Get the instance with `@ViewChild('editor') public rteObj!: RichTextEditorUIComponent;` - the component instance **is** the editor (`getHtml()`, `commands()`, `ui`, ...). Use it after `ngAfterViewInit` or in `(created)`.
- Features load through `[extensions]`. Omitting `extensions` (or `[]`) loads `basicExtension` only (bold, italic, underline, strikethrough, formats/headings, quote, link, lists, inline code, horizontal rule; undo/redo is always on). When you pass `extensions`, list **everything** you need - e.g. `[basicExtension, imageExtension]`.
- `standardExtension` = basic + emoji, AI Assist, subscript, superscript, font color, background color, alignment, image, video, audio, table, clear format, lower/upper case, font family, font size, line height, code block, callout, checklist, collapsible, indent/outdent, markdown, slash command, import/export, paste cleanup, counter, resize, source code, full screen, print, find & replace, format painter, mention. **Not** included: `commentsExtension`, `trackChangesExtension`, `versionHistoryExtension`, `collaborationExtension`.
- A preset does **not** change the toolbar. The default toolbar is `Undo, Redo | Bold, Italic, Underline, Strikethrough | Formats, Quote | NumberFormatList, BulletFormatList | Link | HorizontalLine, InlineCode`. Add every other item to `toolbarSettings.items` yourself. An item whose extension is not loaded is dropped with a console warning.
- Bind settings objects as typed class fields (`public toolbarSettings: ToolbarSettingsModel = {...}`) with property binding (`[toolbarSettings]="toolbarSettings"`). Settings-level callbacks (`toolbarSettings.itemClicked`, `slashCommandSettings.itemSelect`, `commentSettings.*`, ...) live inside those objects; use arrow functions when they need `this`.
- `valueFormat` defaults to `'json'`. Set `valueFormat="html"` or `'markdown'` (markdown needs `markdownExtension`) whenever you pass or read string content through `value` / `(change)`.
- `(change)` fires after `saveInterval` ms of inactivity (default `10000`) or on blur. To read the latest content at any moment use `getHtml()`, `getText()`, `getMarkdown()` or `getDocument()` on the instance - they include edits that have not raised `change` yet.
- Imperative API: `this.rteObj.commands().bold().apply()`, `this.rteObj.ui.print()`, etc. `apply()` returns a `Promise<CommandExecutedEventArgs>`.
- Prefer an initial `value` and read content through the instance or `(change)`. `[(value)]` two-way binding works, but every assignment from your code replaces the whole document (and the caret), so do not write `value` back on every keystroke.
- Command hooks are `(beforeCommandExecute)` / `(commandExecuted)`.
- `extensions` is read once when the editor is created; it is not handled as a runtime property change. To switch feature sets, destroy and re-create the component with `@if (show) { ... }` (or `*ngIf`). Angular destroys the editor automatically; no manual `destroy()` is needed.
- Server calls use `inject(HttpClient)` (add `provideHttpClient()` in `app.config.ts`) or `fetch`.

---

## 1. Minimal comment / chat input

**Extensions:** `boldExtension`, `italicExtension`, `linkExtension`, `emojiExtension`, `mentionExtension`, `counterExtension`
**Toolbar:** hidden (`toolbarSettings.enable: false`); text quick toolbar `['Bold', 'Italic', '|', 'Link', 'EmojiPicker']` appears on selection.

```ts
import { Component, ViewChild } from '@angular/core';
import {
    RichTextEditorUIModule, RichTextEditorUIComponent, boldExtension, italicExtension, linkExtension,
    emojiExtension, mentionExtension, counterExtension, EditorExtension, BeforeKeyActionEventArgs,
    ToolbarSettingsModel, RichTextEditorUIModel, MentionSettingsModel, CounterSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-chat-input',
    template: `
        <ejs-richtexteditor-ui #editor [extensions]="extensions" valueFormat="html" [height]="120"
            placeholder="Write a message. Type @ to mention someone."
            [toolbarSettings]="toolbarSettings" [quickToolbarSettings]="quickToolbarSettings"
            [mentionSettings]="mentionSettings" [counterSettings]="counterSettings"
            (beforeKeyAction)="onBeforeKeyAction($event)"></ejs-richtexteditor-ui>
        <button type="button" (click)="send()">Send</button>`
})
export class ChatInputComponent {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;

    public extensions: EditorExtension[] = [
        boldExtension, italicExtension, linkExtension, emojiExtension, mentionExtension, counterExtension
    ];
    public toolbarSettings: ToolbarSettingsModel = { enable: false };
    public quickToolbarSettings: RichTextEditorUIModel['quickToolbarSettings'] = { text: ['Bold', 'Italic', '|', 'Link', 'EmojiPicker'] };
    public mentionSettings: MentionSettingsModel = {
        dataSource: [
            { id: 'u1', name: 'Selma Rose' },
            { id: 'u2', name: 'Maria Garcia' },
            { id: 'u3', name: 'Robert Chen' }
        ],
        fields: { text: 'name', value: 'id' }
    };
    // 500-character hard limit, word counter hidden.
    public counterSettings: CounterSettingsModel = {
        characters: { enable: true, limit: 500, autoTrim: true },
        words: { enable: false }
    };

    // Enter sends, Shift+Enter keeps the default (new line).
    public onBeforeKeyAction(args: BeforeKeyActionEventArgs): void {
        if (args.key === 'Enter' && !args.originalEvent.shiftKey) {
            args.cancel = true;
            this.send();
        }
    }

    public send(): void {
        const text: string = this.rteObj.getText().trim();
        if (!text) { return; }
        console.log('send', this.rteObj.getHtml(), text);
        this.rteObj.reset();          // restores the initial (empty) value
        this.rteObj.focusIn();
    }
}
```

**Why this config**
- Loading individual extensions (no preset) keeps headings, lists, quotes and inline code out of chat messages - their keyboard shortcuts and input rules are not even registered.
- `(beforeKeyAction)` fires for `'Enter' | 'Backspace' | 'Delete'` and is cancelable; `args.originalEvent` is the `KeyboardEvent`, so modifiers decide send vs. new line.
- `reset()` restores the value the editor was created with (empty here), so it doubles as "clear after send".
- `counterSettings.characters.limit` + `autoTrim` enforces the length limit in the editor; validate again on the server.
- `getText()` gives plain text for empty-message checks and notifications; `getHtml()` gives the message body.

**Variations**
- Ctrl/Cmd+Enter to send instead: `if (args.key === 'Enter' && (args.originalEvent.ctrlKey || args.originalEvent.metaKey))`.
- Visible mini toolbar at the bottom: `toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', 'Link', 'EmojiPicker'], position: 'Bottom' }`.
- Read mention IDs for notifications with `mentionSettings.mentionInserted`; use `mentionChar` to change the trigger.
- Note: if a mention or emoji popup is open, verify in your app that Enter selects the popup item before your send logic runs (not covered by the docs).

---

## 2. Blog / CMS article editor

**Extensions:** `standardExtension` (images, tables, code blocks, callouts, slash commands, paste cleanup are all in it).
**Toolbar:** `Formats, Bold, Italic, Underline, InlineCode, Link, NumberFormatList, BulletFormatList, Quote, CodeBlock, Callout, Image, Table, HorizontalLine`.
**Slash items:** `Paragraph, Heading 1-3, BulletList, NumberedList, Blockquote, Table, Image, Info, Warning, Note`.

```ts
import { Component, HostListener, ViewChild, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import {
    RichTextEditorUIModule, RichTextEditorUIComponent, standardExtension, EditorExtension,
    FileUploadingEventArgs, FileUploadFailedEventArgs, ChangeEventArgs, ToolbarSettingsModel,
    ImageSettingsModel, CodeBlockSettingsModel, SlashCommandSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-article-editor',
    template: `
        <ejs-richtexteditor-ui #editor [extensions]="extensions" valueFormat="html" [(value)]="html"
            [height]="600" placeholder="Start writing, or type / for blocks" [saveInterval]="1500"
            [toolbarSettings]="toolbarSettings" [imageSettings]="imageSettings"
            [codeBlockSettings]="codeBlockSettings" [slashCommandSettings]="slashCommandSettings"
            (fileUploading)="onFileUploading($event)" (fileUploadFailed)="onUploadFailed($event)"
            (change)="onChange($event)"></ejs-richtexteditor-ui>
        <button type="button" [disabled]="saving" (click)="save()">{{ label }}</button>`
})
export class ArticleEditorComponent {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;
    private http: HttpClient = inject(HttpClient);

    public articleId: string = 'a-100';
    public html: string = '<p>Loaded article body</p>';
    public label: string = 'Save';
    public saving: boolean = false;
    private dirty: boolean = false;

    public extensions: EditorExtension[] = [standardExtension];
    public toolbarSettings: ToolbarSettingsModel = {
        type: 'Expanded',
        items: [
            'Undo', 'Redo', '|', 'Formats', '|', 'Bold', 'Italic', 'Underline', 'InlineCode', '|',
            'Link', '|', 'NumberFormatList', 'BulletFormatList', '|',
            'Quote', 'CodeBlock', 'Callout', '|', 'Image', 'Table', 'HorizontalLine'
        ]
    };
    public imageSettings: ImageSettingsModel = {
        uploadUrl: '/api/images/upload',      // POST target
        removeUrl: '/api/images/remove',      // called when an uploaded image is removed/replaced
        imageUrl: '/uploads/',                // base URL used to build src from the returned file name
        allowedTypes: ['.png', '.jpg', '.jpeg', '.webp'],
        maxFileSize: 5 * 1024 * 1024,
        display: 'break'
    };
    public codeBlockSettings: CodeBlockSettingsModel = {
        defaultLanguage: 'typescript',
        languages: [
            { language: 'plaintext', label: 'Plain text' },
            { language: 'typescript', label: 'TypeScript' },
            { language: 'bash', label: 'Bash' },
            { language: 'json', label: 'JSON' }
        ]
    };
    public slashCommandSettings: SlashCommandSettingsModel = {
        items: ['Paragraph', 'Heading 1', 'Heading 2', 'Heading 3', 'BulletList', 'NumberedList',
            'Blockquote', 'Table', 'Image', 'Info', 'Warning', 'Note']
    };

    private token(): string { return sessionStorage.getItem('token') || ''; }

    public onFileUploading(args: FileUploadingEventArgs): void {
        args.currentRequest?.setRequestHeader('Authorization', 'Bearer ' + this.token());
    }

    public onUploadFailed(args: FileUploadFailedEventArgs): void {
        console.error(args.source + ' upload failed');
    }

    public onChange(_args: ChangeEventArgs): void {
        this.dirty = true;
        this.label = 'Save';
    }

    public save(): void {
        this.saving = true;
        this.label = 'Saving...';
        this.http.put('/api/articles/' + this.articleId, { html: this.rteObj.getHtml() },
            { headers: { Authorization: 'Bearer ' + this.token() } }
        ).subscribe({
            next: () => { this.dirty = false; this.label = 'Saved'; this.saving = false; },
            error: () => { this.label = 'Save failed'; this.saving = false; }
        });
    }

    // Prevent losing work.
    @HostListener('window:beforeunload', ['$event'])
    public onBeforeUnload(e: BeforeUnloadEvent): void {
        if (this.dirty) { e.preventDefault(); }
    }
}
```

**Why this config**
- `standardExtension` already loads image, table, code block, callout, slash command and paste cleanup; only the toolbar and slash lists decide what users see.
- `valueFormat="html"` is required because `value` is an HTML string (the default is `'json'`).
- With `uploadUrl` set, images are POSTed to the server; `imageUrl` + the returned file name becomes the image `src`. Without `uploadUrl`, images are kept as Blob URLs (lost on reload) - never ship that for a CMS.
- `(fileUploading)` exposes `args.currentRequest` (the `XMLHttpRequest`) for auth headers; `beforeFileUpload` can cancel. For dropped/pasted images the request may not be open yet (hence `?.`): see [editor-events.md](editor-events.md) and [file-upload.md](file-upload.md).
- Save reads `getHtml()` directly, so unsaved edits inside the `saveInterval` window are included. Sanitize HTML on the server before publishing.

**Variations**
- Store the structured document instead: `valueFormat="json"` and save `getDocument()`.
- Restrict callout variants in the toolbar: use `'CalloutInfo'`, `'CalloutWarning'`, `'CalloutNote'` instead of `'Callout'`.
- Insert a block programmatically: `this.rteObj.commands().callout().callout('warning').apply()`.

---

## 3. Email composer

**Extensions:** `basicExtension`, `fontFamilyExtension`, `fontSizeExtension`, `fontColorExtension`, `backgroundColorExtension`, `alignmentExtension`, `imageExtension`, `pasteCleanupExtension`
**Toolbar:** `FontName, FontSize, FontColor, BackgroundColor | Bold, Italic, Underline | Alignment | NumberFormatList, BulletFormatList | Link, Image | custom "insertSignature"`

```ts
import { Component, ViewChild, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import {
    RichTextEditorUIModule, RichTextEditorUIComponent, basicExtension, fontFamilyExtension, fontSizeExtension,
    fontColorExtension, backgroundColorExtension, alignmentExtension, imageExtension, pasteCleanupExtension,
    EditorExtension, ToolbarSettingsModel, ImageSettingsModel, PasteCleanupSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

const SIGNATURE_HTML: string = '<p>Best regards,<br>Alex Morgan<br>Customer Success</p>';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-email-composer',
    template: `
        <input #to placeholder="To" />
        <input #subject placeholder="Subject" />
        <ejs-richtexteditor-ui #editor [extensions]="extensions" valueFormat="html" [value]="initialValue"
            [height]="400" [toolbarSettings]="toolbarSettings" [fontFamily]="fontFamily"
            [imageSettings]="imageSettings" [pasteCleanupSettings]="pasteCleanupSettings"></ejs-richtexteditor-ui>
        <button type="button" (click)="send(to.value, subject.value)">Send</button>`
})
export class EmailComposerComponent {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;
    private http: HttpClient = inject(HttpClient);

    public extensions: EditorExtension[] = [
        basicExtension, fontFamilyExtension, fontSizeExtension, fontColorExtension, backgroundColorExtension,
        alignmentExtension, imageExtension, pasteCleanupExtension
    ];
    public initialValue: string = '<p></p>' + SIGNATURE_HTML;

    public toolbarSettings: ToolbarSettingsModel = {
        items: [
            'FontName', 'FontSize', 'FontColor', 'BackgroundColor', '|',
            'Bold', 'Italic', 'Underline', '|', 'Alignment', '|',
            'NumberFormatList', 'BulletFormatList', '|', 'Link', 'Image', '|',
            { actionId: 'insertSignature', tooltipText: 'Insert signature', text: 'Signature' }
        ],
        itemClicked: (args) => {
            if (args.item && args.item.id === 'insertSignature') {
                this.rteObj.commands().insertContent().content(SIGNATURE_HTML).apply();
            }
        }
    };
    // Email-safe font list.
    public fontFamily: { items: { text: string; value: string }[] } = {
        items: [
            { text: 'Default', value: 'Default' },
            { text: 'Arial', value: 'Arial' },
            { text: 'Georgia', value: 'Georgia' },
            { text: 'Tahoma', value: 'Tahoma' },
            { text: 'Verdana', value: 'Verdana' }
        ]
    };
    public imageSettings: ImageSettingsModel = {
        saveFormat: 'Base64',                  // embed images as data URIs (no upload server)
        allowedTypes: ['.png', '.jpg', '.jpeg', '.gif'],
        maxFileSize: 1024 * 1024
    };
    // Keep formatting from Word/Outlook but drop scripts and embeds.
    public pasteCleanupSettings: PasteCleanupSettingsModel = {
        keepFormat: true,
        deniedTags: ['script', 'iframe', 'object', 'embed']
    };

    public send(to: string, subject: string): void {
        if (!this.rteObj.getText().trim()) { return; }
        this.http.post('/api/mail/send', {
            to, subject, html: this.rteObj.getHtml(), text: this.rteObj.getText()
        }).subscribe();
    }
}
```

**Why this config**
- `insertContent().content(html).apply()` inserts HTML at the cursor; it is the API for signatures, templates and snippets.
- Custom toolbar items are objects with `actionId`; the editor uses `actionId` as the item `id` when you don't set one, so `toolbarSettings.itemClicked` matches on `args.item.id`. The arrow function keeps `this` bound to the component.
- `imageSettings.saveFormat: 'Base64'` embeds images without a server (default is `'Blob'`, which produces object URLs that are useless in an email).
- Send both `getHtml()` and `getText()` so the mail service can build a multipart (HTML + plain text) message.

**Variations**
- Inline styles for email clients: `ui.importExport.getHtmlWithInlineStyles()` exists in source but is marked `@private` and is not in the UG; treat it as unsupported and inline CSS on the server instead.
- Templates dropdown: add several custom items (`actionId: 'tplWelcome'`, `'tplFollowUp'`) and switch on `args.item.id`.
- Limit colors: `fontColor` / `backgroundColor` properties configure the color picker (see the formatting reference).
- Reply mode: set `value` to `'<p></p><blockquote>' + originalHtml + '</blockquote>'`.

---

## 4. Notes / knowledge-base app (Markdown, auto-save)

**Extensions:** `basicExtension`, `checklistExtension`, `collapsibleExtension`, `markdownExtension`, `slashCommandExtension`, `emojiExtension`
**Toolbar:** `Formats, Bold, Italic, InlineCode, Link, BulletFormatList, NumberFormatList, Checklist, Collapsible, Quote, HorizontalLine`
**Slash items:** `Paragraph, Heading 1-3, BulletList, NumberedList, Checklist, Blockquote, Collapsible Paragraph, Collapsible Heading 2, Emoji`

```ts
import { Component, HostListener, ViewChild } from '@angular/core';
import {
    RichTextEditorUIModule, RichTextEditorUIComponent, basicExtension, checklistExtension, collapsibleExtension,
    markdownExtension, slashCommandExtension, emojiExtension, EditorExtension, ChangeEventArgs,
    ToolbarSettingsModel, SlashCommandSettingsModel, RichTextEditorUIModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-notes',
    template: `
        <button type="button" (click)="openNote('note-1')">Note 1</button>
        <button type="button" (click)="openNote('note-2')">Note 2</button>
        <span>{{ savedAt }}</span>
        @if (noteId) {
            <!-- New note => the editor is destroyed and re-created (fresh initial value and undo history). -->
            <ejs-richtexteditor-ui #editor [extensions]="extensions" valueFormat="markdown" [value]="initialValue"
                [saveInterval]="1000" height="calc(100vh - 80px)" placeholder="Type / for commands"
                [toolbarSettings]="toolbarSettings" [slashCommandSettings]="slashCommandSettings"
                [listSettings]="listSettings" (change)="onChange($event)"></ejs-richtexteditor-ui>
        }`
})
export class NotesComponent {
    @ViewChild('editor') public rteObj?: RichTextEditorUIComponent;

    public noteId: string = '';
    public initialValue: string = '';
    public savedAt: string = '';

    public extensions: EditorExtension[] = [
        basicExtension, checklistExtension, collapsibleExtension, markdownExtension, slashCommandExtension, emojiExtension
    ];
    public toolbarSettings: ToolbarSettingsModel = {
        items: ['Undo', 'Redo', '|', 'Formats', 'Bold', 'Italic', 'InlineCode', 'Link', '|',
            'BulletFormatList', 'NumberFormatList', 'Checklist', '|', 'Collapsible', 'Quote', 'HorizontalLine']
    };
    public slashCommandSettings: SlashCommandSettingsModel = {
        items: ['Paragraph', 'Heading 1', 'Heading 2', 'Heading 3', 'BulletList', 'NumberedList', 'Checklist',
            'Blockquote', 'Collapsible Paragraph', 'Collapsible Heading 2', 'Emoji']
    };
    public listSettings: RichTextEditorUIModel['listSettings'] = { checklistType: 'Circle' };

    constructor() { this.noteId = 'note-1'; this.initialValue = this.load('note-1'); }

    public openNote(id: string): void {
        if (this.noteId && this.rteObj) { this.save(this.rteObj.getMarkdown()); }
        this.noteId = '';                           // destroys the current editor
        setTimeout(() => {                          // re-create it with the new note
            this.noteId = id;
            this.initialValue = this.load(id);
        });
    }

    public onChange(args: ChangeEventArgs): void {
        this.save(args.value as string);            // markdown string
    }

    private load(id: string): string {
        return localStorage.getItem('note:' + id) ?? '# Untitled\n\n';
    }

    private save(markdown: string): void {
        localStorage.setItem('note:' + this.noteId, markdown);
        this.savedAt = 'Saved ' + new Date().toLocaleTimeString();
    }

    // Flush edits still inside the saveInterval window when the tab closes.
    @HostListener('window:beforeunload')
    public flush(): void {
        if (this.noteId && this.rteObj) { localStorage.setItem('note:' + this.noteId, this.rteObj.getMarkdown()); }
    }
}
```

**Why this config**
- `valueFormat="markdown"` requires `markdownExtension`; `(change)` then delivers `args.value` as a Markdown string and `getMarkdown()` returns the same.
- `saveInterval` of `1000` makes `change` fire one second after typing stops (default is 10 s); blur flushes immediately; `beforeunload` covers the rest.
- Slash items only appear when their extension is loaded: `Checklist` needs `checklistExtension`, `Collapsible ...` needs `collapsibleExtension`, `Emoji` needs `emojiExtension`.
- Switching notes removes the editor with `@if` and re-creates it, so each note gets its own initial value and undo history.

**Variations**
- Note: Markdown has no standard syntax for collapsible blocks; confirm in your app that collapsible sections round-trip through `getMarkdown()` before relying on it. If not, store `getDocument()` JSON instead (`valueFormat="json"`), which keeps every node.
- Server sync: debounce an `HttpClient` call in `(change)` instead of (or besides) localStorage.
- Built-in persistence instead of manual code: `[enablePersistence]="true"` with a stable `id` keeps the value across reloads.
- Add tables / code blocks: append `tableExtension`, `codeBlockExtension` and their `Table` / `CodeBlock` items.

---

## 5. Full document editor

**Extensions:** `standardExtension` (covers everything below, including print, find & replace, source code, full screen, counter, import/export).
**Toolbar:** MultiRow with every major group, plus `ImportWord`, `ExportWord`, `ExportPDF`, `Print`, `FindReplace`, `SourceCode`, `FullScreen`.

```ts
import { Component, ViewChild } from '@angular/core';
import {
    RichTextEditorUIModule, RichTextEditorUIComponent, standardExtension, EditorExtension, ExportingEventArgs,
    ToolbarSettingsModel, ImageSettingsModel, ImportExportSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-document-editor',
    template: `
        <button type="button" (click)="exportPdf()">PDF</button>
        <button type="button" (click)="rteObj.ui.print()">Print</button>
        <button type="button" (click)="rteObj.ui.fullScreen?.toggle()">Full screen</button>
        <button type="button" (click)="rteObj.ui.sourceCode?.toggle()">Source</button>
        <button type="button" (click)="showCounts()">Counts</button>
        <span>{{ counts }}</span>
        <ejs-richtexteditor-ui #editor [extensions]="extensions" valueFormat="html" [height]="720"
            value="<h1>Quarterly report</h1><p>Start typing...</p>" fullScreenMode="document"
            [toolbarSettings]="toolbarSettings" [importExportSettings]="importExportSettings"
            [imageSettings]="imageSettings" (documentExporting)="onExporting($event)"></ejs-richtexteditor-ui>`
})
export class DocumentEditorComponent {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;
    public counts: string = '';

    public extensions: EditorExtension[] = [standardExtension];
    public toolbarSettings: ToolbarSettingsModel = {
        type: 'MultiRow',
        items: [
            'Undo', 'Redo', '|', 'Formats', 'FontName', 'FontSize', 'LineHeight', '|',
            'Bold', 'Italic', 'Underline', 'Strikethrough', 'Subscript', 'Superscript', 'InlineCode', '|',
            'FontColor', 'BackgroundColor', 'FormatPainter', 'ClearFormat', '|',
            'Alignment', 'Indent', 'Outdent', '|', 'NumberFormatList', 'BulletFormatList', 'Checklist', '|',
            'Link', 'Image', 'Video', 'Audio', 'Table', '|', 'CodeBlock', 'Quote', 'Callout', 'HorizontalLine', '|',
            'ImportWord', 'ExportWord', 'ExportPDF', 'Print', '|', 'FindReplace', 'SourceCode', 'FullScreen'
        ]
    };
    public importExportSettings: ImportExportSettingsModel = {
        importWord: { serviceUrl: 'https://example.com/api/document/import' },
        exportWord: { serviceUrl: 'https://example.com/api/document/exportword', fileName: 'Report.docx' },
        exportPDF: { serviceUrl: 'https://example.com/api/document/exportpdf', fileName: 'Report.pdf' }
    };
    public imageSettings: ImageSettingsModel = { uploadUrl: '/api/images/upload', imageUrl: '/uploads/' };

    public onExporting(args: ExportingEventArgs): void {
        // Word / PDF export request: add an auth header.
        args.currentRequest = [{ Authorization: 'Bearer ' + (sessionStorage.getItem('token') || '') }];
    }

    public exportPdf(): void { this.rteObj.ui.importExport?.exportPdf(); }

    public showCounts(): void {
        const counter = this.rteObj.ui.counter;
        if (counter) {
            this.counts = counter.getWordCount() + ' words, ' + counter.getCharacterCount() + ' characters';
        }
    }
}
```

**Why this config**
- `type: 'MultiRow'` wraps a long toolbar instead of hiding items in an overflow menu (`'Auto'` is the default; `'Expanded'` and `'Scrollable'` are the others).
- Word import and Word/PDF export need conversion services (`importExportSettings.*.serviceUrl`); HTML/Markdown import/export (`ImportHTML`, `ExportHTML`, `ImportMarkdown`, `ExportMarkdown`) run in the browser. Use `Import` / `Export` for a single dropdown each.
- `ui.*` getters (`importExport`, `fullScreen`, `sourceCode`, `counter`) return `undefined` when their extension isn't loaded - use `?.`. `ui.print()` throws if `printExtension` isn't loaded.
- `counterExtension` (in the standard preset) shows word/character counts in the footer automatically.
- `fullScreenMode`: `'fullView'` or `'document'`.

**Variations**
- Cancel or log Word import: `(wordImporting)` (set `args.cancel = true`); add form fields to exports with `args.customFormData`.
- Paged look: combine with `cssClass` and your own CSS for the content area.
- Smaller bundle: replace `standardExtension` with the exact list (`basicExtension, tableExtension, imageExtension, importExportExtension, printExtension, findReplaceExtension, sourceCodeExtension, fullScreenExtension, counterExtension, ...`).
- Find & replace programmatically is not exposed as a command; use the `FindReplace` toolbar item (shortcut configurable via `keyBindings`).

---

## 6. Collaborative review editor (comments, track changes, version history)

**Extensions:** `standardExtension`, `commentsExtension`, `trackChangesExtension`, `versionHistoryExtension` (the three review extensions are opt-in).
**Toolbar:** `AddComment`, `ViewComments`, `TrackChanges`, `VersionHistory`.

```ts
import { Component, ViewChild } from '@angular/core';
import {
    RichTextEditorUIModule, RichTextEditorUIComponent, standardExtension, commentsExtension, trackChangesExtension,
    versionHistoryExtension, IndexedDbCommentProvider, IndexedDbVersionHistoryStorage, EditorExtension,
    ToolbarSettingsModel, CommentSettingsModel, TrackChangesSettingsModel, VersionHistorySettingsModel,
    MentionSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

interface AppUser { id: string; name: string; color: string; role: 'author' | 'reviewer'; }

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-review-editor',
    template: `
        <button type="button" (click)="rteObj.ui.trackChanges?.acceptAllTrackedChanges()">Accept all</button>
        <button type="button" (click)="rteObj.ui.trackChanges?.rejectAllTrackedChanges()">Reject all</button>
        <button type="button" (click)="rteObj.ui.versionHistory?.createVersion({ name: 'Review round' })">Save version</button>
        <ejs-richtexteditor-ui #editor [extensions]="extensions" valueFormat="html" [height]="700"
            value="<p>Draft text to review.</p>" [toolbarSettings]="toolbarSettings"
            [commentSettings]="commentSettings" [trackChangesSettings]="trackChangesSettings"
            [versionHistorySettings]="versionHistorySettings" [mentionSettings]="mentionSettings"
            (created)="onCreated()"></ejs-richtexteditor-ui>`
})
export class ReviewEditorComponent {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;

    private documentId: string = 'doc-42';
    private user: AppUser = { id: 'u1', name: 'Selma Rose', color: '#2563EB', role: 'author' };
    private team: AppUser[] = [this.user, { id: 'u2', name: 'Maria Garcia', color: '#DC2626', role: 'reviewer' }];

    public extensions: EditorExtension[] = [
        standardExtension, commentsExtension, trackChangesExtension, versionHistoryExtension
    ];
    public toolbarSettings: ToolbarSettingsModel = {
        items: ['Undo', 'Redo', '|', 'Formats', 'Bold', 'Italic', 'Underline', '|', 'BulletFormatList',
            'NumberFormatList', 'Link', 'Table', '|', 'AddComment', 'ViewComments', 'TrackChanges', 'VersionHistory']
    };
    // One identity, passed to every review feature. These are read when the editor is created.
    public commentSettings: CommentSettingsModel = {
        user: { id: this.user.id, name: this.user.name },
        documentId: this.documentId,
        provider: new IndexedDbCommentProvider('review-app'),   // replace with a server CommentProvider in production
        canPerform: (action, actor) => action === 'create' || actor.id === this.user.id || this.user.role === 'reviewer',
        commentChange: (args) => console.log('comment', args.action, args.threadId)
    };
    public trackChangesSettings: TrackChangesSettingsModel = {
        user: { id: this.user.id, name: this.user.name, color: this.user.color },
        canResolve: () => this.user.role === 'reviewer',
        changeResolved: (args) => console.log(args.action, args.resolvedIds)
    };
    public versionHistorySettings: VersionHistorySettingsModel = {
        storage: new IndexedDbVersionHistoryStorage('review-app'),
        documentId: this.documentId,
        user: { id: this.user.id, name: this.user.name },
        autoSnapshot: { enable: true, debounceMs: 5000 },
        retention: { enable: true, maxCount: 100 },
        canPerform: (action) => action !== 'delete' || this.user.role === 'reviewer'
    };
    // Author names / avatars in comments and changes can also come from the mention data source.
    public mentionSettings: MentionSettingsModel = {
        dataSource: this.team.map((m: AppUser) => ({ id: m.id, name: m.name, color: m.color })),
        fields: { text: 'name', value: 'id', color: 'color' }
    };

    public onCreated(): void {
        // Authors start in suggesting mode.
        if (this.user.role === 'author') { this.rteObj.ui.trackChanges?.enableTrackChanges(); }
    }
}
```

**Why this config**
- Comments, track changes and version history are never part of a preset; add each extension and its toolbar item(s).
- Each feature has its own `user` (`commentSettings.user`, `trackChangesSettings.user`, `versionHistorySettings.user`); use the same stable app user ID everywhere. Comment changes are refused when `commentSettings.user` is not set.
- `commentSettings.canPerform(action, actor)` (`'create' | 'edit' | 'delete' | 'resolve' | 'reopen'`), `trackChangesSettings.canResolve(change, action)` and `versionHistorySettings.canPerform(action)` implement roles.
- Track changes starts off; users toggle it from the `TrackChanges` menu (Ctrl+Shift+Y) or you call `ui.trackChanges.enableTrackChanges()` (here in `(created)`).
- `IndexedDbCommentProvider` / `IndexedDbVersionHistoryStorage` keep data in one browser profile only. For multi-user review implement a `CommentProvider` against your server and use `RemoteVersionHistoryStorage`.
- To switch the user or document, wrap the editor in `@if` and re-create it with new settings objects.

**Variations**
- Programmatic comments: `this.rteObj.ui.comment?.addThread({ format: 'text', value: 'Please check this figure.' })` (selection is the anchor), `resolve(threadId)`, `getThreads('open')`.
- Read-only reviewers who may still comment: not covered by docs - comment changes are refused when the editor is read-only, so keep `readOnly` off and use `canPerform` / `(beforeCommandExecute)` instead.
- Changes panel: `ui.trackChanges.showChangesPanel()`; versions panel: `ui.versionHistory.showPanel()`.
- Live co-editing: add recipe 7 (`collaborationExtension`); then use `RemoteVersionHistoryStorage` (browser-only storage is rejected in collaborative mode).

---

## 7. Real-time collaborative editor with Yjs

**Extensions:** `standardExtension`, `collaborationExtension` (opt-in). Requires `npm install yjs y-websocket` (Yjs `>=13.5.38 <14`) and a y-websocket (or other provider) server.

```ts
import { Component, Input, OnDestroy, OnInit } from '@angular/core';
import {
    RichTextEditorUIModule, standardExtension, collaborationExtension, EditorExtension,
    ToolbarSettingsModel, CollaborationSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';
import * as Y from 'yjs';
import { WebsocketProvider } from 'y-websocket';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-collab-editor',
    template: `
        <!-- The editor is created only after the Yjs doc/provider exist; changing room re-creates it. -->
        @if (collaborationSettings) {
            <ejs-richtexteditor-ui [extensions]="extensions" [height]="600" [toolbarSettings]="toolbarSettings"
                [collaborationSettings]="collaborationSettings"></ejs-richtexteditor-ui>
        }`
})
export class CollabEditorComponent implements OnInit, OnDestroy {
    @Input() public room: string = 'room-1';
    @Input() public user: { id: string; name: string; color: string } = { id: 'u1', name: 'Selma Rose', color: '#2563EB' };

    public extensions: EditorExtension[] = [standardExtension, collaborationExtension];
    public toolbarSettings: ToolbarSettingsModel = {
        items: ['Undo', 'Redo', '|', 'Formats', 'Bold', 'Italic', 'Underline', '|',
            'BulletFormatList', 'NumberFormatList', 'Checklist', '|', 'Link', 'Image', 'Table']
    };
    public collaborationSettings?: CollaborationSettingsModel;

    private doc: Y.Doc | null = null;
    private provider: WebsocketProvider | null = null;

    public ngOnInit(): void { this.joinRoom(this.room); }
    public ngOnDestroy(): void { this.leaveRoom(); }

    public joinRoom(room: string): void {
        this.leaveRoom();
        // Create the Yjs doc + provider per room; the editor is created after they exist.
        const doc: Y.Doc = new Y.Doc();
        const provider: WebsocketProvider = new WebsocketProvider('wss://example.com/collab', room, doc);
        this.doc = doc;
        this.provider = provider;
        this.collaborationSettings = {
            yjs: Y,
            fragment: doc.getXmlFragment('prosemirror'),   // same name on every client
            awareness: provider.awareness,
            cursor: { user: { id: this.user.id, name: this.user.name, color: this.user.color } },
            avatarPosition: 'Right',
            maxVisibleUsers: 4,
            synced: new Promise<void>((resolve) => provider.once('sync', () => resolve()))
        };
    }

    private leaveRoom(): void {
        this.collaborationSettings = undefined;   // @if removes (destroys) the editor first
        if (this.provider) { this.provider.destroy(); this.provider = null; }
        if (this.doc) { this.doc.destroy(); this.doc = null; }
    }
}
```

**Why this config**
- `collaborationSettings` must exist when the editor is created, so the editor is created only after the Yjs doc/provider are ready (`@if`); each room gets a fresh instance (destroy the provider and doc when leaving a room).
- Do **not** pass `value` - the shared Yjs fragment is the source of truth. Persist content on the Yjs server side.
- `awareness` + `cursor.user` drive remote cursors and the collaborators bar (`avatarPosition`: `'Left' | 'Center' | 'Right'`; `maxVisibleUsers` default 3).
- Every client must load the **same extensions**, server URL, room name and `fragment` name; a client with fewer extensions becomes read-only and stops syncing.
- Undo/redo only affect the local user's edits.

**Variations**
- Shared comments: add `commentsExtension`, set `collaborationSettings.comments: true` and **don't** set `commentSettings.provider` (a provider takes precedence and disables Yjs sharing). `synced` must resolve before comments can change.
- Track changes: add `trackChangesExtension`; pending changes sync with the content, nothing else to configure.
- Version history: add `versionHistoryExtension` with `new OfflineQueueVersionHistoryStorage({ remote: new RemoteVersionHistoryStorage({ baseUrl: '/api/history' }) })` (browser-only storage fails with `operationFailed`, `operation: 'init'`).
- Two copies of Yjs in the bundle cause "fragment comes from another Yjs copy" - dedupe `yjs` in your bundler.

---

## 8. AI writing assistant editor

**Extensions:** `basicExtension`, `aiAssistExtension` (also part of `standardExtension`). Provider classes come from `@syncfusion/ej2-interactive-chat`.
**Toolbar:** `AIAssist` (chat panel in the sidebar), `AIQuickActions` (menu of one-click prompts).

```ts
import { Component, ViewChild } from '@angular/core';
import {
    RichTextEditorUIModule, RichTextEditorUIComponent, basicExtension, aiAssistExtension, EditorExtension,
    AIPromptSendEventArgs, AIResponseErrorEventArgs, BeforeCommandExecuteEventArgs,
    ToolbarSettingsModel, AIAssistSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';
import { OpenAIProvider } from '@syncfusion/ej2-interactive-chat';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-ai-editor',
    template: `
        <button type="button" (click)="fixGrammar()">Fix grammar</button>
        <ejs-richtexteditor-ui #editor [extensions]="extensions" valueFormat="html" [height]="560"
            value="<p>Draft your text here, select it and pick an AI action.</p>"
            [toolbarSettings]="toolbarSettings" [aiAssistSettings]="aiAssistSettings"
            (beforeAIPromptSend)="onPromptSend($event)" (aiResponseError)="onError($event)"
            (beforeCommandExecute)="onBeforeCommand($event)"></ejs-richtexteditor-ui>`
})
export class AiEditorComponent {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;

    public extensions: EditorExtension[] = [basicExtension, aiAssistExtension];
    public toolbarSettings: ToolbarSettingsModel = {
        items: ['AIQuickActions', 'AIAssist', '|', 'Undo', 'Redo', '|', 'Formats', 'Bold', 'Italic', '|',
            'BulletFormatList', 'NumberFormatList', 'Link']
    };
    // The URL is YOUR backend route; it adds the API key and forwards to the AI service. Never ship keys to the browser.
    public aiAssistSettings: AIAssistSettingsModel = {
        provider: new OpenAIProvider({ url: '/api/ai/chat' }),
        models: [{ id: 'gpt-4o', name: 'GPT-4o' }, { id: 'gpt-4o-mini', name: 'GPT-4o mini' }],
        selectedModel: 'gpt-4o-mini',
        promptPlaceholder: 'Ask AI to write, rewrite or summarize...',
        promptSuggestions: ['Summarize this document', 'Suggest a title', 'Fix grammar and spelling'],
        quickActions: [
            { id: 'improve', text: 'Improve writing', prompt: 'Improve the writing of the text', context: 'Selection' },
            { id: 'tone', text: 'Change tone', items: [
                { id: 'formal', text: 'Formal', prompt: 'Rewrite the text in a formal tone', context: 'Selection' },
                { id: 'friendly', text: 'Friendly', prompt: 'Rewrite the text in a friendly tone', context: 'Selection' }
            ] },
            { separator: true },
            { id: 'summary', text: 'Summarize document', prompt: 'Summarize this document', context: 'Document' }
        ],
        attachmentSettings: { enable: false }
    };

    public onPromptSend(args: AIPromptSendEventArgs): void {
        if (args.context.content.length > 20000) { args.cancel = true; }   // guard token cost
    }

    public onError(args: AIResponseErrorEventArgs): void {
        console.error('AI error', args.code, args.error);
    }

    public onBeforeCommand(args: BeforeCommandExecuteEventArgs): void {
        if (args.command === 'insertAIContent') {
            console.log('Inserting AI response, mode:', args.value.mode);   // 'Insert' | 'Replace'
        }
    }

    public fixGrammar(): void {
        this.rteObj.executeAIPrompt('Fix grammar and spelling', 'Selection');
    }
}
```

**Why this config**
- `aiAssistSettings.provider` is required; without it prompts fail. Point it at your own server route that holds the API key (backend proxy).
- Quick actions use `context`: `'Selection' | 'Document' | 'None' | 'Auto'`; `items` makes a submenu, `{ separator: true }` a divider.
- `executeAIPrompt(prompt, context?)` opens AI Chat and sends a prompt from your own UI (context defaults to `'Auto'`).
- Inserting a response is a normal command (`'insertAIContent'`) - inspect or cancel it in `(beforeCommandExecute)`; it is undoable.
- `(beforeAIPromptSend)` (cancelable; `prompt`, `context`, `skill`, `connectors`, `quickAction`) is the place for quotas and PII checks.

**Variations**
- Fully custom backend protocol: pass a `CallbackTransport` subclass from `@syncfusion/ej2-interactive-chat` as `provider`; its callback receives `(req: RunRequest, sink: RunSink)` and streams with `sink.started(id)`, `sink.text(chunk)`, `sink.finish('complete')`, honoring `sink.cancelled` / `sink.onCancel` (see `demos/ai-assist.ts` in the component source for a working example).
- Store chat history on your server: `persistenceAdapter` (default stores in local storage; `LocalPersistence` from interactive-chat takes a key).
- Hide history / enable dictation: `enableHistory: false`, `enableSpeechToText: true`.
- Using `standardExtension`? AI Assist is already loaded - still set `aiAssistSettings.provider` and add the two toolbar items.

---

## 9. Read-only viewer / edit-preview toggle

**Extensions:** whatever the content needs to render (content with tables needs `tableExtension`, etc.). Use the same set as the authoring editor, typically `standardExtension`.

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, standardExtension, EditorExtension, ToolbarSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-article-viewer',
    template: `
        <button type="button" (click)="toggle()">{{ editing ? 'Preview' : 'Edit' }}</button>
        <!-- Binding the properties switches modes without re-creating the editor, so content and undo history stay. -->
        <ejs-richtexteditor-ui [extensions]="extensions" valueFormat="html" [(value)]="html"
            [readOnly]="!editing" [toolbarSettings]="toolbarSettings"
            [cssClass]="editing ? '' : 'article-preview'"></ejs-richtexteditor-ui>`
})
export class ArticleViewerComponent {
    public extensions: EditorExtension[] = [standardExtension];
    public html: string = '<h2>Article</h2><p>Saved content.</p>';
    public editing: boolean = false;
    public toolbarSettings: ToolbarSettingsModel = {
        enable: false,
        items: ['Undo', 'Redo', '|', 'Formats', 'Bold', 'Italic', 'Underline', '|', 'Link', 'Image', 'Table']
    };

    public toggle(): void {
        this.editing = !this.editing;
        // New object so Angular sees a change (bound settings objects are compared by reference).
        this.toolbarSettings = { ...this.toolbarSettings, enable: this.editing };
    }
}
```

**Why this config**
- `readOnly` keeps content selectable/copyable but not editable, and disables toolbar items; it can be toggled at runtime.
- Hiding the toolbar (`toolbarSettings.enable: false`) gives a clean viewer.
- `enabled: false` is different: it disables the whole component (greyed out, not focusable) - use it for "form field disabled", not for previews.
- Load the same extensions as the authoring side; content nodes whose extension isn't loaded are not kept.
- Not verified in source: whether changing `toolbarSettings.enable` at runtime re-renders the toolbar without a re-create. If the toolbar does not appear, wrap the editor in `@if` and re-create it.

**Variations**
- Static rendering without an editor instance: render saved `getHtml()` output into a `div` (`[innerHTML]` is sanitized by Angular) and include the theme's content CSS - cheaper for long lists.
- Pure viewer with no chrome and no quick toolbars: also set `quickToolbarSettings: { enable: false }`.
- Read-only for some users, comment-only for others: see recipe 6.

---

## 10. Form field with validation and reset

**Extensions:** `basicExtension`, `counterExtension` (for the length rule).

```ts
import { Component, ViewChild, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import {
    RichTextEditorUIModule, RichTextEditorUIComponent, basicExtension, counterExtension, EditorExtension,
    ToolbarSettingsModel, CounterSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-feedback-form',
    template: `
        <form (submit)="submit($event)" (reset)="onReset()">
            <input #title name="title" placeholder="Title" />
            <div [class.e-error]="!!error" [attr.aria-invalid]="!!error">
                <ejs-richtexteditor-ui #editor [extensions]="extensions" valueFormat="html" [saveInterval]="500"
                    [height]="250" placeholder="Describe the issue" [toolbarSettings]="toolbarSettings"
                    [counterSettings]="counterSettings" (change)="onChange()" (blur)="onBlur()"></ejs-richtexteditor-ui>
            </div>
            @if (error) { <p role="alert">{{ error }}</p> }
            <button type="submit">Send</button>
            <button type="reset">Reset</button>
        </form>`
})
export class FeedbackFormComponent {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;
    @ViewChild('title') public titleInput!: { nativeElement: HTMLInputElement };
    private http: HttpClient = inject(HttpClient);

    public error: string | null = null;
    private touched: boolean = false;

    public extensions: EditorExtension[] = [basicExtension, counterExtension];
    public toolbarSettings: ToolbarSettingsModel = {
        items: ['Bold', 'Italic', 'Underline', '|', 'BulletFormatList', 'NumberFormatList', '|', 'Link']
    };
    public counterSettings: CounterSettingsModel = { characters: { limit: 2000 }, words: { enable: false } };

    private validate(): string | null {
        const text: string = this.rteObj.getText().trim();
        if (!text) { return 'Description is required.'; }
        if (text.length < 20) { return 'Please write at least 20 characters.'; }
        return null;
    }

    public onChange(): void { if (this.touched) { this.error = this.validate(); } }
    public onBlur(): void { this.touched = true; this.error = this.validate(); }

    public submit(e: Event): void {
        e.preventDefault();
        this.touched = true;
        this.error = this.validate();
        if (this.error) { this.rteObj.focusIn(); return; }
        this.http.post('/api/feedback', {
            title: this.titleInput.nativeElement.value, description: this.rteObj.getHtml()
        }).subscribe(() => (e.target as HTMLFormElement).reset());
    }

    public onReset(): void {
        this.touched = false;
        this.error = null;
        this.rteObj.reset();        // back to the initial value
    }
}
```

**Why this config**
- Validate with `getText().trim()`: `getHtml()` of an "empty" editor still contains an empty paragraph.
- Read content at submit time from the instance; it includes edits not yet reported by `(change)`.
- `reset()` restores the value the editor was created with (or clears it when none was given) - wire it to the form's reset.
- `(blur)` flushes pending `change` and is the natural "touched" moment.
- A CSS class and `aria-invalid` on the wrapper carry error styling and ARIA state.

**Variations**
- Native form POST (no JS submit): `[enableFormSupport]="true"` + `[htmlAttributes]="{ name: 'description' }"` renders a hidden `<textarea name="description">` kept in sync on each `change`, and binds the form's native `reset` to the editor. Use `valueFormat="html"` so the submitted value is HTML.
- Disable while submitting: bind `[enabled]="!submitting"` or `[readOnly]="submitting"`.

---

## 11. Custom toolbar button, custom slash item, custom command

**Extensions:** `standardExtension` (for slash commands) plus a custom extension defined with `editorDefineExtension`.

```ts
import { Component, ViewChild } from '@angular/core';
import {
    RichTextEditorUIModule, RichTextEditorUIComponent, standardExtension, editorDefineExtension, EditorExtension,
    ExtensionDefinition, Command, CommandContext, ExtensionScope, SlashCommandItemSelectArgs,
    ToolbarSettingsModel, SlashCommandSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

const MEETING_TEMPLATE: string =
    '<h2>Meeting notes</h2><p><strong>Date:</strong> </p><h3>Attendees</h3><ul><li><p></p></li></ul>' +
    '<h3>Action items</h3><ul><li><p></p></li></ul>';

// A custom command with its own keyboard shortcut (Mod = Ctrl on Windows/Linux, Cmd on macOS).
const stampExtension: ExtensionDefinition = {
    name: 'timestamp',
    commands: (): Command[] => [{
        name: 'logTimestamp',
        canExecute: (context: CommandContext): boolean => !!context.document,
        execute: (): void => { console.log('Timestamp requested at', new Date().toISOString()); }
    }],
    keyboardShortcuts: function (this: ExtensionScope) {
        const scope: ExtensionScope = this;
        return {
            'Mod-Shift-y': (): boolean => {
                (scope.editor as any).execute('logTimestamp');
                return true;
            }
        };
    }
};

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-custom-actions',
    template: `
        <ejs-richtexteditor-ui #editor [extensions]="extensions" valueFormat="html"
            [toolbarSettings]="toolbarSettings" [slashCommandSettings]="slashCommandSettings"></ejs-richtexteditor-ui>`
})
export class CustomActionsComponent {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;

    public extensions: EditorExtension[] = [standardExtension, editorDefineExtension(stampExtension)];

    private insertTemplate(): void {
        this.rteObj.commands().insertContent().content(MEETING_TEMPLATE).apply();
    }
    private insertDate(): void {
        this.rteObj.commands().insertContent().content(new Date().toLocaleDateString()).apply();
    }

    public toolbarSettings: ToolbarSettingsModel = {
        items: [
            'Undo', 'Redo', '|', 'Formats', 'Bold', 'Italic', '|',
            { actionId: 'meetingTemplate', text: 'Template', tooltipText: 'Insert meeting template' },
            { actionId: 'insertDate', text: 'Date', tooltipText: 'Insert today\'s date' },
            { actionId: 'h2', text: 'H2', tooltipText: 'Heading 2' }
        ],
        itemClicked: (args) => {
            switch (args.item && args.item.id) {
            case 'meetingTemplate': this.insertTemplate(); break;
            case 'insertDate': this.insertDate(); break;
            case 'h2': this.rteObj.commands().heading2().apply(); break;
            }
        }
    };
    public slashCommandSettings: SlashCommandSettingsModel = {
        items: ['Paragraph', 'Heading 1', 'Heading 2', 'BulletList', 'Table',
            { text: 'Meeting notes', command: 'meetingTemplate', iconCss: 'e-icons e-description',
                type: 'Templates', description: 'Insert the meeting-notes template' },
            { text: 'Today', command: 'insertDate', iconCss: 'e-icons e-day', type: 'Templates',
                description: 'Insert today\'s date' }
        ],
        itemSelect: (args: SlashCommandItemSelectArgs) => {
            if (args.itemData.command === 'meetingTemplate') { this.insertTemplate(); }
            if (args.itemData.command === 'insertDate') { this.insertDate(); }
        }
    };
}
```

**Why this config**
- Custom toolbar items are `{ actionId, text?, tooltipText?, prefixIcon? }` (plus other ej2 toolbar `ItemModel` fields); the item id defaults to `actionId`; `toolbarSettings.itemClicked` reports clicks (it cannot cancel built-in items - use `(beforeCommandExecute)` for that).
- Custom slash items are `{ text, command, iconCss, type, description? }`; handle them in `slashCommandSettings.itemSelect` via `args.itemData.command` (`args.cancel` is available).
- `commands()` builders cover built-ins: `heading1()`-`heading4()`, `paragraph()`, `bold()`, `link().url(...).text(...)`, `fontColor().color('#d00')`, `setTextAlign().align('center')`, `table().insertTable({...})`, `insertContent().content(...)`, etc. Always end with `.apply()`.
- Custom commands, nodes, marks, input rules and shortcuts come from `editorDefineExtension(def)`; custom UI (DOM widgets) from `editorDefineUIExtension(...)`.

**Variations**
- Custom items in quick toolbars: add the same `{ actionId, ... }` objects to `quickToolbarSettings.text`, `link`, `image`, `table`, `video`, `audio`. Note: the docs show how to add them but not a click event for quick-toolbar custom items; verify the click wiring in your version (`toolbarSettings.itemClicked` is raised by the main toolbar renderer).
- Enable/disable a custom item at runtime: `this.rteObj.updateToolbarItems([{ action: 'disable', itemId: 'meetingTemplate' }])` (`'add' | 'remove' | 'show' | 'hide' | 'enable' | 'disable'`).
- Reflect formatting state on your own buttons: `toolbarSettings.updatedToolbarStatus` gives `activeMarks`, `blockFormats`, `styles`.
- Rebind built-in shortcuts: `keyBindings` property (see the toolbar reference).

---

## 12. Restricted / locked-down editor

**Extensions (allow-list):** `boldExtension`, `italicExtension`, `underlineExtension`, `linkExtension`, `listExtension`, `pasteCleanupExtension` - nothing else is loaded, so nothing else can be created by shortcuts, input rules or paste.

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, boldExtension, italicExtension, underlineExtension, linkExtension, listExtension,
    pasteCleanupExtension, EditorExtension, BeforeCommandExecuteEventArgs, ToolbarSettingsModel,
    RichTextEditorUIModel, PasteCleanupSettingsModel, LinkSettingsModel, InteractionSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

// Last line of defense: block anything not on the allow-list, whatever its source.
const ALLOWED_COMMANDS: string[] = ['bold', 'italic', 'underline', 'link', 'bulletList', 'numberedList', 'undo', 'redo'];

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-restricted-editor',
    template: `
        <ejs-richtexteditor-ui [extensions]="extensions" valueFormat="html"
            [toolbarSettings]="toolbarSettings" [quickToolbarSettings]="quickToolbarSettings"
            [pasteCleanupSettings]="pasteCleanupSettings" [linkSettings]="linkSettings"
            [allowedCssProperties]="allowedCssProperties" [interactionSettings]="interactionSettings"
            (beforeCommandExecute)="onBeforeCommand($event)"></ejs-richtexteditor-ui>`
})
export class RestrictedEditorComponent {
    public extensions: EditorExtension[] = [
        boldExtension, italicExtension, underlineExtension, linkExtension, listExtension, pasteCleanupExtension
    ];
    public toolbarSettings: ToolbarSettingsModel = {
        items: ['Undo', 'Redo', '|', 'Bold', 'Italic', 'Underline', '|', 'BulletList', 'NumberedList', '|', 'Link'],
        enableFloating: false
    };
    public quickToolbarSettings: RichTextEditorUIModel['quickToolbarSettings'] = { link: ['Open', 'Edit', 'Remove'] };
    // Paste as plain text and strip dangerous tags/attributes.
    public pasteCleanupSettings: PasteCleanupSettingsModel = {
        plainText: true,
        deniedTags: ['script', 'iframe', 'object', 'embed', 'style'],
        deniedAttrs: ['style', 'class', 'id', 'onclick', 'onerror']
    };
    // Only https and mailto links; https is prefixed when the user types "example.com".
    public linkSettings: LinkSettingsModel = {
        allowedProtocols: ['https', 'mailto'],
        defaultProtocol: 'https',
        autoPrependProtocol: true,
        defaultTarget: '_blank'
    };
    // Keep only these inline CSS properties in value / insertContent / paste.
    public allowedCssProperties: string[] = ['text-align'];
    public interactionSettings: InteractionSettingsModel = { enableAutoFormat: false, enableTabKeyIndent: false };

    public onBeforeCommand(args: BeforeCommandExecuteEventArgs): void {
        if (args.source !== 'api' && ALLOWED_COMMANDS.indexOf(args.command) === -1) {
            console.warn('Blocked command', args.command, 'from', args.source);
            args.cancel = true;
        }
    }
}
```

**Why this config**
- The extension list is the real allow-list: a feature whose extension isn't loaded has no toolbar item, no shortcut, no input rule, and its nodes are dropped from loaded/pasted content.
- `pasteCleanupSettings`: `plainText: true` pastes text only; `keepFormat: false` keeps structure but drops styling; `deniedTags` / `deniedAttrs` strip specific markup; `prompt: true` asks the user each time. Paste cleanup requires `pasteCleanupExtension`.
- `allowedCssProperties` replaces the default CSS allow-list for `value`, `insertContent()` and paste; `[]` keeps only `list-style-type` / `list-style`.
- `linkSettings.allowedProtocols` (default `['http', 'https', 'mailto', 'tel']`) rejects other schemes such as `javascript:`.
- `(beforeCommandExecute)` sees `command`, `source` (`'toolbar' | 'quickToolbar' | 'keyboard' | 'slashCommand' | 'contextMenu' | 'sidebar' | 'dialog' | 'api' | 'inputRule'`) and can cancel. Note: the exact command names above (`'bulletList'`, `'numberedList'`, `'link'`) should be confirmed by logging `args.command` in `(commandExecuted)` for your version.

**Variations**
- Restrict uploads: `imageSettings: { allowedTypes: ['.png'], maxFileSize: 2 * 1024 * 1024, uploadUrl: '/api/upload' }` (+ `imageExtension`), auth header in `(fileUploading)`.
- Block drag-and-drop files: `beforeFileDrop` is declared but never raised by the current source; cancel `imageInsert` in `(beforeCommandExecute)` instead.
- Disable a single keyboard shortcut: `keyBindings` (see the toolbar reference) or cancel in `(beforeCommandExecute)` when `args.source === 'keyboard'`.
- Always sanitize again on the server; client restrictions are UX, not security.

---

## 13. Localized RTL editor (Arabic)

**Extensions:** any; here `basicExtension`. Uses `L10n` from `@syncfusion/ej2-base` (key `'richtexteditor-ui'`).

```ts
import { Component } from '@angular/core';
import { L10n } from '@syncfusion/ej2-base';
import {
    RichTextEditorUIModule, basicExtension, EditorExtension, ToolbarSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

// Load once at app start-up. Keys you don't translate fall back to English.
L10n.load({
    'ar': {
        'richtexteditor-ui': {
            undo: 'تراجع',
            redo: 'إعادة',
            bold: 'غامق',
            italic: 'مائل',
            underline: 'تسطير',
            strikethrough: 'يتوسطه خط',
            formats: 'التنسيقات',
            paragraph: 'فقرة',
            blockquote: 'اقتباس',
            link: 'رابط',
            bulletList: 'قائمة نقطية',
            numberedList: 'قائمة مرقمة',
            openLink: 'فتح الرابط',
            editLink: 'تعديل الرابط',
            removeLink: 'إزالة الرابط',
            copyLink: 'نسخ الرابط'
        }
    }
});

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-arabic-editor',
    template: `
        <select (change)="setLang($any($event.target).value)">
            <option value="ar">العربية</option>
            <option value="en-US">English</option>
        </select>
        <ejs-richtexteditor-ui [extensions]="extensions" valueFormat="html" [locale]="locale" [enableRtl]="rtl"
            [placeholder]="rtl ? 'اكتب هنا...' : 'Type here...'" value="<p>مرحبا بكم في المحرر.</p>"
            [toolbarSettings]="toolbarSettings"></ejs-richtexteditor-ui>`
})
export class ArabicEditorComponent {
    public extensions: EditorExtension[] = [basicExtension];
    public locale: string = 'ar';
    public rtl: boolean = true;
    public toolbarSettings: ToolbarSettingsModel = {
        items: ['Undo', 'Redo', '|', 'Bold', 'Italic', 'Underline', 'Strikethrough', '|',
            'Formats', 'Quote', '|', 'BulletList', 'NumberedList', '|', 'Link']
    };

    // Language switcher: both properties can change at runtime.
    public setLang(lang: string): void {
        this.locale = lang;
        this.rtl = lang === 'ar';
    }
}
```

**Why this config**
- `enableRtl` mirrors the toolbar, popups and content direction; `locale` selects the translation set loaded with `L10n.load` under `'richtexteditor-ui'`.
- Locale keys are camelCase tooltip/label names (e.g. `undo`, `bold`, `formats`, `bulletList`, `openLink`); slash menu labels use keys like `slashCommandItemHeadingOneText`.
- `locale` and `enableRtl` can change at runtime (bind them as above); the toolbar and quick toolbars update.
- `placeholder` is not localized automatically - pass the translated string.

**Variations**
- Mixed-direction content inside an LTR editor: keep `[enableRtl]="false"` and allow the `direction` CSS property (it is in the default `allowedCssProperties`).
- Load CLDR data separately if you also format dates/numbers with other Syncfusion components.

---

## 14. Editor inside a modal or tab

**Extensions:** `standardExtension` (any). Key settings: `dialogSettings`, `quickToolbarSettings.enableAppendToBody`, `toolbarSettings.enableFloating`.

```ts
import { Component, ViewChild } from '@angular/core';
import {
    RichTextEditorUIModule, RichTextEditorUIComponent, standardExtension, EditorExtension,
    ToolbarSettingsModel, DialogSettingsModel, RichTextEditorUIModel, ModalMode
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-modal-editor',
    styles: [`.modal { position: fixed; inset: 10% 20%; z-index: 1000; background: #fff; padding: 16px; overflow: auto; }`],
    template: `
        <button type="button" (click)="open = true">Edit</button>
        <div [innerHTML]="currentHtml"></div>
        @if (open) {
            <!-- Mount the editor when the modal opens; it is destroyed when @if turns false. -->
            <div class="modal">
                <ejs-richtexteditor-ui #editor [extensions]="extensions" valueFormat="html" [value]="currentHtml"
                    [height]="360" [dialogSettings]="dialogSettings" [quickToolbarSettings]="quickToolbarSettings"
                    [toolbarSettings]="toolbarSettings" (created)="rteObj.focusIn()"></ejs-richtexteditor-ui>
                <button type="button" (click)="close(true)">Save</button>
                <button type="button" (click)="close(false)">Cancel</button>
            </div>
        }`
})
export class ModalEditorComponent {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;

    public open: boolean = false;
    public currentHtml: string = '<p>Hello</p>';
    public extensions: EditorExtension[] = [standardExtension];
    // Editor dialogs (link, image, table, find & replace...) on <body>, above the app modal (z-index 1000 here).
    public dialogSettings: DialogSettingsModel = { target: 'body', modalMode: ModalMode.Modal, zIndex: 2000 };
    // Quick toolbars on <body> so the modal's overflow doesn't clip them.
    public quickToolbarSettings: RichTextEditorUIModel['quickToolbarSettings'] = { enableAppendToBody: true };
    public toolbarSettings: ToolbarSettingsModel = {
        items: ['Bold', 'Italic', 'Underline', '|', 'BulletFormatList', 'NumberFormatList', '|', 'Link', 'Image', 'Table'],
        enableFloating: false        // the toolbar should not stick to the page while the modal body scrolls
    };

    public close(save: boolean): void {
        if (save) { this.currentHtml = this.rteObj.getHtml(); }   // read content before the editor is destroyed
        this.open = false;
    }
}
```

**Why this config**
- `dialogSettings.target`: `null` (default) keeps editor dialogs inside the editor, where a small or scrolling modal clips them; `'body'`, a CSS selector or an element moves them. `zIndex` (default `1005`) must exceed your modal's; `modalMode`: `'Auto' | 'Modal' | 'NonModal'`.
- `quickToolbarSettings.enableAppendToBody: true` mounts quick toolbars on `document.body` so `overflow: auto` containers don't clip them.
- Create the editor when the modal opens (`@if`) and let Angular destroy it when it closes; read content before closing.
- No manual `refresh()` is needed when a hidden container becomes visible: the editor observes its own size (ResizeObserver) and recalculates toolbar overflow.

**Variations**
- Tabs: either create the editor only for the active tab with `@if` (simplest; save content on tab change via `getHtml()`), or keep it mounted and hidden with CSS so content and undo history survive tab switches.
- Syncfusion `Dialog` as the modal: same settings; set the editor `dialogSettings.zIndex` above the dialog's z-index.
- Cancel the editor's own dialogs inside your modal: `(beforeDialogOpen)` (`args.source` names the feature, `args.cancel = true`); close one from code with `this.rteObj.closeDialog(DialogType.InsertLink)`.
- Full screen from inside a modal: `fullScreenMode="fullView"` covers the viewport.

---

## 15. Migrating a classic RichTextEditor screen

**Before** (classic `RichTextEditorComponent` from `@syncfusion/ej2-angular-richtexteditor`):

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorModule, ToolbarService, LinkService, ImageService, HtmlEditorService, QuickToolbarService,
    TableService, CountService, ToolbarSettingsModel, ImageSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor';

@Component({
    imports: [RichTextEditorModule],
    standalone: true,
    providers: [ToolbarService, LinkService, ImageService, HtmlEditorService, QuickToolbarService, TableService, CountService],
    selector: 'app-root',
    template: `
        <ejs-richtexteditor #editor value="<p>Sample content</p>" [toolbarSettings]="tools"
            [insertImageSettings]="imageSettings" [showCharCount]="true" [maxLength]="2000"
            (beforeCommandExecute)="onBegin($event)" (commandExecuted)="onDone($event)"></ejs-richtexteditor>`
})
export class AppComponent {
    public tools: ToolbarSettingsModel = {
        items: ['Bold', 'Italic', 'StrikeThrough', '|', 'OrderedList', 'UnorderedList',
            '|', 'CreateLink', 'Image', 'CreateTable', 'Blockquote']
    };
    public imageSettings: ImageSettingsModel = { saveUrl: '/api/upload', path: '/uploads/' };
    public onBegin(args: any): void { console.log('begin', args.requestType); }
    public onDone(args: any): void { console.log('done', args.requestType); }
    // this.editor.executeCommand('bold');
}
```

**After** (modern `@syncfusion/ej2-angular-richtexteditor-ui`):

```ts
import { Component, ViewChild } from '@angular/core';
import {
    RichTextEditorUIModule, RichTextEditorUIComponent, basicExtension, imageExtension, tableExtension,
    counterExtension, EditorExtension, BeforeCommandExecuteEventArgs, CommandExecutedEventArgs,
    ToolbarSettingsModel, ImageSettingsModel, CounterSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `
        <ejs-richtexteditor-ui #editor [extensions]="extensions" valueFormat="html" value="<p>Sample content</p>"
            [toolbarSettings]="toolbarSettings" [imageSettings]="imageSettings" [counterSettings]="counterSettings"
            (beforeCommandExecute)="onBegin($event)" (commandExecuted)="onDone($event)"></ejs-richtexteditor-ui>`
})
export class AppComponent {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;

    public extensions: EditorExtension[] = [basicExtension, imageExtension, tableExtension, counterExtension];
    public toolbarSettings: ToolbarSettingsModel = {
        items: ['Bold', 'Italic', 'Strikethrough', '|', 'NumberedList', 'BulletList', '|', 'Link', 'Image', 'Table', 'Quote']
    };
    public imageSettings: ImageSettingsModel = { uploadUrl: '/api/upload', imageUrl: '/uploads/' };
    public counterSettings: CounterSettingsModel = { characters: { limit: 2000 } };

    public onBegin(args: BeforeCommandExecuteEventArgs): void { console.log('begin', args.command, args.source); }
    public onDone(args: CommandExecutedEventArgs): void { console.log('done', args.command, args.status); }
    // this.rteObj.commands().bold().apply();
}
```

**Why this config / migration checklist**
- Package `@syncfusion/ej2-angular-richtexteditor` -> `@syncfusion/ej2-angular-richtexteditor-ui`; `RichTextEditorComponent` / `RichTextEditorModule` -> `RichTextEditorUIComponent` / `RichTextEditorUIModule`; selector `ejs-richtexteditor` -> `ejs-richtexteditor-ui`; theme path `styles/richtexteditor-ui/index.css`.
- The `providers: [ToolbarService, ...]` list -> `[extensions]="extensions"`; quick toolbars and HTML editing are built in (no `QuickToolbarService`/`HtmlEditorService`).
- Toolbar names: `StrikeThrough`->`Strikethrough`, `SubScript`->`Subscript`, `SuperScript`->`Superscript`, `CreateLink`->`Link`, `CreateTable`->`Table`, `Blockquote`->`Quote`, `Alignments`->`Alignment`, `OrderedList`->`NumberedList`, `UnorderedList`->`BulletList`.
- Properties: `insertImageSettings` -> `imageSettings` (`saveUrl`->`uploadUrl`, `path`->`imageUrl`); `showCharCount`/`maxLength` -> `counterExtension` + `counterSettings`; `slashMenuSettings` -> `slashCommandSettings`; `enableTabKey` -> `interactionSettings.enableTabKeyIndent`; Word/PDF import/export -> `importExportExtension` + `importExportSettings`.
- Events: command hooks are `(beforeCommandExecute)` (cancel with `args.cancel`) and `(commandExecuted)`; `(change)` now fires after `saveInterval` or on blur. Commands: `executeCommand('bold')` -> `commands().bold().apply()`.
- `valueFormat` defaults to `'json'` - set `valueFormat="html"` to keep passing HTML strings. Content in the host element is not loaded. HTML the loaded extensions don't support is not kept.

**Variations / not available**
- Not part of the modern editor: iframe mode, inline (toolbar-less popup) editing mode, the Markdown editor *mode* (use `valueFormat="markdown"` + `markdownExtension`), File Manager, `quickToolbarSettings.showOnRightClick`.
- Table quick toolbar renames: `TableRows`->`Row`, `TableColumns`->`Column`, `BackgroundColor`->`CellBackgroundColor`, `Alignments`->`Align`, `TableCellVerticalAlign`->`VerticalAlign`, `TableRemove`->`Remove`, `TableEditProperties`->`TableProperties`, `TableCellProperties`->`CellProperties`; `TableHeader` became switches inside `Row`/`Column`.
- Want "everything like before"? Use `[extensions]="[standardExtension]"` (import it as a class field) and list the toolbar items you had.

---

## Quick decision table

| Requirement | Extension(s) | Toolbar / slash item | Setting / API |
| --- | --- | --- | --- |
| Images (server upload) | `imageExtension` | `Image` / slash `Image` | `imageSettings.uploadUrl`, `imageUrl`; `(fileUploading)` for headers |
| Images embedded | `imageExtension` | `Image` | `imageSettings.saveFormat: 'Base64'` |
| Tables | `tableExtension` | `Table` / slash `Table` | `tableSettings`; `commands().table().insertTable({...})` |
| Code blocks | `codeBlockExtension` | `CodeBlock` | `codeBlockSettings.languages`, `defaultLanguage` |
| Callouts | `calloutExtension` | `Callout`, `CalloutInfo`... / slash `Info`, `Warning`, `Error`, `Success`, `Note` | `commands().callout().callout('info')` |
| Checklists | `checklistExtension` | `Checklist` / slash `Checklist` | `listSettings.checklistType` |
| Collapsible | `collapsibleExtension` | `Collapsible` / slash `Collapsible ...` | `commands().collapsible()` |
| Slash menu | `slashCommandExtension` | type `/` | `slashCommandSettings.items`, `itemSelect` |
| Mentions | `mentionExtension` | type `@` | `mentionSettings.dataSource`, `fields` |
| Emoji | `emojiExtension` | `EmojiPicker` / slash `Emoji` | `emojiSettings` |
| Word/char count, limits | `counterExtension` | footer | `counterSettings.characters/words.limit` |
| Markdown value | `markdownExtension` | - | `valueFormat="markdown"`, `getMarkdown()` |
| Import/export | `importExportExtension` | `Import`, `Export`, `ImportWord`, `ExportPDF`... | `importExportSettings`; `ui.importExport.exportPdf()` |
| Print | `printExtension` | `Print` | `ui.print()` |
| Find & replace | `findReplaceExtension` | `FindReplace` | - |
| Source view | `sourceCodeExtension` | `SourceCode` | `ui.sourceCode.toggle()` |
| Full screen | `fullScreenExtension` | `FullScreen` | `fullScreenMode`; `ui.fullScreen.toggle()` |
| Paste control | `pasteCleanupExtension` | - | `pasteCleanupSettings` |
| Comments | `commentsExtension` (opt-in) | `AddComment`, `ViewComments` | `commentSettings.user`, `provider`; `ui.comment` |
| Track changes | `trackChangesExtension` (opt-in) | `TrackChanges` | `trackChangesSettings.user`; `ui.trackChanges` |
| Version history | `versionHistoryExtension` (opt-in) | `VersionHistory` | `versionHistorySettings.storage`; `ui.versionHistory` |
| Real-time co-editing | `collaborationExtension` (opt-in) | - | `collaborationSettings.yjs`, `fragment`, `awareness` |
| AI | `aiAssistExtension` | `AIAssist`, `AIQuickActions` | `aiAssistSettings.provider`; `executeAIPrompt()` |
| Enter-to-send | any | - | `(beforeKeyAction)` (`args.key === 'Enter'`, `args.cancel`) |
| Block/inspect commands | any | - | `(beforeCommandExecute)` / `(commandExecuted)` |
| Custom button | any | `{ actionId, ... }` | `toolbarSettings.itemClicked` |
| Read-only | any | - | `[readOnly]`, `toolbarSettings.enable: false` |
| Form post / reset | any | - | `enableFormSupport`, `htmlAttributes.name`, `reset()` |
| RTL / language | any | - | `[enableRtl]`, `[locale]` + `L10n.load({ xx: { 'richtexteditor-ui': {...} } })` |
| Modal / clipped popups | any | - | `dialogSettings.target`, `zIndex`; `quickToolbarSettings.enableAppendToBody` |

