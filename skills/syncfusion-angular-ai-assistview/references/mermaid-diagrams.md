# Mermaid Diagrams in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Writing a Diagram in a Response](#writing-a-diagram-in-a-response)
- [Supported Diagram Types](#supported-diagram-types)
- [Diagram Cards](#diagram-cards)
- [Rendering Behaviour](#rendering-behaviour)
- [Loading Mermaid](#loading-mermaid)
  - [libraryLoaders Property](#libraryloaders-property)
  - [Custom mermaid Loader](#custom-mermaid-loader)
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

A response can explain a process, a system or a relationship as a diagram. When the response contains a fenced code block whose language is `mermaid`, the AI AssistView renders it as a **diagram card** instead of plain code. The card lets users view the diagram, see the Mermaid source, copy the source, or open the diagram in the canvas.

Diagram rendering needs no component property to switch it on. The Mermaid library is a separate dependency. It is loaded the first time a diagram is shown, through the [libraryLoaders](#libraryloaders-property) property. The component runs Mermaid with its `strict` security level.

---

## Writing a Diagram in a Response

A diagram is a fenced code block with `mermaid` as the language. The block holds Mermaid source. A `%%` comment line may appear before the diagram keyword.

```text
A CI/CD pipeline runs each stage in order:

```mermaid
flowchart LR
    A[Commit] --> B[Build]
    B --> C{Tests pass?}
    C -->|Yes| D[Deploy]
    C -->|No| E[Fix and retry]
```
```

---

## Supported Diagram Types

The component passes the block to the Mermaid library; it does not check the diagram keyword itself. The table lists the types documented for AI AssistView, with the keyword that starts each one.

| Diagram type | Source keyword |
|---|---|
| Flowchart | `flowchart` or `graph` |
| Sequence diagram | `sequenceDiagram` |
| Class diagram | `classDiagram` |
| State diagram | `stateDiagram-v2` |
| Entity-relationship diagram | `erDiagram` |
| XY chart | `xychart-beta` |
| Gantt chart | `gantt` |
| Pie chart | `pie` |
| User journey | `journey` |
| Mind map | `mindmap` |
| Timeline | `timeline` |
| Git graph | `gitGraph` |
| Quadrant chart | `quadrantChart` |
| Sankey diagram | `sankey-beta` |
| Block diagram | `block-beta` |

A block whose type the loaded Mermaid version cannot parse is shown as source (see [Rendering Behaviour](#rendering-behaviour)). Other types depend on the Mermaid version loaded.

---

## Diagram Cards

Each Mermaid block in a response becomes a card with these actions:

| Action | Tooltip / label | Description |
|---|---|---|
| Diagram | "Diagram" | Shows the rendered diagram. |
| Code | "Code" | Shows the Mermaid source. |
| Copy | "Copy diagram source" | Copies the Mermaid source. |
| Open in canvas | "Open diagram in canvas" | Opens the diagram in the canvas. |

Switching between Diagram and Code is kept for each diagram. The card also shows a "Writing diagram…" placeholder while a streamed block is open, and a "Drawing diagram…" placeholder while Mermaid renders it.

---

## Rendering Behaviour

- While a response streams, an unclosed `mermaid` block shows a pending placeholder. The diagram is drawn when the closing fence arrives.
- The first render runs Mermaid with `startOnLoad: false`, `securityLevel: 'strict'`, `theme: 'base'` and `htmlLabels: false`.
- Colours come from the AI AssistView theme. The component sets Mermaid theme variables from the control's CSS variables, so diagrams follow light and dark mode.
- When the theme changes, visible diagrams are re-rendered ("Updating colors…").
- When Mermaid reports a syntax error, the component runs a repair step on the source (it fixes common label problems such as brackets, braces, quotes and a leading slash) and renders the repaired source once. If the repaired source renders, the card shows the repaired diagram.
- When a diagram still cannot be rendered, the card shows the source.

---

## Loading Mermaid

### libraryLoaders Property

[libraryLoaders](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#libraryloaders) is shared with KaTeX. See [Math Equations](math-equations.md#libraryloaders-property) for the full `Loaders` type.

| Property | Type | Default | Description |
|---|---|---|---|
| `libraryLoaders` | `Loaders` | `null` | Loader functions for `katex` and `mermaid`. |
| `libraryLoaders.mermaid` | `() => Promise<MermaidLike>` | not set | Supplies the Mermaid library. `MermaidLike` needs `initialize(config)` and `render(id, source)` returning `Promise<{ svg }>`. |

When the `mermaid` loader is not set, the component loads Mermaid with AMD `require('mermaid')`, or uses the global `mermaid` object when it is already on the page.

### Custom mermaid Loader

```typescript
public libraryLoaders: Loaders = {
    mermaid: (): Promise<MermaidLike> => import('mermaid').then((m: any): MermaidLike => m.default ?? m)
};
```

---

## Events

### assistEvent (renderError)

A Mermaid library that cannot be loaded is reported once through [assistEvent](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#assistevent) with the event name `renderError`:

| Field | Value for diagrams |
|---|---|
| `args.eventName` | `'renderError'` |
| `args.payload.partType` | `'diagram'` |
| `args.payload.library` | `'mermaid'` |
| `args.payload.reason` | `'load'` |

When the library loads but a single diagram fails to parse, no event is raised. The card shows the source instead.

```typescript
public onAssistEvent = (args: AssistEventArgs): void => {
    if (args.eventName === 'renderError' && args.payload?.['library'] === 'mermaid') {
        console.warn('Mermaid could not be loaded; diagrams are shown as source.');
    }
};
```

---

## Methods

Diagrams have no dedicated method. A diagram is part of the response text, so it is supplied with `addPromptResponse(text, isCompleted)`, or streamed from your service.

---

## Angular Example

The example returns a flowchart when a prompt is sent. It follows the UG flowchart sample.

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

    public promptSuggestions: string[] = ['Draw a CI/CD pipeline as a flowchart'];

    public onPromptRequest = (): void => {
        setTimeout(() => {
            const response: string = 'A CI/CD pipeline runs each stage in order:\n\n```mermaid\n' +
                'flowchart LR\n    A[Commit] --> B[Build]\n    B --> C{Tests pass?}\n' +
                '    C -->|Yes| D[Deploy]\n    C -->|No| E[Fix and retry]\n```';
            this.aiAssistViewComponent.addPromptResponse(response, true);
        }, 1000);
    };
}
```

---

## Default Behaviour

- A `mermaid` fenced block is rendered as a diagram card with no setting.
- Mermaid is loaded on the first diagram: AMD `require` first, or the global `mermaid` object when present.
- Each library is loaded once and reused.
- Fenced blocks in other languages are not diagrams and are shown as code blocks.

---

## Edge Cases

- **Unclosed block while streaming**: a pending placeholder is shown until the closing fence arrives.
- **Syntax error in the model's output**: the repair step is applied once, then the source is shown if it still fails.
- **Mermaid not loaded**: the card shows the message "Diagrams couldn't be loaded, so this one is shown as code." and the source. `assistEvent` reports `renderError` once.
- **Theme change**: diagrams are re-rendered with the new colours.
- **Same diagram repeated**: rendered diagrams are cached by their source, so an identical block is not re-rendered.

---

## Restrictions

- Mermaid is a separate library. It is not bundled with the component.
- Diagrams run with Mermaid's `strict` security level. Click handlers and HTML labels are not used (`htmlLabels: false`).
- The component does not validate diagram keywords. Support for a diagram type depends on the Mermaid version loaded.
- Only fenced blocks with the language `mermaid` become diagram cards.

---

## Best Practices

- Ask the model to write a single diagram per block and to use the keywords in the table above.
- Keep node labels short and avoid brackets, quotes and braces inside them, which Mermaid rejects.
- Load a Mermaid version that supports the diagram types your model writes. Use the `mermaid` loader to pin the version.
- Handle `renderError` in `assistEvent` so users know when diagrams are shown as source.
- Test diagrams in streaming mode, because a block is pending until its closing fence arrives.

---

## Related Topics

- [Math Equations](math-equations.md) renders LaTeX with the same `libraryLoaders` property.
- [Generative UI](generative-ui.md) describes other content that a response can show.
- [Appearance Customization](appearance-customization.md) describes how responses are displayed.
