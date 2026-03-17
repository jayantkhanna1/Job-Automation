# 🤖 n8n Job Scraping Pipeline

An automated job aggregator built in n8n that scrapes listings from 6 sources every 12 hours, deduplicates and scores them against your skills, stores results in Airtable, and sends a Telegram summary.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Pipeline Architecture](#pipeline-architecture)
- [Sources](#sources)
- [Scoring System](#scoring-system)
- [Prerequisites](#prerequisites)
- [Credentials & API Keys](#credentials--api-keys)
- [Setup](#setup)
- [Configuration](#configuration)
- [Airtable Schema](#airtable-schema)
- [.gitignore](#gitignore)
- [Troubleshooting](#troubleshooting)

---

## Overview

The pipeline runs on a 12-hour schedule and:

1. Scrapes jobs in parallel from 6 sources
2. Merges all results into a single stream
3. Deduplicates across sources (by link, then by title+company)
4. Scores each job based on skill matches, title keywords, location, and source weight
5. Checks Airtable to skip already-seen jobs
6. Saves new jobs to Airtable in batches of 10
7. Sends a run summary to Telegram

---

## Pipeline Architecture

```
⏰ Schedule (12h)
        │
        ▼
⚙️ Central Pipeline Config
        │
   ┌────┴──────────────────────────────────────────────┐
   │          │           │          │        │         │
   ▼          ▼           ▼          ▼        ▼         ▼
Remotive  RemoteOK    WeWork     HackerNews  JSearch  Glassdoor
                     Remotely               (RapidAPI) (Bright Data)
   │          │           │          │        │         │
   └──────────┴───────────┴──────────┴────────┴────┬────┘
                                                    │
                                         🔀 Merge All Sources
                                                    │
                                         🧹 Global Dedupe & Score
                                                  ╱   ╲
                              ┌──────────────────┘     └──────────────┐
                              ▼                                        ▼
                    🔽 Filter Valid Jobs                  📊 Filter Stats Item
                              │                                        │
                    🔎 Airtable Check Dup                  📊 Pipeline Summary
                              │                                        │
                    🆕 Filter New Only                     📬 Telegram Notify
                              │
                    📦 Batch (10)
                              │
                    💾 Save to Airtable
```

---

## Sources

| Source | Type | Auth Required | Notes |
|---|---|---|---|
| **Remotive** | Public API | None | Free, filters by keyword + location |
| **RemoteOK** | Public JSON API | None | Free, remote jobs only |
| **WeWorkRemotely** | RSS Feed | None | Programming category |
| **HackerNews** | HTML scrape | None | `/jobs` page, fetches HN item pages only |
| **JSearch** | RapidAPI | RapidAPI key | Paginates up to 3 pages per query |
| **Glassdoor** | Bright Data | Bright Data token | Trigger → Poll → Fetch pattern |

---

## Scoring System

Each job starts with a base score of **5** and is modified as follows:

| Factor | Points |
|---|---|
| Each matching skill (capped at 3 skills) | +1 each |
| AI/ML title match (llm, genai, rag, ml engineer…) | +2 |
| Data engineering title match (pyspark, databricks…) | +1 |
| Preferred location match | +1 |
| Source weight multiplier (see below) | ×N |
| Maximum possible score | 10 |

**Source weights:**

| Source | Weight |
|---|---|
| HackerNews | 1.5× |
| RemoteOK | 1.3× |
| Remotive | 1.2× |
| WeWorkRemotely | 1.2× |
| Glassdoor | 1.0× |
| JSearch | 0.8× |

---

## Prerequisites

- n8n instance (self-hosted or cloud) — v1.x recommended
- Airtable account with a base set up (see [Airtable Schema](#airtable-schema))
- Telegram bot and chat ID
- RapidAPI account subscribed to the **JSearch** API
- Bright Data account with a Glassdoor dataset configured (optional — disable the Glassdoor track if not needed)

---

## Credentials & API Keys

Open the **`⚙️ Central Pipeline Config`** node and replace all `YOUR_*` placeholders:

| Placeholder | What it is | Where to get it |
|---|---|---|
| `YOUR_RAPIDAPI_KEY` | RapidAPI key for JSearch | [rapidapi.com](https://rapidapi.com) → JSearch API → Subscribe |
| `YOUR_APIFY_TOKEN` | Apify API token | [console.apify.com](https://console.apify.com) → Settings → Integrations |
| `YOUR_BRIGHTDATA_TOKEN` | Bright Data bearer token | [brightdata.com](https://brightdata.com) → Account → API token |

The following are set inside the **n8n node credentials UI**, not in the code:

| Placeholder (in workflow JSON) | What it is | Where to set |
|---|---|---|
| `YOUR_AIRTABLE_BASE_ID` | Your Airtable base ID (`appXXXXXXXXX`) | Airtable node → select your base |
| `YOUR_AIRTABLE_TABLE_ID` | Your Airtable table ID (`tblXXXXXXXXX`) | Airtable node → select your table |
| `YOUR_AIRTABLE_CREDENTIAL_ID` | n8n credential for Airtable PAT | n8n → Credentials → Airtable Personal Access Token |
| `YOUR_TELEGRAM_CHAT_ID` | Your Telegram chat/channel ID | Message [@userinfobot](https://t.me/userinfobot) |
| `YOUR_TELEGRAM_WEBHOOK_ID` | Auto-generated by n8n | Set when you configure the Telegram credential |
| `YOUR_TELEGRAM_CREDENTIAL_ID` | n8n credential for Telegram | n8n → Credentials → Telegram API |

> **Note:** After importing the workflow JSON, n8n will prompt you to re-link credentials. You don't need to manually edit the JSON for credential IDs — just re-select them in the node UI.

---

## Setup

**1. Clone the repo**
```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
```

**2. Import the workflow into n8n**

- Go to your n8n instance → **Workflows** → **Import from file**
- Select `job_pipeline_workflow.json`

**3. Fill in API keys**

- Open the **`⚙️ Central Pipeline Config`** node
- Replace `YOUR_RAPIDAPI_KEY`, `YOUR_APIFY_TOKEN`, and `YOUR_BRIGHTDATA_TOKEN` with real values

**4. Re-link credentials**

- Open each Airtable node → re-select your Airtable credential and base/table
- Open the Telegram node → re-select your Telegram credential and set your chat ID

**5. Set up Airtable**

Create a table called **Jobs** with the schema described [below](#airtable-schema).

**6. Activate the workflow**

Toggle the workflow to **Active** — it will run every 12 hours automatically. To test immediately, click **Execute Workflow** manually.

---

## Configuration

All tuneable settings live in the **`⚙️ Central Pipeline Config`** node. No other node needs to be touched for basic customisation.

**Changing job keywords** — edit `JOB_KEYWORDS`:
```js
const JOB_KEYWORDS = [
  'software engineer',
  'python developer',
  // add or remove as needed
];
```

**Changing your skills** (affects scoring) — edit `YOUR_SKILLS`:
```js
const YOUR_SKILLS = [
  'python', 'django', 'fastapi', 'llm', 'rag',
  // ...
];
```

**Changing preferred locations** — edit `PREFERRED_LOCATIONS`:
```js
const PREFERRED_LOCATIONS = [
  'worldwide', 'remote', 'india', 'bangalore',
  // ...
];
```

**Disabling a source** — disconnect the relevant scraper node from the Merge node in the canvas.

**Changing the schedule** — edit the **`⏰ Schedule: Every 12 Hours`** trigger node.

---

## Airtable Schema

Create a table named **`Jobs`** with these fields:

| Field Name | Type | Notes |
|---|---|---|
| `Title` | Single line text | Job title |
| `Company` | Single line text | |
| `Link` | URL | Used for deduplication |
| `Source` | Single line text | Remotive, JSearch, etc. |
| `Type` | Single line text | remote / full-time |
| `Location` | Single line text | |
| `Description` | Long text | Truncated to 500 chars |
| `Date` | Single line text | ISO date string from source |
| `Salary` | Single line text | |
| `MatchingTools` | Single line text | Comma-separated skill matches |
| `RelevanceScore` | Number | Pipeline score (0–10) |
| `FiscalCompatible` | Single line text | Yes / Review |
| `ProcessedDate` | Single line text | ISO timestamp of pipeline run |
| `Status` | Single line text | Defaults to `New` |
| `aiScore` | Number | Reserved for downstream AI scoring |
| `finalScore` | Number | Reserved for combined score |

---

## .gitignore

Add this to your `.gitignore` to avoid accidentally committing a workflow export that still contains real keys:

```gitignore
# n8n workflow exports with real credentials
*_with_keys.json
*_real.json

# Environment files
.env
.env.local
```

As a safety habit, always export from n8n after clearing credentials, or use the sanitized version in this repo.

---

## Troubleshooting

**JSearch returns 0 results**
- Check your RapidAPI key and subscription status
- JSearch free tier has a monthly request cap — check your usage dashboard

**Glassdoor / Bright Data returns empty**
- Bright Data snapshots can take 5–15 minutes; the poll node waits up to 10 minutes
- Verify your `brightdata_token` is set in the Central Config node
- Check the Bright Data dashboard for dataset errors

**Airtable duplicate check is slow**
- This is expected — the pipeline queries Airtable once per job before inserting. With large backlogs, consider adding an index on the `Link` field.

**Telegram message not sent**
- Confirm the bot has been started (`/start`) in the target chat
- Make sure the chat ID is correct (use [@userinfobot](https://t.me/userinfobot) to verify)
- Group/channel chat IDs are negative numbers — include the `-` sign

**`$('⚙️ Central Pipeline Config') is not defined` error**
- The Config node must complete successfully before any scraper runs. Check it for syntax errors if you've edited it.
