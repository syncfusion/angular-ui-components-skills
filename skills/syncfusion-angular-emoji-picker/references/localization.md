# Localization and Right-to-Left in Angular Emoji Picker

## Table of Contents
- [Localization](#localization)
- [Locale keys](#locale-keys)
- [Sample: German texts](#sample-german-texts)
- [Right-to-left](#right-to-left)

---

## Localization

The texts of the Emoji Picker can be translated to any culture. Load the translated texts for the `emojipicker` module with the `L10n.load` method. Then bind the `locale` property to the culture.

The `L10n` class comes from `@syncfusion/ej2-base`. The Emoji Picker package installs this package as a dependency.

## Locale keys

The table lists the texts of the Emoji Picker and their default values in English.

| Locale key | Default text |
|---|---|
| `emojiPicker` | Emoji Picker |
| `searchEmoji` | Search emoji |
| `noResultsFound` | No results found |
| `recentlyUsed` | Recently Used |
| `searchResults` | Search results |
| `resultsFound` | {0} results found |
| `emojiCategories` | Emoji categories |
| `escToClose` | Esc to close |
| `other` | Other |

## Sample: German texts

The example loads German texts and sets `locale` to `de`. The `L10n.load` call runs when the module loads, before the component is created.

```ts
import { Component } from '@angular/core';
import { EmojiPickerModule } from '@syncfusion/ej2-angular-emoji-picker';
import { L10n } from '@syncfusion/ej2-base';

// Loads the German texts of the Emoji Picker.
L10n.load({
    'de': {
        'emojipicker': {
            emojiPicker: 'Emoji-Auswahl',
            searchEmoji: 'Emoji suchen',
            noResultsFound: 'Keine Ergebnisse gefunden',
            recentlyUsed: 'Zuletzt verwendet',
            searchResults: 'Suchergebnisse',
            resultsFound: '{0} Ergebnisse gefunden',
            emojiCategories: 'Emoji-Kategorien',
            escToClose: 'Esc zum Schließen',
            other: 'Andere'
        }
    }
});

@Component({
    imports: [
        EmojiPickerModule
    ],
    standalone: true,
    selector: 'app-root',
    template: `<!-- To render the Emoji Picker. -->
    <div id="container">
        <ejs-emojipicker locale="de"></ejs-emojipicker>
    </div>`
})

export class AppComponent { }
```

The names of the built-in categories and emojis are not localized. To show them in another language, provide your own items with translated `name`, `keywords` and `groupBy` values. See [Emoji Items](emoji-items.md).

## Right-to-left

To render the Emoji Picker from right to left, bind `enableRtl` to `true`. The <kbd>Left Arrow</kbd> and <kbd>Right Arrow</kbd> keys are also reversed in the palette.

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
        <ejs-emojipicker [enableRtl]="true"></ejs-emojipicker>
    </div>`
})

export class AppComponent { }
```
