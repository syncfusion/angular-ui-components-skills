# Collaboration: Comments, Track Changes, Version History and Real-Time Editing

The four review and collaboration features of the Angular Modern Rich Text Editor. None of them is part of
`basicExtension` or `standardExtension`: each must be added to the `extensions` input explicitly, and each has its own
settings input, toolbar items and a programmatic API under `this.rteObj.ui.<feature>`.

All snippets import from `@syncfusion/ej2-angular-richtexteditor-ui`, which re-exports the extensions, settings model types and event argument types.

## Table of Contents
- [Overview: which extension, settings and toolbar item](#overview-which-extension-settings-and-toolbar-item)
- [Comments](#comments)
- [Track Changes](#track-changes)
- [Version History](#version-history)
- [Real-Time Collaboration (Yjs)](#real-time-collaboration-yjs)
- [Combining collaboration with comments, track changes and version history](#combining-collaboration-with-comments-track-changes-and-version-history)
- [Use case: collaborative document editor](#use-case-collaborative-document-editor)
- [Common use cases](#common-use-cases)
- [Troubleshooting](#troubleshooting)

## Overview: which extension, settings and toolbar item

| Feature | Extension | Settings input | Toolbar items | Programmatic API |
|---|---|---|---|---|
| Comments | `commentsExtension` | `commentSettings` (`CommentSettingsModel`) | `AddComment`, `ViewComments` | `this.rteObj.ui.comment` |
| Track Changes | `trackChangesExtension` | `trackChangesSettings` (`TrackChangesSettingsModel`) | `TrackChanges` | `this.rteObj.ui.trackChanges` |
| Version History | `versionHistoryExtension` | `versionHistorySettings` (`VersionHistorySettingsModel`) | `VersionHistory` | `this.rteObj.ui.versionHistory` |
| Real-time collaboration | `collaborationExtension` | `collaborationSettings` (`CollaborationSettingsModel`) | none (collaborators bar appears above the toolbar) | none |

Rules that apply to all four:
- Add the extension AND the toolbar item. A preset never adds these items to the toolbar; the default toolbar
  (`basicExtension` items) does not contain them.
- `ui.comment`, `ui.trackChanges` and `ui.versionHistory` are `undefined` when the matching
  extension is not loaded. Always use optional chaining (`this.rteObj.ui.comment?.addThread(...)`). Use `rteObj` only after `ngAfterViewInit` / `(created)`.
- Feature events (`commentChange`, `changeRecorded`, `created`, ...) are set INSIDE the settings object, not as
  template outputs on `ejs-richtexteditor-ui`. (The editor's own `(created)`, `(beforeCommandExecute)` and `(commandExecuted)` stay template outputs.) Use arrow-function class fields or `.bind(this)` when a callback needs `this`.
- Bind the settings objects as typed class fields (`[commentSettings]="commentSettings"`). Most settings are read when the extension is bound
  (at creation); to change them later, destroy and re-create the component with `@if (show)` / `*ngIf`.
- A read-only (`[readOnly]="true"`) or disabled (`[enabled]="false"`) editor refuses every comment change, does not resolve
  tracked changes, and refuses version changes (listing and viewing versions stays available).

Theme CSS (one import covers all editor UI, including the sidebar panels):

```css
@import '../node_modules/@syncfusion/ej2-tailwind3-theme/styles/richtexteditor-ui/index.css';
```

---

## Comments

Comments attach a thread to selected text. A thread has a first message and replies; it can be resolved and
reopened. Commented text is highlighted; clicking it opens the thread. The Comments panel (sidebar) lists threads
and filters them by status (open / resolved).

**Required:** `commentsExtension` + `commentSettings.user`. Without `user`, every comment change is refused.

| Toolbar item | Action |
|---|---|
| `AddComment` | Opens the comment box for the selected text. Shortcut Ctrl + Alt + M (Cmd + Option + M on macOS); `keyBindings` key `comment` |
| `ViewComments` | Opens the Comments panel in the sidebar |

### commentSettings

From `src/richtexteditor-ui/model/comment-settings.ts`.

| Property | Type | Default | Description |
|---|---|---|---|
| `user` | `CommentUser` | `null` | Local user: `id`, `name`, optional `avatarUrl`, `color`. Required for any change. Only the author of a message can edit or delete it |
| `documentId` | `string` | `'default'` | Key the provider uses to load and save the threads of this document |
| `provider` | `CommentProvider` | `null` | Persistence provider. Without one, comments live only in the current editor session |
| `orphanPolicy` | `CommentOrphanPolicy` | `'resolve'` | What happens when all commented text is deleted: `'resolve'` (thread moves to Resolved), `'keep'` (stays open without highlight), `'delete'` (thread deleted, `beforeCommentDelete` raised first) |
| `canPerform` | `(action: CommentPermissionAction, actor: { readonly id: string }) => boolean` | `null` | Permission hook. Return `false` to refuse |
| `commentChange` | event | | After comment state changes |
| `beforeCommentDelete` | event | | Before a thread is deleted (cancelable) |
| `commentSyncStateChange` | event | | Provider load / failure / recovery state |

### Enable comments

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, standardExtension, commentsExtension, CommentSettingsModel,
    ToolbarSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [extensions]="extensions" [commentSettings]="commentSettings" [toolbarSettings]="toolbarSettings"></ejs-richtexteditor-ui>`
})
export class App {
    public extensions: any[] = [standardExtension, commentsExtension];

    public commentSettings: CommentSettingsModel = {
        user: { id: 'u1', name: 'Alex Morgan' },
        documentId: 'article-42'
    };

    public toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'AddComment', 'ViewComments'] };
}
```

### Store comments in the browser: IndexedDbCommentProvider

`IndexedDbCommentProvider` is exported by the package. The constructor takes a database name.

```ts
import { IndexedDbCommentProvider, CommentSettingsModel } from '@syncfusion/ej2-angular-richtexteditor-ui';

public commentSettings: CommentSettingsModel = {
    user: { id: 'u1', name: 'Alex Morgan', color: '#2563EB' },
    documentId: 'article-42',
    provider: new IndexedDbCommentProvider('my-app-comments')
};
```

### Store comments on your server: custom CommentProvider

Implement the `CommentProvider` interface (type exported by the package). Every method returns a promise.

| Member | Required | Description |
|---|---|---|
| `id` | Yes | Stable provider name |
| `loadThreads(documentId)` | Yes | Returns every thread of the document |
| `createThread(thread)` | Yes | Saves a new thread, returns the saved thread |
| `updateThread(thread, baseVersion?)` | Yes | Replaces a saved thread, returns it. `baseVersion` = version the editor last saw (conflict detection) |
| `deleteThread(threadId)` | Yes | Marks a thread deleted |
| `purgeThread(threadId)` | Yes | Removes a thread permanently |
| `subscribe(listener)` | Yes | Lets the provider push changes made elsewhere; returns an unsubscribe function |
| `connect(context)`, `disconnect()` | No | Open / close the connection. `context` has `documentId` and `user` |
| `createComment`, `updateComment`, `deleteComment` | No | Save a single reply. Without them, replies are saved through `updateThread` with the whole thread |

Note: `CommentProvider`, `CommentThread` and the member signatures come from `@syncfusion/ej2-headless-editor`
and are re-exported as types by the package; the table follows the product docs and could not be fully checked
in the editor source.

In Angular, a provider that calls your API can use `HttpClient` from an injected service. The sample below uses `fetch` so it stays independent of the injector; use `firstValueFrom(this.http.get(...))` if you prefer `HttpClient` (keep your auth interceptor).

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, standardExtension, commentsExtension, CommentProvider, CommentThread,
    CommentSettingsModel, ToolbarSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

const baseUrl: string = '/api/comments';

function send(url: string, method: string, body?: Object): Promise<any> {
    return fetch(url, {
        method: method,
        headers: {
            'Content-Type': 'application/json',
            Authorization: 'Bearer ' + (sessionStorage.getItem('token') || '')
        },
        body: body ? JSON.stringify(body) : undefined
    }).then((response: Response) => {
        if (!response.ok) {
            throw new Error('Comment request failed: ' + response.status);
        }
        return response.status === 204 ? undefined : response.json();
    });
}

const serverProvider: CommentProvider = {
    id: 'server',
    loadThreads: (documentId: string): Promise<CommentThread[]> =>
        send(baseUrl + '?documentId=' + encodeURIComponent(documentId), 'GET'),
    createThread: (thread: CommentThread): Promise<CommentThread> => send(baseUrl, 'POST', thread),
    updateThread: (thread: CommentThread): Promise<CommentThread> => send(baseUrl + '/' + thread.id, 'PUT', thread),
    deleteThread: (threadId: string): Promise<void> => send(baseUrl + '/' + threadId, 'DELETE'),
    purgeThread: (threadId: string): Promise<void> => send(baseUrl + '/' + threadId + '?purge=true', 'DELETE'),
    subscribe: (): (() => void) => () => { /* no server push in this sample */ }
};

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [extensions]="extensions" [commentSettings]="commentSettings" [toolbarSettings]="toolbarSettings"></ejs-richtexteditor-ui>`
})
export class App {
    public extensions: any[] = [standardExtension, commentsExtension];

    public commentSettings: CommentSettingsModel = {
        user: { id: 'u1', name: 'Alex Morgan' },
        documentId: 'article-42',
        provider: serverProvider,
        commentSyncStateChange: (args): void => {
            if (args.status === 'error') {
                console.warn('Comments not saved:', args.reason, args.error);
            }
        }
    };

    public toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'AddComment', 'ViewComments'] };
}
```

When a provider call fails, the editor keeps the user's changes and raises `commentSyncStateChange` with
`status: 'error'`; `reason` is `'loadFailed'` (threads could not be loaded) or `'providerError'` (a change could not be
saved). After the next successful save it reports `status: 'ready'` with `reason: 'providerRecovered'`.

### Control comment permissions (canPerform)

```ts
public commentSettings: CommentSettingsModel = {
    user: { id: 'u1', name: 'Alex Morgan' },
    // Viewers may comment and reply, but may not delete threads.
    canPerform: (action): boolean => action !== 'delete'
};
```

Note: the `CommentPermissionAction` type lists `'create' | 'edit' | 'delete' | 'resolve' | 'reopen'`. The source
documents that the comments engine passes `'create'` for every change except a thread delete, and `'delete'` for a
thread delete. Treat the hook as two switches: "may change comments" (`'create'`) and "may delete threads"
(`'delete'`). The second argument is the acting user (`actor.id`), not the author of the item. To allow comments
only for some users, return `false` for everyone else; to make the whole feature view-only, also consider
`readOnly` (which refuses every change).

### Manage comments programmatically (this.rteObj.ui.comment)

Message content is a `CommentBody`: `{ format: 'text' | 'html', value: string }`.

| Method | Description |
|---|---|
| `getThreads(status?)` | Returns `StoredThread[]`, newest first. `status`: `'open'` or `'resolved'` |
| `addThread(content)` | Adds a thread on the current selection |
| `reply(threadId, content)` | Adds a reply |
| `editMessage(threadId, messageId, content)` | Edits a message (author only) |
| `deleteMessage(threadId, messageId)` | Deletes a message. Deleting the first message deletes the thread |
| `resolve(threadId)`, `reopen(threadId)` | Resolves / reopens a thread |
| `selectThread(threadId, setSelection = true)`, `unselectThread()` | Selects a thread (optionally moves the editor selection to its text) / clears it |

There is no `commands()` builder method for comments; use `ui.comment`.

```ts
import { Component, ViewChild } from '@angular/core';
import {
    RichTextEditorUIModule, RichTextEditorUIComponent, standardExtension, commentsExtension, CommentSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `
        <button (click)="flagSelection()">Flag selection</button>
        <button (click)="resolveAllOpen()">Resolve all</button>
        <ejs-richtexteditor-ui #editor [extensions]="extensions" [commentSettings]="commentSettings"
            [toolbarSettings]="{ items: ['Bold', 'Italic', '|', 'AddComment', 'ViewComments'] }"></ejs-richtexteditor-ui>`
})
export class App {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;

    public extensions: any[] = [standardExtension, commentsExtension];
    public commentSettings: CommentSettingsModel = { user: { id: 'u1', name: 'Alex Morgan' } };

    public flagSelection(): void {
        this.rteObj.ui.comment?.addThread({ format: 'text', value: 'Please check this figure.' });
    }

    public resolveAllOpen(): void {
        const comment = this.rteObj.ui.comment;
        comment?.getThreads('open').forEach((thread) => comment.resolve(thread.id));
    }
}
```

### Comment events

Set inside `commentSettings`.

| Event | Raised | Arguments |
|---|---|---|
| `commentChange` | After a thread or reply is added, edited, deleted, resolved, reopened or selected, or threads load from the provider | `action` (e.g. `threadCreated`, `replyCreated`, `threadResolved`), `threadId?`, `messageId?`, `threads` (all visible, newest first), `activeThreadId`, `changes` |
| `beforeCommentDelete` | Before a thread is deleted (by the user or by `orphanPolicy: 'delete'`). Set `cancel = true` to keep it | `threadId`, `thread?`, `deleteReason` (`'user'` or `'orphanPolicy'`), `cancel` |
| `commentSyncStateChange` | Provider starts / finishes loading, a call fails or recovers | `status`, `previousState`, `currentState`, `reason`, `threadId?`, `error?` |

Comment actions also run through the editor command pipeline, so the `(beforeCommandExecute)` / `(commandExecuted)`
outputs see these command names: `addComment`, `replyComment`, `editComment`, `deleteComment`,
`deleteCommentThread`, `resolveComment`, `reopenComment`.

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, standardExtension, commentsExtension, CommentSettingsModel,
    BeforeCommandExecuteEventArgs
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [extensions]="extensions" [commentSettings]="commentSettings"
        [toolbarSettings]="{ items: ['AddComment', 'ViewComments'] }"
        (beforeCommandExecute)="onBeforeCommandExecute($event)"></ejs-richtexteditor-ui>`
})
export class App {
    public extensions: any[] = [standardExtension, commentsExtension];

    public commentSettings: CommentSettingsModel = {
        user: { id: 'u1', name: 'Alex Morgan' },
        orphanPolicy: 'delete',
        commentChange: (args): void => console.log(args.action, args.threadId, args.threads.length),
        beforeCommentDelete: (args): void => {
            // Keep threads with replies even when their text is deleted.
            if (args.deleteReason === 'orphanPolicy' && args.thread && args.thread.messages.length > 1) {
                args.cancel = true;
            }
        }
    };

    public onBeforeCommandExecute(args: BeforeCommandExecuteEventArgs): void {
        if (args.command === 'deleteCommentThread' && !window.confirm('Delete this whole thread?')) {
            args.cancel = true;
        }
    }
}
```

Note: `thread.messages` is a field of the headless `CommentThread` type (not defined in this package's source);
verify the field name against your installed typings before relying on it.

### Comments pitfalls
- Nothing happens on **Add Comment**: `commentSettings.user` is missing, the editor is read-only/disabled, or
  `canPerform` returned `false`.
- `AddComment` is disabled with no selection: select text first; `addThread()` also needs a selection.
- Comments disappear on reload: no `provider` is set (session-only storage) and collaboration `comments` is off.
- With collaboration `comments: true`, do NOT set `provider`; a provider takes precedence and comments are not shared through Yjs.

---

## Track Changes

Records insertions, deletions and formatting changes as suggestions with author and time; reviewers accept or
reject (the UI calls it **Discard**) them. Changes are stored as marks/attributes inside the document itself, so
they are saved with the document value.

**Required:** `trackChangesExtension`. Set `trackChangesSettings.user` (falls back to
`collaborationSettings.cursor.user`). Recording is off until the user (or your code) turns it on.

| Toolbar item | Action |
|---|---|
| `TrackChanges` | Dropdown: **Track Changes** switch (Ctrl + Shift + Y / Cmd + Shift + Y; `keyBindings` key `track-changes`), **Accept All Changes**, **Discard All Changes**, **Accept All Selected Suggestions**, **Discard All Selected Suggestions**, **View Changes** (opens the Changes panel in the sidebar) |

### trackChangesSettings

From `src/richtexteditor-ui/model/track-changes-settings.ts`.

| Property | Type | Default | Description |
|---|---|---|---|
| `user` | `TrackChangesUser` (`id`, `name?`, `color?`, `avatarUrl?`) | `null` | Author stored on every change. Falls back to `collaborationSettings.cursor.user` |
| `canResolve` | `(change: TrackedChangeView, action: 'accept' \| 'reject') => boolean` | `null` | Return `false` to refuse accepting/discarding a change. Can run many times per change: keep it fast |
| `nodeTypeChanges` | `string[]` | `['paragraph', 'heading', 'blockquote', 'codeBlock']` | Block types that can change type as one tracked change (source and target must both be listed) |
| `trackedAttributes` | `string[]` | `null` | Block attributes whose changes are tracked; `null` = headless default list |
| `ignoredMarks` | `string[]` | `['commentThread']` | Marks never tracked as format changes |
| `changeRecorded` | event | | After a local edit is recorded |
| `changeResolving` | event | | Before accept/reject (cancelable) |
| `changeResolved` | event | | After accept/reject (including peers' decisions) |

`nodeTypeChanges`, `trackedAttributes` and `ignoredMarks` are read when the editor is created. Author names,
avatars and colors can also come from `mentionSettings.dataSource` (with `mentionExtension`) and the collaboration
presence list.

### Enable track changes

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, standardExtension, trackChangesExtension, TrackChangesSettingsModel,
    ToolbarSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [extensions]="extensions" [trackChangesSettings]="trackChangesSettings" [toolbarSettings]="toolbarSettings"></ejs-richtexteditor-ui>`
})
export class App {
    public extensions: any[] = [standardExtension, trackChangesExtension];

    public trackChangesSettings: TrackChangesSettingsModel = {
        user: { id: 'u1', name: 'Alex Morgan', color: '#2563EB' }
    };

    public toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'TrackChanges'] };
}
```

### Start with recording on, and accept/reject programmatically (this.rteObj.ui.trackChanges)

There is no settings property that starts recording; call `enableTrackChanges()` in the `(created)` output.

| Method | Description |
|---|---|
| `enableTrackChanges()`, `disableTrackChanges()` | Turns recording on/off. Pending changes are kept when off |
| `getTrackedChanges(filter?)` | Pending `TrackedChangeView[]`; filter `{ author?, type?, ids? }` |
| `acceptTrackedChanges(ids)`, `rejectTrackedChanges(ids)` | Accepts/rejects the listed changes in one step |
| `acceptAllTrackedChanges()`, `rejectAllTrackedChanges()` | Accepts/rejects every change |
| `acceptSelectedTrackedChanges()`, `rejectSelectedTrackedChanges()` | Changes in the selection, as one undo step |
| `showChangesPanel()`, `hideChangesPanel()` | Opens/closes the Changes panel |

`TrackedChangeView` fields: `id`, `type` (`'insert' | 'delete' | 'replace' | 'mark' | 'attribute' | 'structure'`),
`author` (`id`, `name`, `color`, `avatarUrl?`, `unavailable?`), `capturedAt`, `description`, `text?`,
`originalText?`, `from`, `to`, `canAccept`, `canReject`, `operation`.

```ts
import { Component, ViewChild } from '@angular/core';
import {
    RichTextEditorUIModule, RichTextEditorUIComponent, standardExtension, trackChangesExtension, TrackChangesSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `
        <button (click)="acceptFromAuthor('u2')">Accept all from u2</button>
        <button (click)="rteObj.ui.trackChanges?.rejectAllTrackedChanges()">Discard all</button>
        <ejs-richtexteditor-ui #editor [extensions]="extensions" [trackChangesSettings]="trackChangesSettings"
            [toolbarSettings]="{ items: ['Bold', 'Italic', '|', 'TrackChanges'] }"
            (created)="onCreated()"></ejs-richtexteditor-ui>`
})
export class App {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;

    public extensions: any[] = [standardExtension, trackChangesExtension];
    public trackChangesSettings: TrackChangesSettingsModel = { user: { id: 'u1', name: 'Alex Morgan' } };

    public onCreated(): void {
        this.rteObj.ui.trackChanges?.enableTrackChanges();
    }

    public acceptFromAuthor(authorId: string): void {
        const tc = this.rteObj.ui.trackChanges;
        if (!tc) { return; }
        const ids: string[] = tc.getTrackedChanges({ author: authorId }).map((change) => change.id);
        tc.acceptTrackedChanges(ids);
    }
}
```

The same operations are pipeline commands visible in `(beforeCommandExecute)` / `(commandExecuted)`: `trackChanges`
(toggle), `enableTrackChanges`, `disableTrackChanges`, `acceptTrackedChanges`, `rejectTrackedChanges`
(value `{ ids }`), `acceptAllTrackedChanges`, `rejectAllTrackedChanges`. There are no `commands()` builder methods
for them; use `ui.trackChanges`.

### Control who can resolve changes and handle events

| Event (inside `trackChangesSettings`) | Raised | Arguments |
|---|---|---|
| `changeRecorded` | A local edit was recorded (not for peers, load, undo, redo) | `changes`, `author` |
| `changeResolving` | Before accept/reject. Set `cancel = true` to stop | `ids`, `all`, `action`, `changes`, `isInteracted`, `cancel` |
| `changeResolved` | After accept/reject (local or from peers) | `action`, `resolvedIds`, `failures` (`{ id, reason }[]`), `droppedIds`, `isInteracted` |

```ts
public currentUser: { id: string; name: string; role: 'author' | 'reviewer' } = { id: 'u1', name: 'Alex Morgan', role: 'author' };

public trackChangesSettings: TrackChangesSettingsModel = {
    user: { id: this.currentUser.id, name: this.currentUser.name },
    // Authors may only withdraw (reject) their own suggestions; reviewers may resolve anything.
    canResolve: (change, action): boolean =>
        this.currentUser.role === 'reviewer' || (action === 'reject' && change.author.id === this.currentUser.id),
    changeRecorded: (args): void => console.log('recorded', args.changes.length, 'by', args.author),
    changeResolving: (args): void => {
        if (args.all && !window.confirm(args.action + ' every change?')) {
            args.cancel = true;
        }
    },
    changeResolved: (args): void => console.log(args.action, args.resolvedIds, args.failures)
};
```

### Track changes pitfalls
- Edits are not recorded: recording is off. Use the toolbar switch, Ctrl + Shift + Y, or `enableTrackChanges()`.
- A version cannot be restored while track changes is recording (`restoreVersion` resolves with `reason: 'tracking'`).
- Accept/Discard does nothing: `canResolve` returned `false`, or the editor is read-only/disabled.
- `nodeTypeChanges` / `trackedAttributes` / `ignoredMarks` changed at run time have no effect; destroy and re-create the component.

---

## Version History

Saves snapshots (versions) of the document so users can view, compare, restore, rename, pin and delete them. A
version saved by name is a "revision". A **storage is required**; without one the History panel shows that version
history is not configured and nothing is saved.

**Required:** `versionHistoryExtension` + `versionHistorySettings.storage`.

| Toolbar item | Action |
|---|---|
| `VersionHistory` | Opens the History panel. Dropdown: **Save current revision**, **Open version history** |

### Storages

All are exported by the package (`@syncfusion/ej2-angular-richtexteditor-ui`).

| Storage | Construction | Use |
|---|---|---|
| `IndexedDbVersionHistoryStorage` | `new IndexedDbVersionHistoryStorage('my-app')` | Browser only. NOT supported with collaboration |
| `RemoteVersionHistoryStorage` | `new RemoteVersionHistoryStorage({ baseUrl: '/api/history' })` | Your server |
| `OfflineQueueVersionHistoryStorage` | `new OfflineQueueVersionHistoryStorage({ remote: new RemoteVersionHistoryStorage({...}) })` | Queues saves while offline, sends them on reconnect |
| Custom | implement `VersionHistoryStorage` (type export) | Any backend |

Note: the storage classes and `RemoteVersionHistoryStorageOptions` are defined in `@syncfusion/ej2-headless-editor`
and only re-exported here. `baseUrl` and `remote` are confirmed by the product docs; the product knowledge docs also show a
`headers` option (`headers: () => ({ Authorization: 'Bearer ' + token })`, a function so a refreshed token is used)
and a `replay()` method on the offline-queue storage. Verify these against your installed typings.

### versionHistorySettings

From `src/richtexteditor-ui/model/version-history-settings.ts`.

| Property | Type | Default | Description |
|---|---|---|---|
| `storage` | `VersionHistoryStorage` | `null` | Where versions are stored. Required |
| `documentId` | `string` | `'default'` | Document whose history the storage serves. Same value for every collaborator |
| `user` | `VersionHistoryUser` (`id`, `name?`) | `null` | Creator of new versions. Falls back to `collaborationSettings.cursor.user`, then `commentSettings.user` |
| `autoSnapshot` | `VersionAutoSnapshotSettingsModel` | see below | Automatic versions |
| `retention` | `VersionRetentionSettingsModel` | see below | Pruning of automatic (unpinned) versions |
| `backupBeforeRestore` | `boolean` | `true` | Saves the current document as a version before a restore |
| `refreshInterval` | `number` | `30000` | ms between storage checks while the panel is open; `0` = off. Not used with collaboration + shared storage |
| `canPerform` | `(action: VersionHistoryPermission, version?: VersionView) => boolean` | `null` | Permission hook. Actions: `'create'`, `'rename'`, `'protect'`, `'delete'`, `'restore'`, `'import'` |
| `created`, `restoring`, `restored`, `updated`, `deleted`, `operationFailed` | events | | See below |

`storage`, `documentId`, `autoSnapshot`, `retention`, `backupBeforeRestore` re-bind the extension when changed;
`user`, `refreshInterval`, `canPerform` apply at once.

`autoSnapshot` (`VersionAutoSnapshotSettings`):

| Property | Type | Default | Description |
|---|---|---|---|
| `enable` | `boolean` | `true` | Save versions automatically after edits |
| `writer` | `'auto' \| 'off'` | `'auto'` | `'auto'`: the editor decides (in collaboration one elected client writes). `'off'`: never writes automatic versions or automatic prunes |
| `debounceMs` | `number` | `3000` | Quiet time after the last edit before saving |
| `maxIntervalMs` | `number` | `60000` | Longest time between automatic versions while editing continues; `0` turns this safety timer off |
| `isWriter` | `() => boolean` | `null` | Overrides the writer election: return `true` when this client writes automatic versions |

`retention` (`VersionRetentionSettings`):

| Property | Type | Default | Description |
|---|---|---|---|
| `enable` | `boolean` | `false` | Delete old unpinned versions after automatic saves (all kept for an hour, then one per hour for a day, one per day for a week, one per week up to `maxAgeMs`) |
| `maxAgeMs` | `number` | `2592000000` (30 days) | Oldest unpinned version kept |
| `maxCount` | `number` | `null` | Most unpinned versions kept; `null` = no limit |

Pinned (named) versions are never pruned.

### Enable version history with auto snapshots and retention

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, standardExtension, versionHistoryExtension, IndexedDbVersionHistoryStorage,
    VersionHistorySettingsModel, ToolbarSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [extensions]="extensions" [versionHistorySettings]="versionHistorySettings" [toolbarSettings]="toolbarSettings"></ejs-richtexteditor-ui>`
})
export class App {
    public extensions: any[] = [standardExtension, versionHistoryExtension];

    public versionHistorySettings: VersionHistorySettingsModel = {
        storage: new IndexedDbVersionHistoryStorage('my-app'),
        documentId: 'article-42',
        user: { id: 'u1', name: 'Alex Morgan' },
        autoSnapshot: { debounceMs: 5000, maxIntervalMs: 120000 },
        retention: { enable: true, maxCount: 50 },
        canPerform: (action): boolean => action !== 'delete'
    };

    public toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'VersionHistory'] };
}
```

### Manage versions programmatically (this.rteObj.ui.versionHistory)

| Method | Returns | Description |
|---|---|---|
| `showPanel()`, `hidePanel()`, `togglePanel()` | `void` | History panel |
| `createVersion(options?: { name?: string })` | `Promise<VersionView>` | Saves a (named) version. If nothing changed since the last version, no new one is saved |
| `getVersions(query?: { limit?, offset?, namedOnly? })` | `Promise<VersionPage>` (`items`, `total`) | Lists versions |
| `viewVersion(id)`, `closeVersionView()` | `Promise<void>` / `void` | Opens/closes the read-only view of a version |
| `getVersionHtml(id)` | `Promise<string \| null>` | HTML of a version |
| `restoreVersion(id)` | `Promise<VersionRestoreResult>` (`applied`, `reason?`, `backupId?`) | Replaces the document in one undo step. `reason`: `'cancelled' \| 'conflict' \| 'denied' \| 'tracking' \| 'stale' \| 'failed'` |
| `renameVersion(id, name)` | `Promise<VersionView>` | Rename |
| `setVersionPinned(id, pinned)` | `Promise<VersionView>` | Pin/unpin (pinned versions survive retention) |
| `deleteVersions(ids)` | `Promise<void>` | Delete |
| `pruneVersions()` | `Promise<{ deletedIds: string[] }>` | Applies retention now |
| `exportVersion(id)`, `importVersion(data)` | `Promise<VersionExport \| null>` / `Promise<VersionView>` | Move a version between documents/storages |
| `refresh()` | `Promise<void>` | Re-reads the list from storage |

`VersionView` fields: `id`, `name`, `createdAt`, `updatedAt`, `createdBy?` (`id`, `name`, `avatarUrl?`, `color`),
`source` (`'manual' | 'auto' | 'safety' | 'backup' | 'import'`), `pinned`, `canRestore`, `canRename`, `pending?`.

```ts
import { Component, ViewChild } from '@angular/core';
import {
    RichTextEditorUIModule, RichTextEditorUIComponent, standardExtension, versionHistoryExtension,
    IndexedDbVersionHistoryStorage, VersionHistorySettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `
        <button (click)="saveDraft()">Save draft</button>
        <button (click)="restoreLatestNamed()">Restore last named version</button>
        <ejs-richtexteditor-ui #editor [extensions]="extensions" [versionHistorySettings]="versionHistorySettings"
            [toolbarSettings]="{ items: ['Bold', 'Italic', '|', 'VersionHistory'] }"></ejs-richtexteditor-ui>`
})
export class App {
    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;

    public extensions: any[] = [standardExtension, versionHistoryExtension];
    public versionHistorySettings: VersionHistorySettingsModel = {
        storage: new IndexedDbVersionHistoryStorage('my-app'),
        documentId: 'article-42'
    };

    public async saveDraft(): Promise<void> {
        const version = await this.rteObj.ui.versionHistory?.createVersion({ name: 'Draft ' + new Date().toLocaleString() });
        console.log('saved', version?.id);
    }

    public async restoreLatestNamed(): Promise<void> {
        const vh = this.rteObj.ui.versionHistory;
        if (!vh) { return; }
        const page = await vh.getVersions({ limit: 1, namedOnly: true });
        if (page.items.length) {
            const result = await vh.restoreVersion(page.items[0].id);
            if (!result.applied) {
                console.warn('Restore refused:', result.reason);
            }
        }
    }
}
```

### Version history events

Set inside `versionHistorySettings`.

| Event | Raised | Arguments |
|---|---|---|
| `created` | A version appears (saved here, or confirmed from a collaborator / the server) | `version`, `origin`, `isInteracted` |
| `restoring` | Before this editor restores. Set `cancel = true` to stop | `id`, `version` (`VersionView \| null`), `isInteracted`, `cancel` |
| `restored` | After this editor restored | `version`, `backup?`, `isInteracted` |
| `updated` | Renamed or pinned | `version`, `changes` (`('name' \| 'pinned')[]`), `origin`, `isInteracted` |
| `deleted` | Deleted by a user or by retention | `ids`, `reason` (`'user' \| 'retention'`), `origin`, `isInteracted` |
| `operationFailed` | An operation failed | `operation` (`'init' \| 'load' \| 'create' \| 'rename' \| 'protect' \| 'delete' \| 'prune' \| 'restore' \| 'import' \| 'export' \| 'view' \| 'autoSnapshot'`), `error` (`name`, `message`), `willRetry`, `id?` |

`origin` (`VersionChangeOrigin`) is `'local'` (this editor), `'peer'` (a collaborator) or `'storage'` (server push,
without collaboration). Do not compare against `'tab'`; it is not part of the type.

A restore also runs the `restoreVersion` pipeline command (value `{ versionId }`), visible in
`(beforeCommandExecute)` / `(commandExecuted)`.

### Version history pitfalls
- Panel says "not configured": `storage` is missing.
- "Save current revision" adds no row: nothing changed since the last version (the latest is selected instead).
- Restore refused with `reason: 'tracking'`: turn track changes recording off first.
- Collaboration + `IndexedDbVersionHistoryStorage`: version history turns itself off; `operationFailed` with
  `operation: 'init'`, `willRetry: false`, `error.name: 'VersionHistoryConfigurationError'`. Use a shared storage and re-create the component.

---

## Real-Time Collaboration (Yjs)

Several users edit the same document at once. The editor binds to a Yjs `Y.XmlFragment`; your app owns the
`Y.Doc`, the network provider (such as `y-websocket`) and the server/persistence. The editor never imports Yjs
itself: you pass your Yjs module as `yjs`, so the editor, the doc, the awareness and the provider share one runtime.

**Required:** `collaborationExtension` + `collaborationSettings.yjs` + `collaborationSettings.fragment`.
Supported Yjs versions: `>=13.5.38 <14.0.0` (Yjs 14 not supported).

```bash
npm install yjs y-websocket
```

### collaborationSettings

From `src/richtexteditor-ui/model/collaboration-settings.ts`. `avatarPosition` and `maxVisibleUsers` can also be changed at run time
(`this.rteObj.collaborationSettings.avatarPosition = 'Left'`); the other properties are read when the extension is bound: to change them, destroy and re-create the component.

| Property | Type | Default | Description |
|---|---|---|---|
| `yjs` | `YjsNamespace` | `null` | Your Yjs module (`import * as Y from 'yjs'`). Required |
| `fragment` | `YjsXmlFragment` | `null` | Shared `Y.XmlFragment` from the same Yjs. Required. It is the source of truth: the `value` property is ignored while collaborating |
| `awareness` | `CollaborationAwareness` | `null` | Presence channel (`provider.awareness`). Needed for remote cursors and the collaborators bar |
| `cursor` | `CollaborationCursorOptions` | `null` | `user` (local identity: `id`, `name`, `color`) published to peers, plus optional `render` / `selectionRender` functions for remote cursors and selections. Requires `awareness` |
| `avatarPosition` | `'Left' \| 'Center' \| 'Right'` | `'Right'` | Alignment of the collaborators bar above the toolbar |
| `maxVisibleUsers` | `number` | `3` | Avatars shown before the rest move into a `+N` menu. A negative or invalid value falls back to 3 |
| `synced` | `Promise<void>` | `null` | Resolves after the provider's first sync. Comments and version history wait for it |
| `comments` | `boolean` | `false` | Keep comment threads in the shared `Y.Doc` (needs `commentsExtension`). A `commentSettings.provider` takes precedence |

Every user of the same document must use the same server URL, room name and fragment name.

### Basic setup with y-websocket

```ts
import { Component } from '@angular/core';
import {
    RichTextEditorUIModule, standardExtension, collaborationExtension, CollaborationSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';
import * as Y from 'yjs';
import { WebsocketProvider } from 'y-websocket';

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-richtexteditor-ui [extensions]="extensions" [collaborationSettings]="collaborationSettings"></ejs-richtexteditor-ui>`
})
export class App {
    public extensions: any[] = [standardExtension, collaborationExtension];

    private doc: Y.Doc = new Y.Doc();
    private provider: WebsocketProvider = new WebsocketProvider('wss://example.com/collab', 'article-42', this.doc);

    public collaborationSettings: CollaborationSettingsModel = {
        yjs: Y,
        fragment: this.doc.getXmlFragment('prosemirror'),
        awareness: this.provider.awareness,
        cursor: { user: { id: 'u1', name: 'Alex Morgan', color: '#2563EB' } },
        synced: new Promise<void>((resolve) => this.provider.once('sync', () => resolve()))
    };
}
```

### Per-document rooms (create, then clean up)

Field initializers work for a single fixed document. For a room chosen at run time, create the `Y.Doc` and
provider in `ngOnInit`, destroy them in `ngOnDestroy`, and let the parent destroy and re-create this component
(with `@if` or `*ngIf`) when the room changes, because the settings are read only when the editor is created.

```ts
import { Component, Input, OnDestroy, OnInit } from '@angular/core';
import {
    RichTextEditorUIModule, standardExtension, collaborationExtension, CollaborationSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';
import * as Y from 'yjs';
import { WebsocketProvider } from 'y-websocket';

interface User { id: string; name: string; color: string; }

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-collab-editor',
    template: `
        @if (collaborationSettings) {
            <ejs-richtexteditor-ui [extensions]="extensions" [collaborationSettings]="collaborationSettings"></ejs-richtexteditor-ui>
        }`
})
export class CollabEditorComponent implements OnInit, OnDestroy {
    @Input({ required: true }) public documentId!: string;
    @Input({ required: true }) public user!: User;

    public extensions: any[] = [standardExtension, collaborationExtension];
    public collaborationSettings: CollaborationSettingsModel | null = null;

    private doc: Y.Doc | null = null;
    private provider: WebsocketProvider | null = null;

    public ngOnInit(): void {
        const doc: Y.Doc = new Y.Doc();
        const provider: WebsocketProvider = new WebsocketProvider('wss://example.com/collab', this.documentId, doc);
        this.doc = doc;
        this.provider = provider;
        this.collaborationSettings = {
            yjs: Y,
            fragment: doc.getXmlFragment('prosemirror'),
            awareness: provider.awareness,
            cursor: { user: this.user },
            avatarPosition: 'Left',
            maxVisibleUsers: 5,
            synced: new Promise<void>((resolve) => provider.once('sync', () => resolve()))
        };
    }

    public ngOnDestroy(): void {
        this.provider?.destroy();
        this.doc?.destroy();
    }
}
```

In the parent template, use `@if (documentId) { <app-collab-editor [documentId]="documentId" [user]="user" /> }` and change the room by toggling the condition (or use `@for` with `track documentId`), so Angular destroys the old editor, provider and doc before creating new ones.

### Server side (y-websocket)

The provider needs a matching server; the product docs do not ship one. With `y-websocket` 1.x/2.x the package contains a
server (`npx y-websocket`, configured with `HOST`/`PORT`, and `YPERSISTENCE=<dir>` for LevelDB persistence); newer
releases moved the server into a separate package (`@y/websocket-server`). Check the version you install.
Persistence matters: Yjs only syncs between connected users. Without server-side persistence the content, the
comments (with `comments: true`) and the pending tracked changes are lost when the last user leaves.

### Remote cursors, collaborators bar, undo
- With `awareness` + `cursor`, each user's cursor and selection appear in that user's color with their name.
- With `awareness`, a bar above the toolbar shows an avatar per user (picture, or initials in their color). The
  bar reads `name`, `color` and `avatarUrl` from the `user` field of each awareness state.
  Note: whether `cursor.user` accepts `avatarUrl` is defined by the headless `CollaborationCursorOptions` type,
  which is not in this source; the bar itself does read `avatarUrl`.
- Undo/redo affect only the local user's own edits.

### Initial content
`value` is ignored while collaborating (including `[(value)]` two-way binding). Seed new documents on the server, or (pattern) after `synced` resolves,
if the fragment is empty, have one client insert the starting content:

```ts
// inside the component, after rteObj is available (ngAfterViewInit) and the settings above exist
public ngAfterViewInit(): void {
    this.collaborationSettings?.synced?.then((): void => {
        if (this.doc && this.doc.getXmlFragment('prosemirror').length === 0) {
            this.rteObj.commands().insertContent().content('<h1>Untitled</h1><p></p>').apply();
        }
    });
}
```

Note: `Y.XmlFragment.length` is the Yjs API (not an editor API); two clients opening an empty room at the same moment can
both seed it. Seeding on the server avoids that. The `commands().insertContent().content(...)` chain was not
re-verified against source for this file.

---

## Combining collaboration with comments, track changes and version history

Each feature keeps its standalone settings and gains collaborative behavior when `collaborationExtension` is loaded.

| Feature | Synchronized through Yjs | Stored by | What you configure |
|---|---|---|---|
| Comments | Anchors (in content), threads, messages, status | The shared Yjs document only | `collaborationSettings.comments: true`, no `commentSettings.provider`, Yjs server persistence |
| Track changes | Pending changes, as part of the content | The shared Yjs document, with the content | Nothing extra |
| Version history | Version list (metadata) only | Snapshots: your `versionHistorySettings.storage` | A shared storage (`RemoteVersionHistoryStorage`, optionally wrapped in `OfflineQueueVersionHistoryStorage`). Browser-only storage is not supported |

Collaborative behavior to know:
- **Comments:** cannot be added or changed until `synced` resolves. `orphanPolicy` is applied only by the user
  who deleted the text. Undo reverses only the user's own thread creation/deletion (not replies, edits, status).
  `canPerform` runs on each client: it is not a server-side check. Requires `crypto.getRandomValues`.
- **Track changes:** each client records only its own user's edits; the recording switch is per user (not
  shared). Accept/Discard applies for everyone; concurrent decisions settle to one result after a short delay.
  `changeRecorded` fires only for local edits; `changeResolved` also fires for peers' decisions. `canResolve` is
  client-side only. `nodeTypeChanges` is not verified with several concurrent users.
- **Version history:** waits for `synced` before saving, listing or restoring. One elected client saves automatic
  versions (`autoSnapshot.writer: 'auto'`); named versions can be saved by anyone. Peers' versions raise `created`
  with `origin: 'peer'`. A restore replaces the document for everyone. A snapshot queued offline is visible only
  to its author (marked pending) until it reaches the server. Author falls back to `collaborationSettings.cursor.user`.
- **All clients must load the same extensions.** If a client cannot represent content in the shared document, its
  editor becomes read-only and stops syncing (console warning).

---

## Use case: collaborative document editor

A Google-Docs-style editor: live co-editing with cursors and a presence bar, shared comment threads, suggestion
mode, and a server-backed version history that works offline. One user identity feeds every feature.

```ts
import { Component, Input, OnDestroy, OnInit, ViewChild } from '@angular/core';
import {
    RichTextEditorUIModule, RichTextEditorUIComponent, standardExtension, collaborationExtension, commentsExtension,
    trackChangesExtension, versionHistoryExtension, RemoteVersionHistoryStorage,
    OfflineQueueVersionHistoryStorage, CollaborationSettingsModel, CommentSettingsModel,
    TrackChangesSettingsModel, VersionHistorySettingsModel, ToolbarSettingsModel
} from '@syncfusion/ej2-angular-richtexteditor-ui';
import * as Y from 'yjs';
import { WebsocketProvider } from 'y-websocket';

interface AppUser { id: string; name: string; color: string; role: 'editor' | 'reviewer' | 'viewer'; }

@Component({
    imports: [RichTextEditorUIModule],
    standalone: true,
    selector: 'app-document-editor',
    template: `
        @if (collaborationSettings) {
            <ejs-richtexteditor-ui #editor
                [extensions]="extensions"
                [toolbarSettings]="toolbarSettings"
                [readOnly]="user.role === 'viewer'"
                [collaborationSettings]="collaborationSettings"
                [commentSettings]="commentSettings!"
                [trackChangesSettings]="trackChangesSettings!"
                [versionHistorySettings]="versionHistorySettings!"
                (created)="onCreated()"></ejs-richtexteditor-ui>
        }`
})
export class DocumentEditorComponent implements OnInit, OnDestroy {
    @Input({ required: true }) public documentId!: string;
    @Input({ required: true }) public user!: AppUser;

    @ViewChild('editor') public rteObj!: RichTextEditorUIComponent;

    public extensions: any[] = [
        standardExtension, collaborationExtension, commentsExtension, trackChangesExtension, versionHistoryExtension
    ];

    public toolbarSettings: ToolbarSettingsModel = {
        items: ['Undo', 'Redo', '|', 'Bold', 'Italic', 'Underline', '|', 'Formats', '|',
            'AddComment', 'ViewComments', '|', 'TrackChanges', 'VersionHistory']
    };

    public collaborationSettings: CollaborationSettingsModel | null = null;
    public commentSettings: CommentSettingsModel | null = null;
    public trackChangesSettings: TrackChangesSettingsModel | null = null;
    public versionHistorySettings: VersionHistorySettingsModel | null = null;

    private doc: Y.Doc | null = null;
    private provider: WebsocketProvider | null = null;

    public ngOnInit(): void {
        const doc: Y.Doc = new Y.Doc();
        const provider: WebsocketProvider = new WebsocketProvider('wss://example.com/collab', this.documentId, doc);
        this.doc = doc;
        this.provider = provider;
        const user: AppUser = this.user;
        const identity: { id: string; name: string; color: string } = { id: user.id, name: user.name, color: user.color };

        this.collaborationSettings = {
            yjs: Y,
            fragment: doc.getXmlFragment('prosemirror'),
            awareness: provider.awareness,
            cursor: { user: identity },
            synced: new Promise<void>((resolve) => provider.once('sync', () => resolve())),
            comments: true                 // threads live in the shared Y.Doc
        };

        this.commentSettings = {
            user: identity,                // no provider: Yjs carries the comments
            orphanPolicy: 'resolve',
            canPerform: (action): boolean => user.role !== 'viewer' && (action !== 'delete' || user.role === 'reviewer')
        };

        this.trackChangesSettings = {
            user: identity,
            canResolve: (): boolean => user.role === 'reviewer'
        };

        this.versionHistorySettings = {
            documentId: this.documentId,   // same for every collaborator
            storage: new OfflineQueueVersionHistoryStorage({
                remote: new RemoteVersionHistoryStorage({ baseUrl: '/api/history' })
            }),
            retention: { enable: true, maxCount: 200 },
            canPerform: (action): boolean => user.role !== 'viewer' && (action !== 'delete' || user.role === 'reviewer'),
            operationFailed: (args): void => console.error('history', args.operation, args.error.message, args.willRetry)
        };
    }

    // Editors always suggest; reviewers edit directly.
    public onCreated(): void {
        if (this.user.role === 'editor') {
            this.rteObj.ui.trackChanges?.enableTrackChanges();
        }
    }

    public ngOnDestroy(): void {
        this.provider?.destroy();
        this.doc?.destroy();
    }
}
```

Checklist for this use case:
- Same `documentId` / room / fragment name / extension list on every client.
- Persist the Yjs document on the server (content + comments + tracked changes live there).
- Version snapshots go to `/api/history` (your backend), never IndexedDB, in collaborative mode.
- Permissions in `canPerform` / `canResolve` are UI-level only; enforce rights on your servers too.
- To switch documents or users, destroy and re-create this component (`@if` / `*ngIf` in the parent); `ngOnDestroy` closes the provider and the doc.

---

## Common use cases

| Requirement | How |
|---|---|
| Review mode: users suggest instead of editing directly | `readOnly` would also refuse comments. Keep the editor editable, load `trackChangesExtension` and call `enableTrackChanges()` in `(created)` |
| Comments saved per document on your API | Custom `CommentProvider` + `commentSettings.documentId` per document |
| Comments survive reload without a backend | `provider: new IndexedDbCommentProvider('db-name')` |
| Delete thread when its text is deleted, but ask first | `orphanPolicy: 'delete'` + `beforeCommentDelete` (`args.cancel = true` to keep) |
| Badge with open comment count | `commentChange` → `args.threads.filter(...)` or `this.rteObj.ui.comment?.getThreads('open').length` |
| Only reviewers can accept/discard suggestions | `trackChangesSettings.canResolve` |
| Start in suggestion mode | `(created)="rteObj.ui.trackChanges?.enableTrackChanges()"` |
| Accept every change of one author | `getTrackedChanges({ author })` → `acceptTrackedChanges(ids)` |
| Block "Accept all" without confirmation | `changeResolving`: if `args.all`, confirm, else `args.cancel = true` |
| "Save version" button with a name | `this.rteObj.ui.versionHistory?.createVersion({ name })` |
| Keep only the latest 50 automatic versions | `retention: { enable: true, maxCount: 50 }` |
| Users may not delete versions | `versionHistorySettings.canPerform: (a) => a !== 'delete'` |
| Confirm before restore | `versionHistorySettings.restoring`: `args.cancel = true` to stop |
| Turn off automatic versions (manual revisions only) | `autoSnapshot: { enable: false }` |
| Only one specific client writes auto versions | `autoSnapshot: { isWriter: () => isPrimaryTab }` |
| Live co-editing with presence | `collaborationExtension` + `yjs`, `fragment`, `awareness`, `cursor` |
| Shared comments in co-editing | `collaborationSettings.comments: true`, no `commentSettings.provider` |
| Version history in co-editing | `RemoteVersionHistoryStorage` (optionally in `OfflineQueueVersionHistoryStorage`), same `documentId` |

---

## Troubleshooting

| Problem | Cause and fix |
|---|---|
| `AddComment` / `TrackChanges` / `VersionHistory` not shown | Item not in `toolbarSettings.items`, or the extension not in `extensions` |
| `rteObj.ui.comment` is `undefined` | `commentsExtension` not loaded (same for `ui.trackChanges` / `ui.versionHistory`), or `rteObj` used before `ngAfterViewInit` / `(created)` |
| Comment changes refused | `commentSettings.user` missing, editor read-only/disabled, or `canPerform` returned `false`; with collaboration, `synced` not resolved |
| Version history panel "not configured" | `versionHistorySettings.storage` missing |
| Version history off in collaborative mode | Browser-only storage (`IndexedDbVersionHistoryStorage`); `operationFailed` with `VersionHistoryConfigurationError`. Use a shared storage |
| Error names a missing Yjs member and the supported range | Installed Yjs outside `>=13.5.38 <14.0.0` |
| Error: fragment comes from another Yjs copy | Two Yjs copies bundled. Resolve `yjs` to a single copy and pass that module as `yjs` |
| One client becomes read-only and stops syncing | Clients load different extensions. Load the same `extensions` everywhere |
| Users do not see each other's edits | Different server URL / room / fragment name, or the provider cannot reach its server |
| No cursors / no collaborators bar | `awareness` or `cursor` not set |
| Comments cannot be added / versions not listed in collaboration | `synced` has not resolved; check the provider connects and fires `sync` |
| Settings changes ignored | `commentSettings` / `collaborationSettings` / `nodeTypeChanges` etc. are read at bind time: destroy and re-create the component with `@if` / `*ngIf` |
| Content set through `value` ignored | While collaborating the Yjs fragment is the source of truth |
| Callback inside a settings object has the wrong `this` | Use an arrow function in a class field (or `.bind(this)`) |
