# Chain of Thoughts in Angular AI AssistView Component

Reasoning models think through a question before they answer. The AI AssistView can show a summary of that reasoning above the answer, so users can follow how the answer was reached.

---

## Table of Contents
- [Showing Reasoning](#showing-reasoning)
- [Providing Reasoning](#providing-reasoning)
- [Reasoning Effort](#reasoning-effort)
- [Showing Tool Calls](#showing-tool-calls)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Best Practices](#best-practices)
- [Related Topics](#related-topics)

---

## Showing Reasoning

### showReasoning

Specifies whether the model's reasoning summary is shown above the answer.

| Property | Type | Default | Description |
|---|---|---|---|
| `showReasoning` | `boolean` | `true` | Shows the reasoning summary above each answer that has one. |

```typescript
import { Component } from '@angular/core';
import { AIAssistViewModule } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-aiassistview id="aiAssistView" [showReasoning]="true"></ejs-aiassistview>`
})
export class AppComponent {}
```

---

## Providing Reasoning

Each response can carry its reasoning in the `reasoning` field, which holds the reasoning summary as Markdown. Your application supplies it, usually in the `details` argument of `addPromptResponse`.

| Field | Type | Description |
|---|---|---|
| `reasoning` | `string` | The reasoning summary, as Markdown. Shown above the answer. |
| `reasoningDuration` | `number` | How long the model reasoned, in milliseconds. In the `details` argument of `addPromptResponse` this field is named `reasoningDurationMs`. |

When the duration is not set, the reasoning reads "Thought".

```typescript
this.aiAssistView.addPromptResponse('The answer is 42.', true, {
    reasoning: 'Compared the two options and checked the totals.',
    reasoningDurationMs: 3200
});
```

The `reasoning` and `reasoningDuration` fields are also stored on each prompt of the `prompts` collection.

---

## Reasoning Effort

### reasoningEffort

Sets how much effort reasoning models spend before they answer.

| Property | Type | Default | Description |
|---|---|---|---|
| `reasoningEffort` | `string` | `null` | The effort level of reasoning models: `minimal`, `low`, `medium` or `high`. Same as the OpenAI provider option `reasoningEffort`, which it overrides when set. Null uses the provider option. |

```html
<ejs-aiassistview id="aiAssistView" reasoningEffort="low"></ejs-aiassistview>
```

---

## Showing Tool Calls

Tool calls, such as web search or function calls, are shown as cards in the response when the `showToolCalls` property is `true`.

| Property | Type | Default | Description |
|---|---|---|---|
| `showToolCalls` | `boolean` | `true` | Shows the tool calls of each response. |

Set `showReasoning` and `showToolCalls` together to show both the reasoning and the tool calls of a response. See [Tool Activity Display](tool-activity-display.md) for how tool calls are shown.

---

## Default Behaviour

- `showReasoning` and `showToolCalls` are `true`, so the reasoning summary and tool calls are shown when the response has them.
- `reasoning` and `reasoningEffort` are `null`. Nothing is shown for reasoning until your application provides it.
- Without a `reasoningDuration`, the reasoning label reads "Thought".

---

## Edge Cases

- **No reasoning in a response**: when `reasoning` is empty, no reasoning block is shown, even with `showReasoning` set to `true`.
- **Duration without reasoning**: a duration with no reasoning text shows nothing.

---

## Best Practices

- Keep the reasoning summary short. It is shown above every answer.
- Report `reasoningDurationMs` with the reasoning, so the label shows the real time.
- Set `showReasoning` to `false` when the reasoning is internal and should not reach the end user.

---

## Related Topics

- [Assist View](assist-view-basics.md) describes the other response settings.
- [Agent, Plan, and Ask Modes](agent-plan-ask-modes.md) describes the modes that change how the model answers.
- [Telemetry](telemetry.md) describes the duration and token usage shown under each response.
