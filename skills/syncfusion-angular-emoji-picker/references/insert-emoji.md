# Insert an Emoji into a Text Area in Angular Emoji Picker

## Table of Contents
- [How the insert works](#how-the-insert-works)
- [Sample](#sample)
- [Content editable elements](#content-editable-elements)

---

The Emoji Picker does not insert the selected item. The application decides where the item goes, in the `select` event. This section shows how to insert the selected emoji at the caret position of a text area.

## How the insert works

1. Store the caret position when the text area loses the focus. The focus moves to the popup when it opens.
2. In the `select` event, insert `args.item.value` at the stored position with the `setRangeText` method of the text area.
3. Bind `focusOnClose` to `false`. In the `close` event, move the focus back to the text area, so that the user can keep typing.

## Sample

The text area and the picker sit in one row. The CSS sets the layout of the row and the size of the text area.

```ts
import { Component } from '@angular/core';
import { EmojiPickerModule } from '@syncfusion/ej2-angular-emoji-picker';
import type { EmojiSelectEventArgs } from '@syncfusion/ej2-angular-emoji-picker';

@Component({
    imports: [
        EmojiPickerModule
    ],
    standalone: true,
    selector: 'app-root',
    template: `<!-- To render the Emoji Picker. -->
    <div id="container">
        <div class="editor-row">
            <textarea #message id="message" placeholder="Type a message" (blur)="onBlur(message)"></textarea>
            <ejs-emojipicker (select)="onSelect($event, message)" (close)="message.focus()" [focusOnClose]="false"></ejs-emojipicker>
        </div>
    </div>`
})

export class AppComponent {
    private start: number = 0;
    private end: number = 0;

    // Stores the caret position before the focus moves to the popup.
    public onBlur(textarea: HTMLTextAreaElement): void {
        this.start = textarea.selectionStart;
        this.end = textarea.selectionEnd;
    }

    // Inserts the selected emoji at the stored caret position.
    public onSelect(args: EmojiSelectEventArgs, textarea: HTMLTextAreaElement): void {
        textarea.setRangeText(args.item.value as string, this.start, this.end, 'end');
        this.start = this.end = textarea.selectionStart;
    }
}
```

```css
#message {
    width: 320px;
    height: 100px;
    resize: none;
}

.editor-row {
    display: flex;
    gap: 8px;
    align-items: flex-start;
}
```

## Content editable elements

For a `contenteditable` element, store the selection `Range` instead of the caret position. Then insert a text node that holds the emoji into the range.
