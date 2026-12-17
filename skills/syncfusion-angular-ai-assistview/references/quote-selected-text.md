# Quote Selected Text in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Quoting from the UI](#quoting-from-the-ui)
- [Setting or Clearing the Quote from Code](#setting-or-clearing-the-quote-from-code)
- [Length Limit](#length-limit)
- [Properties](#properties)
- [Events](#events)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [Related Topics](#related-topics)

---

## Overview

Quote reply lets a user reply to one part of an AI answer. The user selects text in an assistant response and quotes it. The quote appears above the prompt input, and the user adds a question. The next prompt then refers to that part of the answer.

No property turns quoting on or off. The feature is part of the response area. The public surface is the `setQuotedText` method.

Source of truth: UG page `ai-assistview/quote-reply.md`, checked against `views/thread.ts`, `views/composer.ts` and `core/runtime.ts` in the component source.

## Quoting from the UI

1. The user selects text in an assistant answer.
2. A **Quote in reply** button appears next to the selection.
3. The user activates it, with the mouse, with Enter or Space on the focused button, or with **Alt+Q**.
4. The selected text is placed in the composer as a quote chip above the input.

Alt+Q works only while the quote button is open for a selection and there is quote text. It does nothing otherwise.

The quote chip has a remove button. When the quote came from a known answer, the quote text is also a link that scrolls the conversation back to that answer.

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewModule, AIAssistViewComponent, PromptRequestEventArgs } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        #quoteAIAssistView
        id="aiAssistView"
        [promptSuggestions]="promptSuggestions"
        (promptRequest)="onPromptRequest($event)">
    </ejs-aiassistview>`
})
export class AppComponent {
    @ViewChild('quoteAIAssistView')
    public quoteAIAssistView!: AIAssistViewComponent;

    public promptSuggestions: string[] = ['How do I quote part of an answer?'];

    public onPromptRequest(args: PromptRequestEventArgs): void {
        setTimeout(() => {
            this.quoteAIAssistView.addPromptResponse(
                'Select text in an answer, then choose Quote in reply or press Alt+Q.',
                true
            );
        }, 1000);
    }
}
```

## Setting or Clearing the Quote from Code

`setQuotedText(text: string | null, sourceMessageId?: string): void` sets or clears the quote in the composer.

| Argument | Type | Description |
|---|---|---|
| `text` | `string \| null` | Text to quote. `null` clears the quote. |
| `sourceMessageId` | `string` (optional) | Id of the answer the quote comes from. Used for the link back to that answer. Ignored when it is not a message in the open conversation. |

The quote is applied to the composer of the focused conversation. It is part of the draft that is sent with the next prompt.

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewModule, AIAssistViewComponent } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <button (click)="quoteFirstLine()">Quote first line</button>
    <button (click)="clearQuote()">Clear quote</button>
    <ejs-aiassistview #quoteAIAssistView id="aiAssistView"></ejs-aiassistview>`
})
export class AppComponent {
    @ViewChild('quoteAIAssistView')
    public quoteAIAssistView!: AIAssistViewComponent;

    public quoteFirstLine(): void {
        // Quote the first sentence of a known answer. The id comes from your own message data.
        const answerId: string = 'answer-1';
        this.quoteAIAssistView.setQuotedText('Quote reply lets users reply to part of an answer.', answerId);
    }

    public clearQuote(): void {
        this.quoteAIAssistView.setQuotedText(null);
    }
}
```

Use `setQuotedText` for a "reply to this" button in your own UI, or to pre-fill a quote from another part of your app.

## Length Limit

A quote is limited to **800 characters**. A longer selection is shortened to its first 799 characters, trailing whitespace is removed, and `…` is added. The user sees a toast that says the quote was shortened to its first 800 characters.

This limit applies to quotes made from the UI and from `setQuotedText` alike.

## Properties

Quote reply has no component property. The related settings are on the response and prompt input, not on the quote:

| Name | Where | Description |
|---|---|---|
| `prompts[].response` | `prompts` | The answer text that can be quoted. |
| `sourceMessageId` | `setQuotedText` argument | Links the quote to its answer. |

## Events

Quote reply raises no public event of its own. Quotes travel with the prompt, so use `promptRequest` (see [Events Handling](events-handling.md)) to react to a prompt that was sent after a quote. The jump-back link to a quoted answer is internal.

## Default Behaviour

- Quoting is always available for selected text in an assistant answer.
- Alt+Q is the keyboard path.
- The quote is cleared with the remove button on the chip, or with `setQuotedText(null)`.
- Quotes are capped at 800 characters.

## Edge Cases

- **Empty or whitespace text:** the text is trimmed, and an empty result clears the quote, as `setQuotedText(null)` does.
- **Unknown `sourceMessageId`:** it is ignored when the id is not a message in the open conversation. The quote text is still set, without the link back.
- **Several panes:** the quote is stored in the composer of the pane that holds it. See [Split View](split-view.md).

## Restrictions

- The quote button is offered for a selection inside an assistant answer (per the UG page).
- The limit is 800 characters and cannot be changed.
- The keyboard shortcut Alt+Q is fixed.

## Best Practices

- Keep quoted text short and specific. Quote the sentence the user asks about, not the whole answer.
- When you set a quote from code, pass `sourceMessageId`, so the user can jump back to the original answer.
- After `setQuotedText`, focus the prompt input so the user can type the question. The public method `focusPromptInput()` does this.
- Keep the text you pass under 800 characters. Longer text is shortened by the component, and the user sees a notice.

## Related Topics

- [Methods and Actions](methods-and-actions.md): `setQuotedText` and the other public methods.
- [Sources and Citations](sources-and-citations.md): cited answers that users often quote.
- [Prompt History Recall](prompt-history-recall.md): reusing earlier prompts.
- [Split View](split-view.md): quotes in multiple panes.
