# Generative UI in Angular AI AssistView Component

The **Generative UI** capability lets the model show interactive cards, forms and buttons inside a response. The AI AssistView enables it with the [generativeUi](#generativeui) property. The model then calls the built-in `show_ui` function, and the component renders the card, form or buttons in the response. A form waits for the user's answer, and the answer is returned to the model.

> **Source conflict:** the Angular User Guide describes the response as JSON `blocks` with a `blockType` of `text` or `tool`, sent through `addPromptResponse`. The current source does not read that format. `addPromptResponse` takes a string or a `{ response }` object and writes it as Markdown. The source reads the `generativeUi` setting and the `show_ui` call described in this file. The source also stores tool templates from `registerToolUI` but never reads them, so they do not render. Do not generate `blockType` JSON for the component.

---

## Table of Contents
- [Enabling Generative UI](#enabling-generative-ui)
- [The show_ui Function](#the-show_ui-function)
- [Forms and User Answers](#forms-and-user-answers)
- [Rendering Catalogs with the Primitive](#rendering-catalogs-with-the-primitive)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)
- [See Also](#see-also)

---

## Enabling Generative UI

### generativeUi

Specifies whether the model can show cards, forms and buttons (built-in `show_ui` function).

| Property | Type | Default | Description |
|---|---|---|---|
| `generativeUi` | `boolean` | `null` | Enables the `show_ui` function. Null uses the provider's `generativeUi` option. When set, it overrides that option. |

```typescript
import { Component } from '@angular/core';
import { AIAssistViewModule } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-aiassistview id="aiAssistView" [generativeUi]="true" [promptSuggestions]="promptSuggestions"></ejs-aiassistview>`
})
export class AppComponent {
    public promptSuggestions: string[] = [
        'Show a card with the weather in London',
        'Ask me for my shipping details in a form'
    ];
}
```

---

## The show_ui Function

When `generativeUi` is enabled, the model can call `show_ui` with these arguments. The component builds the spec from them and renders it in the response.

| Argument | Type | Description |
|---|---|---|
| `type` | `'card' \| 'form' \| 'buttons'` | The kind of UI. Any other value is shown as `card`. |
| `title` | `string` | Heading of the card or form. |
| `subtitle` | `string` | Text under the heading. |
| `body` | `string` | Body text. |
| `image_url` | `string` | Image shown on the card. |
| `facts` | `{ label, value }[]` | Label and value pairs shown on the card. |
| `fields` | `{ id, label, type, required, placeholder, options }[]` | Input fields. Each field needs an `id`. A field without a `type` is a `text` field. |
| `actions` | `{ id, label, url }[]` | Buttons. Each action needs an `id`. `url` is optional. |
| `wait_for_answer` | `boolean` | Whether the call waits for the user's answer. Default: `true` for `form`, `false` otherwise. |

The `show_ui` call is not a component API. Your application does not call it. It is a function the model can use while `generativeUi` is enabled.

---

## Forms and User Answers

A `form` waits for the user. When the user submits, the answer returns to the model as `{ action, values }`, with `values` keyed by field `id`. If the user skips it, the answer is `{ skipped: true }`.

A `card` or `buttons` call does not wait by default. It returns `{ shown: true }`, and a button the user chooses later arrives as the user's next message.

Set `wait_for_answer` to change this for a single call.

---

## Rendering Catalogs with the Primitive

The `generativeUi` property controls the built-in `show_ui` function. To render a `UiSpec` yourself, for example one from your own catalog, use the standalone [Generative UI Renderer](primitives/generative-ui-renderer.md) primitive. It is separate from the AI AssistView property.

---

## Default Behaviour

- `generativeUi` is `null`, so the provider option decides. With no provider option, the `show_ui` function is not offered to the model.
- `show_ui` with no valid `type` is rendered as a `card`.
- Fields with no `id` and actions with no `id` are dropped from the spec.

---

## Edge Cases

- **Tool templates from `registerToolUI`**: the source stores each template by its lowercased `toolName`, but no code reads the stored templates. A registered template does not change what the component renders in this version. Do not rely on `registerToolUI` for rendering.
- **Provider option**: a `generativeUi` value on the AI AssistView overrides the provider option only when it is set (not `null`).

---

## Best Practices

- Set `generativeUi` on the AI AssistView only when the model should show UI. Keep the rest of the prompts as plain text.
- Give each form field a stable `id`, because the answer is keyed by `id`.
- Use `form` for input the model needs and `card` for information. Use `buttons` for choices that are not input.
- Validate the `values` of a form answer before you act on it.

---

## Troubleshooting

### Issue: The model does not show a card or form

**Solution:** Check that `generativeUi` is `true` on the AI AssistView, or that the provider option is set, and that your prompt asks for a visual answer.

### Issue: A registered tool template does not appear

**Solution:** `registerToolUI` does not render in this version of the source. Use `generativeUi` for model-driven cards and forms, or the Generative UI Renderer primitive for your own specs.

---

## See Also

- [Generative UI Renderer](primitives/generative-ui-renderer.md) renders a catalog of UI specs.
- [Human-in-the-Loop Approval](human-in-the-loop-approval.md) describes approvals that pause a run.
- [Tool Activity Display](tool-activity-display.md) describes how tool calls are shown.
