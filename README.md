# 📰 Newspaper AI — Automated Tech Newsletter

![Project Status](https://img.shields.io/badge/Status-Active-brightgreen)
![Built With](https://img.shields.io/badge/Built%20With-n8n-orange)
![AI Model](https://img.shields.io/badge/AI-OpenRouter-blueviolet)
![License](https://img.shields.io/badge/License-MIT-blue)

An intelligent, fully automated tech newsletter system built with **n8n**. It fetches articles from top tech RSS feeds daily, uses AI to summarize and curate the most relevant stories, and delivers a clean HTML email every morning — completely hands-free.

---

## ✨ Features

- 🔄 **Daily Automation** — Runs automatically every day at a scheduled time
- 📡 **Multi-Source RSS Fetching** — Pulls from 6 major tech news sources simultaneously
- 🧠 **AI-Powered Curation** — Uses OpenRouter LLM to select and summarize the most relevant articles
- 🗂️ **Vector Store Memory** — Stores articles in an in-memory vector database for semantic search
- 📧 **HTML Email Delivery** — Sends a beautifully formatted newsletter via Gmail
- ⚙️ **Fully Configurable** — Easily change topics, number of articles, and schedule

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| [n8n](https://n8n.io) | Workflow automation engine |
| [OpenRouter](https://openrouter.ai) | LLM API (Gemma, Llama, Mistral — free tier) |
| [HuggingFace Inference](https://huggingface.co) | Text embeddings for vector search |
| n8n In-Memory Vector Store | Semantic article storage and retrieval |
| Gmail (OAuth2) | Email delivery |
| RSS Feed Reader | News source fetching |

---

## 🔁 Workflow Overview

```
Schedule Trigger (Daily)
        ↓
Set RSS Feed URLs
        ↓
Split & Fetch Each Feed
        ↓
Normalize Article Fields
        ↓
Store in Vector DB (with Embeddings)
        ↓
Set Topics of Interest
        ↓
AI Agent — Curate & Summarize
        ↓
Convert to HTML
        ↓
Send via Gmail
```

---

## 📡 News Sources

- [Engadget](https://www.engadget.com/rss.xml)
- [Ars Technica](https://feeds.arstechnica.com/arstechnica/index)
- [The Verge](https://www.theverge.com/rss/index.xml)
- [Wired](https://www.wired.com/feed/rss)
- [MIT Technology Review](https://www.technologyreview.com/topnews.rss)
- [TechCrunch](https://techcrunch.com/feed/)

---

## ⚙️ Setup & Installation

### Prerequisites

- n8n instance (self-hosted or cloud)
- OpenRouter account — [openrouter.ai](https://openrouter.ai)
- HuggingFace account — [huggingface.co](https://huggingface.co)
- Gmail account with OAuth2 access

### Steps

1. **Import the workflow** — Upload `Newspaper_Ai_Fixed.json` into your n8n instance
2. **Connect Gmail** — Add your Gmail OAuth2 credential to the `Send Newsletter` node
3. **Add OpenRouter API Key** — Connect your key to the `OpenRouter Chat Model` node
4. **Add HuggingFace API Key** — Connect to both `Embeddings HuggingFace Inference` nodes
5. **Set your email** — Update the `sendTo` field in `Send Newsletter` node
6. **Activate** — Toggle the workflow to Active

---

## 🎛️ Customization

### Change Topics of Interest
Edit the `Your topics of interest` node:
```
Interests: AI, Linux, open source, automation, quantum computing...
Number of news items: 5
```

### Change Schedule
Edit the `Get Articles Daily` trigger node:
- **Trigger Interval:** Days
- **Trigger at Hour:** Midnight (UTC) = 6:00 AM Bangladesh Time

### Add More RSS Feeds
Edit the `Set Tech News RSS Feeds` node and add any RSS URL to the array.

---

## 📬 Sample Output

> **Subject:** Weekly Tech Newsletter - June 8, 2025
>
> **1. OpenAI releases new reasoning model**
> A brief 1–3 sentence summary of the article...
> 🔗 [Read more](https://example.com)
>
> **2. Linux kernel 6.10 lands major performance improvements**
> Summary here...
> 🔗 [Read more](https://example.com)
>
> *(5 curated stories total)*

---

## 📁 Project Structure

```
newspaper-ai/
├── Newspaper_Ai_Fixed.json   # n8n workflow file
└── README.md                 # Project documentation
```

---

## 🙋 Author

**Sahin** — [sahinenam.com](https://sahinenam.com)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
