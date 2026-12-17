# Smart Auto-Scroll in AI AssistView

## Table of Contents
- [Overview](#overview)
- [How a Conversation Scrolls](#how-a-conversation-scrolls)
- [The Scroll-to-Bottom Button](#the-scroll-to-bottom-button)
- [Enabling or Disabling the Button](#enabling-or-disabling-the-button)
- [Scrolling from Code](#scrolling-from-code)
- [Properties](#properties)
- [Methods](#methods)
- [Events](#events)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [Related Topics](#related-topics)

---

## Overview

Smart auto-scroll keeps the latest part of a conversation in view while a response streams in, and leaves the view alone when the user scrolls back to read earlier content. When the user submits a prompt, the component scrolls it to the top of the view, so the question and its answer are shown from the start.

Auto-scroll is built in and needs no setup. The only property is `enableScrollToBottom`, which controls the floating scroll-to-bottom button. Following the stream is always on.

Source of truth: UG page `ai-assistview/assist-view.md` ("Enable scroll to bottom icon"). Behaviour is checked against `dom/scroll-controller.ts`, `views/thread.ts` and `ai-assistview.ts` in the component source. The property and method basics are also in [Assist View Basics](assist-view-basics.md).

## How a Conversation Scrolls

| Moment | What happens |
|---|---|
| User submits a prompt | The prompt is anchored near the top of the view, and follow mode turns on. |
| A response streams | The view follows the end of the response while the user stays at the bottom. |
| The run finishes, user at the bottom | The view stays at the end. |
| The run finishes, user scrolled up | The view stays where it is. The button shows that a new response is ready. |
| User scrolls back to the end | Follow mode turns on again. |

**Follow mode** is the state in which the view tracks the end of the conversation. The component turns follow mode off only on a user action that scrolls upward, never on its own scrolling. These user actions turn follow mode off:

- a mouse-wheel scroll upward;
- a touch move;
- ↑ (ArrowUp), PageUp or Home pressed inside the conversation view;
- dragging the scrollbar upward.

Follow mode turns on again when the view returns to the end of the conversation, within a small threshold.

## The Scroll-to-Bottom Button

When the user is away from the end of the conversation, a floating button appears. It has these states:

| State | Shown when |
|---|---|
| Generating | A response is running and the user is not at the end. |
| New | A response finished while the user was scrolled up. |
| Idle | The user is not at the end, and nothing new has arrived. |
| Hidden | The user is at the end, the conversation is empty, or `enableScrollToBottom` is `false`. |

Clicking the button smooth-scrolls to the bottom and hides it. In the **New** state, a click scrolls to the start of the new response instead, so the user can read it from the top. Ctrl+Down (Cmd+Down on macOS) does the same as the button when focus is inside the component.

Users who prefer less motion get an instant scroll instead of a smooth one.

## Enabling or Disabling the Button

`enableScrollToBottom` shows or hides the button. Default is `true`.

```typescript
import { Component } from '@angular/core';
import { AIAssistViewModule } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-aiassistview id="aiAssistView" [enableScrollToBottom]="showJumpButton" promptPlaceholder="Type a message..."></ejs-aiassistview>`
})
export class AppComponent {
    public showJumpButton: boolean = true;
}
```

When `enableScrollToBottom` is `false`, the button is hidden, but follow mode still works. The view still follows a streaming response, and the user can still scroll back to read earlier content.

## Scrolling from Code

`scrollToBottom()` scrolls the view to the latest message. It does not depend on `enableScrollToBottom`, so a hidden button does not stop the method from working.

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewModule, AIAssistViewComponent } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <button (click)="goToLatest()">Latest</button>
    <ejs-aiassistview #scrollAIAssistView id="aiAssistView" [enableScrollToBottom]="false"></ejs-aiassistview>`
})
export class AppComponent {
    @ViewChild('scrollAIAssistView')
    public scrollAIAssistView!: AIAssistViewComponent;

    public goToLatest(): void {
        this.scrollAIAssistView.scrollToBottom();
    }
}
```

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `enableScrollToBottom` | `boolean` | `true` | Shows the floating scroll-to-bottom button when the user has scrolled away from the latest message. |

## Methods

| Method | Signature | Description |
|---|---|---|
| `scrollToBottom` | `scrollToBottom(): void` | Scrolls to the latest message, as the button does. |

## Events

Auto-scroll raises no events. Use the response events if you need to react to a response finishing. See [Events Handling](events-handling.md).

## Default Behaviour

- Auto-scroll is always on. A submitted prompt is anchored at the top, and the view follows a streaming response.
- The scroll-to-bottom button is shown (`enableScrollToBottom` is `true`).
- Users with reduced-motion settings get instant scrolling.
- Switching to another conversation shows its end.

## Edge Cases

- **Empty conversation:** the button is hidden, because there is nothing to scroll to.
- **Long streamed response:** follow mode keeps the view on the end until the user scrolls up. Scrolling up is the only way to stop it.
- **Scrolled up, response finishes:** the button shows the **New** state, and the view does not jump.
- **`enableScrollToBottom` false and a stream in progress:** the view still follows, and there is no button to return to it. Use `scrollToBottom()` from your own control if you need one.
- **Several panes:** each pane has its own scroll position and follow state. See [Split View](split-view.md).

## Restrictions

- There is no property to turn follow mode off. It changes only with user scrolling.
- There is no event for scroll position or the button state.
- The component does not expose the follow state or the button state as properties.
- To restyle the button, use CSS classes, not inline styles. See [Appearance Customization](appearance-customization.md).

## Best Practices

- Keep `enableScrollToBottom` true in long conversations, so users can find the newest answer after scrolling back.
- Set it to `false` only when you provide your own control that calls `scrollToBottom()`.
- Do not call `scrollToBottom()` on every update. The component already follows a streaming response. Call it after a user action, such as choosing a suggestion from your own UI.
- Do not add your own scroll handler that fights the component's follow mode.

## Related Topics

- [Assist View Basics](assist-view-basics.md): the scroll-to-bottom indicator and its basic configuration.
- [Getting Started](getting-started.md): the automatic scroll behaviour from version 33.1x.
- [Prompt History Recall](prompt-history-recall.md): recalled prompts and the queue while a response runs.
- [Split View](split-view.md): scroll state per pane.
- [Methods and Actions](methods-and-actions.md): the other public methods.
