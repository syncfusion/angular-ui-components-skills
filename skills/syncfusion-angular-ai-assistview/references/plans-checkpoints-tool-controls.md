# Plans, Checkpoints, and Tool-Call Controls in Angular AI AssistView

## Table of Contents
- [Overview](#overview)
- [Plans](#plans)
- [Plan Approval](#plan-approval)
- [Plan Progress](#plan-progress)
- [Plan Events](#plan-events)
- [Checkpoints](#checkpoints)
- [Restoring a Checkpoint](#restoring-a-checkpoint)
- [Checkpoint Events](#checkpoint-events)
- [Tool-Call Controls](#tool-call-controls)
- [Host-Driven Plans and Diffs](#host-driven-plans-and-diffs)
- [Default Behaviour](#default-behaviour)
- [Restrictions and Edge Cases](#restrictions-and-edge-cases)
- [Best Practices](#best-practices)
- [Related References](#related-references)

---

## Overview

These features let the user follow and control multi-step work:

- **Plans** are a todo list the assistant keeps while it works. The list is shown and updated as steps finish. A plan can wait for the user's approval before work starts.
- **Checkpoints** are restore points saved during a conversation. The user can restore the state recorded at a checkpoint.
- **Tool-call controls** decide how tool calls are edited, limited and gated.

Plans are available in Plan and Agent modes; see [Agent, Plan, and Ask Modes](agent-plan-ask-modes.md). Approval decisions for tool calls are covered in [Human-in-the-Loop Approval](human-in-the-loop-approval.md).

---

## Plans

The assistant keeps a plan with the built-in `update_plan` function. The plan lists the steps; each step has a status.

The [planning](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#planning) property sets the plan approval behaviour:

| Value | Type | Default | Description |
|---|---|---|---|
| `planning` | `boolean \| { approval?: boolean }` | `null` | `null` uses the provider's `planning` option. `{ approval: true }` makes the assistant wait until the user approves the first plan. |

Plan and Agent modes always offer `update_plan`. See [Source Behaviour](#restrictions-and-edge-cases) below for how `planning` relates to it.

The plan's step statuses come from the `PlanItemStatus` type:

| Status | Meaning |
|---|---|
| `pending` | Not started. |
| `in_progress` | The step being worked on now. Only one step is `in_progress` at a time. |
| `complete` | Finished. |
| `failed` | Did not succeed. |
| `skipped` | Not needed. |
| `cancelled` | Stopped before it finished. |

---

## Plan Approval

With `planning: { approval: true }`, the first plan waits for the user. The user can **approve**, **edit** the steps or **reject** the plan with feedback.

```typescript
import { Component } from '@angular/core';
import { AIAssistViewModule } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        id="aiAssistView"
        [planning]="planning"
        [showPlanProgress]="true"
        (planChanged)="onPlanChanged($event)">
    </ejs-aiassistview>`
})
export class AppComponent {
    public planning = { approval: true };

    public onPlanChanged(args: { eventName?: string; payload?: { [key: string]: unknown } }): void {
        if (args.eventName === 'planDecision') {
            console.log('Plan decision', args.payload);
        }
    }
}
```

When the plan is rejected, the assistant does not start and receives the feedback. When it is approved, the approved steps are used, and work starts with the first step.

The `PlanDecision` the host returns (or the user's choice) has these fields:

| Field | Type | Description |
|---|---|---|
| `approved` | `boolean` | `true` when the plan is approved. |
| `items` | `PlanItem[]` | The steps as edited by the user. |
| `feedback` | `string` | Why the plan was rejected or changed. Sent to the model. |
| `mode` | `'auto' \| 'manual'` | The permission mode chosen to run queued Plan actions. |

---

## Plan Progress

The [showPlanProgress](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#showplanprogress) property controls whether the progress of the current plan stays visible above the prompt input.

| Property | Type | Default | Description |
|---|---|---|---|
| `showPlanProgress` | `boolean` | `true` | Shows the progress of the current plan above the prompt input. |

The progress bar shows the number of completed steps out of the total, and the current step.

---

## Plan Events

The [planChanged](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#planchanged) event fires when a plan is created, updated, approved, edited or rejected. Its `eventName` is one of:

| `eventName` | Fires when |
|---|---|
| `planUpdated` | A plan is created or updated, including when it is proposed for approval. |
| `planDecision` | The user approves, edits or rejects a proposed plan. |

The argument is `AssistEventArgs`; the plan details are in `args.payload`.

---

## Checkpoints

A checkpoint is a restore point saved during a conversation, for example before the assistant edits a file. Checkpoints appear in responses with a **Restore** action when they are shown.

| Property | Type | Default | Description |
|---|---|---|---|
| `showCheckpoints` | `boolean` | `false` | Shows checkpoints in responses with a Restore action. |

Checkpoints are created by the host or by the provider:

- Your application adds one with `addCheckpoint(label?, checkpointId?)` on the response writer. It returns the checkpoint id.
- A diff is added with `addDiff(diff)` on the response writer. It returns the diff id. Use diffs to show proposed changes to the user, who accepts or rejects them.

```typescript
import { Component } from '@angular/core';
import { AIAssistViewModule, CheckpointRestoreEventArgs, PromptRequestEventArgs, ResponseWriter } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        id="aiAssistView"
        [showCheckpoints]="true"
        (promptRequest)="onPromptRequest($event)"
        (checkpointRestore)="onCheckpointRestore($event)">
    </ejs-aiassistview>`
})
export class AppComponent {
    private document: string = 'Trailhop: find hiking trails near you.';
    private snapshots: { [id: string]: string } = {};
    private count: number = 0;

    public onPromptRequest(args: PromptRequestEventArgs): void {
        const writer: ResponseWriter = args.responseWriter as ResponseWriter;
        const before: string = this.document;
        this.count += 1;
        const checkpointId: string = 'doc-' + this.count;
        this.snapshots[checkpointId] = before;
        writer.addCheckpoint('Before: rewrite the document', checkpointId);
        this.document = 'Trailhop: plan routes with friends.';
        writer.addDiff({ path: 'README.md', before: before, after: this.document });
        writer.addPromptResponse('I updated the document. Choose Restore on the checkpoint to undo it.', true);
    }

    public onCheckpointRestore(args: CheckpointRestoreEventArgs): void {
        const saved: string | undefined = args.checkpointId ? this.snapshots[args.checkpointId] : undefined;
        if (saved === undefined) {
            args.cancel = true;
            return;
        }
        this.document = saved;
    }
}
```

---

## Restoring a Checkpoint

Users restore a checkpoint with the Restore action in the response. Code can do the same with the [restoreCheckpoint](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#restorecheckpoint) method, which takes the checkpoint id:

```typescript
this.aiAssistView.restoreCheckpoint('doc-1').then((restored: boolean) => {
    console.log(restored ? 'Restored' : 'Not restored');
});
```

The method returns a promise that resolves to `true` when the checkpoint is restored. It resolves to `false` when the checkpoint does not exist, is no longer available, when a response is running, or when the `checkpointRestore` handler cancels the restore.

---

## Checkpoint Events

The [checkpointRestore](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#checkpointrestore) event fires before a checkpoint is restored. Undo your own changes in this handler, or in the provider's restore hook. Set `cancel` to `true` to keep the current state.

| Argument | Type | Description |
|---|---|---|
| `messageId` | `string` | The assistant message that owns the checkpoint. |
| `checkpointId` | `string` | The checkpoint being restored. Matches the id given to `addCheckpoint`. |
| `label` | `string` | The label given to the checkpoint. |
| `cancel` | `boolean` | Set to `true` to keep the current state. |

The [diffDecision](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#diffdecision) event fires when the user accepts or rejects a proposed change. Its `payload` has `messageId`, `diffId`, `accepted` and `path`.

---

## Tool-Call Controls

Several properties and options decide how tool calls are shown, limited and approved.

| Control | Where | Type | Default | Description |
|---|---|---|---|---|
| Argument editing | `allowToolArgumentEditing` | `boolean` | `true` | Lets the user change the arguments before approving a call. See [Human-in-the-Loop Approval](human-in-the-loop-approval.md#editing-tool-arguments). |
| Tool permission | `tools[].permission` | `'allow' \| 'ask' \| 'block'` | `allow` | `ask` waits for approval; `block` never runs the tool. |
| Tool effect | `tools[].effect` | `'read' \| 'write' \| 'destructive'` | `read` | Classifies the tool for the permission mode. |
| Round limit | `maxToolRounds` | `number` | `null` | Maximum tool-call rounds per answer. `null` uses the provider's value, which is `6` by default. |
| Host-run tool | `executeTool(name, args)` | method | none | Runs a function of the `tools` property in the running response (host-driven responses). |

```typescript
import { Component } from '@angular/core';
import { AIAssistViewModule, ProviderTool } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        id="aiAssistView"
        [tools]="tools"
        [maxToolRounds]="4"
        [allowToolArgumentEditing]="false">
    </ejs-aiassistview>`
})
export class AppComponent {
    public tools: ProviderTool[] = [
        {
            name: 'search_trails',
            description: 'Searches hiking trails near a place.',
            effect: 'read',
            permission: 'allow',
            parameters: { type: 'object', properties: { place: { type: 'string' } }, required: ['place'] },
            execute: (args: { [key: string]: unknown }): unknown => ({ kind: 'text', text: `Trail near ${args['place']}` })
        },
        {
            name: 'delete_route',
            description: 'Deletes a saved route.',
            effect: 'destructive',
            permission: 'ask',
            parameters: { type: 'object', properties: { id: { type: 'string' } }, required: ['id'] },
            execute: (): unknown => ({ kind: 'text', text: 'Deleted' })
        }
    ];
}
```

---

## Host-Driven Plans and Diffs

When your application produces the response, the response writer provides these plan methods:

| Writer method | Returns | Description |
|---|---|---|
| `updatePlan(plan)` | `string` | Adds or replaces the plan. Returns the plan id, or `null` once the response has ended. |
| `updatePlanItem(planId, itemId, status, detail?)` | `void` | Updates one step's status and optional note. |
| `proposePlan(plan)` | `Promise<PlanDecision>` | Proposes a plan and waits for the user's decision. Resolves as not approved once the response has ended. |
| `addDiff(diff)` | `string` | Adds a proposed change (`path`, `before`, `after`). Returns the diff id. |

`PlanRequest` has `items` (strings or `{ id?, text, status?, detail? }`), optional `title`, `status` (`active`, `complete` or `cancelled`) and optional `queuedActions`.

---

## Default Behaviour

- `planning` is `null`, so the provider option decides and the plan is not held for approval.
- `showPlanProgress` is `true`, so the progress of the current plan is shown.
- `showCheckpoints` is `false`, so checkpoints are not shown.
- `allowToolArgumentEditing` is `true`.
- `maxToolRounds` is `null`, so the provider's value of `6` is used.

---

## Restrictions and Edge Cases

- **Source behaviour for `planning`.** In the source, Plan and Agent modes always offer `update_plan`, whatever `planning` is set to. The `planning` value controls only the approval of the first plan (`approval: true`). The UG says that `planning` turns the plan function on; see the discrepancies list.
- **Only the first plan waits for approval.** After it is approved, later plan updates do not wait.
- **Restore is blocked while a response runs.** `restoreCheckpoint` resolves `false` and a notice is shown.
- **Only available checkpoints can be restored.** A checkpoint whose status is no longer `available` resolves `false`.
- **Rewind shortcuts.** When `showCheckpoints` is `true`, the source also handles a `/rewind` command in the prompt and the Escape key in the composer, and exposes a `thread.rewind` method on the runtime. The UG does not document these; do not rely on them without testing.
- **Queued plan actions** (`queuedActions`) are stored with the plan when the host supplies them. The runtime does not generate them on its own.
- **`maxToolRounds` is the limit per answer,** not per conversation.

---

## Best Practices

1. **Use approval for risky plans.** Set `planning: { approval: true }` when the user should review the steps before work starts.
2. **Update steps as they finish.** Mark steps `complete` or `failed` with a `detail`, so the progress bar and the plan stay accurate.
3. **Record a checkpoint before every edit.** Use a clear label, and keep the state needed to undo it.
4. **Undo in `checkpointRestore`.** Restore your own data there, and set `cancel` when the undo is not possible.
5. **Mark destructive tools.** Use `effect: 'destructive'` and `permission: 'ask'`, and keep `allowToolArgumentEditing` off where the arguments must not change.
6. **Keep the round limit low for tools with side effects.** Lower `maxToolRounds` limits how many tool calls one answer can make.

---

## Related References

- [Agent, Plan, and Ask Modes](agent-plan-ask-modes.md) explains which modes offer plans.
- [Auto and Bypass Modes](auto-bypass-modes.md) explains how the permission mode decides which tool effects ask.
- [Human-in-the-Loop Approval](human-in-the-loop-approval.md) covers tool approval, argument editing and questions.
- [Tool Activity Display](tool-activity-display.md) shows tool calls in the response.
- Agent and Model Settings (UG) covers the plan and model settings.
- [Methods](methods-and-actions.md) lists the other methods of the component.
