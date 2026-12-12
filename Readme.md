# Daily News Digest (n8n)

An n8n workflow that emails me a daily summary of tech, cricket, and job news.

## How it works
Schedule Trigger -> 3 RSS feeds -> Merge -> Code -> Gemini summary -> Email

## Tools
- n8n (self-hosted, Docker)
- Google Gemini API (free tier)
- Gmail SMTP (app password)

## Setup
1. Run n8n with Docker.
2. Import `daily-news-digest.json` (Workflows -> Import from File).
3. Create your own Gemini and SMTP credentials in n8n.
4. Change the To Email address, then Publish the workflow.

## Note
No API keys or passwords are stored in this repository.