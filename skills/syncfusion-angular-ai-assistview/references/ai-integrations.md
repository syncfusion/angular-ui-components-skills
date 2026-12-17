# AI Service Integration Guide

## Table of Contents
- [Integration Overview](#integration-overview)
- [Azure OpenAI Integration](#azure-openai-integration)
- [Gemini Integration](#gemini-integration)
- [Lite-LLM Integration](#lite-llm-integration)
- [Model Context Protocol (MCP) Integration](#model-context-protocol-mcp-integration)
- [Ollama Integration](#ollama-integration)
- [Security Best Practices](#security-best-practices)

---

## Integration Overview

The AI AssistView component integrates seamlessly with multiple AI service providers. Each integration requires proper configuration, API credentials, and secure handling of sensitive information.

### General Integration Pattern

```typescript
@Component({
  imports: [AIAssistViewModule],
  standalone: true,
  selector: 'app-root',
  template: `
    <div ejs-aiassistview 
      #aiAssistViewComponent
      id='aiAssistView'
      (promptRequest)="onPromptRequest($event)">
    </div>
  `
})
export class AppComponent {
  @ViewChild('aiAssistViewComponent')
  public aiAssistViewComponent!: AIAssistViewComponent;

  async onPromptRequest(args: any) {
    const userPrompt = args.prompt;
    
    try {
      // Call your AI service
      const response = await this.callAIService(userPrompt);
      
      // Display response in component
      this.aiAssistViewComponent.addPromptResponse(response);
    } catch (error) {
      console.error('AI service error:', error);
      const errorMessage = 'Sorry, I encountered an error processing your request.';
      this.aiAssistViewComponent.addPromptResponse(errorMessage);
    }
  }

  private async callAIService(prompt: string): Promise<string> {
    // Implementation depends on chosen provider
    return '';
  }
}
```

---

## Azure OpenAI Integration

Integrate Azure OpenAI to leverage GPT models:

### Prerequisites

- Azure Account with Azure OpenAI resource
- API Key and Endpoint from Azure Portal
- Deployment name (e.g., gpt-4o-mini)
- API version

### Implementation

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewModule, AIAssistViewComponent } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
  imports: [AIAssistViewModule],
  standalone: true,
  selector: 'app-root',
  template: `
    <div ejs-aiassistview 
      #aiAssistViewComponent
      id='aiAssistView'
      (promptRequest)="onPromptRequest($event)">
    </div>
  `
})
export class AppComponent {
  @ViewChild('aiAssistViewComponent')
  public aiAssistViewComponent!: AIAssistViewComponent;

  private readonly AZURE_API_KEY = 'your-api-key';
  private readonly AZURE_ENDPOINT = 'https://your-resource.openai.azure.com';
  private readonly AZURE_DEPLOYMENT = 'gpt-4o-mini';
  private readonly AZURE_API_VERSION = '2024-08-01-preview';

  async onPromptRequest(args: any) {
    const userPrompt = args.prompt;
    
    try {
      const response = await this.callAzureOpenAI(userPrompt);
      this.aiAssistViewComponent.addPromptResponse(response);
    } catch (error) {
      this.aiAssistViewComponent.addPromptResponse('Error: Unable to process your request.');
    }
  }

  private async callAzureOpenAI(prompt: string): Promise<string> {
    const url = `${this.AZURE_ENDPOINT}/openai/deployments/${this.AZURE_DEPLOYMENT}/chat/completions?api-version=${this.AZURE_API_VERSION}`;

    const response = await fetch(url, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'api-key': this.AZURE_API_KEY
      },
      body: JSON.stringify({
        messages: [
          {
            role: 'user',
            content: prompt
          }
        ],
        temperature: 0.7,
        max_tokens: 800
      })
    });

    if (!response.ok) {
      throw new Error(`Azure OpenAI error: ${response.statusText}`);
    }

    const data = await response.json();
    return data.choices[0].message.content;
  }
}
```

### Security Note

Never expose API keys in client-side code. Use a backend proxy or environment variables:

```typescript
// In environment.ts
export const environment = {
  production: false,
  aiServiceUrl: 'http://localhost:3000/api/ai' // Backend proxy
};

// In component
private readonly AI_SERVICE_URL = environment.aiServiceUrl;

async callAIService(prompt: string): Promise<string> {
  const response = await fetch(`${this.AI_SERVICE_URL}/chat`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ prompt })
  });
  
  const data = await response.json();
  return data.response;
}
```

---

## Gemini Integration

Integrate Google's Gemini API:

### Setup

```typescript
@Component({
  imports: [AIAssistViewModule],
  standalone: true,
  selector: 'app-root',
  template: `
    <div ejs-aiassistview 
      #aiAssistViewComponent
      id='aiAssistView'
      (promptRequest)="onPromptRequest($event)">
    </div>
  `
})
export class AppComponent {
  @ViewChild('aiAssistViewComponent')
  public aiAssistViewComponent!: AIAssistViewComponent;

  private readonly GEMINI_API_KEY = 'your-gemini-api-key';
  private readonly GEMINI_API_URL = 'https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent';

  async onPromptRequest(args: any) {
    const userPrompt = args.prompt;
    
    try {
      const response = await this.callGeminiAPI(userPrompt);
      this.aiAssistViewComponent.addPromptResponse(response);
    } catch (error) {
      this.aiAssistViewComponent.addPromptResponse('Error: Gemini API call failed.');
    }
  }

  private async callGeminiAPI(prompt: string): Promise<string> {
    const url = `${this.GEMINI_API_URL}?key=${this.GEMINI_API_KEY}`;

    const response = await fetch(url, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        contents: [
          {
            parts: [
              {
                text: prompt
              }
            ]
          }
        ],
        generationConfig: {
          temperature: 0.7,
          maxOutputTokens: 800
        }
      })
    });

    if (!response.ok) {
      throw new Error(`Gemini API error: ${response.statusText}`);
    }

    const data = await response.json();
    return data.candidates[0].content.parts[0].text;
  }
}
```

---

## Lite-LLM Integration

Use Lite-LLM for unified access to multiple LLM providers:

```typescript
@Component({
  imports: [AIAssistViewModule],
  standalone: true,
  selector: 'app-root',
  template: `
    <div ejs-aiassistview 
      #aiAssistViewComponent
      id='aiAssistView'
      (promptRequest)="onPromptRequest($event)">
    </div>
  `
})
export class AppComponent {
  @ViewChild('aiAssistViewComponent')
  public aiAssistViewComponent!: AIAssistViewComponent;

  private readonly LITE_LLM_API_KEY = 'your-lite-llm-key';
  private readonly LITE_LLM_URL = 'http://localhost:4000'; // Local Lite-LLM server

  async onPromptRequest(args: any) {
    const userPrompt = args.prompt;
    
    try {
      const response = await this.callLiteLLM(userPrompt);
      this.aiAssistViewComponent.addPromptResponse(response);
    } catch (error) {
      this.aiAssistViewComponent.addPromptResponse('Error: Lite-LLM call failed.');
    }
  }

  private async callLiteLLM(prompt: string): Promise<string> {
    const response = await fetch(`${this.LITE_LLM_URL}/chat/completions`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${this.LITE_LLM_API_KEY}`
      },
      body: JSON.stringify({
        model: 'gpt-3.5-turbo', // Or any model supported by Lite-LLM
        messages: [
          {
            role: 'user',
            content: prompt
          }
        ],
        temperature: 0.7
      })
    });

    if (!response.ok) {
      throw new Error(`Lite-LLM error: ${response.statusText}`);
    }

    const data = await response.json();
    return data.choices[0].message.content;
  }
}
```

---

## Model Context Protocol (MCP) Integration

AI AssistView supports Model Context Protocol (MCP) in two ways:

1. **Remote MCP servers in the component** (source-backed). The [mcpServers](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#mcpservers) property lists remote MCP servers the model can call. It is used by the OpenAI Responses provider (`OpenAIProvider`), which the component sends requests through. Users can also add servers when [allowCustomConnectors](https://ej2.syncfusion.com/angular/documentation/api/ai-assistview#allowcustomconnectors) is `true`.
2. **A custom backend** (UG sample). The UG sample uses an application-owned Express server that calls OpenAI, exposes an MCP-style `fs.read` tool, and reads the files the prompt names. The server code is application code; none of its endpoints are component APIs.

Use option 1 when the MCP servers are remote URLs and the provider is the OpenAI Responses API. Use option 2 when your own server must read files or orchestrate the model.

### Overview

Remote MCP servers are represented as connectors. Their tools appear in the `@` menu and in the Skills & connectors view, where users enable them and set tool permissions. Tools of an MCP server ask for approval until the user allows them.

### Prerequisites (remote MCP)

- `@syncfusion/ej2-angular-interactive-chat` installed and AI AssistView rendered (see [Getting Started](getting-started.md)).
- An OpenAI Responses endpoint that your application serves (for example `/ai/openai/responses`). The `OpenAIProvider` `url` points at it. Keep the OpenAI API key on the server.
- The URL of each MCP server to use.

### Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `mcpServers` | `McpServer[]` | `[]` | Remote MCP servers the model can use. Replaces the deprecated provider option `mcpServers` when set. |
| `allowCustomConnectors` | `boolean` | `false` | Lets users add their own remote MCP servers in the Skills & connectors view. The provider must support MCP. |
| `connectors` | `Connector[]` | `[]` | Connectors (tool groups) the assistant can use. When empty, the provider's connectors are used. |
| `provider` | `Transport` | `null` | Transport the requests go through, for example `new OpenAIProvider({ url })`. |
| `providers` | `ProviderEntry[]` | `[]` | Several providers. When not empty, `provider` and `serverUrl` are ignored. |

`McpServer` fields:

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | `string` | Yes | Connector id (letters, digits, `_`, `-`). Also the MCP server label. |
| `name` | `string` | Yes | Display name. |
| `url` | `string` | Yes | Server URL, for example `https://mcp.deepwiki.com/mcp`. |
| `description` | `string` | No | Shown in the Skills & connectors view. Defaults to the URL. |
| `authorization` | `string` | No | OAuth access token or API key, sent as a bearer token. |
| `headers` | `{ [key: string]: string }` | No | Extra headers sent to the MCP server. |
| `glyph` | `string` | No | Two-letter badge. Defaults to the first letters of `name`. |
| `color` | `string` | No | Badge colour. |

### Events

| Event | Arguments | When it fires |
|---|---|---|
| `customConnectorAdd` | `connectorName`, `url`, `headers`, `status`, `cancel` | The user adds a remote MCP server and the provider has no `connect` method. The connector is listed unless `cancel` is set. |
| `assistEvent` | `eventName`, `payload` | Generic event. Used for `renderError` (see [Math Equations](math-equations.md)). |

`CustomConnectorAddEventArgs` fields:

| Field | Type | Description |
|---|---|---|
| `connectorName` | `string` | Name the user entered. |
| `url` | `string` | Server URL the user entered. Your host uses it to reach the server. |
| `headers` | `{ [name: string]: string }` | Request headers. Includes `Authorization: Bearer <token>` when a token was entered. |
| `status` | `'connected' \| 'needs_auth' \| 'error'` | Status the connector is listed with. Default `connected`. |
| `cancel` | `boolean` | Set to `true` to keep the connector out of the list. Default `false`. |

### Angular Example: Remote MCP Servers

The example passes one remote MCP server to the OpenAI Responses provider and lets users add more.

```typescript
import { Component } from '@angular/core';
import { AIAssistViewModule, OpenAIProvider, McpServer, CustomConnectorAddEventArgs } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
        <ejs-aiassistview
            id="aiAssistView"
            [provider]="provider"
            [mcpServers]="mcpServers"
            [allowCustomConnectors]="true"
            (customConnectorAdd)="onCustomConnectorAdd($event)">
        </ejs-aiassistview>
    `
})
export class AppComponent {
    // Requests go to your server, which holds the OpenAI API key.
    public provider = new OpenAIProvider({ url: '/ai/openai/responses' });

    public mcpServers: McpServer[] = [
        {
            id: 'deepwiki',
            name: 'DeepWiki',
            url: 'https://mcp.deepwiki.com/mcp',
            description: 'Answers questions about GitHub repositories.'
        }
    ];

    public onCustomConnectorAdd = (args: CustomConnectorAddEventArgs): void => {
        if (!args.url?.startsWith('https://')) {
            args.cancel = true; // keep non-HTTPS servers out of the list
        }
    };
}
```

### Default Behaviour (remote MCP)

- Each server is listed as a connector with status `connected` and transport "Remote MCP".
- Its tools are discovered when the model first uses the server.
- Tool calls ask for approval until the user allows them; the approval card is reused for each call.
- A connector is shown only when the selected model's provider supports MCP servers.

### Edge Cases (remote MCP)

- **Empty `mcpServers`**: no MCP connectors are listed. Other connectors still appear.
- **Provider without MCP support**: MCP connectors are hidden for models that do not support them.
- **Provider with `connect`**: sign-in is handled by the provider and `customConnectorAdd` does not fire.
- **Token entered by the user**: it is kept in memory for the session and is not saved with the preferences.
- **Deprecated provider option**: `OpenAIProvider({ mcpServers })` still works, but the `mcpServers` property overrides it when set.

### Restrictions (remote MCP)

- The model calls MCP servers through the OpenAI Responses API. Other providers do not list MCP servers.
- `authorization` values are sent to the browser when set in component options. Do not put long-lived secrets in client code; have the server add them.
- `allowCustomConnectors` only works with a provider that supports MCP.

### Best Practices (remote MCP)

- Hold API keys and MCP tokens on your server. Use a proxy URL in `OpenAIProvider`.
- Use `customConnectorAdd` to validate URLs (for example, require HTTPS) and to cancel unwanted servers.
- Keep tool permissions at `ask` until users trust a server.
- Give each server a short, stable `id`. The id is the connector id and the label in approval cards.

### Custom Backend Sample (UG)

The UG sample is an application-owned backend and an Angular page that calls it. It is not a component feature. Its pieces are:

- **Server** (`mcp-server.mjs`, Node.js ESM, `express`, `cors`, `@modelcontextprotocol/sdk`): `GET /events` (SSE stream), `POST /messages`, `POST /assist/chat` (REST endpoint the app calls) and `POST /assist/clear` (resets a session). It registers `text.generate` (OpenAI Chat Completions) and `fs.read` (reads a UTF-8 file under `FS_BASE_DIR` only). It keeps session history in memory by `sessionId`.
- **Connectors and skills**: the mentioned connector, skill and file ids arrive in the `mentions` field of `promptRequest`. The server reads the files it names and adds them to the conversation. See [Connectors and Skills](connectors-and-skills.md).
- **Client**: the `promptRequest` handler posts the prompt and `sessionId` to `http://localhost:3000/assist/chat`, then streams the Markdown reply with `marked` through `addPromptResponse`. The session id is kept in `localStorage`.

Setup and run:

```bash
npm install express cors @modelcontextprotocol/sdk   # in the server folder
node mcp-server.mjs                                  # start the server (set OPENAI_API_KEY and FS_BASE_DIR)
ng serve                                             # start the Angular app
```

Set `OPENAI_API_KEY` in the server environment only. The sample code embeds a key placeholder; do not ship client code that calls OpenAI with a key.

Troubleshooting for the custom backend:

- `401/403 from OpenAI`: check `OPENAI_API_KEY` and the model name.
- `File path errors`: check that `FS_BASE_DIR` is set and that paths are relative to it.
- `CORS issues`: allow `http://localhost:4200` in the server.
- `SSE stream`: run `curl -N http://localhost:3000/events` to check the stream.

---

## Ollama Integration

Integrate with local Ollama LLM service:

```typescript
@Component({
  imports: [AIAssistViewModule],
  standalone: true,
  selector: 'app-root',
  template: `
    <div ejs-aiassistview 
      #aiAssistViewComponent
      id='aiAssistView'
      (promptRequest)="onPromptRequest($event)">
    </div>
  `
})
export class AppComponent {
  @ViewChild('aiAssistViewComponent')
  public aiAssistViewComponent!: AIAssistViewComponent;

  private readonly OLLAMA_URL = 'http://localhost:11434';
  private readonly MODEL = 'llama2'; // or other available model

  async onPromptRequest(args: any) {
    const userPrompt = args.prompt;
    
    try {
      const response = await this.callOllama(userPrompt);
      this.aiAssistViewComponent.addPromptResponse(response);
    } catch (error) {
      this.aiAssistViewComponent.addPromptResponse('Error: Ollama service unavailable.');
    }
  }

  private async callOllama(prompt: string): Promise<string> {
    const response = await fetch(`${this.OLLAMA_URL}/api/generate`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        model: this.MODEL,
        prompt: prompt,
        stream: false,
        temperature: 0.7
      })
    });

    if (!response.ok) {
      throw new Error(`Ollama error: ${response.statusText}`);
    }

    const data = await response.json();
    return data.response;
  }
}
```

---

## Security Best Practices

### 1. Protect API Keys

```typescript
// ❌ DO NOT: Expose keys in client code
const apiKey = 'sk-your-actual-key';

// ✅ DO: Use backend proxy
const response = await fetch('/api/chat', {
  method: 'POST',
  body: JSON.stringify({ prompt })
});
```

### 2. Use Environment Variables

```typescript
// environment.ts
export const environment = {
  apiEndpoint: 'https://api.example.com'
};

// component.ts
import { environment } from '../environments/environment';
const endpoint = environment.apiEndpoint;
```

### 3. Implement Rate Limiting

```typescript
private lastRequestTime = 0;
private readonly REQUEST_DELAY = 1000; // 1 second minimum

async onPromptRequest(args: any) {
  const now = Date.now();
  if (now - this.lastRequestTime < this.REQUEST_DELAY) {
    this.aiAssistViewComponent.addPromptResponse('Please wait before sending another prompt.');
    return;
  }
  
  this.lastRequestTime = now;
  // Process prompt
}
```

### 4. Validate and Sanitize Input

```typescript
private sanitizeInput(input: string): string {
  return input
    .trim()
    .substring(0, 5000) // Limit length
    .replace(/<[^>]*>/g, ''); // Remove HTML tags
}

async onPromptRequest(args: any) {
  const sanitized = this.sanitizeInput(args.prompt);
  // Use sanitized prompt
}
```

### 5. Handle Errors Gracefully

```typescript
async callAIService(prompt: string): Promise<string> {
  try {
    // API call
  } catch (error) {
    if (error instanceof Error) {
      if (error.message.includes('401')) {
        return 'Authentication failed. Please check your credentials.';
      } else if (error.message.includes('429')) {
        return 'Too many requests. Please try again later.';
      }
    }
    return 'An unexpected error occurred. Please try again.';
  }
}
```

---

## Streaming Responses

For providers supporting streaming, update responses progressively:

```typescript
async onPromptRequest(args: any) {
  const userPrompt = args.prompt;
  let accumulatedResponse = '';
  
  try {
    const response = await fetch('your-api-endpoint', {
      method: 'POST',
      body: JSON.stringify({ prompt: userPrompt })
    });
    
    if (!response.body) return;
    
    const reader = response.body.getReader();
    const decoder = new TextDecoder();
    
    while (true) {
      const { done, value } = await reader.read();
      if (done) break;
      
      const chunk = decoder.decode(value);
      accumulatedResponse += chunk;
      
      // Update UI with accumulated response
      this.aiAssistViewComponent.addPromptResponse(accumulatedResponse);
    }
  } catch (error) {
    this.aiAssistViewComponent.addPromptResponse('Streaming error occurred.');
  }
}
```

