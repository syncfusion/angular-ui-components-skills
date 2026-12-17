# Search in Angular Emoji Picker

## Table of Contents
- [How items are matched](#how-items-are-matched)
- [Keyboard interaction in the search box](#keyboard-interaction-in-the-search-box)
- [Disable search](#disable-search)
- [Search event](#search-event)

---

The Emoji Picker shows a search box at the top of the popup. As the user types, the palette shows only the items that match the text. The search box is shown by default. The `enableSearch` property controls it.

## How items are matched

The search ignores letter case and accents. It matches an item in this order of priority:

1. The `name` of the item is the same as the text.
2. The `name` starts with the text.
3. A word in the `name` starts with the text.
4. A keyword starts with the text.
5. A word in a keyword starts with the text.
6. The text is the Unicode code point of the item, such as `1F600` or `U+1F600`. At least four hexadecimal digits are required.

Items with a higher priority appear first. When no item matches, the popup shows the localized **No results found** message. The number of results is also announced to screen readers.

## Keyboard interaction in the search box

| Key | Action |
|---|---|
| <kbd>Down Arrow</kbd> | Moves the focus to the first result. |
| <kbd>Enter</kbd> | Selects the first result. |
| <kbd>Esc</kbd> | Clears the search text. When the search box is empty, closes the popup. |

## Disable search

To hide the search box, bind `enableSearch` to `false`.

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
        <ejs-emojipicker [enableSearch]="false"></ejs-emojipicker>
    </div>`
})

export class AppComponent { }
```

## Search event

The `search` event fires when the search text changes. The event arguments contain the search text (`query`) and the matched items (`items`). For the event syntax and the argument types, see [Events](events.md).
