# Prompt History Recall in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Recalling Earlier Prompts](#recalling-earlier-prompts)
- [Keyboard Rules](#keyboard-rules)
- [Draft Restore](#draft-restore)
- [Typing Ends Recall](#typing-ends-recall)
- [Sending While a Response Runs](#sending-while-a-response-runs)
- [Message Queue](#message-queue)
- [Steering a Running Response](#steering-a-running-response)
- [Properties](#properties)
- [Methods](#methods)
- [Events](#events)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [Related Topics](#related-topics)

---

## Overview

Prompt history recall works like a terminal. Users press the arrow keys in the prompt input to bring back earlier prompts of the open conversation, edit them and send again. Recall is built in. It has no property and cannot be switched off.

Users can also type while a response is still running. Those messages wait in a queue, or join the running response. The queue and steering settings are on the same UG page, so they are described here too.

Source of truth: UG page `ai-assistview/assist-view.md`, section "Prompt history recall". Checked against `views/composer.ts`, `ai-assistview.ts` and `core/runtime.ts`.

## Recalling Earlier Prompts

| Key | When the caret and input allow it | Result |
|---|---|---|
| ↑ (ArrowUp) | Input is empty, or a prompt is already recalled and the caret is at the start | Shows the previous (older) prompt. |
| ↓ (ArrowDown) | A prompt is recalled and the caret is at the end | Shows the next (newer) prompt. |
| ↓ after the newest prompt | A prompt is recalled | Restores the draft that was being typed. |

The list holds the **user prompts of the open conversation**, newest first. Each prompt text appears once: a repeated prompt is listed at its newest position. Responses are not part of the list.

```text
Prompts sent so far:  A (oldest), B, C, B (newest)

Empty input, press ↑:  B   (newest; the repeated B is listed once)
↑ again:               C
↑ again:               A
↓:                     C
↓:                     B
↓ past the newest:     the draft you were typing
```

## Keyboard Rules

- Recall runs only in the prompt input. It does not run in other fields or menus.
- The key must be pressed **without** Shift, Alt, Ctrl or Meta. A modified arrow key is left to the browser.
- When recall is used, the default action of the key is prevented, so the caret does not also move.
- Recall is per conversation. In split view it uses the prompts of the focused pane. See [Split View](split-view.md).

## Draft Restore

The first ↑ or ↓ that recalls a prompt saves the current draft. Pressing ↓ past the newest prompt writes that draft back and ends recall.

A draft can also be restored after Escape. When Escape is pressed again within about 600 ms of an earlier Escape, a non-empty input is cleared and its text is kept. Pressing ↑ in the empty input then restores that text. This behaviour comes from the source and is not described in the UG.

## Typing Ends Recall

Any change to the input text ends recall. The text the user has now is the text that is sent, and the next ↑ starts again from the newest prompt. Recall has no property to change this.

## Sending While a Response Runs

While a response runs in a conversation, a message sent by the user is handled in one of two ways:

- it **joins** the running response, when steering is on (see [Steering a Running Response](#steering-a-running-response));
- it **waits in the queue**, when `allowMessageQueue` is `true`, and is sent when the response completes.

When `allowMessageQueue` is `false`, sending waits until the response finishes.

Pressing Escape while a response runs in the focused pane cancels that run.

## Message Queue

### Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `allowMessageQueue` | `boolean` | `true` | Messages sent while a response runs wait in a queue and are sent when it completes. When `false`, sending waits until the response finishes. |

### Events

| Event | Args type | Fires when | Args |
|---|---|---|---|
| `messageQueued` | `AssistEventArgs` | A message is added to the queue. | `payload.queueId` (string), `payload.text` (string), `payload.position` (number, the queue length after the add). |

```typescript
import { Component } from '@angular/core';
import { AIAssistViewModule, AssistEventArgs } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        id="aiAssistView"
        [allowMessageQueue]="true"
        (messageQueued)="onQueued($event)">
    </ejs-aiassistview>
    <p>Queued: {{ lastQueued }}</p>`
})
export class AppComponent {
    public lastQueued: string = '';

    public onQueued(args: AssistEventArgs): void {
        const payload: any = args.payload;
        this.lastQueued = payload.text + ' (position ' + payload.position + ')';
    }
}
```

### Methods

| Method | Signature | Description |
|---|---|---|
| `clearQueue` | `clearQueue(): void` | Removes the queued messages of the open conversation. |

## Steering a Running Response

Steering sends a message into a response that is still running, so the model sees it at its next turn.

### Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `steering` | `boolean` | `null` | `null` uses the provider's `steering` option, which is on by default. `true` or `false` overrides the provider option. |

`allowMessageQueue` decides what happens to a message that does not join the response.

### Events

| Event | Args type | Fires when | Args |
|---|---|---|---|
| `steerRequest` | `SteerRequestEventArgs` | The user sends a message to a running response, and a handler is bound. | `text` (the message), `messageId` (the running assistant message). |

The event is for your own back end. Without a handler, such messages are queued.

```typescript
import { Component } from '@angular/core';
import { AIAssistViewModule, SteerRequestEventArgs } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-aiassistview id="aiAssistView" [steering]="true" (steerRequest)="onSteer($event)"></ejs-aiassistview>`
})
export class AppComponent {
    public onSteer(args: SteerRequestEventArgs): void {
        // Forward the message to your back end so it reaches the running request.
        console.log('Steer', args.messageId, args.text);
    }
}
```

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `allowMessageQueue` | `boolean` | `true` | Queue messages sent while a response runs. |
| `steering` | `boolean` | `null` | Join a running response at its next model turn. |

## Methods

| Method | Signature | Description |
|---|---|---|
| `clearQueue` | `clearQueue(): void` | Removes queued messages of the open conversation. |

## Events

| Event | Args | Description |
|---|---|---|
| `messageQueued` | `AssistEventArgs` (`payload`: `queueId`, `text`, `position`) | A message was queued. |
| `steerRequest` | `SteerRequestEventArgs` (`text`, `messageId`) | A message was sent to a running response. |

## Default Behaviour

- Recall is on. ↑ and ↓ work in the prompt input with no setup.
- The recall list is the user prompts of the open conversation, newest first, without repeats.
- Messages sent while a response runs are queued (`allowMessageQueue` is `true`).
- Steering follows the provider option, which is on by default.

## Edge Cases

- **Empty conversation:** ↑ shows nothing, and the input is unchanged.
- **Escape during a run:** cancels the run in the focused pane. It is not a queue action.
- **Double Escape with checkpoints:** when `showCheckpoints` is `true` and the input is empty, a double Escape rewinds to the latest checkpoint instead of restoring a draft.
- **Queue and steering together:** per the UG, a message that joins the running response is not queued. Only messages that do not join are queued.

## Restrictions

- Recall has no property. The arrow keys cannot be remapped.
- The list is per conversation. Prompts from other conversations are not offered.
- `steerRequest` is raised only when a handler is bound. Without one, messages are queued.
- `clearQueue` affects only the queue of the open conversation.

## Best Practices

- Leave `allowMessageQueue` on for chat-style use, so users can type the next question while the answer is still arriving.
- Use `messageQueued` to show the queue position to the user, for example as a status line.
- Use `steerRequest` only when your back end can accept a message for a running request. Otherwise let messages queue.
- Keep `allowMessageQueue` on so that messages sent during a response are not lost. Use `clearQueue` only when you intentionally discard them.

## Related Topics

- [Assist View Basics](assist-view-basics.md): the prompt input and the `prompts` collection.
- [Quote Selected Text](quote-selected-text.md): quoting an answer in a prompt.
- [Split View](split-view.md): recall and queues in several panes.
- [Methods and Actions](methods-and-actions.md): the other public methods.
