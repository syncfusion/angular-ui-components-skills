# Expressions and the Variable Picker in Angular Workflow Designer

During a run, each step can read the data that earlier steps produced, such as the body of an API response or the values submitted in a form. Step settings refer to that data with expressions, which the Workflow Designer resolves just before the step runs. The variable picker in the property panel inserts the right expression for a value.

## Expression syntax

Expressions start with `$`, followed by the path of the value:

* **As a whole setting value:** `$.nodes["getOrder"].response.body.total`. A setting that contains only an expression keeps the value's type, such as a number or a list.
* **Inside text, in double braces:** `Order {{$.nodes["getOrder"].response.body.id}} has shipped`. The value is converted to text.
* **With special characters in a field name:** `$.nodes["orderForm"].response["Delivery date"]`. Use brackets and quotes for names that contain spaces or other special characters.

| Root | Description |
|---|---|
| `$.nodes["<stepId>"]` | Returns the result of an earlier step, identified by its `id`. Its `response` property holds the step output. The bracket form works for every valid identifier, including identifiers that contain hyphens. |
| `$.previousStep` | Returns the result of the step that ran just before the current step. |
| `$.loop` | Returns the current item, its index, the item count, and the whole list, for steps inside a Loop step and in Filter conditions. See [Loop](workflow-steps.md#loop). |
| `$.input` | Returns the input data of the run, which is also the response of the trigger step. See [Provide input data](#provide-input-data). |

## Use the variable picker

Settings that accept expressions have a variable picker button in the property panel. The picker shows only the data that the selected step can reach, and inserts the matching expression when the user selects a value.

| Card | Description | Inserted expression |
|---|---|---|
| A card for each earlier step, titled with the step name | Contains the response of that step, such as an API response, the submitted form values, the variables of a Set Variable step, or the payload of a webhook. | `$.nodes["<stepId>"].response...` |
| **Previous step response** | Contains the response of the step directly before the selected step. | `$.previousStep.response...` |
| **Loop** | Contains the current item, its index, the item count, and the whole list, for steps inside a Loop step. | `$.loop.currentItem`, `$.loop.index`, `$.loop.count`, `$.loop.all` |
| **Array item fields** | Contains the fields of the list items, for Filter and Sort steps. | `$.loop.currentItem...` |

Run the workflow once to fill the cards with real data. Until then, the cards show the fields known from step settings, such as form fields and Set Variable names.

A Notify step reading from an earlier step, a Set Variable step, and the previous step:

```ts
const notifyStep = {
    id: 'notify', stepType: 'Notify', label: 'Notify customer',
    props: {
        channel: 'Email',
        to: '{{$.nodes["getCustomer"].response.body.email}}',
        subject: 'Order {{$.nodes["setOrder"].response.orderId}}',
        message: 'Total: {{$.previousStep.response.body.total}}'
    }
};
```

## Provide input data

Pass input in the `input.response` property of the `context` argument of `runWorkflow`. The data becomes the response of the trigger step.

```ts
import { Component, ViewChild } from '@angular/core';
import { WorkflowDesignerComponent, WorkflowDesignerModule } from '@syncfusion/ej2-angular-workflow-designer';

@Component({
    imports: [WorkflowDesignerModule],
    standalone: true,
    selector: 'app-container',
    template: `
        <button type="button" (click)="runWithInput()">Run with input</button>
        <ejs-workflowdesigner #workflow id="workflow" height="500px"></ejs-workflowdesigner>
    `
})
export class AppComponent {
    @ViewChild('workflow')
    public workflow?: WorkflowDesignerComponent;

    public runWithInput(): void {
        // The workflow starts from a Manual Trigger step with the identifier 'start'.
        this.workflow?.runWorkflow({ input: { response: { orderId: 'SO-1001' } } });
        // A later step reads the value with {{$.nodes["start"].response.orderId}}.
    }
}
```

## Rules

* Expressions only read values. They can't call functions or change data.
* The `__proto__`, `prototype`, and `constructor` path segments are rejected, as are global names such as `window` and `document`.
* Values whose names look like secrets, such as `password`, `token`, or `apiKey`, are masked in the execution log.
* An expression that can't be resolved during a run produces an empty value, and the execution log reports it.
* The `validateWorkflow` method reports expressions with invalid syntax as `EXPRESSION_SYNTAX` errors.
