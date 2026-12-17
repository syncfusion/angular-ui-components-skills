# Popup in Angular Emoji Picker

## Table of Contents
- [Popup size](#popup-size)
- [Open the popup from a custom trigger](#open-the-popup-from-a-custom-trigger)
- [Focus when the popup closes](#focus-when-the-popup-closes)
- [When the popup closes](#when-the-popup-closes)

---

The Emoji Picker shows its palette in a popup. By default, the popup opens below the Emoji Picker button. This section explains how to change the popup.

## Popup size

The `popupWidth` and `popupHeight` properties set the size of the popup. The value can be a number in pixels or a string with a valid CSS unit. The default value `auto` uses the size from the theme.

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
        <ejs-emojipicker [popupWidth]="300" popupHeight="320px"></ejs-emojipicker>
    </div>`
})

export class AppComponent { }
```

When the popup is too narrow to show all the category buttons, the category toolbar becomes scrollable.

## Open the popup from a custom trigger

By default, the Emoji Picker renders a button that opens and closes the popup. To use your own element instead:

* Bind `showButton` to `false`. The built-in button is not rendered.
* Bind `relateTo` to the element, or to a CSS selector of the element. The popup is positioned relative to it.
* Call the `toggle`, `show` or `hide` method from your own click handler. See [Methods](methods.md).

The example below uses a `button` as the trigger. The component reference comes from `@ViewChild`.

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
        <button id="emoji-trigger" class="e-btn" (click)="onTriggerClick()">Add reaction</button>
        <ejs-emojipicker #emojiPicker [showButton]="false" relateTo="#emoji-trigger"></ejs-emojipicker>
    </div>`
})

export class AppComponent {
    @ViewChild('emojiPicker')
    public emojiPicker?: EmojiPickerComponent;

    // Opens or closes the popup from the custom trigger.
    public onTriggerClick(): void {
        this.emojiPicker?.toggle();
    }
}
```

## Focus when the popup closes

By default, the focus moves back to the Emoji Picker when the popup closes. To keep the focus where it is, or to move it to another element in the `close` event, bind `focusOnClose` to `false`. The [Insert an Emoji](insert-emoji.md) reference shows this case.

## When the popup closes

The popup closes in these cases:

* An item is selected, unless the `select` event is canceled.
* The <kbd>Esc</kbd> key is pressed.
* The user clicks outside the popup and the Emoji Picker.
* The Emoji Picker button is clicked again, or the `hide` or `toggle` method is called.

The `beforeOpen` and `beforeClose` events can be canceled to stop the popup from opening or closing. For details, see [Events](events.md).
