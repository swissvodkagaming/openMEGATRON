# OpenMEGATRON changelog

## 1.6.1 · Windows stable

- Setup finds existing installations and asks before replacing program files. Upgrades retain local data, connections, preferences and Colibri model registrations.
- Windows checks GitHub for stable releases on startup and every 12 hours. It verifies the update signature and installer checksum before asking to quit and install. Automatic checks can be disabled in setup or the tray.
- Choose from 15 interface languages in setup and in the app. Translations are awaiting native-speaker review.
- [Download Windows 1.6.1](https://github.com/swissvodkagaming/openMEGATRON/releases/tag/v1.6.1). Android, macOS and Linux remain previews.

## 1.5.0

- **Windows** — Added a single Setup.exe download with embedded package verification. The smaller Windows ZIP and full source archive remain available. Settings → Colibri models → Check model readiness shows free memory, storage, detected GPU usage, model links and a suggested installed model. Language models remain a manual choice.
- **Android preview** — Added a signed APK with native bottom navigation, touch controls, share-to-draft, on-device dictation on supported devices and offline speech playback.
- **macOS preview** — Added a universal app for Apple Silicon and Intel with a local browser interface, keyboard shortcuts and a private profile.
- **Linux preview** — Added Debian packages with application menu launchers and portable ZIPs for amd64 and arm64 desktops.
- **Portable tools** — Added local notes, in-app reminders, arithmetic, three assistant styles, optional history, STOP and local chat via a separately installed compatible server. Windows automation, background wake detection and Colibri management remain Windows features.
- **Builds** — ZIP-only staging by default, retained license notices, checksums and collision checks. No model weights, chats or signing keys are distributed.

The macOS, Linux and Android builds are previews. They were cross-built and package-checked on Windows. Native device behavior still needs validation. Windows setup is unsigned and the Mac app is not notarized.

[Download 1.5.0](https://github.com/swissvodkagaming/openMEGATRON/releases/tag/v1.5.0) · [Platform guide](PLATFORMS.md)

## V1.0.0

[First public Windows release](https://github.com/swissvodkagaming/openMEGATRON/releases/tag/V1.0.0), with the 1.4.0 application package.
