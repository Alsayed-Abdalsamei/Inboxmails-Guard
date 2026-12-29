# 🛡️ PhishGuard AI

Scans your emails for phishing and sorts them into categories, in a clean web inbox that runs on your own machine and can connect to Gmail.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-web%20app-000000?logo=flask&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Linear%20SVM-F7931E?logo=scikitlearn&logoColor=white)
![Gmail API](https://img.shields.io/badge/Gmail%20API-read--only-EA4335?logo=gmail&logoColor=white)

![Inbox with safe and phishing emails](docs/images/inbox.png)

*Screenshots use demo emails, classified by the included models.*

## Contents

[Features](#features) · [Getting started](#getting-started) · [Connecting Gmail](#connecting-gmail) · [Models](#models) · [API](#api) · [Project structure](#project-structure) · [Security and privacy](#security-and-privacy) · [Troubleshooting](#troubleshooting) · [Limitations](#limitations)

## Features

- **Phishing detection:** every email is marked `Safe` or `Phishing`, and suspicious ones are highlighted in red.
- **Automatic categories:** `Forum`, `Promotions`, `Social Media`, `Updates` and `Verify Code`, or `Unknown` when the model is not sure.
- **Live updates:** new Gmail messages are checked every 30 seconds and appear without a refresh.
- **Search and filters:** by status, category, sender, subject or content.
- **Safe viewing:** scripts are removed, links are disabled and remote images stay blocked until you ask for them.
- **Compose page:** write a test message and see how the models classify it. Nothing is actually sent.

![Details of an email detected as phishing](docs/images/details.png)

## Getting started

You need Python 3. A Google account and a Google Cloud project are optional, for Gmail.

```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Then open <http://127.0.0.1:5000>. The language data downloads on the first run.

## Connecting Gmail

The app tries Gmail first and falls back to `emails.json`. Access is read-only, and it loads the 5 latest inbox messages at start.

1. In [Google Cloud Console](https://console.cloud.google.com/), create or select a project and enable the **Gmail API**.
2. On the **OAuth consent** screen, add your email under **Test users**.
3. Create an OAuth client of type **Desktop app**, download its JSON file and save it as `API GMAIL.json` next to `app.py`.
4. Run `python app.py` and grant access in the browser.

The token is saved to `token.json`, so you only approve once.

> ⚠️ While the project is in **Testing** mode, Google revokes the token every 7 days and you will need to approve again.

## Models

Both models combine word and character TF-IDF features with a Linear SVM.

| Model | Unique emails | Test emails | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|
| Phishing detection | 17,521 | 2,629 | 98.4% | 98.0% | 97.7% | 97.8% |
| Category | 7,173 | 1,076 | 99.0% | 98.9% | 99.0% | 99.0% |

The scores are the ones listed on the app's AI Models page. The category data is template-generated, so real emails will usually score lower.

![AI Models page](docs/images/models.png)

To use another model, replace the matching `.joblib` file in `models/`. The safety model must return `1` for phishing. The category file is a dictionary with `model` and `labels`.

## API

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/emails` | List emails |
| `GET` | `/api/emails/<id>` | One email |
| `POST` | `/api/emails` | Add a test email and analyze it |
| `POST` | `/api/emails/<id>/analyze` | Run the analysis again |
| `GET` | `/api/stream` | Live updates (server-sent events) |

## Project structure

```text
├── app.py              # Server, API and text preparation
├── gmail_source.py     # Gmail connection (read-only)
├── html_text.py        # Extracts text and links from HTML emails
├── models/             # Trained models
├── static/             # Web interface
├── docs/images/        # README images
├── emails.json         # Local emails, used when Gmail is unavailable
├── API GMAIL.json      # Your OAuth credentials (secret, not in the repository)
└── token.json          # Created after approval (secret, not in the repository)
```

## Security and privacy

- The models run locally, and Gmail messages are kept in memory, not written to disk.
- `API GMAIL.json` and `token.json` are in `.gitignore`. Never commit them.
- Messages from the Compose page are saved to `emails.json`, so check that file before you push.
- If a secret was ever pushed, deleting the file is not enough. Reset the client secret in Google Cloud.

## Troubleshooting

| Problem | Solution |
|---|---|
| Emails come from `emails.json` instead of Gmail | Check that `API GMAIL.json` exists and the Gmail API is enabled |
| Google blocks the sign-in | Add your email under **Test users** |
| Token expired | Delete `token.json` and run the app again |
| `ModuleNotFoundError` | Activate the virtual environment and run `pip install -r requirements.txt` |

## Limitations

- Legitimate emails are sometimes flagged as phishing, such as billing notices, so treat a warning as a reason to look closer.
- The models read English. Arabic emails are displayed, but their Arabic text is ignored in the analysis.
- Dashboard, Sent Emails, Threat Center and Settings are placeholders for now.
