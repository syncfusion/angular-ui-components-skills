# Budgets and Usage in Angular AI AssistView

## Table of Contents
- [Overview](#overview)
- [Getting Started](#getting-started)
- [Budget Settings](#budget-settings)
- [Model Pricing](#model-pricing)
- [Budget Events](#budget-events)
- [Conversation Usage](#conversation-usage)
- [Response Metrics](#response-metrics)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [Related Topics](#related-topics)

---

## Overview

Budgets limit the tokens and cost that AI AssistView uses. There are two scopes:

- **Response** limits stop one response while it streams.
- **Conversation** limits block new prompts once the open conversation has used its allowance.

Users see a warning in the composer before a limit is reached. Usage shows the tokens and cost the open conversation has used so far.

Budgets are configured with the `budgetSettings` property. A limit of `0` is not enforced. Costs need the `pricing` of each model in the `models` property. Without pricing, cost limits never trigger.

---

## Getting Started

The following standalone component sets one response token limit, one conversation cost limit, and a pricing entry for the model. It listens for `budgetExceeded`. The provider reports token usage with `sink.usage()`, so the limit is checked on real counts.

```typescript
import { Component } from "@angular/core";
import { AIAssistViewModule, BudgetSettingsModel, CallbackTransport, ModelInfo, RunSink } from "@syncfusion/ej2-angular-interactive-chat";

@Component({
  imports: [AIAssistViewModule],
  standalone: true,
  selector: "app-root",
  template: `<ejs-aiassistview
    id="aiAssistView"
    [provider]="provider"
    [models]="models"
    [budgetSettings]="budgetSettings"
    (budgetExceeded)="onBudgetExceeded($event)"
  ></ejs-aiassistview>`,
})
export class AppComponent {
  public models: ModelInfo[] = [
    { id: "demo-model", name: "Demo model", pricing: { input: 2, output: 8 } },
  ];

  public budgetSettings: BudgetSettingsModel = {
    maxResponseTokens: 2000,
    maxConversationCost: 0.5,
    warnAt: 0.8,
    currency: "$",
  };

  public provider: CallbackTransport = new CallbackTransport((_request: unknown, sink: RunSink): void => {
    sink.text("Here is the answer to your question.");
    sink.usage({ inputTokens: 1200, cachedInputTokens: 0, outputTokens: 400, reasoningTokens: 0 });
    sink.finish("complete");
  });

  // Handler argument: the event payload is described in "Budget Events".
  public onBudgetExceeded = (args: { eventName?: string; payload?: { [key: string]: unknown } }): void => {
    console.log("Budget reached", args.payload);
  };
}
```

`BudgetSettingsModel` is the generated model type for `budgetSettings`. The handler's argument type is written out here because `AssistEventArgs` is not exported from the package index.

---

## Budget Settings

The `budgetSettings` property takes a `BudgetSettings` object. Its default is `{}`, so no limit is set.

| Property | Type | Default | Description |
|---|---|---|---|
| `maxResponseTokens` | `number` | `0` | Output tokens of one response, including reasoning tokens. The response stops when it reaches this value. |
| `maxResponseCost` | `number` | `0` | Cost of one response. The response stops when it reaches this value. Needs model pricing. |
| `maxConversationTokens` | `number` | `0` | Total tokens of the open conversation. Sending is blocked when it reaches this value. |
| `maxConversationCost` | `number` | `0` | Cost of the open conversation. Sending is blocked when it reaches this value. Needs model pricing. |
| `warnAt` | `number` | `0.8` | Share of a limit, from 0 to 1, at which a warning is shown. |
| `currency` | `string` | `'$'` | Currency symbol shown with costs. |

Notes on the settings:

- `maxResponseTokens` counts output tokens and reasoning tokens. Input tokens are not counted in it.
- `maxConversationTokens` counts input and output tokens across all responses of the conversation.
- `warnAt` and `currency` have no effect on their own. A limit must be set for them to apply.
- Changing `budgetSettings` at runtime updates the running configuration, so later checks use the new limits.

---

## Model Pricing

Cost is calculated from the `pricing` of each model. Set it in the `models` property:

| Field | Type | Description |
|---|---|---|
| `pricing.input` | `number` | Price per million input tokens. |
| `pricing.output` | `number` | Price per million output tokens. Reasoning tokens are charged at this rate. |
| `pricing.cachedInput` | `number` (optional) | Price per million cached input tokens. When it is not set, cached input is charged at `input`. |

Each response is priced with the model it was generated with. The conversation cost adds the costs of its responses. If any response's model has no `pricing`, the conversation cost is unknown, and cost limits do not trigger.

---

## Budget Events

### budgetExceeded

The `budgetExceeded` event fires when a token or cost limit is reached. The event is an `EmitType` of an event-args object. Its `payload` has these fields:

| Field | Type | Description |
|---|---|---|
| `scope` | `'response' \| 'conversation'` | Which limit was reached. |
| `kind` | `'tokens' \| 'cost'` | Which measure was reached. |
| `used` | `number` | The amount used when the limit was reached. |
| `limit` | `number` | The configured limit. |
| `messageId` | `string` | The response that was stopped. Only present when `scope` is `response`. |

The event fires in two cases:

- A response reaches a response limit. The response stops, and the event fires with `scope` set to `response`.
- A new prompt is sent while the conversation is at a conversation limit. The prompt is blocked, and the event fires with `scope` set to `conversation`.

### Warnings

When a limit reaches `warnAt`, the composer shows a warning banner. The runtime also raises a `budgetWarning` internally, but no public event is declared for it. To react to warnings, read the usage with [getConversationUsage](#conversation-usage) instead.

---

## Conversation Usage

The `getConversationUsage()` method returns the totals of the open conversation. It takes no arguments and returns a `ConversationUsage` object:

| Field | Type | Description |
|---|---|---|
| `inputTokens` | `number` | Input tokens of all responses. |
| `outputTokens` | `number` | Output tokens of all responses, including reasoning tokens. |
| `totalTokens` | `number` | `inputTokens` plus `outputTokens`. |
| `cost` | `number \| null` | Total cost, or `null` when a model of the conversation has no pricing. |
| `responses` | `number` | Number of assistant responses that reported usage. |

```typescript
import { Component, ViewChild } from "@angular/core";
import { AIAssistViewModule, AIAssistViewComponent } from "@syncfusion/ej2-angular-interactive-chat";

@Component({
  imports: [AIAssistViewModule],
  standalone: true,
  selector: "app-root",
  template: `<ejs-aiassistview #aiAssistView id="aiAssistView"></ejs-aiassistview>
    <button type="button" (click)="showUsage()">Usage</button>`,
})
export class AppComponent {
  @ViewChild("aiAssistView") public aiAssistView!: AIAssistViewComponent;

  public showUsage(): void {
    const usage = this.aiAssistView.getConversationUsage();
    console.log(usage.totalTokens, usage.cost, usage.responses);
  }
}
```

The context usage popover also shows the conversation tokens, the conversation cost and the response limit. The token row appears when a conversation token limit or a response limit is set. The cost row appears when a cost is known and is not zero, or when a cost limit is set.

The methods of AI AssistView are listed in [Methods and Actions](methods-and-actions.md).

---

## Response Metrics

The `showResponseMetrics` property controls whether each response shows its duration and token usage. It is `true` by default.

The values are reported by your application through the `details` argument of `addPromptResponse`, in its `usage` and `timing` fields. See [Telemetry](telemetry.md) for the response metrics.

```html
<ejs-aiassistview id="aiAssistView" [showResponseMetrics]="false"></ejs-aiassistview>
```

---

## Default Behaviour

- `budgetSettings` is `{}`, so no limit is enforced.
- Usage is counted from the usage the provider reports. When the provider reports none, the output of a streaming response is estimated from its text.
- Response limits are checked while the response streams: at most every 250 ms, and immediately when usage is reported.
- A response that reaches its limit stops, and the message shows "Stopped: this response reached its limit of N tokens." (or the cost limit, with the currency).
- A conversation that reaches a limit shows the banner "This conversation reached its {limit} limit. Start a new chat to continue." and a toast when the user tries to send.
- `showResponseMetrics` is `true`.

---

## Edge Cases

- **Cost limit with no pricing.** A cost limit is ignored for a model without `pricing`. The conversation cost is then `null`.
- **Mixed models.** Each response is priced with its own model. A conversation with one priced and one unpriced model has a `null` cost.
- **Continued responses.** A response that was continued counts the usage of the first run.
- **Limit reached during streaming.** The response stops at the limit, and the stored message keeps the limit that stopped it.
- **Warning level.** Each level is raised once per response, and once per conversation thread. It is raised again only when the level changes.

---

## Restrictions

- Input tokens are not limited per response. Only output tokens are limited with `maxResponseTokens`.
- A conversation limit blocks new prompts. It does not remove messages already in the conversation.
- `budgetWarning` is not a public event. Only `budgetExceeded` can be subscribed to.
- Pricing is not fetched from the provider. Keep `pricing` in step with your provider's price list.

---

## Best Practices

- Set `pricing` for every model that you set limits for, otherwise cost limits do nothing.
- Report usage from the provider with `sink.usage()`. Estimated usage is less accurate than reported usage.
- Use `budgetExceeded` to start a new conversation or to show a message in your own UI. Use `getConversationUsage()` to show totals before the limit is reached.
- Set `warnAt` to give users time to finish a conversation, for example `0.9` for a late warning.
- Use `maxConversationCost` or `maxConversationTokens` for spend control across a conversation, and `maxResponseTokens` to stop runaway responses.

---

## Related Topics

- [Telemetry](telemetry.md) describes the telemetry settings and the per-response report.
- [Methods and Actions](methods-and-actions.md) lists the methods of AI AssistView, including how to add prompt responses with usage data.
- [Conversation History and Split View](conversation-history.md) describes the conversations whose usage is counted.
