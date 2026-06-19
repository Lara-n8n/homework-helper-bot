# HomeworkHelperBot — Your Personal AI Tutor in Telegram

An educational assistant built on **n8n**, **Telegram**, and **OpenAI (GPT-4o / GPT-4o-mini)**.
It helps language learners (CEFR levels A1–C1): checks homework, trains pronunciation,
recognizes handwritten text from photos, and keeps a 24/7 conversation going.

## Features

- 📝 **Homework checking** — recognizes handwritten text from photos via GPT-4o Vision, analyzes mistakes, and returns a structured report
- 🗣 **Pronunciation training** — the bot generates a reference phrase (TTS), the student sends a voice message, Whisper transcribes it, and GPT compares and gives feedback
- 🎯 **Hybrid input** — free text plus commands (`/speak`, `/listen`, and others)
- 🧠 **Shared session memory** — the task generator, tester, and checker all work from a single shared context (Simple Memory)
- 🔀 **Multi-level routing** — a Switch by content type plus an AI router by intent (with spam filtering)

## Presentation

The architecture and growth strategy are described in the slide deck:
[`docs/HomeworkHelperBot_Evolution.pdf`](docs/HomeworkHelperBot_Evolution.pdf).

## Architecture

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Logic & content | OpenAI GPT-4o / GPT-4o-mini | Generating explanations, tests, and checking answers |
| Vision | OpenAI Vision (GPT-4o) | Reading handwritten text and photos |
| Hearing & voice | OpenAI Whisper + TTS | Speech recognition and reference pronunciation synthesis |
| Nervous system | n8n + Telegram API | Routing and managing data flows |

## Installation

1. Install [n8n](https://docs.n8n.io/) (self-hosted in Docker or cloud).
2. Import the workflow in n8n: **Workflows → Import from File** → select `workflow/homework-helper-bot.json`.
3. Create credentials:
   - **Telegram account** — a bot token from [@BotFather](https://t.me/BotFather)
   - **OpenAi account** — an API key from [platform.openai.com](https://platform.openai.com/)
4. Attach the created credentials to the Telegram and OpenAI nodes (in the file they are replaced with the placeholder `REPLACE_WITH_YOUR_CREDENTIAL_ID`).
5. Activate the workflow and set up the Telegram webhook.

## ⚠️ Security

This repository contains **no** real API keys or tokens.
Credential IDs are replaced with placeholders. Never commit real keys —
keep them only in n8n credentials or in a `.env` file (which is in `.gitignore`).

## License

MIT — see [LICENSE](LICENSE).
