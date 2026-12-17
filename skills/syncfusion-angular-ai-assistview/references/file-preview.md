# File Preview in Angular AI AssistView

## Table of Contents
- [Overview](#overview)
- [Getting Started](#getting-started)
- [File Card](#file-card)
- [Preview Pane](#preview-pane)
- [Supported File Types](#supported-file-types)
- [Files the Assistant Can Create](#files-the-assistant-can-create)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [Related Topics](#related-topics)

---

## Overview

When the assistant generates a file, the response shows a **file card**. Selecting the card opens the file in a **preview pane** beside the conversation when the file type can be previewed. Other types open in a new browser tab or can only be downloaded.

The preview is chosen from the file's name and MIME type. There is no property that turns previews on or off, and no property that changes the handling of a type.

The file is added to the response by the provider through `RunSink.file()`. Files a user attaches to a prompt are covered in [File Attachments](file-attachments.md).

---

## Getting Started

The following standalone component uses a `CallbackTransport`. Its provider writes two generated files into the response with `sink.file()`. Each file card then opens in the preview pane.

```typescript
import { Component } from "@angular/core";
import { AIAssistViewModule, CallbackTransport, createTextFile, CreatedFile, RunSink } from "@syncfusion/ej2-angular-interactive-chat";

@Component({
  imports: [AIAssistViewModule],
  standalone: true,
  selector: "app-root",
  template: `<ejs-aiassistview
    id="aiAssistView"
    [provider]="provider"
    promptPlaceholder="Type a message..."
  ></ejs-aiassistview>`,
})
export class AppComponent {
  public provider: CallbackTransport = new CallbackTransport((_request: unknown, sink: RunSink): void => {
    const notes: CreatedFile | string = createTextFile({
      format: "md",
      filename: "meeting-notes.md",
      content: "# Meeting notes\n\n- Agenda: review the release plan\n- Action: send the summary to the team",
    });
    const tasks: CreatedFile | string = createTextFile({
      format: "csv",
      filename: "action-items.csv",
      content: "id,task,owner\n1,Review release plan,Ana\n2,Send summary,Ben",
    });
    if (typeof notes === "string" || typeof tasks === "string") {
      sink.error(typeof notes === "string" ? notes : (tasks as string));
      sink.finish("error");
      return;
    }
    sink.text("I created the meeting notes and the action items. Select a file card to open it in the preview pane.");
    sink.file({ name: notes.name, mimeType: notes.mimeType, size: notes.size, url: notes.url });
    sink.file({ name: tasks.name, mimeType: tasks.mimeType, size: tasks.size, url: tasks.url });
    sink.finish("complete");
  });
}
```

`createTextFile` returns either a `CreatedFile` or an error string. Check the result before calling `sink.file()`, as the example does.

---

## File Card

Each file in a response is rendered as a card with these parts:

- The file name, shortened for display.
- A kind label and the uppercase extension, for example `Markdown · MD`.
- A download button.

The card is keyboard operable: it has `role="button"`, and **Enter** or **Space** opens the preview.

The kind label is derived from the file's type:

| Kind label | Used for |
|---|---|
| `Markdown` | `.md`, `.markdown`, `text/markdown` |
| `Text` | Text, CSV, JSON, XML and log files |
| `HTML` | `.html`, `.htm`, `text/html` |
| `PDF` | PDF files |
| `Image` | Image files |
| `Document` | `.docx` |
| `Spreadsheet` | `.xlsx` |
| `File` | Any other type, including `.pptx`, `.zip` and `.bin` |

---

## Preview Pane

Selecting a card with a preview type opens the **preview pane**. The pane:

- Sits beside the messages and the prompt input. It uses the split layout of the component, so the conversation stays visible.
- Shows the file name and kind in its title.
- Has a close button, which removes the pane.
- Has a **Code** and **Preview** switch for Markdown, HTML and CSV files. **Preview** shows the rendered view and **Code** shows the source.
- Has a copy action for the file's content.

The pane is an internal view. Its content is not configurable through a property, and there is no public event that reports the pane being opened.

---

## Supported File Types

A file is matched in this order:

1. The MIME type is checked for PDF, `image/*` and `text/markdown`. These checks run first.
2. The extension is checked for `.docx`, `.xlsx`, `.pptx`, `.zip` and `.bin` (new tab), and for `.md`, `.markdown`, `.html` and `.htm`.
3. The MIME type is checked for HTML, `text/*`, JSON and XML.
4. The extension is looked up in the preview table (`.txt`, `.csv`, `.json`, `.log`, `.xml`, `.pdf`, images and `.svg`). Any type still unmatched is handled as `File`.

So the MIME type is the first test, not the extension. The extension is only the first test for the Office, archive and binary types.

| Handling | File types | Behaviour |
|---|---|---|
| Preview in the pane: PDF | `.pdf`, `application/pdf` | Shown in an embedded PDF frame. Zoom is available. |
| Preview in the pane: image | `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.svg`, and any `image/*` type | Shown as an image with zoom. SVG is loaded from a processed copy, not the raw URL. |
| Preview in the pane: Markdown | `.md`, `.markdown`, `text/markdown` | Shown rendered by default. **Code** shows the source. |
| Preview in the pane: HTML | `.html`, `.htm`, `text/html` | Shown rendered in a sandboxed frame, so scripts in the page do not run. **Code** shows the source. |
| Preview in the pane: CSV | `.csv` | Shown as a table by default. **Code** shows the raw text. |
| Preview in the pane: text | `.txt`, `.json`, `.log`, `.xml`, and any other `text/*` or JSON or XML type | Shown as plain text. `.txt`, `.json` and `.xml` show line numbers. JSON is pretty-printed. |
| Open in a new browser tab | `.docx`, `.xlsx`, `.pptx`, `.zip`, `.bin` | Not shown in the pane. The download link opens in a new tab. |
| Download only | Any other type | The pane shows "This file type cannot be previewed. Download it to open it." Use the download action. |

Browser-tab files go through the component's external link handling. With the default `confirmExternalLinks` (`true`), a confirmation dialog appears first, unless the link's host is in `trustedLinkDomains`.

---

## Files the Assistant Can Create

The built-in create-file tool, and the `createTextFile` helper, accept these formats: `md`, `txt`, `csv`, `json`, `xml`, `html` and `svg`. All of them have a preview type in the table above.

The helper validates the content before it creates a file:

- The format must be one of the list above. A leading dot is removed.
- The filename must be a single name made of letters, digits, dots, underscores or hyphens.
- The content must not be empty.
- `json` content must parse. `csv` content must be a table. `html` content must pass a list-markup check.

A failed check returns an error string instead of a file.

---

## Default Behaviour

- A file card with a preview type opens the pane when selected.
- A card whose type is not previewable (`File`) also opens the pane, which shows the "cannot be previewed" message and the download action.
- Only the browser-tab types (`.docx`, `.xlsx`, `.pptx`, `.zip`, `.bin`) skip the pane and open the link.
- Markdown, HTML and CSV open in their rendered view. Text-based types open in their plain view.
- The pane closes with its close button.

---

## Edge Cases

- **Expired or missing link.** A file part without a `url` cannot be opened. The component shows the toast "This download link has expired. Ask again to regenerate the file." and does not open the pane.
- **Unsafe link.** A `url` that is not `http`, `https`, `blob` or `data` is not loaded. The pane shows "The preview could not be loaded. You can still download the file."
- **Name with no extension.** The type is decided by the MIME type only. Without a known MIME type, the file is `File` and can only be downloaded.
- **Extension and MIME disagree.** The PDF, image and Markdown MIME checks run first, so a `.docx` file labelled `application/pdf` is previewed as a PDF. For the browser-tab extensions, a text MIME type does not change the result, because the extension is checked before the text MIME types.

---

## Restrictions

- The preview type is not configurable. A file type cannot be forced into the pane, and a previewable type cannot be forced into a new tab.
- Previews work only for files that have a `url`. A file part without a `url` cannot be opened.
- Office documents (`.docx`, `.xlsx`, `.pptx`) are not rendered in the pane. They open in a new tab or are downloaded.
- The pane shows one file at a time. Selecting another card replaces the open file.
- Files created by the assistant are not opened automatically. The user has to select the card.

---

## Best Practices

- Give each generated file a meaningful name with a correct extension. The name is the file card title and drives the kind label.
- Use `md` or `html` for rich output that users should read rendered, and `csv` for tabular output. Pass the `Code` view to users who need the source.
- Check the result of `createTextFile` before calling `sink.file()`. On error, call `sink.error()` and `sink.finish("error")`, as the example does.
- Do not rely on a preview for Office files. Tell users they will open in a new tab.
- Use `trustedLinkDomains` for download hosts you control, so that browser-tab files open without a confirmation step.

---

## Related Topics

- [File Attachments](file-attachments.md) describes how users attach files to a prompt and the limits that apply to them.
