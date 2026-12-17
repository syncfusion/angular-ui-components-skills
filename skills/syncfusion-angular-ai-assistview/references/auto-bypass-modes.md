# Auto and Bypass Modes in Angular AI AssistView

## Table of Contents
- [Overview](#overview)
- [Enabling the Permission Mode](#enabling-the-permission-mode)
- [The Three Modes](#the-three-modes)
- [Which Tool Calls Ask](#which-tool-calls-ask)
- [How a Tool Is Classified](#how-a-tool-is-classified)
- [Connector Tool Permissions](#connector-tool-permissions)
- [Default Mode and Saved Preferences](#default-mode-and-saved-preferences)
- [Changing the Mode from Code](#changing-the-mode-from-code)
- [Permission Mode Events](#permission-mode-events)
- [Default Behaviour](#default-behaviour)
- [Restrictions and Edge Cases](#restrictions-and-edge-cases)
- [Best Practices](#best-practices)
- [Related References](#related-references)

---

## Overview

The permission mode decides which tool actions run without asking the user. It is a single setting for the whole session, chosen with a button next to the prompt input:

- **Auto** runs read and write actions and asks before destructive ones.
- **Manual** runs read actions and asks before write and destructive ones.
- **Bypass** runs every action without asking.

The mode applies to the **effect** of each tool call (`read`, `write` or `destructive`), not to the tool's name. How effects are assigned is described in [How a Tool Is Classified](#how-a-tool-is-classified).

The permission mode is one part of human-in-the-loop approval. The approval card, argument editing and the `toolApproval` event are described in [Human-in-the-Loop Approval](human-in-the-loop-approval.md).

---

## Enabling the Permission Mode

The [enablePermissionMode](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#enablepermissionmode) property shows the permission mode button.

| Property | Type | Default | Description |
|---|---|---|---|
| `enablePermissionMode` | `boolean` | `false` | Shows the three-mode permission button. When `false`, the mode is not applied and tools use their own `permission`. |

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewModule, AIAssistViewComponent, AssistEventArgs } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        #aiAssistView
        id="aiAssistView"
        [enablePermissionMode]="true"
        (toolApproval)="onToolApproval($event)">
    </ejs-aiassistview>`
})
export class AppComponent {
    @ViewChild('aiAssistView')
    public aiAssistView!: AIAssistViewComponent;

    public onToolApproval(args: AssistEventArgs): void {
        console.log('Approval', args.payload);
    }
}
```

The permission button's placement is set by the component, not by an option. The UG places it in the composer toolbar; see the discrepancies list.

---

## The Three Modes

The button offers the modes below. The labels and descriptions are the component's own text:

| Mode | Value | Label | Description shown to the user |
|---|---|---|---|
| Auto | `'auto'` | Auto | Runs read and write actions; asks before destructive actions. |
| Manual | `'manual'` | Manual | Runs read actions; asks before write and destructive actions. |
| Bypass | `'bypass'` | Bypass | Runs read, write and destructive actions without asking. |

The `PermissionMode` type is `'auto' | 'manual' | 'bypass'`.

---

## Which Tool Calls Ask

The table gives the result for each combination of mode and effect, when `enablePermissionMode` is `true` and the tool's permission is not `block`:

| Tool effect | Auto | Manual | Bypass |
|---|---|---|---|
| `read` | Runs | Runs | Runs |
| `write` | Runs | Asks | Runs |
| `destructive` | Asks | Asks | Runs |

A tool with permission `block` never runs, in any mode. In Bypass mode, a tool with permission `ask` runs without asking; the mode overrides `ask`. The UG describes the connector permission as taking effect before the mode; in the source, `block` takes effect first, but `ask` is overridden by the mode when it is enabled. See [Connector Tool Permissions](#connector-tool-permissions).

With `enablePermissionMode` off, no mode applies. Each tool uses its own permission: `allow` runs, `ask` waits for approval and `block` does not run.

---

## How a Tool Is Classified

Each tool call has an effect, `read`, `write` or `destructive`. The effect is chosen in this order:

1. The tool's own `effect` in the `tools` property, when it is `destructive`, `write` or `read`.
2. The effect of the matching connector tool, when it is `destructive`.
3. A name check on the tool's name or id:
   - a name that starts with or contains a destructive verb (`delete`, `remove`, `drop`, `destroy`, `purge`, `erase`, `wipe`, `truncate`, `kill`, `terminate`, `reset`, `clear`, `uninstall`, `revoke`) is `destructive`;
   - a name that starts with a write verb (`create`, `update`, `write`, `edit`, `set`, `put`, `post`, `patch`, `insert`, `add`, `modify`, `save`, `send`, `upload`, `publish`, `commit`, `push`, `run`, `exec`, `execute`, `apply`, `rename`, `move`, `copy`) is `write`;
4. The connector tool's `effect` when it is `write` or `destructive`.
5. Otherwise `read`.

The name check is a fallback. Set `effect` explicitly for every tool that changes data, so the mode does not depend on the name.

```typescript
import { Component } from '@angular/core';
import { AIAssistViewModule, ProviderTool } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        id="aiAssistView"
        [enablePermissionMode]="true"
        [tools]="tools">
    </ejs-aiassistview>`
})
export class AppComponent {
    public tools: ProviderTool[] = [
        {
            name: 'get_order_status',
            description: 'Returns the status of an order.',
            effect: 'read',
            parameters: { type: 'object', properties: { orderId: { type: 'string' } }, required: ['orderId'] },
            execute: (args: { [key: string]: unknown }): unknown => ({ kind: 'text', text: 'Shipped: ' + args['orderId'] })
        },
        {
            name: 'refund_order',
            description: 'Refunds an order.',
            effect: 'write',
            parameters: { type: 'object', properties: { orderId: { type: 'string' } }, required: ['orderId'] },
            execute: (): unknown => ({ kind: 'text', text: 'Refunded' })
        },
        {
            name: 'cancel_account',
            description: 'Closes a customer account.',
            effect: 'destructive',
            permission: 'ask',
            parameters: { type: 'object', properties: { accountId: { type: 'string' } }, required: ['accountId'] },
            execute: (): unknown => ({ kind: 'text', text: 'Closed' })
        }
    ];
}
```

---

## Connector Tool Permissions

Each connector tool has its own permission, set in the Skills & connectors view. The choices are `allow`, `ask` and `block`, the `ToolPermission` type. The user can also choose the connector default.

| Permission | With a permission mode on | With no permission mode |
|---|---|---|
| `allow` | The mode decides (see the table). | Runs. |
| `ask` | The mode decides; `ask` is overridden. In Bypass, the tool runs. | Waits for approval. |
| `block` | Never runs. | Never runs. |

Choosing **always allow** in an approval sets the connector tool's permission to `allow`.

---

## Default Mode and Saved Preferences

- The mode starts as **Manual** when the component has no saved preference.
- When `enablePermissionMode` is `true`, the mode the user chose is saved in the component's preferences, and it is restored the next time the component loads.
- When `enablePermissionMode` is `false`, the mode is not sent with requests, and no mode applies.

---

## Changing the Mode from Code

The headless runtime exposes the permission mode through [getRuntime()](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#getruntime):

| Runtime method | Returns | Description |
|---|---|---|
| `getPermissionMode()` | `PermissionMode` | The current mode. |
| `setPermissionMode(mode)` | `boolean` | Sets `'auto'`, `'manual'` or `'bypass'`. The value is trimmed and lowercased. Returns `false` for any other value. The mode is stored even when `enablePermissionMode` is `false`, but it is only applied and saved while the feature is enabled. |
| `isPermissionModeEnabled()` | `boolean` | Whether `enablePermissionMode` is active in the runtime. |
| `setPermissionModeEnabled(enabled)` | `void` | Turns the permission mode workflow on or off. |

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewComponent, PermissionMode } from '@syncfusion/ej2-angular-interactive-chat';

export class PermissionToggleComponent {
    @ViewChild('aiAssistView')
    public aiAssistView!: AIAssistViewComponent;

    public setMode(mode: PermissionMode): void {
        const runtime = this.aiAssistView.getRuntime();
        if (!runtime.setPermissionMode(mode)) {
            console.warn('Permission mode ' + mode + ' is not available.');
        }
    }

    public currentMode(): PermissionMode {
        return this.aiAssistView.getRuntime().getPermissionMode();
    }
}
```

Bypass should be set only by an explicit user choice. Do not switch to Bypass on your own in production code.

---

## Permission Mode Events

The runtime raises `permissionModeChanged` with `{ mode }` when the mode changes. The component has no dedicated event for it. Every runtime event is also raised through the generic [assistEvent](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#assisteventevent), so you can listen there and read `eventName`.

The decisions made under the mode are reported by [toolApproval](human-in-the-loop-approval.md#tool-approval-event), which tells you which tool was approved, denied or always allowed.

---

## Default Behaviour

- `enablePermissionMode` is `false`, so no permission button is shown and no mode applies.
- When enabled, the mode starts as Manual unless a saved preference exists.
- Tool calls with effect `read` run in every mode.
- Connector permissions are applied as set by the user.

---

## Restrictions and Edge Cases

- **Bypass runs destructive tools.** Use it only when the user has chosen it; add your own checks for destructive operations in the tool's `execute`.
- **Block always stops a tool.** No mode overrides `block`.
- **Effect decides, not permission, in Auto and Manual.** A tool with permission `allow` and effect `write` asks in Manual mode; a tool with permission `ask` and effect `read` does not ask.
- **Destructive approvals use the dialog.** A connector tool flagged `destructive` cannot be approved with **Allow all**. See [Human-in-the-Loop Approval](human-in-the-loop-approval.md#restrictions-and-edge-cases).
- **Mode only when enabled.** While `enablePermissionMode` is `false`, a mode set from code is not applied to requests and is not saved.
- **Plan mode queues are not a permission mode.** The `queuedActions` on a plan are supplied by the host; see [Plans, Checkpoints, and Tool-Call Controls](plans-checkpoints-tool-controls.md).

---

## Best Practices

1. **Start with Manual.** It is the default for a reason: writes are reviewed before they run.
2. **Use Auto for trusted assistants.** Auto is suitable when read and write actions are reversible and destructive actions still ask.
3. **Set effects explicitly.** Do not rely on the name check for tools that change data.
4. **Block what must never run.** Use `permission: 'block'` for tools that must never run from the assistant.
5. **Log decisions.** Record the `toolApproval` payload and the mode in your audit trail.
6. **Explain the modes.** Tell users what each mode runs without asking, so they choose with the same understanding you have.

---

## Related References

- [Human-in-the-Loop Approval](human-in-the-loop-approval.md) covers approval cards, argument editing and questions.
- [Plans, Checkpoints, and Tool-Call Controls](plans-checkpoints-tool-controls.md) covers plan approval and checkpoints.
- [Tool Activity Display](tool-activity-display.md) shows how tool calls appear in the response.
- Connectors and Skills (UG) covers connector tool permissions.
