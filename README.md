# Cloudy AI

Android app (Capacitor + wllama/llama.cpp in the WebView).

- Models tab: built-in library, abliterated section (live from Hugging Face), Hugging Face search, add your own (repo name, direct .gguf link, or a .gguf file from the phone).
- Chat: streaming, files, pictures (text-only models cannot read them), code boxes with copy and HTML preview.
- Cloud tab: create named API keys, start the server, open the shown address on another device on the same Wi-Fi. Deleting a key blocks it immediately. Works with OpenAI-style clients: POST /v1/chat/completions, GET /v1/models, `Authorization: Bearer <key>`.

## Build the APK on GitHub
1. Put the files from this folder (not the zip) in your repo, branch main. Make sure `.github/workflows/build-apk.yml` is there.
2. Actions tab > Build APK > Run workflow.
3. When it turns green, open the run and download the `cloudy-ai-apk` artifact (a zip). Unzip it.
4. Install `app-debug.apk` on the phone (allow "Install unknown apps" when asked).

## Notes
- Models run on the phone's CPU, so keep them small. The half-device check uses reported RAM and storage.
- One model answers at a time. Keep the app open while the server is on.
- Untested: written without a device or build environment. If the build fails, send me the error from the Actions log.
