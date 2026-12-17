# Generative UI Renderer Primitive in Angular AI AssistView

> **Documented from source.** There is no UG primitive page for the Generative UI Renderer. This reference is written from `src/primitives/generative-ui-renderer/` (`generative-ui-renderer.ts`, `core.ts`, `catalog.ts`, `index.ts`). The UG page `ai-assistview/generative-ui.md` describes a different feature, the AI AssistView tool registry (`registerToolUI` and `addPromptResponse`). See [Source Notes](#source-notes).

## Table of Contents
- [Overview](#overview)
- [Import](#import)
- [Payload Formats](#payload-formats)
- [Properties](#properties)
- [Limits](#limits)
- [Events](#events)
- [Methods](#methods)
- [Component Definitions and Catalogs](#component-definitions-and-catalogs)
- [Templates](#templates)
- [Angular Usage](#angular-usage)
- [Default Behaviour](#default-behaviour)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Source Notes](#source-notes)

---

## Overview

The **Generative UI Renderer** (`GenerativeUIRendererPrimitive`) renders untrusted UI payloads from an AI service. The payload is an element tree (`Elements` format) or an A2UI message or message array (A2UI `v1.0` or `v0.9.1`). The primitive ships **no components**. Your application registers them, either one at a time with `registerComponent` or as a catalog with `registerCatalog`.

The primitive owns reading, validation, sanitization, data binding, actions, render states and fallbacks. Your application controls the inputs: `payload`, `data`, `streaming` and `errorText`.

The primitive is not an Angular component tag. Create it with `new GenerativeUIRendererPrimitive(options, element)` (or `appendTo`) from an Angular component, and call `destroy()` in `ngOnDestroy`.

**Related:** [Generative UI](../generative-ui.md) for the AI AssistView tool registry, which is a separate feature. [Assist View Basics](../assist-view-basics.md).

---

## Import

```typescript
import { GenerativeUIRendererPrimitive } from '@syncfusion/ej2-angular-interactive-chat';
```

Other names exported from the package through `src/primitives/generative-ui-renderer/index.ts`:

| Name | Kind | Purpose |
|---|---|---|
| `GenerativeUIRendererPrimitive` | class | The renderer. |
| `GenerativeUILimits` | class | The `limits` child property. |
| `A2UI_VERSION` | `'1.0'` | The A2UI version the primitive uses by default. |
| `A2UI_SUPPORTED_VERSIONS` | `['0.9.1', '1.0']` | A2UI versions the primitive reads. |
| `fromA2ui`, `resolvePointer`, `parseMarkdown` | functions | Helpers for A2UI and markdown. |
| `GenerativeUICatalog`, `GenerativeUICatalogComponent`, `GenerativeUICatalogHandle`, `GenerativeUICatalogFunction`, `GenerativeUICatalogContext`, `GenerativeUICatalogInfo` | types | Catalog contract. |
| `catalogFromSchema` | function | Builds a catalog from a schema and implementations. |
| `GenerativeUIFormat`, `GenerativeUIRenderState`, `GenerativeUIValidationMode`, `GenerativeUIPropSchema`, `GenerativeUIPatchOperation`, `GenerativeUIIssue`, `GenerativeUIA2uiError`, `GenerativeUIMarkdownNode` | types | Payload and state types. |

---

## Payload Formats

| Format | Shape | Notes |
|---|---|---|
| `Elements` | `{ root: string, elements: { [id: string]: { type, props, children? } } }` | A flat element tree. `root` names the root element id. |
| `A2UI` | An A2UI message, or an array of messages, in `v1.0` or `v0.9.1` | Surfaces are selected with `a2uiSurfaceId` and `a2uiCatalogIds`. |

`format` is `Auto` by default, which detects the format. The payload may also be the JSON text of either format.

---

## Properties

Defaults come from the `@Property` declarations in `generative-ui-renderer.ts`.

### Input

| Property | Type | Default | Description |
|---|---|---|---|
| `payload` | `object \| object[] \| string` | `null` | The payload: an element tree, an A2UI message or message array, or the JSON text of either. |
| `format` | `'Auto' \| 'Elements' \| 'A2UI'` | `'Auto'` | The payload format. `Auto` detects it. |
| `data` | `object` | `null` | The data model. Bound props read from it. It wins over the payload's own `data`. |
| `streaming` | `boolean` | `false` | Whether more patches are coming. Pending children render skeletons while it is `true`. |
| `errorText` | `string` | `''` | An application-level failure, such as a broken stream. A value puts the control in the `Error` state. |

### A2UI

| Property | Type | Default | Description |
|---|---|---|---|
| `a2uiSurfaceId` | `string` | `''` | The A2UI surface this control renders. Empty accepts the first surface seen. |
| `a2uiCatalogIds` | `string[]` | `[]` | Accepted A2UI catalog ids. Empty accepts every registered catalog. |
| `a2uiVersions` | `string[]` | `['0.9.1', '1.0']` | A2UI versions accepted. |

### Actions, validation and security

| Property | Type | Default | Description |
|---|---|---|---|
| `allowedActions` | `string[]` | `[]` | Action names that may be wired. By default no action is wired. |
| `validationMode` | `'Lenient' \| 'Strict'` | `'Lenient'` | `Lenient` keeps the rest of the surface when a node fails. `Strict` rejects the whole payload on any error. |
| `allowDataImageUrls` | `boolean` | `false` | Whether a `url` prop may be a raster `data:image` URL. |
| `redactionSettings` | `RedactionSettings` | `null` | Redaction applied to data handed to templates and events. |

### Display

| Property | Type | Default | Description |
|---|---|---|---|
| `title` | `string` | `''` | Title of the control. |
| `showIssueDetails` | `boolean` | `true` | Shows the details of validation issues. |
| `showRetry` | `boolean` | `true` | Shows a Retry action in the error panel. |
| `errorIconCss`, `warningIconCss`, `retryIconCss` | `string` | `''` | Icon CSS classes for the error, warning and retry controls. |

---

## Limits

`limits` is a `GenerativeUILimits` child property. Limits are applied before and during rendering.

| Field | Type | Default | Description |
|---|---|---|---|
| `limits.maxPayloadBytes` | `number` | `262144` | Largest payload accepted, in bytes (256 KB). |
| `limits.maxNodes` | `number` | `500` | Largest number of nodes rendered. |
| `limits.maxDepth` | `number` | `16` | Deepest nesting level rendered. |
| `limits.maxChildren` | `number` | `100` | Most children one node may have. |
| `limits.maxStringLength` | `number` | `4000` | Longest string prop accepted. |

---

## Events

| Event | Args | Fires when |
|---|---|---|
| `action` | `GenerativeUIActionEventArgs` | A wired component event triggers an action in `allowedActions`. Set `cancel` to stop it. |
| `dataChange` | `GenerativeUIDataChangeEventArgs` | A bound value changes through a component. Set `cancel` to keep the value. |
| `validationComplete` | `GenerativeUIValidationEventArgs` | Validation of a payload has finished. |
| `renderStateChange` | `GenerativeUIRenderStateEventArgs` | The render state changes. |
| `nodeError` | `GenerativeUINodeErrorEventArgs` | A component renderer throws, or returns something that is not an element. |
| `retry` | `GenerativeUIRetryEventArgs` | The user clicks Retry in the error panel. Set `cancel` to stop it. |
| `created` | `Object` | The primitive has been rendered. |

### Event arguments

```typescript
interface GenerativeUIActionEventArgs {
    action: string;         // action name
    eventName: string;      // component event that triggered it
    nodeId: string;         // element id of the node
    componentType: string;  // catalog type of the node
    params: Object;         // action params, with bindings resolved
    data: Object;           // redacted data model
    a2uiMessage?: object;   // A2UI surfaces only
    cancel: boolean;
}

interface GenerativeUIDataChangeEventArgs {
    path: string;           // JSON Pointer of the changed value
    value: Object;
    previousValue: Object;
    nodeId: string;
    cancel: boolean;
}

interface GenerativeUIValidationEventArgs {
    valid: boolean;         // true when no issue has severity 'Error'
    issues: GenerativeUIIssue[];
    nodeCount: number;
    a2uiErrors?: object[];  // A2UI payloads only
}

interface GenerativeUIRenderStateEventArgs {
    previousState: 'Empty' | 'Loading' | 'Partial' | 'Ready' | 'Invalid' | 'Error';
    state: 'Empty' | 'Loading' | 'Partial' | 'Ready' | 'Invalid' | 'Error';
}

interface GenerativeUINodeErrorEventArgs {
    nodeId: string;
    componentType: string;
    error: Error;           // the stack is never passed to a template
}

interface GenerativeUIRetryEventArgs {
    errorText: string;      // current errorText
    cancel: boolean;        // the control never changes any property itself
}
```

`GenerativeUIIssue` has `code`, `severity` (`'Error' \| 'Warning'`), an optional `nodeId` and `path`, and a `message`. Codes include `format`, `parse`, `limit`, `unknownComponent`, `notAllowed`, `schema` and `requiredProp`.

---

## Methods

| Method | Signature | Description |
|---|---|---|
| `registerComponent(name, definition, replace?)` | `(name: string, definition: GenerativeUIComponentDefinition, replace?: boolean): void` | Registers one application component. Throws when the name does not match `/^[A-Z][A-Za-z0-9_]{0,63}$/`, when the name is taken and `replace` is not `true`, or when there is no `render` function. |
| `unregisterComponent(name)` | `(name: string): void` | Removes a registered component. Its nodes show the unsupported fallback. |
| `getRegisteredComponents()` | `(): string[]` | Names of the components registered with `registerComponent`. |
| `registerCatalog(catalog, replace?)` | `(catalog: GenerativeUICatalog, replace?: boolean): void` | Registers a catalog of components and functions that an A2UI payload may use. |
| `unregisterCatalog(id)` | `(id: string): void` | Removes a catalog. Its nodes show the unsupported fallback or the Invalid state. |
| `getRegisteredCatalogs()` | `(): GenerativeUICatalogInfo[]` | The registered catalogs. |
| `validate(payload?)` | `(payload?: object \| object[] \| string): GenerativeUIIssue[]` | Validates a payload and returns its issues. |
| `applyPatch(ops)` | `(ops: GenerativeUIPatchOperation[]): GenerativeUIIssue[]` | Applies `add`, `replace` or `remove` operations to the current payload and returns the issues. |
| `getA2uiCapabilities(version?)` | `(version?: string): object` | Describes what this control accepts, to send to an agent with the first message. Returns a new object on every call. The default version is `'1.0'`. |
| `destroy()` | `(): void` | Removes the primitive and its event handlers. |

---

## Component Definitions and Catalogs

### registerComponent

A `GenerativeUIComponentDefinition` has these fields:

| Field | Type | Description |
|---|---|---|
| `render` | `(context: GenerativeUIRenderContext) => HTMLElement` | Required. Returns the element for a node. |
| `props` | `{ [name: string]: GenerativeUIPropSchema }` | Optional. The props the component accepts. |
| `events` | `string[]` | Optional. Component events that can be wired to actions. |
| `acceptsChildren` | `boolean` | Optional. Whether the component renders child nodes. |

`GenerativeUIRenderContext` gives the render function:

| Field | Type | Description |
|---|---|---|
| `nodeId`, `type` | `string` | The node id and its component name. |
| `props` | `{ [name: string]: Object }` | Validated props, with bindings resolved. |
| `children` | `HTMLElement` | The container for child nodes, when `acceptsChildren` is `true`. |
| `emit(eventName, payload?)` | function | Raises a component event. |
| `setValue(propName, value)` | function | Writes a bound value back to the data model (`dataChange`). |
| `createElement(tag, options?)` | function | Creates an element with `className`, `text` and `attrs`. |
| `locale`, `enableRtl` | string, boolean | Locale and direction. |

`GenerativeUIPropSchema` has `type` (`string`, `number`, `boolean`, `array`, `object` or `any`) and optional `required`, `enum`, `minimum`, `maximum`, `maxLength`, `format` (`url` or `image-url`), `deprecated`, `items`, `properties`, `kind` (`componentId` or `childList`) and `bindable`.

### registerCatalog

A `GenerativeUICatalog` has `id`, `versions`, `components` (a map of `GenerativeUICatalogComponent`), and optional `functions` and `schema`. A catalog component can define `props`, `events`, `allowedParents`, `allowedChildren`, `deprecated` and a `mount(host, context)` function that returns a `GenerativeUICatalogHandle`. A `GenerativeUICatalogFunction` has `returnType`, optional `allowedCallers`, `requiresUserActivation` and a `call(args)` function.

`catalogFromSchema(schema, implementations)` builds a catalog from a schema object (`catalogId`, `protocolVersion`, `components`, `functions`) and a map of implementations by name. A `$ref` to another document is never fetched.

---

## Templates

| Template | Purpose (from the name; confirm in source) |
|---|---|
| `emptyTemplate` | Content for an empty payload. |
| `loadingTemplate` | Content for the `Loading` state. |
| `errorTemplate` | Content for the `Error` state. |
| `invalidTemplate` | Content for the `Invalid` state. |
| `unsupportedTemplate` | Content for a node with no registered component. |
| `nodeErrorTemplate` | Content for a node whose renderer fails. The error object is not passed to the template. |

Each template is `string \| Function`, default `null`. The template arguments are defined by the render code of the primitive. Check the source before relying on them.

---

## Angular Usage

The example registers one component, renders a small `Elements` payload, and destroys the primitive in `ngOnDestroy`. It follows the class-level example in `generative-ui-renderer.ts`.

```typescript
import { Component, AfterViewInit, OnDestroy, ViewChild, ElementRef } from '@angular/core';
import { GenerativeUIRendererPrimitive } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
  standalone: true,
  selector: 'app-root',
  template: `<div class="primitive-generative-ui">
    <div #host></div>
  </div>`,
})
export class AppComponent implements AfterViewInit, OnDestroy {
  @ViewChild('host', { static: true }) public host!: ElementRef<HTMLElement>;
  private renderer: GenerativeUIRendererPrimitive;

  public ngAfterViewInit(): void {
    this.renderer = new GenerativeUIRendererPrimitive({
      payload: { root: 't', elements: { t: { type: 'Note', props: { text: 'Hello' } } } },
      format: 'Elements'
    });
    // Component names must start with an uppercase letter.
    this.renderer.registerComponent('Note', {
      props: { text: { type: 'string', required: true, maxLength: 200 } },
      render: (context: any) => context.createElement('p', { text: context.props.text })
    });
    this.renderer.appendTo(this.host.nativeElement);
  }

  public ngOnDestroy(): void {
    this.renderer.destroy();
  }
}
```

The `render` argument is typed `any` in the example to keep it short. Type it as `GenerativeUIRenderContext` in your application.

---

## Default Behaviour

- No component is registered by default. The primitive ships no components.
- No action is wired by default (`allowedActions: []`).
- Validation is `Lenient`: a failing node does not stop the rest of the surface.
- Images from `data:` URLs are refused for `url` props (`allowDataImageUrls: false`).
- The limits in the table above apply. Exceeding one is reported with a `limit` issue (issue code `limit`).
- `showRetry` and `showIssueDetails` are `true`.
- The primitive never changes a property itself. Changes come from the application.

---

## Edge Cases and Restrictions

- **Names:** `registerComponent` requires a name that starts with an uppercase letter and has no more than 64 letters, digits or underscores. Other names throw.
- **Duplicates:** registering a name that is already taken throws unless `replace` is `true`. `registerCatalog(catalog, replace)` also takes `replace`, which defaults to `false`.
- **Unregistered nodes:** a node whose component is not registered (or whose catalog was removed) shows the unsupported fallback, or the Invalid state.
- **Strict mode:** `validationMode: 'Strict'` rejects the whole payload on any error. Use it when partial rendering would be misleading.
- **Streaming:** while `streaming` is `true`, pending children render skeletons. Set it to `false` when the stream ends.
- **Errors:** set `errorText` to show the Error state, for example after a broken stream. Clear it with your own code once the stream recovers.
- **Retry:** the control never changes a property on Retry. Handle `retry` in your application and set `payload` or `errorText` again.
- **Untrusted payloads:** the primitive treats the payload as untrusted. Do not put your own HTML into `payload` strings and expect it to render as HTML; use components.
- **After destroy:** do not call methods on a destroyed instance.

---

## Best Practices

- Register only the components your product needs, and keep their `props` schemas strict (`required`, `maxLength`, `enum`).
- Keep `allowedActions` to the action names you handle. Handle `action` in your application and check `params` before using them.
- Use `Strict` validation for payloads that drive business actions.
- Use `getA2uiCapabilities()` to send the accepted capabilities to an agent with the first message.
- Use `validate(payload)` before you set `payload`, to show issues to users or log them.
- Call `destroy()` in `ngOnDestroy` to remove event handlers.

---

## Source Notes

- **Documented from source.** The UG has no primitive page for the Generative UI Renderer. This file is written from `generative-ui-renderer.ts`, `core.ts`, `catalog.ts` and `index.ts`. All properties, events, methods and event args listed above exist in source.
- The UG `generative-ui.md` page is about the AI AssistView **tool registry**: `registerToolUI` and `blockType` tool blocks in `addPromptResponse`. The source does not read `blockType`, and it stores `registerToolUI` templates without reading them. See [Generative UI](../generative-ui.md). The page does not mention `GenerativeUIRendererPrimitive`, `registerComponent`, `registerCatalog` or A2UI. The two features share a name, "Generative UI", but are separate.
- No UG snippet exists for this primitive. The Angular snippet above is written from the source example.
- The Angular import for this primitive is not confirmed. The source exports it from `@syncfusion/ej2-interactive-chat`. Do not assume the Angular wrapper package re-exports it.
- The source contains a `GenerativeUILimits` class and a `GenerativeUILimitsModel` interface. The `limits` property is the public way to set them.
