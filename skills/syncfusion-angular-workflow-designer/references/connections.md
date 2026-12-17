# Connections and Ports in Angular Workflow Designer

A connection links an output port of one step to the input port of another and defines run order: a run starts at a trigger and follows connections. Each is a `WorkflowConnection` in the workflow's `workflowConnections` array.

| Property | Type | Description |
|---|---|---|
| `id` | `string` | Unique identifier. See [Identifier rules](workflow-steps.md#identifier-rules). |
| `sourceStepId` | `string` | Step the connection starts from. |
| `targetStepId` | `string` | Step the connection ends at. |
| `sourcePort` | `string` | Output port it leaves from, such as `'true'` on a Condition step. Defaults to `'output'`. |
| `label` | `string` | Text displayed on the connection. |
| `type` | `WorkflowConnectionType` | `'Straight'`, `'Orthogonal'`, or `'Bezier'`. Defaults to `'Orthogonal'`. |

Colors and arrowheads: [appearance.md](appearance.md#connection-defaults).

## Input port

Every step except a trigger has exactly one input port; you choose only `targetStepId`. Triggers have no input port.

## Output ports

| Step type | Output ports |
|---|---|
| `Condition` | `true` and `false`. |
| `Switch` | One port per branch name, plus the port named by `defaultBranch` (`default` unless changed). |
| `Loop` | `loop` (once per item) and `done` (after the last item). |
| `Approve` | `approved` and `declined`. |
| `End` | None. |
| All other steps | `output`. |

```ts
workflowConnections: [
    { id: 'c1', sourceStepId: 'check', targetStepId: 'paid', sourcePort: 'true', label: 'Paid' },
    { id: 'c2', sourceStepId: 'check', targetStepId: 'unpaid', sourcePort: 'false', label: 'Unpaid' }
]
```

## Create connections interactively

Users use the add handle of an output port, or the insert handle of an existing connection, to add a step from the palette; connections are created with it. From code use [`addWorkflowItem`](update-workflow.md#add-workflow-items).

## Connection rules

- **One connection per output port.** Chain steps to do several things.
- **No connections into triggers.**
- **No self-connections or duplicates.**
- **Valid endpoints and ports:** both ends must exist and the port must be supported by the source step.
- **No cycles:** use a [Loop](workflow-steps.md#loop) step to repeat.

A workflow that breaks a rule can't run; [validation.md](validation.md) lists each problem.

N> On import, self-connections, duplicates, missing endpoints, invalid ports, cycles, and connections into triggers reject the file. A second connection from the same output port doesn't reject it; validation reports it.
