# Conversation Manager Primitive in Angular AI AssistView

## Table of Contents
- [Overview](#overview)
- [Import](#import)
- [Properties](#properties)
- [Item and Navigation Fields](#item-and-navigation-fields)
- [Events](#events)
- [Methods](#methods)
- [Templates](#templates)
- [Angular Usage](#angular-usage)
- [Default Behaviour](#default-behaviour)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Source Notes](#source-notes)

---

## Overview

The **Conversation Manager** is a standalone primitive (`ConversationManagerPrimitive`) that lists conversations in a sidebar. It groups them into sections (Pinned, Recents and Archived by default), supports search, rename, pin, archive, restore, delete and branch actions, and can import and export conversations. It can also show a dock, navigation items and footer items.

Use it when you build your own conversation list or sidebar. The primitive is not an Angular component tag. Create it with `new ConversationManagerPrimitive(options, element)` (or `appendTo`) from an Angular component and call `destroy()` in `ngOnDestroy`.

The primitive does not store conversations. It renders the `conversations` you give it and raises events for each action. Your application changes its own store, then sets `conversations` again.

**Related:** [Conversation History](../conversation-history.md) for the history of the AI AssistView component itself, and [Assist View Basics](../assist-view-basics.md).

---

## Import

```typescript
import { ConversationManagerPrimitive } from '@syncfusion/ej2-angular-interactive-chat';
```

The class is exported from the primitives barrel (`src/primitives/index.ts`, which re-exports `./conversation-manager/index`). The `buildTree` helper of this module is published as `buildConversationTree` from the package, because `AgentTrace` also exports `buildTree`. The Angular UG snippet imports the class from `@syncfusion/ej2-angular-interactive-chat`. See [Source Notes](#source-notes).

---

## Properties

Defaults come from the `@Property` declarations in `conversation-manager.ts`.

### Conversations and state

| Property | Type | Default | Description |
|---|---|---|---|
| `conversations` | `ConversationItem[]` | `[]` | Conversations listed. |
| `activeId` | `string` | `''` | Id of the open conversation. The primitive sets it after an uncancelled `select`. Not persisted. |
| `searchText` | `string` | `''` | Current search text. |
| `searchResults` | `ConversationSearchResult[]` | `null` | Results of the current search. Each has `id` and an optional `snippet`. |
| `expandedBranches` | `string[]` | `[]` | Ids of the expanded branches. |
| `selectedNavItem` | `string` | `''` | Id of the selected navigation item. |
| `loading` | `boolean` | `false` | Shows a loading state. |
| `headerTitle` | `string` | `''` | Title shown in the sidebar header. |

### Sections, grouping and branches

| Property | Type | Default | Description |
|---|---|---|---|
| `groupBy` | `'Date' \| 'Recents' \| 'None'` | `'Date'` | How active conversations are grouped. `Date` uses Pinned and date groups. |
| `sectionState` | `ConversationSectionState` | `{ pinned: true, recents: true, archived: false }` | Whether each section is expanded. |
| `branchDisplay` | `'Flat' \| 'Nested'` | `'Flat'` | How branches are shown. |

### Actions and confirmation

| Property | Type | Default | Description |
|---|---|---|---|
| `actions` | `ConversationManagerAction[]` | `['Pin', 'Rename', 'Branch', 'Export', 'Archive', 'Restore', 'Delete']` | Actions the row menu may offer. Also accepts `Unpin`. |
| `confirmDelete` | `boolean` | `true` | Asks for confirmation before a delete. |
| `undoTimeout` | `number` | `5000` | How long, in milliseconds, the Undo bar stays after a delete. `0` shows no Undo bar. |
| `titleMaxLength` | `number` | `120` | Maximum length of a title. |

### Import and export

| Property | Type | Default | Description |
|---|---|---|---|
| `importFormats` | `string[]` | `['.json']` | File types accepted for import. |
| `maxImportSize` | `number` | `5242880` | Maximum import file size, in bytes (5 MB). |
| `exportFormats` | `string[]` | `['Markdown', 'Json']` | Formats offered for export. |

### Search

| Property | Type | Default | Description |
|---|---|---|---|
| `showSearch` | `boolean` | `true` | Shows the search box. |
| `searchDelay` | `number` | `200` | Delay, in milliseconds, before a search runs. |

### Sidebar and dock

| Property | Type | Default | Description |
|---|---|---|---|
| `isOpen` | `boolean` | `true` | Whether the sidebar is open. |
| `popupMode` | `'Auto' \| 'Popover' \| 'Sheet'` | `'Auto'` | Shape of the sidebar when it is not docked. |
| `sidebarType` | `'Auto' \| 'Push' \| 'Over'` | `'Auto'` | Whether the sidebar pushes content or overlays it. |
| `sidebarWidth` | `string` | `'280px'` | Width of the sidebar. |
| `position` | `'Left' \| 'Right'` | `'Left'` | Side the sidebar is shown on. |
| `target` | `string \| HTMLElement` | `null` | Element the sidebar is laid out against. |
| `enableDock` | `boolean` | `true` | Shows a dock when the sidebar is closed. |
| `dockSize` | `string` | `'48px'` | Width of the dock. |

### Navigation, footer and menus

| Property | Type | Default | Description |
|---|---|---|---|
| `navItems` | `ConversationNavItem[]` | `[]` | Navigation items at the top of the sidebar. |
| `footerItems` | `ConversationFooterItem[]` | `[]` | Items in the sidebar footer. |
| `menuItems` | `ConversationFooterMenuItem[]` | `[]` | Items of a menu on the sidebar. |
| `showNewButton` | `boolean` | `true` | Shows the New conversation button. |
| `showPreview` | `boolean` | `false` | Shows each conversation's `preview`. |
| `showTime` | `boolean` | `false` | Shows each conversation's time. |
| `showArchived` | `boolean` | `true` | Shows the Archived section. |

### Icons and templates

Icon properties (all strings, default `''`): `panelIconCss`, `newIconCss`, `searchIconCss`, `moreIconCss`, `pinIconCss`, `branchIconCss`, `archiveIconCss`, `deleteIconCss`, `importIconCss`, `exportIconCss`.

Template properties (all `string \| Function`, default `null`): `headerTemplate`, `itemTemplate`, `groupHeaderTemplate`, `emptyTemplate`, `noResultsTemplate`, `undoTemplate`, `footerTemplate`.

---

## Item and Navigation Fields

### ConversationItem (`conversations`)

| Field | Type | Default | Description |
|---|---|---|---|
| `id` | `string` | `''` | Unique id. Events and methods use it. |
| `title` | `string` | `''` | Title shown in the list. |
| `preview` | `string` | `''` | Preview text, shown when `showPreview` is `true`. |
| `createdAt` | `number \| Date` | `null` | Creation time. |
| `updatedAt` | `number \| Date` | `null` | Last update time. Used for date groups. |
| `pinned` | `boolean` | `false` | Pinned conversations are in the Pinned section. |
| `archived` | `boolean` | `false` | Archived conversations are in the Archived section. |
| `temporary` | `boolean` | `false` | Marks a temporary conversation. |
| `running` | `boolean` | `false` | Marks a conversation that is still producing a response. |
| `parentId` | `string` | `''` | Id of the conversation this one branches from. |
| `branchLabel` | `string` | `''` | Label of a branch. |
| `messageCount` | `number` | `null` | Number of messages. |
| `iconCss` | `string` | `''` | Icon CSS class. |
| `data` | `Object` | `null` | Your own data, passed back in events. |

### ConversationNavItem (`navItems`)

| Field | Type | Default |
|---|---|---|
| `id`, `text`, `iconCss` | `string` | `''` |
| `badge` | `string` | `''` |
| `disabled` | `boolean` | `false` |

### ConversationFooterItem (`footerItems`) and ConversationFooterMenuItem (`menuItems`)

| Field | Type | Default |
|---|---|---|
| `id`, `text`, `iconCss` | `string` | `''` |
| `description`, `avatarText` | `string` | `''` (footer item only) |
| `disabled` | `boolean` | `false` |

---

## Events

| Event | Args | Fires when |
|---|---|---|
| `select` | `ConversationSelectEventArgs` | The user selects a conversation. |
| `create` | `ConversationCreateEventArgs` | The user creates a conversation. |
| `rename` | `ConversationRenameEventArgs` | The user renames a conversation. |
| `pin` | `ConversationActionEventArgs` | The user pins or unpins conversations. |
| `archive` | `ConversationActionEventArgs` | The user archives conversations. |
| `restore` | `ConversationRestoreEventArgs` | The user restores archived conversations, or restores a deleted one from Undo. |
| `delete` | `ConversationActionEventArgs` | The user asks to delete conversations. |
| `deleteCommit` | `ConversationActionEventArgs` | The deletion is confirmed and committed. |
| `branch` | `ConversationActionEventArgs` | The user branches a conversation. |
| `search` | `ConversationSearchEventArgs` | The user searches the conversations. |
| `sectionToggle` | `ConversationSectionToggleEventArgs` | A section is expanded or collapsed. |
| `import` | `ConversationImportEventArgs` | A file is chosen for import. |
| `export` | `ConversationExportEventArgs` | A conversation is exported. |
| `openChange` | `ConversationOpenChangeEventArgs` | The sidebar opens or closes. |
| `navItemClick` | `ConversationNavItemClickEventArgs` | The user clicks a navigation item. |
| `footerItemClick` | `ConversationFooterItemClickEventArgs` | The user clicks a footer item or footer menu item. |
| `created` | `Object` | The primitive has been rendered. |

### Event arguments

```typescript
interface ConversationSelectEventArgs {
    id: string;
    previousId: string;
    item: ConversationItem;
    isInteracted: boolean;
    cancel: boolean;        // set true to keep the previous conversation open
}

interface ConversationCreateEventArgs {
    cancel: boolean;
}

interface ConversationRenameEventArgs {
    id: string;
    item: ConversationItem;
    oldTitle: string;
    title: string;
    cancel: boolean;
}

interface ConversationActionEventArgs {
    action: 'Pin' | 'Unpin' | 'Rename' | 'Branch' | 'Export' | 'Archive' | 'Restore' | 'Delete';
    ids: string[];
    items: ConversationItem[];
    pinned?: boolean;       // present for pin actions
    cancel: boolean;
}

interface ConversationRestoreEventArgs extends ConversationActionEventArgs {
    source: 'Archive' | 'Undo';
}

interface ConversationSearchEventArgs {
    query: string;
    results: ConversationSearchResult[];
    cancel: boolean;
}

interface ConversationSectionToggleEventArgs {
    section: string;        // 'Pinned' | 'Recents' | 'Archived' (or a custom section name)
    expanded: boolean;
    isInteracted: boolean;
    cancel: boolean;
}

interface ConversationImportEventArgs {
    file: File;
    fileName: string;
    size: number;
    text: string;
    json: Object;
    error: string;
    cancel: boolean;
}

interface ConversationExportEventArgs {
    ids: string[];
    items: ConversationItem[];
    format: string;         // one of exportFormats
    content: string | Blob;
    fileName: string;
    mimeType: string;
    cancel: boolean;
}

interface ConversationOpenChangeEventArgs {
    isOpen: boolean;
    previousIsOpen: boolean;
    docked: boolean;
    reason: 'Toggle' | 'Backdrop' | 'DocumentClick' | 'Swipe' | 'Escape' | 'Select' | 'Resize' | 'Api';
    isInteracted: boolean;
    cancel: boolean;
}

interface ConversationNavItemClickEventArgs {
    item: ConversationNavItem;
    isInteracted: boolean;
    cancel: boolean;
}

interface ConversationFooterItemClickEventArgs {
    item: ConversationFooterItem | ConversationFooterMenuItem;
    parentItem: ConversationFooterItem;
    isInteracted: boolean;
    cancel: boolean;
}
```

`ConversationActionEventArgs` also has the same fields for `archive`, `delete`, `deleteCommit` and `branch`. Only `pin` and `restore` need the extra fields above.

---

## Methods

| Method | Signature | Description |
|---|---|---|
| `show()` | `show(): void` | Shows the sidebar. |
| `hide()` | `hide(): void` | Hides the sidebar. |
| `toggle(isInteracted?)` | `toggle(isInteracted?: boolean): void` | Toggles the sidebar. The optional flag tells the primitive whether the user made the change. Check the source for how it is reported. |
| `focusSearch()` | `focusSearch(): void` | Focuses the search box. |
| `clearSearch()` | `clearSearch(): void` | Clears the search box. |
| `scrollToItem(id)` | `scrollToItem(id: string): void` | Scrolls a conversation into view. |
| `startRename(id)` | `startRename(id: string): void` | Starts inline rename for a conversation. |
| `openImport()` | `openImport(): void` | Opens the import dialog. |
| `destroy()` | `destroy(): void` | Removes the primitive and its event handlers. |

---

## Templates

| Template | Purpose |
|---|---|
| `headerTemplate` | Custom sidebar header. |
| `itemTemplate` | Custom conversation row. |
| `groupHeaderTemplate` | Custom group heading. |
| `emptyTemplate` | Shown when there are no conversations. |
| `noResultsTemplate` | Shown when a search has no results. |
| `undoTemplate` | Custom Undo bar. |
| `footerTemplate` | Custom sidebar footer. |

The template arguments are defined by the render code of the primitive. Check the source before relying on them.

---

## Angular Usage

The example shows the sidebar and a simple chat area. The application keeps its own store and sets `conversations` again after each action.

```typescript
import { Component, AfterViewInit, OnDestroy, ViewChild, ElementRef } from '@angular/core';
import { ConversationManagerPrimitive, ConversationSelectEventArgs } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
  standalone: true,
  selector: 'app-root',
  template: `<div class="primitive-conversation-manager">
    <div class="demo-shell">
      <div #history></div>
      <div class="e-main-content">
        <div class="demo-bar">
          <button type="button" class="e-btn" (click)="onOpen()">Chats</button>
          <strong>{{ title }}</strong>
        </div>
        <div class="demo-chat" aria-live="polite">
          @for (text of messages; track $index) {
            <p>{{ text }}</p>
          }
        </div>
      </div>
    </div>
  </div>`,
})
export class AppComponent implements AfterViewInit, OnDestroy {
  @ViewChild('history', { static: true }) public history!: ElementRef<HTMLElement>;
  public title: string = 'Plan the product launch';
  public messages: string[] = ['Draft the launch checklist.', 'Review the pricing page.'];
  private manager: ConversationManagerPrimitive;
  private store: any[] = [];

  public ngAfterViewInit(): void {
    const HOUR: number = 3600000;
    this.store = [
      { id: 'c1', title: 'Plan the product launch', updatedAt: Date.now() - HOUR, pinned: true },
      { id: 'c2', title: 'Trip to Japan in spring', updatedAt: Date.now() - 2 * HOUR },
      { id: 'c3', title: 'Weekly report draft', updatedAt: Date.now() - 3 * 24 * HOUR },
      { id: 'c4', title: 'Old budget notes', updatedAt: Date.now() - 40 * 24 * HOUR, archived: true }
    ];

    this.manager = new ConversationManagerPrimitive({
      conversations: this.store.slice(),
      activeId: 'c1',
      headerTitle: 'Contoso Copilot',
      select: (args: ConversationSelectEventArgs) => {
        const item: any = this.store.filter((entry: any) => entry.id === args.id)[0];
        this.title = item ? item.title : 'No conversation open';
        this.messages = ['Select a conversation to see its messages.'];
      },
      rename: (args: any) => {
        this.store = this.store.map((entry: any) => entry.id === args.id ? Object.assign({}, entry, { title: args.title }) : entry);
        this.manager.conversations = this.store.slice();
      },
      archive: (args: any) => {
        this.store = this.store.map((entry: any) => args.ids.indexOf(entry.id) !== -1 ? Object.assign({}, entry, { archived: true }) : entry);
        this.manager.conversations = this.store.slice();
      },
      deleteCommit: (args: any) => {
        this.store = this.store.filter((entry: any) => args.ids.indexOf(entry.id) === -1);
        this.manager.conversations = this.store.slice();
      }
    }, this.history.nativeElement);
  }

  public onOpen(): void {
    this.manager.toggle(true);
  }

  public ngOnDestroy(): void {
    this.manager.destroy();
  }
}
```

Note: the snippet above handles `deleteCommit` rather than `delete`, so the store changes only after the deletion is confirmed. The UG snippet handles `delete`; use whichever matches your confirmation flow.

---

## Default Behaviour

- The sidebar is open (`isOpen` is `true`) on the `Left` side, `280px` wide (`sidebarWidth`).
- Sections are Pinned and Recents, expanded. Archived is collapsed and shown (`showArchived`).
- Active conversations are grouped by date (`groupBy: 'Date'`).
- Delete asks for confirmation (`confirmDelete: true`) and then shows an Undo bar for 5 seconds (`undoTimeout: 5000`).
- The row menu offers Pin, Rename, Branch, Export, Archive, Restore and Delete.
- Import accepts `.json` files up to 5 MB. Export offers Markdown and Json.
- `activeId` is set after an uncancelled `select`. It is not persisted.

---

## Edge Cases and Restrictions

- **Your store is the source of truth:** the examples update `conversations` from your own store after each event. Do the same for `rename`, `pin`, `archive`, `restore`, `delete` or `branch`, so the list matches your data.
- **Cancellation:** the args of `select`, `create`, `rename`, `delete`, `import` and `export` include `cancel`. Setting it to `true` is how a handler stops the action. Use it for your own confirmation step.
- **Undo:** `restore` with `source: 'Undo'` is raised when the user restores a deleted conversation from the Undo bar (per the `source` type in source).
- **Delete events:** `delete` and `deleteCommit` are both listed in the UG. The UG describes `deleteCommit` as the event raised once the deletion is confirmed. Pick one event to change your store, not both.
- **Undo timeout:** `undoTimeout: 0` shows no Undo bar (per the `undoTimeout` doc comment).
- **Import:** `import` carries the file, its `text` and `json`, and an `error` field. Check `error` before you use the content.
- **Branches:** `parentId` and `branchLabel` describe a branch. `expandedBranches` lists the open branches. `branchDisplay` controls how branches are shown (`Flat` or `Nested`).
- **Search:** `searchDelay` (200 ms by default) is the delay before a search runs. `searchResults` defaults to `null`.
- **Restricted actions:** the `actions` array limits what the row menu offers. An action missing from it is not shown.
- **After destroy:** do not call methods on a destroyed instance.

---

## Best Practices

- Keep one conversation store in your application. Derive `conversations` from it and set the property again after each change.
- Use `deleteCommit` to remove conversations from your store, and keep `confirmDelete` `true` for destructive deletes.
- Keep `updatedAt` current on every conversation. Date groups depend on it.
- Use `data` on each item to carry your own identifiers or metadata into events.
- Use `scrollToItem(id)` after a create or select when the list is long.
- Call `destroy()` in `ngOnDestroy` to remove event handlers.

---

## Source Notes

Documented from the UG page `ai-assistview/primitives/conversation-manager.md` and checked against `src/primitives/conversation-manager/conversation-manager.ts` and `core.ts`. All properties, events and methods listed above exist in source. Differences:

- The UG `ConversationItem` description lists `createdAt`, `updatedAt` and `preview`. Source has those and also `data`. `data` is not in the UG.
- The UG table omits many properties: `activeId`, `searchText`, `groupBy`, `sectionState`, `branchDisplay`, `confirmDelete`, `undoTimeout`, `titleMaxLength`, `loading`, `searchDelay`, the sidebar, dock and search options, `headerTitle`, `selectedNavItem`, all icon properties, and all templates. They exist in source and are listed here.
- The UG `actions` default matches source. Source also accepts `Unpin` as an action value.
- The UG `delete` and `deleteCommit` entries describe the same flow. In source, `delete` is raised first and `deleteCommit` after confirmation.
- The UG does not document the `import` and `export` argument objects. They are listed above.
- The Angular UG snippet imports from `@syncfusion/ej2-angular-interactive-chat`. The source exports the class from `@syncfusion/ej2-interactive-chat`. The Angular import has not been confirmed in source.
- The `buildTree` function of this module is published as `buildConversationTree` from the package. Do not import `buildTree` from the package root for this module; it refers to AgentTrace's helper.
