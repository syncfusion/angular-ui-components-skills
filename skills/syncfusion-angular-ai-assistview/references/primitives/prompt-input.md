# Prompt Input Primitive in Angular AI AssistView

## Table of Contents
- [Overview](#overview)
- [Getting Started](#getting-started)
- [Properties](#properties)
- [Events](#events)
- [Methods](#methods)
- [Templates](#templates)
- [Default Behaviour](#default-behaviour)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Related](#related)

---

## Overview

`PromptInputPrimitive` is a standalone composer. It holds the prompt text, file attachments, context chips, toolbar buttons and dictation, and it raises cancelable events when a prompt is sent or a run is stopped. It is not the built-in prompt input of `ejs-aiassistview`; use it when you build your own chat surface.

The UG page and its snippet import the class from `@syncfusion/ej2-angular-interactive-chat`. In the EJ2 source the class lives in `src/primitives/prompt-input/` and is exported from the root package `@syncfusion/ej2-interactive-chat`. See [Import Name](#getting-started).

The primitive is a plain component class (it extends the EJ2 `Component` base). It is not an Angular component, so you create it in code, attach it to a host element with `appendTo()`, and destroy it in `ngOnDestroy`.

## Getting Started

The UG snippet creates the primitive in `ngAfterViewInit`, appends it to a host `<div>`, and keeps a simple message list in the component.

```typescript
import { Component, AfterViewInit, OnDestroy, ViewChild, ElementRef } from '@angular/core';
import { PromptInputPrimitive } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
  standalone: true,
  selector: 'app-root',
  template: `<div class="primitive-prompt-input">
    <div class="demo-chat">
      <div class="demo-thread" aria-live="polite">
        @for (text of messages; track $index) {
          <div class="demo-msg" data-role="user">{{ text }}</div>
        }
      </div>
      <div #host></div>
    </div>
    <p>Status: {{ status }}</p>
  </div>`,
})
export class AppComponent implements AfterViewInit, OnDestroy {
  @ViewChild('host', { static: true }) public host!: ElementRef<HTMLElement>;
  public messages: string[] = [];
  public status: string = 'Ready';
  private prompt: any;

  public ngAfterViewInit(): void {
    this.prompt = new PromptInputPrimitive({
      placeholder: 'Ask about this quarter\'s numbers',
      allowAttachments: true,
      maxAttachments: 5,
      showCounter: true,
      maxLength: 400,
      toolbarItems: [
        { id: 'web', text: 'Search', iconCss: 'e-icons e-search', tooltip: 'Search the web', toggle: true }
      ],
      beforeSend: (args: any) => {
        this.messages = this.messages.concat(args.payload.text);
        this.status = 'Submitted';
        setTimeout(() => { this.status = 'Ready'; }, 1000);
      },
      beforeStop: () => { this.status = 'Ready'; }
    } as any);
    this.prompt.appendTo(this.host.nativeElement);
  }

  public ngOnDestroy(): void {
    this.prompt.destroy();
  }
}
```

`main.ts` bootstraps the component with `bootstrapApplication(AppComponent)`.

> Note: the UG snippet casts the options object with `as any`, because the event handlers are typed by the source event args rather than by the Angular package.

## Properties

All properties are set through the constructor options object or with `setProperties()`. Defaults come from the source.

### Core

| Property | Type | Default | Description |
|---|---|---|---|
| `value` | `string` | `''` | The prompt text. |
| `placeholder` | `string` | `''` | Placeholder text of the input. |
| `ariaLabel` | `string` | `''` | Accessible label of the input. |
| `mode` | `'Single' \| 'Multi' \| 'Auto'` | `'Auto'` | Single-line or multi-line layout. |
| `minRows` | `number` | `1` | Minimum rows of a multi-line input. |
| `maxRows` | `number` | `8` | Maximum rows before the input scrolls. |
| `maxLength` | `number` | `null` | Maximum characters allowed. |
| `showCounter` | `boolean` | `true` | Shows the character counter. |
| `status` | `'Ready' \| 'Submitted' \| 'Streaming' \| 'Error'` | `'Ready'` | Status of the composer. The control does not change it on send; the application owns it. |
| `errorText` | `string` | `''` | Error message shown with the input. |
| `disabled` | `boolean` | `false` | Disables the control. |
| `readonly` | `boolean` | `false` | Makes the control read-only. |
| `payloadData` | `Object` | `null` | Extra data copied into `getPayload().data`. |

### Sending

| Property | Type | Default | Description |
|---|---|---|---|
| `submitOnEnter` | `boolean` | `true` | Enter sends the prompt. |
| `showStop` | `boolean` | `true` | Shows the stop button while a run is in progress. |
| `clearOnSend` | `boolean` | `true` | Clears the text after a send. |
| `trimOnSend` | `boolean` | `true` | Trims the text in the payload. |
| `allowEmptySend` | `boolean` | `false` | Allows sending an empty prompt. |

### Attachments

| Property | Type | Default | Description |
|---|---|---|---|
| `allowAttachments` | `boolean` | `true` | Allows files to be attached. |
| `allowedTypes` | `string` | `''` | Comma-separated MIME types, `type/*` wildcards or extensions. Empty accepts any type. |
| `maxAttachments` | `number` | `10` | Maximum number of attachments. |
| `maxFileSize` | `number` | `20971520` | Maximum file size in bytes (20 MB). |
| `attachments` | `PromptInputAttachment[]` | `[]` | Attached files. Each item has `id`, `name`, `type`, `size`, `status` (`'Uploading' \| 'Ready' \| 'Error'`), `progress`, `url`, `previewUrl`, `errorText` and `data`. |
| `dropTarget` | `string` | `'Self'` | Where files can be dropped: `Self`, `Document` or a CSS selector. |
| `showDropzone` | `boolean` | `false` | Shows the inline dropzone. |
| `fileIconCss` | `{ [extension: string]: string }` | `null` | Icon classes by file extension, for example `{ pdf: 'e-icons e-pdf' }`. |

### Context, toolbar and dictation

| Property | Type | Default | Description |
|---|---|---|---|
| `contextItems` | `PromptInputContextItem[]` | `[]` | Chips shown above the input. Each item has `id`, `kind`, `label`, `value`, `iconCss`, `removable` (default `true`) and `persistent` (default `false`). |
| `toolbarItems` | `PromptInputToolbarItem[]` | `[]` | Extra toolbar buttons. Each item has `id`, `text`, `iconCss`, `tooltip`, `align` (`'Start' \| 'End'`, default `'Start'`), `toggle`, `pressed` and `disabled`. |
| `allowDictation` | `boolean` | `true` | Offers dictation. |
| `dictationSettings` | `PromptInputDictationSettings` | `{}` | Dictation settings: `lang` (default `''`) and `provider`. |

### Icons

| Property | Type | Default | Description |
|---|---|---|---|
| `attachIconCss` / `micIconCss` / `sendIconCss` / `stopIconCss` / `removeIconCss` / `dropIconCss` | `string` | `''` | CSS classes of the built-in icons. Empty uses the built-in icon. |

## Events

Events are set as options (for example `beforeSend: (args) => {...}`). Cancelable events set `args.cancel = true` to stop the action.

| Event | Args | Cancelable | Fires when |
|---|---|---|---|
| `created` | `Object` | No | The primitive has been rendered. |
| `valueChange` | `value`, `previousValue`, `isInteracted` | No | The prompt text changes. `isInteracted` is `true` when the user typed. |
| `beforeSend` | `payload`, `cancel` | Yes | A prompt is about to be sent. `payload` has `text`, `attachments`, `context`, `data` and `inputMethod`. Set `cancel` to keep the draft. |
| `beforeStop` | `status`, `cancel` | Yes | A stop is requested. Set `cancel` to keep the run going. |
| `attachmentAdd` | `attachment`, `file?`, `cancel` | Yes | A file is added. |
| `attachmentRemove` | `attachment`, `file?`, `cancel` | Yes | An attachment is removed. |
| `attachmentPreview` | `attachment`, `file?`, `cancel` | Yes | The user previews an attachment. |
| `attachmentRejected` | `file`, `reason`, `message` | No | A file fails validation. `reason` is `'Count' \| 'Type' \| 'Size'`. |
| `contextRemove` | `item`, `cancel` | Yes | A context item is removed. Set `cancel` to keep it. |
| `toolbarItemClick` | `item`, `cancel` | Yes | A toolbar item is clicked. |
| `dictationStart` | `cancel?` | Yes | Dictation is starting. Set `cancel` to stop the start. |
| `dictationEnd` | `transcript?`, `cancelled?`, `error?` | No | Dictation ends. `error` holds the error name when recognition failed. |

The UG lists the events by name only. The table above adds the arguments and cancelability from `PromptInputSendEventArgs` and the other `*EventArgs` interfaces in the source.

## Methods

| Method | Returns | Description |
|---|---|---|
| `send()` | `boolean` | Sends the draft, as the submit button does. Returns `false` when sending is unavailable or `beforeSend` was canceled. |
| `stop()` | `void` | Requests a stop, as the submit button does during a run. It does not change `status`. |
| `clear()` | `void` | Clears the prompt text. |
| `focusInput()` | `void` | Moves focus to the input. |
| `addFiles(files)` | `void` | Adds `File[]` or a `FileList`, subject to `allowedTypes`, `maxAttachments` and `maxFileSize`. |
| `updateAttachment(id, changes)` | `void` | Updates an attachment, for example `status` or `progress`. |
| `removeAttachment(id)` | `void` | Removes an attachment. |
| `getPayload()` | `PromptInputPayload` | Returns `text`, the `Ready` attachments, `context`, a copy of `payloadData` and `inputMethod`. |
| `startDictation()` | `void` | Starts dictation. |
| `stopDictation(insert?)` | `void` | Stops dictation. `insert` defaults to `true`, which inserts the transcript. |
| `destroy()` | `void` | Removes the primitive and its event handlers. |

## Templates

Template properties take a `string` or a `Function`. The primitive renders each template with a context of `{ data, state, actions }` (the `PrimitiveTemplateContext` type in `src/primitives/common/base.ts`). When no template is set, the built-in content is rendered.

| Template | Replaces |
|---|---|
| `headerTemplate` | The header area. |
| `footerTemplate` | The footer area. |
| `toolsTemplate` | The tools area. |
| `actionsTemplate` | The action buttons. |
| `attachmentTemplate` | Each attachment chip. |
| `contextItemTemplate` | Each context chip. |

The UG does not document these templates. They come from the source `PromptInputPrimitive` class.

## Default Behaviour

- Pressing Enter sends the prompt when `submitOnEnter` is `true` (the default).
- `send()` trims the text (`trimOnSend`) and clears the draft (`clearOnSend`) after `beforeSend` is not canceled.
- `send()` is refused (returns `false`) while the composer is disabled or read-only, while it is recording dictation, when the text is longer than `maxLength`, when an attachment is still `Uploading`, or while a run is in progress.
- Files are validated on add. A file that breaks `allowedTypes`, `maxFileSize` or `maxAttachments` raises `attachmentRejected` and is not added.
- The control never assigns `status` itself. The application sets `Submitted`, `Streaming` or `Error` (for example from `beforeSend`).

## Edge Cases and Restrictions

- `beforeSend` runs before the draft is cleared. If you cancel it, the draft stays.
- `getPayload()` returns the `Ready` attachments; `Uploading` and `Error` attachments are not in the payload.
- `payloadData` is deep-copied into `payload.data`. Changing the object later does not change a payload you already received.
- `clear()` removes the text, the attachments and the context items whose `persistent` is `false`. Items with `persistent: true` survive a clear.
- `stop()` does not change `status`; the application decides what the stopped run looks like.
- After `destroy()` the instance must not be used. Call it in `ngOnDestroy`, as the UG snippet does.

## Best Practices

- Use `setProperties()` to change several options at once instead of recreating the primitive.
- Push the sent message into your own thread in `beforeSend`, then update `status` and start your agent run from your own service.
- Validate file types on the server as well; `allowedTypes` is a client-side guard.
- Keep `beforeStop` short: decide whether to cancel, and let your service stop the run.

## Related

- [Assist View Basics](../assist-view-basics.md) describes the built-in prompt input of `ejs-aiassistview`.
- [File Attachments](../file-attachments.md) covers attachments in the AI AssistView.
- [Tool Activity Display](../tool-activity-display.md) and [Tool Call](tool-call.md) show what the agent does after a prompt is sent.
