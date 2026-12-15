# Voice and dictation configuration

Reading and [dictation](#dictation) use separate services, tests and keys. Either feature works on its own.

Open **Settings → Voice settings** while playback is stopped. Select the protocol your speech server actually implements. The reader streams audio as it arrives. Your provider controls how quickly it can generate speech.

![Voice settings with an engine selector and empty fields for the service URL, model, voice and API key](screenshots/voice-light.png)

## What to enter

| Field | Value |
| --- | --- |
| Engine | **OpenAI-compatible · PCM** for raw audio, or **Style stream · SSE** for a style catalog and speech events. |
| Base URL | The part before `/audio`, including any provider-specific prefix. An example is `https://api.openai.com/v1`. Omit the final speech route. |
| Model | The exact model ID from your provider. |
| Voice or style | The provider’s voice ID for PCM or the style ID from the SSE service. |
| API key | A bearer token from the provider. Enter just the token. The reader adds the authorization header. |

Use HTTPS for remote services. Keep passwords, tokens, queries and fragments out of the URL. The reader connects directly and refuses redirects. It does not install or start a speech server.

For a server on your own PC, enter its loopback IP, port and API prefix, for example `http://127.0.0.1:8080/v1`. If your local server accepts requests without a key, leave the key box empty and select **Remove saved key** if switching from an authenticated service. For reading, plain HTTP and requests without a key are restricted to loopback IPs. For a server on another computer, use HTTPS and a key.

Choose **Save**, then **Test Voice**. A successful test enables the shortcut for this configuration. The sample is “Read this one.” You can hear it before you choose any personal text. To switch services, repeat these steps. The reader uses one active provider at a time.

## Engine requirements

Both engines use 24,000 Hz mono audio with signed 16-bit little-endian samples. A service offering only MP3, WAV, or a different sample rate needs a compatible output mode.

### OpenAI-compatible PCM

The reader sends a JSON POST to `{base_url}/audio/speech` with `model`, `voice`, `input` and `response_format` set to `pcm`. The service should stream raw samples as `audio/pcm`, `audio/x-pcm` or `application/octet-stream`. It can also return all samples at once, which increases startup time. See the [speech API guide](https://developers.openai.com/api/docs/guides/text-to-speech).

### Style stream (SSE)

Use this engine only for servers implementing the following contract.

1. **Test Voice** calls `GET {base_url}/audio/styles?model={model}`. Return a catalog such as `{"data":[{"model":"example","id":"narrator","available":true,"revision":"r1"}]}`.
2. The reader posts to `{base_url}/audio/speech/stream` with `model`, `style`, `input`, `response_format: "pcm"` and `stream_format: "sse"`.
3. Return `text/event-stream` with matching `X-Speech-Style` and `X-Speech-Style-Revision` headers. Each `speech.audio.delta` event contains a base64 `audio` value. Finish with a `speech.audio.done` event and `data: [DONE]`. Separate events with a blank line.

A missing style, unexpected revision, incomplete stream or incompatible response stops the request. The app does not silently retry with a different voice or provider.

## Dictation

Open **Settings → Dictation** and choose a shortcut that does not conflict with reading or another program. The default is **Ctrl+Alt+D**. Keep the cursor in the original editable field until typing finishes.

| Setting | What to enter |
| --- | --- |
| Server URL | Your OpenAI-compatible base URL ending in `/v1`. Use HTTPS. HTTP works only with a numeric loopback address on this computer. |
| Model | Your transcription model ID. |
| Language | Optional language code such as `en`. Leave blank for the server default. |
| API key | Optional bearer token without the word Bearer. A blank field keeps the saved key at the same URL. Choose **Remove key** to clear it. |
| Hold to talk | Off by default. Press once to start, then again to stop. When enabled, hold the shortcut and release it to stop. Release all modifiers to allow typing. |
| Review before typing | Off by default. When enabled, the app gathers final phrases until you stop and opens an editable transcript. |

Select **Test engine**, then **Save**. The test sends one second of generated silence. It does not use the microphone. A successful test checks the response format. Test again after changing the server, key, model or language. Your tested voice for reading stays unchanged when upgrading from 0.5.0.

The app posts multipart form data to `/v1/audio/transcriptions` with a `file` containing mono 16 kHz, 16-bit PCM WAV, a `model` and, if supplied, `language`. The server must return JSON with a final `text` string. Silent audio may return an empty string. Redirects are refused. No server or key comes with the app.

Wait for the start tone. A short pause of about 420 milliseconds ends a phrase. Keep individual phrases under a minute. You can speak while earlier requests finish. The stop tone ends recording. The last requests may still be processing. Windows speech announces status and errors. If the microphone is unavailable, check the default input device and microphone access for desktop apps.

Gorombo Desktop Assist skips silence and very quiet background noise. If a weak signal produces only punctuation or a common transcription error such as "thanks for watching," the reader discards that reply. Speak at a normal level. If words are missing, check the input level in Windows Sound settings.

Rich text fields in browsers and Electron apps can work when Windows exposes the focused editor as writable. Click in the editing area first. Selecting text on a page or focusing a list does not make it editable.

Ordinarily each completed phrase is typed once, in speaking order. Review mode lets you edit the whole result first. Use **Shift+Enter** for a line break. **Enter** or **✓ Type** restores the original field and types the edited text. **Escape** discards it. The app checks Windows UI Automation before each insertion and sends Unicode keystrokes. A changed field, protected control or missing writable target stops insertion. **No text field** means you should check for the untyped text on the clipboard. The clipboard can be unavailable if another app has it open.

Windows prevents a regular reader from typing in an elevated window. Use a regular destination if possible. To dictate into an elevated app, exit Gorombo Desktop Assist and deliberately start it with **Run as administrator**. Return to a normal launch afterwards.

The microphone runs only during dictation. Audio stays in memory until sent or discarded. The app does not log audio, transcripts or keys. Review and cancellation cannot recall material the provider already received. Check its privacy and billing terms. Clipboard fallback replaces existing contents and can be retained by clipboard history or sync.

## Files and keys

The app keeps these files under `%LOCALAPPDATA%\ScreenReader`. Use the settings window for routine changes.

- `dictation.json` holds the dictation shortcut, modes, service, test identity and optional key encrypted for this Windows account and server URL. Exit the app and delete this file to reset dictation.
- `settings.json` holds the shortcut, section limit and the identity of the tested configuration. The field `key` here is the **shortcut letter**.
- `voice.json` holds the engine, URL, model, voice and an optional encrypted `protected_key`. The app uses [Windows data protection](https://learn.microsoft.com/en-us/windows/win32/api/dpapi/nf-dpapi-cryptprotectdata) for the current user. The URL and voice IDs are readable. Keep all three files private.

For manual configuration, here is a keyless example for a local service. Replace the example IDs with values your server supports.

```json
{
  "engine": "openai-pcm",
  "base_url": "http://127.0.0.1:8080/v1",
  "model": "example",
  "voice": "narrator"
}
```

The other engine ID is `style-sse`. Exit the reader before editing. Use UTF-8 without a byte order mark. Reopen **Voice settings**, review the values, save and test. Changing the engine or URL requires a fresh key for authenticated access. Re-enter the key on another computer. Avoid copying the protected value or entering plain text keys in JSON.

## Troubleshooting

| Symptom | Try this |
| --- | --- |
| Voice is off | Open Voice settings, save your service, then choose Test Voice. |
| Check voice access | Confirm the key, base URL, account access and model permission. |
| Connection problem | Check the service is running and reachable directly. Confirm HTTPS certificates or the loopback address. |
| Invalid or incomplete stream | Check the engine, route, response type, sample rate and completion messages. |
| Test succeeds but text won’t read | Select a single passage in a supported field. Check the shortcut and the player’s status. |
| Speech breaks between parts | Shorten the selection, check service latency and try a different part limit. A provider slower than playback can still cause pauses. |

[Back to installation and controls](../README.md)
