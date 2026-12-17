# Conversation History in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Showing the History Panel](#showing-the-history-panel)
- [Storing Conversations](#storing-conversations)
- [Managing Conversations from Code](#managing-conversations-from-code)
- [Export](#export)
- [Branching Conversations](#branching-conversations)
- [Events](#events)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [Related Topics](#related-topics)

---

## Overview

The conversation history feature keeps earlier conversations in the AI AssistView. A history panel lists them, so users can start a new chat, return to an earlier one or search for it. Each conversation is stored with its prompts and responses, and can be pinned, archived, renamed, exported or branched.

Multiple conversations can be opened side by side. That is covered in [Split View](split-view.md).

Source of truth: UG page `ai-assistview/conversation-history.md`. Every property, method and event below was checked against `src/ai-assistview/ai-assistview.ts` and `ai-assistview-interfaces.ts`.

## Showing the History Panel

`showConversationHistory` shows the panel when `true`.

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewModule, AIAssistViewComponent, PromptRequestEventArgs } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        #historyAIAssistView
        id="aiAssistView"
        [showConversationHistory]="true"
        conversationStorage="LocalStorage"
        promptPlaceholder="Type a message..."
        (promptRequest)="onPromptRequest($event)">
    </ejs-aiassistview>`
})
export class AppComponent {
    @ViewChild('historyAIAssistView')
    public historyAIAssistView!: AIAssistViewComponent;

    public onPromptRequest(args: PromptRequestEventArgs): void {
        setTimeout(() => {
            this.historyAIAssistView.addPromptResponse(
                'Start a conversation, then open the history panel to return to an earlier one.'
            );
        }, 1000);
    }
}
```

### Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `showConversationHistory` | `boolean` | `false` | Shows the history panel (new chat, search and the conversation list). |
| `conversationHistory` | `ConversationModel[]` | `[]` | Earlier conversations shown in the panel. Set it to load conversations on start-up. |
| `activeConversationId` | `string` | `''` | Id of the open conversation. Updated when the user opens another. |
| `conversationStorage` | `ConversationStorage \| string` | `'Auto'` | Where conversations are kept: `Memory`, `LocalStorage` or `Auto`. |
| `persistenceAdapter` | `PersistenceAdapter` | `null` | Your own storage. When set, `conversationStorage` is ignored. |
| `allowConversationExport` | `boolean` | `true` | Lets users export a conversation as Markdown or JSON from the header. |
| `allowTemporaryChat` | `boolean` | `true` | Lets users start a temporary conversation that is not saved. |
| `allowConversationBranching` | `boolean` | `true` | Lets users branch a conversation into a new one and list its branches. |

`ConversationModel` has these fields, from the `Conversation` class:

| Field | Type | Default |
|---|---|---|
| `id` | `string` | `''` |
| `title` | `string` | `''` |
| `time` | `string` | `''` (ISO string or timestamp) |
| `isPinned` | `boolean` | `false` |
| `isArchived` | `boolean` | `false` |
| `prompts` | `PromptModel[]` | `[]` |

### Loading Conversations on Start-up

```typescript
import { Component } from '@angular/core';
import { AIAssistViewModule, ConversationModel } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        id="aiAssistView"
        [showConversationHistory]="true"
        [conversationHistory]="conversations"
        [activeConversationId]="activeId"
        conversationStorage="Memory">
    </ejs-aiassistview>`
})
export class AppComponent {
    public activeId: string = 'chat-1';
    public conversations: ConversationModel[] = [
        {
            id: 'chat-1',
            title: 'Project planning',
            time: '2025-01-10T09:00:00Z',
            isPinned: true,
            isArchived: false,
            prompts: [{ prompt: 'Draft a project timeline.', response: 'Here is a six-week timeline.' }]
        }
    ];
}
```

## Storing Conversations

`conversationStorage` sets where conversations are kept:

| Value | Behaviour |
|---|---|
| `Memory` | Kept in memory. Cleared when the page reloads. |
| `LocalStorage` | Kept in this browser. |
| `Auto` | Uses `LocalStorage`. This is the default. |

To keep conversations in your own store, such as IndexedDB or a server, set `persistenceAdapter`. The adapter object has these methods:

| Method | Purpose |
|---|---|
| `loadThreads()` | Returns a `Promise` of the saved conversations. |
| `saveThread(thread)` | Saves one conversation. |
| `deleteThread(id)` | Deletes one conversation and its draft. |
| `deleteAll()` | Deletes every conversation. |
| `loadPreferences()` | Returns a `Promise` of the saved preferences. |
| `savePreferences(p)` | Saves the preferences. |
| `loadDraft(threadId)` | Returns a `Promise` of the saved draft, or `null`. |
| `saveDraft(threadId, d)` | Saves or clears a draft. |

```typescript
import { Component } from '@angular/core';
import { AIAssistViewModule } from '@syncfusion/ej2-angular-interactive-chat';

// Minimal in-memory adapter. Replace the bodies with IndexedDB or server calls.
const store: { threads: { [id: string]: any }; prefs: any; drafts: { [id: string]: any } } = { threads: {}, prefs: {}, drafts: {} };

const adapter: any = {
    loadThreads: (): Promise<any[]> => Promise.resolve(Object.keys(store.threads).map((k: string): any => store.threads[k as string])),
    saveThread: (thread: any): void => { if (!thread.temporary) { store.threads[thread.id] = thread; } },
    deleteThread: (id: string): void => { delete store.threads[id as string]; delete store.drafts[id as string]; },
    deleteAll: (): void => { store.threads = {}; store.drafts = {}; },
    loadPreferences: (): Promise<any> => Promise.resolve(store.prefs),
    savePreferences: (p: any): void => { store.prefs = p; },
    loadDraft: (threadId: string): Promise<any> => Promise.resolve(store.drafts[threadId as string] || null),
    saveDraft: (threadId: string, d: any): void => { store.drafts[threadId as string] = d; }
};

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-aiassistview id="aiAssistView" [showConversationHistory]="true" [persistenceAdapter]="persistenceAdapter"></ejs-aiassistview>`
})
export class AppComponent {
    public persistenceAdapter: any = adapter;
}
```

Temporary chats are never passed to the adapter.

## Managing Conversations from Code

| Method | Signature | Returns | Notes |
|---|---|---|---|
| `createConversation` | `createConversation(): string` | Id of the new conversation | Starts a new chat and opens it. |
| `selectConversation` | `selectConversation(id: string): void` | `void` | Opens the conversation. Switches to the chat view first. |
| `deleteConversation` | `deleteConversation(id: string): boolean` | `true` when it existed | Deletes without a confirmation. Deleting the open conversation opens a new one. |
| `deleteAllConversations` | `deleteAllConversations(): void` | `void` | Deletes every conversation and its draft, then opens a new one. Raises `conversationsCleared`. |

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewModule, AIAssistViewComponent } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <button (click)="newChat()">New chat</button>
    <button (click)="clearAll()">Delete all</button>
    <ejs-aiassistview #historyAIAssistView id="aiAssistView" [showConversationHistory]="true" conversationStorage="LocalStorage"></ejs-aiassistview>`
})
export class AppComponent {
    @ViewChild('historyAIAssistView')
    public historyAIAssistView!: AIAssistViewComponent;

    public newChat(): void {
        const id: string = this.historyAIAssistView.createConversation();
        console.log('Opened', id);
    }

    public clearAll(): void {
        this.historyAIAssistView.deleteAllConversations();
    }
}
```

## Export

`exportConversation(format: string): string` returns the open conversation as text.

| `format` | Result |
|---|---|
| `'md'` | Markdown. |
| any other value | JSON. |

The method **returns** the text. It does not start a download. Save it yourself, for example with a `Blob` and an anchor element. It returns `''` when nothing has been sent in the conversation.

The export is available to users from the header when `allowConversationExport` is `true`.

## Branching Conversations

When `allowConversationBranching` is `true`, users can branch a conversation into a new one with **Branch in new chat**. The new conversation holds the messages up to the chosen point.

| Method | Signature | Returns |
|---|---|---|
| `forkConversation` | `forkConversation(messageId?: string): string` | Id of the new conversation, or `null` when it could not be branched. Without `messageId`, the latest message is used. |
| `getBranches` | `getBranches(): BranchInfo[]` | Branches of the open conversation. |

`BranchInfo` has `leafId`, `prompt`, `preview`, `length`, `updatedAt` and `active`. `forkConversation` raises `conversationForked`.

Branches created by **Regenerate** and **Edit** are also listed by `getBranches`. These are versions of the same conversation, not new conversations.

## Events

| Event | Args type | Fires when | Args |
|---|---|---|---|
| `conversationChanged` | `ConversationEventArgs` | A conversation is created, selected, deleted, renamed, pinned or archived. | `action` (`created`, `selected`, `deleted`, `renamed`, `pinned`, `archived`), `conversationId`, `title`, `isPinned` (pinned only), `isArchived` (archived only). |
| `conversationSave` | `ConversationEventArgs` | A conversation is saved. | `conversationId`, `title`, `conversation` (the saved data). `action` is absent. |
| `conversationsCleared` | `Object` | All conversations are cleared. | `{}` |
| `conversationForked` | `ConversationEventArgs` | A conversation is branched. | `conversationId` (new), `title`, `sourceConversationId`, `messageId`. |
| `viewChange` | `ViewChangeEventArgs` | The active view changes. | `view`, `previousView`, `activeView`, `previousActiveView`. |

```typescript
import { Component } from '@angular/core';
import { AIAssistViewModule, ConversationEventArgs } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        id="aiAssistView"
        [showConversationHistory]="true"
        (conversationChanged)="onChanged($event)"
        (conversationSave)="onSave($event)"
        (conversationsCleared)="onCleared()">
    </ejs-aiassistview>`
})
export class AppComponent {
    public onChanged(args: ConversationEventArgs): void {
        if (args.action === 'deleted') {
            console.log('Deleted', args.conversationId);
        }
    }

    public onSave(args: ConversationEventArgs): void {
        console.log('Saved', args.conversationId, args.conversation);
    }

    public onCleared(): void {
        console.log('All conversations cleared');
    }
}
```

`viewChange` is raised only when the view really changes. Selecting a conversation while the chat view is already shown does not raise it. See [Custom Views](custom-views.md).

## Default Behaviour

- The history panel is hidden (`showConversationHistory` is `false`).
- Conversations are stored with `conversationStorage` set to `Auto`, which uses `LocalStorage`.
- Export, temporary chat and branching are all allowed.

## Edge Cases

- **`persistenceAdapter` and `conversationStorage`:** when an adapter is set, `conversationStorage` is ignored.
- **Temporary chats:** these are never saved and never passed to the adapter.
- **Deleting the open conversation:** a new conversation is opened.
- **Empty conversations:** `exportConversation` returns `''`.
- **`activeConversationId`:** the component updates it after each conversation change, before `conversationChanged` or `conversationSave` is raised, so handlers read the open conversation. Treat it as read-only in your code and read it from the event or from the component.

## Restrictions

- `exportConversation` returns text only. Downloading is the host's job.
- `deleteConversation` and `deleteAllConversations` do not ask for confirmation. Ask in your own UI first.
- `Memory` lasts only for the page load. `LocalStorage` is kept in one browser. Use `persistenceAdapter` for data that must follow the user to another device.

## Best Practices

- Use `conversationStorage="Memory"` for demos and tests. Use `LocalStorage` or a `persistenceAdapter` for real apps.
- Save from `conversationSave`, and use `conversationChanged` for side effects such as analytics or a sidebar title.
- Load saved conversations into `conversationHistory` before showing the component, so the first render has the list.
- Confirm destructive actions yourself before calling `deleteAllConversations`.
- Keep `allowTemporaryChat` true only when your data policy allows unsaved chats.

## Related Topics

- [Split View](split-view.md): open several conversations side by side.
- [Assist View Basics](assist-view-basics.md): the `prompts` collection and prompt-response data.
- [Toolbar Items](toolbar-items.md): header toolbar items, including export actions.
- [Custom Views](custom-views.md): views and `viewChange`.
- [Methods and Actions](methods-and-actions.md): the other public methods.
- [File Attachments](file-attachments.md): attachments kept with a conversation.
