# Getting Started with Angular Emoji Picker

## Table of Contents
- [Prerequisites](#prerequisites)
- [Set up the Angular application](#set-up-the-angular-application)
- [Install the Emoji Picker package](#install-the-emoji-picker-package)
- [Add the CSS reference](#add-the-css-reference)
- [Add the Emoji Picker component](#add-the-emoji-picker-component)
- [Run the application](#run-the-application)

---

## Prerequisites

- Install a supported [Node.js](https://nodejs.org/en) LTS release and npm, or another Node package manager.
- This guide assumes Angular 17 or later with standalone components.
- The example defines the class `AppComponent` in `src/app/app.component.ts`. Angular 20 and later create the root component as `src/app/app.ts`, with the class `App`. Rename the file and the class to match the example, or apply the changes to your existing root component.

## Set up the Angular application

Install the Angular CLI globally:

```bash
npm install -g @angular/cli
```

Generate a new application:

```bash
ng new syncfusion-angular-app
```

The command asks you to choose a stylesheet format and whether to enable server-side rendering. Select the options that fit your project. Then open the application directory:

```bash
cd syncfusion-angular-app
```

## Install the Emoji Picker package

Install the Emoji Picker package:

```bash
npm install @syncfusion/ej2-angular-emoji-picker --save
```

The command adds the Emoji Picker and its dependent EJ2 packages to `package.json`.

## Add the CSS reference

This guide uses the Tailwind 3 theme. Install the theme package:

```bash
npm install @syncfusion/ej2-tailwind3-theme --save
```

Add the following CSS reference to `src/styles.css`. This is the global stylesheet registered under `styles` in `angular.json`:

```css
@import "../node_modules/@syncfusion/ej2-tailwind3-theme/styles/emoji-picker/index.css";
```

Other theme packages are available. For details, see the [Syncfusion themes documentation](https://ej2.syncfusion.com/angular/documentation/appearance/overview).

## Add the Emoji Picker component

Import `EmojiPickerModule` into the root component, and add the `ejs-emojipicker` element to its template. The component renders the Emoji Picker button.

```ts
import { Component } from '@angular/core';
import { EmojiPickerModule } from '@syncfusion/ej2-angular-emoji-picker';

@Component({
    imports: [
        EmojiPickerModule
    ],
    standalone: true,
    selector: 'app-root',
    template: `<!-- To render the Emoji Picker button. -->
    <ejs-emojipicker></ejs-emojipicker>`
})

export class AppComponent { }
```

The Emoji Picker uses the built-in emoji set when the `items` property is not set. To use your own items, see [Emoji Items and Categories](emoji-items.md).

The Angular CLI starts the root component with `src/main.ts`:

```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { AppComponent } from './app.component';

bootstrapApplication(AppComponent).catch((err) => console.error(err));
```

Samples in the other reference files show only the component and any extra CSS. They assume the same `main.ts` and the theme import from this section.

## Run the application

From the project root, run:

```bash
ng serve
```

When the build succeeds, open the local URL that the CLI reports in a browser. Stop the server with `Ctrl+C`.
