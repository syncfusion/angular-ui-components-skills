# Webhook Trigger in Angular Workflow Designer

A Webhook Trigger step starts the workflow when an external system calls your backend. The Workflow Designer doesn't receive HTTP requests itself, because it runs in the browser. Your backend verifies the request and forwards it to the page, for example over SignalR or WebSockets, and the page passes it to the `triggerWebhook` method.

## Configure the trigger

| Setting | Description |
|---|---|
| `method` | Specifies the expected HTTP method, such as `'POST'`, for your backend endpoint. |
| `path` | Specifies the expected request path, such as `'orders/created'`, for your backend endpoint. |
| `authMode` | Specifies how your backend authenticates the request: `'None'`, `'Basic'`, `'ApiKeyHeader'`, `'Bearer'`, `'HmacSha256'`, or `'Custom'`. |
| `authRef`, `authHeaderName`, `authSignatureHeaderName` | Specify the details your backend uses to verify the request: the credential name (**Credential Reference**), the name of the API key header, and the name of the signature header. The designer doesn't verify requests itself. |
| `responseMode`, `responseCode`, `responseBody` | Specify the response that your backend returns to the caller. Set `responseMode` to `'Immediate'` to return the response as soon as the webhook is accepted. |
| `payloadSchema` | Specifies the fields that the payload is expected to contain, displayed as **Payload Schema**. The fields appear in the variable picker before the first run. |

## Forward a webhook to the designer

`triggerWebhook` returns a promise that resolves with the `WorkflowExecutionResult` when the run ends.

```ts
import { Component, OnDestroy, OnInit, ViewChild } from '@angular/core';
import { WorkflowDesignerComponent, WorkflowDesignerModule } from '@syncfusion/ej2-angular-workflow-designer';
import type { WorkflowWebhookTriggerMessage, WorkflowExecutionResult, WorkflowError } from '@syncfusion/ej2-workflow-designer';

@Component({
    imports: [WorkflowDesignerModule],
    standalone: true,
    selector: 'app-container',
    template: `<ejs-workflowdesigner #workflow id="workflow" height="500px"></ejs-workflowdesigner>`
})
export class AppComponent implements OnInit, OnDestroy {
    @ViewChild('workflow')
    public workflow?: WorkflowDesignerComponent;

    public async onWorkflowWebhookTriggered(message: WorkflowWebhookTriggerMessage): Promise<void> {
        const designer = this.workflow;
        if (!designer) {
            return;
        }
        try {
            const result: WorkflowExecutionResult = await designer.triggerWebhook(message);
            console.log('Run finished:', result.status);
        } catch (error) {
            console.error((error as WorkflowError).code);
        }
    }

    public ngOnInit(): void {
        // connection is your application's SignalR hub connection.
        connection.on('WorkflowWebhookTriggered', this.onWorkflowWebhookTriggered);
    }

    public ngOnDestroy(): void {
        connection.off('WorkflowWebhookTriggered', this.onWorkflowWebhookTriggered);
    }
}
```

`WorkflowWebhookTriggerMessage` properties:

| Property | Description |
|---|---|
| `workflowId` | Required. Specifies the `id` of the loaded workflow, which guards against starting the wrong workflow. |
| `triggerId` | Required. Specifies the identifier of the Webhook Trigger step to start from. |
| `payload` | Specifies the data your backend passes for the run. Steps can read it through `$.input.response`. |
| `authenticated` | Specifies whether your backend has verified the request. Required when the `authMode` of the trigger isn't `'None'`. |

The payload becomes the response of the Webhook Trigger step. For example, the `orderId` field of a trigger with identifier `orderCreated` is read with `{{$.nodes["orderCreated"].response.orderId}}`.

## Errors

The promise rejects with a `WorkflowError` whose `code` is one of:

| Code | Description |
|---|---|
| `WEBHOOK_INVALID_MESSAGE` | The message, its `workflowId`, or its `triggerId` is missing. |
| `WEBHOOK_IDS_REQUIRED` | The `workflowId` or `triggerId` is empty. |
| `WEBHOOK_WORKFLOW_MISMATCH` | The `workflowId` doesn't match the loaded workflow. |
| `RUN_IN_PROGRESS` | Another run is active. |
| `WEBHOOK_TRIGGER_NOT_FOUND` | No Webhook Trigger step has the given identifier. |
| `WEBHOOK_AUTH_REQUIRED` | The trigger requires authentication, and `authenticated` isn't `true`. |

> The designer trusts the `authenticated` flag, so verify the signature or credentials on your backend before you set it. Webhooks that arrive during a run are rejected with `RUN_IN_PROGRESS`; if every event must run, queue the webhooks on your backend.
