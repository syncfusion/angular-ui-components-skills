---
name: syncfusion-angular-workflow-designer
description: "Build, run, and customize visual workflows in Angular using the Syncfusion Workflow Designer (ejs-workflowdesigner, WorkflowDesignerModule). Trigger for requests involving Angular setup, loading workflow JSON, steps and custom steps, connections and ports, validation, in-browser execution and execution events, host integration (notify, custom steps, request interception), step templates, appearance defaults, localization, and accessibility."
metadata:
  author: "Syncfusion Inc"
  version: "34.1.29"
  category: "Data Visualization"
---

# Implementing Syncfusion Angular Workflow Designer

The Syncfusion Angular Workflow Designer (`ejs-workflowdesigner`, `WorkflowDesignerComponent`) is a visual editor for building, validating, and running workflows in the browser. Users add steps from a step palette, connect them on a canvas, configure them in a property panel, and run them while an execution log reports each step.

## When to Use This Skill

Use this skill when you need to:
- Add a Workflow Designer to an Angular application and load a workflow from JSON
- Connect steps through output ports (`true`/`false`, `approved`/`declined`, loop/done, switch branches)
- Run a workflow, and react to execution events and results
- Define custom steps and run them from application code
- Validate a workflow and handle import errors
- Handle notifications, intercept outgoing requests, and react to workflow changes
- Style steps and connections, or replace step content with a template
- Localize the designer, use right-to-left display, or support keyboard access

## Documentation and Navigation Guide

| Topic | Reference | Use when |
|-------|-----------|----------|
| Overview | [references/overview.md](references/overview.md) | Need a summary of what the designer does and how the topics fit together |
| Getting started | [references/getting-started.md](references/getting-started.md) | Installing, theming, adding the component, loading a workflow, destroying |
| User interface | [references/user-interface.md](references/user-interface.md) | Looking for toolbar, palette, property panel, execution log, RTL notes |
| Workflow steps | [references/workflow-steps.md](references/workflow-steps.md) | Need step properties, step types, identifier rules |
| Connections | [references/connections.md](references/connections.md) | Linking steps, choosing output ports, connection rules |
| Appearance | [references/appearance.md](references/appearance.md) | Default sizes, colors, icons, connector styles |
| Custom steps | [references/custom-steps.md](references/custom-steps.md) | Adding application-specific steps with fields |
| Step templates | [references/step-templates.md](references/step-templates.md) | Replacing step content with your own HTML |
| Execution | [references/execution.md](references/execution.md) | Running/stopping, results, events, speed, limits |
| Expressions | [references/expressions.md](references/expressions.md) | Reading earlier step data with `{{ }}` expressions |
| Validation | [references/validation.md](references/validation.md) | `validateWorkflow`, validation codes, import validation |
| Update workflow | [references/update-workflow.md](references/update-workflow.md) | Changing workflow items from code |
| Import and export | [references/import-export.md](references/import-export.md) | Saving and loading workflow JSON |
| Host integration | [references/host-integration.md](references/host-integration.md) | Notify, custom steps, request interception, edit-time events |
| Webhook trigger | [references/webhook-trigger.md](references/webhook-trigger.md) | Starting runs with `triggerWebhook` |
| AI Assist | [references/ai-assist.md](references/ai-assist.md) | Enabling AI Assist, Server/Direct modes, request format, events |
| Security | [references/security.md](references/security.md) | Credentials, secrets, request policy, AI connection mode |
| Localization | [references/localization.md](references/localization.md) | Translating text; full key table |
| Accessibility | [references/accessibility.md](references/accessibility.md) | Keyboard shortcuts and screen reader support |

## Quick Start

```bash
npm install @syncfusion/ej2-angular-workflow-designer @syncfusion/ej2-tailwind3-theme --save
```

```css
/* src/styles.css */
@import "../node_modules/@syncfusion/ej2-tailwind3-theme/styles/workflow-designer/index.css";
```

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

Load a workflow with the `loadWorkflow` method (workflow JSON with `schemaVersion: '1.0'`, `workflowSteps`, `workflowConnections`); see [references/getting-started.md](references/getting-started.md).

## Common Patterns

- Get the instance with `@ViewChild('workflow') workflow?: WorkflowDesignerComponent` and a `#workflow` template reference, then call `loadWorkflow`, `runWorkflow`, `validateWorkflow`, `saveWorkflow`.
- Types such as `WorkflowExecutionResult` are imported from `@syncfusion/ej2-workflow-designer` (`import type`).
- After assigning a callback property at run time (for example `getConnectionDefaults`), call `designer.dataBind()`.
- Call `destroy()` (after `saveWorkflow()` if the workflow must be kept) when the designer is no longer needed.
- Events bind with Angular syntax, for example `(workflowChanged)="onWorkflowChanged($event)"`.

## Generation checklist

- Form choice field `options` are `{ label, value }` (not strings, not `{ text, value }`; only custom step fields use `text`).
- Match `valueType` to the real field type; write numbers as numbers (`value: 5`, not `'5'`).
- `DropDown` returns a string and `CheckBoxes` an array of strings; use `valueType: 'String'` or `'Array'` (`ArrayContains`) for them, or a `Number` field for numeric comparison.
- Connect Condition ports `true` and `false` (Approve: `approved` and `declined`).
- Call `validateWorkflow()` before running; condition type errors (`CONDITION_TYPE_MISMATCH`, `CONDITION_INVALID_VALUE`) appear only at run time.
- Details: [references/workflow-steps.md](references/workflow-steps.md).

## Next Steps

1. Read the getting started guide
2. Learn connections and execution
3. Add validation and host integration
4. Customize appearance, templates, and localization as needed
