# Events in Angular Emoji Picker

## Table of Contents
- [Event list](#event-list)
- [Event arguments](#event-arguments)
- [Sample](#sample)

---

The Emoji Picker raises events when the user acts on it and when its state changes. Bind an event with the Angular event syntax, such as `(select)="onSelect($event)"`.

## Event list

| Name | Arguments | Description |
|---|---|---|
| `created` | `Event` | Triggers when the Emoji Picker is rendered. |
| `beforeOpen` | `EmojiPickerBeforeOpenCloseEventArgs` | Triggers before the popup opens. Set `cancel` to `true` to stop it from opening. |
| `open` | `EmojiPickerOpenCloseEventArgs` | Triggers after the popup opens. |
| `beforeClose` | `EmojiPickerBeforeOpenCloseEventArgs` | Triggers before the popup closes. Set `cancel` to `true` to stop it from closing. |
| `close` | `EmojiPickerOpenCloseEventArgs` | Triggers after the popup closes. |
| `select` | `EmojiSelectEventArgs` | Triggers when an item is selected. Set `cancel` to `true` to keep the popup open and to keep the item out of the recent emojis. |
| `search` | `EmojiSearchEventArgs` | Triggers when the search text changes. |
| `destroyed` | `Event` | Triggers when the Emoji Picker is destroyed. |

## Event arguments

The argument types are interfaces. Import them with `import type`.

**EmojiSelectEventArgs**

| Name | Type | Description |
|---|---|---|
| `item` | `EmojiPickerItemModel` | The selected item. |
| `element` | `HTMLElement` | The element of the selected item. |
| `source` | `'Category'` \| `'Recent'` \| `'Search'` | Where the item was selected: a category, the recent emojis, or the search results. |
| `event` | `Event` | The event that selected the item. |
| `cancel` | `boolean` | Set to `true` to cancel the selection. |

**EmojiPickerBeforeOpenCloseEventArgs**

| Name | Type | Description |
|---|---|---|
| `element` | `HTMLElement` | The popup element. |
| `event` | `Event` | The event that opens or closes the popup. |
| `cancel` | `boolean` | Set to `true` to cancel the action. |

**EmojiPickerOpenCloseEventArgs**

| Name | Type | Description |
|---|---|---|
| `element` | `HTMLElement` | The popup element. |

**EmojiSearchEventArgs**

| Name | Type | Description |
|---|---|---|
| `query` | `string` | The search text. |
| `items` | `EmojiPickerItemModel[]` | The items that match the search text. |

## Sample

The following example handles every event of the Emoji Picker. Each handler logs the event name and its arguments.

```ts
import { Component } from '@angular/core';
import { EmojiPickerModule } from '@syncfusion/ej2-angular-emoji-picker';
import type { EmojiPickerBeforeOpenCloseEventArgs, EmojiPickerOpenCloseEventArgs, EmojiSearchEventArgs, EmojiSelectEventArgs } from '@syncfusion/ej2-angular-emoji-picker';

@Component({
    imports: [
        EmojiPickerModule
    ],
    standalone: true,
    selector: 'app-root',
    template: `<!-- To render the Emoji Picker. -->
    <div id="container">
        <ejs-emojipicker (created)="onCreated()" (beforeOpen)="onBeforeOpen($event)" (open)="onOpen($event)" (beforeClose)="onBeforeClose($event)" (close)="onClose($event)" (select)="onSelect($event)" (search)="onSearch($event)" (destroyed)="onDestroyed()"></ejs-emojipicker>
    </div>`
})

export class AppComponent {
    public onCreated(): void {
        console.log('created');
    }
    public onBeforeOpen(args: EmojiPickerBeforeOpenCloseEventArgs): void {
        console.log('beforeOpen', args);
    }
    public onOpen(args: EmojiPickerOpenCloseEventArgs): void {
        console.log('open', args);
    }
    public onBeforeClose(args: EmojiPickerBeforeOpenCloseEventArgs): void {
        console.log('beforeClose', args);
    }
    public onClose(args: EmojiPickerOpenCloseEventArgs): void {
        console.log('close', args);
    }
    public onSelect(args: EmojiSelectEventArgs): void {
        console.log('select', args);
    }
    public onSearch(args: EmojiSearchEventArgs): void {
        console.log('search', args);
    }
    public onDestroyed(): void {
        console.log('destroyed');
    }
}
```
