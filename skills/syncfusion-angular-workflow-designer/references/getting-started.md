# Getting Started with Angular Workflow Designer

## Prerequisites

Git, Node.js (latest LTS recommended), Visual Studio Code.

## Dependencies

`@syncfusion/ej2-workflow-designer` depends on (installed automatically): `ej2-base`, `ej2-diagrams`, `ej2-buttons`, `ej2-inputs`, `ej2-dropdowns`, `ej2-calendars`, `ej2-navigations`, `ej2-popups`, `ej2-interactive-chat`.

## Set up

```bash
npm install -g @angular/cli
ng new my-workflow-app
cd my-workflow-app
npm install @syncfusion/ej2-angular-workflow-designer --save
npm install @syncfusion/ej2-tailwind3-theme --save
```

Add to `src/styles.css`:

```css
@import "../node_modules/@syncfusion/ej2-tailwind3-theme/styles/workflow-designer/index.css";
```

`workflow-designer/index.css` includes the styles of every control the designer uses. For another theme, replace the theme package name (for example `ej2-fluent2-theme`).

## Add the component

Import `WorkflowDesignerModule`, add it to the standalone component's `imports`, use selector `ejs-workflowdesigner`.

```ts
import { Component } from '@angular/core';
import { WorkflowDesignerModule } from '@syncfusion/ej2-angular-workflow-designer';

@Component({
    selector: 'app-root',
    standalone: true,
    imports: [WorkflowDesignerModule],
    template: `<ejs-workflowdesigner id="workflow" width="100%" height="640px"></ejs-workflowdesigner>`
})
export class App {}
```

`width` and `height` accept a number of pixels or any CSS length; both default to `'100%'`. The component selector must match the root element in `src/index.html` (commonly `<app-root>`).

## Load a workflow

A workflow is a JSON object with steps, connections, and optional sticky notes. Call `loadWorkflow`.

```ts
import { Component, ViewChild } from '@angular/core';
import { WorkflowDesignerComponent, WorkflowDesignerModule } from '@syncfusion/ej2-angular-workflow-designer';
import type { WorkflowImportError } from '@syncfusion/ej2-workflow-designer';

type WorkflowInput = Parameters<WorkflowDesignerComponent['loadWorkflow']>[0];

@Component({
    imports: [WorkflowDesignerModule],
    standalone: true,
    selector: 'app-container',
    template: `<ejs-workflowdesigner #workflow id="workflow" width="100%" height="640px" (created)="onCreated()"></ejs-workflowdesigner>`
})
export class AppComponent {
    @ViewChild('workflow')
    public workflow?: WorkflowDesignerComponent;

    public paidExpression: string = '{' + '{$.previousStep.response.body.paid}' + '}';

    public workflowDefinition: WorkflowInput = {
        schemaVersion: '1.0',
        id: 'order-check',
        name: 'Order check',
        workflowSteps: [
            { id: 'start', stepType: 'ManualTrigger', label: 'Start', position: { x: 100, y: 200 } },
            { id: 'getOrder', stepType: 'ApiRequest', label: 'Get order', position: { x: 340, y: 200 },
              props: { method: 'GET', url: 'https://example.com/api/orders/1' } },
            { id: 'isPaid', stepType: 'Condition', label: 'Is paid?', position: { x: 580, y: 200 },
              props: { conditions: [{ field: this.paidExpression, valueType: 'Boolean', operator: 'IsTrue' }] } },
            { id: 'done', stepType: 'End', label: 'Done', position: { x: 820, y: 120 } },
            { id: 'remind', stepType: 'Notify', label: 'Send reminder', position: { x: 820, y: 280 },
              props: { channel: 'Email', to: 'customer@example.com', message: 'Your order is awaiting payment.' } }
        ],
        workflowConnections: [
            { id: 'c1', sourceStepId: 'start', targetStepId: 'getOrder' },
            { id: 'c2', sourceStepId: 'getOrder', targetStepId: 'isPaid' },
            { id: 'c3', sourceStepId: 'isPaid', sourcePort: 'true', targetStepId: 'done' },
            { id: 'c4', sourceStepId: 'isPaid', sourcePort: 'false', targetStepId: 'remind' }
        ]
    };

    public onCreated(): void {
        this.workflow?.loadWorkflow(this.workflowDefinition).catch((error: WorkflowImportError) => {
            console.error(error.code, error.message);
        });
    }
}
```

- `schemaVersion`: keep `'1.0'` (the value **Export** writes). A workflow without a supported schema version isn't imported.
- `workflowSteps`: each step has `id`, `stepType`, `label`, `position`; `props` holds settings (e.g. `method`, `url` of `ApiRequest`). See [workflow-steps.md](workflow-steps.md).
- `workflowConnections`: `sourcePort` selects the output port (`true`/`false` on `Condition`); defaults to `output`. See [connections.md](connections.md).
- Expressions such as `{{$.previousStep.response.body.paid}}` read earlier step data. See [expressions.md](expressions.md).

## Run

`npm start`, then click **Execute** in the toolbar or press <kbd>Ctrl</kbd> + <kbd>Enter</kbd>; the execution log shows each step's result. A placeholder URL makes an `ApiRequest` step fail; use an API that returns JSON and allows CORS for a full run.

## Destroy

`destroy()` stops any active run, removes the designer, and releases resources. Call `saveWorkflow()` first to keep the workflow.

```ts
import { Component, ViewChild } from '@angular/core';
import { WorkflowDesignerComponent, WorkflowDesignerModule } from '@syncfusion/ej2-angular-workflow-designer';

@Component({
    imports: [WorkflowDesignerModule],
    standalone: true,
    selector: 'app-container',
    template: `
        <button type="button" (click)="destroyDesigner()">Destroy designer</button>
        <ejs-workflowdesigner #workflow id="workflow" height="500px"></ejs-workflowdesigner>
    `
})
export class AppComponent {
    @ViewChild('workflow')
    public workflow?: WorkflowDesignerComponent;

    public destroyDesigner(): void {
        const designer = this.workflow;
        if (!designer) { return; }
        const json: string = designer.saveWorkflow();
        designer.destroy();
    }
}
```

## See also

- [workflow-steps.md](workflow-steps.md)
- [connections.md](connections.md)
- [execution.md](execution.md)
- [user-interface.md](user-interface.md)
