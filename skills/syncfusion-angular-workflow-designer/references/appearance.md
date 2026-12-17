# Customize Step Appearance in Angular Workflow Designer

Step defaults and connection defaults change how steps and connections look without changing workflow logic. Both are callbacks: each receives a copy of a step or connection and returns it with defaults set.

## Step defaults (`getStepDefaults`)

Assigns default `size` and `appearance` to every step (user-added, `loadWorkflow`, `addWorkflowItem`). Only `size` and `appearance` of the returned step are read.

```ts
import type { WorkflowStep } from '@syncfusion/ej2-workflow-designer';

public getStepDefaults = (step: WorkflowStep): WorkflowStep => {
    step.size = { width: 220, height: 80 };
    step.appearance = { fill: '#EEF2FF', strokeColor: '#4F46E5' };
    return step;
};
```
```html
<ejs-workflowdesigner id="workflow" [getStepDefaults]="getStepDefaults"></ejs-workflowdesigner>
```

### `appearance` (`WorkflowStepAppearance`)

| Property | Type | Default | Description |
|---|---|---|---|
| `fill` | `string` | `''` | Background color of the step. |
| `strokeColor` | `string` | `''` | Border color. |
| `strokeWidth` | `number` | `1` | Border width in pixels. |
| `textColor` | `string` | `''` | Color of the step text. |
| `iconCss` | `string` | `''` | CSS class of the step icon; replaces the built-in icon. |

`size` (`WorkflowSize`) has `width` and `height` in pixels. Set it when content needs room, e.g. with a [step template](step-templates.md).

## Connection defaults (`getConnectionDefaults`)

Assigns default `type`, `style`, `sourceDecorator`, and `targetDecorator` to connections.

| Value | Description |
|---|---|
| `type` | `'Straight'`, `'Orthogonal'`, or `'Bezier'`. |
| `style` | Line colors with `strokeColor` and `strokeWidth`. |
| `sourceDecorator` | Shape where the connection starts: `'None'`, `'Arrow'`, `'OpenArrow'`, `'Circle'`, or `'Diamond'`. |
| `targetDecorator` | Shape where it ends; same values. |

Style by port, e.g. color the `true`/`false` branches of Condition steps differently, using the connection's `sourcePort`. The following draws curved connections with an arrowhead, green for `true` and orange for `false`.

```ts
import type { WorkflowConnection } from '@syncfusion/ej2-workflow-designer';

public getConnectionDefaults = (connection: WorkflowConnection): WorkflowConnection => {
    connection.type = 'Bezier';
    connection.targetDecorator = 'Arrow';
    const color = connection.sourcePort === 'true' ? '#16A34A'
        : connection.sourcePort === 'false' ? '#EA580C' : '#64748B';
    connection.style = { strokeColor: color, strokeWidth: 2 };
    return connection;
};
```
```html
<ejs-workflowdesigner id="workflow" [getConnectionDefaults]="getConnectionDefaults"></ejs-workflowdesigner>
```

N> During a run, followed connections are highlighted; the highlight takes priority while displayed.

## Default behavior

- **Precedence:** values set on the item win over defaults; defaults win over built-in values (a saved connection `type` isn't replaced).
- **Saved values:** resolved step defaults are written to steps and exported; callbacks are never saved.
- **Changing callbacks:** assigning a new callback after render re-evaluates values from the previous callback; values set on items are kept.

```ts
import { Component, ViewChild } from '@angular/core';
import { WorkflowDesignerComponent, WorkflowDesignerModule } from '@syncfusion/ej2-angular-workflow-designer';
import type { WorkflowConnection } from '@syncfusion/ej2-workflow-designer';

@Component({
    imports: [WorkflowDesignerModule],
    standalone: true,
    selector: 'app-container',
    template: `
        <button type="button" (click)="useStraightConnections()">Use straight connections</button>
        <ejs-workflowdesigner #workflow id="workflow" height="500px"></ejs-workflowdesigner>
    `
})
export class AppComponent {
    @ViewChild('workflow')
    public workflow?: WorkflowDesignerComponent;

    public useStraightConnections(): void {
        const designer = this.workflow;
        if (!designer) { return; }
        designer.getConnectionDefaults = (connection: WorkflowConnection): WorkflowConnection => {
            connection.type = 'Straight';
            return connection;
        };
        designer.dataBind();
    }
}
```

## Custom step appearance

Custom step definitions have their own `size` and `appearance`, applied to new steps. See [custom-steps.md](custom-steps.md#define-a-custom-step).

## See also

- [step-templates.md](step-templates.md)
- [connections.md](connections.md)
- [user-interface.md](user-interface.md)
