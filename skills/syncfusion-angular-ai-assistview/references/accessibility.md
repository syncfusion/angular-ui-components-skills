# Accessibility in Angular AI AssistView

## Table of Contents
- [Overview](#overview)
- [Compliance Summary](#compliance-summary)
- [WAI-ARIA Attributes](#wai-aria-attributes)
- [Keyboard Interaction](#keyboard-interaction)
- [Screen Reader Announcements](#screen-reader-announcements)
- [Voice Mode Accessibility](#voice-mode-accessibility)
- [Toolbars](#toolbars)
- [Focus Management](#focus-management)
- [Ensuring Accessibility](#ensuring-accessibility)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)

---

## Overview

The AI AssistView component is documented as following ADA, Section 508, and WCAG 2.2 guidelines, with ARIA roles used to support assistive technologies. This reference covers:

- The compliance claims and the ARIA attributes listed on the UG page.
- Keyboard shortcuts that the source implements.
- Behaviour the source sets up for screen readers, focus, and voice mode.

Behaviour in this reference comes from the component source. Where the UG page makes a claim the repository does not verify (for example, colour contrast or mobile support), the claim is marked as such in [Ensuring Accessibility](#ensuring-accessibility).

The attributes below are set by the component. Your application affects them through the content it renders: the banner, prompt text, custom views, and templates.

---

## Compliance Summary

| Criterion | UG claim |
|---|---|
| WCAG 2.2 support | Yes |
| Section 508 support | Yes |
| Screen reader support | Yes |
| Right-to-left support | Yes |
| Color contrast | Yes |
| Mobile device support | Yes |
| Keyboard navigation support | Yes |
| Accessibility checker validation | Yes |
| Axe-core accessibility validation | Yes |

These are the vendor's claims as published on the UG page. See [Ensuring Accessibility](#ensuring-accessibility) for what this repository verifies.

---

## WAI-ARIA Attributes

### Attributes listed in the UG

| Attribute | Purpose |
|---|---|
| `role="button"` | The element is clickable and triggers an action when activated. Most buttons use native `<button>` elements, which have the button role implicitly. An explicit `role="button"` is used on some custom clickable elements, such as file previews. |
| `role="toolbar"` | The element is a toolbar. Used for the canvas zoom controls and the prompt footer toolbars. |
| `aria-label` | Gives an interactive element an accessible name. Icon-only buttons get their name from their tooltip text. |
| `aria-disabled` | Shows an element that is visible but not actionable. The source uses it on the **Allow all** button of a destructive approval, which also stays disabled. |
| `aria-multiline` | Shows that a textbox accepts multiple lines. The prompt input is a `role="textbox"` with `aria-multiline="true"`. |

### Additional attributes set by the source

The UG page lists only five attributes. The source also sets the following. They are part of the component's accessible structure, so treat them as the expected behaviour.

| Element | Attributes | Purpose |
|---|---|---|
| Prompt input | `role="textbox"`, `aria-multiline="true"`, `aria-label` | Names the prompt input after the assistant. |
| Conversation viewport | `role="log"`, `aria-live="polite"`, `aria-relevant="additions"`, `tabindex="0"` | New messages are announced politely. The log is focusable so keyboard users can scroll it. |
| Plan dock | `role="status"` | Plan progress is announced as a status. |
| Voice bar state | `role="status"` | Shows `Listening`, `Thinking`, `Speaking` or `Microphone off`. |
| Voice bar caption | `aria-live="polite"` | Recognized speech and spoken sentences are announced politely. |
| Voice bar | `role="group"`, `aria-label` | Groups the voice controls under the label `Voice conversation`. |
| Voice microphone button | `aria-pressed` | Shows the muted state. |
| Voice animation | `aria-hidden="true"` | The decorative indicator is hidden from assistive technology. |
| Modal dialogs and the Sources panel | `role="dialog"`, `aria-modal="true"`, `aria-label` | Dialogs are named by their title and keep focus inside. |
| Disclosure buttons (plan and agent headers) | `aria-expanded` | Shows whether the controlled section is open. |
| Menu triggers (mode, model, permission) | `aria-haspopup="menu"` | Tells assistive technology that activating the button opens a menu. |
| Context usage button | `aria-haspopup="dialog"` | Opens a dialog. |
| Mention and command popup items | `role="option"`, `aria-selected` | Shows the highlighted choice in a popup. |
| Search results | `aria-activedescendant` | Shows the active result while focus stays in the search field. |
| Rewind list | `role="radiogroup"` | Groups the selectable checkpoints. |

---

## Keyboard Interaction

### Keys listed in the UG

| Key | Action |
|---|---|
| <kbd>Enter</kbd> | Selects the focused item. |
| <kbd>Tab</kbd> | Moves focus forward through the interactive elements. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | Moves focus backward through the interactive elements. |
| <kbd>Left Arrow</kbd>, <kbd>Right Arrow</kbd> | Within a toolbar, moves focus to the previous or next item. |
| <kbd>Space</kbd> or <kbd>Enter</kbd> | Within a toolbar, activates the focused item. |
| <kbd>Home</kbd>, <kbd>End</kbd> | Within a toolbar, moves focus to the first or last item. |

Toolbar arrow, Home and End behaviour comes from the toolbar component the composer uses. This repository has no separate keyboard handler for them. See [Toolbars](#toolbars).

### Shortcuts implemented in the source

These are handled by the component when focus is inside it. The UG page does not list them.

| Shortcut | Action |
|---|---|
| <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>O</kbd> | Starts a new chat. |
| <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>K</kbd> | Opens chat search (when the shell is shown). |
| <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> | Shows or hides the sidebar. Docked at 900 px or wider, otherwise opens the drawer. |
| <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>C</kbd> | Copies the latest assistant response. Reports when there is nothing to copy. |
| <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>ArrowDown</kbd> | Scrolls the conversation to the latest message. |
| <kbd>Shift</kbd> + <kbd>Escape</kbd> | Moves focus to the composer. |
| <kbd>Escape</kbd> | Closes the topmost open layer in this order: drawer, modal panel, then stops a running response (when not typing). A destructive approval dialog consumes Escape without making a decision. |
| <kbd>Escape</kbd> in voice mode | Ends voice mode. Also stops the event from reaching the document shortcut handler. |
| <kbd>ArrowUp</kbd>, <kbd>ArrowDown</kbd> in the prompt | Recall earlier prompts. See [Prompt History Recall](prompt-history-recall.md#keyboard-rules). |
| <kbd>Alt</kbd> + <kbd>Q</kbd> | Quotes the selected text. See [Quote Selected Text](quote-selected-text.md). |

Escape stops a running response only when focus is not in a text field (`input`, `textarea` or `contenteditable`), and only for a response in the open conversation.

---

## Screen Reader Announcements

- **Conversation.** The viewport is a polite live log that announces additions. Streaming text is announced as it is added, so keep messages short where possible.
- **Toasts.** The toast element itself is not a live region. A separate announcer reads each message once, so screen readers do not repeat it.
- **Composer banners.** Banners are not placed inside a second live region, so they are not announced twice.
- **Approvals.** An approval that pauses a run is announced once. Repeated updates for the same pending approval are not announced again.
- **Voice mode.** The state label is a status region and the caption is a polite live region. See [Voice Mode Accessibility](#voice-mode-accessibility).

The announcement rules above come from the component's accessibility specification in the repository. They are not exposed as settings.

---

## Voice Mode Accessibility

When voice mode is on:

- The voice bar is a labelled group (`Voice conversation`).
- The state (`Listening`, `Thinking`, `Speaking`, `Microphone off`) is a status region.
- The caption shows recognized text or the sentence being spoken, as a polite live region.
- The microphone button reports its state through `aria-pressed`. Its label changes between turning the microphone on and off.
- The **Interrupt** button appears only while the assistant is thinking or speaking.
- The **End** button receives focus when voice mode starts. When voice mode ends, focus returns to the prompt input.
- <kbd>Escape</kbd> ends voice mode from the prompt area.
- If the microphone is blocked, a toast asks the user to allow it in browser settings.

For the voice settings and the full behaviour, see [Voice Mode](voice-mode.md).

---

## Toolbars

- **Prompt footer.** The footer toolbars are labelled **Prompt actions**. They are built with the toolbar component from `@syncfusion/ej2-navigations`. Keyboard handling (arrow keys, Home, End, Enter and Space) is the toolbar component's behaviour, and this repository does not include a separate handler for it.
- **Canvas zoom.** The zoom controls have `role="toolbar"` and the label **Zoom**. The zoom level button's label announces the current scale when it is fitted.
- **Message toolbars.** The specification checks that message toolbars are labelled as message actions and response actions.
- **Disabled items.** A toolbar item that is disabled gets `tabIndex` `-1`, so it is skipped by Tab and arrow navigation.

The UG page describes these toolbar keys in one table. The arrow and Home/End behaviour depends on the toolbar component version in use. Confirm it in the browser when you test your build.

---

## Focus Management

- **Modal panel and Sources panel.** Tab and Shift+Tab stay inside the open panel. Elements outside it are made inert, and focus is restored to the opener when the panel closes.
- **Narrow sidebar drawer.** Focus is trapped inside the drawer and returns to the opener when it is dismissed. Choosing **New chat** releases the trap before focus moves to the composer.
- **Feedback form.** Focus returns to the thumbs-down button after a feedback form is submitted.
- **List rename.** Focus returns to the row's options button after a rename.
- **Popovers.** Escape closes a popover opened by hover without moving focus to its anchor.
- **Voice mode.** See [Voice Mode Accessibility](#voice-mode-accessibility).

---

## Ensuring Accessibility

The UG page says the component is checked with **accessibility-checker** and **axe-core** during automated testing.

What this repository contains:

- An accessibility specification file (`spec/ai-assistview/ai-assistview-gaps-a11y.spec.ts`) that covers names, live regions, focus, dialogs and shortcuts.
- No `axe-core` or `accessibility-checker` package in the root `package.json`, and no axe test in the spec folder. The axe and accessibility-checker claims therefore could not be confirmed from this repository.

Claims that cannot be checked from the code, such as colour contrast, right-to-left layout, and mobile device support, are listed on the UG page and are not verified here.

---

## Default Behaviour

- ARIA roles, names and live regions are set by the component without configuration.
- Keyboard shortcuts in [Shortcuts implemented in the source](#shortcuts-implemented-in-the-source) are active whenever focus is inside the component.
- Focus management for dialogs, panels and voice mode follows the rules above.

---

## Edge Cases

- **Shortcut inside a text field.** Escape does not stop a running response while the user is typing, so text editing is not interrupted.
- **Approval dialog open.** Escape does not make an approval decision and does not stop the run.
- **Voice mode with a blocked microphone.** The session ends and focus returns to the prompt input. The toast is the only visible message.
- **Toolbar item disabled.** It keeps its place in the order but is removed from the tab sequence.

---

## Restrictions

- The ARIA attributes, roles and live regions are not configurable. Custom templates and views must add their own names and roles.
- The keyboard shortcuts listed above are fixed. No property in `AIAssistView` changes them.
- The UG table of toolbar keys describes the toolbar component's behaviour, not a custom key map.
- Verification claims in the UG (axe-core, accessibility-checker) are not visible in this repository.

---

## Best Practices

- **Name every custom control.** Give custom buttons in templates an `aria-label` when they have no visible text.
- **Keep the banner informative.** Write banner text that explains what the assistant does, because it is the first content on an empty conversation.
- **Use native buttons in custom views.** Native `<button>` elements get the right role, focus behaviour and keyboard activation for free.
- **Do not duplicate live regions.** If you add your own `aria-live` region for responses, the conversation log already announces new messages.
- **Test with a keyboard only.** Check Tab order, Escape behaviour and the toolbar keys in your build.
- **Test voice mode with a screen reader.** Confirm that the state and caption are announced, and that the microphone and End buttons are reachable.
- **Do not rely on colour alone.** Voice state and approval status are shown with text as well as icons.

---

## See Also

- [Voice Mode](voice-mode.md) for the voice bar and its controls.
- [Speech Features](speech-features.md) for speech to text and speech setup.
- [Toolbar Configuration](toolbar-items.md) for toolbar items and their alignment.
- [Prompt History Recall](prompt-history-recall.md) for the arrow key rules in the prompt.
- [Human in the Loop Approval](human-in-the-loop-approval.md) for approval dialogs and their keyboard behaviour.
- [Accessibility in Syncfusion Angular components](https://ej2.syncfusion.com/angular/documentation/common/accessibility) for the shared component accessibility overview.
