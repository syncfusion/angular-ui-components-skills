# Customize the User Interface in Angular Workflow Designer

Show, hide, and configure the top toolbar, canvas toolbar, step palette, property panel, and execution log. You can also configure canvas behavior, size, and right-to-left display. The canvas itself is always displayed.

All snippets below are fields of the `AppComponent` class, bound in the template of `<ejs-workflowdesigner #workflow id="workflow" height="500px" ...>` (standalone component importing `WorkflowDesignerModule`).

## Top toolbar

`toolbarSettings`:

| Property | Type | Default | Description |
|---|---|---|---|
| `visible` | `boolean` | `true` | Specifies whether the top toolbar is displayed. |
| `items` | `WorkflowToolbarItem[]` | `['Undo', 'Redo', 'Layout', 'Run', 'ReadOnly', 'Export', 'Import']` | Specifies the commands to display. |

Commands always appear in the order shown below, regardless of the array order.

| Command | Description |
|---|---|
| `'Run'` | Runs the workflow from its trigger. While a workflow runs, it's replaced by **Stop**, which ends the run. |
| `'Layout'` | Arranges all steps automatically into a readable left-to-right layout. |
| `'ReadOnly'` | Switches the workflow between editable and read-only states. |
| `'Undo'` | Reverts the most recent change on the canvas. |
| `'Redo'` | Reapplies the most recently undone change. |
| `'Import'` | Opens a JSON file and replaces the current workflow with it. |
| `'Export'` | Downloads the current workflow as a JSON file. |

```ts
// template: [toolbarSettings]="toolbarSettings"
public toolbarSettings: WorkflowDesignerComponent['toolbarSettings'] = { visible: true, items: ['Run', 'Undo', 'Redo', 'Export'] };
```

## Canvas toolbar

Floats at the bottom of the canvas. `canvasToolbarSettings`:

| Property | Type | Default | Description |
|---|---|---|---|
| `visible` | `boolean` | `true` | Specifies whether the canvas toolbar is displayed. |
| `items` | `WorkflowCanvasToolbarItem[]` | All commands | Specifies the commands to display. |

| Command | Description |
|---|---|
| `'AddStep'` | Opens the step palette so that the user can add a step. |
| `'AddStickyNote'` | Adds a sticky note to the canvas. |
| `'Select'` | Switches to the selection tool, which selects and moves items. |
| `'Pan'` | Switches to the pan tool, which scrolls the canvas by dragging. |
| `'ZoomOut'` | Decreases the zoom level. |
| `'ZoomIn'` | Increases the zoom level. |
| `'FitToPage'` | Zooms and scrolls the canvas so that the whole workflow is visible. |
| `'ResetZoom'` | Restores the zoom level to 100%. |
| `'Clear'` | Removes all steps, connections, and sticky notes after the user confirms. |

```ts
// template: [canvasToolbarSettings]="canvasToolbarSettings"
public canvasToolbarSettings: WorkflowDesignerComponent['canvasToolbarSettings'] = { items: ['AddStep', 'ZoomOut', 'ZoomIn', 'FitToPage'] };
```

## Step palette

Opens when the user adds a step (the `AddStep` command or a step's add handle) and is collapsed otherwise. `stepPaletteSettings`:

| Property | Type | Default | Description |
|---|---|---|---|
| `visible` | `boolean` | `true` | Specifies whether users can add steps. When `false`, the step palette isn't available and the `AddStep` command is disabled. |
| `triggerSteps` | `WorkflowTriggerStepType[]` | `undefined` | Trigger steps listed: `ManualTrigger`, `ScheduledTrigger`, `WebhookTrigger`, `FormInputTrigger`. When not set, all are listed. An empty array hides the category. |
| `actionSteps` | `WorkflowActionStepType[]` | `undefined` | Action steps listed: `SetVariable`, `Filter`, `Sort`, `ApiRequest`. An empty array hides the category. |
| `flowSteps` | `WorkflowFlowStepType[]` | `undefined` | Flow steps listed: `Delay`, `Condition`, `Switch`, `Loop`. An empty array hides the category. |
| `humanSteps` | `WorkflowHumanStepType[]` | `undefined` | Human steps listed: `Approve`, `Notify`. An empty array hides the category. |
| `aiSteps` | `WorkflowAIStepType[]` | `undefined` | AI steps listed: `AI`. An empty array hides the category. |
| `outputSteps` | `WorkflowOutputStepType[]` | `undefined` | Output steps listed: `Formatter`, `End`. An empty array hides the category. |
| `customSteps` | `WorkflowCustomStepDefinition[]` | `empty array` | Application-defined steps listed in the **Custom** category. The category is hidden when none is defined. |

See [Custom steps](custom-steps.md).

```ts
// template: [stepPaletteSettings]="stepPaletteSettings"
public stepPaletteSettings: WorkflowDesignerComponent['stepPaletteSettings'] = {
    triggerSteps: ['ManualTrigger', 'FormInputTrigger'],
    aiSteps: []
};
```

> The category settings only change what users can add. Steps of a hidden type that are already in a workflow, or loaded with `loadWorkflow`, are still displayed and run.

### Show the step palette from code

`toggleStepPalette(show?: boolean)` opens or closes the palette. Without an argument it switches the state; `true` opens, `false` closes. Only visibility changes; the workflow, selection, zoom, and scroll position are kept.

```ts
@ViewChild('workflow')
public workflow?: WorkflowDesignerComponent;

public addStep(): void {
    const designer = this.workflow;
    if (!designer) {
        return;
    }

    designer.toggleStepPalette(true);
}
```

Calling it with the current state has no effect. Opening also has no effect while the workflow is read-only or running, or when `stepPaletteSettings.visible` is `false`.

## Property panel

`propertyPanelSettings`:

| Property | Type | Default | Description |
|---|---|---|---|
| `visible` | `boolean` | `true` | Specifies whether the property panel is available. When `false`, it never opens, which suits a viewer. |
| `openOnStepSelection` | `boolean` | `false` | Specifies whether the panel opens when the user selects a step with a single click. When `false`, the user double-clicks a step or connection, or presses <kbd>Enter</kbd>. Once open, it follows the selection. |

```ts
public propertyPanelSettings: WorkflowDesignerComponent['propertyPanelSettings'] = { openOnStepSelection: true };
```

> Selecting a sticky note doesn't open the property panel. Users edit a sticky note directly on the canvas.

## Execution log

Docked below the canvas; lists progress, status, input, and output of each step, and users can select a row to inspect the data. It's collapsed initially; users can expand, search, and clear it. `executionLogSettings`:

| Property | Type | Default | Description |
|---|---|---|---|
| `visible` | `boolean` | `true` | Specifies whether the execution log is displayed. When `false`, runs still work and the [execution events](execution.md#execution-events) are still triggered. |

```ts
public executionLogSettings: WorkflowDesignerComponent['executionLogSettings'] = { visible: false };
```

> Changing `executionLogSettings` after the designer is rendered rebuilds the log, so entries from earlier runs are cleared.

## Canvas

`canvasSettings`:

| Property | Type | Default | Description |
|---|---|---|---|
| `tool` | `WorkflowTool` | `'SingleSelect'` | Active canvas tool. `'SingleSelect'` selects one item at a time, `'MultipleSelect'` allows several, `'ZoomPan'` scrolls by dragging. |
| `minZoom` | `number` | `0.2` | Smallest zoom level, where `1` is 100%. |
| `maxZoom` | `number` | `30` | Largest zoom level, where `1` is 100%. |
| `showGridLines` | `boolean` | `true` | Specifies whether grid lines are drawn. |
| `readonly` | `boolean` | `false` | Users can't edit or import a workflow, but can still run and export it. Also locks the property panel and the editing commands of both toolbars. The `ReadOnly` toolbar command toggles it. |

A read-only viewer without grid lines, toolbar, or step palette:

```ts
public canvasSettings: WorkflowDesignerComponent['canvasSettings'] = { readonly: true, showGridLines: false };
public toolbarSettings: WorkflowDesignerComponent['toolbarSettings'] = { visible: false };
public stepPaletteSettings: WorkflowDesignerComponent['stepPaletteSettings'] = { visible: false };
```

## Sticky notes

Sticky notes document the canvas. They are saved with the workflow and never run. Text supports basic Markdown: headings, bold, italic, inline code, and bulleted lists.

Users add a note with the **Sticky Note** canvas command or <kbd>Shift</kbd> + <kbd>S</kbd>, and double-click a note to edit it. To add one from code, see [Add workflow items](update-workflow.md#add-workflow-items).

## Dimensions

`width` and `height` default to `'100%'`.

* A number is treated as pixels (`640` = `'640px'`).
* A string is a CSS length, such as `'800px'`, `'100%'`, or `'80vh'`.

> With a percentage height, make sure the parent element has a height.

## Right-to-left rendering

Set `enableRtl` to `true` to mirror toolbars, panels, and dialogs. To translate text as well, see [Localization](localization.md).

```html
<ejs-workflowdesigner #workflow id="workflow" height="500px" [enableRtl]="true"></ejs-workflowdesigner>
```

## See also

* [Customize step appearance](appearance.md)
* [Step templates](step-templates.md)
* [Custom steps](custom-steps.md)
