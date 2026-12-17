# Methods in Angular Emoji Picker

## Table of Contents
- [Method list](#method-list)
- [Sample: show, hide and toggle](#sample-show-hide-and-toggle)

---

Call a method on the component instance. Get the instance with `@ViewChild`, typed as `EmojiPickerComponent`.

## Method list

| Method | Description |
|---|---|
| `show()` | Opens the popup. |
| `hide()` | Closes the popup. |
| `toggle()` | Opens the popup when it is closed, and closes it when it is open. |
| `isOpen()` | Returns `true` when the popup is open. |
| `focusIn()` | Sets the focus to the Emoji Picker. |
| `recordRecent(item)` | Adds an `EmojiPickerItemModel` to the recently used emojis. See [Recently Used Emojis](recent-emojis.md). |
| `destroy()` | Removes the Emoji Picker and its popup from the page. |

## Sample: show, hide and toggle

The following example opens and closes the popup with the `show`, `hide` and `toggle` methods. The buttons call the methods through the component reference.

```ts
import { Component, ViewChild } from '@angular/core';
import { EmojiPickerModule, EmojiPickerComponent } from '@syncfusion/ej2-angular-emoji-picker';

@Component({
    imports: [
        EmojiPickerModule
    ],
    standalone: true,
    selector: 'app-root',
    template: `<!-- To render the Emoji Picker. -->
    <div id="container">
        <div class="method-buttons">
            <button class="e-btn" (click)="emojiPicker?.show()">Show</button>
            <button class="e-btn" (click)="emojiPicker?.hide()">Hide</button>
            <button class="e-btn" (click)="emojiPicker?.toggle()">Toggle</button>
        </div>
        <ejs-emojipicker #emojiPicker></ejs-emojipicker>
    </div>`
})

export class AppComponent {
    @ViewChild('emojiPicker')
    public emojiPicker?: EmojiPickerComponent;
}
```

```css
.method-buttons {
    display: flex;
    gap: 8px;
    margin-bottom: 12px;
}
```
