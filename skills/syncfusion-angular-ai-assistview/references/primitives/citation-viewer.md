# Citation Viewer Primitive in Angular AI AssistView

## Table of Contents
- [Overview](#overview)
- [Import](#import)
- [Properties](#properties)
- [Source Fields](#source-fields)
- [Attach API](#attach-api)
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

The **Citation Viewer** is a standalone primitive (`CitationViewerPrimitive`) that shows the sources behind an answer. Each source has a title, a site or document name, the quoted passage and optional page regions. Users open a source from a citation pill, move between sources, and open the original.

Two ways to use it:

- **Constructor:** `new CitationViewerPrimitive(options, element)` renders the viewer with the sources you pass in `sources`.
- **Attach (static):** `CitationViewerPrimitive.attach(container, sources, options)` finds citation markers such as `[1]` in a rendered answer and turns them into citation pills linked to the sources. It returns a handle with `update()` and `destroy()`.

Use the attach form for answers that contain `[n]` markers. For the citation chips in AI AssistView responses, see [Sources and Citations](../sources-and-citations.md).

**Related:** [Sources and Citations](../sources-and-citations.md) and [Assist View Basics](../assist-view-basics.md).

---

## Import

```typescript
import { CitationViewerPrimitive } from '@syncfusion/ej2-angular-interactive-chat';
```

The class is exported from the primitives barrel (`src/primitives/index.ts`, which re-exports `./citation-viewer/index`). The Angular UG snippet imports it from `@syncfusion/ej2-angular-interactive-chat`. See [Source Notes](#source-notes).

---

## Properties

Defaults come from the `@Property` declarations in `citation-viewer.ts`.

### Sources and state

| Property | Type | Default | Description |
|---|---|---|---|
| `sources` | `CitationSource[]` | `[]` | Sources to show. |
| `loading` | `boolean` | `false` | Shows a loading state while sources are fetched. |
| `error` | `string` | `''` | Error text to show instead of the sources. |
| `pillLabel` | `'Title' \| 'SiteName' \| 'Index'` | `'Title'` | What the citation pill text shows. |

### Behaviour

| Property | Type | Default | Description |
|---|---|---|---|
| `openOnHover` | `boolean` | `true` | Whether hovering a pill opens the preview. |
| `hoverDelay` | `number` | `300` | Delay, in milliseconds, before the hover preview opens. |
| `showMetadata` | `boolean` | `true` | Shows the metadata of each source. |
| `showContext` | `boolean` | `true` | Shows the text before and after the quote. |
| `showRegion` | `boolean` | `true` | Highlights the page regions of a source. |
| `pageLinkFormat` | `string` | `'#page={page}'` | Format of the link to a page. `{page}` is replaced by the page number. |

### Popup and icons

| Property | Type | Default | Description |
|---|---|---|---|
| `popupMode` | `'Auto' \| 'Popover' \| 'Sheet'` | `'Auto'` | Shape of the viewer surface. |
| `popupContainer` | `string \| HTMLElement` | `null` | Container the popup is attached to. |
| `popupWidth` | `string` | `''` | Width of the popup. |
| `listIconCss`, `previousIconCss`, `nextIconCss`, `closeIconCss`, `openIconCss` | `string` | `''` | Icon CSS classes for the list, previous, next, close and open-source controls. |

---

## Source Fields

Each entry in `sources` is a `CitationSource`. Fields and defaults:

| Field | Type | Default | Description |
|---|---|---|---|
| `id` | `string` | `''` | Unique id. |
| `index` | `number` | `null` | The number a `[n]` marker refers to. Attach matches markers by `index`, or by position when no index is set. |
| `title` | `string` | `''` | Source title. |
| `url` | `string` | `''` | Address of the source. |
| `siteName` | `string` | `''` | Site name. |
| `iconUrl` | `string` | `''` | Icon for the source. |
| `documentName` | `string` | `''` | Name of the document. |
| `page` | `number` | `null` | Page the quote is on. |
| `section` | `string` | `''` | Section heading. |
| `quote` | `string` | `''` | The quoted passage. |
| `contextBefore` / `contextAfter` | `string` | `''` | Text before and after the quote. |
| `previewUrl` | `string` | `''` | Preview image or page for the source. |
| `region` | `CitationRegion` | `{}` | A single page region (see below). |
| `regions` | `CitationRegion[]` | `[]` | Page regions highlighted in the source. |
| `publishedAt` | `string` | `''` | Publication date text. |
| `score` | `number` | `null` | Relevance score. |
| `retrievedAt` | `string \| number` | `null` | Retrieval time. |
| `chunkId` | `string` | `''` | Id of the retrieved text chunk. |
| `indexName` | `string` | `''` | Name of the index the source came from. |
| `metadata` | `CitationMetadataItem[]` | `[]` | Extra label and value pairs shown with the source. |

### CitationRegion

| Field | Type | Default |
|---|---|---|
| `page` | `number` | `null` |
| `x`, `y`, `width`, `height` | `number` | `0` |

### CitationMetadataItem

| Field | Type | Default |
|---|---|---|
| `label` | `string` | `''` |
| `value` | `string` | `''` |

Regions and metadata belong to **each source**. They are not top-level properties of the viewer. See [Source Notes](#source-notes).

---

## Attach API

```typescript
static attach(container: HTMLElement, sources?: CitationSource[], options?: CitationAttachOptions): CitationAttachment;
```

`attach` turns markers in a rendered answer into citation pills. It returns a `CitationAttachment`:

| Field or method | Type | Description |
|---|---|---|
| `instances` | `CitationViewerPrimitive[]` | The viewers created for the pills. |
| `sources` | `CitationSource[]` | The sources in use. |
| `update(next?)` | `(next?: CitationSource[]) => CitationAttachment` | Refreshes the pills with new sources. |
| `destroy()` | `() => void` | Removes the pills and restores the answer. |

`CitationAttachOptions` extends the viewer's properties and adds these options:

| Option | Type | Default | Description |
|---|---|---|---|
| `markers` | `'Brackets' \| 'Attributes' \| 'Links' \| 'All' \| 'Both' \| 'DataAttribute'` or an array of `'Brackets' \| 'Attributes' \| 'Links'` | see source | Which marker forms are turned into pills. |
| `markerPattern` | `RegExp \| string` | see source | Pattern that finds markers. |
| `linkFilter` | `'External' \| 'All' \| ((anchor: HTMLAnchorElement) => boolean)` | see source | Which links are treated as citations. |
| `linkDisplay` | `'Replace' \| 'After'` | see source | Whether a link is replaced by its pill or followed by it. |

Attach behaviour from source:

- If the container already has an attachment with the same options, `attach` returns `update(sources)` on that attachment. It does not create a second one.
- If the container has an attachment with different options, the old one is destroyed first.
- Sources are matched to markers by `index`, or by position when `index` is not set.

---

## Events

| Event | Args | Fires when |
|---|---|---|
| `beforeOpen` | `CitationBeforeOpenEventArgs` | The viewer is about to open. Set `cancel` to keep it closed. |
| `opened` | `CitationOpenEventArgs` | The viewer has opened. |
| `closed` | `CitationCloseEventArgs` | The viewer has closed, with the reason. |
| `sourceChange` | `CitationSourceChangeEventArgs` | The source shown changes. |
| `sourceOpen` | `CitationSourceOpenEventArgs` | The user opens the original source. Set `cancel` to stop the open. |
| `created` | `Object` | The primitive has been rendered. |

### Event arguments

```typescript
interface CitationBeforeOpenEventArgs {
    trigger: 'Hover' | 'Focus' | 'LongPress' | 'Click' | 'Keyboard' | 'Method';
    view: 'Preview' | 'List' | 'Detail';
    index: number;
    source: CitationSource;
    cancel: boolean;
}

interface CitationOpenEventArgs {
    view: 'Preview' | 'List' | 'Detail';
    index: number;
    pinned: boolean;
}

interface CitationCloseEventArgs {
    view: 'Preview' | 'List' | 'Detail';
    index: number;
    reason: 'Close' | 'Esc' | 'Outside' | 'PointerLeave' | 'Blur' | 'OtherOpened' | 'Method' | 'Scrim' | 'Swipe' | 'SourcesChanged';
}

interface CitationSourceChangeEventArgs {
    previousIndex: number;
    index: number;
    source: CitationSource;
    isInteracted: boolean;
}

interface CitationSourceOpenEventArgs {
    source: CitationSource;
    url: string;
    page: number;
    cancel: boolean;
}
```

---

## Methods

| Method | Signature | Description |
|---|---|---|
| `open(index?)` | `open(index?: number): void` | Opens the viewer. Raises `beforeOpen` first. With no index and more than one source, opens the list. Otherwise opens that source's detail. |
| `close()` | `close(): void` | Closes the viewer. |
| `next()` | `next(): void` | Shows the next source. |
| `previous()` | `previous(): void` | Shows the previous source. |
| `showList()` | `showList(): void` | Shows the list of all sources. |
| `destroy()` | `destroy(): void` | Removes the primitive and its event handlers. |
| `CitationViewerPrimitive.attach(...)` | static, see [Attach API](#attach-api) | Turns markers in an answer into pills. |

`closeSurface(reason, restoreFocus)` is also a public method in source. It is not documented in the UG. Use `close()` unless you need to control focus restoration.

---

## Templates

| Template | Purpose |
|---|---|
| `pillTemplate` | Custom citation pill. |
| `previewTemplate` | Custom hover or focus preview. |
| `listItemTemplate` | Custom row in the source list. |
| `detailTemplate` | Custom detail view of a source. |
| `metadataTemplate` | Custom metadata display. |

The template arguments are defined by the render code of the primitive. Check the source before relying on them.

---

## Angular Usage

The example attaches citation pills to a static answer that contains `[n]` markers, then destroys the attachment in `ngOnDestroy`. The answer text is set with `textContent`, not `innerHTML`, so no markup from the answer is rendered.

```typescript
import { Component, AfterViewInit, OnDestroy, ViewChild, ElementRef } from '@angular/core';
import { CitationViewerPrimitive, CitationSource, CitationAttachment } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
  standalone: true,
  selector: 'app-root',
  template: `<div class="primitive-citation-viewer">
    <section class="demo-section">
      <div #answer class="demo-answer"></div>
    </section>
  </div>`,
})
export class AppComponent implements AfterViewInit, OnDestroy {
  @ViewChild('answer', { static: true }) public answer!: ElementRef<HTMLElement>;
  private attachment: CitationAttachment;

  public ngAfterViewInit(): void {
    const sources: CitationSource[] = [
      {
        id: 'handbook', index: 1, title: 'Employee handbook', siteName: 'Contoso HR',
        url: 'https://docs.contoso.com/hr/handbook.pdf', page: 14, section: 'Returns',
        quote: 'Store credit is issued for opened items.', score: 0.92, publishedAt: '2026-03-01'
      },
      {
        id: 'faq', index: 2, title: 'Returns policy FAQ', siteName: 'Contoso Support',
        url: 'https://support.contoso.com/returns-faq', section: 'Section 3 · Refunds',
        quote: 'Opened items are refunded as store credit.', score: 0.81
      },
      {
        id: 'receipt', index: 3, title: 'Receipt guide', siteName: 'Contoso Finance',
        url: 'https://finance.contoso.com/receipts', page: 2, section: 'Proof of purchase',
        quote: 'Keep the receipt for 30 days.'
      }
    ];
    const element: HTMLElement = this.answer.nativeElement;
    // Plain text only: the [n] markers become citation pills after attach.
    element.textContent = 'Returns are accepted within 30 days of purchase. Opened items receive store credit [1][2]. ' +
      'Keep the receipt, note the restocking fee and ship the item back [3] within the window.';
    this.attachment = CitationViewerPrimitive.attach(element, sources, { showMetadata: false });
  }

  public ngOnDestroy(): void {
    this.attachment.destroy();
    this.answer.nativeElement.textContent = '';
  }
}
```

Note: the UG snippet sets the answer with `innerHTML`. Use text content, or sanitize the HTML before you insert it, when the answer comes from an AI service.

---

## Default Behaviour

- `pillLabel` is `Title`, so each pill shows the source title.
- Hovering a pill opens the preview after `hoverDelay` (300 ms) when `openOnHover` is `true`.
- `showMetadata`, `showContext` and `showRegion` are `true`.
- `pageLinkFormat` is `#page={page}`, so a source with page 14 links to `#page=14`.
- `open()` with no index opens the list when there is more than one source. With one source it opens that source's detail.

---

## Edge Cases and Restrictions

- **No sources:** with an empty `sources` array, there is nothing to open. Do not call `open()` without sources.
- **Marker mismatch:** a marker `[n]` with no matching source has nothing to link to. Check that each marker has a source with the same `index`, or the same position when no index is set.
- **Cancellation:** setting `cancel = true` in `beforeOpen` keeps the viewer closed. Setting `cancel = true` in `sourceOpen` stops the link from opening.
- **Close reasons:** `closed` reports why the viewer closed. One of the reasons is `SourcesChanged`.
- **Attach replacement:** calling `attach` on a container that already has an attachment with different options destroys the old attachment first.
- **Destroy:** `attachment.destroy()` removes the pills. The Angular snippet clears the answer text itself after destroy.
- **Untrusted content:** source fields such as `title`, `quote` and `url` come from your data. Do not insert them as raw HTML. Validate `url` before it is used as a link.

---

## Best Practices

- Keep `index` values stable and unique within one answer, and match them to the `[n]` markers the AI service returns.
- Store the full source list with the answer, so a reload can call `attach` again with the same data.
- Use `update(next)` on the returned attachment when the sources change, rather than destroying and attaching again.
- Set `showMetadata: false` when the metadata is not useful to the reader.
- Call `destroy()` on the attachment and on any constructed viewer in `ngOnDestroy`.

---

## Source Notes

Documented from the UG page `ai-assistview/primitives/citation-viewer.md` and checked against `src/primitives/citation-viewer/citation-viewer.ts` and `core.ts`. All events, methods and event args listed above exist in source. Differences:

- The UG lists `regions` and `metadata` as **top-level** properties of the Citation Viewer. In source they are properties of each `CitationSource`. The viewer itself has no top-level `regions` or `metadata`.
- The UG lists `sources` with the fields `id`, `index`, `title`, `url`, `siteName`, `iconUrl`, `documentName`, `page`, `section`, `quote`, `contextBefore`, `contextAfter`, `previewUrl`, `publishedAt` and `score`. Source also has `region`, `retrievedAt`, `chunkId` and `indexName`.
- The UG does not document the static `CitationViewerPrimitive.attach(...)` method, the `CitationAttachment` handle, or `CitationAttachOptions`. The Angular UG snippet uses `attach`. The API is listed above from source.
- The UG table omits `pillLabel`, `openOnHover`, `hoverDelay`, `showContext`, `showRegion`, `pageLinkFormat`, `loading`, `error`, the popup and icon properties, and the five templates. They exist in source and are listed here.
- The UG `closed` event says "with the reason". The reason values are listed above from source.
- The UG does not describe the `markers`, `markerPattern`, `linkFilter` and `linkDisplay` options. Their defaults are not listed here; check the source before relying on them.
- The Angular UG snippet imports from `@syncfusion/ej2-angular-interactive-chat`. The source exports the class from `@syncfusion/ej2-interactive-chat`. The Angular import has not been confirmed in source.
