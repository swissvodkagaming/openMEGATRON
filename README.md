
# OpenMEGATRON

### Powerful by nature. Private by design.

**Open Source | Local-First AI | Windows 10/11 | Android, macOS & Linux previews | Apache 2.0**

---

## Download OpenMEGATRON

### [Download OpenMEGATRON 1.6.1](https://github.com/swissvodkagaming/openMEGATRON/releases/tag/v1.6.1)

| Platform | Installer or app | ZIP alternative |
|---|---|---|
| Windows 10/11 x64 | **[Setup.exe](https://github.com/swissvodkagaming/openMEGATRON/releases/download/v1.6.1/openMEGATRON-Setup.exe)** | [Windows ZIP](https://github.com/swissvodkagaming/openMEGATRON/releases/download/v1.6.1/openMEGATRON-v1.6.1-Windows-x64.zip) |
| Android 8+ · preview | **[Signed APK](https://github.com/swissvodkagaming/openMEGATRON/releases/download/v1.5.0/openMEGATRON-Android.apk)** | — |
| macOS 14+ · preview | **[Universal .app (ZIP)](https://github.com/swissvodkagaming/openMEGATRON/releases/download/v1.5.0/openMEGATRON-macOS-Universal.zip)** | Intel & Apple Silicon |
| Linux desktop · preview | **[Debian / Ubuntu x64](https://github.com/swissvodkagaming/openMEGATRON/releases/download/v1.5.0/openMEGATRON-Linux-amd64.deb)** · **[ARM64](https://github.com/swissvodkagaming/openMEGATRON/releases/download/v1.5.0/openMEGATRON-Linux-arm64.deb)** | [x64 ZIP](https://github.com/swissvodkagaming/openMEGATRON/releases/download/v1.5.0/openMEGATRON-Linux-amd64.zip) · [ARM64 ZIP](https://github.com/swissvodkagaming/openMEGATRON/releases/download/v1.5.0/openMEGATRON-Linux-arm64.zip) |

[Full source ZIP](https://github.com/swissvodkagaming/openMEGATRON/releases/download/v1.6.1/openMEGATRON-v1.6.1.zip) · [SHA-256 checksums](https://github.com/swissvodkagaming/openMEGATRON/releases/download/v1.6.1/SHA256SUMS.txt) · [Changelog](CHANGELOG.md) · [View all releases](https://github.com/swissvodkagaming/openMEGATRON/releases)

**Upgrading Windows?** Quit MEGATRON from the tray, run Setup.exe and confirm the detected folder. Setup keeps your profile, model links and saved connections. Future stable updates download from GitHub and ask before installation. You can disable automatic downloads in setup or the tray menu.

Windows has the full desktop assistant. The standalone previews support notes, in-app reminders, arithmetic and optional chat with a model server on the same device. Desktop automation, background wake listening and the Colibri manager are Windows features.

---

## About OpenMEGATRON

OpenMEGATRON is an advanced, open-source, local-first personal AI assistant for Windows, inspired by OpenJarvis and OpenUltron.

Powered by Colibri, OpenMEGATRON combines agentic intelligence, voice interaction, desktop automation, persistent memory and extensible integrations into a unified personal assistant with its own distinctive identity.

Designed around privacy, performance and everyday practicality, OpenMEGATRON aims to make advanced personal AI accessible to everyone without complicated installation procedures or mandatory cloud subscriptions.

## Key Features

### Intelligent Assistance

- Multi-agent orchestration.
- Intelligent task planning and execution.
- Context-aware assistance.
- Automated workflows.
- Task verification and error recovery.
- Scheduled routines and proactive assistance.

### Three Distinct AI Personalities

- **JARVIS** — Professional and sophisticated.
- **ULTRON** — Analytical and assertive.
- **MEGATRON** — Commanding and direct.

Each personality offers its own distinctive interaction style, voice and visual experience.

### Local AI and Privacy

- Local inference powered by Colibri.
- Hardware-aware model recommendations.
- Automatic model loading and unloading.
- Persistent local memory.
- Semantic knowledge retrieval.
- Optional external AI providers.
- No mandatory cloud subscriptions.

### Voice Interaction

- Speech recognition and synthesis.
- Multilingual support.
- Configurable microphone settings.
- Personality-specific voices.
- Animated visual interfaces.

### Windows Desktop Automation

- Application launching and control.
- Screen understanding and OCR.
- Keyboard and mouse interaction.
- File and document assistance.
- Multi-monitor support.
- Automated desktop workflows.

### Integrations and Productivity

- Model Context Protocol (MCP) support.
- Local document analysis.
- PDF, Word, Excel and PowerPoint processing.
- Email and calendar integration capabilities.
- Scheduled tasks and reminders.
- Extensible tools and workflows.

Some advanced integrations remain under active development.

### Gaming and Performance

OpenMEGATRON features three dedicated resource profiles:

| Profile | Purpose |
|---|---|
| Gaming | Prioritizes gaming performance and reduces assistant resource consumption. |
| Balanced | Balances AI capabilities with system performance. |
| Browsing | Optimizes resource usage for everyday productivity. |

Automatic model unloading helps reduce unnecessary memory consumption when the assistant is inactive.

### Security and User Control

- Configurable application permissions.
- Protected credential storage.
- Local-first data processing.
- Emergency STOP functionality.
- User-controlled external integrations.
- Confirmation requirements for sensitive operations.

## Installation

### Windows

1. Download **Setup.exe** above. For the ZIP option, extract it and double-click `INSTALL.bat`.
2. Follow the guided setup, then start MEGATRON from the desktop shortcut.
3. In **Settings → Colibri models**, open the model manager to install or link your chosen model. Restart MEGATRON. Model weights are never installed automatically.

### Android, macOS and Linux previews

- **Android** — Open the signed APK on your phone and follow Android's install prompt. Use an up-to-date System WebView. Share text to MEGATRON as a draft, or tap Speak on devices with on-device recognition.
- **macOS** — Extract the universal ZIP, move MEGATRON.app to Applications and open it. The preview is not notarized. macOS may block it.
- **Linux** — Open the matching .deb in your software installer. For the portable ZIP, extract it, then run `chmod +x openmegatron && ./openmegatron` in that folder.

On Mac and Linux the launcher opens a local page in your default browser. On all previews, type **Help** for offline tools. For AI chat, start a compatible local server and choose **Settings → Detect models**. [Platform guide and limitations](PLATFORMS.md)

### Automatic Setup for Windows

The installer handles:

- OpenMEGATRON installation.
- Colibri installation.
- Required software dependencies.
- Hardware detection.
- Model recommendations.
- Application configuration.
- Desktop shortcut creation.
- Start Menu integration.

The application also includes maintenance utilities for updating, repairing and uninstalling the software.

## Windows System Requirements

| Component | Requirement |
|---|---|
| Operating System | Windows 10 or Windows 11 |
| Architecture | 64-bit |
| GPU | Compatible dedicated GPU recommended |
| RAM | Depends on the selected AI model |
| VRAM | Depends on the selected AI model |
| Storage | Sufficient space for the application and model files |
| Internet | Required for initial dependency and model downloads |

Actual hardware requirements depend on the selected model and enabled features.

## Privacy Philosophy

OpenMEGATRON is designed around local-first intelligence.

Core AI processing can operate directly on your computer, reducing dependence on external cloud services.

Users remain in control of their data, models, memory, permissions and optional online integrations.

## Project Vision

OpenMEGATRON aims to become one of the most practical, intelligent and accessible open-source personal AI assistants for Windows.

The objective is not simply to create another chatbot, but to develop an intelligent desktop companion capable of understanding objectives, assisting with everyday tasks and adapting to individual users.

The project focuses on:

- Practical intelligence.
- Natural interaction.
- Personalization.
- Local privacy.
- Resource efficiency.
- Windows integration.
- Gaming compatibility.
- Exceptional ease of use.

**Powerful internally. Simple externally.**

## Development Status

OpenMEGATRON V1 is the first official public release.

The project remains under active development, with ongoing improvements to intelligence, performance, voice interaction, integrations, security and reliability.

Some advanced capabilities and hardware configurations require further real-world validation.

The Windows executable is currently unsigned and may trigger Microsoft SmartScreen warnings.

A SHA-256 checksum is provided alongside the release archive to allow users to verify download integrity.

## Contributing

Community contributions, suggestions and feedback are welcome.

You can support development by:

- Reporting bugs.
- Suggesting improvements.
- Testing different hardware configurations.
- Improving documentation.
- Developing integrations.
- Contributing source code.

[Report a bug or suggest a feature](https://github.com/swissvodkagaming/openMEGATRON/issues)

## License

OpenMEGATRON is released under the Apache License 2.0, subject to applicable third-party licenses.

See the [LICENSE](LICENSE) file for details.

## Acknowledgments

OpenMEGATRON draws inspiration from and builds upon the work of the open-source AI community.

Special thanks to the developers and contributors behind:

- **OpenJarvis** — Local AI assistant architecture and agentic intelligence.
- **OpenUltron** — Personal AI assistance, voice interaction and desktop automation.
- **Colibri** — Local inference and model management.

Applicable upstream licenses, copyright notices and attribution requirements must be preserved.

OpenMEGATRON is an independently developed project and is not an official product of its upstream projects or the owners of its character inspirations.

## Support the Project

If you find OpenMEGATRON interesting or useful, consider giving this repository a star.

Your feedback and support help shape the future of the project.

---

### One download. One installer. One desktop shortcut. One intelligent assistant.

### [Download OpenMEGATRON 1.6.1](#download-openmegatron)

**Powerful by nature. Private by design.**
