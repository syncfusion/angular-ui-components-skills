# Custom Steps in Angular Workflow Designer

Custom steps add application-specific work to the step palette. Each definition has its own label, icon, and fields, configured in the property panel. When one runs, the designer triggers `customStepRequested`; your app does the work and returns the result.

## Define a custom step

Add definitions to `stepPaletteSettings.customSteps`. They appear in the **Custom** category (hidden when none are provided).

```ts
import { Component } from '@angular/core';
import { WorkflowDesignerModule } from '@syncfusion/ej2-angular-workflow-designer';

@Component({
    imports: [WorkflowDesignerModule],
    standalone: true,
    selector: 'app-container',
    template: `<ejs-workflowdesigner id="workflow" height="500px" [stepPaletteSettings]="palette"></ejs-workflowdesigner>`
})
export class AppComponent {
    public palette = {
        customSteps: [{
            id: 'credit-check',
            label: 'Credit check',
            description: 'Checks a credit score',
            appearance: { iconCss: 'e-icons e-check' },
            fields: [
                { key: 'customerId', label: 'Customer ID', type: 'TextBox', required: true },
                { key: 'minScore', label: 'Minimum score', type: 'NumericTextBox', defaultValue: 600, validation: { min: 300, max: 850 } }
            ]
        }]
    };
}
```

`WorkflowCustomStepDefinition`:

| Property | Type | Default | Description |
|---|---|---|---|
| `id` | `string` | `''` | Stable identifier; unique in `customSteps`; stored in `customStepId` of every created step, so don't change it after workflows are saved. |
| `label` | `string` | `''` | Palette label and default label of new steps. |
| `description` | `string` | `''` | Tooltip in the step palette. |
| `fields` | `WorkflowCustomFieldDefinition[]` | `[]` | Fields filled in the property panel. |
| `size` | `WorkflowSize` | `{}` | `width`/`height` of new steps; default size if unset. |
| `appearance` | `WorkflowStepAppearance` | `{}` | Colors and icon of new steps; set `appearance.iconCss` to an icon CSS class. See [appearance.md](appearance.md#appearance-properties). |

## Fields

Each field's value is stored in the step's `props` under its `key`.

| Property | Type | Default | Description |
|---|---|---|---|
| `key` | `string` | `''` | Name in `props`; unique in the definition. |
| `label` | `string` | `''` | Label above the field. |
| `type` | `WorkflowCustomFieldType` | `'TextBox'` | Input type (below). |
| `defaultValue` | `any` | `null` | Value when a step is created. |
| `required` | `boolean` | `false` | User must provide a value. |
| `disabled` | `boolean` | `false` | Dimmed, can't be focused or changed. |
| `placeholder` | `string` | `''` | Hint text when empty. |
| `description` | `string` | `''` | Help text, e.g. expected format. |
| `options` | `WorkflowCustomFieldOption[]` | `[]` | Choices of `DropDownList` / `RadioButton`, each `{ text, value }`. |
| `validation` | `WorkflowCustomFieldValidation` | `{}` | `minLength`, `maxLength` (text); `min`, `max` (numbers); `regex`. |

Field types: `'TextBox'`, `'TextArea'`, `'NumericTextBox'`, `'DropDownList'`, `'DatePicker'`, `'DateTimePicker'`, `'CheckBox'`, `'RadioButton'`.

N> `validation` rules are checked in the property panel and by `validateWorkflow`; invalid values also prevent the step from running.

## Run a custom step

Handle `customStepRequested`: identify the definition with `args.step.customStepId`, read `args.step.props` (expressions already resolved), then call `args.complete(result)` or `args.fail(error)`. The value passed to `complete` becomes the step response, readable by later steps through expressions.

```ts
import type { WorkflowCustomStepRequestedEventArgs } from '@syncfusion/ej2-workflow-designer';

public onCustomStepRequested(args: WorkflowCustomStepRequestedEventArgs): void {
    if (args.step.customStepId === 'credit-check') {
        args.complete({ score: 720, passed: true });
    } else {
        args.fail(new Error('Unknown custom step'));
    }
}
```
```html
<ejs-workflowdesigner id="workflow" (customStepRequested)="onCustomStepRequested($event)"></ejs-workflowdesigner>
```

## Limitations

- **Sensitive values:** field values are saved and exported as entered. Don't use fields for secrets; resolve secrets in your handler.

## See also

- [host-integration.md](host-integration.md)
- [appearance.md](appearance.md)
- [workflow-steps.md](workflow-steps.md)
