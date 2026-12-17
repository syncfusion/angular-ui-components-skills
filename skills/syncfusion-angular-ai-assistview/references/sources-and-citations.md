# Sources and Citations in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Source Data](#source-data)
- [Providing Sources with a Response](#providing-sources-with-a-response)
- [Citation Chips](#citation-chips)
- [Showing or Hiding Citations](#showing-or-hiding-citations)
- [Numbering](#numbering)
- [Opening Links](#opening-links)
- [Properties](#properties)
- [Events](#events)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [Related Topics](#related-topics)

---

## Overview

Citations link statements in an AI response to the sources they came from. When the response text contains a number in square brackets, such as `[1]`, and a source with that number was supplied, the component renders a **citation chip**. The chip shows the source's domain. Hovering or focusing it shows a preview card with the title, domain and snippet. Activating it opens the **Sources** panel, a dialog.

Sources belong to a **response**. They are not a component-level list. They are supplied with `addPromptResponse` or stored on a prompt in the `prompts` collection.

Source of truth: UG page `ai-assistview/citations.md`, checked against `core/markdown.ts`, `core/format.ts` and `core/security.ts` in the component source.

## Source Data

The `Source` type (exported from the package) has these fields:

| Field | Type | Required | Description |
|---|---|---|---|
| `title` | `string` | Yes | Title of the source. |
| `url` | `string` | Yes | Address of the source. Links in the text that match this URL become citations. |
| `domain` | `string` | Yes | Domain name shown on the chip. When empty, the host of `url` is used, without `www.`. |
| `snippet` | `string` | No | Excerpt shown in the preview card. |
| `index` | `number` | No | Citation number used as `[n]`. When not set, the 1-based position in the array is used. |

## Providing Sources with a Response

Pass sources in the third argument of `addPromptResponse` (`ResponseDetails.sources`).

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewModule, AIAssistViewComponent, PromptRequestEventArgs } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    imports: [AIAssistViewModule],
    standalone: true,
    selector: 'app-root',
    template: `
    <ejs-aiassistview
        #citationAIAssistView
        id="aiAssistView"
        [showCitations]="true"
        [promptSuggestions]="promptSuggestions"
        (promptRequest)="onPromptRequest($event)">
    </ejs-aiassistview>`
})
export class AppComponent {
    @ViewChild('citationAIAssistView')
    public citationAIAssistView!: AIAssistViewComponent;

    public promptSuggestions: string[] = ['How do promises work in JavaScript?'];

    public onPromptRequest(args: PromptRequestEventArgs): void {
        setTimeout(() => {
            this.citationAIAssistView.addPromptResponse(
                'A promise is a value that may not be ready yet [1]. then runs on success and catch runs on failure [2].',
                true,
                {
                    sources: [
                        {
                            title: 'Using promises',
                            url: 'https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises',
                            domain: 'developer.mozilla.org',
                            snippet: 'A promise is pending until it is fulfilled or rejected.'
                        },
                        {
                            title: 'Promise.prototype.then()',
                            url: 'https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/then',
                            domain: 'developer.mozilla.org',
                            snippet: 'then and catch handle fulfillment and rejection.'
                        }
                    ]
                }
            );
        }, 1000);
    }
}
```

### Sources in the `prompts` Collection

Each `Prompt` in the `prompts` collection has a `sources` field (`Source[]`, default `null`). Use it to load a saved conversation with its citations:

```typescript
public prompts: any[] = [
    {
        prompt: 'How do promises work?',
        response: 'A promise is a value that may not be ready yet [1].',
        sources: [
            { title: 'Using promises', url: 'https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises', domain: 'developer.mozilla.org' }
        ]
    }
];
```

```html
<ejs-aiassistview id="aiAssistView" [prompts]="prompts"></ejs-aiassistview>
```

## Citation Chips

A `[n]` marker becomes a chip only when a source with that number exists. The chip is a button with:

- the source domain as its text;
- an accessible label that includes the citation number and title;
- `aria-haspopup="dialog"`, so assistive technology reports that activating it opens a dialog.

Activating the chip opens the **Sources** panel. Hovering or focusing it shows a preview card with the snippet.

A link in the response text whose URL equals a source's `url` also becomes a citation chip, when `showCitations` is `true`.

## Showing or Hiding Citations

`showCitations` controls whether citations render as chips. Default is `true`.

| `showCitations` | `[n]` with a matching source | `[n]` with no matching source | Link matching a source URL |
|---|---|---|---|
| `true` | Chip | Stays as text | Chip |
| `false` | Removed from the text, together with the space before it | Stays as text | Plain link |

When `false`, the marker is removed, so "text [1]." reads "text." The text is not left with a bare `[1]`.

## Numbering

- `index` is used when it is a positive number. Otherwise the citation number is the 1-based position in `sources`.
- A marker `[n]` is matched in this order: a source whose `index` equals `n`. If none, the `n`-th item of the array, but only when that item has no `index` or its `index` is `n`.
- Markers are recognised for one or two digits (`[1]` to `[99]`). A marker followed directly by `(` is treated as a Markdown link, not a citation.

```typescript
// Explicit numbers: the chips show [3] and [7], not [1] and [2].
const sources = [
    { title: 'Spec', url: 'https://example.com/spec', domain: 'example.com', index: 3 },
    { title: 'Guide', url: 'https://example.com/guide', domain: 'example.com', index: 7 }
];
```

## Opening Links

Two properties control links in responses:

| Property | Type | Default | Description |
|---|---|---|---|
| `confirmExternalLinks` | `boolean` | `true` | Asks the user to confirm before opening a link to another site. |
| `trustedLinkDomains` | `string[]` | `[]` | Domains whose links open without the confirmation. A listed domain also matches its subdomains. |

Unsafe URLs are not opened. Each link is checked against the trusted list by host name, so `docs.example.com` matches a trusted `example.com`, but `badexample.com` does not.

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `showCitations` | `boolean` | `true` | Renders `[n]` references as citation chips. |
| `confirmExternalLinks` | `boolean` | `true` | Confirmation before opening external links. |
| `trustedLinkDomains` | `string[]` | `[]` | Domains that open without confirmation. |
| `prompts[].sources` | `Source[]` | `null` | Sources of a stored response. |

## Events

The citation feature raises no event of its own. For the events of the response lifecycle, see [Events Handling](events-handling.md).

## Default Behaviour

- `showCitations` is `true`, so `[n]` markers with a matching source render as chips.
- `confirmExternalLinks` is `true`, so users are asked before leaving the site.
- No sources are shown unless you supply them.

## Edge Cases

- **Missing `domain`:** the host of `url` is shown, without `www.`.
- **Missing source for a marker:** the marker stays as text, for example `[4]`.
- **Duplicate numbers:** avoid them. The first matching source wins.
- **Links with trailing punctuation:** punctuation after a URL is not part of the link when it is matched.

## Restrictions

- Sources must be supplied per response. The component does not fetch or verify them.
- Citation numbers beyond two digits are not recognised as markers.
- Chips depend on the response text containing `[n]` markers. Sources without markers are not shown as chips. They are still stored with the response.
- `trustedLinkDomains` only skips the confirmation. It does not make an unsafe URL safe.

## Best Practices

- Return sources with a stable `index` when your model numbers its citations, so `[n]` in the text matches the source.
- Keep `snippet` short. It is shown in the preview card.
- Use `trustedLinkDomains` only for domains you own or trust, and keep `confirmExternalLinks` true for everything else.
- Set `showCitations` to `false` if your answers never carry markers and you want no chips.

## Related Topics

- [Assist View Basics](assist-view-basics.md): the `prompts` collection.
- [Methods and Actions](methods-and-actions.md): `addPromptResponse` and its details argument.
- [Answer Feedback](answer-feedback.md): rating the same response.
- [Quote Selected Text](quote-selected-text.md): quoting a cited answer in a follow-up prompt.
