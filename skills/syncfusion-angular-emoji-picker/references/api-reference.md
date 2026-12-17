# API Reference: Angular Emoji Picker

## Table of Contents
- [Packages and module](#packages-and-module)
- [Properties](#properties)
- [Events](#events)
- [Methods](#methods)
- [Event argument types](#event-argument-types)
- [EmojiPickerItemModel](#emojipickeritemmodel)

---

## Packages and module

| Item | Value |
|---|---|
| npm package | `@syncfusion/ej2-angular-emoji-picker` |
| Theme package | `@syncfusion/ej2-tailwind3-theme` |
| Module | `EmojiPickerModule` |
| Component class | `EmojiPickerComponent` |
| Selector | `ejs-emojipicker` |

```ts
import { EmojiPickerModule, EmojiPickerComponent } from '@syncfusion/ej2-angular-emoji-picker';
```

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `items` | `EmojiPickerItemModel[]` | `[]` | Custom items. The built-in emoji set is used when the array is empty. |
| `enableSearch` | `boolean` | `true` | Shows the search box. |
| `showRecent` | `boolean` | `true` | Shows the Recently Used category. |
| `enablePersistence` | `boolean` | Base component default | Keeps recent items in local storage. |
| `popupWidth` | `string \| number` | `'auto'` | Width of the popup. |
| `popupHeight` | `string \| number` | `'auto'` | Height of the popup. |
| `showButton` | `boolean` | `true` | Renders the built-in button. |
| `relateTo` | `HTMLElement \| string` | `null` | Element, or CSS selector, that the popup is positioned against. |
| `focusOnClose` | `boolean` | `true` | Moves the focus back to the picker when the popup closes. |
| `iconCss` | `string` | `'e-icons e-emoji'` | CSS classes of the button icon. |
| `cssClass` | `string` | `''` | CSS classes added to the button and the popup. |
| `disabled` | `boolean` | `false` | Disables the picker. |
| `itemTemplate` | `string \| Function` | `null` | Template for each item. |
| `locale` | `string` | Base component default | Culture of the texts. |
| `enableRtl` | `boolean` | Base component default | Renders the picker from right to left. |

## Events

| Event | Argument type | Description |
|---|---|---|
| `created` | `Event` | Triggers when the picker is rendered. |
| `beforeOpen` | `EmojiPickerBeforeOpenCloseEventArgs` | Triggers before the popup opens. Cancelable. |
| `open` | `EmojiPickerOpenCloseEventArgs` | Triggers after the popup opens. |
| `beforeClose` | `EmojiPickerBeforeOpenCloseEventArgs` | Triggers before the popup closes. Cancelable. |
| `close` | `EmojiPickerOpenCloseEventArgs` | Triggers after the popup closes. |
| `select` | `EmojiSelectEventArgs` | Triggers when an item is selected. Cancelable. |
| `search` | `EmojiSearchEventArgs` | Triggers when the search text changes. |
| `destroyed` | `Event` | Triggers when the picker is destroyed. |

## Methods

| Method | Return type | Description |
|---|---|---|
| `show()` | `void` | Opens the popup. |
| `hide()` | `void` | Closes the popup. |
| `toggle()` | `void` | Opens or closes the popup. |
| `isOpen()` | `boolean` | Returns `true` when the popup is open. |
| `focusIn()` | `void` | Sets the focus to the picker. |
| `recordRecent(item)` | `void` | Adds an `EmojiPickerItemModel` to the recent items. Does nothing when `showRecent` is `false`. |
| `destroy()` | `void` | Removes the picker and its popup from the page. |

## Event argument types

Import these types with `import type`.

**EmojiSelectEventArgs**

| Field | Type | Description |
|---|---|---|
| `item` | `EmojiPickerItemModel` | The selected item. |
| `element` | `HTMLElement` | The element of the selected item. |
| `source` | `EmojiSelectSource` | `'Category'`, `'Recent'` or `'Search'`. |
| `event` | `Event` | The event that selected the item. Optional. |
| `cancel` | `boolean` | Set to `true` to cancel the selection. Optional. |

**EmojiSelectSource** (type alias)

`'Category' | 'Recent' | 'Search'`

**EmojiPickerBeforeOpenCloseEventArgs**

| Field | Type | Description |
|---|---|---|
| `element` | `HTMLElement` | The popup element. |
| `event` | `Event` | The event that opens or closes the popup. |
| `cancel` | `boolean` | Set to `true` to cancel the action. Optional. |

**EmojiPickerOpenCloseEventArgs**

| Field | Type | Description |
|---|---|---|
| `element` | `HTMLElement` | The popup element. |

**EmojiSearchEventArgs**

| Field | Type | Description |
|---|---|---|
| `query` | `string` | The search text. |
| `items` | `EmojiPickerItemModel[]` | The items that match the search text. |

## EmojiPickerItemModel

| Field | Type | Description |
|---|---|---|
| `value` | `string` | The emoji or character shown in the palette and returned on selection. |
| `name` | `string` | The name of the item. Used as the tooltip, the accessible name and the search text. |
| `keywords` | `string[]` | Extra words used by the search. |
| `groupBy` | `string` | The name of the category of the item. |

```ts
import type { EmojiPickerItemModel } from '@syncfusion/ej2-angular-emoji-picker';

const item: EmojiPickerItemModel = { value: '\u{1F44D}', name: 'thumbs up', keywords: ['like'], groupBy: 'Symbols' };
```
