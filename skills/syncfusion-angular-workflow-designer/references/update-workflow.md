# Add, Update, and Remove Workflow Items in Angular Workflow Designer

The Workflow Designer provides methods that change the workflow from code, without exporting and importing it. Each method works on steps, connections, and sticky notes, identified by their unique `id`.

| Method | Description |
|---|---|
| `addWorkflowItem` | Adds a step, connection, or sticky note to the workflow and returns `true` when it's added. |
| `updateWorkflowItem` | Changes the properties of an existing item and returns `true` when it's updated. |
| `removeWorkflowItem` | Removes an item, and the connections of a removed step, and returns `true` when it's removed. |

Each successful call triggers the `workflowChanged` event, whose `changeType` identifies the change, such as `StepAdded` or `ConnectionRemoved`. See [Edit-time events](host-integration.md#edit-time-events).

Component skeleton used by all examples below:

```ts
import { Component, ViewChild } from '@angular/core';
import { WorkflowDesignerComponent, WorkflowDesignerModule } from '@syncfusion/ej2-angular-workflow-designer';

@Component({
    imports: [WorkflowDesignerModule],
    standalone: true,
    selector: 'app-container',
    template: `
        <button type="button" (click)="addNotification()">Add notification</button>
        <ejs-workflowdesigner #workflow
            id="workflow"
            height="500px"></ejs-workflowdesigner>
    `
})
export class AppComponent {
    @ViewChild('workflow')
    public workflow?: WorkflowDesignerComponent;
    // methods below
}
```

## Add workflow items

The item type is detected from its properties:

* An object with a `stepType` is added as a step.
* An object with a `sourceStepId` and a `targetStepId` is added as a connection.
* Any other object is added as a sticky note.

Adds a Notify step after an existing step `approve`, connects it, and documents it with a sticky note:

```ts
public addNotification(): void {
    const designer = this.workflow;
    if (!designer) {
        return;
    }

    const added: boolean = designer.addWorkflowItem({
        id: 'notifyRequester',
        stepType: 'Notify',
        label: 'Notify requester',
        position: { x: 760, y: 200 },
        props: { channel: 'Email', to: 'requester@contoso.com', subject: 'Request approved', message: 'Your request was approved.' }
    });

    if (added) {
        designer.addWorkflowItem({ id: 'toNotify', sourceStepId: 'approve', sourcePort: 'approved', targetStepId: 'notifyRequester' });
        designer.addWorkflowItem({ id: 'notifyNote', content: 'Sends the approval email.', position: { x: 760, y: 80 } });
    }
}
```

Add a step before the connections that use it, because a connection is added only when both of its steps exist. New steps receive the values of [`getStepDefaults`](appearance.md#step-defaults), and new connections the values of [`getConnectionDefaults`](appearance.md#connection-defaults).

The method ignores the item and returns `false` when:

* The workflow is read-only.
* The `id` is missing, already used by another item, or contains characters other than letters, digits, `_`, and `-`. See [Identifier rules](workflow-steps.md#identifier-rules).
* A connection can't be added, for example because its source or target step doesn't exist.

> The method checks identifiers and connection endpoints only. Call `validateWorkflow` afterwards to check required settings and connection rules. See [Validation](validation.md).

## Update workflow items

| Argument | Type | Description |
|---|---|---|
| `id` | `string` | Specifies the identifier of the item to update. |
| `changes` | `Partial<WorkflowStep>`, `Partial<WorkflowConnection>`, or `Partial<WorkflowStickyNote>` | Specifies the properties to change. Properties that aren't included keep their values. |
| `silent` | `boolean` | Optional. When `true`, the `workflowChanged` event isn't triggered. The item is still updated. |

### Update a step

```ts
public updateOrder(): void {
    const designer = this.workflow;
    if (!designer) {
        return;
    }

    const updated: boolean = designer.updateWorkflowItem('getOrder', {
        label: 'Get order details',
        props: { method: 'GET', url: 'https://api.mycompany.com/orders/1' }
    });
    if (!updated) {
        console.error('The workflow item could not be updated.');
    }
}
```

> The update is shallow. A nested object, such as `props` or `position`, replaces the existing value instead of being merged. Include every nested value that you want to keep.

### Update a connection

```ts
designer.updateWorkflowItem('toApproved', { label: 'Approved', type: 'Straight' });
```

### Update a sticky note

```ts
designer.updateWorkflowItem('orderNote', {
    content: 'Orders are processed by the fulfillment team.',
    position: { x: 420, y: 180 }
});
```

### Update behavior

* **Return value:** `true` when updated; `false` when no item has the given identifier or the workflow is read-only.
* **Identifiers:** The `id` of an item can't be changed. An `id` included in `changes` is ignored.
* **Switch branches:** Renaming a branch of a Switch step while the workflow is idle also updates the connections that leave through that branch, so they stay attached to the renamed port.
* **During a run:** Updates are allowed, for example to change the settings of a step that hasn't run yet; the new settings are used when the run reaches the step. The structure can't change during a run, so `stepType` on a step and `sourceStepId`, `targetStepId`, and `sourcePort` on a connection are ignored. Updates made during a run aren't added to the undo history.

## Remove workflow items

Removing a step also removes every connection attached to it.

```ts
public removeNotification(): void {
    const designer = this.workflow;
    if (!designer) {
        return;
    }

    const removed: boolean = designer.removeWorkflowItem('notifyRequester');
}
```

Returns `false`, leaving the workflow unchanged, when the workflow is read-only, no item has the given identifier, or the removal is canceled.

## Respond to changes

Unless `silent` is set for an update, every successful call triggers `workflowChanged`:

* `changeType` identifies the kind of change, such as `StepAdded`, `StepModified`, or `ConnectionRemoved`.
* `affectedItem` contains the item that was added, changed, or removed.
* `changedProperties` lists the changed properties with their previous and new values, for updates.
* `workflow` contains a snapshot of the whole workflow after the change.

## See also

* [Workflow steps](workflow-steps.md)
* [Connections and ports](connections.md)
* [Import and export](import-export.md)
