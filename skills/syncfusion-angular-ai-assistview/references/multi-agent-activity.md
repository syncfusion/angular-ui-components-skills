# Multi-Agent Activity in Angular AI AssistView

## Table of Contents
- [Overview](#overview)
- [Showing Agents](#showing-agents)
- [Delegating to Sub-Agents](#delegating-to-sub-agents)
- [Reporting Agent Runs from the Host](#reporting-agent-runs-from-the-host)
- [Handoffs and the Response Agent](#handoffs-and-the-response-agent)
- [Agent Activity Events](#agent-activity-events)
- [Standalone Agent Primitives](#standalone-agent-primitives)
- [Default Behaviour](#default-behaviour)
- [Restrictions and Edge Cases](#restrictions-and-edge-cases)
- [Best Practices](#best-practices)
- [Related References](#related-references)

---

## Overview

Multi-agent activity shows when work in a response is done by more than one agent. The assistant can delegate a task to a sub-agent, and the response shows the run as a card with the agent's name and badge. The card holds the agent's own text, reasoning and tool calls, and it can be collapsed to a summary.

There are two ways an agent takes part in a response:

| Mode | Who runs the agent | Property or method |
|---|---|---|
| Model-driven delegation | The model calls the built-in `delegate_to_agent` function. | [subAgents](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#subagents) |
| Host-driven runs | Your application starts and reports the agent run. | `responseWriter` methods from `promptRequest` |

Custom agents selected in the mode menu are a different feature: they change how the assistant answers, and are covered in [Agent, Plan, and Ask Modes](agent-plan-ask-modes.md).

---

## Showing Agents

The [agents](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#agents) property lists the agents of multi-agent responses. Their names and badges appear on agent runs and handoffs.

| Property | Type | Default | Description |
|---|---|---|---|
| `agents` | `Info[]` | `[]` | Agents shown in responses. Each has `id`, `name`, `description`, `glyph` (two-letter badge) and `color`. |

`Info` is the shape shown in the table above. When `glyph` is empty, the first letters of the name are used.

Agents from `subAgents` are added to `agents` for display, so you do not need to list them twice.

---

## Delegating to Sub-Agents

The [subAgents](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#subagents) property lists the agents the model can delegate a task to. It is passed to the built-in `delegate_to_agent` function.

| Property | Type | Default | Description |
|---|---|---|---|
| `subAgents` | `ProviderAgent[]` | `[]` | Agents the model can delegate to. Each has `id`, `name`, `description` (the model reads it to choose an agent), and optional `instructions`, `tools`, `color` and `glyph`. |

- `tools` names the page tools the sub-agent may call. A sub-agent gets only those tools; it cannot delegate further and cannot ask the user questions.
- `description` is what the coordinating model reads to choose an agent, so write it as the agent's specialty.
- Delegation is offered only in **Agent** mode. Plan and Ask do not start sub-agents. See [Agent, Plan, and Ask Modes](agent-plan-ask-modes.md).

```typescript
import { Component } from '@angular/core';
import { AIAssistViewModule, ProviderAgent } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        id="aiAssistView"
        [subAgents]="subAgents"
        [agents]="agents"
        (agentActivity)="onAgentActivity($event)">
    </ejs-aiassistview>`
})
export class AppComponent {
    public subAgents: ProviderAgent[] = [
        {
            id: 'research',
            name: 'Researcher',
            description: 'Finds and summarises sources on a topic.',
            instructions: 'Answer with three sources and a one-line summary for each.',
            tools: [],
            glyph: 'RS',
            color: '#2d6cdf'
        },
        {
            id: 'writer',
            name: 'Writer',
            description: 'Drafts and edits prose.',
            instructions: 'Write clearly and keep sentences short.',
            tools: [],
            glyph: 'WR',
            color: '#2e8b57'
        }
    ];

    public agents = [
        { id: 'orchestrator', name: 'Assistant', description: 'Coordinates the work.', glyph: 'AS', color: '#555555' }
    ];

    public onAgentActivity(args: { eventName?: string; payload?: { [key: string]: unknown } }): void {
        console.log('Agent event', args.eventName, args.payload);
    }
}
```

---

## Reporting Agent Runs from the Host

When your application runs the agents, use the `responseWriter` from `promptRequest`. Each method applies only to that response.

| Writer method | Parameters | Returns | Description |
|---|---|---|---|
| `startAgentRun(agent)` | `agent`: `{ agentId, agentRunId?, task? }` | `string` | Starts an agent run and returns its run id, or `null` once the response has ended. |
| `appendAgentText(agentRunId, delta)` | run id, text | `void` | Appends text to the run's output. |
| `addAgentToolCall(agentRunId, part)` | run id, `{ toolCallId?, server, tool, args? }` | `string` | Adds a tool call inside the run and returns its tool-call id. |
| `completeAgentRun(agentRunId, status?, summary?)` | run id, `'complete'`, `'error'` or `'cancelled'`, summary text | `void` | Ends the run and shows the summary when the card is collapsed. |
| `handoffTo(agentId, reason?)` | agent id, reason text | `void` | Hands the response to another agent and shows a handoff note. |
| `setResponseAgent(agentId)` | agent id | `void` | Sets the agent shown for the response. |

Agent ids must match an entry in `agents` or `subAgents` to show a name and badge.

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewModule, AIAssistViewComponent, PromptRequestEventArgs, ResponseWriter } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        #aiAssistView
        id="aiAssistView"
        [agents]="agents"
        (promptRequest)="onPromptRequest($event)">
    </ejs-aiassistview>`
})
export class AppComponent {
    @ViewChild('aiAssistView')
    public aiAssistView!: AIAssistViewComponent;

    public agents = [
        { id: 'research', name: 'Researcher', description: 'Finds sources.', glyph: 'RS', color: '#2d6cdf' }
    ];

    public onPromptRequest(args: PromptRequestEventArgs): void {
        const writer: ResponseWriter = args.responseWriter as ResponseWriter;
        const runId: string = writer.startAgentRun({ agentId: 'research', task: 'Find three sources on the topic.' });

        setTimeout(() => {
            writer.appendAgentText(runId, 'Found three sources.');
            writer.completeAgentRun(runId, 'complete', 'Three sources found.');
            writer.addPromptResponse('The research is complete. Three sources were found.', true);
        }, 1000);
    }
}
```

---

## Handoffs and the Response Agent

A handoff moves the response from one agent to another. Use `handoffTo(agentId, reason)` from the response writer; the reason is shown in a handoff note. `setResponseAgent(agentId)` changes which agent is shown as the author of the response without a handoff.

---

## Agent Activity Events

The [agentActivity](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#agentactivity) event fires when an agent run starts or ends, or when the conversation is handed off.

| `eventName` | Fires when |
|---|---|
| `agentStarted` | An agent run starts. |
| `agentCompleted` | An agent run ends. |
| `agentHandoff` | The conversation is handed to another agent. |

The argument is `AssistEventArgs`. The event details are in `args.payload`; the UG does not list the payload fields for each event name, so read them from the payload when you need them.

```typescript
public onAgentActivity(args: { eventName?: string; payload?: { [key: string]: unknown } }): void {
    if (args.eventName === 'agentCompleted') {
        // Record the finished run in your activity log
    }
}
```

---

## Standalone Agent Primitives

The UG also documents standalone primitives for showing agents outside the AI AssistView:

- [Agent Activity](primitives/agent-activity.md) shows the status, steps and controls (pause, resume, stop, retry) of one agent run.
- [Agent Trace](primitives/agent-trace.md) shows every operation of a run, including model, tool, approval and handoff spans.
- [Agent Selector](primitives/agent-selector.md) lists agents for the user to choose one, or to delegate a task.

Use the primitives when the agent run is shown in your own interface. Use the built-in cards when the run is part of an AI AssistView response.

---

## Default Behaviour

- `agents` and `subAgents` are empty, so no agent cards appear and the model has no sub-agents to delegate to.
- The card holds the run's own text, reasoning and tool calls. When it is collapsed, it shows the summary passed to `completeAgentRun` (or the result summary).
- Tool calls made inside a run appear inside its card, not in the main response. The UG does not state the default expanded state of the card.

---

## Restrictions and Edge Cases

- **Plan and Ask modes do not delegate.** `delegate_to_agent` is not offered in Plan or Ask mode.
- **Sub-agents have limited tools.** A sub-agent gets only the tools in its `tools` list, and no built-in functions such as asking the user.
- **Writer calls after the response ends are ignored.** `startAgentRun` returns `null`, and `addAgentToolCall` returns `null` once the response has ended.
- **Ids must match.** An `agentId` that is not in `agents` or `subAgents` is shown with the id as its name, not the configured name.
- **No public component method starts a run.** Agent runs are started through the response writer or the model.

---

## Best Practices

1. **Describe the specialty.** Write `description` as the job of the agent, so the model delegates to the right one.
2. **Limit sub-agent tools.** Give each sub-agent only the tools its job needs.
3. **Always complete a run.** Call `completeAgentRun` with a summary, so the card does not stay open.
4. **Use distinct badges.** Give each agent its own `glyph` and `color` so users can tell the runs apart.
5. **Log agent events.** Use `agentActivity` to record which agents ran, for audit and cost review.

---

## Related References

- [Agent, Plan, and Ask Modes](agent-plan-ask-modes.md) explains which modes allow delegation.
- [Tool Activity Display](tool-activity-display.md) shows tool calls, which can appear inside agent runs.
- [Human-in-the-Loop Approval](human-in-the-loop-approval.md) covers approvals for tools called by agents.
- [Response Metrics](telemetry.md) covers the `toolCalls` metric.
