# GmailDose

Fetches emails from multiple Gmail accounts, classifies them for criticality using an LLM, and sends a consolidated notification. Runs automatically on a schedule via GitHub Actions.

## How it works

```
Gmail API (5 accounts)
        │
        ▼
   Fetch emails
  (last N hours)
        │
        ▼
  LLM Classifier
 (Gemini / OpenRouter / Azure)
        │
        ▼
  Notification channel
      (Telegram)
```

1. **Fetch** — pulls unread emails from each Gmail account via the Gmail API using OAuth2 refresh tokens. Only emails from the last `LOOKBACK_HOURS` are considered.
2. **Classify** — sends all emails in a single prompt to an LLM. The model returns only the emails it considers critical, along with a reason. Emails from `KEY_SENDERS` are always marked critical. Topics in `EXCLUDED_TOPICS` are always skipped.
3. **Notify** — sends a consolidated Telegram message listing the critical emails with subject, sender, account, and reason.

## Project structure

```
main.py               # orchestrator
gmail.py              # Gmail API fetcher
auth_setup.py         # one-time OAuth2 token generator
models/
  gemini.py           # Gemini classifier (recommended)
  openrouter.py       # OpenRouter classifier
  azure_openai.py     # Azure OpenAI classifier
channels/
  telegram.py         # Telegram notification channel
config.env.example    # copy to config.env for local runs
.github/workflows/
  run.yml.example     # reference GitHub Actions workflow
```

## Setup

### 1. GCP — create OAuth2 credentials

1. Go to [Google Cloud Console](https://console.cloud.google.com/) → APIs & Services → Credentials
2. Create an **OAuth 2.0 Client ID** (Desktop app type)
3. Download `credentials.json` and place it in the project root
4. Enable the **Gmail API** for your project

### 2. Generate refresh tokens

Run once per Gmail account:

> [!NOTE]
> This must be run on your local machine — it opens a browser for the OAuth consent screen.

```bash
pip install -r requirements.lock
python auth_setup.py personal     # opens browser for OAuth consent
python auth_setup.py work
# repeat for each account
```

Each run prints a `GMAIL_<NAME>_REFRESH_TOKEN=...` value. Save these — you'll need them in step 4.

### 3. Choose a model provider

| Provider | Env vars needed | Notes |
|---|---|---|
| `gemini` | `GEMINI_API_KEY`, `MODEL` | Recommended. Fast, generous free tier. |
| `openrouter` | `OPENROUTER_API_KEY`, `MODEL` | 1M free requests/month. Many models. |
| `azure` | `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_API_KEY`, `AZURE_OPENAI_DEPLOYMENT` | Use if you have an Azure subscription. |

### 4. Configure

Copy `config.env.example` to `config.env` and fill in the values:

```bash
cp config.env.example config.env
```

Key settings:

| Variable | Description |
|---|---|
| `MODEL_PROVIDER` | `gemini`, `openrouter`, or `azure` |
| `GMAIL_ACCOUNTS` | Comma-separated account names, e.g. `personal,work` |
| `LOOKBACK_HOURS` | How far back to fetch emails (e.g. `13` for twice-daily runs) |
| `KEY_SENDERS` | Domains/addresses always marked critical, e.g. `toptal.com` |
| `EXCLUDED_TOPICS` | Topics to always skip, e.g. `newsletter, LinkedIn job alert` |

### 5. Run locally

```bash
python main.py
```

## GitHub Actions setup (recommended)

The workflow runs on a **private repo** that references this public code repo. This keeps secrets and run logs private.
