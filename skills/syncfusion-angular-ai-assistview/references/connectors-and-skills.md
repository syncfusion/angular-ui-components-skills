# Connectors and Skills in Angular AI AssistView

## Table of Contents
- [Overview](#overview)
- [Connectors](#connectors)
  - [Connector Properties](#connector-properties)
  - [Connector Events and Methods](#connector-events-and-methods)
  - [Connector Example](#connector-example)
  - [Connector Default Behaviour](#connector-default-behaviour)
  - [Connector Edge Cases](#connector-edge-cases)
  - [Connector Restrictions](#connector-restrictions)
  - [Connector Best Practices](#connector-best-practices)
- [Skills](#skills)
  - [Skill Properties](#skill-properties)
  - [Skill Events and Methods](#skill-events-and-methods)
  - [Skill Example](#skill-example)
  - [Skill Default Behaviour](#skill-default-behaviour)
  - [Skill Edge Cases](#skill-edge-cases)
  - [Skill Restrictions](#skill-restrictions)
  - [Skill Best Practices](#skill-best-practices)
- [Skills and Mentions](#skills-and-mentions)
  - [Mention Properties and Events](#mention-properties-and-events)
  - [Mention Example](#mention-example)
  - [Mention Default Behaviour](#mention-default-behaviour)
  - [Mention Edge Cases](#mention-edge-cases)
  - [Mention Restrictions](#mention-restrictions)
  - [Mention Best Practices](#mention-best-practices)
- [Remote MCP Servers and Custom Connectors](#remote-mcp-servers-and-custom-connectors)
- [Related References](#related-references)

---

## Overview

Connectors, skills and remote MCP servers give the assistant more to work with, and the prompt input is where users pick them:

- A **connector** is a group of tools the assistant can use, such as a search service or a company system. Users type `@` to pick a connector, and they enable it and set tool permissions in the **Skills & connectors** view.
- A **skill** is a reusable set of instructions the user adds to a prompt by typing `/`. The skill's `instructions` are sent to the model for that prompt.
- A **remote MCP server** provides tools over the Model Context Protocol. It is listed as a connector.

The component's public API for this area is four properties (`connectors`, `skills`, `mcpServers`, `allowCustomConnectors`), two events on the prompt flow (`promptRequest` carries the mention ids, `mentionSelect` lets you cancel a selection) and one event for user-added servers (`customConnectorAdd`). There are no public methods for connectors or skills. Change them through the properties, or let users change them in the Skills & connectors view.

Each `@` and `/` mention is resolved against the current `connectors` and `skills` lists.

---

## Connectors

Connectors are set with the `connectors` property. They appear in the `@` menu, the `+` menu and the Skills & connectors view.

### Connector Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `connectors` | `Connector[]` | `[]` | Connectors (tool groups) the assistant can use. When empty, the provider's connectors are used. |
| `allowCustomConnectors` | `boolean` | `false` | Lets users add their own remote MCP servers in the Skills & connectors view. See [Remote MCP Servers and Custom Connectors](#remote-mcp-servers-and-custom-connectors). |

`Connector` fields (from `Connector` in `core/types.ts`):

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique id. Used in the `Skill.tools` map and as the connector id in tool names. |
| `name` | `string` | Name shown in the `@` menu and the Skills & connectors view. |
| `description` | `string` | Optional. Shown under the name. |
| `status` | `'connected' \| 'needs_auth' \| 'error'` | Optional. Connectors without a status are treated as `connected`. Other values disable the connector in the menus. |
| `enabled` | `boolean` | Optional. `false` turns the connector off: its tools are not offered to the model. Missing means enabled. |
| `tools` | `ConnectorTool[]` | Tools in the connector. |
| `serverUrl` | `string` | Optional. URL of a remote MCP server (Streamable HTTP or SSE). Its tools are discovered when the model first uses it. |
| `authorization` | `string` | Optional. Bearer token for the MCP server. Kept in memory only and never saved with the preferences. |
| `defaultPermission` | `ToolPermission` | Optional. Permission of tools that have none of their own. See [Connector Edge Cases](#connector-edge-cases). |
| `glyph`, `color`, `transport`, `custom` | `string`, `string`, `string`, `boolean` | Optional display and bookkeeping fields. `custom` is set for connectors a user added. |
| `capability` | `'webSearch' \| 'imageGeneration' \| 'mcpServers'` | Optional. Set by the built-in providers and the matching component settings. Such a connector is hidden while the selected model's provider does not support that capability. |

`ConnectorTool` fields:

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Tool name, as the model calls it. |
| `description` | `string` | Optional. |
| `permission` | `ToolPermission` (`'allow' \| 'ask' \| 'block'`) | Permission of this tool. Set by the user in the Skills & connectors view, or in code. |
| `effect` | `'read' \| 'write' \| 'destructive'` | Optional. Used with the permission mode. See [auto-bypass-modes.md](auto-bypass-modes.md). |
| `untrusted` | `boolean` | Optional. |
| `destructive` | `boolean` | Optional. Host-set. When `true`, approval opens a modal dialog. |

### Connector Events and Methods

- **Events:** none is fired by changing `connectors`. The `customConnectorAdd` event fires only when a user adds a remote MCP server. It is described in [Remote MCP Servers and Custom Connectors](#remote-mcp-servers-and-custom-connectors).
- **Methods:** none. The public API has no method to add, enable or remove a connector.

### Connector Example

This is the connectors sample from the UG. It lists one local connector and one remote MCP server, and lets users add more. The UG uses `any[]`; the types below are the exact source types.

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewComponent, AIAssistViewModule, Connector, CustomConnectorAddEventArgs, McpServer } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-aiassistview id="aiAssistView" #aiAssistViewComponent promptPlaceholder="Type @ for connectors" [connectors]="connectors" [mcpServers]="mcpServers" [allowCustomConnectors]="true" (customConnectorAdd)="onCustomConnectorAdd($event)" (promptRequest)="onPromptRequest()"></ejs-aiassistview>`
})
export class AppComponent {
    @ViewChild('aiAssistViewComponent')
    public aiAssistViewComponent!: AIAssistViewComponent;

    public connectors: Connector[] = [
        {
            id: 'clock',
            name: 'World clock',
            description: 'Local time in any IANA time zone',
            status: 'connected',
            enabled: true,
            tools: [
                { id: 'get_local_time', description: 'Current date and time in an IANA time zone.', permission: 'allow' }
            ]
        }
    ];

    public mcpServers: McpServer[] = [
        {
            id: 'deepwiki',
            name: 'DeepWiki',
            url: 'https://mcp.deepwiki.com/mcp',
            description: 'Documentation of public GitHub repositories'
        }
    ];

    public onCustomConnectorAdd = (args: CustomConnectorAddEventArgs): void => {
        args.status = 'connected';
    };

    public onPromptRequest = (): void => {
        setTimeout(() => {
            this.aiAssistViewComponent.addPromptResponse('Type @ in the prompt to pick a connector. The connectors in this view are the World clock and DeepWiki.');
        }, 1000);
    };
}
```

Without a provider, the `mcpServers` entries are listed by the component itself. With a built-in provider such as `OpenAIProvider`, the provider lists them. The `main.ts` file only bootstraps `AppComponent` with `bootstrapApplication`.

### Connector Default Behaviour

- When `connectors` is empty, the provider's connectors are used. On the host path, the view also adds connectors for the `mcpServers`, `tools`, `webSearch` and `imageGeneration` settings, after the entries of `connectors`.
- A connector without `enabled` is enabled. A connector without `status` is treated as `connected`.
- A tool that has no `connector` is listed in the **Tools** group of the Skills & connectors view.
- A tool's permission, when neither the tool nor the connector sets one, is `allow` at run time. See [Connector Edge Cases](#connector-edge-cases).

### Connector Edge Cases

- **Status other than `connected`.** The `@` and `+` menus show the connector as disabled with the text "needs authentication". This text is used for both `needs_auth` and `error`. The menus do not change how the tools of the connector are offered to the model, which depends on `enabled`. Use `enabled: false` to stop a connector from running.
- **Permission defaults differ.** The Skills & connectors view shows the effective permission of a tool as its own `permission`, then the connector's `defaultPermission`, then `ask` for a connector with a `serverUrl`, and `Server default` when none applies. At run time, the permission check uses the tool's `permission`, then its `permission` from the provider, then `allow`. It does not read `defaultPermission` or the `serverUrl` default. Set `permission` on each tool when you need a guaranteed result. See [auto-bypass-modes.md](auto-bypass-modes.md#connector-tool-permissions).
- **Built-in capability connectors.** A connector with `capability` set is hidden when the selected model's provider does not support that capability. A transport that does not report its supported capabilities shows every connector.
- **Replacing the list.** A non-empty `connectors` list replaces the provider's connectors. On the host path, connectors built from the other settings are still listed after it.

### Connector Restrictions

- `connectors` is a list of plain objects. Connector ids should be unique, because skills and tool names refer to them.
- `authorization` is kept in memory only. Do not rely on it being saved across page reloads.
- A connector only groups tools and sets permissions. It does not run code. Tools that run in the browser are declared with the `tools` property. See [human-in-the-loop-approval.md](human-in-the-loop-approval.md) and [generative-ui.md](generative-ui.md).

### Connector Best Practices

- Give each connector a stable `id`. Skills refer to connectors by this id.
- Set `permission` on each sensitive tool (`ask` or `block`) instead of relying on defaults.
- Use `enabled: false` to hide a connector from the model, and use `status` to show that it needs sign-in.
- Keep `authorization` tokens out of templates and source control. Load them at run time.

---

## Skills

Skills are set with the `skills` property. Users pick them with `/` in the prompt input, or from the Skills & connectors view.

### Skill Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `skills` | `Skill[]` | `[]` | Skills offered with `/` in the prompt input. |

`Skill` fields (from `Skill` in `core/types.ts`):

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique id. Used to match the skill in the prompt. |
| `name` | `string` | Name shown in the `/` menu. Typed mentions match this name. |
| `description` | `string` | Optional. Shown in the menu. |
| `instructions` | `string` | Optional. Instructions added for the model when the skill is used. |
| `tools` | `{ [connectorId: string]: string[] }` | Optional. Tool names the skill allows, by connector id. When set, the skill limits the tools of the run. The UG does not mention this field. |
| `sample` | `string` | Optional. Text placed after the skill in the composer when the user picks it in the Skills & connectors view. The UG does not mention this field. |

### Skill Events and Methods

- **Events:** none is fired for a skill by itself. A skill in the prompt is sent in `promptRequest` as a mention id in `args.mentions`. Selecting a skill fires `mentionSelect`, which you can cancel. See [Mention Properties and Events](#mention-properties-and-events).
- **Methods:** none.

### Skill Example

The UG example below is in the next section, [Skills and Mentions](#skills-and-mentions). The example here is an addition that uses the `tools` and `sample` fields the UG does not show. The connector id `clock` and tool name `get_local_time` come from the connectors example above.

```typescript
import { Component } from '@angular/core';
import { AIAssistViewModule, Connector, Skill } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-aiassistview id="aiAssistView" promptPlaceholder="Type / for skills" [connectors]="connectors" [skills]="skills"></ejs-aiassistview>`
})
export class AppComponent {
    public connectors: Connector[] = [
        { id: 'clock', name: 'World clock', tools: [{ id: 'get_local_time', permission: 'allow' }] }
    ];

    public skills: Skill[] = [
        {
            id: 'time-helper',
            name: 'Time helper',
            description: 'Answers questions about the current time, using the clock tool only.',
            instructions: 'Use the get_local_time tool for any question about the current time. Answer in one sentence.',
            tools: { clock: ['get_local_time'] },
            sample: 'What time is it in Tokyo?'
        }
    ];
}
```

### Skill Default Behaviour

- A skill's `instructions` are added to the instructions for the model only when the skill is in the prompt: either picked with `/` (a skill chip in the composer) or typed as `/Name` and matched on send.
- A skill with no `tools` map does not limit the tools.
- The prompt's skills stay in effect when the user regenerates, retries or continues that prompt.
- When the user picks a skill in the Skills & connectors view, the view starts a new conversation, places the skill chip in the composer, adds the skill's `sample` text after it, and focuses the composer. The skill is not sent until the user sends the prompt.

### Skill Edge Cases

- **Several skills with `tools`.** The allowed tools are merged across the skills of the prompt. A connector that no skill lists is then not allowed for the run.
- **Composer tools.** A composer tool that the user turns on for a prompt is still allowed when a skill limits the tools.
- **Typed names.** Typed `/Name` mentions match the skill `name`. Longer names are matched before shorter ones, so `/Explain simply` is matched before `/Explain`.
- **Ids are not validated for you.** `args.mentions` holds the ids of the mention chips and typed mentions that matched the current `connectors`, `skills` and recent files when the prompt was sent. Look up each id in your own lists before you use it.

### Skill Restrictions

- Skills have no public method to add or remove them at run time. Assign a new array to `skills` to change the list.
- Skill `instructions` are added to the model's instructions as text. They are not a security boundary. Use the `tools` map and connector permissions to limit actions.

### Skill Best Practices

- Keep `instructions` short and specific to the task. Use `description` for the menu text.
- Use `tools` for skills that must not use every tool, for example a read-only skill.
- Use `sample` to give a starting prompt the user can edit.
- Use a stable `id` and a unique `name`, because typed mentions match on the name.

---

## Skills and Mentions

Typing `@` in the prompt input opens the list of connectors, and typing `/` opens the list of skills. Selecting one inserts a mention chip. When the prompt is sent, the mentions are passed to `promptRequest` as ids.

### Mention Properties and Events

| Name | Kind | Description |
|------|------|-------------|
| `promptPlaceholder` | Property (`string`) | Text shown in an empty prompt input. Use it to tell users that `@` and `/` are available. |
| `promptRequest` | Event (`PromptRequestEventArgs`) | Fires when a prompt is sent. `args.mentions` is a `string[]` of the mentioned connector, skill and file ids. `args.prompt` keeps the mentions written as `@Name` or `/skill`. `args.segments` gives the prompt segments. |
| `mentionSelect` | Event (`MentionSelectEventArgs`) | Fires when a skill, tool or connector mention is selected. Set `args.cancel = true` to stop the selection from being inserted. |

`MentionSelectEventArgs` is exported from `@syncfusion/ej2-angular-interactive-chat`.

Methods: none for mentions in this area.

### Mention Example

This is the skills-and-mentions sample from the UG. It shows the mention ids in the response.

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewComponent, AIAssistViewModule, PromptRequestEventArgs, Skill } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `<ejs-aiassistview id="aiAssistView" #aiAssistViewComponent promptPlaceholder="Type @ for connectors or / for skills" [skills]="skills" (promptRequest)="onPromptRequest($event)"></ejs-aiassistview>`
})
export class AppComponent {
    @ViewChild('aiAssistViewComponent')
    public aiAssistViewComponent!: AIAssistViewComponent;

    public skills: Skill[] = [
        { id: 'explain', name: 'Explain simply', description: 'Explains a topic for a newcomer.', instructions: 'Explain for a beginner: short sentences, no jargon, one everyday analogy and one concrete example.' },
        { id: 'code-review', name: 'Code reviewer', description: 'Reviews code for bugs, security and readability.', instructions: 'Review the code: list issues by severity (bug, security, readability) with a fixed snippet for each.' }
    ];

    public onPromptRequest = (args: PromptRequestEventArgs): void => {
        setTimeout(() => {
            const mentions: string = args.mentions && args.mentions.length ? args.mentions.join(', ') : 'none';
            this.aiAssistViewComponent.addPromptResponse('Mentions in this prompt: ' + mentions + '.');
        }, 1000);
    };
}
```

### Mention Default Behaviour

- `@` lists connectors and files. `/` lists skills. A connector in the `@` list is disabled when its `enabled` is `false` or its `status` is not `connected`.
- When a prompt mentions a connector, the model is told to use that connector's tools for the request when they help.
- A `mentionSelect` that is not canceled inserts the mention chip in the composer.
- `args.mentions` is `undefined` or empty when the prompt has no mentions. Check `args.mentions && args.mentions.length`, as the sample does.

### Mention Edge Cases

- `args.mentions` can contain file ids as well as connector and skill ids. The UG does not mention file ids.
- A prompt with the text `@Name` that does not match a connector, skill or recent file stays plain text.
- Canceling `mentionSelect` stops the mention from being inserted. Any text typed by the user is kept.

### Mention Restrictions

- Mentions are matched by name on send. Renaming a connector or skill changes what a typed mention matches.
- `promptRequest` gives ids only. Look up the connector or skill by `id` in the arrays you passed in, to get its `tools` or `instructions`.

### Mention Best Practices

- Set `promptPlaceholder` so users discover `@` and `/`.
- In `promptRequest`, read `args.mentions` and add context for the mentioned items to the request you send to your AI service. Do not send the raw ids to users.
- Use `mentionSelect` with `cancel` to block a selection your app does not allow, and explain why in the UI.

---

## Remote MCP Servers and Custom Connectors

The `mcpServers` property lists remote MCP servers the model can use. A server is listed as a connector with its tools. Its shape, its use with the OpenAI Responses provider and the `customConnectorAdd` event are documented in [ai-integrations.md](ai-integrations.md#model-context-protocol-mcp-integration). This page covers only how these servers appear as connectors.

- `mcpServers` replaces the `mcpServers` option of the provider when set.
- When `allowCustomConnectors` is `true`, users can add their own servers in the Skills & connectors view. The default is `false`.
- The `customConnectorAdd` event fires when a user adds a server and the transport has no `connect` method. The server is listed unless `args.cancel` is `true`. Its `args.connectorName` is the name the user entered; `args.name` is the event name.
- An MCP server connector has a `serverUrl`. Its tools are discovered when the model first uses it.

---

## Related References

- [ai-integrations.md](ai-integrations.md#model-context-protocol-mcp-integration): remote MCP servers, `McpServer`, `customConnectorAdd` and the provider setup.
- [custom-views.md](custom-views.md#active-view-management): the Skills & connectors view is a built-in view, and `activeView` selects views.
- [auto-bypass-modes.md](auto-bypass-modes.md#connector-tool-permissions): connector tool permissions with the permission mode.
- [human-in-the-loop-approval.md](human-in-the-loop-approval.md): approval for tools that ask before they run.
- [agent-plan-ask-modes.md](agent-plan-ask-modes.md): the mode that decides which tools run.
- [generative-ui.md](generative-ui.md): tools the assistant can call and render.
- [primitives/tool-call.md](primitives/tool-call.md): a single tool call in a custom interface.
