# Telemetry in Angular AI AssistView

## Table of Contents
- [Overview](#overview)
- [Getting Started](#getting-started)
- [Response Details](#response-details)
- [Reporting Usage and Timing](#reporting-usage-and-timing)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Best Practices](#best-practices)
- [Related Topics](#related-topics)

---

## Overview

AI AssistView shows **response metrics** under each response: the response duration and the token usage. The [showResponseMetrics](#showresponsemetrics) property controls whether these details are shown, and it is `true` by default. Set it to `false` to hide them.

The component does not measure the values itself. Your application reports them through the `details` argument of [addPromptResponse](methods-and-actions.md#response-metrics-with-addpromptresponse), and the component displays them.

> The earlier `telemetrySettings` option (`enable`, `metrics`, `beforeReport`) and its telemetry button and tooltip report are not part of the current Angular AI AssistView API. Do not use them. Use `showResponseMetrics` and the `usage` and `timing` fields described below.

---

## Getting Started

Keep `showResponseMetrics` set to `true` (the default) or set it explicitly, then report the values with each response.

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewComponent, AIAssistViewModule } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-aiassistview id="aiAssistView" #aiAssistViewComponent promptPlaceholder="Type a message..." [showResponseMetrics]="true" (promptRequest)="onPromptRequest()"></ejs-aiassistview>`
})

export class AppComponent {
    @ViewChild('aiAssistViewComponent')
    public aiAssistViewComponent!: AIAssistViewComponent;

    public onPromptRequest = () => {
        setTimeout(() => {
            let response = 'Response metrics show how long this answer took and how many tokens it used.';
            this.aiAssistViewComponent.addPromptResponse(response, true, {
                usage: { inputTokens: 120, cachedInputTokens: 0, outputTokens: 48, reasoningTokens: 0 },
                timing: { durationMs: 1250, ttftMs: 320, streamMs: 930 }
            });
        }, 1000);
    };
}
```

---

## Response Details

### showResponseMetrics

Specifies whether the response duration and token usage are shown under each response.

| Property | Type | Default | Description |
|---|---|---|---|
| `showResponseMetrics` | `boolean` | `true` | Shows the duration and token usage under each response. Set it to `false` to hide them. |

```html
<ejs-aiassistview id="aiAssistView" [showResponseMetrics]="false"></ejs-aiassistview>
```

---

## Reporting Usage and Timing

The values come from your application. Pass them in the `details` argument of the [addPromptResponse](methods-and-actions.md#response-metrics-with-addpromptresponse) method, in the `usage` and `timing` fields.

```typescript
addPromptResponse(response: string | Object, isFinalUpdate: boolean = true, details?: ResponseDetails): void
```

### usage fields

The `usage` field holds the token counts of the response:

| Field | Description |
|---|---|
| `inputTokens` | Input (prompt) tokens, including the cached ones. |
| `cachedInputTokens` | Part of `inputTokens` read from the provider's prompt cache. It is not added to `inputTokens`. |
| `outputTokens` | Tokens generated in the response. |
| `reasoningTokens` | Tokens used for reasoning by the model. |
| `toolCalls` | Number of tool calls made while generating the response. |
| `estimated` | `true` when the counts are estimates rather than values reported by the provider. |

### timing fields

The `timing` field holds the time of the response, in milliseconds:

| Field | Description |
|---|---|
| `durationMs` | Total time taken to generate the response. |
| `ttftMs` | Time to the first token. |
| `streamMs` | Time spent streaming the response. |
| `waitMs` | Time the response waited for the user, such as approvals, questions, plans, forms or actions. It is not included in the other values. |

---

## Default Behaviour

- `showResponseMetrics` is `true`, so the details are shown for every response that has `usage` or `timing` values.
- A response added without `details` shows no metrics. Nothing is calculated for it.

---

## Edge Cases

- **Missing values**: a field you do not pass is not shown. Pass `usage` only, and only the token counts appear.
- **Cached tokens**: `cachedInputTokens` is not added to `inputTokens`. Do not add the two when you compute a total.
- **Waiting time**: `waitMs` is not part of `durationMs`. Subtract it yourself if you need the generation time alone.
- **Stopped responses**: a late `addPromptResponse` call for a response the user stopped is ignored, so its details are not shown.

---

## Best Practices

- Report `usage` and `timing` for every response from your backend, so each response shows its metrics.
- Use the values your provider returns and set `estimated` to `true` only when the counts are estimates.
- Turn `showResponseMetrics` off in a product that should not show token counts to end users.
- To track budgets, use the usage values with the `budgetSettings` and `budgetExceeded` event in [Budgets and Usage](budgets-and-usage.md).

---

## Related Topics

- [Budgets and Usage](budgets-and-usage.md) describes the token limits and the usage shown for a conversation.
- [Chain of Thoughts](chain-of-thoughts.md) describes the reasoning details of a response.
