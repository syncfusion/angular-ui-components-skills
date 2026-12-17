# Approval Card Primitive in Angular AI AssistView

## Table of Contents
- [Overview](#overview)
- [Getting Started](#getting-started)
- [Properties](#properties)
- [Preview and Editable Fields](#preview-and-editable-fields)
- [Resolution and State](#resolution-and-state)
- [Events](#events)
- [Methods](#methods)
- [Templates](#templates)
- [Default Behaviour](#default-behaviour)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Related](#related)

---

## Overview

`ApprovalCardPrimitive` asks a person to approve, edit or reject an action that an agent wants to take, such as sending an email, deleting records or changing a file. It shows the proposed action, why the agent wants it, the records it affects, a preview of the change, and optional editable fields.

The primitive is a **controlled** component. The application owns `state` and `resolution`. Every decision (Approve, Reject, Always allow) only raises a cancelable `decision` event; the card then waits for the application to set `state` (or clear `busy`).

The UG page and its snippet import the class from `@syncfusion/ej2-angular-interactive-chat`. The EJ2 source lives in `src/primitives/approval-card/` and is exported from the root package `@syncfusion/ej2-interactive-chat`.

Use this card before an agent acts. Pair it with the [Tool Call](tool-call.md) primitive, which shows the call once it has run.

## Getting Started

The UG snippet asks to send an email. A simulated backend records the decision after a short delay by setting `state` and `resolution`.

```typescript
import { Component, AfterViewInit, OnDestroy, ViewChild, ElementRef } from '@angular/core';
import { ApprovalCardPrimitive } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
  standalone: true,
  selector: 'app-root',
  template: `<div class="primitive-approval-card">
    <section class="demo-section">
      <div #host></div>
    </section>
  </div>`,
})
export class AppComponent implements AfterViewInit, OnDestroy {
  @ViewChild('host', { static: true }) public host!: ElementRef<HTMLElement>;
  private card: any;
  private timers: number[] = [];

  public ngAfterViewInit(): void {
    // The application owns the state: a simulated backend records the decision after a short delay.
    this.card = new ApprovalCardPrimitive({
      title: 'Send email',
      subtitle: 'Support agent',
      risk: 'Medium',
      approveText: 'Send',
      reason: 'The customer asked for a refund confirmation.',
      affectedItems: [{ id: 'ana', label: 'ana@contoso.com', description: 'Recipient' }],
      args: { to: 'ana@contoso.com', subject: 'Your refund', body: 'Hi Ana,\n\nYour refund of $42.00 was issued today.' },
      preview: { type: 'Fields', fields: [{ label: 'To', key: 'to' }, { label: 'Subject', key: 'subject' }], bodyKey: 'body' },
      editableFields: [
        { key: 'to', label: 'To', required: true, pattern: '^\\S+@\\S+\\.\\S+$' },
        { key: 'subject', label: 'Subject', required: true },
        { key: 'body', label: 'Body', type: 'MultilineText' }
      ],
      resolvedText: { Approved: 'Sent' },
      decision: (args: any) => {
        this.timers.push(window.setTimeout(() => {
          this.card.setProperties({
            state: args.decision === 'Reject' ? 'Rejected' : 'Approved',
            resolution: { decision: args.decision, by: 'Ana Trujillo' }
          });
        }, 900));
      }
    } as any, this.host.nativeElement as any);
  }

  public ngOnDestroy(): void {
    this.timers.forEach((id: number) => window.clearTimeout(id));
    this.card.destroy();
  }
}
```

The constructor takes the options object and an optional host element. The `as any` cast matches the UG snippet.

## Properties

### Content

| Property | Type | Default | Description |
|---|---|---|---|
| `title` | `string` | `''` | The proposed action, shown as the card title. |
| `subtitle` | `string` | `''` | A secondary line under the title. |
| `iconCss` | `string` | `''` | CSS classes of the header icon. Empty shows the built-in shield. |
| `risk` | `'Low' \| 'Medium' \| 'High' \| 'Critical'` | `null` | Risk level shown on the card. |
| `reason` | `string` | `''` | Why the agent wants the action. Hidden when `showReason` is `false`. |
| `args` | `object` | `null` | The arguments of the action. Used for the editable fields and for the `decision` args. |
| `affectedItems` | `ApprovalAffectedItem[]` | `[]` | Records the action affects. Each has `id`, `label`, `description`, `iconCss` and `url`. |
| `maxVisibleItems` | `number` | `5` | Number of affected items shown before the "+N more" button. |
| `redactionSettings` | `RedactionSettings` | `null` | Redaction applied to `args` before they reach the DOM, templates and the JSON editor. `null` uses the default key matcher and mask. Events carry real values. |

### Preview and editing

| Property | Type | Default | Description |
|---|---|---|---|
| `preview` | `ApprovalPreview` | `{ type: 'Json' }` | Preview of the action. See [Preview and Editable Fields](#preview-and-editable-fields). |
| `editMode` | `'None' \| 'Json' \| 'Fields' \| 'Selection'` | `'Json'` | The built-in editor of the Edit button. `'None'` hides the Edit button. |
| `editableFields` | `ApprovalEditField[]` | `[]` | Fields the user can edit. |

### Decisions and state

| Property | Type | Default | Description |
|---|---|---|---|
| `state` | `'Pending' \| 'Approved' \| 'Rejected' \| 'Expired' \| 'Cancelled'` | `'Pending'` | The approval state. Set by the application; the card never changes it. |
| `resolution` | `ApprovalResolution` | `{}` | Who decided and how. See [Resolution and State](#resolution-and-state). |
| `busy` | `boolean` | `false` | Set by the card after an uncancelled `decision`; disables every action. Cleared when the application changes `state` or sets `busy` to `false`. |
| `allowAlwaysAllow` | `boolean` | `false` | Shows the Always allow button. |
| `requireRejectReason` | `boolean` | `false` | A rejection needs a reason; without one the reject view shows an error. |
| `expiresAt` | `number` | `null` | Expiry in epoch milliseconds. While set and `Pending`, the header shows a countdown; at zero the card raises `expire` once and disables its actions. |
| `approveText` / `rejectText` / `alwaysAllowText` | `string` | `''` | Button labels. Empty uses the built-in labels. |
| `resolvedText` | `{ [state: string]: string }` | `null` | Text shown once the card is resolved, keyed by state (for example `{ Approved: 'Sent' }`). |

### Sections and icons

| Property | Type | Default | Description |
|---|---|---|---|
| `showReason` | `boolean` | `true` | Shows the reason. |
| `showAffectedItems` | `boolean` | `true` | Shows the affected items. |
| `showPreview` | `boolean` | `true` | Shows the preview. |
| `showResolution` | `boolean` | `true` | Shows the resolved receipt. |
| `editIconCss` | `string` | `''` | CSS classes of the edit icon. |
| `itemIconCss` | `string` | `''` | CSS classes of each affected item icon. |
| `stateIconCss` | `{ [state: string]: string }` | `null` | Icon classes by state. |

The UG table lists `preview`, `affectedItems`, `fields`, `files`, `editableFields`, `resolvedText` and `stateIconCss`. `fields` and `files` are not top-level properties in the source; they are `preview.fields` and `preview.files` (see below).

## Preview and Editable Fields

### `preview`

`preview` is an `ApprovalPreview` child object.

| Field | Type | Default | Description |
|---|---|---|---|
| `type` | `'None' \| 'Command' \| 'Json' \| 'Text' \| 'Fields' \| 'Diff'` | `'Json'` | How the preview is rendered. |
| `command` | `string` | `''` | Command text, when `type` is `Command`. |
| `text` | `string` | `''` | Plain text, when `type` is `Text`. |
| `fields` | `ApprovalPreviewField[]` | `[]` | Key-value rows, when `type` is `Fields`. Each has `label`, `key`, `value` and `itemId`. |
| `bodyKey` | `string` | `''` | Key used for the body text of the preview. The UG does not describe how it is rendered. |
| `files` | `ApprovalDiffFile[]` | `[]` | Changed files, when `type` is `Diff`. Each has `path`, `before` and `after`. |

### `editableFields`

Each `ApprovalEditField` has:

| Field | Type | Default | Description |
|---|---|---|---|
| `key` | `string` | `''` | The key in `args` the field edits. |
| `label` | `string` | `''` | Label of the field. |
| `type` | `'Text' \| 'MultilineText' \| 'Number' \| 'Boolean'` | `'Text'` | Input type. |
| `required` | `boolean` | `false` | The field must not be empty. |
| `pattern` | `string` | `''` | A regular expression the value must match. |
| `placeholder` | `string` | `''` | Placeholder text. |

`editMode` chooses the built-in editor of the Edit button (`'Json'` by default). The UG snippet does not set `editMode`; it relies on `editableFields` and the default mode.

## Resolution and State

`resolution` is an `ApprovalResolution` child object with two fields in the source:

| Field | Type | Default | Description |
|---|---|---|---|
| `decision` | `'Approve' \| 'Reject' \| 'AlwaysAllow'` | `null` | The decision that was made. |
| `by` | `string` | `''` | Who made the decision, shown in the receipt. |

The UG snippet also sets `at`, `reason` and `edited` on `resolution`. These are not declared on `ApprovalResolution` in the source. Use `decision` and `by`, and keep the reason and edit flag in your own state.

The `state` values are `'Pending'`, `'Approved'`, `'Rejected'`, `'Expired'` and `'Cancelled'`. Icons for `Approved`, `Rejected`, `Expired` and `Cancelled` are built in and can be overridden with `stateIconCss`.

## Events

| Event | Args | Cancelable | Fires when |
|---|---|---|---|
| `created` | `Object` | No | The primitive has been rendered. |
| `decision` | `decision`, `args`, `edited`, `selectedItems`, `reason`, `cancel` | Yes | The user approves, rejects or always allows. |
| `edit` | `action` (`'Start' \| 'Apply' \| 'Cancel'`), `args`, `selectedItems`, `cancel` | Yes | The editor opens, applies or is cancelled. |
| `expire` | `expiresAt` | No | `expiresAt` is reached while the card is `Pending`. |

`decision` details:

- `decision` is `'Approve'`, `'Reject'` or `'AlwaysAllow'`.
- `args` is the working copy with real values; masked values are restored.
- `edited` is `true` when the user applied an edit.
- `selectedItems` holds the ids of the selected affected items.
- `reason` is the trimmed rejection reason, empty for Approve and Always allow.
- If you set `cancel = true`, the card stays in its current view with actions enabled. Otherwise the card becomes `busy` until the application changes `state` or sets `busy` to `false`.

## Methods

| Method | Returns | Description |
|---|---|---|
| `approve()` | `void` | Raises `decision` with `Approve`. Does nothing unless the card is `Pending`, in the review view, not `busy` and not expired. |
| `reject(reason?)` | `void` | Raises `decision` with `Reject` and the trimmed reason. When `requireRejectReason` is `true` and the reason is empty, the reject view opens with an error. |
| `alwaysAllow()` | `void` | Raises `decision` with `AlwaysAllow`. Does nothing unless `allowAlwaysAllow` is `true` and Approve is available. |
| `startEdit()` | `void` | Raises `edit` with `Start` and, unless cancelled, opens the editor. |
| `cancelEdit()` | `void` | Raises `edit` with `Cancel` and, unless cancelled, discards the draft. |
| `destroy()` | `void` | Removes the primitive and its event handlers and restores the root attributes it set. |

## Templates

Template properties take a `string` or a `Function`. A Function receives `{ data, state, actions }` (the `PrimitiveTemplateContext` type). Changing `title`, `subtitle`, `risk`, `reason`, `affectedItems`, `args`, `preview`, `resolution`, `state`, `busy`, `redactionSettings` or `expiresAt` re-renders every templated region.

| Template | Replaces |
|---|---|
| `headerTemplate` | The header. |
| `affectedItemTemplate` | Each affected item. |
| `previewTemplate` | The preview. |
| `editTemplate` | The editor. |
| `resolvedTemplate` | The resolved receipt. |
| `footerTemplate` | The action buttons. |

The UG does not document these templates.

## Default Behaviour

- A new card is `state: 'Pending'`, with Approve and Reject available in the review view.
- `preview` defaults to `type: 'Json'`.
- Approve, Reject and Always allow raise `decision` and make the card `busy` until the application responds.
- The header shows a countdown while `expiresAt` is set and the card is `Pending`.
- The card sets its own root attributes (`role`, `aria-*`) and `destroy()` restores the host's values.

## Edge Cases and Restrictions

- The card never changes `state`. If your backend does not respond, the card stays `busy`. Set `busy` to `false` on a timeout or error.
- `approve()`, `reject()` and `alwaysAllow()` do nothing when the card is not `Pending`, is `busy` or has expired, or (for `alwaysAllow()`) when `allowAlwaysAllow` is `false`. Confirm the outcome from the `decision` event rather than assuming it ran.
- With `requireRejectReason` set, an empty rejection opens the reject view with an error instead of rejecting. Without a `reason` argument, `reject()` uses the text in the reason box.
- `expire` fires once when `expiresAt` is reached while `Pending`, and the actions are disabled. The card does not set `state` to `'Expired'`; set it in your `expire` handler.
- `redactionSettings` affects what the DOM, templates and JSON editor show. The `decision` and `edit` event args carry real values.
- The `fields` and `files` keys in the UG are under `preview` in the source.

## Best Practices

- Set `risk` for destructive actions and keep `title` short; put the detail in `preview`.
- Set `expiresAt` for approvals that must not be stale, and set `state: 'Expired'` yourself when the timer fires.
- In the `decision` handler, record the decision with your backend first, then set `state` and `resolution`. Use `cancel = true` for a validation error so the user can fix the input.
- Keep `resolvedText` keyed by the final state so the receipt reads correctly.
- Set `redactionSettings` when `args` contains credentials or personal data.

## Related

- [Tool Call](tool-call.md) shows the tool call the approval is for.
- [Human in the Loop Approval](../human-in-the-loop-approval.md) describes approvals in the built-in AI AssistView.
- [Agent Plan Ask Modes](../agent-plan-ask-modes.md) and [Plans, Checkpoints and Tool Controls](../plans-checkpoints-tool-controls.md) cover plan approval and tool controls.
- [Assist View Basics](../assist-view-basics.md) describes the AI AssistView that the primitives sit beside.
