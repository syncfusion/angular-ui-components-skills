# AI Assist in Angular Workflow Designer

AI Assist generates a workflow, or changes the current one, from a natural-language prompt typed in the AI Assist panel, such as "Send a Slack message when a new order arrives". It is disabled by default; set `aiAssistSettings.enabled` to `true` to display its panel.

## Configure AI Assist

| Property | Type | Default | Description |
|---|---|---|---|
| `enabled` | `boolean` | `false` | Specifies whether AI Assist is available. When `false`, the AI Assist button isn't displayed and no AI Assist requests are made. |
| `promptSuggestions` | `string[]` | `null` | Specifies example prompts displayed in the panel. |
| `server.url` | `string` | `''` | Specifies your backend endpoint, which AI Assist posts its requests to in Server mode. |
| `direct.provider` | `WorkflowAIAssistProvider` | `null` | Specifies the AI provider used in Direct mode: `'Gemini'`, `'OpenAI'`, or `'Claude'`. |
| `direct.model` | `string` | `''` | Specifies the model name used in Direct mode. |
| `direct.apiKey` | `string` | `''` | Specifies the provider key used in Direct mode. It's exposed to everyone who uses the page. |

Users can also change these settings with the settings button in the AI Assist panel.

| `executionSettings.aiConnectionMode` | Description |
|---|---|
| `'Server'` (default) | The designer posts each request to your backend at `server.url`. Your backend calls the AI provider and keeps the API key. Use this mode in production. |
| `'Direct'` | The browser calls the provider set in `direct`. Use this mode for development only. |

## Server mode

Use the `beforeRequestSend` event to add your application's authentication header to these requests (`requestType === 'AIAssist'`).

```ts
import { Component } from '@angular/core';
import { WorkflowDesignerComponent, WorkflowDesignerModule } from '@syncfusion/ej2-angular-workflow-designer';
import type { WorkflowBeforeRequestSendEventArgs } from '@syncfusion/ej2-workflow-designer';

@Component({
    imports: [WorkflowDesignerModule],
    standalone: true,
    selector: 'app-container',
    template: `
        <ejs-workflowdesigner #workflow
            id="workflow"
            height="500px"
            [aiAssistSettings]="aiAssistSettings"
            (beforeRequestSend)="onBeforeRequestSend($event)"></ejs-workflowdesigner>
    `
})
export class AppComponent {
    public aiAssistSettings: WorkflowDesignerComponent['aiAssistSettings'] = {
        enabled: true,
        server: { url: 'https://api.mycompany.com/workflow-ai' },
        promptSuggestions: ['Send a Slack message when a new order arrives']
    };

    public onBeforeRequestSend(args: WorkflowBeforeRequestSendEventArgs): void {
        if (args.requestType === 'AIAssist') {
            // getUserToken stands for your application's sign-in code.
            args.request.headers = [{ key: 'Authorization', value: 'Bearer ' + getUserToken() }];
        }
    }
}
```

Request:

```json
{
  "promptQuery": "System: ...\n\nUser: ...",
  "responseFormat": "JSON",
  "desiredFields": [],
  "memoryMessages": []
}
```

Response:

```json
{
  "text": "...",
  "content": {},
  "provider": "OpenAI",
  "model": "gpt-4o"
}
```

* `promptQuery` holds the system instructions and the user's prompt. `responseFormat` is `'Text'`, `'JSON'`, or `'Markdown'`. `memoryMessages` holds earlier messages of the conversation, each with a `role` and `content`.
* Return the structured answer in `content`, the text answer in `text`, or both. `provider` and `model` are optional and are displayed in the designer.
* When the request fails, return a non-2xx status with `{ "error": "message" }`.

> AI steps with a **Server URL** post the same request format to their own endpoint, so one backend can serve both AI steps and AI Assist.

## Direct mode

Set `executionSettings.aiConnectionMode` to `'Direct'` and configure `aiAssistSettings.direct`.

```ts
@Component({
    imports: [WorkflowDesignerModule],
    standalone: true,
    selector: 'app-container',
    template: `
        <ejs-workflowdesigner #workflow
            id="workflow"
            height="500px"
            [executionSettings]="executionSettings"
            [aiAssistSettings]="aiAssistSettings"></ejs-workflowdesigner>
    `
})
export class AppComponent {
    public executionSettings: WorkflowDesignerComponent['executionSettings'] = { aiConnectionMode: 'Direct' };

    public aiAssistSettings: WorkflowDesignerComponent['aiAssistSettings'] = {
        enabled: true,
        direct: { provider: 'Gemini', model: 'gemini-2.5-flash', apiKey: 'YOUR_DEVELOPMENT_KEY' }
    };
}
```

> A key used in Direct mode is exposed to everyone who uses the page. Use Direct mode only for development. Many providers also block direct browser calls through CORS.

## AI Assist events

| Event | Description |
|---|---|
| `aiAssistCompleted` | Triggers after AI Assist generates a workflow, validates it, and applies it to the canvas. Its `workflow` argument contains the applied workflow. |
| `aiAssistFailed` | Triggers when an AI Assist request fails and won't be retried. Its `error` argument describes the failure, and the current workflow is left unchanged. |

```ts
import type { WorkflowAIAssistCompletedEventArgs, WorkflowAIAssistFailedEventArgs } from '@syncfusion/ej2-workflow-designer';

// template: (aiAssistCompleted)="onAIAssistCompleted($event)" (aiAssistFailed)="onAIAssistFailed($event)"
public aiAssistSettings: WorkflowDesignerComponent['aiAssistSettings'] = { enabled: true, server: { url: 'https://api.mycompany.com/workflow-ai' } };

public onAIAssistCompleted(args: WorkflowAIAssistCompletedEventArgs): void {
    console.log('Generated workflow with', args.workflow.workflowSteps.length, 'steps');
}

public onAIAssistFailed(args: WorkflowAIAssistFailedEventArgs): void {
    console.error('AI Assist failed:', args.error);
}
```

## See also

* [Intercept requests](host-integration.md#intercept-requests)
* [Security considerations](security.md)
