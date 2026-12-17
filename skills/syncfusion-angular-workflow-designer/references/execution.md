# Running Workflows in Angular Workflow Designer

The designer runs workflows in the browser. Users start runs from the toolbar; code can start, stop, and monitor runs with methods and events.

## Run a workflow

- **Execute** toolbar command or <kbd>Ctrl</kbd> + <kbd>Enter</kbd> runs the whole workflow; while running it becomes **Stop** (and the shortcut stops the run).
- Users can execute a single selected step; only that step runs, not the steps after it.

## Run methods

| Method | Description |
|---|---|
| `runWorkflow` | Validates and runs from a trigger. Returns a promise resolving with `WorkflowExecutionResult` when the run ends. |
| `stopWorkflow` | Stops the run in progress; `executionCompleted` then fires with `result.status` `'Stopped'`. |
| `triggerWebhook` | Starts a run from a Webhook Trigger step with a webhook message your backend received. See [webhook-trigger.md](webhook-trigger.md). |

`runWorkflow` optional arguments:
- `context`: input data for the run (e.g. values a manual trigger needs). See [expressions.md](expressions.md#provide-input-data).
- `triggerId`: the trigger to start from when there are several.

```ts
import { Component, ViewChild } from '@angular/core';
import { WorkflowDesignerComponent, WorkflowDesignerModule } from '@syncfusion/ej2-angular-workflow-designer';
import type { WorkflowExecutionResult, WorkflowStepResult } from '@syncfusion/ej2-workflow-designer';

@Component({
    imports: [WorkflowDesignerModule],
    standalone: true,
    selector: 'app-container',
    template: `
        <button type="button" (click)="runWorkflow()">Run workflow</button>
        <ejs-workflowdesigner #workflow id="workflow" height="500px"></ejs-workflowdesigner>
    `
})
export class AppComponent {
    @ViewChild('workflow')
    public workflow?: WorkflowDesignerComponent;

    public runWorkflow(): void {
        const designer = this.workflow;
        if (!designer) { return; }
        designer.runWorkflow().then((result: WorkflowExecutionResult) => {
            console.log(result.status);              // 'Completed', 'Failed', 'Stopped', or 'Cancelled'
            result.stepResults.forEach((step: WorkflowStepResult) => {
                console.log(step.id, step.response); // Each step that ran, in run order
            });
        });
    }
}
```

When validation finds errors the workflow doesn't run: status `'Failed'`, `result.error.type` `'Validation'`. Check beforehand with `validateWorkflow` ([validation.md](validation.md)).

N> Only one run can be active at a time. Calling `runWorkflow` during a run returns a rejected promise.

## Execution result

`WorkflowExecutionResult` is returned by `runWorkflow` and `triggerWebhook` and passed to `executionCompleted`.

| Property | Description |
|---|---|
| `status` | `'Completed'`, `'Failed'`, `'Stopped'`, or `'Cancelled'`. |
| `stepResults` | Steps that ran, in run order, each with `id`, `stepType`, `label`, `response`. A step that ran multiple times (e.g. in a loop) appears once per run. |
| `visitedConnectionIds` | Identifiers of connections followed, in order. |
| `lastStep` | Result of the last step that ran. |
| `error` | Error that ended a failed run: `type`, `code`, `message`, related `stepId`. |

| Status | Description |
|---|---|
| `'Completed'` | Every path finished. |
| `'Failed'` | A step failed, or validation failed (`result.error.type` `'Validation'`, `result.error.details` lists messages). |
| `'Stopped'` | User clicked **Stop** or code called `stopWorkflow`. |
| `'Cancelled'` | Canceled before one of its steps ran. |

## Execution events

| Event | Description |
|---|---|
| `executionStarted` | Run starts, after validation passes. `workflow` argument holds the workflow. |
| `executionStepStarted` | Run reaches a step, before it runs. Arguments: `step`, `stepResults`, `previousStepResult`, `incomingConnection`, `outgoingConnections`. |
| `executionStepCompleted` | After a step completes. `response`; `outputPort` is the port the run continues from; `followedConnection` is the connection selected from it (`undefined` when none, e.g. End). |
| `executionStepFailed` | A step fails. `error` has `code` and `message`. |
| `executionCompleted` | Once when a run ends, whatever the outcome (stopped, or not started due to validation errors). `result` is the `WorkflowExecutionResult`. |

N> Step event arguments are copies; changing them doesn't change the run.

```html
<ejs-workflowdesigner id="workflow" (executionStepFailed)="onStepFailed($event)" (executionCompleted)="onCompleted($event)"></ejs-workflowdesigner>
```

## Execution speed

`executionSettings.stepDelay` is the pause in milliseconds before each step. Default `550`.
- Higher: slower, for demos/training. Lower: shorter pause.
- `0`: no pause, and Delay steps complete without waiting (suits automated tests). Negative values are treated as `0`.

```ts
public executionSettings: WorkflowDesignerComponent['executionSettings'] = { stepDelay: 1000 };
```
```html
<ejs-workflowdesigner id="workflow" [executionSettings]="executionSettings"></ejs-workflowdesigner>
```

`executionSettings` also sets `aiConnectionMode` (how AI steps and AI Assist reach the AI provider). See [security.md](security.md#ai-connection-mode).

## Execution log

Lists status, input, and output of each step during a run; users can select a row to inspect data, and search or clear the log. To hide it see [user-interface.md](user-interface.md#execution-log).

A condition that runs with a value of the wrong type fails its step with `CONDITION_TYPE_MISMATCH` or `CONDITION_INVALID_VALUE`; the error shows in the log. See [workflow-steps.md](workflow-steps.md#value-types).

## Limits

- **Step execution limit:** at most 10,000 step executions per run, counting every time a step runs (a Loop running three steps for each of 100 items adds 300). On reaching it the run ends `'Failed'` with `result.error.code` `'STEP_LIMIT'`. For Recurring and Cron schedules the count restarts at each occurrence. Can't be changed; set the `maxIterations` setting of Loop steps to stay below it.
- **Browser lifetime:** runs end when the page is closed or reloaded.
- **One run at a time.**

## See also

- [host-integration.md](host-integration.md)
- [validation.md](validation.md)
- [expressions.md](expressions.md)
