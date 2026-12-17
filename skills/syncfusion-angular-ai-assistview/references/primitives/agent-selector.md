# Agent Selector Primitive in Angular AI AssistView

## Table of Contents
- [Overview](#overview)
- [Import](#import)
- [Properties](#properties)
- [Agent Option Fields](#agent-option-fields)
- [Events](#events)
- [Methods](#methods)
- [Templates](#templates)
- [Angular Usage](#angular-usage)
- [Default Behaviour](#default-behaviour)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Source Notes](#source-notes)

---

## Overview

The **Agent Selector** is a standalone primitive (`AgentSelectorPrimitive`) that lists agents, shows each agent's availability, and lets the user select one. In `Delegate` mode it also lets the user hand a task to the selected agent. It is the building block behind the agent modes of AI AssistView.

Use it when your application offers a choice of agents outside the AI AssistView, or when you need to delegate a task from your own interface. When AI AssistView should manage the modes itself, use the agent and model settings instead.

The primitive is not an Angular component tag. You create it with `new AgentSelectorPrimitive(options, element)` (or `appendTo`) from inside an Angular component, and you call `destroy()` when the component is destroyed.

**Related:** [Assist View Basics](../assist-view-basics.md) for the component this primitive sits beside, and [Model Selector](model-selector.md) for the companion model picker.

---

## Import

```typescript
import { AgentSelectorPrimitive } from '@syncfusion/ej2-angular-interactive-chat';
```

The class name is exported from the primitives barrel (`src/primitives/index.ts`, which re-exports `./agent-selector/index`). The Angular UG snippet imports it from `@syncfusion/ej2-angular-interactive-chat` instead. See [Source Notes](#source-notes).

---

## Properties

All properties are read and written on the primitive instance (for example `selector.value = 'research'`). Defaults are taken from the `@Property` declarations in `agent-selector.ts`.

### Agents and selection

| Property | Type | Default | Description |
|---|---|---|---|
| `agents` | `AgentOptionModel[]` (`AgentOption` collection) | `[]` | Agents offered in the selector. |
| `value` | `string` | `''` | Id of the selected agent. Persisted state. |
| `mode` | `'Select' \| 'Delegate'` | `'Select'` | `Select` only selects an agent. `Delegate` also lets the user hand a task to it. |
| `display` | `'Dropdown' \| 'List'` | `'Dropdown'` | `Dropdown` shows a trigger that opens the list. `List` renders the list in place with no trigger. |
| `unavailableAgents` | `'Disable' \| 'Hide'` | `'Disable'` | `Disable` shows unavailable agents dimmed with their reason. `Hide` does not show them. |
| `searchable` | `boolean` | `false` | Shows a search box for the list. |
| `groupByCategory` | `boolean` | `false` | Groups agents by their `category`. |
| `disabled` | `boolean` | `false` | Disables the primitive. |

### Display toggles

| Property | Type | Default | Description |
|---|---|---|---|
| `showRole` | `boolean` | `true` | Shows each agent's `role`. |
| `showAvailability` | `boolean` | `true` | Shows availability and `availabilityText`. |
| `showModel` | `boolean` | `true` | Shows each agent's `model`. |
| `showCapabilities` | `boolean` | `true` | Shows capabilities. |
| `showDetails` | `boolean` | `false` | Shows the details panel (instructions and tools). |
| `maxCapabilities` | `number` | `3` | Maximum capabilities shown before the rest are collapsed. |

### Delegation

| Property | Type | Default | Description |
|---|---|---|---|
| `task` | `string` | `''` | Task text used in `Delegate` mode. Never persisted. |
| `requireTask` | `boolean` | `true` | Keeps the Delegate action disabled until the task text is not blank. |
| `placeholder` | `string` | `''` | Placeholder for the trigger or search box. |
| `taskPlaceholder` | `string` | `''` | Placeholder for the task text box. |

### Popup and icons

| Property | Type | Default | Description |
|---|---|---|---|
| `popupMode` | `'Auto' \| 'Popover' \| 'Sheet'` | `'Auto'` | Shape of the floating list. |
| `popupContainer` | `string \| HTMLElement` | `null` | Container the popup is attached to. |
| `popupWidth` | `string` | `''` | Width of the popup. |
| `capabilityIconCss` | `{ [capability: string]: string }` | `null` | Icon CSS class for each capability name. |
| `checkIconCss` | `string` | `''` | Icon CSS class for the selected mark. |
| `lockIconCss` | `string` | `''` | Icon CSS class for locked or unavailable agents. |
| `delegateIconCss` | `string` | `''` | Icon CSS class for the Delegate action. |

---

## Agent Option Fields

Each entry in `agents` is an `AgentOption` (a `ChildProperty`). Fields and defaults:

| Field | Type | Default | Description |
|---|---|---|---|
| `id` | `string` | `''` | Unique id. `value` and `change` use it. |
| `name` | `string` | `''` | Display name. |
| `role` | `string` | `''` | Short role description. |
| `description` | `string` | `''` | Longer description. |
| `instructions` | `string` | `''` | Instructions shown in the details panel. |
| `model` | `string` | `''` | Model name shown for the agent. |
| `iconCss` / `iconUrl` | `string` | `''` | Icon for the agent. |
| `category` | `string` | `''` | Group name used when `groupByCategory` is `true`. |
| `capabilities` | `(string \| { name: string; iconCss?: string })[]` | `[]` | Capabilities of the agent. |
| `tools` | `AgentTool[]` | `[]` | Tools the agent can use. Each tool has `name` and `description`. |
| `availability` | `'Available' \| 'Busy' \| 'Offline'` | `'Available'` | Availability state. |
| `availabilityText` | `string` | `''` | Text shown with the availability state. |
| `lockedReason` | `string` | `''` | Reason shown when the agent cannot be selected. |
| `hidden` | `boolean` | `false` | Hides the agent from the list. |
| `keywords` | `string[]` | `[]` | Extra words matched by search. |

---

## Events

| Event | Args | Fires when |
|---|---|---|
| `change` | `AgentChangeEventArgs` | The selected agent is about to change. Set `cancel` to keep the current selection. |
| `delegate` | `AgentDelegateEventArgs` | A task is about to be handed to the selected agent (`Delegate` mode only). Set `cancel` to keep the task text. |
| `unavailableSelect` | `AgentUnavailableEventArgs` | The user picks an agent that is not available. |
| `beforeOpen` | `AgentBeforeOpenEventArgs` | The list is about to open. Set `cancel` to keep it closed. |
| `opened` | `Object` | The list has opened. |
| `closed` | `Object` | The list has closed. |
| `created` | `Object` | The primitive has been rendered. |

### Event arguments

```typescript
interface AgentChangeEventArgs {
    previousAgent: string;  // id of the agent before the change
    agent: string;          // id of the agent to select
    isInteracted: boolean;  // true when the user made the change
    cancel: boolean;        // set true to keep the current selection
}

interface AgentDelegateEventArgs {
    agent: string;          // id of the target agent
    task: string;           // task text, unmodified
    isInteracted: boolean;  // true for user input, false for delegateTask()
    cancel: boolean;        // set true to keep the task text and skip the feedback
}

interface AgentUnavailableEventArgs {
    agent: string;
    availability: 'Available' | 'Busy' | 'Offline';
    reason: string;         // reason the agent is unavailable
}

interface AgentBeforeOpenEventArgs {
    cancel: boolean;        // set true to keep the list closed
}
```

---

## Methods

| Method | Signature | Description |
|---|---|---|
| `open()` | `open(): void` | Opens the list. Raises `beforeOpen` first. Does nothing when `disabled`, when already open, or in `List` display. |
| `close()` | `close(): void` | Closes the list. Does nothing when the list is closed. |
| `getSelectedAgent()` | `getSelectedAgent(): AgentOptionModel` | Returns the agent whose `id` equals `value`, or `null`. |
| `delegateTask(task?)` | `delegateTask(task?: string): void` | Hands a task to the selected agent with the same rules and `delegate` event as the Delegate action. Omit `task` to use the `task` property. |
| `destroy()` | `destroy(): void` | Removes the primitive and its event handlers. |

---

## Templates

| Template | Type | Purpose |
|---|---|---|
| `triggerTemplate` | `string \| Function` | Custom content of the trigger in `Dropdown` display. |
| `itemTemplate` | `string \| Function` | Custom content of each agent row. |
| `detailsTemplate` | `string \| Function` | Custom content of the details panel. |
| `emptyTemplate` | `string \| Function` | Content shown when no agent matches. |

The template arguments are defined by the render code of the primitive. Check the source before relying on them.

---

## Angular Usage

The primitive is created in `ngAfterViewInit` on a host element and destroyed in `ngOnDestroy`. The example keeps the selected agent in the component by storing the value from `change`.

```typescript
import { Component, AfterViewInit, OnDestroy, ViewChild, ElementRef } from '@angular/core';
import { AgentSelectorPrimitive, AgentChangeEventArgs } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
  standalone: true,
  selector: 'app-root',
  template: `<div class="primitive-agent-selector">
    <section class="demo-section">
      <div #host></div>
    </section>
  </div>`,
})
export class AppComponent implements AfterViewInit, OnDestroy {
  @ViewChild('host', { static: true }) public host!: ElementRef<HTMLElement>;
  private selector: AgentSelectorPrimitive;

  public ngAfterViewInit(): void {
    this.selector = new AgentSelectorPrimitive({
      agents: [
        { id: 'general', name: 'General assistant', role: 'Answers everyday questions', model: 'Claude Sonnet', capabilities: ['Chat'] },
        { id: 'research', name: 'Research agent', role: 'Finds and summarizes sources', model: 'Claude Opus', capabilities: ['Web search', 'Files', 'Charts'] },
        { id: 'code', name: 'Code reviewer', role: 'Reviews pull requests', model: 'Claude Sonnet', availability: 'Busy', availabilityText: '3 tasks queued', capabilities: ['Code', 'Tools'] }
      ],
      value: 'general',
      change: (args: AgentChangeEventArgs) => {
        // The application owns the selection: store the value the user chose.
        this.selector.value = args.agent;
      }
    }, this.host.nativeElement);
  }

  public ngOnDestroy(): void {
    this.selector.destroy();
  }
}
```

---

## Default Behaviour

- With no `value`, no agent is selected. `getSelectedAgent()` returns `null`.
- `mode` is `Select`, so no task can be delegated and the `delegate` event does not fire.
- `display` is `Dropdown`. The list opens from the trigger; `open()` and `close()` have no effect in `List` display.
- Unavailable agents are shown dimmed (`unavailableAgents: 'Disable'`). Picking one raises `unavailableSelect` and does not change `value`.
- `requireTask` is `true`, so the Delegate action stays disabled until the task text contains non-whitespace text.
- `value` is persisted. `task` is never persisted.

---

## Edge Cases and Restrictions

- **Mode gating:** `delegateTask()` and the Delegate action do nothing unless `mode` is `Delegate` and the selected agent can take the task (available, and a non-blank task when `requireTask` is `true`).
- **Unknown id:** if `value` does not match any agent id, `getSelectedAgent()` returns `null`.
- **Unavailable agents:** `Busy` and `Offline` agents are unavailable. `Hide` removes them from the list; `Disable` keeps them visible but not selectable.
- **Cancellation:** setting `cancel = true` in `change`, `delegate` or `beforeOpen` keeps the previous state. The primitive does not change any property for you.
- **After destroy:** do not call methods on a destroyed instance. Create a new one if needed.
- **Icons and templates:** icon properties take CSS classes or URLs that you supply. Template arguments are defined by the render code; check the source before relying on them.

---

## Best Practices

- Keep the agent list in your application state and update `agents` when availability changes, rather than rebuilding the primitive.
- Store the selection from `change` in your own state, then set `value` to match. This keeps your state and the primitive in sync.
- Use `Delegate` only when the selected agent should receive a task. Keep `requireTask` at `true` to avoid empty delegations.
- Use `Hide` for agents that the current user must not see, and `Disable` with `lockedReason` for agents that exist but are unavailable.
- Call `destroy()` in `ngOnDestroy` to remove event handlers.

---

## Source Notes

Documented from the UG page `ai-assistview/primitives/agent-selector.md` and checked against `src/primitives/agent-selector/agent-selector.ts`. All properties, events, methods and event args listed above exist in source. Differences:

- The UG table omits `task`, `requireTask`, `placeholder`, `taskPlaceholder`, the `show*` toggles, `maxCapabilities`, the popup and icon properties, and the four templates. They exist in source and are listed here.
- The UG describes `AgentOption` fields without defaults. The defaults above come from source.
- The UG `delegate` event note ("in Delegate mode") is correct. Source also requires an available agent and, when `requireTask` is `true`, a non-blank task.
- The Angular UG snippet imports from `@syncfusion/ej2-angular-interactive-chat`. The source exports the class from `@syncfusion/ej2-interactive-chat` (the JavaScript snippet does the same). The Angular import has not been confirmed in source.
