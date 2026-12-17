# Editor Events

## Table of Contents
- [Overview](#overview)
- [change](#change)
- [created](#created)
- [destroyed](#destroyed)
- [focus](#focus)
- [blur](#blur)
- [beforeCommandExecute](#beforecommandexecute)
- [commandExecuted](#commandexecuted)
- [Event summary](#event-summary)
- [Settings-level events](#settings-level-events)
- [Image upload events](#image-upload-events)
- [API Reference](#api-reference)
  - [BeforeCommandExecuteEventArgs](#beforecommandexecuteeventargs)
  - [CommandExecutedEventArgs](#commandexecutedeventargs)
  - [ChangeEventArgs](#changeeventargs)
  - [UpdatedToolbarStatusEventArgs](#updatedtoolbarstatuseventargs)
  - [Toolbar itemClicked arguments](#toolbar-itemclicked-arguments)
  - [EditorComponentEventArgs](#editorcomponenteventargs)
  - [DialogType](#dialogtype)
  - [BeforeDialogCloseEventArgs](#beforedialogcloseeventargs)
  - [BeforeDialogOpenEventArgs](#beforedialogopeneventargs)
  - [BeforePopupCloseEventArgs](#beforepopupcloseeventargs)
  - [BeforePopupOpenEventArgs](#beforepopupopeneventargs)

---

## Overview

The Modern Rich Text Editor component emits various events to notify your application about user interactions, state changes, and content modifications. In Angular, component-level events are template outputs, for example `(change)="onChange($event)"`. This reference covers the core component events. For the full per-event argument tables see [events.md](events.md). For toolbar-specific events (`itemClicked`, `updatedToolbarStatus`) see [Toolbar](toolbar.md). For slash-command selection events (`itemSelect`) see [Features — Slash Commands](features.md). For upload lifecycle events (`fileUploading`, `fileUploadSuccess`) see [Image Handling](image.md).

> Command hooks are `beforeCommandExecute` / `commandExecuted`.

## change

The [`change`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/index-default#change) event is raised `saveInterval` milliseconds (default `10000`) after the latest edit, or when the editor loses focus. It is raised when content changes, such as when text is inserted, deleted, moved, replaced, or formatted. Its event arguments provide the current value, the type of action performed, and the nodes affected by the change.

The following example demonstrates how to handle the `change` event and display the action performed along with the primary affected element.

```ts
import { Component } from '@angular/core';
import { RichTextEditorUIModule, ChangeEventArgs } from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    styleUrls: ['./app.component.css'],
    templateUrl: './app.component.html'
})
export class App {
    public eventLog: string = 'Action: Waiting for input...';
    public affectedNode: string = 'Affected Element: None';

    public onChange(args: ChangeEventArgs): void {
        // 1. Display the type of action performed (e.g., "Insertion")
        this.eventLog = `Action: ${args.action || 'Modified'}`;
        // 2. Extract and display the tag/type of the affected node (e.g., "paragraph")
        if (args.affectedNodes && args.affectedNodes.length > 0) {
            const primaryNode: any = args.affectedNodes[0];
            this.affectedNode = `Affected Element: <${primaryNode.type}>`;
        } else {
            this.affectedNode = 'Affected Element: None';
        }
    }
}
```

```html
<div class="event-dashboard">
    <span class="badge">{{ eventLog }}</span>
    <span class="badge">{{ affectedNode }}</span>
</div>
<ejs-richtexteditor-ui (change)="onChange($event)"></ejs-richtexteditor-ui>
```

## created

The [`created`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/index-default#created) event is raised after the Rich Text Editor UI component has been successfully initialized and rendered. Use this event to perform setup tasks that depend on the editor instance or its rendered DOM elements.

The following example demonstrates how to handle the `created` event and display a notification confirming that the editor is ready for interaction.

```ts
import { Component } from '@angular/core';
import { RichTextEditorUIModule } from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    styleUrls: ['./app.component.css'],
    templateUrl: './app.component.html'
})
export class App {
    public eventLog: string = 'Action: Waiting for input...';

    // The created event fires immediately after the component is rendered
    public onCreated(): void {
        // Update the UI text to tell a new user that the component is fully ready
        this.eventLog = 'Action: Editor is ready for input!';
    }
}
```

```html
<div class="event-dashboard">
    <span class="badge">{{ eventLog }}</span>
</div>
<ejs-richtexteditor-ui (created)="onCreated()"></ejs-richtexteditor-ui>
```

## destroyed

The [`destroyed`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/index-default#destroyed) event is raised when the Rich Text Editor component is destroyed and removed from the application. It can be used to perform cleanup tasks, such as releasing resources, removing event handlers, or resetting related state.

The following example demonstrates how to handle the `destroyed` event and log the destruction notification to confirm cleanup and resource release.

```ts
import { Component, ViewChild } from '@angular/core';
import { RichTextEditorUIModule, RichTextEditorUIComponent } from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    styleUrls: ['./app.component.css'],
    templateUrl: './app.component.html'
})
export class App {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;

    public eventLog: string = 'Action: Waiting for input...';

    // The destroyed event fires after the component is removed from the application
    public onDestroyed(): void {
        // Inform the user that cleanup tasks are executing or complete
        this.eventLog = 'Action: Editor has been destroyed and resources are cleared!';
    }

    public destroy(): void {
        if (this.rteObj) {
            this.rteObj.destroy();
        }
    }
}
```

```html
<div class="event-dashboard">
    <span class="badge">{{ eventLog }}</span>
</div>
<ejs-richtexteditor-ui #editor (destroyed)="onDestroyed()"></ejs-richtexteditor-ui>
<button id="destroy-btn" class="destroy-btn" (click)="destroy()">
    Destroy Editor Component
</button>
```

## focus

The [`focus`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/index-default#focus) event is raised when focus enters the editor shell (the editable area or the toolbar), either through user interaction or a method call. Its event arguments identify the event name and the focus source (`'Event'` for user focus changes, `'Method'` for `focusIn()`).

The following example demonstrates how to handle the `focus` event and log a notification indicating that the editor has received focus and is ready for user input.

```ts
import { Component } from '@angular/core';
import { RichTextEditorUIModule } from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    styleUrls: ['./app.component.css'],
    templateUrl: './app.component.html'
})
export class App {
    public eventLog: string = 'Click inside the editor to trigger the focus event...';

    // Raised when the editor receives focus
    public onFocus(): void {
        this.eventLog = '[focus event]: Editor focused.';
    }

    // Raised when the editor loses focus
    public onBlur(): void {
        this.eventLog = '[blur event]: Editor lost focus. Click inside the Editor to focus again.';
    }
}
```

```html
<div class="event-dashboard">
    <span class="badge">{{ eventLog }}</span>
</div>
<ejs-richtexteditor-ui (focus)="onFocus()" (blur)="onBlur()"></ejs-richtexteditor-ui>
```

## blur

The [`blur`](https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/index-default#blur) event is raised when focus leaves the editor shell, either through user interaction or a method call (`focusOut()`). Moving focus between the toolbar and the content does not raise it. A pending `change` notification is flushed on blur. Use it to flush transient state, dismiss auxiliary UI, or persist in-progress changes.

```ts
import { Component } from '@angular/core';
import { RichTextEditorUIModule } from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    styleUrls: ['./app.component.css'],
    templateUrl: './app.component.html'
})
export class App {
    public eventLog: string = 'Click inside the editor to trigger the focus event...';

    public onBlur(): void {
        this.eventLog = '[blur event]: Editor lost focus.';
    }

    public onFocus(): void {
        this.eventLog = '[focus event]: Editor focused. Click outside the Editor to trigger blur event.';
    }
}
```

```html
<div class="event-dashboard">
    <span class="badge">{{ eventLog }}</span>
</div>
<ejs-richtexteditor-ui (blur)="onBlur()" (focus)="onFocus()"></ejs-richtexteditor-ui>
```

## beforeCommandExecute

The `beforeCommandExecute` event is raised once before every command runs, whatever started it (toolbar, quick toolbar, keyboard shortcut, slash command, context menu, sidebar, dialog, the `commands()` API or a markdown-style input rule). Set `args.cancel = true` to stop the command.

The following example demonstrates how to handle the `beforeCommandExecute` event and log each command with a timestamp before it runs, and how to block a command.

```ts
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';
import { RichTextEditorUIModule, BeforeCommandExecuteEventArgs } from '@syncfusion/ej2-angular-richtexteditor-ui';

interface LogRow {
    timestamp: string;
    eventName: string;
    label: string;
    color: string;
}

@Component({
    imports: [CommonModule, RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    styleUrls: ['./app.component.css'],
    templateUrl: './app.component.html'
})
export class App {
    public logs: LogRow[] = [];

    // Triggers BEFORE a command runs (e.g., formatting, inserting images, typing shortcuts)
    public onBefore(args: BeforeCommandExecuteEventArgs): void {
        this.log('beforeCommandExecute', `${args.command} (${args.source})`, '#d9534f'); // Red
        if (args.command === 'bold' && args.source === 'keyboard') {
            args.cancel = true; // stop Ctrl+B only; the toolbar button still works
        }
    }

    private log(eventName: string, label: string, color: string): void {
        const timestamp: string = new Date().toLocaleTimeString();
        this.logs = [{ timestamp, eventName, label, color }, ...this.logs];
    }

    public clearLogs(): void {
        this.logs = [];
    }
}
```

```html
<ejs-richtexteditor-ui (beforeCommandExecute)="onBefore($event)"></ejs-richtexteditor-ui>

<div class="logger-panel">
    <div class="logger-header">
        <h4>Live Event Log Console</h4>
        <button id="clear-btn" (click)="clearLogs()">Clear Logs</button>
    </div>
    <div class="log-container">
        <div *ngIf="logs.length === 0" class="empty-message">
            No events captured yet. Try typing or formatting some text inside the editor...
        </div>
        <div *ngFor="let log of logs" class="log-row" [style.borderLeft]="'3px solid ' + log.color">
            <strong [style.color]="log.color">[{{ log.timestamp }}] {{ log.eventName }}</strong>
            &mdash; <em>Command:</em> {{ log.label }}
        </div>
    </div>
</div>
```

Set `args.cancel` synchronously for commands that edit the document. Only editor-handled (workflow) commands such as `print`, the import/export commands, `showSourceCode`, `enterFullScreen`, `restoreVersion` and `insertAIContent` also allow changing `args.value` or returning a promise. See [events.md](events.md#command-lifecycle-beforecommandexecute-and-commandexecuted).

## commandExecuted

The `commandExecuted` event is raised once after every command that ran, with the outcome in `args.status` (`'success'`, `'noop'`, `'cancelled'`, `'aborted'` or `'failed'`) and `args.documentChanged`. It is not raised for a command cancelled in `beforeCommandExecute`.

The following example demonstrates how to handle the `commandExecuted` event and log post-command events with timestamps to track when operations have finished and are ready for follow-up processing.

```ts
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';
import { RichTextEditorUIModule, CommandExecutedEventArgs } from '@syncfusion/ej2-angular-richtexteditor-ui';

interface LogRow {
    timestamp: string;
    eventName: string;
    label: string;
    color: string;
}

@Component({
    imports: [CommonModule, RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    styleUrls: ['./app.component.css'],
    templateUrl: './app.component.html'
})
export class App {
    public logs: LogRow[] = [];

    // Triggers AFTER a command ran
    public onExecuted(args: CommandExecutedEventArgs): void {
        const timestamp: string = new Date().toLocaleTimeString();
        this.logs = [{
            timestamp,
            eventName: 'commandExecuted',
            label: `${args.command}: ${args.status}`,
            color: '#5cb85c' // Green
        }, ...this.logs];
    }

    public clearLogs(): void {
        this.logs = [];
    }
}
```

```html
<ejs-richtexteditor-ui (commandExecuted)="onExecuted($event)"></ejs-richtexteditor-ui>

<div class="logger-panel">
    <div class="logger-header">
        <h4>Live Event Log Console</h4>
        <button id="clear-btn" (click)="clearLogs()">Clear Logs</button>
    </div>
    <div class="log-container">
        <div *ngIf="logs.length === 0" class="empty-message">
            No events captured yet. Try typing or formatting some text inside the editor...
        </div>
        <div *ngFor="let log of logs" class="log-row" [style.borderLeft]="'3px solid ' + log.color">
            <strong [style.color]="log.color">[{{ log.timestamp }}] {{ log.eventName }}</strong>
            &mdash; <em>Command:</em> {{ log.label }}
        </div>
    </div>
</div>
```

## Event summary

| Event | Raised when | Template output |
| --- | --- | --- |
| `change` | `saveInterval` ms after the last edit, or on blur | `(change)` |
| `created` | The component is initialized and rendered | `(created)` |
| `destroyed` | The component is destroyed and removed from the application | `(destroyed)` |
| `focus` | Focus enters the editor (editable area or toolbar) | `(focus)` |
| `blur` | Focus leaves the editor | `(blur)` |
| `beforeCommandExecute` | Before every command runs (cancelable) | `(beforeCommandExecute)` |
| `commandExecuted` | After every command that ran | `(commandExecuted)` |

Other component-level events (`selectionChanged`, `beforeKeyAction`, dialog, upload, paste cleanup, resize, sidebar, AI and format painter events) are listed in [events.md](events.md#quick-reference).

## Settings-level events

These events are declared inside a settings object that you bind with property binding (for example `[toolbarSettings]="toolbarSettings"`), not as template outputs. Use an arrow-function class field or `.bind(this)` when the callback needs `this`.

| Settings | Event | Purpose |
| --- | --- | --- |
| `toolbarSettings` | `itemClicked` | Fires for every main-toolbar click, built-in and custom. Branch on `args.item.id` to handle custom items. See [toolbar.md](toolbar.md#itemclicked-event). |
| `toolbarSettings` | `updatedToolbarStatus` | Fires after the toolbar syncs its visual state with the current selection. See [toolbar.md](toolbar.md). |
| `slashCommandSettings` | `itemSelect` | Fires when the user picks an item from the slash-command popup. See [features.md](features.md). |

## Image upload events

These events are template outputs on the editor in the image upload scenarios:

| Event | Purpose |
| --- | --- |
| `(fileUploading)` | Access the current request and set a request header before the upload is sent. See [image.md](image.md). |
| `(fileUploadSuccess)` | Handle the server response after a successful upload. See [image.md](image.md). |
| `(beforeFileUpload)`, `(fileUploadFailed)`, `(fileRemoving)` | Cancel an upload, handle a failure, or keep an uploaded image from being removed. See [events.md](events.md#file-upload-events). |

---

## API Reference

### BeforeCommandExecuteEventArgs

Arguments of `beforeCommandExecute`. Fields: `name`, `commandId`, `command`, `value` (writable for workflow commands only), `source` (`'toolbar' | 'quickToolbar' | 'keyboard' | 'slashCommand' | 'contextMenu' | 'sidebar' | 'dialog' | 'api' | 'inputRule'`), `isInteracted`, `originalEvent?`, `context?`, `cancel`. Full table: [events.md](events.md#beforecommandexecuteeventargs).

---

### CommandExecutedEventArgs

Arguments of `commandExecuted`. Fields: `name`, `commandId`, `command`, `value`, `source`, `isInteracted`, `status` (`'success' | 'noop' | 'cancelled' | 'aborted' | 'failed'`), `documentChanged`, `reason?`, `context?`. Full table: [events.md](events.md#commandexecutedeventargs).

---

### ChangeEventArgs

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/changeeventargs>

#### Properties

- `name: string` — Event name (`'change'`).
- `value: string | EditorDocument` — Current value in the configured `valueFormat`.
- `action: DocumentChangeAction` — Semantic action describing the nature of the change. Possible values:
  - `'Insertion'` — Content was added (typing, paste, insert command)
  - `'Deletion'` — Content was removed (backspace, delete, remove command)
  - `'Moved'` — Content was relocated (drag-drop, reorder, move command)
  - `'Replaced'` — Content was swapped (find-replace, transform)
  - `'Update'` — Attributes or formatting changed without structural change (heading level, text color)
  - `'Unknown'` — Transaction too complex to categorize; examine `affectedNodes` for details
- `affectedNodes: EditorNode[]` — All Headless Editor nodes touched by this transaction.
  - `'Insertion'`: Newly inserted nodes and their ancestors
  - `'Deletion'`: Nodes that existed before deletion (for archival/undo preview)
  - `'Moved'`: Relocated nodes
  - `'Replaced'`: Both old and new nodes
  - `'Update'`: Mutated nodes
  - `'Unknown'`: All nodes with changes (best effort)

---

### UpdatedToolbarStatusEventArgs

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/updatedtoolbarstatuseventargs>

Event arguments for the `toolbarSettings.updatedToolbarStatus` event raised after the toolbar synchronizes its visual state (active buttons, dropdown values, color pickers) with the current selection.

#### Properties

- `activeMarks: Object` — Snapshot of the active marks at the current selection.
- `blockFormats: Object` — Snapshot of block-level formats at the current selection.
- `styles: Object` — Resolved font / color values at the current selection.

---

### Toolbar itemClicked arguments

Event arguments for `toolbarSettings.itemClicked`, raised when a toolbar item is clicked. The type is not exported; it is inferred from `ToolbarSettingsModel`.

#### Properties

- `item?: ToolbarItemModel` — Normalized item: `id` (built-in name such as `'Bold'`, or a custom item's `id` / `actionId`), `source`, `controlType`, `command?`, `toolbarItem`, `shortcut?`, `value?`.
- `event?: Event` — The originating DOM event.

---

### EditorComponentEventArgs

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/editorcomponenteventargs>

Editor feature (`source`) carried by every sub-component event argument raised on the editor. The `source` is a plain string set at sub-component initialization (e.g. `'Link'`, `'Image'`, `'Table'`) identifying which feature the dialog, popup, or upload belongs to. A single handler can branch on `args.source` rather than wiring one callback per feature.

#### Properties

- `source: string` — The editor feature the sub-component belongs to. Supplied by the caller when the sub-component is created. Undefined for generic sub-components that are not tied to a specific feature.

---

### DialogType

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/dialogtype>

Enumerates the dialog types supported by the editor for inserting links, images, audio, video, and tables.

- `InsertImage` — Defines `DialogType` for inserting an image.
- `InsertAudio` — Defines `DialogType` for inserting an audio file.
- `InsertVideo` — Defines `DialogType` for inserting a video.
- `InsertLink` — Defines `DialogType` for inserting a link.
- `InsertTable` — Defines `DialogType` for inserting a table.

---

### BeforeDialogCloseEventArgs

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/beforedialogcloseeventargs>

Event args for `RichTextEditor.beforeDialogClose`. Extends the ej2 `BeforeCloseEventArgs` with the `source` field that identifies the editor feature (e.g. `'Link'`, `'Image'`, `'Table'`) the dialog belongs to.

#### Properties

- `cancel: boolean` — Defines whether the current action can be prevented.
- `closedBy: string` — Returns whether the dialog, is closed by "close icon", "overlayClick", "escape" and "user action".
- `container: HTMLElement` — Returns the root container element of the dialog.
- `element: Element` — Returns the element of the dialog.
- `event: Event` — Returns the original event arguments.
- `isInteracted: boolean` — Determines whether the event is triggered by interaction.
- `preventFocus: boolean` — Gets or sets a value indicating whether to prevent focus from returning to the previously active element after dialog closure.
- `source: string` — The editor feature the sub-component belongs to. Supplied by the caller when the sub-component is created. Undefined for generic sub-components that are not tied to a specific feature.
- `target: HTMLElement | string` — Returns the target element of the dialog.

---

### BeforeDialogOpenEventArgs

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/beforedialogopeneventargs>

Event args for `RichTextEditor.beforeDialogOpen`. Extends the ej2 `BeforeOpenEventArgs` with the `source` field that identifies the editor feature (e.g. `'Link'`, `'Image'`, `'Table'`) the dialog belongs to.

#### Properties

- `cancel: boolean` — Defines whether the current action can be prevented.
- `container: HTMLElement` — Returns the root container element of the dialog.
- `element: Element` — Returns the element of the dialog.
- `maxHeight: string` — Specify the value to override max-height value of dialog.
- `source: string` — The editor feature the sub-component belongs to. Supplied by the caller when the sub-component is created. Undefined for generic sub-components that are not tied to a specific feature.
- `target: HTMLElement | string` — Returns the target element of the dialog.

---

### BeforePopupCloseEventArgs

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/beforepopupcloseeventargs>

Event args for `RichTextEditor.beforePopupClose`. Extends the ej2 `BeforeCloseEventArgs` with the `source` field that identifies the editor feature (e.g. `'Link'`, `'Image'`, `'Table'`) the popup belongs to.

#### Properties

- `cancel: boolean` — Defines whether the current action can be prevented.
- `closedBy: string` — Returns whether the dialog, is closed by "close icon", "overlayClick", "escape" and "user action".
- `container: HTMLElement` — Returns the root container element of the dialog.
- `element: Element` — Returns the element of the dialog.
- `event: Event` — Returns the original event arguments.
- `isInteracted: boolean` — Determines whether the event is triggered by interaction.
- `preventFocus: boolean` — Gets or sets a value indicating whether to prevent focus from returning to the previously active element after dialog closure.
- `source: string` — The editor feature the sub-component belongs to. Supplied by the caller when the sub-component is created. Undefined for generic sub-components that are not tied to a specific feature.
- `target: HTMLElement | string` — Returns the target element of the dialog.

---

### BeforePopupOpenEventArgs

Source: <https://ej2.syncfusion.com/angular/documentation/api/richtexteditor-ui/beforepopupopeneventargs>

Event args for `RichTextEditor.beforePopupOpen`. Extends the ej2 `PopupEventArgs` with the `source` field that identifies the editor feature (e.g. `'Link'`, `'Image'`, `'Table'`) the popup belongs to.

#### Properties

- `animation: AnimationModel` — Specifies the animation Object.
- `cancel: boolean` — Illustrates whether the current action needs to be prevented or not.
- `event: MouseEvent | KeyboardEventArgs | TouchEvent | Object` — Specifies the event.
- `popup: Popup` — Specifies the popup Object.
- `source: string` — The editor feature the sub-component belongs to. Supplied by the caller when the sub-component is created. Undefined for generic sub-components that are not tied to a specific feature.
