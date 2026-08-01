# Condominio Mail Bot

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg?style=flat-square&logo=python)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-green.svg?style=flat-square&logo=fastapi)](https://fastapi.tiangolo.com/)
[![Docker](https://img.shields.io/badge/Docker-Latest-blue.svg?style=flat-square&logo=docker)](https://www.docker.com/)
[![Google Cloud Run](https://img.shields.io/badge/GCP-Cloud_Run-orange.svg?style=flat-square&logo=googlecloud)](https://cloud.google.com/run)
[![Microsoft Graph API](https://img.shields.io/badge/Microsoft-Graph_API-0078D4.svg?style=flat-square&logo=microsoft)](https://learn.microsoft.com/en-us/graph/)

A personal automation service designed to intercept Telegram attachments and route them directly to a Microsoft Outlook mailbox.

## Documentation Index
* **[Architecture & Design Decisions](docs/architecture.md):** Architectural choices, code decomposition, internal data flow, and trade-offs.
* **[Operations & Deployment Manual](docs/operations.md):** Complete guide to infrastructure provisioning on GCP, container management, and continuous updates.

## Project Purpose
Forwarding payment receipts from chat applications to email involves repetitive manual steps: downloading the file, opening the email client, writing a standard message, attaching the document, and sending it.

This project eliminates this friction. By acting as a webhook listener, it instantly captures PDF documents sent via Telegram, provides delivery feedback, and routes them directly to the specified inbox. The execution is purely in-memory, meaning no files are saved to disk, keeping the process fast, stateless, and secure.

## Local Development Quickstart

### What You Actually Need
You can run the project locally in two different ways:

* **Python path:** Python 3.11+ and `pip`
* **Docker path:** Docker Desktop only

An HTTPS tunnel such as Ngrok is **not** required just to start the API locally. It is only required when you want Telegram's webhook infrastructure to reach your machine from the public internet.

### 1. Telegram Bot Creation
1. Open Telegram, search for @BotFather and start a conversation.
2. Send the command `/newbot` and follow the instructions to choose a name and username.
3. Save the HTTP API Token provided at the end of the creation.

### 2. Microsoft Azure AD Configuration
To send emails via Microsoft Graph using a personal account (Outlook/Hotmail), follow these registration steps:
1. Access the Microsoft Azure Portal, navigate to Microsoft Entra ID, and select App registrations.
2. Create a new registration. In the Supported account types section, you must select: Accounts in any organizational directory and personal Microsoft accounts.
3. Under Authentication, add the Mobile and desktop applications platform and select the default native redirect URI (`https://login.microsoftonline.com/common/oauth2/nativeclient`).
4. Under API permissions, add the following Delegated permission for Microsoft Graph: `Mail.Send`. Click on Grant admin consent if applicable.
5. Copy your Application (client) ID from the overview page.
6. Note on Credentials: Since this application uses the MSAL Public Client flow via Device Code, you do not need and should not generate a Client Secret. Authentication relies strictly on user consent and the generated Refresh Token.

### 3. Clone the Repository
```bash
git clone [https://github.com/guilhermeguim/condominio_mail_bot.git](https://github.com/guilhermeguim/condominio_mail_bot.git)
cd condominio_mail_bot
```

### 4. Create the Local Environment File
Create a local `.env` file in the root directory. The easiest way is to copy the provided template:
```bash
cp .env.example .env
```

On Windows PowerShell, use:
```powershell
Copy-Item .env.example .env
```

Fill in every variable except `MICROSOFT_REFRESH_TOKEN` for now:
```env
TELEGRAM_BOT_TOKEN=your_telegram_bot_token_here
MICROSOFT_CLIENT_ID=your_azure_client_id_here
MICROSOFT_TENANT_ID=consumers
MICROSOFT_REFRESH_TOKEN=
ALLOWED_CHAT_IDS=your_comma_separated_telegram_chat_ids_here
DESTINATION_EMAIL=your_destination_email_here
EMAIL_SUBJECT=Your email subject here
EMAIL_BODY=Your email body here. Use \n for line breaks
```

Notes:
* `MICROSOFT_TENANT_ID` should stay as `consumers` for personal Outlook/Hotmail accounts.
* `ALLOWED_CHAT_IDS` is a comma-separated whitelist of Telegram chat IDs allowed to use the bot.
* `EMAIL_BODY` supports literal `\n` sequences for line breaks.
* If you already have a valid `MICROSOFT_REFRESH_TOKEN` from another machine, you can paste it directly and skip the token-generation step below.

### 5. Install Dependencies for the Python Path
If you want to run the app directly with Python, install the dependencies locally:
```bash
python -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
```

On Windows PowerShell, activate the virtual environment with:
```powershell
.venv\Scripts\Activate.ps1
```

### 6. Generate the Microsoft Refresh Token
This step requires `MICROSOFT_CLIENT_ID` to already exist in your `.env` file.

Run:
```bash
python src/get_token.py
```

The script will open a device-login flow and print a final line in this format:
```env
MICROSOFT_REFRESH_TOKEN=your_oauth2_refresh_token_here
```

Copy that value into `.env`.

### 7. Start the API Locally
Choose one path:

**Python path**
```bash
uvicorn src.main:app --host 0.0.0.0 --port 8080 --reload
```

**Docker path**
```bash
docker build -t mail-bot-app .
docker run --rm -p 8080:8080 --env-file .env mail-bot-app
```

### 8. Verify That the API Started
Open:
```text
http://127.0.0.1:8080/docs
```

If the FastAPI Swagger page loads, the service is running correctly on your machine.

### 9. Optional: End-to-End Telegram Testing
Telegram webhooks require a public HTTPS URL to reach your local server. This is the only point where you need a tunnel such as Ngrok.

1. Start Ngrok in a separate terminal pointing to port 8080:
```bash
ngrok http 8080
```
2. Copy the secure forwarding URL (e.g., `https://xxxx.ngrok-free.app`).
3. Set your Telegram webhook by replacing the tokens in the following URL structure and executing it in your browser:
```text
[https://api.telegram.org/bot](https://api.telegram.org/bot)<YOUR_TELEGRAM_TOKEN>/setWebhook?url=[https://xxxx.ngrok-free.app/webhook](https://xxxx.ngrok-free.app/webhook)
```
4. Send a PDF to your Telegram bot from a chat ID listed in `ALLOWED_CHAT_IDS`.

The API has only one application endpoint: `POST /webhook`. Telegram posts updates there, the app downloads the PDF into memory, sends the email through Microsoft Graph, and then replies in the same Telegram chat with the result.
