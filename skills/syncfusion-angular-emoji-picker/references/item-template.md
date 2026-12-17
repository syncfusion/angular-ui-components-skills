# Item Template in Angular Emoji Picker

## Table of Contents
- [Template syntax](#template-syntax)
- [Sample](#sample)

---

The `itemTemplate` property customizes how each item is rendered in the palette. By default, the `value` of the item is shown.

The template can be a template string, a CSS selector of a template element, or a function. The template receives the item, so it can use the `value`, `name`, `keywords` and `groupBy` fields.

## Template syntax

The sample uses a template string. The `${value}` and `${name}` placeholders are replaced with the fields of each item.

## Sample

The following example shows each item in a custom element. The element grows when the item is hovered.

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
        <ejs-emojipicker [itemTemplate]="itemTemplate"></ejs-emojipicker>
    </div>`
})

export class AppComponent {
    // Renders each item with a custom element.
    public itemTemplate: string = '<span class="e-custom-emoji" title="${name}">${value}</span>';
}
```

```css
.e-custom-emoji {
    display: inline-block;
    transition: transform 0.15s ease-in-out;
}

.e-emoji-picker-item:hover .e-custom-emoji {
    transform: scale(1.3);
}
```

The template changes only the content of the item. Keyboard navigation, selection, and the accessible name of the item work in the same way as for the default items.
