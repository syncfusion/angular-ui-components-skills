# Voice Mode in Angular AI AssistView

## Table of Contents
- [Overview](#overview)
- [Enabling Voice Mode](#enabling-voice-mode)
- [Voice Settings Properties](#voice-settings-properties)
- [Custom Speech Adapter](#custom-speech-adapter)
- [Starting and Stopping Voice Mode](#starting-and-stopping-voice-mode)
- [Voice Mode Controls](#voice-mode-controls)
- [Events](#events)
- [Relation to Speech to Text and Text to Speech](#relation-to-speech-to-text-and-text-to-speech)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)

---

## Overview

**Voice mode** is a live voice conversation in the AI AssistView. The assistant listens, sends what the user said after a pause, reads the answer aloud sentence by sentence while it streams, and then listens again. It is built on the browser's speech recognition and speech synthesis (Web Speech API) by default, and a custom speech adapter can replace them.

Voice mode is a different feature from the single-utterance speech features:

- **Speech to text** (dictation) turns one spoken phrase into text in the prompt input. See [Speech Features](speech-features.md#built-in-speech-to-text-recommended).
- **Text to speech** reads a single response aloud from the response toolbar. See [Text to Speech](text-to-speech.md).

Voice mode uses its own settings (`voiceSettings`). It does not read `speechToTextSettings` or `textToSpeechSettings` except for one language fallback described in [Speech settings](#voice-settings-properties).

---

## Enabling Voice Mode

Set `voiceSettings.enable` to `true` to show the voice button in the prompt input. The option is `false` by default, so no voice button is rendered until it is enabled.

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewModule, AIAssistViewComponent, AssistEventArgs, VoiceSettingsModel } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    selector: 'app-root',
    standalone: true,
    imports: [AIAssistViewModule],
    template: `
        <ejs-aiassistview
            #voiceAssistView
            id="aiAssistView"
            promptPlaceholder="Type a message..."
            [voiceSettings]="voiceSettings"
            (voiceModeChange)="onVoiceModeChange($event)"
            (promptRequest)="onPromptRequest()">
        </ejs-aiassistview>
    `
})
export class AppComponent {
    @ViewChild('voiceAssistView')
    public voiceAssistView!: AIAssistViewComponent;

    public voiceSettings: VoiceSettingsModel = {
        enable: true,
        language: 'en-US',
        speechRate: 1,
        silenceTimeout: 1200
    };

    public onPromptRequest(): void {
        setTimeout(() => {
            this.voiceAssistView.addPromptResponse('Voice mode listens, sends what you said when you pause, and then answers aloud.');
        }, 1000);
    }

    public onVoiceModeChange(args: AssistEventArgs): void {
        console.log(args.payload.active ? 'Voice mode started' : 'Voice mode ended');
    }
}
```

The voice button is a built-in control on the right side of the prompt footer. It is not an item of `toolbarSettings`, so it cannot be moved or re-ordered with toolbar items.

---

## Voice Settings Properties

All options are sub-properties of `voiceSettings` (type `VoiceSettingsModel`).

| Property | Type | Default | Description |
|---|---|---|---|
| `enable` | `boolean` | `false` | Shows the voice mode button in the prompt input. |
| `language` | `string` | `''` | Language of recognition and speech, as a BCP 47 tag (for example `en-US`, `ta-IN`). Empty uses the browser language. |
| `speechRate` | `number` | `1` | Speech rate, from 0.1 to 10. |
| `speechPitch` | `number` | `1` | Speech pitch, from 0 to 2. |
| `voiceName` | `string` | `''` | Name of a `speechSynthesis` voice. Empty, or a name the browser does not list, uses the default voice of the language. |
| `silenceTimeout` | `number` | `1200` | Pause, in milliseconds, after which the recognized utterance is sent. |
| `allowBargeIn` | `boolean` | `false` | Speaking while the assistant talks interrupts it and its response. Use with headphones. |
| `adapter` | `VoiceAdapter` | `null` | A custom speech adapter. When `null`, the browser's Web Speech API is used. See [Custom Speech Adapter](#custom-speech-adapter). |

### Speech settings notes

- **Language fallback.** When `voiceSettings.language` is empty, the source uses `speechToTextSettings.lang` if it is set, and then the browser language (`navigator.language`, then `navigator.languages[0]`). `en-US` is used only when the browser reports no language. The UG page says only "the browser language", so the `speechToTextSettings.lang` fallback is not documented there.
- **`silenceTimeout` of `0`** is treated as unset and becomes `1200`, because the source uses `silenceTimeout || 1200`.
- **Ranges.** The `speechRate` and `speechPitch` ranges are documented in the source comments. The source does not clamp values outside those ranges.

---

## Custom Speech Adapter

`voiceSettings.adapter` accepts an object that implements the `VoiceAdapter` contract. Use it to connect a realtime speech service instead of the Web Speech API. When the adapter is set, the voice button depends on the adapter's `supported()` result, not on the browser.

| Member | Signature | Purpose |
|---|---|---|
| `supported` | `supported(): boolean` | `true` when recognition and synthesis are available. |
| `listen` | `listen(handlers: VoiceListenHandlers): void` | Starts recognition. Calls `onPartial(text)` with interim text, `onEnd()` when recognition stops by itself, and `onError(code)` on failure. |
| `stopListening` | `stopListening(): void` | Stops recognition. |
| `speak` | `speak(text: string, onEnd: () => void): void` | Speaks one sentence. Call `onEnd` when speech finishes or is cancelled. |
| `stopSpeaking` | `stopSpeaking(): void` | Stops speech in progress. |
| `dispose` | `dispose?(): void` | Optional cleanup. Only called for adapters that the session created, not for an adapter supplied in `voiceSettings`. |

Error codes passed to `onError` include `not-allowed` (microphone blocked) and `unsupported`. Either one ends voice mode. Other codes are reported through the internal voice error path and do not end the session.

> The `VoiceAdapter` and `VoiceListenHandlers` types are declared in the component source (`dom/voice.ts`). The page the UG publishes does not describe them, and the package exports used for these types in the Angular package were not checked in this repo.

---

## Starting and Stopping Voice Mode

### Methods

| Method | Returns | Description |
|---|---|---|
| `startVoiceMode()` | `void` | Starts a voice conversation. Does nothing unless `voiceSettings.enable` is `true`. Switches the view to the conversation first. |
| `stopVoiceMode()` | `void` | Ends the voice conversation. |

```typescript
import { Component, ViewChild } from '@angular/core';
import { AIAssistViewModule, AIAssistViewComponent } from '@syncfusion/ej2-angular-interactive-chat';

@Component({
    selector: 'app-root',
    standalone: true,
    imports: [AIAssistViewModule],
    template: `
        <button type="button" (click)="startVoice()">Start voice</button>
        <button type="button" (click)="endVoice()">End voice</button>
        <ejs-aiassistview
            #voiceAssistView
            id="aiAssistView"
            [voiceSettings]="voiceSettings">
        </ejs-aiassistview>
    `
})
export class AppComponent {
    @ViewChild('voiceAssistView')
    public voiceAssistView!: AIAssistViewComponent;

    public voiceSettings = { enable: true };

    public startVoice(): void {
        this.voiceAssistView.startVoiceMode();
    }

    public endVoice(): void {
        this.voiceAssistView.stopVoiceMode();
    }
}
```

Users can also start voice mode from the voice button in the prompt input and end it from the voice bar.

---

## Voice Mode Controls

While voice mode is on, a voice bar replaces the prompt input area. It shows:

| Control | Shown when | Action |
|---|---|---|
| State label | Always | `Listening`, `Thinking`, `Speaking`, or `Microphone off`. |
| Caption | Always | The recognized text while listening, or the sentence being spoken. |
| **Interrupt** button | While thinking or speaking | Stops the answer and its speech, then listens again. |
| **Microphone** toggle | Always | Turns the microphone off or on. The button is `aria-pressed` to show the muted state. |
| **End** button | Always | Ends voice mode. |

The **Escape** key ends voice mode while focus is in the prompt area.

### Button behaviour

- **Interrupt cancels the running response.** It does not only stop speech. The source calls the thread's cancel-run operation, so the response stops before it completes.
- **Microphone off** stops recognition and clears the pending utterance. An answer that is already being read keeps being read until it finishes.
- **Focus** moves to the End button when voice mode starts, and back to the prompt input when it ends.

---

## Events

### voiceModeChange

Fires when voice mode starts or ends. The event payload is an `AssistEventArgs` object. Its `payload.active` flag is `true` when voice mode starts and `false` when it ends.

| Argument | Type | Description |
|---|---|---|
| `eventName` | `string` | The runtime event name (`voiceModeChange`). |
| `payload.active` | `boolean` | `true` when voice mode started, `false` when it ended. |

```typescript
public onVoiceModeChange(args: AssistEventArgs): void {
    console.log(args.payload.active ? 'Voice mode started' : 'Voice mode ended');
}
```

The UG and the source agree on this event. Other voice runtime signals (state changes, recognized prompts, interrupts, and errors) are emitted internally. They are not public AIAssistView events. The only visible error handling is a toast for a blocked microphone, described in [Edge Cases](#edge-cases).

---

## Relation to Speech to Text and Text to Speech

| Feature | Configured by | Scope |
|---|---|---|
| Speech to text (dictation) | `speechToTextSettings` | One phrase inserted into the prompt input. See [Speech Features](speech-features.md#built-in-speech-to-text-recommended). |
| Text to speech | `textToSpeechSettings` and the `e-assist-audio` response toolbar item | Reads one response aloud. See [Text to Speech](text-to-speech.md). |
| Voice mode | `voiceSettings` | Continuous conversation: listens, sends, reads the answer aloud, listens again. |

Voice mode does not use `textToSpeechSettings`. It has its own speech options in `voiceSettings`. The one shared setting is the language fallback noted in [Speech settings notes](#speech-settings-notes).

For the toolbar that contains the response audio button, see [Toolbar Configuration](toolbar-items.md). Voice mode's button is not part of that configuration.

---

## Default Behaviour

- Voice mode is off until `voiceSettings.enable` is `true`.
- With `enable` set, the voice button appears in the prompt footer. It is hidden when the browser (or the custom adapter) does not support speech recognition and synthesis.
- Recognized speech is sent after `silenceTimeout` (1200 ms) of no new recognized text.
- The answer is read aloud as it streams. Each finished sentence is queued for speech. A sentence ends at `.`, `!` or `?` followed by a space, at a CJK full stop, or at a line break.
- While the answer is being read, recognition is paused unless `allowBargeIn` is `true`.
- When the answer finishes and the queue is empty, listening starts again.
- Calling `startVoiceMode()` while voice mode is already on does nothing.
- If a response is already running when voice mode starts, that response is read aloud.
- Recognized speech is sent as a normal prompt, so it follows the same path as a typed prompt (for example, `promptRequest` when no provider or transport is configured).

---

## Edge Cases

- **Microphone blocked (`not-allowed`).** Voice mode ends. A toast tells the user to allow the microphone in browser settings.
- **Browser without speech support.** The voice button is hidden. `startVoiceMode()` shows an error toast (`Voice mode needs speech recognition and speech synthesis (Chrome, Edge or Safari).`) and does not start.
- **Recognizer stops with no speech.** Recognition restarts while voice mode is listening.
- **Speech engine fails.** The sentence stays on screen and the conversation continues.
- **Barge-in with `allowBargeIn: true`.** Recognized text longer than three characters interrupts the answer. Speakers can trigger barge-in on their own audio, so use headphones.
- **Interrupt during a response.** The response is cancelled (see [Button behaviour](#button-behaviour)).
- **Escape while voice mode is on.** Voice mode ends, and the Escape key is not passed on to the component's document-level shortcut handler. A running response is not cancelled by this Escape.

---

## Restrictions

- Voice mode depends on the browser's speech recognition and speech synthesis unless a custom `adapter` is set. The source's error text names Chrome, Edge and Safari.
- Voice mode starts only with `voiceSettings.enable` set to `true`. `startVoiceMode()` does nothing otherwise.
- The voice button is a built-in control. It cannot be placed through `toolbarSettings`.
- Changing `voiceSettings` rebuilds the prompt input (the source treats `voiceSettings` as a rebuild property). Avoid changing it during an active conversation.
- Speech output for voice mode uses one utterance at a time. Long answers are read sentence by sentence.
- The `speechRate` and `speechPitch` ranges are not enforced by the source.

---

## Best Practices

- **Enable only where a microphone is expected.** Voice mode needs microphone permission. Offer it as an option, and do not rely on it as the only input method.
- **Use `language` for the expected speaker language.** Set a BCP 47 tag so recognition and speech use the same language, and set `voiceName` only when a specific voice is needed.
- **Tune `silenceTimeout` for the user's pace.** The 1200 ms default suits most speech. Raise it when users pause mid-sentence; lower it for quick commands.
- **Keep `allowBargeIn` off by default.** Turn it on only when users are likely to use headphones.
- **Track state with `voiceModeChange`.** Use it to update your own UI (for example, a status indicator) and to pause other audio.
- **Handle `voiceModeChange` for both states.** A blocked microphone ends a session that has already started, so a `voiceModeChange` with `active: false` can follow a start with no user action. An unsupported browser never starts a session, so it fires no `voiceModeChange` at all.
- **Use a custom `adapter` only with a realtime service you control.** It replaces the recognition and speech layers, so test each `VoiceAdapter` method, including `onEnd` and `onError` paths.

---

## See Also

- [Speech Features](speech-features.md) for speech to text and speech setup.
- [Text to Speech](text-to-speech.md) for reading single responses aloud.
- [Toolbar Configuration](toolbar-items.md) for toolbar items and response audio.
- [Methods and Actions](methods-and-actions.md) for the other public methods.
- [Accessibility](accessibility.md) for keyboard and screen reader behaviour of the prompt input.
