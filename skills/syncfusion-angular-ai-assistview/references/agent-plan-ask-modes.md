# Agent, Plan, and Ask Modes in Angular AI AssistView

## Table of Contents
- [Overview](#overview)
- [Enabling the Mode Menu](#enabling-the-mode-menu)
- [Built-in Modes](#built-in-modes)
- [Selecting a Mode](#selecting-a-mode)
- [Custom Agents](#custom-agents)
- [What Each Mode Allows](#what-each-mode-allows)
- [Tracking Mode Changes](#tracking-mode-changes)
- [Changing the Mode from Code](#changing-the-mode-from-code)
- [Default Behaviour](#default-behaviour)
- [Restrictions and Edge Cases](#restrictions-and-edge-cases)
- [Best Practices](#best-practices)
- [Related References](#related-references)

---

## Overview

Agent modes let the user choose how the assistant handles a prompt. The mode button in the prompt input offers three built-in modes and any custom agents you add:

- **Ask** answers questions. It does not use tools, actions, plans or sub-agents.
- **Plan** researches an approach and keeps a plan, but does not delegate to sub-agents.
- **Agent** carries out the task, with tools, actions, plans and sub-agents.

The mode changes what the assistant may do, not which model answers. Model selection is covered in Agent and Model Settings (UG).

---

## Enabling the Mode Menu

The [agentModeSettings](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#agentmodesettings) property configures the mode button. It is a complex property with these options:

| Option | Type | Default | Description |
|---|---|---|---|
| `enable` | `boolean` | `false` | Shows the mode button when `true`. When `false`, the button is hidden and the assistant stays in Agent mode. |
| `selectedMode` | `InteractionMode \| string` | `InteractionMode.Agent` | The selected mode: a built-in mode or the name of a custom agent. |
| `customAgents` | `CustomAgent[]` | `[]` | Custom agents added to the mode menu. See [Custom Agents](#custom-agents). |

When `enable` is `false`, `selectedMode` and any selected custom agent are ignored and the mode is reset to Agent.

```typescript
import { Component } from '@angular/core';
import { AIAssistViewModule, InteractionMode } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        id="aiAssistView"
        [agentModeSettings]="agentModeSettings"
        (agentModeChange)="onAgentModeChange($event)">
    </ejs-aiassistview>`
})
export class AppComponent {
    public agentModeSettings = {
        enable: true,
        selectedMode: InteractionMode.Ask
    };

    public onAgentModeChange(args: { payload?: { [key: string]: unknown } }): void {
        console.log('Mode is now', args.payload ? args.payload['agentMode'] : '');
    }
}
```

---

## Built-in Modes

The `InteractionMode` enumeration defines the built-in modes. Its values are the mode names:

| Member | Value | Purpose |
|---|---|---|
| `InteractionMode.Ask` | `'Ask'` | Answers questions. Does not edit files or run commands. |
| `InteractionMode.Plan` | `'Plan'` | Researches and designs an approach before changes. |
| `InteractionMode.Agent` | `'Agent'` | Carries out tasks, edits files and runs commands. The default. |

Built-in names are matched without regard to case, so `'ask'`, `'Ask'` and `InteractionMode.Ask` select the same mode.

---

## Selecting a Mode

The [selectedMode](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview/agentModeSettings#selectedmode) option accepts:

- an `InteractionMode` value, or
- the name of a custom agent.

Custom agent names are matched without regard to case. Agent **ids** are not accepted by `selectedMode`; use the name. The default value is `InteractionMode.Agent`.

---

## Custom Agents

The [customAgents](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview/agentModeSettings#customagents) option adds custom agents to the mode menu. A custom agent is still Agent mode, with its own instructions and tool list.

| Field | Type | Description |
|---|---|---|
| `id` | `string` | Unique identifier of the agent. Used in events. |
| `name` | `string` | Name shown in the menu. `selectedMode` matches this name. |
| `description` | `string` | Short text shown under the name. |
| `iconCss` | `string` | CSS classes for the icon. The Agent mode icon is used when empty. |
| `tools` | `string[]` | Ids of the tools the agent may call. An empty list means no page tools. |
| `instructions` | `string` | Added for the model while the agent is selected. |

```typescript
import { Component } from '@angular/core';
import { AIAssistViewModule } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        id="aiAssistView"
        [agentModeSettings]="agentModeSettings">
    </ejs-aiassistview>`
})
export class AppComponent {
    public agentModeSettings = {
        enable: true,
        selectedMode: 'Writer',
        customAgents: [
            {
                id: 'writer',
                name: 'Writer',
                description: 'Drafts and edits text.',
                iconCss: 'e-icons e-edit',
                tools: [],
                instructions: 'Answer as a careful technical writer.'
            }
        ]
    };
}
```

A custom agent whose `name` is `Agent`, `Ask` or `Plan` takes the place of that built-in when it is selected. The UG says the menu item also replaces the built-in entry; that replacement was not confirmed in the source (see the discrepancies list).

---

## What Each Mode Allows

The table shows what the assistant may do in each mode, as enforced by the runtime.

| Capability | Ask | Plan | Agent | Custom agent (Agent mode) |
|---|---|---|---|---|
| Page tools and connector tools | No | Yes | Yes | Only the ids in its `tools` list |
| Frontend actions (`registerClientAction`) | No | Yes | Yes | Yes |
| Plan function (`update_plan`) | No | Yes | Yes | Yes |
| Clarifying question (`ask_user`, when `askUser` is on) | No | No | Yes | Yes |
| Sub-agent delegation (`delegate_to_agent`) | No | No | Yes | Yes |

- In **Ask** mode no built-in function is offered and no tool request is sent.
- In **Plan** mode the plan function is available, but the assistant may not start a sub-agent and is not offered `ask_user`.
- In **Agent** mode every capability is available, subject to the `planning`, `askUser` and `subAgents` properties. See [Plans, Checkpoints, and Tool-Call Controls](plans-checkpoints-tool-controls.md) and [Multi-Agent Activity](multi-agent-activity.md).

The UG states that the plan function stays available in Agent and Plan modes. This matches the source.

---

## Tracking Mode Changes

The [agentModeChange](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#agentmodechange) event fires when the user selects a built-in mode or a custom agent. Its `payload` has these fields:

| Payload field | Type | Description |
|---|---|---|
| `agentId` | `string` | The built-in id (`agent`, `ask` or `plan`), or the custom agent's id. |
| `agentMode` | `string` | The mode name shown in the menu. |
| `iconCss` | `string` | The icon of the selected mode. |
| `description` | `string` | The description of the selected mode. |
| `instructions` | `string` | The custom agent's instructions, or empty for built-in modes. |

Store the selected `agentId` to restore the mode in the next session through `selectedMode`.

---

## Changing the Mode from Code

The headless runtime exposes the mode through [getRuntime()](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#getruntime). Its `interaction` section has these members:

| Member | Description |
|---|---|
| `get()` | Returns the current mode: `'agent'`, `'plan'` or `'ask'`. |
| `setMode(mode)` | Sets `'plan'` or `'ask'`; any other value sets `'agent'`. Clears the selected custom agent. |
| `setAgent(id)` | Selects a custom agent by id. Returns `false` when the id is unknown. |
| `agentId()` | Returns the selected custom agent id, or `null`. |

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewComponent } from '@syncfusion/ej2-angular-interactive-chat';

export class ModeToggleComponent {
    @ViewChild('aiAssistView')
    public aiAssistView!: AIAssistViewComponent;

    public switchToPlan(): void {
        this.aiAssistView.getRuntime().interaction.setMode('plan');
    }
}
```

Setting `selectedMode` through the property is preferred for the initial mode. Use `getRuntime().interaction` for changes made after the component has loaded.

---

## Default Behaviour

- `enable` is `false`, so the mode button is hidden until you turn it on.
- `selectedMode` is `InteractionMode.Agent`.
- With no custom agent selected, the assistant runs in Agent mode with all capabilities.
- When the user changes the mode, it is saved in the component's stored preferences. A custom agent that is no longer listed in `customAgents` is not restored.

---

## Restrictions and Edge Cases

- **Ids are not accepted by `selectedMode`.** Use the custom agent's `name`.
- **Turning `enable` off resets the mode to Agent.** The custom agent selection is cleared too.
- **Ask mode is read-only.** It is not a safe sandbox for write actions by itself; keep write tools behind the [approval](human-in-the-loop-approval.md) flow as well.
- **Tool lists are exact.** A custom agent sees only the tool ids listed in its `tools`, matched by id.

---

## Best Practices

1. **Use Ask for questions, Agent for tasks.** Offer Plan for work that the user should review before changes.
2. **Limit custom agents' tools.** Give each custom agent only the tools its job needs; `tools: []` means no page tools.
3. **Write clear instructions.** Keep `instructions` short and specific to the agent's role.
4. **Name agents distinctly.** `selectedMode` matches the name, so avoid names that clash with the built-in modes unless you intend to replace them.
5. **Record mode changes.** Use `agentModeChange` to store the selected `agentId` and restore it on the next visit.

---

## Related References

- [Plans, Checkpoints, and Tool-Call Controls](plans-checkpoints-tool-controls.md) covers plans, which are available in Plan and Agent modes.
- [Multi-Agent Activity](multi-agent-activity.md) covers sub-agents, which are available in Agent mode only.
- [Human-in-the-Loop Approval](human-in-the-loop-approval.md) covers approvals for tools used in Agent mode.
- Agent and Model Settings (UG) covers the model picker and model capabilities.
