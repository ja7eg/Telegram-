# Telegram Photo Upload Backend (FastAPI / Python)

An experimental Python backend combining a Telegram bot with FastAPI for studying photo-upload workflows and consent-aware image sharing in a controlled test environment.

**Status: experimental source code, not suitable for public or production deployment.** The current implementation has significant privacy and access-control limitations described below.

## Project overview

- Python, FastAPI and `python-telegram-bot`
- Telegram bot message handlers and administrator-only interface
- HTTP service health check
- Local JSON-based user records and temporary image processing
- Intended integration with a separate browser frontend

The backend code lives in [main.py](main.py); dependencies are listed in [requirements.txt](requirements.txt). The frontend is not included in this repository.

## Privacy and safety requirements

The current source:
- Records Telegram user IDs and profile information;
- Processes images submitted by a separate frontend and forwards images to a user and an administrator;
- Exposes an image-upload route without verified user authentication and permits cross-origin requests.

Do **not** use this code to collect someone's photos, identify people, monitor anyone, or obtain images without specific, freely given, informed consent. Permission to access a browser's camera alone is not consent to capture, transfer, retain or disclose an image.

Before any real deployment, the project requires authenticated requests, restricted origins, an explicit user-triggered photo submission and confirmation, a clear recipient disclosure, privacy notices, and retention/deletion controls. Test only using synthetic images and accounts you control.

## Configuration and development notes

The source expects `BOT_TOKEN` and `ADMIN_ID` environment variables. Real tokens and account identifiers must never be committed. The original Railway setup refers to a separate Netlify frontend and a startup module not present in this repository; that deployment procedure has not been verified.

## Related repository

- [Railway-bot](https://github.com/ja7eg/Railway-bot) — separate Telegram bot prototype used for the browser-link portion of the workflow.

## Frequently asked questions

**Is this a production-ready Telegram photo bot?** No. It is an experimental backend and needs security, privacy and consent safeguards before deployment.

**Does this repository contain a complete frontend?** No; it contains the backend and bot source code only.

**Does it provide access to arbitrary Telegram accounts or cameras?** No. No such access is provided or authorized by this project.
