# Answer Feedback in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Enabling Feedback](#enabling-feedback)
- [Rating a Response](#rating-a-response)
- [Feedback Data on a Prompt](#feedback-data-on-a-prompt)
- [Reporting Ratings](#reporting-ratings)
- [Restoring Earlier Ratings](#restoring-earlier-ratings)
- [Properties](#properties)
- [Events](#events)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [Related Topics](#related-topics)

---

## Overview

Answer feedback lets users rate each AI response as helpful or unhelpful. A negative rating can include reasons and a comment, so you learn what went wrong.

The rating actions sit in the response toolbar. The toolbar itself is described in [Toolbar Items](toolbar-items.md). This reference covers the rating data, the `responseFeedback` event and how to store and restore ratings.

Source of truth: UG page `ai-assistview/toolbar-items.md`, section on response feedback. Checked against `ai-assistview.ts`, `core/runtime.ts`, `core/thread.ts` and `core/transport.ts`.

## Enabling Feedback

`enableFeedback` shows or hides the rating actions. Default is `true`. Set it to `false` to hide them.

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewModule, AIAssistViewComponent, PromptRequestEventArgs, AssistEventArgs } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        #feedbackAIAssistView
        id="aiAssistView"
        [enableFeedback]="true"
        (promptRequest)="onPromptRequest($event)"
        (responseFeedback)="onResponseFeedback($event)">
    </ejs-aiassistview>
    <p>{{ lastRating }}</p>`
})
export class AppComponent {
    @ViewChild('feedbackAIAssistView')
    public feedbackAIAssistView!: AIAssistViewComponent;

    public lastRating: string = 'No rating yet.';

    public onPromptRequest(args: PromptRequestEventArgs): void {
        setTimeout(() => {
            this.feedbackAIAssistView.addPromptResponse('Rate this response with the like or dislike actions.', true);
        }, 1000);
    }

    public onResponseFeedback(args: AssistEventArgs): void {
        const feedback: any = args.payload;
        if (feedback.value === 'positive') {
            this.lastRating = 'Rated helpful.';
        } else if (feedback.value === 'negative') {
            this.lastRating = 'Rated unhelpful. Reasons: ' + feedback.reasonLabels.join(', ') + '. Comment: ' + feedback.comment;
        } else {
            this.lastRating = 'Rating cleared.';
        }
    }
}
```

## Rating a Response

A user rates an assistant response with the like or dislike action.

- **Helpful:** a positive rating.
- **Unhelpful:** a negative rating. Reasons and a comment belong to this kind of rating. The UG says the user can pick reasons and add a comment.
- **Cleared:** the user removes the rating. The rating is reported with the value `null`, so your back end can remove it too.

The reason ids are fixed:

| Id | Meaning in the UI |
|---|---|
| `notFactual` | Not factually correct. |
| `didntFollow` | Did not follow instructions. |
| `wrongTool` | Used the wrong tool. |
| `tooLong` | Too long. |
| `formatting` | Formatting problem. |

The UI shows localised labels for these reasons. The event reports both the ids and the labels.

## Feedback Data on a Prompt

Each `Prompt` in the `prompts` collection stores its rating in three fields:

| Field | Type | Default | Description |
|---|---|---|---|
| `isResponseHelpful` | `boolean` | `null` | `true` for helpful, `false` for unhelpful, `null` when not rated. |
| `feedbackReasons` | `string[]` | `null` | Reason ids of an unhelpful rating (see the table above). |
| `feedbackComment` | `string` | `null` | Free text the user added to an unhelpful rating. |

These fields are updated when the user rates a response, and they can be read from `prompts`.

## Reporting Ratings

The `responseFeedback` event fires for every new rating and for a cleared rating. Its arguments are `AssistEventArgs`. The rating is in `args.payload`:

| Payload field | Type | Description |
|---|---|---|
| `messageId` | `string` | Id of the rated assistant message. |
| `threadId` | `string` | Id of the conversation the message belongs to. |
| `value` | `'positive' \| 'negative' \| null` | The rating. `null` means cleared. |
| `reasons` | `string[]` | Reason ids. |
| `reasonLabels` | `string[]` | Localised labels of the reasons. |
| `comment` | `string` | The comment. |

### Optional transport hook

The `Transport` that the component resolves from `provider` (or `providers`) may implement the optional method `sendFeedback(messageId, value, reasons, comment)`. When it does, the component calls it on each rating change, with the same values as the event. If it does not, only the event is raised. See [AI Integrations](ai-integrations.md) for the provider setup.

## Restoring Earlier Ratings

Set the three fields on the prompt when you load a conversation. The response then shows its earlier rating.

```typescript
import { Component } from '@angular/core';
import { AIAssistViewModule } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-aiassistview id="aiAssistView" [prompts]="prompts" [enableFeedback]="true"></ejs-aiassistview>`
})
export class AppComponent {
    public prompts: any[] = [
        {
            prompt: 'Summarise the meeting notes.',
            response: 'The team agreed to ship on Friday.',
            isResponseHelpful: false,
            feedbackReasons: ['notFactual'],
            feedbackComment: 'The date is wrong.'
        },
        {
            prompt: 'Thanks, that helps.',
            response: 'You are welcome.',
            isResponseHelpful: true
        }
    ];
}
```

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `enableFeedback` | `boolean` | `true` | Shows the rating actions when `true`. |
| `prompts[].isResponseHelpful` | `boolean` | `null` | Rating of a response. |
| `prompts[].feedbackReasons` | `string[]` | `null` | Reason ids of an unhelpful rating. |
| `prompts[].feedbackComment` | `string` | `null` | Comment of an unhelpful rating. |

## Events

| Event | Args type | Fires when |
|---|---|---|
| `responseFeedback` | `AssistEventArgs` | A response is rated, or its rating is cleared. Read `args.payload`. |

## Default Behaviour

- Rating actions are shown (`enableFeedback` is `true`).
- A response starts unrated: `isResponseHelpful` is `null`.
- Each new rating raises `responseFeedback` and is stored on the prompt.
- Clearing a rating reports `value: null`, and the reasons and comment are dropped.

## Edge Cases

- **Re-rating:** the new rating replaces the old one, and the event fires again.
- **Reasons on a helpful rating:** reasons and a comment belong to an unhelpful rating. Do not send them with a helpful one.
- **Loaded ratings:** a rating set on `prompts` is shown, but it does not raise `responseFeedback`. The event is for ratings made by the user.
- **Conversation switch:** each response keeps its own rating. Switching conversations shows each conversation's ratings.

## Restrictions

- The rating is per response, not per conversation.
- The reason ids are fixed to the five listed above.
- Unless the transport implements `sendFeedback`, the component does not send ratings anywhere. Your `responseFeedback` handler must do that.
- `enableFeedback` hides the actions. It does not clear ratings already stored on prompts.

## Best Practices

- Store `value`, `messageId`, `threadId`, `reasons` and `comment` in your analytics. Handle `value: null` too, so cleared ratings are removed.
- Restore ratings from your own store into `prompts` when a conversation is loaded.
- Keep `enableFeedback` true when you want to learn from answers. Users then see the reasons they can pick from.
- Use the same reason ids in your back end as the component uses.

## Related Topics

- [Toolbar Items](toolbar-items.md): response toolbar and the rating actions.
- [Assist View Basics](assist-view-basics.md): the `prompts` collection.
- [Events Handling](events-handling.md): event handling patterns.
- [AI Integrations](ai-integrations.md): the provider and transport setup.
- [Sources and Citations](sources-and-citations.md): rating a cited answer.
