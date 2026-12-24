# StudyForge

**A local-first Chrome extension for studying 2º de Bachillerato.** StudyForge combines subject notebooks, a visual equation editor, AI-assisted search and Google Docs sync in the browser's side panel. Notes are stored on your device.

[![CI](https://github.com/zainkhan20078-spec/studyforge-chrome-extension/actions/workflows/ci.yml/badge.svg)](https://github.com/zainkhan20078-spec/studyforge-chrome-extension/actions/workflows/ci.yml)
![Manifest V3](https://img.shields.io/badge/Chrome-Manifest_V3-4285f4)
![React 19](https://img.shields.io/badge/React-19-149eca)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178c6)

![StudyForge demo: inserting equations, previewing them and switching subjects](docs/media/demo.gif)

> Recorded from the built extension without a Google account connected, which is why the header shows that Docs sync failed. Notes still save locally.

## Features

- **Equation editor** with maths and physics templates, keyboard macros, undo and a typeset preview
- **Notebooks** organized by subject, with export and import backups
- **AI search** across your notes, files, Drive results or the current page, using your own Gemini, Groq, OpenRouter or OpenAI-compatible key
- **Document import** for PDF, DOCX, text, ZIP, RAR and images, with on-device text recognition
- **Google Docs sync** with an offline queue
- **Browser agent** that asks before each action by default, and hands CAPTCHAs to you

## Screenshots

| Equation editor | Topic templates |
| --- | --- |
| ![Equations in the editor](docs/media/equations.png) | ![Maths templates](docs/media/editor.png) |
| **Physics** | **AI search** |
| ![Physics templates](docs/media/physics.png) | ![AI search workspace](docs/media/search.png) |

<details>
<summary>Help and shortcuts</summary>

![Help and shortcuts](docs/media/help.png)

</details>

## Install

You need Node.js 22.13 or newer and Google Chrome 120 or newer.

```bash
git clone https://github.com/zainkhan20078-spec/studyforge-chrome-extension.git
cd studyforge-chrome-extension
npm install
npm run build
```

1. Open `chrome://extensions` and turn on **Developer mode**.
2. Choose **Load unpacked** and select the `dist/` folder.

AI and Google features need your own keys and OAuth client. The [guide](docs/GUIDE.md) covers setup.

## Development

```bash
npm run dev         # UI in the browser
npm test            # 147 unit and integration tests
npm run typecheck
npm run lint
```

## Project structure

```
src/
├── agent/        Browser agent, page reading and CAPTCHA alerts
├── ai/           Provider routing, key storage and command parsing
├── components/   React UI and the equation editor
├── google/       Docs, Drive and web search
├── ingest/       File import
├── notebook/     Notebook operations and sync queue
├── storage/      IndexedDB schema and backups
├── typing/       Paced typing and dyslexia practice tools
├── background.ts      Service worker
└── contentScript.ts   Page script
```

## Privacy

Notes stay in the browser unless you use an AI, search or sync feature. The extension asks for access to all sites so it can read pages on request and spot CAPTCHAs. API keys are encrypted, but the encryption key is stored in the same browser profile, so this does not protect against someone with access to that profile. See the [privacy notice](PRIVACY.md).

## Status

StudyForge is a personal project and is not on the Chrome Web Store. The remaining steps are in the [release checklist](docs/RELEASE_CHECKLIST.md).

## License

- **Individuals:** free to use, change and share for personal, non-commercial purposes under the [Personal, Non-Commercial Use License](LICENSE).
- **Businesses:** ask for permission or buy a commercial license before using it. See [business use](COMMERCIAL-LICENSE.md).
