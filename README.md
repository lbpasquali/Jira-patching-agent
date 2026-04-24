# Jira Patching Agent 🤖

A Python automation agent that monitors Jira Service Management patching tickets and Outlook email, orchestrating the approval workflow for weekly server patching cycles.

## Overview

This agent eliminates manual ticket-chasing by automatically monitoring patching tickets, tracking email approvals from server owners, and attaching responses directly to the corresponding Jira tickets — ensuring the weekly CAB approval deadline is always met.

## Workflow

```
Jira (ITSM)                    Outlook (Shared Mailbox)
     │                                   │
     ▼                                   ▼
Monitor open patching tickets    Monitor approval replies
     │                                   │
     └──────────────┬────────────────────┘
                    ▼
         Match reply to ticket
                    │
                    ▼
         Attach reply to Jira ticket
         Add comment with approver name
                    │
                    ▼
         Verify APPROVED status
         before Wednesday CAB
```

## Features

- **Jira monitoring** — queries open patching tickets via JQL (Jira API v3)
- **Outlook integration** — reads shared mailbox for server owner approval replies
- **Auto-attachment** — attaches email replies to their corresponding Jira ticket
- **Approver attribution** — adds commenter name in ticket comment
- **CAB deadline tracking** — flags tickets not approved before Wednesday cutoff
- **Director escalation detection** — identifies `AWAITING DIRECTOR` tickets requiring manual intervention

## Project Structure

```
patching-agent/
├── config.py          # Environment config (loaded from .env — never committed)
├── jira_reader.py     # Jira API client and ticket monitoring logic
├── outlook_reader.py  # Outlook/Exchange mailbox integration (exchangelib)
├── matcher.py         # Links email replies to Jira tickets
├── main.py            # Entry point and orchestration loop
├── .env.example       # Template for environment variables
└── requirements.txt
```

## Setup

```bash
# Install dependencies
pip install requests jira exchangelib python-dotenv

# Configure environment
cp .env.example .env
# Edit .env with your credentials (see below)

# Run
python main.py
```

## Configuration (`.env`)

```env
JIRA_URL=https://your-instance.atlassian.net
JIRA_USER=your-email@company.com
JIRA_API_TOKEN=your_api_token_here

EXCHANGE_SERVER=outlook.office365.com
MAILBOX_EMAIL=shared-mailbox@company.com
MAILBOX_USER=your-email@company.com
MAILBOX_PASSWORD=your_password_here
```

> ⚠️ Never commit `.env` — it is listed in `.gitignore`.

## Requirements

- Python 3.9+
- Jira Service Management (API v3)
- Microsoft Exchange / Office 365 mailbox access

## Technologies

`Python` · `Jira API v3` · `exchangelib` · `Requests` · `Jira Service Management`

## Author

Lorenzo Pasquali — IT Operations / Patching Engineer  
[LinkedIn](https://linkedin.com/in/YOUR-PROFILE) · [GitHub](https://github.com/YOUR-USERNAME)
