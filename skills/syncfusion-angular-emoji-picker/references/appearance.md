# Appearance in Angular Emoji Picker

## Table of Contents
- [Custom icon](#custom-icon)
- [CSS class](#css-class)
- [Disabled state](#disabled-state)
- [Themes](#themes)
- [CSS classes for customization](#css-classes-for-customization)

---

You can change the look of the Emoji Picker with properties and CSS classes. The theme import from [Getting Started](getting-started.md) must be present for the samples to render.

## Custom icon

The button shows only an icon. The `iconCss` property sets the CSS classes of the icon. The default value is `e-icons e-emoji`. The accessible name of the button is the localized **Emoji Picker** text.

The following example sets `iconCss` to a custom class. The CSS rule adds the icon glyph.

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
        <ejs-emojipicker iconCss="e-custom-icon"></ejs-emojipicker>
    </div>`
})

export class AppComponent { }
```

```css
.e-custom-icon::before {
    content: '\1F60A';
    font-size: 18px;
}
```

## CSS class

The `cssClass` property adds one or more CSS classes, separated by a space, to both the button and the popup. Use it to style one Emoji Picker without changing the others.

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
        <ejs-emojipicker cssClass="e-custom-picker"></ejs-emojipicker>
    </div>`
})

export class AppComponent { }
```

```css
.e-emoji-picker.e-custom-picker,
.e-emoji-picker-popup.e-custom-picker .e-emoji-picker-header {
    background-color: #e0f2fe;
}

.e-emoji-picker-popup.e-custom-picker .e-emoji-picker-item:hover {
    background-color: #bae6fd;
}
```

## Disabled state

To disable the Emoji Picker, bind the `disabled` property to `true`. A disabled Emoji Picker cannot be opened. If the popup is open when the property changes to `true`, the popup closes.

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
        <ejs-emojipicker [disabled]="true"></ejs-emojipicker>
    </div>`
})

export class AppComponent { }
```

## Themes

The Emoji Picker supports the Syncfusion built-in themes, such as Tailwind 3, Bootstrap 5.3, Fluent 2, Material 3 and High Contrast, in light and dark modes. Import the stylesheet for the theme that your application uses. You can also customize a theme with the [Theme Studio](https://ej2.syncfusion.com/themestudio/).

## CSS classes for customization

Use these CSS classes to style the parts of the Emoji Picker.

| CSS class | Element |
|---|---|
| `e-emoji-picker` | The Emoji Picker button. |
| `e-emoji-picker-popup` | The popup. |
| `e-emoji-picker-header` | The header that contains the search box. |
| `e-emoji-picker-search` | The search box. |
| `e-emoji-picker-toolbar` | The category toolbar. |
| `e-emoji-picker-category` | A category button in the toolbar. |
| `e-emoji-picker-content` | The scrollable area of the palette. |
| `e-emoji-picker-grid` | The grid of items. |
| `e-emoji-picker-item` | An item in the grid. |
| `e-emoji-picker-selected` | The last selected item. |
| `e-emoji-picker-no-result` | The message shown when the search finds no items. |
| `e-emoji-picker-footer` | The footer that shows the focused item and the **Esc to close** hint. |
