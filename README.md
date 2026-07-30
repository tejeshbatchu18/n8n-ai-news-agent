# 📰 AI News Agent using n8n

An AI-powered workflow built with **n8n**, **Groq LLM**, **Google News RSS**, and **Gmail**. It automatically fetches the latest news, summarizes it using AI, and delivers the summary via email.

---

## 🖼️ Workflow Architecture

![Workflow](images/workflow.png)

---

## 🚀 Features

- 📡 Fetches latest news from Google News RSS
- 📰 Selects the Top 5 news articles
- 🤖 Summarizes news using Groq LLM
- 📧 Sends AI-generated summaries via Gmail
- ⏰ Supports both scheduled and manual execution

---

## ⚙️ How It Works

1. **Schedule Trigger** starts the workflow every 2 hours.
2. **RSS Read** fetches the latest articles from Google News RSS.
3. **Limit** selects the top 5 news articles.
4. **Aggregate** combines all selected articles into one input.
5. **Basic LLM Chain** sends the news to the Groq AI model.
6. **Groq LLM** generates a concise summary.
7. **Gmail** emails the AI-generated summary to the recipient.

---

## 🏗️ Workflow Architecture (Flow)

```text
Schedule Trigger
        │
        ▼
     RSS Read
        │
        ▼
      Limit
        │
        ▼
    Aggregate
        │
        ▼
 Basic LLM Chain
        │
        ▼
    Groq LLM
        │
        ▼
       Gmail
```

---

## 🛠️ Tech Stack

- n8n
- Groq LLM
- Gmail
- Google News RSS

---

## 📥 Import the Workflow

1. Download `ai-news-agent-workflow.json`
2. Open n8n.
3. Click **Import Workflow**.
4. Select the JSON file.
5. Configure your credentials.
6. Execute the workflow.

---

## 📌 Use Cases

- AI-powered newsletters
- Daily news digest
- Automated email reports
- Personal news assistant

---

## 👨‍💻 Author

**Tejesh Batchu**

B.Tech CSE (Data Science)
