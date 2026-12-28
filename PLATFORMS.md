# MEGATRON portable previews · 1.5.0

Android, macOS and Linux can run independently of a Windows computer. They share on-device notes, reminders, arithmetic, a conversation view, a nickname and three response styles. Desktop launches a local page in the default browser. Android uses a bundled WebView and native navigation. No account is required.

## Setup

- **Android 8 or newer**. Use an up-to-date Android System WebView. Install the signed APK from this release. If Android asks, allow this installation source only if you trust the download. The Share menu accepts plain text as an editable draft. On Android 12 or newer, Speak appears when the device offers on-device recognition. Grant microphone access only if using it. Review the transcript and tap Send. An offline English voice is required for spoken replies.
- **macOS 14 or newer**. Extract the universal ZIP, move MEGATRON.app to Applications and open it. This preview is not notarized. Follow your organization's security policy if Gatekeeper blocks it. Both Apple Silicon and Intel builds are included.
- **Linux desktop**. On Debian or Ubuntu, select the matching architecture and install the .deb through the package manager. Alternatively, unzip the matching archive in your own folder, then run `chmod +x openmegatron && ./openmegatron`. Both variants require a current browser and xdg-open. The Debian package adds a launcher to the application menu.

On macOS and Linux use Command or Control with K to focus the composer and with comma for settings. Closing the browser tab ends the local service after about three minutes without a heartbeat. Reopening the launcher returns to the local session. Use a trusted browser profile. History is off by default and an unrecorded chat disappears when you reload.

## Local models and tools

Try `Help`, `Note: buy milk`, `Remind me in 10 minutes to stretch`, `Show reminders` or `32 * 7`. Leave MEGATRON open and visible for timely reminders. Missed reminders are shown when you return. These are in-app reminders, not system alarms.

For general questions, separately install a model in a trusted local server on the same device. In Settings choose Ollama (11434), LM Studio (1234) or llama.cpp (8080), select **Detect models** or enter an installed ID and save. Availability depends on your platform. Android needs its own compatible server reachable on loopback. There is no built-in mobile inference engine. Only the current question and assistant style are sent to the selected local server. A server can forward requests, so use an offline configuration. The app follows no model server redirects. STOP cancels the client request and pauses new sends until Resume. A server may continue computing independently.

Profile files are private to the local account or Android app, not encrypted by the app. Desktop uses the openMEGATRON folder under the user configuration directory. Clearing chat leaves notes and reminders intact. The previews have no background wake listener, Windows automation, screen capture, Colibri manager, cloud key storage or Windows integrations. Their hardware and OS behavior still need native validation.

## Rebuild from the full ZIP

Use the reviewed full source package, which includes the Windows installer and build inputs. In portable, use Go 1.27 with CGO_ENABLED=0. Set GOOS and GOARCH to each combination of darwin or linux and amd64 or arm64. Run `go build -trimpath -buildvcs=false -ldflags="-s -w" -o <build-folder>/<os>-<arch> .`. Then run `python package.py <build-folder> <new-output-folder> <go-installation>`. Check the generated files on each target before distribution.

For Android use JDK 17 and Android SDK platform 35 with Build Tools 35.0.0. Set JAVA_HOME and ANDROID_HOME. Run `./android/build.ps1 -Out <new-folder>` from PowerShell on Windows. Sign unsigned.apk with your own private release key using apksigner, then run `apksigner verify --verbose`. Forks need a distinct app ID or must uninstall the official app first, which removes its local data.

For Windows run the desktop build workflow in the full source package. The setup builder embeds the verified Windows ZIP with the Windows .NET Framework compiler. `openMEGATRON-Setup.exe --verify` checks its embedded digest and extraction without launching setup.
