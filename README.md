# Q&A Bot CP

An AI-powered Telegram bot built with **Python** and the asynchronous **aiogram** framework. The project integrates locally hosted AI models through **Ollama**, enabling users to interact with a language model and access speech-to-text functionality.

The application is containerized with **Docker Compose** and supports the NVIDIA GPU runtime for accelerated model inference.

## Features

- **Telegram Integration** — Interacts with users through Telegram commands and messages.
- **AI-Powered Responses** — Uses language models served through Ollama to process user requests.
- **Speech-to-Text** — Integrates Whisper for speech recognition.
- **Containerized Deployment** — Runs in Docker containers and is managed with Docker Compose.
- **GPU Acceleration** — Supports NVIDIA GPU runtime for accelerated AI inference.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.12 | Core application language |
| aiogram | Asynchronous Telegram Bot API framework |
| aiohttp | Asynchronous HTTP client |
| asyncio | Asynchronous runtime |
| Ollama API | Local AI model integration |
| Qwen2:70B | Large language model |
| Whisper-base | Speech-to-text model |
| Docker Compose | Container orchestration |
| NVIDIA Container Runtime | GPU acceleration support |

## Requirements

- Docker
- Docker Compose
- Bash support (for the setup scripts)
- NVIDIA GPU runtime and compatible drivers (for GPU acceleration)

## Quick Deployment

### 1. Clone the repository and run the setup script

```bash
git clone https://github.com/SeniorSpeedex/Q-A_BOT_CP && \
mv Q-A_BOT_CP/setup.sh . && \
sh setup.sh && \
cd Q-A_BOT_CP && \
sh nv-runtime-setup.sh
```

### 2. Restart the system

```bash
sudo reboot
```

### 3. Configure the Telegram Bot

Before launching the application, configure your Telegram bot credentials in the local `.env` file.

**Security note:** Never commit your `.env` file or expose bot tokens in the repository. Use environment variables for sensitive configuration.

### 4. Build and launch the containers

For the initial setup and model initialization, run:

```bash
cd Q-A_BOT_CP && \
docker compose up --build
```

## Project Structure

The application combines several components:

- **Telegram Bot** — Handles incoming messages and user interactions.
- **Ollama** — Provides access to locally hosted AI models.
- **Qwen2:70B** — Processes natural-language requests.
- **Whisper-base** — Provides speech recognition capabilities.
- **Docker** — Packages the application and its services into containers.

## Planned Improvements

- User interface and interaction improvements.
- Additional features and AI-powered capabilities.
