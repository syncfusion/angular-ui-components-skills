# Import and Export in Angular Workflow Designer

Workflows are saved and loaded as JSON. A workflow contains the `id`, `name`, `workflowSteps`, `workflowConnections`, and `stickyNotes` properties. Exported JSON also contains a `schemaVersion` value that identifies its format; keep it unchanged when you store the JSON.

## Export

The `saveWorkflow` method returns the current workflow as a JSON string.

```ts
import { Component, ViewChild } from '@angular/core';
import { WorkflowDesignerComponent, WorkflowDesignerModule } from '@syncfusion/ej2-angular-workflow-designer';

@Component({
    imports: [WorkflowDesignerModule],
    standalone: true,
    selector: 'app-container',
    template: `
        <button type="button" (click)="saveWorkflow()">Export workflow</button>
        <ejs-workflowdesigner #workflow
            id="workflow"
            height="500px"></ejs-workflowdesigner>
    `
})
export class AppComponent {
    @ViewChild('workflow')
    public workflow?: WorkflowDesignerComponent;

    public saveWorkflow(): void {
        const designer = this.workflow;
        if (!designer) {
            return;
        }

        const json: string = designer.saveWorkflow();
        // myApi stands for your application's save endpoint.
        myApi.save(json);
    }
}
```

Users can also download the workflow as a JSON file with the **Export** toolbar command or <kbd>Ctrl</kbd> + <kbd>S</kbd>.

### Values removed on export

* **AI steps:** The `apiKey` setting. In `'Direct'` mode, users must enter the key again after an import.
* **API Request and Notify steps:** The values of request headers that normally carry credentials: `Authorization`, `Proxy-Authorization`, `Cookie`, `X-API-Key`, `API-Key`, `X-Auth-Token`, and any header whose name contains `secret`, `token`, or `password`. The header names are kept.

The credential name in the `authRef` setting is kept, because it isn't a secret.

> Other settings are exported as entered. Don't type secrets into other fields, such as the fields of [custom steps](custom-steps.md); add credentials in your application instead.

## Import

The `loadWorkflow` method replaces the current workflow with one loaded from a JSON string, a workflow object, or a `File`. It returns a promise that resolves when the workflow is loaded.

```ts
import { Component, ViewChild } from '@angular/core';
import { WorkflowDesignerComponent, WorkflowDesignerModule } from '@syncfusion/ej2-angular-workflow-designer';
import type { WorkflowImportError } from '@syncfusion/ej2-workflow-designer';

@Component({
    imports: [WorkflowDesignerModule],
    standalone: true,
    selector: 'app-container',
    template: `
        <input type="file" (change)="onFileChange($event)" />
        <ejs-workflowdesigner #workflow id="workflow" height="500px"></ejs-workflowdesigner>
    `
})
export class AppComponent {
    @ViewChild('workflow')
    public workflow?: WorkflowDesignerComponent;

    public onFileChange(event: Event): void {
        const designer = this.workflow;
        const file: File | undefined = (event.target as HTMLInputElement).files?.[0];
        if (designer && file) {
            designer.loadWorkflow(file).catch((error: WorkflowImportError) => {
                console.error(error.code, error.message);
            });
        }
    }
}
```

Users can also import with the **Import** toolbar command or <kbd>Ctrl</kbd> + <kbd>O</kbd>.

On success, any active run is stopped, the workflow is replaced, the canvas is fitted to the page, and `workflowChanged` is triggered with the `WorkflowImported` change type. On failure, the promise rejects with a `WorkflowImportError` and the current workflow is left unchanged.

| Code | Description |
|---|---|
| `IMPORT_INVALID_JSON` | The input isn't valid JSON. |
| `IMPORT_TOO_LARGE` | The file or JSON is larger than 5 MB. |
| `IMPORT_UNSUPPORTED_VERSION` | The JSON doesn't have a supported `schemaVersion` value. Workflows exported by the Workflow Designer always have one. |
| `IMPORT_IDS` | A step, connection, or sticky note has an empty or duplicated identifier. |
| `IMPORT_INVALID` | The JSON doesn't have the shape of a workflow, for example `workflowSteps` isn't an array. |
| `IMPORT_INVALID_STRUCTURE` | The workflow has a structural error, such as a cycle. The `messages` property of the error lists the problems. See [Validation on import](validation.md#validation-on-import). |

> To change one step, connection, or sticky note after loading, use [Add, update, and remove workflow items](update-workflow.md) instead of re-importing.

## See also

* [Validation](validation.md)
* [Security considerations](security.md)
