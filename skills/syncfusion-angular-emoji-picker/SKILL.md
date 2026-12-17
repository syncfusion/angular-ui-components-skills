---
name: syncfusion-angular-emoji-picker
description: "Implements the Syncfusion Angular Emoji Picker (ejs-emojipicker) from @syncfusion/ej2-angular-emoji-picker using EmojiPickerModule. Use this skill for the emoji palette button and popup, built-in and custom emoji items and categories, search, recently used emojis and persistence, popup size and custom triggers, inserting the selected emoji into a text area, item templates, localization and right-to-left layout, the icon and CSS classes, events (created, beforeOpen, open, beforeClose, close, select, search, destroyed), and methods (show, hide, toggle, isOpen, focusIn, recordRecent, destroy) in Angular applications."
metadata:
  author: "Syncfusion Inc"
  version: "34.1.29"
  category: "Inputs"
---

# Emoji Picker for Angular

The Syncfusion Angular Emoji Picker renders a button. The button opens a popup with a searchable, categorized palette of emojis. The user selects an item, and the application decides where the item goes. The component does not insert text by itself.

The component comes from `@syncfusion/ej2-angular-emoji-picker`. It is used with the `<ejs-emojipicker>` selector and the `EmojiPickerModule` module. The samples in this skill are Angular standalone components.

## When to Use This Skill

Use this skill when you need to:
- **Emoji button** — add an emoji button that opens a palette in an Angular application
- **Custom items** — provide your own items, group them into categories, or show one flat grid
- **Search** — configure the search box, or turn it off
- **Recent emojis** — show recently used items, and keep them across page loads
- **Popup** — set the popup size, or open the popup from your own element
- **Insert into text** — insert the selected emoji at the caret position of a text area
- **Item template** — change how each item is rendered
- **Localization and RTL** — translate the texts, or render the popup from right to left
- **Events and methods** — react to select, open, close and search, or call `show`, `hide`, `toggle` and `recordRecent` from code

## Component Overview

The `<ejs-emojipicker>` component provides:
- A button that opens and closes the emoji popup (`showButton`, `iconCss`)
- A built-in emoji set, grouped into categories, when `items` is not set
- Custom items with `value`, `name`, `keywords` and `groupBy` (`items`)
- A search box that matches names, keywords and code points (`enableSearch`)
- A **Recently Used** category with up to 16 items (`showRecent`, `enablePersistence`)
- Popup sizing and placement (`popupWidth`, `popupHeight`, `relateTo`, `focusOnClose`)
- Custom item rendering (`itemTemplate`)
- Localization through `locale`, and right-to-left layout through `enableRtl`
- Events: `created`, `beforeOpen`, `open`, `beforeClose`, `close`, `select`, `search`, `destroyed`
- Methods: `show`, `hide`, `toggle`, `isOpen`, `focusIn`, `recordRecent`, `destroy`

## Quick Start

Install the Emoji Picker package and the Tailwind 3 theme package:

```bash
npm install @syncfusion/ej2-angular-emoji-picker --save
npm install @syncfusion/ej2-tailwind3-theme --save
```

Add the theme stylesheet to `src/styles.css`. This is the global stylesheet registered under `styles` in `angular.json`:

```css
@import "../node_modules/@syncfusion/ej2-tailwind3-theme/styles/emoji-picker/index.css";
```

Render the Emoji Picker in a standalone Angular component:

```ts
import { Component } from '@angular/core';
import { EmojiPickerModule } from '@syncfusion/ej2-angular-emoji-picker';

@Component({
    imports: [
        EmojiPickerModule
    ],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-emojipicker></ejs-emojipicker>`
})

export class AppComponent { }
```

The root component is started by `bootstrapApplication(AppComponent)` in `src/main.ts`. See [Getting Started](references/getting-started.md) for the full set of files.

---

## Documentation and Navigation Guide

This skill is organized into focused reference files. Use the guide below to find the right reference for your task.

### Getting Started
📄 **Read:** [references/getting-started.md](references/getting-started.md)

**When to read:** First-time setup, package installation, theme CSS import, first component

**Topics covered:**
- Prerequisites (Node.js LTS, Angular 17 or later with standalone components)
- Creating an Angular application with the Angular CLI
- Installing `@syncfusion/ej2-angular-emoji-picker`
- Adding the Tailwind 3 theme CSS reference
- Rendering `<ejs-emojipicker>` with `EmojiPickerModule`

---

### Appearance
📄 **Read:** [references/appearance.md](references/appearance.md)

**When to read:** Changing the button icon, adding CSS classes, disabling the picker, styling with themes

**Topics covered:**
- `iconCss` for a custom button icon
- `cssClass` for one picker instance
- `disabled` state
- CSS classes for each part of the picker

---

### Emoji Items and Categories
📄 **Read:** [references/emoji-items.md](references/emoji-items.md)

**When to read:** Using the built-in emoji set, providing custom items, grouping items into categories, showing a flat grid

**Topics covered:**
- Built-in emoji set and its categories
- `items` with `value`, `name`, `keywords` and `groupBy`
- Flat grid when no item has `groupBy`
- Special characters as items

---

### Search
📄 **Read:** [references/search.md](references/search.md)

**When to read:** Configuring the search box, understanding how items match, turning search off

**Topics covered:**
- `enableSearch`
- Match order for names, keywords and code points
- Keyboard interaction in the search box
- `search` event

---

### Popup
📄 **Read:** [references/popup.md](references/popup.md)

**When to read:** Changing the popup size, opening the popup from your own element, controlling focus, understanding when the popup closes

**Topics covered:**
- `popupWidth` and `popupHeight`
- `showButton`, `relateTo` and a custom trigger
- `focusOnClose`
- Conditions that close the popup

---

### Recently Used Emojis
📄 **Read:** [references/recent-emojis.md](references/recent-emojis.md)

**When to read:** Showing or hiding the recent category, keeping recent items across page loads, adding items from code

**Topics covered:**
- `showRecent`
- `enablePersistence` and the `id` of the picker
- `recordRecent` method
- Maximum of 16 recent items

---

### Insert an Emoji into a Text Area
📄 **Read:** [references/insert-emoji.md](references/insert-emoji.md)

**When to read:** Inserting the selected emoji into a text field at the caret position

**Topics covered:**
- Storing the caret position
- Inserting `args.item.value` in the `select` event
- Keeping focus in the text area with `focusOnClose`

---

### Item Template
📄 **Read:** [references/item-template.md](references/item-template.md)

**When to read:** Changing how each item in the palette is rendered

**Topics covered:**
- `itemTemplate` as a template string
- Template fields `value`, `name`, `keywords` and `groupBy`

---

### Localization and Right-to-Left
📄 **Read:** [references/localization.md](references/localization.md)

**When to read:** Translating the picker texts, rendering the picker from right to left

**Topics covered:**
- `locale` and `L10n.load` for the `emojipicker` texts
- Locale keys and default English texts
- `enableRtl`

---

### Accessibility
📄 **Read:** [references/accessibility.md](references/accessibility.md)

**When to read:** Keyboard use, screen reader support, WAI-ARIA attributes

**Topics covered:**
- WAI-ARIA roles and attributes for each element
- Keyboard interaction for the button, popup, search box and grid
- Right-to-left keyboard behavior

---

### Events
📄 **Read:** [references/events.md](references/events.md)

**When to read:** Reacting to selection, opening, closing or search, and canceling an action

**Topics covered:**
- `created`, `beforeOpen`, `open`, `beforeClose`, `close`, `select`, `search`, `destroyed`
- Event argument types and the `cancel` flag

---

### Methods
📄 **Read:** [references/methods.md](references/methods.md)

**When to read:** Opening, closing, toggling or focusing the picker from code

**Topics covered:**
- `show`, `hide`, `toggle`, `isOpen`, `focusIn`, `recordRecent`, `destroy`
- Access to the component with `@ViewChild`

---

### API Reference
📄 **Read:** [references/api-reference.md](references/api-reference.md)

**When to read:** Looking up a property, event, method, event argument type or item model field

**Topics covered:**
- Packages, module and selector
- Properties with types and defaults
- Events, methods and event argument types
- `EmojiPickerItemModel` fields

---

## Common Patterns

### Custom items grouped by category

```ts
import { Component } from '@angular/core';
import { EmojiPickerModule } from '@syncfusion/ej2-angular-emoji-picker';
import type { EmojiPickerItemModel } from '@syncfusion/ej2-angular-emoji-picker';

@Component({
    imports: [
        EmojiPickerModule
    ],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-emojipicker [items]="items"></ejs-emojipicker>`
})

export class AppComponent {
    public items: EmojiPickerItemModel[] = [
        { value: '\u{1F600}', name: 'grinning face', keywords: ['smile', 'happy'], groupBy: 'Smileys & People' },
        { value: '\u{1F436}', name: 'dog face', keywords: ['pet', 'puppy'], groupBy: 'Animals & Nature' },
        { value: '\u{1F355}', name: 'pizza', keywords: ['food', 'slice'], groupBy: 'Food & Drink' }
    ];
}
```

### Open and close the popup from a custom trigger

```ts
import { Component, ViewChild } from '@angular/core';
import { EmojiPickerModule, EmojiPickerComponent } from '@syncfusion/ej2-angular-emoji-picker';

@Component({
    imports: [
        EmojiPickerModule
    ],
    standalone: true,
    selector: 'app-root',
    template: `
        <button id="emoji-trigger" class="e-btn" (click)="onTriggerClick()">Add reaction</button>
        <ejs-emojipicker #emojiPicker [showButton]="false" relateTo="#emoji-trigger"></ejs-emojipicker>
    `
})

export class AppComponent {
    @ViewChild('emojiPicker')
    public emojiPicker?: EmojiPickerComponent;

    public onTriggerClick(): void {
        this.emojiPicker?.toggle();
    }
}
```

### Insert the selected emoji with the select event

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
    template: `
        <textarea #message id="message" (blur)="onBlur(message)"></textarea>
        <ejs-emojipicker (select)="onSelect($event, message)" [focusOnClose]="false" (close)="message.focus()"></ejs-emojipicker>
    `
})

export class AppComponent {
    private start: number = 0;
    private end: number = 0;

    public onBlur(textarea: HTMLTextAreaElement): void {
        this.start = textarea.selectionStart;
        this.end = textarea.selectionEnd;
    }

    public onSelect(args: EmojiSelectEventArgs, textarea: HTMLTextAreaElement): void {
        textarea.setRangeText(args.item.value, this.start, this.end, 'end');
        this.start = this.end = textarea.selectionStart;
    }
}
```

---

## Key Properties

| Property | Type | Default | Purpose |
|---|---|---|---|
| `items` | `EmojiPickerItemModel[]` | `[]` | Custom items. When empty, the built-in emoji set is used. |
| `enableSearch` | `boolean` | `true` | Shows the search box. |
| `showRecent` | `boolean` | `true` | Shows the Recently Used category. |
| `enablePersistence` | `boolean` | Base default | Keeps recent items in local storage. |
| `popupWidth` | `string \| number` | `'auto'` | Width of the popup. |
| `popupHeight` | `string \| number` | `'auto'` | Height of the popup. |
| `showButton` | `boolean` | `true` | Renders the built-in button. |
| `relateTo` | `HTMLElement \| string` | `null` | Element, or CSS selector, that the popup is positioned against. |
| `focusOnClose` | `boolean` | `true` | Moves the focus back to the picker when the popup closes. |
| `iconCss` | `string` | `'e-icons e-emoji'` | CSS classes of the button icon. |
| `cssClass` | `string` | `''` | CSS classes added to the button and the popup. |
| `disabled` | `boolean` | `false` | Disables the picker. |
| `itemTemplate` | `string \| Function` | `null` | Template for each item. |
| `locale` | `string` | Base default | Culture of the texts. |
| `enableRtl` | `boolean` | Base default | Renders the picker from right to left. |

---

## Key Events

| Event | Argument type | When it triggers |
|---|---|---|
| `created` | `Event` | The picker is rendered. |
| `beforeOpen` | `EmojiPickerBeforeOpenCloseEventArgs` | Before the popup opens. Set `cancel` to `true` to stop it. |
| `open` | `EmojiPickerOpenCloseEventArgs` | After the popup opens. |
| `beforeClose` | `EmojiPickerBeforeOpenCloseEventArgs` | Before the popup closes. Set `cancel` to `true` to stop it. |
| `close` | `EmojiPickerOpenCloseEventArgs` | After the popup closes. |
| `select` | `EmojiSelectEventArgs` | An item is selected. Set `cancel` to `true` to keep the popup open. |
| `search` | `EmojiSearchEventArgs` | The search text changes. |
| `destroyed` | `Event` | The picker is destroyed. |

---

## Key Methods

| Method | Returns | Purpose |
|---|---|---|
| `show()` | `void` | Opens the popup. |
| `hide()` | `void` | Closes the popup. |
| `toggle()` | `void` | Opens the popup when closed, and closes it when open. |
| `isOpen()` | `boolean` | Returns `true` when the popup is open. |
| `focusIn()` | `void` | Sets the focus to the picker. |
| `recordRecent(item)` | `void` | Adds an `EmojiPickerItemModel` to the recent items. |
| `destroy()` | `void` | Removes the picker and its popup from the page. |

---

## Common Use Cases

- **Reaction bar** — a short flat list of items with `showRecent` and `enableSearch` set to `false`. See [Emoji Items](references/emoji-items.md).
- **Chat or comment box** — insert the selected emoji at the caret position of a text area. See [Insert an Emoji](references/insert-emoji.md).
- **Special character picker** — use any character as the `value` of an item, such as a currency symbol. See [Emoji Items](references/emoji-items.md).
- **Translated picker** — load translated texts with `L10n.load` and bind `locale`. See [Localization](references/localization.md).
- **Custom styling** — set `iconCss` and `cssClass` for one instance. See [Appearance](references/appearance.md).

---

## Related Skills

- [Syncfusion Angular Common](../syncfusion-angular-common/) — Common utilities and base libraries used by Syncfusion Angular components
- [Syncfusion Angular Themes](../syncfusion-angular-themes/) — Theme packages used by the Emoji Picker CSS import path
