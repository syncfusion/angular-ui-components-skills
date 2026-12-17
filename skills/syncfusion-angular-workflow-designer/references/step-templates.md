# Step Templates in Angular Workflow Designer

A step template replaces the built-in content of every step with your HTML (assignee, due date, progress bar, brand design). The designer still owns the node, ports, connections, selection, dragging, and resizing.

## Define a step template

Set `stepTemplate` to either:
- **A function** receiving the template arguments and returning an HTML string or `HTMLElement`.
- **An HTML string**, which may include `${step.label}` and `${state}` (replaced with the step label and execution state).

`WorkflowStepTemplateArgs`:

| Property | Type | Description |
|---|---|---|
| `step` | `WorkflowStep` | Step being rendered with latest `label`, `props`, `customProps`, size, appearance. |
| `state` | `WorkflowStepState` | `'Idle'` before it runs, `'Running'` while running, `'Completed'` or `'Failed'` after. |

```ts
import type { WorkflowStepTemplateArgs } from '@syncfusion/ej2-workflow-designer';

public stepTemplate = (args: WorkflowStepTemplateArgs): HTMLElement => {
    const root = document.createElement('div');
    root.className = 'my-step';
    root.textContent = args.step.label + ' - ' + args.step.stepType + ' - ' + args.state;
    return root;
};
```
```html
<ejs-workflowdesigner id="workflow" [stepTemplate]="stepTemplate"></ejs-workflowdesigner>
```

Content fills the step node; style it with your own CSS classes and set size with [`getStepDefaults`](appearance.md#step-defaults-getstepdefaults) so it fits.

N> Build content with `textContent`, or escape values before inserting into an HTML string. Labels and settings are user-entered and can contain HTML.

## Refresh the template

The template re-renders automatically when a step's settings, size, or appearance change and when its execution state changes. For content depending on something the designer doesn't track (selected step, app data), call `refreshStepTemplate`: pass a step id to refresh that step, or no arguments to refresh all.

The following highlights the selected step by refreshing the previously selected step and the newly selected one.

```ts
import type { WorkflowStepTemplateArgs, WorkflowStep, WorkflowSelectionChangedEventArgs } from '@syncfusion/ej2-workflow-designer';

public selectedStepId: string = '';

public stepTemplate = (args: WorkflowStepTemplateArgs): HTMLElement => {
    const card: HTMLElement = document.createElement('div');
    card.className = 'step-card' + (args.step.id === this.selectedStepId ? ' is-selected' : '');
    card.textContent = args.step.label;
    return card;
};

public applyStepDefaults = (step: WorkflowStep): WorkflowStep => {
    step.size = { width: 220, height: 96 };
    return step;
};

public onSelectionChanged(args: WorkflowSelectionChangedEventArgs): void {
    const designer = this.workflow;
    if (!designer) { return; }
    const previous: string = this.selectedStepId;
    this.selectedStepId = args.selectedItem && (args.selectedItem as { stepType?: string }).stepType ? args.selectedItem.id : '';
    if (previous) { designer.refreshStepTemplate(previous); }
    if (this.selectedStepId) { designer.refreshStepTemplate(this.selectedStepId); }
}
```
```html
<ejs-workflowdesigner #workflow id="workflow" [stepTemplate]="stepTemplate" [getStepDefaults]="applyStepDefaults" (selectionChanged)="onSelectionChanged($event)"></ejs-workflowdesigner>
```

## Behavior and limitations

- **Applies to every step**, including triggers and custom steps. Vary content by checking `args.step.stepType` or `args.step.customStepId`.
- **Not saved:** part of designer configuration, not exported JSON.

## See also

- [appearance.md](appearance.md)
- [custom-steps.md](custom-steps.md)
