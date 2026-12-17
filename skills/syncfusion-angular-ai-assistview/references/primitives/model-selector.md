# Model Selector Primitive in Angular AI AssistView

## Table of Contents
- [Overview](#overview)
- [Import](#import)
- [Properties](#properties)
- [Model, Provider and Profile Fields](#model-provider-and-profile-fields)
- [Events](#events)
- [Methods](#methods)
- [Templates](#templates)
- [Angular Usage](#angular-usage)
- [Default Behaviour](#default-behaviour)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Source Notes](#source-notes)

---

## Overview

The **Model Selector** is a standalone primitive (`ModelSelectorPrimitive`) that lets the user choose a model, and the thinking level of that model, from a list grouped by provider. It can also offer saved **profiles**, each a combination of a model and a thinking level. It is the building block behind the model picker of AI AssistView.

Use it when you need a model picker outside the AI AssistView prompt input, for example in your own composer. The primitive is not an Angular component tag. Create it with `new ModelSelectorPrimitive(options)` and then `appendTo(element)`, or pass the element as the second constructor argument, and call `destroy()` in `ngOnDestroy`.

**Related:** [Assist View Basics](../assist-view-basics.md) for the component this primitive sits beside, and [Agent Selector](agent-selector.md) for choosing the agent that handles a task.

---

## Import

```typescript
import { ModelSelectorPrimitive } from '@syncfusion/ej2-angular-interactive-chat';
```

The class is exported from the primitives barrel (`src/primitives/index.ts`, which re-exports `./model-selector/index`). The Angular UG snippet imports it from `@syncfusion/ej2-angular-interactive-chat`. See [Source Notes](#source-notes).

---

## Properties

Defaults come from the `@Property` declarations in `model-selector.ts`.

### Models, providers and profiles

| Property | Type | Default | Description |
|---|---|---|---|
| `models` | `ModelOption[]` | `[]` | Models offered in the selector. |
| `providers` | `ModelProvider[]` | `[]` | Providers that group the models. |
| `profiles` | `ModelProfile[]` | `[]` | Saved combinations of a model and a thinking level. |
| `value` | `string` | `''` | Id of the selected model. Persisted state. |
| `thinking` | `string` | `''` | Selected thinking level. |
| `profile` | `string` | `''` | Id of the selected profile. Empty when none is selected. |
| `restrictedModels` | `'Disable' \| 'Hide'` | `'Disable'` | `Disable` shows locked models dimmed with their reason. `Hide` does not show them. |

Note that `thinkingLevels` and `capabilities` are **not** top-level properties. They are set on each `ModelOption` (see below).

### Search, grouping and display

| Property | Type | Default | Description |
|---|---|---|---|
| `searchable` | `boolean` | `false` | Shows a search box for the list. |
| `groupByProvider` | `boolean` | `false` | Groups models under their provider. |
| `showProviderFilter` | `boolean` | `false` | Shows a provider filter. |
| `showDescription` | `boolean` | `true` | Shows each model's description. |
| `showMeta` | `boolean` | `true` | Shows the model's `meta` line. |
| `showCapabilities` | `boolean` | `true` | Shows capabilities. |
| `showThinking` | `boolean` | `true` | Shows the thinking level in the list. |
| `showThinkingOnTrigger` | `boolean` | `true` | Shows the thinking level on the trigger. |
| `placeholder` | `string` | `''` | Placeholder text for the trigger or search box. |
| `disabled` | `boolean` | `false` | Disables the primitive. |

### Popup and icons

| Property | Type | Default | Description |
|---|---|---|---|
| `popupMode` | `'Auto' \| 'Popover' \| 'Sheet'` | `'Auto'` | Shape of the floating list. |
| `popupContainer` | `string \| HTMLElement` | `null` | Container the popup is attached to. |
| `popupWidth` | `string` | `''` | Width of the popup. |
| `capabilityIconCss` | `{ [capability: string]: string }` | `null` | Icon CSS class for each capability name. |
| `checkIconCss` | `string` | `''` | Icon CSS class for the selected mark. |
| `lockIconCss` | `string` | `''` | Icon CSS class for locked models. |

---

## Model, Provider and Profile Fields

### ModelOption (`models`)

| Field | Type | Default | Description |
|---|---|---|---|
| `id` | `string` | `''` | Unique id. `value` and `change` use it. |
| `name` | `string` | `''` | Display name. |
| `provider` | `string` | `''` | Id of the provider. |
| `iconCss` / `iconUrl` | `string` | `''` | Icon for the model. |
| `description` | `string` | `''` | Description shown when `showDescription` is `true`. |
| `info` | `string` | `''` | Short information line. |
| `contextWindow` | `string` | `''` | Context window text. |
| `price` | `string` | `''` | Price text. |
| `meta` | `string` | `''` | Meta line shown when `showMeta` is `true`. |
| `capabilities` | `(string \| { name: string; iconCss?: string })[]` | `[]` | Capabilities of the model. |
| `thinkingLevels` | `string[]` | `[]` | Thinking levels this model supports. Empty means no levels. |
| `defaultThinking` | `string` | `''` | Level used when no other level applies. |
| `lockedReason` | `string` | `''` | Reason shown when the model is locked. |
| `hidden` | `boolean` | `false` | Hides the model from the list. |
| `keywords` | `string[]` | `[]` | Extra words matched by search. |

### ModelProvider (`providers`)

| Field | Type | Default | Description |
|---|---|---|---|
| `id` | `string` | `''` | Provider id, matched by `ModelOption.provider`. |
| `name` | `string` | `''` | Display name of the provider. |
| `iconCss` / `iconUrl` | `string` | `''` | Icon for the provider. |

### ModelProfile (`profiles`)

| Field | Type | Default | Description |
|---|---|---|---|
| `id` | `string` | `''` | Unique id, used by `profile`. |
| `name` | `string` | `''` | Display name. |
| `description` | `string` | `''` | Description. When empty, the primitive builds "{model name} · {thinking}". |
| `iconCss` | `string` | `''` | Icon CSS class. |
| `model` | `string` | `''` | Id of the model the profile uses. |
| `thinking` | `string` | `''` | Thinking level the profile selects. |

---

## Events

| Event | Args | Fires when |
|---|---|---|
| `change` | `ModelChangeEventArgs` | The selected model is about to change. Set `cancel` to keep it. |
| `thinkingChange` | `ModelThinkingEventArgs` | The thinking level is about to change. Set `cancel` to keep it. |
| `lockedSelect` | `ModelLockedEventArgs` | The user selects a locked model, or a profile whose model is locked. |
| `beforeOpen` | `ModelBeforeOpenEventArgs` | The list is about to open. Set `cancel` to keep it closed. |
| `opened` | `Object` | The list has opened. |
| `closed` | `Object` | The list has closed. |
| `created` | `Object` | The primitive has been rendered. |

### Event arguments

```typescript
interface ModelChangeEventArgs {
    previousModel: string;
    model: string;
    previousThinking: string;
    thinking: string;
    profile: string;
    isInteracted: boolean;  // true when the user made the change
    cancel: boolean;
}

interface ModelThinkingEventArgs {
    model: string;
    previousThinking: string;
    thinking: string;
    cancel: boolean;
}

interface ModelLockedEventArgs {
    model: string;
    reason: string;
}

interface ModelBeforeOpenEventArgs {
    cancel: boolean;
    model?: ModelOption;      // optional in source; the model being opened
    profile?: ModelProfile;   // optional in source; the profile being opened
}
```

---

## Methods

| Method | Signature | Description |
|---|---|---|
| `open()` | `open(): void` | Opens the list. Raises `beforeOpen` first. Does nothing when `disabled`, when already open, or when there is no trigger. |
| `close()` | `close(): void` | Closes the list. |
| `getSelectedModel()` | `getSelectedModel(): ModelOption` | Returns the model whose `id` equals `value`. |
| `destroy()` | `destroy(): void` | Removes the primitive and its event handlers. |

---

## Templates

| Template | Type | Purpose |
|---|---|---|
| `triggerTemplate` | `string \| Function` | Custom content of the trigger. |
| `itemTemplate` | `string \| Function` | Custom content of each model row. |
| `profileTemplate` | `string \| Function` | Custom content of each profile row. |
| `emptyTemplate` | `string \| Function` | Content shown when no model matches. |

The template arguments are defined by the render code of the primitive. Check the source before relying on them.

---

## Angular Usage

The example places the picker in a simple composer. The selected model is stored in the component, and the primitive is destroyed in `ngOnDestroy`.

```typescript
import { Component, AfterViewInit, OnDestroy, ViewChild, ElementRef } from '@angular/core';
import { ModelSelectorPrimitive, ModelChangeEventArgs } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
  standalone: true,
  selector: 'app-root',
  template: `<div class="primitive-model-selector">
    <section class="demo-section">
      <div class="demo-composer">
        <textarea #prompt rows="3" placeholder="Ask anything" aria-label="Message"></textarea>
        <div class="demo-composer-footer">
          <div #selectorHost></div>
          <button type="button" class="e-btn" (click)="onSend()">Send</button>
        </div>
      </div>
    </section>
  </div>`,
})
export class AppComponent implements AfterViewInit, OnDestroy {
  @ViewChild('selectorHost', { static: true }) public selectorHost!: ElementRef<HTMLElement>;
  @ViewChild('prompt', { static: true }) public prompt!: ElementRef<HTMLTextAreaElement>;
  private selector: ModelSelectorPrimitive;
  public selectedModel: string = 'claude-sonnet';

  public ngAfterViewInit(): void {
    this.selector = new ModelSelectorPrimitive({
      models: [
        { id: 'claude-opus', name: 'Claude Opus', provider: 'anthropic', info: 'Most capable for complex work',
          thinkingLevels: ['Low', 'Med', 'High'], defaultThinking: 'Med' },
        { id: 'claude-sonnet', name: 'Claude Sonnet', provider: 'anthropic', info: 'Balanced quality and speed',
          thinkingLevels: ['Low', 'High'] },
        { id: 'claude-haiku', name: 'Claude Haiku', provider: 'anthropic', info: 'Fastest for everyday tasks' }
      ],
      providers: [{ id: 'anthropic', name: 'Anthropic' }],
      value: this.selectedModel,
      thinking: 'High',
      change: (args: ModelChangeEventArgs) => {
        this.selectedModel = args.model;
      }
    });
    this.selector.appendTo(this.selectorHost.nativeElement);
  }

  public onSend(): void {
    // Send this.prompt.nativeElement.value with this.selectedModel, then clear the input.
    this.prompt.nativeElement.value = '';
  }

  public ngOnDestroy(): void {
    this.selector.destroy();
  }
}
```

---

## Default Behaviour

- With no `value`, no model is selected. `getSelectedModel()` returns `null`.
- `restrictedModels` is `Disable`, so locked models are shown dimmed. Selecting one raises `lockedSelect` and does not change `value`.
- When the thinking level is resolved for a model, the order is: the current level if the model supports it, then the last level the user chose if the model supports it, then the model's `defaultThinking`, then the model's last listed level. A model with no `thinkingLevels` has an empty thinking level.
- `value`, `thinking` and `profile` are persisted.
- `showDescription`, `showMeta`, `showCapabilities` and `showThinking` are `true`.

---

## Edge Cases and Restrictions

- **Thinking levels are per model.** The resolution order above applies whenever a model is resolved. Do not assume that a level you set is kept when the model has no such level.
- **Locked models:** a model is locked when its `lockedReason` is non-empty. `Disable` shows it dimmed; `Hide` removes it from the list.
- **Cancellation:** setting `cancel = true` in `change`, `thinkingChange` or `beforeOpen` keeps the previous state. The primitive does not change any property for you.
- **After destroy:** do not call methods on a destroyed instance.

---

## Best Practices

- Keep `models` and `providers` in application state and update them when the set of available models changes.
- Store the model from `change` in your own state, then set `value` to match. Do the same for `thinking`.
- Put `thinkingLevels` and `defaultThinking` on every model that supports levels, so the resolution is predictable.
- Use `profiles` for a few common model and thinking combinations rather than a long list of levels.
- Use `Hide` for models the current user must not see, and `Disable` with `lockedReason` when the user should see why a model is locked.
- Call `destroy()` in `ngOnDestroy` to remove event handlers.

---

## Source Notes

Documented from the UG page `ai-assistview/primitives/model-selector.md` and checked against `src/primitives/model-selector/model-selector.ts` and `core.ts`. All properties, events, methods and event args listed above exist in source. Differences:

- The UG lists `thinkingLevels` and `capabilities` as top-level properties of the Model Selector. In source they exist only on `ModelOption`. There is no top-level `thinkingLevels` or `capabilities` property.
- The UG table omits `thinking`, `profile`, `restrictedModels`, the `show*` toggles, `searchable`, `groupByProvider`, `showProviderFilter`, `placeholder`, `disabled`, the popup and icon properties, and the four templates. They exist in source and are listed here.
- The UG `ModelOption` field list omits `info`, `meta`, `iconCss`, `iconUrl` and `provider`. Source has them. The snippet uses `info`, which matches source.
- The UG `ModelBeforeOpenEventArgs` is not described. Source has `model` and `profile` as optional fields.
- The Angular UG snippet imports from `@syncfusion/ej2-angular-interactive-chat`. The source exports the class from `@syncfusion/ej2-interactive-chat`. The Angular import has not been confirmed in source.
