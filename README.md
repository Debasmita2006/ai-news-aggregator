# 🤖 AI News Aggregator

I built this project to automatically collect the latest AI news
from YouTube channels and blogs, summarize them using AI, and
send a personalized digest to my email every single day.

---

## 💡 Why I Built This

As an AI student, I found it really hard to keep up with the
fast-moving world of artificial intelligence. There are so many
YouTube channels, blog posts, and research updates every day.
So I decided to build a tool that does all of that for me
automatically and delivers the best content straight to my inbox!

---

## ✨ What It Does

- 📺 Scrapes latest videos from my favorite YouTube channels
- 📰 Collects latest articles from Anthropic and OpenAI blogs
- 🤖 Uses Groq AI (free!) to summarize each article
- 📊 Ranks articles based on my personal interests
- 📧 Sends me a beautiful HTML email digest every day
- 🗄️ Stores everything in a PostgreSQL database
- ⏰ Runs automatically every day

---

## 🏗️ Project Structure

    ai-news-aggregator/
    ├── app/
    │   ├── agent/
    │   │   ├── digest_agent.py      # Summarizes articles using Groq AI
    │   │   ├── curator_agent.py     # Ranks articles by my interests
    │   │   └── email_agent.py       # Writes email introduction
    │   ├── database/
    │   │   ├── models.py            # Database table definitions
    │   │   ├── repository.py        # Database operations (CRUD)
    │   │   └── create_tables.py     # Creates database tables
    │   ├── scrapers/
    │   │   ├── youtube_scraper.py   # Gets videos from YouTube RSS
    │   │   ├── anthropic_scraper.py # Scrapes Anthropic blog
    │   │   └── openai_scraper.py    # Scrapes OpenAI blog
    │   ├── services/
    │   │   ├── email.py             # Sends emails via Gmail SMTP
    │   │   ├── process_anthropic.py # Processes Anthropic articles
    │   │   ├── process_youtube.py   # Gets YouTube transcripts
    │   │   ├── process_digest.py    # Creates article summaries
    │   │   ├── process_curator.py   # Curates and ranks content
    │   │   └── process_email.py     # Builds and sends email
    │   ├── profiles/
    │   │   └── user_profile.py      # My interests and preferences
    │   ├── config.py                # YouTube channels I follow
    │   ├── daily_runner.py          # Runs the full pipeline
    │   └── example.env              # Environment variables template
    ├── docker/
    │   └── docker-compose.yml       # PostgreSQL database setup
    ├── main.py                      # Entry point
    └── pyproject.toml               # Project dependencies

---

## 🔄 How The Pipeline Works

Every day the pipeline runs through 5 steps automatically:

**STEP 1 — SCRAPING**
- Fetches latest YouTube videos from channels I follow
- Scrapes new articles from Anthropic blog
- Scrapes new articles from OpenAI blog

**STEP 2 — PROCESSING**
- Downloads transcripts from YouTube videos
- Extracts full text from blog articles

**STEP 3 — AI SUMMARIZATION**
- Sends each article to Groq AI
- Gets a short 2-3 sentence summary and title

**STEP 4 — SMART RANKING**
- Groq AI reads my personal interest profile
- Ranks all articles from most to least relevant

**STEP 5 — EMAIL DELIVERY**
- Picks top 10 most relevant articles
- Generates a personalized introduction
- Sends beautiful HTML email to my Gmail

---

## 🛠️ Tech Stack I Used

| Technology | What I Used It For |
|---|---|
| Python 3.12 | Main programming language |
| Groq AI (Free) | Summarizing and ranking articles |
| PostgreSQL | Storing articles and digests |
| SQLAlchemy | Talking to the database |
| Docker | Running PostgreSQL locally |
| feedparser | Reading RSS feeds |
| YouTube Transcript API | Getting video transcripts |
| Pydantic | Data validation |
| Gmail SMTP | Sending emails |
| UV | Managing Python packages |

---

## 🚀 How To Set It Up

### What You Need
- Python 3.12 or higher
- Docker Desktop
- Git
- VS Code
- Gmail account with 2FA enabled
- Free Groq API key from https://console.groq.com


## 🧠 What I Learned Building This

- How to scrape RSS feeds in Python
- How to use AI APIs (Groq) for text summarization
- How to set up and use PostgreSQL with SQLAlchemy
- How to send emails programmatically with Gmail SMTP
- How to use Docker for local development
- How to build an end-to-end automated pipeline
- How to structure a real Python project properly

---

## 📄 License

MIT License