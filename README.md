# Job Application Bot

A browser automation tool for job searching and application assistance using AI-powered web interactions.

## Overview

This project is based on [browser-use web-ui](https://github.com/browser-use/web-ui) and is configured for automated job searching and application processes. It uses AI agents to interact with job boards and application systems.

## Features

- AI-powered browser automation
- Job search and filtering
- Application form assistance
- Resume and cover letter generation
- Multiple LLM support (OpenAI, Anthropic, DeepSeek, etc.)
- Custom browser integration

## Setup

### Prerequisites
- Python 3.11+
- Google Chrome browser
- API keys for your preferred LLM provider

### Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd job-application-bot
```

2. Create virtual environment:
```bash
python -m venv .venv
.venv\Scripts\Activate.ps1  # Windows PowerShell
```

3. Install dependencies:
```bash
pip install -r requirements.txt
playwright install --with-deps
```

4. Configure environment:
```bash
cp .env.example .env
```
Edit `.env` file with your API keys and browser settings.

5. Run the application:
```bash
python webui.py --ip 127.0.0.1 --port 7788
```

Access the web interface at `http://127.0.0.1:7788`

## Configuration

Set up your browser path in `.env`:
```env
BROWSER_PATH=C:\Program Files\Google\Chrome\Application\chrome.exe
BROWSER_USER_DATA=C:\Users\YourUsername\AppData\Local\Google\Chrome\User Data
USE_OWN_BROWSER=true
DEFAULT_LLM=deepseek
```

## Usage

Use the web interface to create prompts for job searching and application automation. The AI agent will handle browser interactions based on your instructions.

## License

MIT License