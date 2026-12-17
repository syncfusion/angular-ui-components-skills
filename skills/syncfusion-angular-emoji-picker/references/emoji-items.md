# Emoji Items and Categories in Angular Emoji Picker

## Table of Contents
- [Built-in emoji set](#built-in-emoji-set)
- [Custom items](#custom-items)
- [Flat grid without categories](#flat-grid-without-categories)
- [Special characters](#special-characters)
- [See also](#see-also)

---

The Emoji Picker shows a palette of items in a popup. Use the built-in emoji set, or provide your own items with the `items` property.

## Built-in emoji set

When the `items` property is not set or is empty, the Emoji Picker uses its built-in emoji set. The built-in items are grouped into these categories:

* Smileys & People
* Animals & Nature
* Food & Drink
* Activities
* Travel & Places
* Objects
* Symbols

The category toolbar at the top of the popup shows one button for each category. Selecting a button scrolls the palette to that category. The active button changes as the user scrolls.

## Custom items

To show your own items, bind the `items` property to a list of objects. Each object has these fields:

| Field | Type | Description |
|---|---|---|
| `value` | `string` | The emoji or character that is shown in the palette and returned when the item is selected. |
| `name` | `string` | The name of the item. It is used as the tooltip, as the accessible name, and to search for the item. |
| `keywords` | `string[]` | Additional words used to search for the item. |
| `groupBy` | `string` | The name of the category that the item belongs to. |

Items that have the same `groupBy` value appear together in one category. The categories appear in the order in which they first occur in the list.

The model type `EmojiPickerItemModel` is a type-only export. Import it with `import type`.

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
    template: `<!-- To render the Emoji Picker. -->
    <div id="container">
        <ejs-emojipicker [items]="items"></ejs-emojipicker>
    </div>`
})

export class AppComponent {
    // Items with the same groupBy value are shown in one category.
    public items: EmojiPickerItemModel[] = [
        { value: '\u{1F600}', name: 'grinning face', keywords: ['smile', 'happy'], groupBy: 'Smileys & People' },
        { value: '\u{1F602}', name: 'face with tears of joy', keywords: ['laugh', 'lol'], groupBy: 'Smileys & People' },
        { value: '\u{1F60D}', name: 'smiling face with heart-eyes', keywords: ['love'], groupBy: 'Smileys & People' },
        { value: '\u{1F914}', name: 'thinking face', keywords: ['hmm', 'think'], groupBy: 'Smileys & People' },
        { value: '\u{1F436}', name: 'dog face', keywords: ['pet', 'puppy'], groupBy: 'Animals & Nature' },
        { value: '\u{1F431}', name: 'cat face', keywords: ['pet', 'kitten'], groupBy: 'Animals & Nature' },
        { value: '\u{1F335}', name: 'cactus', keywords: ['plant', 'desert'], groupBy: 'Animals & Nature' },
        { value: '\u{1F355}', name: 'pizza', keywords: ['food', 'slice'], groupBy: 'Food & Drink' },
        { value: '\u{2615}', name: 'hot beverage', keywords: ['coffee', 'tea'], groupBy: 'Food & Drink' },
        { value: '\u{1F382}', name: 'birthday cake', keywords: ['birthday', 'party'], groupBy: 'Food & Drink' }
    ];
}
```

When the `groupBy` value matches the name of a built-in category, such as `Food & Drink`, the category button uses the built-in icon of that category. Otherwise, the default emoji icon is used.

## Flat grid without categories

When no item has a `groupBy` value, the items appear in one flat grid. The category toolbar is not shown. This suits a short list of quick reactions. The following example also turns off the search box and the recent category, so that only the grid is shown.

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
    template: `<!-- To render the Emoji Picker. -->
    <div id="container">
        <ejs-emojipicker [items]="items" [enableSearch]="false" [showRecent]="false"></ejs-emojipicker>
    </div>`
})

export class AppComponent {
    // Items without a groupBy value are shown in one flat grid.
    public items: EmojiPickerItemModel[] = [
        { value: '\u{1F44D}', name: 'thumbs up', keywords: ['like', 'yes'] },
        { value: '\u{2764}\u{FE0F}', name: 'red heart', keywords: ['love'] },
        { value: '\u{1F602}', name: 'face with tears of joy', keywords: ['laugh'] },
        { value: '\u{1F62E}', name: 'face with open mouth', keywords: ['wow', 'surprise'] },
        { value: '\u{1F622}', name: 'crying face', keywords: ['sad'] },
        { value: '\u{1F389}', name: 'party popper', keywords: ['celebrate', 'tada'] }
    ];
}
```

When only some items have a `groupBy` value, the items without a category appear in a category named **Other**. The text of this category is localized. See [Localization](localization.md).

## Special characters

The items are not limited to emojis. Any character, such as a currency symbol or an arrow, can be the `value` of an item. In this way, the Emoji Picker works as a special character picker.

## See also

* [Search](search.md)
* [Recently Used Emojis](recent-emojis.md)
* [Item Template](item-template.md)
