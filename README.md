# Screen Reader for Windows

Highlight a passage and press **Ctrl+Alt+R** to listen. To dictate, place the cursor in a text field and press **Ctrl+Alt+D**. Press the same shortcut again to stop. You can set up reading and dictation independently.

**[Download the Windows x64 installer](https://github.com/dansasser/screen-reader/releases/download/v0.6.1/ScreenReader-0.6.1-windows-x64.Setup.exe)**  ·  [Portable ZIP](https://github.com/dansasser/screen-reader/releases/download/v0.6.1/ScreenReader-0.6.1-windows-x64.zip)  ·  [Checksums and release notes](https://github.com/dansasser/screen-reader/releases/tag/v0.6.1)

Screen Reader reads selected text in applications that expose it to Windows UI Automation. For full desktop navigation, use a screen reader such as Windows Narrator. For speech in this app, **bring your own compatible speech service**. The app includes no model, provider account, API key or bundled voice.

## What changed in 0.6.1

Setup and **Check for Updates** now recognize this release as newer than every 0.6.0 test build. If you used an early build, upgrade to get the published fixes for stray words during silence and dictation in the Orca chat box. Your settings and saved keys stay in place. If you already use the public 0.6.0 release, the features are unchanged.

## Install

Use a 64-bit Windows PC with Windows PowerShell, an audio output device and access to your speech service. Pick one download from the release assets.

| Download | How to use it |
| --- | --- |
| `ScreenReader-0.6.1-windows-x64.Setup.exe` | Run Setup for your Windows account. Open **Screen Reader** from Start. |
| `ScreenReader-0.6.1-windows-x64.zip` | Extract all files to a local folder. Run `screen-reader.exe` there. Use `Install.cmd` only if you want a Start shortcut and an installed copy. |

The Windows executables are unsigned. Check the release page and compare the SHA-256 digest of your download with the matching `.sha256` file. In PowerShell, open the folder that contains your download and run the command for your file.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\ScreenReader-0.6.1-windows-x64.Setup.exe
Get-FileHash -Algorithm SHA256 -LiteralPath .\ScreenReader-0.6.1-windows-x64.zip
```

GitHub’s automatic source archives contain this documentation. Use the named release assets above for the application.

## Connect a voice

1. Open **Settings → Voice settings**. Choose the engine that matches your service.
2. Enter your provider’s base URL through `/v1`, model ID, voice or style ID and API key. Save the settings.
3. Choose **Test Voice**. The reader sends “Read this one.” to your service. A successful test enables reading. Verify that you hear the expected voice.
4. Highlight one continuous passage in another app and press **Ctrl+Alt+R**. If the player shows a different shortcut, use the one it displays.

For example, if you already have OpenAI API access, choose **OpenAI-compatible · PCM** and use `https://api.openai.com/v1`, `gpt-4o-mini-tts` and `alloy` with your own key. See the [provider’s speech guide](https://developers.openai.com/api/docs/guides/text-to-speech). Service usage may cost money.

See [Voice configuration](doc/voice-configuration.md) for local servers, streaming requirements, key storage and connection errors.

## Dictate into a text field

1. Open **Settings → Dictation**. Enter the transcription server URL through `/v1`, model, and optional API key and language. Choose **Test engine** to send one second of silence. After the test passes, choose **Save**.
2. Put the cursor where you want the text. Press **Ctrl+Alt+D**, release the keys and wait for the start tone. Speak naturally. Pause briefly after each phrase. You can keep talking while the earlier phrases arrive.
3. Press **Ctrl+Alt+D** again to stop the microphone. Wait for the last phrase before moving the cursor. Completed phrases appear in order without revisions.

Change the shortcut in **Settings → Dictation**. With **Hold to talk**, hold the shortcut while speaking and release it to finish. Typing waits for held modifiers to clear. With **Review before typing**, stop speaking and end the recording to open an editable transcript. Choose **✓ Type** or press **Enter** to return to the original field and type. Use **Shift+Enter** for a new line or **Escape** to discard.

For a browser or desktop chat editor, click inside the message box so the caret appears. Keep that field focused until typing finishes. Choose **Review before typing** to check a message before it goes into the editor.

If you hear **No text field**, dictation stopped typing and copied the remaining text to the clipboard. Check the destination before pasting. An administrator window requires Screen Reader to run as administrator too. See the [dictation setup and privacy guide](doc/voice-configuration.md#dictation).

## Read and control playback

| Action | Control |
| --- | --- |
| Start reading or stop | Press the shortcut shown on the player. |
| Pause or continue | Choose **Pause** or **Resume** on the player. |
| Reopen the player | Right-click the blue speaker in the notification area and choose **Show player**. |
| Change a shortcut | In **Settings**, pick Ctrl+Alt or Ctrl+Shift and a letter. Avoid combinations you already use. |
| Shorten each request | Choose **Settings → Part limit**. Try 160 or 240 if the service rejects long requests. The default is 400 UTF-16 units. |
| Disable speech | Choose **Settings → Turn voice off**. Open Voice settings, save and test to re-enable. |
| Exit | Use **Exit** on the tray menu. |

The reader splits long selections into parts and prepares the next part during playback. Pausing holds audio playback. Stopping cancels work in progress. Requests already received by your provider may still be processed.

## Privacy and limitations

- The reader starts with speech off. Use a provider you trust. It receives test phrases and text submitted for reading. Check the provider’s data handling before reading sensitive material.
- Reading leaves your clipboard alone. It declines protected fields, multiple selections, missing password information, and apps that cannot expose the selection safely. The maximum selection is 32,768 UTF-16 units.
- Dictation captures microphone audio only while listening. It keeps audio in memory and sends each phrase to your tested server. Review happens after transcription. Clipboard fallback replaces the current clipboard and may appear in Windows clipboard history or sync. Avoid dictating sensitive information.
- A shortcut conflict, a service error or an unsupported selection is reported in the player. If selection fails, try a short paragraph in a different text editor. If the player shows **Shortcut in use**, select another binding.
- Both packages use the same per-user preferences. Portable mode still saves settings on the PC. The app does not save selected text or generated audio to those files.

## Update

Run a newer official Setup over the installed copy. Finish or stop playback first. The installer keeps your shortcut and preferences. When upgrading from a build earlier than 0.5.0, configure and test your voice once.

**Check for Updates** checks a local folder. Download the new Setup and `ScreenReader-windows-x64.json` from the same [release](https://github.com/dansasser/screen-reader/releases). Save both in one folder without renaming them. Choose **Settings → Check for Updates → Choose folder**, then **Update** and **Yes**. The app checks the signed release metadata and the installer digest. It does not poll GitHub. For portable use, exit and extract the new ZIP into a separate folder.

## Recovery, removal and intentional rollback

If setup is interrupted, rerun the same trusted Setup to recover. If the reader is busy, exit it and retry. Exit before running `Uninstall.cmd` from `%LOCALAPPDATA%\Programs\Screen Reader`. For a portable copy, remove the extracted folder after exit. To downgrade, uninstall first, then run an earlier trusted Setup.

Removing the app leaves preferences and local update files in `%LOCALAPPDATA%\ScreenReader`. Delete `voice.json` there to remove the saved voice and encrypted key. Delete `settings.json` to reset the reading shortcut and playback preferences. Delete `dictation.json` to remove dictation settings and the encrypted transcription key.

## Support

[Report a problem](https://github.com/dansasser/screen-reader/issues) with the version, Windows version, engine type and the player’s error message. Leave out credentials, configuration files, private URLs and selected text.

Created by **Dan Sasser**. Third-party notices are included in `QuickStart.txt`.
