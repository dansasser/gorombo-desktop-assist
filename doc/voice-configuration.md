# Voice configuration

Open **Settings → Voice settings** while playback is stopped. Select the protocol your speech server actually implements. The reader streams audio as it arrives. Your provider controls how quickly it can generate speech.

![Voice settings with an engine selector and empty fields for the service URL, model, voice and API key](voice-settings.png)

## What to enter

| Field | Value |
| --- | --- |
| Engine | **OpenAI-compatible · PCM** for raw audio, or **Style stream · SSE** for a style catalog and speech events. |
| Base URL | The part before `/audio`, including any provider-specific prefix. An example is `https://api.openai.com/v1`. Omit the final speech route. |
| Model | The exact model ID from your provider. |
| Voice or style | The provider’s voice ID for PCM or the style ID from the SSE service. |
| API key | A bearer token from the provider. Enter just the token. The reader adds the authorization header. |

Use HTTPS for remote services. Keep passwords, tokens, queries and fragments out of the URL. The reader connects directly and refuses redirects. It does not install or start a speech server.

For a server on your own PC, enter its loopback IP, port and API prefix, for example `http://127.0.0.1:8080/v1`. If your local server accepts requests without a key, select **Use no key** and leave the key box empty. Plain HTTP and requests without a key are restricted to loopback IPs. For a server on another computer, use HTTPS and a key.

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

## Files and keys

The app keeps both files under `%LOCALAPPDATA%\ScreenReader`. Use the settings window for routine changes.

- `settings.json` holds the shortcut, section limit and the identity of the tested configuration. The field `key` here is the **shortcut letter**.
- `voice.json` holds the engine, URL, model, voice and an optional encrypted `protected_key`. The app uses [Windows data protection](https://learn.microsoft.com/en-us/windows/win32/api/dpapi/nf-dpapi-cryptprotectdata) for the current user. The URL and voice IDs are readable. Keep both files private.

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
