# Recently Used Emojis in Angular Emoji Picker

## Table of Contents
- [Show recent emojis](#show-recent-emojis)
- [Keep recent emojis across page loads](#keep-recent-emojis-across-page-loads)
- [Add an item to the recent emojis](#add-an-item-to-the-recent-emojis)

---

The Emoji Picker tracks the items that the user selects. It shows them in the first category, **Recently Used**.

## Show recent emojis

The recent category is shown by default. The `showRecent` property controls it. The category appears after the first item is selected. It holds up to 16 items, with the most recently selected item first. Selecting an item that is already in the list moves it to the top.

To hide the recent category, bind `showRecent` to `false`.

## Keep recent emojis across page loads

Recent items are kept for each instance of the Emoji Picker. By default, they are lost when the page reloads. To keep them in the local storage of the browser, bind `enablePersistence` to `true`.

```ts
import { Component } from '@angular/core';
import { EmojiPickerModule } from '@syncfusion/ej2-angular-emoji-picker';

@Component({
    imports: [
        EmojiPickerModule
    ],
    standalone: true,
    selector: 'app-root',
    template: `<!-- To render the Emoji Picker. -->
    <div id="container">
        <ejs-emojipicker id="emoji-picker-recent" [showRecent]="true" [enablePersistence]="true"></ejs-emojipicker>
    </div>`
})

export class AppComponent { }
```

The recent items are stored with the `id` of the Emoji Picker element. Set a unique and fixed `id` for each Emoji Picker that uses persistence.

## Add an item to the recent emojis

To add an item to the recent category from code, call the `recordRecent` method with the item. Use this when another action inserts the item, such as an emoji shortcut typed in a text box.

`recordRecent` stores the `value` of the item. It does nothing when `showRecent` is `false`.

```ts
import { Component, ViewChild } from '@angular/core';
import { EmojiPickerModule, EmojiPickerComponent } from '@syncfusion/ej2-angular-emoji-picker';
import type { EmojiPickerItemModel } from '@syncfusion/ej2-angular-emoji-picker';

@Component({
    imports: [
        EmojiPickerModule
    ],
    standalone: true,
    selector: 'app-root',
    template: `<!-- To render the Emoji Picker. -->
    <div id="container">
        <button class="e-btn" (click)="onShortcut()">Insert thumbs up</button>
        <ejs-emojipicker id="emoji-picker-recent" [enablePersistence]="true" #emojiPicker></ejs-emojipicker>
    </div>`
})

export class AppComponent {
    @ViewChild('emojiPicker')
    public emojiPicker?: EmojiPickerComponent;

    public onShortcut(): void {
        const item: EmojiPickerItemModel = { value: '\u{1F44D}', name: 'thumbs up' };
        this.emojiPicker?.recordRecent(item);
    }
}
```
