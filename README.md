# Gorombo Desktop Assist

[![Latest release](https://img.shields.io/github/v/release/dansasser/gorombo-desktop-assist?style=flat-square&label=latest&color=0969da)](https://github.com/dansasser/gorombo-desktop-assist/releases/latest)
[![Windows x64](https://img.shields.io/badge/Windows-x64-0078D4?style=flat-square)](#download-and-install)
[![License – Free for personal use](https://img.shields.io/badge/license-free%20for%20personal%20use-18794e?style=flat-square)](LICENSE)
[![Total downloads](https://img.shields.io/github/downloads/dansasser/gorombo-desktop-assist/total?style=flat-square&color=0969da)](https://github.com/dansasser/gorombo-desktop-assist/releases)
[![Gorombo](https://img.shields.io/badge/Gorombo-4338ca?style=flat-square)](https://gorombo.com)

**Screen reading and dictation for Windows. Bring your own AI.**

All you need is a compatible speech service. Enter its address, model and API key if needed. For reading, choose a voice too. Use either feature on its own or connect different services for each.

[Download Setup for Windows x64](https://github.com/dansasser/gorombo-desktop-assist/releases/download/v0.8.0/GoromboDesktopAssist-0.8.0-windows-x64.Setup.exe) · [Portable ZIP](https://github.com/dansasser/gorombo-desktop-assist/releases/download/v0.8.0/GoromboDesktopAssist-0.8.0-windows-x64.zip) · [Release notes](CHANGELOG.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="doc/screenshots/main-dark.png">
    <img src="doc/screenshots/main-light.png" alt="Gorombo Desktop Assist player showing the reading shortcut and how to connect a speech service" width="440">
  </picture>
</p>

## Features

- **Read a selection aloud.** Select text in an app and press **Ctrl+Alt+R**. Pause, resume or stop from the player.
- **Dictate into a text field.** Press **Ctrl+Alt+D** and speak. Insert phrases as you go or review and edit the transcript first.
- **Choose how you work.** Change shortcuts, hold a key to talk or run a speech server on your PC. Choose a light or dark theme or follow Windows.

Reading and dictation are the first two features. More desktop tools are planned. Reading works in apps that expose selected text to Windows UI Automation.

## Show player

The compact WinUI 3 player shows your shortcut and reading progress. During playback, choose **Pause** or **Stop**. Choose **Resume** to continue. Use Tab to move between controls and the arrow keys to move between buttons.

## Appearance

In **Settings**, open [**Theme** under **Appearance**](doc/screenshots/appearance.png) and choose **System**, **Light** or **Dark**. System follows Windows and is the default on first use and after upgrading from 0.7.0 or earlier. Changes apply immediately to every window. Windows high contrast takes priority.

## Screenshots

[Compare the player with 0.7.1](doc/screenshots/comparison.png) · [Playback controls](doc/screenshots/playback-light.png) · [About](doc/screenshots/about-dark.png)

| Connect a voice | Set up dictation |
| --- | --- |
| ![Voice service settings](doc/screenshots/voice-light.png) | ![Dictation service and shortcut settings](doc/screenshots/dictation-light.png) |
| **Review before typing** | **Check for updates** |
| ![Editable transcript in dark mode](doc/screenshots/review-dark.png) | ![Update sources in dark mode](doc/screenshots/updates-dark.png) |

[See all six windows in light and dark mode](doc/screenshots/)

## What you need

Setup and the portable ZIP include the Windows App Runtime. Keep all the files and language folders together when moving a portable copy.

Choose a service that supports text to speech for reading or speech to text for dictation. No account, model, API key or usage credits come with the app. Your provider may charge for requests.

## Download and install

1. Choose [Setup or the portable ZIP](https://github.com/dansasser/gorombo-desktop-assist/releases/tag/v0.8.0). The Windows executables are unsigned. Compare your download’s SHA-256 with the matching `.sha256` file. In PowerShell, run `Get-FileHash .\GoromboDesktopAssist-0.8.0-windows-x64.Setup.exe` or substitute the ZIP filename.
2. Run Setup for your account and open **Gorombo Desktop Assist** from Start. For portable use, extract the entire ZIP and run `GoromboDesktopAssist.exe`.
3. Right-click the blue waveform in the notification area and choose **Show player** to reopen the window. **Close** hides it. **Exit** quits the app.

## Set up reading

1. In **Settings → Voice settings**, choose **OpenAI-compatible · PCM** for the examples below.
2. Enter the base URL, model, voice and key. Choose **Save**, then **Test Voice**. The test sends “Read this one.” Listen for the voice you chose.
3. Select one passage in another app and press **Ctrl+Alt+R**. Press it again to stop.

## Set up dictation

1. Open **Settings → Dictation**. Enter the server URL, model and key if needed. Leave **Language** blank for the server default or enter a supported code such as `en`.
2. Choose **Test engine** to send one second of generated silence. After the test passes, choose **Save**.
3. Click in an editable field. Press **Ctrl+Alt+D**, release the keys and wait for the tone. Pause briefly between phrases. Press the shortcut again to stop. Keep the field focused until the last words arrive.
4. To check your words before they go into the field, enable **Review before typing**. To record only while holding the shortcut, enable **Hold to talk**.

## Provider examples

Enter the base address through `/v1`. The app adds the audio route. These settings follow the linked provider documentation. Use the built-in tests to check your service.

| Service | Base URL or server URL | Model | Voice | API key |
| --- | --- | --- | --- | --- |
| [OpenAI reading](https://developers.openai.com/api/docs/guides/text-to-speech) | `https://api.openai.com/v1` | `gpt-4o-mini-tts` | `alloy` | OpenAI API key |
| [OpenAI dictation](https://developers.openai.com/api/docs/guides/speech-to-text) | `https://api.openai.com/v1` | `gpt-4o-mini-transcribe` or `whisper-1` | — | OpenAI API key |
| [Groq Whisper dictation](https://console.groq.com/docs/speech-to-text) | `https://api.groq.com/openai/v1` | `whisper-large-v3-turbo` or `whisper-large-v3` | — | Groq API key |
| [Speaches dictation](https://github.com/speaches-ai/speaches/blob/master/docs/usage/speech-to-text.md) | `http://127.0.0.1:8000/v1` | `Systran/faster-distil-whisper-small.en` | — | Blank if keyless |
| [Kokoro-FastAPI reading](https://github.com/remsky/Kokoro-FastAPI) | `http://127.0.0.1:8880/v1` | `kokoro` | `af_heart` | Blank if keyless |

OpenAI lists the examples above as deprecated. Its guides give shutdown dates of January 6, 2027 for the speech model and February 26, 2027 for the transcription models. Check availability before choosing them.

The local examples assume you already run those servers on this PC and have the models installed. Speaches exposes faster-whisper through an OpenAI-compatible API. Reading requests raw 24 kHz mono 16-bit PCM. Dictation sends a WAV file and expects JSON with a `text` field. Use HTTPS for remote servers and supply a key for remote reading. See [connection details and troubleshooting](doc/voice-configuration.md).

## Shortcuts

| Action | Default |
| --- | --- |
| Read a selection or stop | **Ctrl+Alt+R** |
| Start or stop dictating | **Ctrl+Alt+D** |
| Type the reviewed transcript | **Enter** |
| Add a line in review | **Shift+Enter** |
| Discard the transcript | **Escape** |

Use **Settings** to change the reading shortcut and **Settings → Dictation** to change the dictation shortcut. Choose different combinations for each.

## Privacy

Your reading provider receives the voice sample and text you submit. Your dictation provider receives audio while you dictate, including when review is on. Review takes place after transcription. Check your provider’s retention policy before sending sensitive information.

Reading leaves the clipboard alone. If dictation loses the target field, untyped text may replace the clipboard and enter clipboard history. Both editions share per-user settings. Windows encrypts saved keys for your account. Service addresses and model names remain readable.

## Updates

Run the newer Setup over your installed copy. It keeps your settings, shortcuts and saved keys. From 0.7.0 onward, **Settings → Check for Updates → GitHub** checks the latest signed release index. **Folder** checks downloaded files. Choose **Update** and confirm in Setup. For portable use, exit and extract a fresh ZIP.

Upgrading from 0.5 or 0.6? Run the new Setup directly. The old update dialog checks local folders only. To use it, download `ScreenReader-windows-x64.json` and `ScreenReader-0.8.0-windows-x64.Setup.exe` together from the [release](https://github.com/dansasser/gorombo-desktop-assist/releases/tag/v0.8.0), then choose their folder.

## Support

[Report an issue](https://github.com/dansasser/gorombo-desktop-assist/issues) with your app version, Windows version and the message you saw. Leave out keys, private addresses, personal text, audio and settings files. [About Dan Sasser and Gorombo](AUTHORS.md)

## License

Copyright © 2026 Gorombo. Free for personal, non-commercial use. No redistribution, resale or reverse engineering. See the [license](LICENSE).
