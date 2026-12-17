# Math Equations in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Math Syntax in Responses](#math-syntax-in-responses)
- [Rendering Behaviour](#rendering-behaviour)
- [Loading KaTeX](#loading-katex)
  - [libraryLoaders Property](#libraryloaders-property)
  - [Custom katex Loader](#custom-katex-loader)
- [Events](#events)
  - [assistEvent (renderError)](#assistevent-rendererror)
- [Methods](#methods)
- [Angular Example](#angular-example)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)

---

## Overview

AI responses often contain formulas. The AI AssistView renders LaTeX math in response text with **KaTeX**, so equations appear as formatted mathematics instead of raw markup.

Math rendering needs no component property to switch on. The AI AssistView finds the LaTeX delimiters in the response text and typesets them. The KaTeX library is a separate dependency: it is loaded lazily the first time a math node is shown, through the [libraryLoaders](#libraryloaders-property) property.

Math comes from the response text. The examples below supply that text with the `addPromptResponse` method.

---

## Math Syntax in Responses

The response text can use these delimiters. The rules are taken from the markdown parser in the component source.

| Form | Delimiters | Rendered as |
|---|---|---|
| Inline math | `$...$` | Inline element (`data-assist-math="inline"`) |
| Inline math (LaTeX form) | `\(...\)` | Inline element |
| Display math | `$$` on its own line(s), closed by `$$` | Block element (`data-assist-math="display"`) |
| Display math (LaTeX form) | `\[` on its own line(s), closed by `\]` | Block element |

Rules for `$...$` (currency-safe):

- The opening `$` must not follow a word character, a backslash or another `$`, and must be followed by a non-space character.
- The closing `$` must be on the same line, must not follow a space or backslash, and must not be followed by a word character.
- Text such as `costs $5 and $10` is therefore not treated as math.

Example response text:

```text
The quadratic formula gives the roots of $ax^2 + bx + c = 0$:

$$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$
```

---

## Rendering Behaviour

- The TeX source is passed to `katex.renderToString` with `displayMode` set for display math, `output: 'mathml'`, `throwOnError: false`, `strict: 'ignore'`, `trust: false`, `maxExpand: 1000` and `maxSize: 50`.
- The MathML output is sanitized against an allowlist of MathML tags and attributes before it is inserted. Other markup is removed.
- While a response is streaming, an unclosed display block shows a pending placeholder. The equation is typeset when the closing delimiter arrives.
- While KaTeX loads, the node shows a "Typesetting" placeholder.
- When KaTeX fails to load, the TeX stays readable as code and a note is shown: "Math couldn't be displayed, so it is shown as TeX." Display math shows the note under the block.
- When KaTeX throws for a particular expression, the TeX is shown as text in an error span.

---

## Loading KaTeX

### libraryLoaders Property

The [libraryLoaders](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#libraryloaders) property sets how the KaTeX and Mermaid libraries are loaded. It is type `Loaders`:

| Property | Type | Default | Description |
|---|---|---|---|
| `libraryLoaders` | `Loaders` | `null` | Loader functions for `katex` and `mermaid`. Each returns a `Promise` of the library. |
| `libraryLoaders.katex` | `() => Promise<KatexLike>` | not set | Supplies the KaTeX library. `KatexLike` needs `renderToString(tex, options)`. |
| `libraryLoaders.mermaid` | `() => Promise<MermaidLike>` | not set | Supplies the Mermaid library. See [Mermaid Diagrams](mermaid-diagrams.md). |

When a loader is not set, the component loads the library with AMD `require('katex')`. If the page already has a global `katex` object, that object is used instead. A change to `libraryLoaders` after the first render rebuilds the control.

The `Loaders`, `KatexLike` and `MermaidLike` types are exported from the component package's `ai-assistview` index.

### Custom katex Loader

Set the `katex` loader when your application bundles KaTeX itself. The example below uses a dynamic import; adapt it to your bundler.

```typescript
public libraryLoaders: Loaders = {
    katex: (): Promise<KatexLike> => import('katex').then((m: any): KatexLike => m.default ?? m)
};
```

---

## Events

### assistEvent (renderError)

The component reports a math library that could not be loaded through the generic [assistEvent](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#assistevent) event. The library is reported once. The event name is `renderError`:

| Field | Value for math |
|---|---|
| `args.eventName` | `'renderError'` |
| `args.payload.partType` | `'math'` |
| `args.payload.library` | `'katex'` |
| `args.payload.reason` | `'load'` |

```typescript
public onAssistEvent = (args: AssistEventArgs): void => {
    if (args.eventName === 'renderError' && args.payload?.['library'] === 'katex') {
        console.warn('KaTeX could not be loaded; math is shown as TeX.');
    }
};
```

No event is raised for an individual expression that KaTeX cannot parse. Those expressions are shown as TeX.

---

## Methods

Math has no dedicated method. A response that contains math is supplied with the existing `addPromptResponse(text, isCompleted)` method, or streamed from your service. Only the response text is needed.

---

## Angular Example

The example returns an inline formula and a display equation when a prompt is sent. It follows the UG sample for this feature.

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewComponent, AIAssistViewModule } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
        <ejs-aiassistview
            id="aiAssistView"
            #aiAssistViewComponent
            [promptSuggestions]="promptSuggestions"
            (promptRequest)="onPromptRequest()">
        </ejs-aiassistview>
    `
})
export class AppComponent {
    @ViewChild('aiAssistViewComponent')
    public aiAssistViewComponent!: AIAssistViewComponent;

    public promptSuggestions: string[] = ['Derive the quadratic formula'];

    public onPromptRequest = (): void => {
        setTimeout(() => {
            const response: string = 'The quadratic formula gives the roots of $ax^2 + bx + c = 0$:\n\n' +
                '$$x = \\frac{-b \\pm \\sqrt{b^2 - 4ac}}{2a}$$';
            this.aiAssistViewComponent.addPromptResponse(response, true);
        }, 1000);
    };
}
```

---

## Default Behaviour

- Math delimiters are recognized in every response with no setting.
- KaTeX is loaded on the first math node: AMD `require` first, or the global `katex` object when it is already on the page.
- Loading happens once. The library is then reused for later responses.
- Expressions are typeset in place; the surrounding text is unchanged.

---

## Edge Cases

- **Currency**: `$5` and `$10` in the same sentence are not math, because the closing `$` rule is not met.
- **Unclosed display block while streaming**: a pending placeholder is shown until the closing `$$` or `\]` arrives.
- **Invalid TeX**: the expression is shown as TeX text. The rest of the response is still rendered.
- **Math inside code**: delimiters inside a fenced code block are code text, not math.
- **KaTeX missing**: the TeX is shown with a note, and `assistEvent` reports `renderError` once.
- **Loader changed at runtime**: changing `libraryLoaders` rebuilds the control.

---

## Restrictions

- KaTeX is a separate library. It is not bundled with the component; the page must provide it through AMD `require`, a global `katex`, or the `katex` loader.
- Output is MathML. `trust` is off, so commands that KaTeX would run as HTML are not available.
- The math rules above are the only supported delimiters. Other LaTeX environments are handled by KaTeX, not by the component.
- Math is rendered from response text. The component has no property to render math typed by the user.

---

## Best Practices

- Load KaTeX with your application's bundle when the page should render math without an AMD loader. Use the `katex` loader in that case.
- Handle `renderError` in `assistEvent` so that users are told when math cannot be displayed.
- Ask the model to write `$...$` for inline and `$$...$$` for display math. Those forms are the documented ones.
- Keep the same delimiter style in the prompt suggestions and the system instructions of your model.
- Test a math response in streaming mode, because the display block is pending until it is closed.

---

## Related Topics

- [Mermaid Diagrams](mermaid-diagrams.md) renders diagrams with the same `libraryLoaders` property.
- [Generative UI](generative-ui.md) describes other content that a response can show.
- [Appearance Customization](appearance-customization.md) describes how responses are displayed.
