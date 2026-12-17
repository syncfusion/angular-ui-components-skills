# Multiple-Chat Split View in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Enabling Split View](#enabling-split-view)
- [Opening Conversations in Panes](#opening-conversations-in-panes)
- [Pane Limit](#pane-limit)
- [Working in a Pane](#working-in-a-pane)
- [Events and Methods](#events-and-methods)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)

---

## Overview

Split view shows several conversations side by side in panes, so a user can compare answers or continue two chats at once. Each pane is an independent conversation with its own prompt input, draft, message queue and running response.

A single conversation uses the normal chat layout. The pane grid appears when a second conversation is opened in a pane.

Split view has **no public property**. Panes are created by the user from the conversation history panel, so the history panel must be shown (see [Conversation History](conversation-history.md)).

Source of truth: the UG page `ai-assistview/conversation-history.md`, section "Split view".

## Enabling Split View

Show the conversation history panel with `showConversationHistory`. Panes are then available from that panel.

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewModule, AIAssistViewComponent, PromptRequestEventArgs } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        #splitAIAssistView
        id="aiAssistView"
        [showConversationHistory]="true"
        conversationStorage="Memory"
        promptPlaceholder="Type a message..."
        (promptRequest)="onPromptRequest($event)">
    </ejs-aiassistview>`
})
export class AppComponent {
    @ViewChild('splitAIAssistView')
    public splitAIAssistView!: AIAssistViewComponent;

    public onPromptRequest(args: PromptRequestEventArgs): void {
        setTimeout(() => {
            this.splitAIAssistView.addPromptResponse(
                'Split view opens up to six conversations side by side. Drag a conversation from the history panel onto the chat area to open it in a new pane.'
            );
        }, 1000);
    }
}
```

`conversationStorage="Memory"` keeps the sample self-contained: conversations are cleared on reload.

## Opening Conversations in Panes

Users add a pane in either of two ways, both from the conversation history panel:

| Method | Behaviour |
|---|---|
| Drag a conversation onto the chat area | The drop edge decides the position: left or right of the pane the drop lands beside, or the bottom. A drop onto a pane edge inserts the conversation next to that pane. |
| Options menu on a conversation, **Open in split view** | Adds the conversation as a new pane at the end. |

The **Open in split view** menu item appears only when all of these are true:

- another saved conversation exists (temporary chats are not counted);
- the conversation is not already open in a pane;
- the number of open panes is below the pane limit.

When the limit is reached, opening a pane shows the "split view is full" notice and no pane is added.

Opening a conversation that is already in a pane focuses that pane; it does not add a second copy.

## Pane Limit

The limit is **six panes**. It is built into the component. There is no property to change it, and the component does not expose a public method for it.

## Working in a Pane

- **Focus:** clicking inside a pane, or switching to it, makes it the focused conversation. Composer commands and **Send** act on the focused pane. Focusing a pane raises `conversationChanged` with `action` `selected`.
- **Close:** each pane has a **Close pane** control (`Close pane`). Closing a pane does not delete its conversation. An empty conversation that was opened in a pane stays in the history list.
- **Per-pane state:** each pane keeps its own prompt draft, queued messages and running response. A response that runs in one pane continues while the user works in another.

## Events and Methods

Split view has no events or methods of its own. The following public API is related:

| API | Relation to split view |
|---|---|
| `conversationChanged` | Raised with `action` `selected` when a pane becomes the focused conversation. `ConversationEventArgs` has `conversationId` and `title`. |
| `conversationSave` | Raised when a conversation in any pane is saved. |
| `viewChange` | Raised only when the active view changes. Opening or focusing a pane in the chat view does not raise it. See [Custom Views](custom-views.md). |
| `selectConversation(id)` | Makes the conversation active. It does not add a pane. |
| `createConversation()` | Starts a new conversation in the focused pane. |

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewModule, AIAssistViewComponent, ConversationEventArgs } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        #splitAIAssistView
        id="aiAssistView"
        [showConversationHistory]="true"
        (conversationChanged)="onConversationChanged($event)">
    </ejs-aiassistview>
    <p>Focused conversation: {{ focusedTitle }}</p>`
})
export class AppComponent {
    @ViewChild('splitAIAssistView')
    public splitAIAssistView!: AIAssistViewComponent;

    public focusedTitle: string = '';

    public onConversationChanged(args: ConversationEventArgs): void {
        if (args.action === 'selected') {
            this.focusedTitle = args.title;
        }
    }
}
```

## Default Behaviour

- Split view is always available when the history panel is shown. There is nothing to turn on.
- A single conversation is displayed in the normal chat layout with no pane chrome.
- The first pane is the conversation that was open before any split.
- Pane count is capped at six.

## Edge Cases

- **Full set:** a seventh pane is refused and the "split view is full" notice appears. Close a pane first.
- **Temporary chat:** a temporary chat is not offered as a split target, and a temporary chat is not counted in the "another conversation exists" check.
- **Same conversation twice:** opening a conversation that is already open focuses its pane.
- **Closed empty pane:** the conversation remains in history, so it can be reopened.
- **Deleting a conversation in a pane:** deleting the focused conversation opens a new conversation in that pane, as with `deleteConversation`.

## Restrictions

- No public property, method or event creates or configures panes. Pane creation is a user action in the history panel.
- Panes are only reachable through the conversation history panel. With `showConversationHistory` false, there is no way for the user to open one.
- The six-pane limit cannot be changed.

## Best Practices

- Keep `showConversationHistory` true when split view is part of the experience, and explain drag and drop to users in a banner or suggestion.
- Use `conversationChanged` with `action` `selected` to track which conversation the user is working in, for example to update a title or a sidebar.
- If conversations must outlive a reload, do not use `conversationStorage="Memory"`. Use `LocalStorage` or a `persistenceAdapter`. See [Conversation History](conversation-history.md).
- Do not add your own multi-pane layout around the component. Use the built-in panes.

## Related Topics

- [Conversation History](conversation-history.md): storage, branching and the history panel that hosts split view.
- [Custom Views](custom-views.md): views and `viewChange`.
- [Methods and Actions](methods-and-actions.md): the public methods of the component.
