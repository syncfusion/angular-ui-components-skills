---
name: syncfusion-angular-ai-assistview
description: Implement the Syncfusion Angular AI AssistView component. Use this skill when you need to create conversational AI interfaces, integrate AI services, add chat-like UI, or create intelligent assistant applications. Includes setup, configuration, event handling, AI integrations (OpenAI, Gemini, Ollama), speech features, chain-of-thought reasoning, generative UI tool support, and customization. Use this skill for all AI AssistView component implementation needs.
metadata:
  author: "Syncfusion Inc"
  version: "34.1.29"
---

# Syncfusion Angular AI AssistView Component

## Component Overview

The **Syncfusion AI AssistView** is a powerful Angular component that provides a ready-to-use interface for building conversational AI applications.

**Key Capabilities:**
- **Conversation Management** - Manage prompt-response pairs with history, persistence, and markdown rendering
- **AI Service Integration** - Connect to OpenAI, Gemini, Ollama, Lite-LLM, and MCP providers with streaming support
- **Chain of Thoughts** - Show the model's reasoning above each answer with `showReasoning`, `reasoning`, `reasoningDuration` and `reasoningEffort`, and show tool calls with `showToolCalls`
- **Generative UI** - Let the model show cards, forms and buttons in a response with the `generativeUi` property and the built-in `show_ui` function
- **Speech Features** - Built-in speech-to-text with 11 configurable properties and 4 events
- **Toolbar System** - Four toolbar types (header, prompt, response, footer) with custom actions and tag directives
- **Response Metrics** - Show each response's duration and token usage with `showResponseMetrics`, and report them with the `usage` and `timing` details of `addPromptResponse`
- **Connectors and Skills** - Mention connectors and skills in the prompt with `@` and `/`, configured with the `connectors`, `skills` and `mcpServers` properties
- **View Management** - Multiple views with programmatic `activeView` control and dynamic switching
- **Events & Interactions** - Typed event arguments (PromptRequestEventArgs, PromptChangedEventArgs, StopRespondingEventArgs)
- **File Attachments** - Support for file uploads with type/size restrictions and the full attachment lifecycle events: `beforeAttachmentUpload`, `attachmentUploadSuccess`, `attachmentUploadFailure`, `attachmentRemoved`, `attachmentRemoving`, and `attachmentClick`
- **Templates** - Customize prompts, responses, suggestions, banners, footers, and response animations with flexible templates including a per-response `responseAnimationTemplate` for branded loading states
- **Agent Controls** - Human-in-the-loop tool approval, tool activity and multi-agent activity display, Ask/Plan/Agent modes, plans and checkpoints, and Auto/Bypass permission modes
- **Conversation Workflow** - Conversation history, multiple-chat split view, quote selected text, prompt history recall, message queue and steering, answer feedback, and smart auto-scroll
- **Rich Content** - Sources and citations, math equations (KaTeX) and Mermaid diagrams
- **AI Primitives** - Standalone prompt input, tool call, approval card, agent activity, agent trace, agent and model selectors, conversation manager, citation viewer and generative UI renderer for custom interfaces
- **Methods** - Programmatically add/update responses, execute prompts, and control component behavior
- **Globalization** - Full RTL support and localization for 12+ languages with locale-based formatting
- **Customizable UI** - Height, width, CSS classes, HTML attributes, and theme customization

## Documentation and Navigation Guide

### Getting Started
📄 **Read:** [references/getting-started.md](references/getting-started.md)
- Installation and dependency setup
- Angular environment configuration
- Basic component initialization
- CSS imports and theme configuration
- First working example

### Core Features & Conversation Management
📄 **Read:** [references/assist-view-basics.md](references/assist-view-basics.md)
- Setting prompt text and placeholders
- Managing prompt-response collections
- Markdown response rendering
- Configuring prompt suggestions
- Customizing user and assistant avatars
- UI controls (clear button, scroll-to-bottom)
- Component configuration (height, width, showHeader, cssClass, htmlAttributes)
- State persistence with `enablePersistence`
- Saving conversations with `conversationStorage` (`Memory`, `LocalStorage`, `Auto`)
- Globalization and localization (locale property with 12+ languages)
- RTL support with `enableRtl` for Arabic, Hebrew, Persian, Urdu

### Appearance & Styling
📄 **Read:** [references/appearance-customization.md](references/appearance-customization.md)
- Setting component width and height
- Applying custom CSS classes
- Theme customization
- Responsive design patterns

### Multiple Views & Custom Content
📄 **Read:** [references/custom-views.md](references/custom-views.md)
- Adding custom view models
- View types (Assist and Custom)
- View configuration and naming
- Managing multiple views within one component
- Programmatic view switching with `activeView` property
- Dynamic view navigation patterns
- View history and breadcrumb navigation
- Workflow-based view switching
- Conditional view display based on user roles

### Programmatic Control & Methods
📄 **Read:** [references/methods-and-actions.md](references/methods-and-actions.md)
- Adding prompt responses (string and object
- Complete event arguments reference section
- PromptRequestEventArgs with 6 properties (prompt, attachedFiles, promptSuggestions, cancel, etc.)
- PromptChangedEventArgs with 5 properties (value, previousValue, element, event)
- StopRespondingEventArgs for canceling responses
- AttachmentClickEventArgs with FileInfo interface
- Production-ready examples with all event types formats)
- Executing prompts dynamically
- Response handling patterns
- Programmatic interaction

### Chain of Thoughts
📄 **Read:** [references/chain-of-thoughts.md](references/chain-of-thoughts.md)
- Showing the reasoning summary above each answer with `showReasoning`
- Providing `reasoning` and `reasoningDuration` (`reasoningDurationMs` in `addPromptResponse` details)
- Setting the effort of reasoning models with `reasoningEffort` (`minimal`, `low`, `medium`, `high`)
- Showing tool calls with `showToolCalls`

### Generative UI
📄 **Read:** [references/generative-ui.md](references/generative-ui.md)
- Enabling the model's cards, forms and buttons with `generativeUi`
- The built-in `show_ui` function: `type`, `title`, `fields`, `actions` and `wait_for_answer`
- Waiting for a form answer (`{ action, values }`) and handling `{ skipped: true }`
- Rendering your own specs with the Generative UI Renderer primitive
- Source conflict: the UG `blockType` JSON format and `registerToolUI` rendering are not read by the source

### Text to Speech
📄 **Read:** [references/text-to-speech.md](references/text-to-speech.md)
- Enabling built-in Text-to-Speech with the `e-assist-audio` response toolbar item
- Reading AI responses aloud via the browser's `SpeechSynthesisUtterance` API
- Customizing speech behavior with `textToSpeechSettings` (language, speechPitch, speechRate, volume, voice)

### Telemetry
📄 **Read:** [references/telemetry.md](references/telemetry.md)
- Showing each response's duration and token usage with `showResponseMetrics` (default `true`)
- Reporting `usage` (token counts) and `timing` (`durationMs`, `ttftMs`, `streamMs`, `waitMs`) in the `details` argument of `addPromptResponse`
- Cached input tokens, estimated counts and waiting time, with the edge cases of each field

### Human-in-the-Loop Approval
📄 **Read:** [references/human-in-the-loop-approval.md](references/human-in-the-loop-approval.md)
- Per-tool `permission` (`allow`, `ask`, `block`) and the `toolApproval` event payload
- Editing tool arguments with `allowToolArgumentEditing`
- Clarifying questions with `askUser` and `questionAnswered`
- Host-driven approval with `responseWriter.requestToolApproval` and frontend actions with `registerClientAction` (`requireApproval`)

### Tool Activity Display
📄 **Read:** [references/tool-activity-display.md](references/tool-activity-display.md)
- Showing tool-call cards with `showToolCalls` (default `true`) and the tool status values
- Reporting tool calls from the host with `responseWriter.addToolCall` and `updateToolCall`
- Custom result rendering with `toolResultTemplates` keyed by `server.tool`
- Tool result kinds (`text`, `list`, `chart`, `diff`) and the `toolCalls` / `waitMs` metrics

### Multi-Agent Activity
📄 **Read:** [references/multi-agent-activity.md](references/multi-agent-activity.md)
- Listing agents with `agents` and delegating with `subAgents`
- Delegation is offered only in Agent mode; sub-agents get only their own tools
- Host-driven runs with `responseWriter.startAgentRun`, `appendAgentText`, `addAgentToolCall`, `completeAgentRun` and `handoffTo`
- Monitoring runs with the `agentActivity` event (`agentStarted`, `agentCompleted`, `agentHandoff`)

### Agent, Plan, and Ask Modes
📄 **Read:** [references/agent-plan-ask-modes.md](references/agent-plan-ask-modes.md)
- Enabling the mode menu with `agentModeSettings.enable` (`false` resets the mode to Agent)
- `InteractionMode` (`Ask`, `Plan`, `Agent`), `selectedMode` and `customAgents`
- Per-mode capabilities: Ask has no tools, actions or plan; Plan has no sub-agents or `ask_user`
- Tracking changes with `agentModeChange`; changing mode from code with `getRuntime().interaction.setMode`

### Plans, Checkpoints, and Tool-Call Controls
📄 **Read:** [references/plans-checkpoints-tool-controls.md](references/plans-checkpoints-tool-controls.md)
- Plan approval with `planning: { approval: true }`, progress with `showPlanProgress`, and the `planChanged` event
- Checkpoints with `showCheckpoints`, `restoreCheckpoint(id)`, the `checkpointRestore` event and `diffDecision`
- Host plan and diff methods on the writer: `updatePlan`, `updatePlanItem`, `proposePlan`, `addCheckpoint`, `addDiff`
- Tool controls: `allowToolArgumentEditing`, tool `permission` and `effect`, `maxToolRounds` (default `6`), and `executeTool`

### Auto and Bypass Modes
📄 **Read:** [references/auto-bypass-modes.md](references/auto-bypass-modes.md)
- Enabling the permission button with `enablePermissionMode` (default `false`); modes `auto`, `manual`, `bypass`
- Which effects ask: Auto asks for destructive; Manual asks for write and destructive; Bypass asks for none
- Effect classification (explicit `effect`, then connector, then name heuristics) and connector `block` / `ask` permissions
- Runtime control via `getRuntime().setPermissionMode` and `getPermissionMode`

### Conversation History
📄 **Read:** [references/conversation-history.md](references/conversation-history.md)
- `showConversationHistory`, `conversationHistory`, `conversationStorage` (Memory, LocalStorage, Auto) and `persistenceAdapter`
- Managing conversations: `createConversation`, `selectConversation`, `deleteConversation`, `deleteAllConversations`
- Export with `exportConversation` (returns a string), branching with `forkConversation` and `getBranches`
- Conversation events and their arguments

### Multiple-Chat Split View
📄 **Read:** [references/split-view.md](references/split-view.md)
- Opening up to six conversations side by side from the conversation history panel
- Drag-and-drop and "Open in split view" menu, pane limit, per-pane drafts and queues
- `conversationChanged` with `action: selected` when the focused pane changes

### Sources and Citations
📄 **Read:** [references/sources-and-citations.md](references/sources-and-citations.md)
- `Source` fields, supplied per response through `addPromptResponse` details or `prompts[].sources`
- `[n]` citation chips, numbering with `index`, and `showCitations` behaviour
- Link confirmation with `confirmExternalLinks` and `trustedLinkDomains`

### Quote Selected Text
📄 **Read:** [references/quote-selected-text.md](references/quote-selected-text.md)
- Quote in reply from the UI (button, Alt+Q) and `setQuotedText(text | null, sourceMessageId?)`
- 800-character limit with ellipsis, and the quote chip's remove and jump-back behaviour

### Prompt History Recall
📄 **Read:** [references/prompt-history-recall.md](references/prompt-history-recall.md)
- Up and Down arrow recall of earlier prompts, draft restore, and typing ending recall
- Message queue (`allowMessageQueue`, `messageQueued`, `clearQueue`) while a response runs
- Steering (`steering`, `steerRequest`) for messages sent to a running response

### Answer Feedback
📄 **Read:** [references/answer-feedback.md](references/answer-feedback.md)
- `enableFeedback` and the `isResponseHelpful`, `feedbackReasons`, `feedbackComment` fields on prompts
- `responseFeedback` payload: `value` (positive, negative, null), reason ids and labels, comment
- Restoring earlier ratings and the optional transport `sendFeedback` hook

### Smart Auto-Scroll
📄 **Read:** [references/smart-auto-scroll.md](references/smart-auto-scroll.md)
- Follow mode: prompt anchoring, streaming follow, and release on user scroll-up
- Scroll-to-bottom button states and `enableScrollToBottom`
- `scrollToBottom()` method and Ctrl+Down shortcut

### Math Equation Rendering
📄 **Read:** [references/math-equations.md](references/math-equations.md)
- LaTeX math in responses: `$...$` and `\(...\)` inline, `$$...$$` and `\[...\]` display
- KaTeX is loaded lazily through `libraryLoaders.katex`; failures raise `renderError` with `partType: 'math'`

### Mermaid Diagram Rendering
📄 **Read:** [references/mermaid-diagrams.md](references/mermaid-diagrams.md)
- Fenced `mermaid` blocks render as diagram cards with Diagram, Code, Copy and Open-in-canvas actions
- Mermaid is loaded lazily through `libraryLoaders.mermaid`; one repair-and-retry on syntax errors
- Load failures raise `renderError` with `partType: 'diagram'`

### Voice Mode
📄 **Read:** [references/voice-mode.md](references/voice-mode.md)
- Enabling a live voice conversation with `voiceSettings.enable`
- Voice settings (`language`, `speechRate`, `speechPitch`, `voiceName`, `silenceTimeout`, `allowBargeIn`, `adapter`) and the `VoiceAdapter` contract
- Starting and ending with `startVoiceMode()` and `stopVoiceMode()`, tracking with `voiceModeChange`

### Accessibility
📄 **Read:** [references/accessibility.md](references/accessibility.md)
- WAI-ARIA roles and attributes the component sets (textbox, log, status, toolbar, dialog, aria-live)
- Keyboard interaction, including shortcuts implemented in the source but missing from the UG
- Focus management, screen reader announcements and voice mode accessibility

### File Preview
📄 **Read:** [references/file-preview.md](references/file-preview.md)
- File card and preview pane behaviour for generated files
- Supported preview types (PDF, image, Markdown, HTML, text) and new-tab or download-only types
- Create-file formats and the `createTextFile` helper with `sink.file()`

### Budgets and Usage
📄 **Read:** [references/budgets-and-usage.md](references/budgets-and-usage.md)
- Response and conversation token/cost limits with `budgetSettings`
- Model `pricing` (per million tokens) required for cost limits
- `budgetExceeded` event payload and `getConversationUsage()` totals

### Connectors and Skills
📄 **Read:** [references/connectors-and-skills.md](references/connectors-and-skills.md)
- Connectors (`connectors`, tool groups, `enabled`, `status`, per-tool `permission`) and the `@` menu
- Skills (`skills`, `instructions`, `tools`, `sample`) and the `/` menu
- Connector and skill mentions in `promptRequest` and `mentionSelect`, with pointers to `mcpServers` and `allowCustomConnectors`

### AI Primitives
Standalone, controlled UI building blocks for composing your own AI interfaces. Each primitive is created in code with `new XPrimitive(options, host)` and destroyed with `destroy()`. They are not `ejs-` components. Each primitive page lives in the `references/primitives/` folder.

- 📄 **Read:** [references/primitives/prompt-input.md](references/primitives/prompt-input.md) - Custom composer: text, attachments, context chips, toolbar and dictation
- 📄 **Read:** [references/primitives/tool-call.md](references/primitives/tool-call.md) - Single agent tool call with status, approval and output
- 📄 **Read:** [references/primitives/approval-card.md](references/primitives/approval-card.md) - Approve, edit or reject an agent action
- 📄 **Read:** [references/primitives/agent-activity.md](references/primitives/agent-activity.md) - Run status, steps and progress (Card or Compact layout)
- 📄 **Read:** [references/primitives/agent-trace.md](references/primitives/agent-trace.md) - Span tree for inspecting a run, with live updates and error navigation
- 📄 **Read:** [references/primitives/agent-selector.md](references/primitives/agent-selector.md) - Agent picker, with Delegate mode for handing a task to the selected agent
- 📄 **Read:** [references/primitives/model-selector.md](references/primitives/model-selector.md) - Model, thinking level and profile picker grouped by provider
- 📄 **Read:** [references/primitives/conversation-manager.md](references/primitives/conversation-manager.md) - Conversation sidebar with sections, search, rename, pin, archive and delete
- 📄 **Read:** [references/primitives/citation-viewer.md](references/primitives/citation-viewer.md) - Source preview and `[n]` citation pills
- 📄 **Read:** [references/primitives/generative-ui-renderer.md](references/primitives/generative-ui-renderer.md) - Renders untrusted element-tree or A2UI payloads with registered components

## Complete documentation for all 4 toolbar types
- Header Toolbar (`toolbarSettings`) - Global actions and navigation
- Prompt Toolbar (`promptToolbarSettings`) - Actions on user prompts
- Response Toolbar (`responseToolbarSettings`) - Actions on AI responses
- Footer Toolbar (`footerToolbarSettings`) - Input area customization
- ToolbarItemModel interface with 10 properties
- ToolbarItemClickedEventArgs with dataIndex handling
- Tag directive approach: `<e-toolbarsettings>`, `<e-toolbaritem>`
- Property binding approach for dynamic toolbar items
- Common patterns, best practices, and troubleshootingest, promptChanged)
- File upload events (beforeAttachmentUpload, attachmentUploadSuccess, attachmentUploadFailure, attachmentRemoved, **attachmentRemoving**)
- Event arguments: `PromptRequestEventArgs`, `PromptChangedEventArgs`, `StopRespondingEventArgs`, `AttachmentClickEventArgs`, **`RemovingEventArgs`** (from `@syncfusion/ej2-inputs`)
- Event handling patterns and best practices

### File Attachments
📄 **Read:** [references/file-attachments.md](references/file-attachments.md)
- File attachment configuration
- Upload handling and validation
- File size and type restrictions
- Attachment display and management
- Custom attachment templates (attachmentTemplate)

### Toolbar Configuration
📄 **Read:** [references/toolbar-items.md](references/toolbar-items.md)
- Toolbar customization
- Built-in speech-to-text with `speechToTextSettings` (recommended approach)
- SpeechToTextSettingsModel with 11 configurable properties
- ButtonSettingsModel and TooltipSettingsModel interfaces
- 4 speech events: onStart, onStop, transcriptChanged, onError
- Event arguments: StartListeningEventArgs, StopListeningEventArgs, TranscriptChangedEventArgs, ErrorEventArgs
- Language support with 10+ language codes (en-US, es-ES, fr-FR, de-DE, ja-JP, etc.)
- Interim results handling with `allowInterimResults`
- Custom Web Speech API implementation (alternative approach)
- Text-to-speech setup and configuration
- Browser compatibility and error handling
- Regenerate responses with `e-assist-regenerate` icon, response navigation UI, and the `regeneratedResponses` property
- **Toolbar item alignment** with the `align` property (`Left`, `Center`, `Right`) — available on every `ToolbarItemModel` and across all four toolbar types

### Templates & Custom Rendering
📄 **Read:** [references/templates.md](references/templates.md)
- Template system overview
- Prompt templates
- Response templates
- **Response animation template** (`responseAnimationTemplate`) for branded loading states shown while a response is being generated and removed once `addPromptResponse()` is called
- Custom template creation

### AI Service Integration
📄 **Read:** [references/ai-integrations.md](references/ai-integrations.md)
- Azure OpenAI integration setup
- Gemini integration
- Lite-LLM integration
- Model Context Protocol (MCP) integration
- Ollama integration
- Security best practices and API management

### Speech Features
📄 **Read:** [references/speech-features.md](references/speech-features.md)
- Speech-to-text setup and configuration
- Text-to-speech setup and configuration
- Audio handling
- Browser compatibility considerations

---

### Methods (Generative UI)
| Method | Description |
|--------|-------------|
| `registerToolUI({ toolName, template, handler })` | Stores a tool's template and handler. The current source does not render stored templates, so do not rely on it for rendering. See [Generative UI](references/generative-ui.md). |
| `executePrompt(prompt)` | Programmatically triggers a new prompt/response cycle, useful for chaining follow-up AI responses after a tool interaction. |

---

## Quick Start Example

Here's a minimal working example to get started:

```typescript
import { Component } from '@angular/core';
import { AIAssistViewModule } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
  imports: [AIAssistViewModule],
  standalone: true,
  selector: 'app-root',
  template: `
    <div ejs-aiassistview 
      id='aiAssistView'
      [promptSuggestions]="suggestions"
      (promptRequest)="onPromptRequest($event)">
    </div>
  `,
  styles: [`
    :host ::ng-deep #aiAssistView {
      height: 100vh;
    }
  `]
})
export class AppComponent {
  suggestions = [
    'What is Angular?',
    'How to create components?',
    'Explain dependency injection'
  ];

  onPromptRequest(args: any) {
    // Handle prompt and provide response
    setTimeout(() => {
      const response = 'This is a sample response from your AI service.';
      // Add response using component method
    }, 1000);
  }
}
```

---

## Common Patterns

### Pattern 1: Basic Conversation Flow
1. Initialize component with suggestions
2. User enters prompt
3. `promptRequest` event fires
4. Call your AI service
5. Use `addPromptResponse()` to display result
6. Conversation history maintained automatically

### Pattern 2: AI Service Integration with Streaming
1. Enable streaming with `[enableStreaming]="true"`
2. Configure AI provider credentials (OpenAI, Gemini, etc.)
3. In `promptRequest` event, call provider API with streaming
4. Use `ReadableStream` for chunked responses
5. Handle `stopRespondingClick` event for cancellation
6. Update UI with `addPromptResponse()` incrementally

### Pattern 3: Custom View Management with activeView
1. Define multiple view types (Assist, Custom)
2. Use `[activeView]="currentIndex"` to control display
3. Switch between views programmatically based on user action
4. Track view history for back/forward navigation
5. Each view can have different configuration
6. Maintain separate state per view

### Pattern 4: Complete Toolbar Configuration
1. Configure header toolbar for global actions (new chat, export, settings)
2. Set up prompt toolbar for user prompt actions (edit, copy, retry)
3. Add response toolbar for AI response actions (copy, regenerate, like/dislike)
4. Configure footer toolbar for input actions (formatting, attachments)
5. Use tag directive or property binding approach
6. Handle `itemClicked` events with `dataIndex` for context
7. Use the `align` property on each `ToolbarItemModel` to position primary actions on the `Left` and secondary actions (Settings, Export) on the `Right`

### Pattern 5: Speech-Enabled Interface
1. Configure `speechToTextSettings` with language and options
2. Enable `allowInterimResults` for real-time transcription
3. Handle speech events: `onStart`, `onStop`, `transcriptChanged`, `onError`
4. Automatically submit recognized text as prompts
5. Provide visual feedback during listening state

### Pattern 6: Event-Driven Actions with Typed Arguments
1. Use `PromptRequestEventArgs` to access prompt, attachedFiles, and cancel flag
2. Use `PromptChangedEventArgs` for real-time input validation
3. Handle `StopRespondingEventArgs` to cancel long-running requests
4. Use `beforeAttachmentUpload` for file validation
5. Use `promptRequest` `args.mentions` to read the connectors and skills mentioned in a prompt

### Pattern 7: Reasoning Summary and Tool Calls
1. Keep `showReasoning` and `showToolCalls` `true` (both default to `true`)
2. Pass `reasoning` and `reasoningDurationMs` in the `details` argument of `addPromptResponse`
3. Set `reasoningEffort` (`minimal`, `low`, `medium`, `high`) for reasoning models
4. See [Chain of Thoughts](references/chain-of-thoughts.md)

### Pattern 8: Generative UI (Model-Driven Cards and Forms)
1. Set `[generativeUi]="true"` on the AI AssistView
2. The model calls `show_ui` with `type` (`card`, `form` or `buttons`), `title`, `fields` and `actions`
3. A form waits for the user; read the `{ action, values }` answer, or `{ skipped: true }`
4. For your own UI specs, use the Generative UI Renderer primitive
5. Do not write `blockType` JSON blocks or rely on `registerToolUI` rendering: the source does not read them (see [Generative UI](references/generative-ui.md))

### Pattern 9: Response Metrics
1. Keep `showResponseMetrics` `true` (the default) to show the duration and token usage under each response
2. Pass `usage` (`inputTokens`, `cachedInputTokens`, `outputTokens`, `reasoningTokens`) and `timing` (`durationMs`, `ttftMs`, `streamMs`) in the `details` argument of `addPromptResponse`
3. Set `showResponseMetrics` to `false` to hide the metrics
4. See [Telemetry](references/telemetry.md)

### Pattern 10: Connectors and Skills in the Prompt
1. Configure `connectors`, `skills` and `mcpServers` on the AI AssistView
2. Read the mentioned ids in `args.mentions` of the `promptRequest` event
3. Use `mentionSelect` with `cancel` to block a selection your app does not allow
4. See [Connectors and Skills](references/connectors-and-skills.md)

---

## Key Properties

| Property | Type | Default | When to Use |
|----------|------|---------|------------|
| `prompt` | string | `''` | Pre-fill prompt text |
| `promptPlaceholder` | string | `'Type prompt for assistance...'` | Guide user input |
| `promptSuggestions` | string[] | `[]` | Provide quick starting prompts |
| `prompts` | object[] | `[]` | Initialize conversation history |
| `showClearButton` | boolean | `false` | Show button to clear input |
| `enableScrollToBottom` | boolean | `true` | Show scroll-to-bottom indicator |
| `responseAnimationTemplate` | string \| object | `''` | Customize the loading indicator/animation shown in place of a response while it is being generated |

### Layout & Appearance
| Property | Type | Default | When to Use |
|----------|------|---------|------------|
| `width` | string \| number | `'100%'` | Set container width |
| `height` | string \| number | `'100%'` | Set container height |
| `cssClass` | string | `''` | Apply custom CSS styling and themes |
| `showHeader` | boolean | `true` | Control header visibility |
| `htmlAttributes` | object | `{}` | Add custom HTML attributes (aria-*, data-*, etc.) |

### Streaming & Features
| Property | Type | Default | When to Use |
|----------|------|---------|------------|
| `enableStreaming` | boolean | `false` | Enable real-time streaming responses |
| `speechToTextSettings` | SpeechToTextSettingsModel | `null` | Configure built-in speech recognition |
| `textToSpeechSettings` | `TextToSpeechSettingsModel` | `null` | Configure built-in Text-to-speech support|
| `activeView` | number | `0` | Programmatically switch between views |
| `showResponseMetrics` | boolean | `true` | Show the duration and token usage under each response |
| `connectors` | Connector[] | `[]` | Connectors that the `@` mention lists and the model can use |
| `skills` | Skill[] | `[]` | Skills that the `/` mention lists |

### Globalization
| Property | Type | Default | When to Use |
|----------|------|---------|------------|
| `locale` | string | `'en-US'` | Set language/culture (en-US, es-ES, fr-FR, de-DE, ja-JP, ar-SA, etc.) |
| `enableRtl` | boolean | `false` | Enable right-to-left text direction (Arabic, Hebrew, Persian, Urdu) |
| `enablePersistence` | boolean | `false` | Save component state between page reloads |
| `conversationStorage` | string | `Auto` | Where conversations are saved: `Memory`, `LocalStorage` or `Auto` |

### Toolbar Configuration
| Property | Type | Default | When to Use |
|----------|------|---------|------------|
| `toolbarSettings` | ToolbarSettingsModel | `null` | Configure header toolbar (global actions) |
| `promptToolbarSettings` | PromptToolbarSettingsModel | `null` | Configure prompt toolbar (edit, copy, retry) |
| `responseToolbarSettings` | ResponseToolbarSettingsModel | `null` | Configure response toolbar (copy, regenerate, like/dislike) |
| `footerToolbarSettings` | FooterToolbarSettingsModel | `null` | Configure footer toolbar (formatting, attachments)

---

## Common Use Cases

1. **Customer Support Chatbot:** Build customer service interfaces with knowledge base integration
2. **Code Assistant:** Create coding helpers with AI that can review and suggest code
3. **Content Writer Assistant:** Implement writing tools with grammar and style suggestions
4. **Data Analysis Tool:** Create interfaces for users to query and analyze data through natural language
5. **Learning Platform:** Build educational assistants that answer student questions
6. **Internal Knowledge Bot:** Create enterprise assistants for company documentation and FAQs
7. **Multi-language Support:** Implement translation and localization features
8. **Accessibility Assistant:** Provide reading aid or instruction assistance
9. **Reasoning Visualization:** Show the model's reasoning above each answer with `showReasoning`, `reasoning` and `reasoningDurationMs`
10. **Generative UI Applications:** Let the model show cards, forms and buttons inline within AI responses with `generativeUi`
11. **Per-Response Metrics:** Show duration and token usage on every AI response with `showResponseMetrics` and the `usage` and `timing` details of `addPromptResponse`
12. **Connector and Skill Mentions:** Use `@` and `/` mentions to route a prompt to a connector or skill, and read `args.mentions` in `promptRequest` to add their context before sending
16. **Branded Loading States:** Use `responseAnimationTemplate` to show a custom loader, branded spinner, or progress indicator while the AI response is being generated — the template is removed automatically once `addPromptResponse()` is called
17. **Aligned Toolbar Layouts:** Use the `align` property on each `ToolbarItemModel` to position primary actions (`Left`), centered quick actions (`Center`), and secondary actions like Settings/Export (`Right`) — works across all four toolbar types
18. **Confirm or Cancel Attachment Removal:** Use the `attachmentRemoving` event (with `RemovingEventArgs`) to intercept a file removal before it happens — set `args.cancel = true` to keep the file attached, or perform cleanup (revoke object URLs, free preview state) before the file is detached

---
