# Host Integration in Angular Workflow Designer

Some steps need work only your application can do (sending email, updating an internal system). The designer triggers an event and the step waits until your handler finishes it. You can also inspect outgoing requests and respond to workflow changes.

## Complete a step from your application

`notificationRequested` and `customStepRequested` pause the step until your handler reports the outcome. Arguments contain:

| Member | Description |
|---|---|
| `complete(result)` | Finishes the step successfully; the value becomes the step response. |
| `fail(error)` | Fails the step with the given `Error`; reported in the execution log and `executionStepFailed`. |
| `signal` | `AbortSignal` aborted when the run is stopped or the step times out; pass it to your own requests. |

Only the first call to `complete` or `fail` takes effect. The step waits until one is called, it times out, or the run is stopped.

## Notifications

Handle `notificationRequested` to deliver Notify step notifications. With no handler bound, Notify steps fail.

```ts
import type { WorkflowNotificationRequestedEventArgs } from '@syncfusion/ej2-workflow-designer';

public onNotificationRequested(args: WorkflowNotificationRequestedEventArgs): void {
    // args.notification.channel and .message are always set
    sendWithMyService(args.notification, args.signal)   // your code
        .then(() => args.complete({ sent: true }))
        .catch((e: Error) => args.fail(e));
}
```
```html
<ejs-workflowdesigner id="workflow" (notificationRequested)="onNotificationRequested($event)"></ejs-workflowdesigner>
```

`WorkflowNotificationRequestedEventArgs` also has:

| Property | Description |
|---|---|
| `step` | The Notify step running. |
| `notification` | `WorkflowNotification` settings, expressions resolved. `channel` and `message` always set; other fields depend on channel. See [workflow-steps.md](workflow-steps.md#notify). |
| `stepResults` | Results of steps that ran so far, in order. |
| `previousStepResult` | Result of the step that ran just before, if any. |

N> Values from earlier steps are inserted into `args.notification` as-is. Escape them before using in HTML (e.g. an email body). Call `fail` for every unsuccessful outcome, including HTTP error responses.

## Custom steps

Handle `customStepRequested` to perform Custom step work. With no handler, Custom steps fail. `WorkflowCustomStepRequestedEventArgs` has, besides `complete`/`fail`/`signal`:

| Property | Description |
|---|---|
| `step` | The Custom step running. `step.customStepId` identifies a definition; `step.props` holds configured values with expressions resolved. |
| `stepResults` | Results of steps that ran so far. |
| `previousStepResult` | Result of the previous step, if any. |

Definitions and fields: [custom-steps.md](custom-steps.md).

## Credentials

Keep production secrets on your server. Workflows save only credential names, never secrets.
- API Request steps: add the auth header in `beforeRequestSend`, or route through your backend.
- AI steps and AI Assist: use default `'Server'` mode with a backend endpoint holding the key. See [security.md](security.md#ai-connection-mode).

## Intercept requests

`beforeRequestSend` triggers before every request sent by an API Request step, AI step, or AI Assist.

| Property | Description |
|---|---|
| `requestType` | `'ApiRequest'`, `'AI'`, or `'AIAssist'`. |
| `request` | Request about to be sent; change in place (e.g. proxy URL, add headers as `{ key, value }` pairs). |
| `response` | A response you supply (value or promise); when set, no request is sent. |
| `cancel` | `true` blocks the request; the step fails with code `REQUEST_CANCELLED`. |
| `step` | Step that sends the request; not set for AI Assist. |

```ts
import type { WorkflowBeforeRequestSendEventArgs, WorkflowApiRequest } from '@syncfusion/ej2-workflow-designer';

public onBeforeRequestSend(args: WorkflowBeforeRequestSendEventArgs): void {
    if (args.requestType === 'ApiRequest') {
        const request: WorkflowApiRequest = args.request as WorkflowApiRequest;
        if (!request.url.startsWith('https://api.mycompany.com/')) {
            args.cancel = true;
            return;
        }
        // getUserToken stands for your application's sign-in code.
        request.headers = (request.headers || []).concat([
            { key: 'Authorization', value: 'Bearer ' + getUserToken() }
        ]);
    }
}
```
```html
<ejs-workflowdesigner id="workflow" height="500px" (beforeRequestSend)="onBeforeRequestSend($event)"></ejs-workflowdesigner>
```

## Edit-time events

| Event | Description |
|---|---|
| `created` | Once after the designer has finished rendering; load the first workflow or call methods safely. |
| `workflowChanged` | After any change (UI, `loadWorkflow`, add/update/remove methods). Arguments: `workflow` snapshot, `changeType`, `affectedItem`, `changedProperties`. |
| `selectionChanged` | Selection changes. `selectedItem` is the step, connection, or sticky note, or `null` when cleared. |

`changeType` values:

| Value | Description |
|---|---|
| `StepAdded`, `StepRemoved`, `StepModified` | Step added, removed, or changed. |
| `ConnectionAdded`, `ConnectionRemoved`, `ConnectionModified` | Connection added, removed, or changed. |
| `StickyNoteAdded`, `StickyNoteRemoved`, `StickyNoteModified` | Sticky note added, removed, or changed. |
| `WorkflowImported` | Whole workflow replaced by `loadWorkflow` or **Import**. |
| `WorkflowModified` | Change not belonging to a single item. |

```ts
import type { WorkflowChangedEventArgs } from '@syncfusion/ej2-workflow-designer';

@ViewChild('workflow') public workflow?: WorkflowDesignerComponent;

public onCreated(): void {
    // loadDraft stands for your application's load code.
    this.workflow?.loadWorkflow(loadDraft());
}
public onWorkflowChanged(args: WorkflowChangedEventArgs): void {
    // saveDraft stands for your application's save code.
    if (this.workflow) { saveDraft(this.workflow.saveWorkflow()); }
}
```
```html
<ejs-workflowdesigner #workflow id="workflow" (created)="onCreated()" (workflowChanged)="onWorkflowChanged($event)"></ejs-workflowdesigner>
```

## See also

- [custom-steps.md](custom-steps.md)
- [execution.md](execution.md)
- [security.md](security.md)
