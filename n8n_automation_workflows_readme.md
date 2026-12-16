# n8n AI & Automation Workflows Collection

A curated collection of 8 end-to-end **n8n** workflows leveraging Large Language Models (Google Gemini, Mistral), AI Agents, Model Context Protocol (MCP), voice transcription, text-to-speech, image generation, and productivity integrations.

---

## 📋 Table of Contents

1. [Daily Tech & AI News Summary](#1-daily-tech--ai-news-summary)
2. [Muma — Telegram Shopping & Styling Assistant](#2-muma--telegram-shopping--styling-assistant)
3. [Day-Wise Learning Path Scheduler](#3-day-wise-learning-path-scheduler)
4. [Learning Path Generator with Composio MCP](#4-learning-path-generator-with-composio-mcp)
5. [LinkedIn Auto-Poster (Text)](#5-linkedin-auto-poster-text)
6. [Automated Social Media Content & Image Generator](#6-automated-social-media-content--image-generator)
7. [AI Podcast Script & Audio Generator](#7-ai-podcast-script--audio-generator)
8. [Mia — Multi-Tool Telegram Assistant with Memory](#8-mia--multi-tool-telegram-assistant-with-memory)
9. [Setup & Security Notes](#setup--security-notes)

---

## 1. Daily Tech & AI News Summary
* **File:** `news_summary_sanitized.json`
* **Trigger:** Schedule Trigger (Runs daily at 10:00 AM)
* **AI Model:** Google Gemini (`models/gemini-2.5-flash-lite`)

### How It Works
1. **Data Collection:** Simultaneously fetches the latest articles from **AI Business** (`aibusiness.com/rss.xml`) and **TechCrunch** (`techcrunch.com/feed/`), while querying **SerpApi** (`google_events` engine) for upcoming AI and tech events in India.
2. **Aggregation:** Merges and aggregates all fetched items into a single payload.
3. **Summarization:** Uses an LLM Chain powered by Google Gemini to categorize and format the items into a clean daily newsletter (*AI News Highlights*, *Technology Updates*, and *Upcoming AI Events*).
4. **Delivery:** Sends the formatted Tech Brief via **Gmail**.

### Required Credentials & Keys
* `Google Gemini (PaLM) API`
* `Gmail OAuth2`
* `SERPAPI_API_KEY` (HTTP Request query parameter)

---

## 2. Muma — Telegram Shopping & Styling Assistant
* **File:** `shopping_assistant_sanitized.json`
* **Trigger:** Telegram Trigger (Incoming text or voice messages)
* **AI Model:** Google Gemini + Groq Whisper (`whisper-large-v3-turbo`)

### How It Works
1. **Input Routing:** Checks if the incoming Telegram message contains a voice note (`message.voice`).
   * **Voice Path:** Downloads the `.oga` audio file from Telegram, renames the extension to `.ogg` via a native Python node, and transcribes it using **Groq's Whisper API**.
   * **Text Path:** Passes the text directly to the AI Agent.
2. **Conversational Memory:** Stores chat context per Telegram user ID using **PostgreSQL Chat Memory** (7-message context window).
3. **Agent Execution ("Muma"):**
   * **Product Search Mode:** Constructs an Amazon India (`amazon.in`) search URL and scrapes live listings using **ScraperAPI** (`div.s-search-results`), returning the top 5 products with prices, ratings, and links.
   * **Styling Consultant Mode:** Asks clarifying questions about occasion, style, and color before offering tailored outfit recommendations.
4. **Reply:** Sends the formatted response back to the user on Telegram.

### Required Credentials & Keys
* `Telegram API`
* `Google Gemini (PaLM) API`
* `Postgres` (Chat Memory)
* `SCRAPERAPI_API_KEY` (HTTP Request Tool query parameter)
* `GROQ_API_KEY` (HTTP Request Bearer token)

---

## 3. Day-Wise Learning Path Scheduler
* **File:** `learning_scheduler_sanitized.json`
* **Trigger:** Chat Trigger (`When chat message received`)
* **AI Model:** Google Gemini

### How It Works
1. **Curriculum Planning:** Parses the user's learning goal, duration, and target start date (defaulting to today's date if unspecified).
2. **Resource Research:** Uses **SerpApi** (2–3 targeted searches) to gather real YouTube videos, articles, and documentation links.
3. **Documentation:** Creates a new Google Doc titled `[X]-Day [Topic] Learning Path` inside a designated Google Drive folder and populates it with daily topics, descriptions, key learning points, and reference links.
4. **Calendar Scheduling:** Loops through each day of the plan and creates a 2-hour study block (`11:00 AM – 1:00 PM IST / +05:30`) in **Google Calendar** with the full day's curriculum in the event description.

### Required Credentials & Keys
* `Google Gemini (PaLM) API`
* `SerpAPI`
* `Google Docs OAuth2`
* `Google Calendar OAuth2`

---

## 4. Learning Path Generator with Composio MCP
* **File:** `learning_path_with_mcp_sanitized.json`
* **Trigger:** Chat Trigger (`When chat message received`)
* **AI Model:** Mistral Cloud Chat Model

### How It Works
Performs the same end-to-end curriculum generation, Google Docs creation, and Google Calendar scheduling (`11:00 AM – 1:00 PM +05:30`) as Workflow #3, but replaces native n8n tool nodes with **MCP (Model Context Protocol) Client Tools** hosted via **Composio**:
* **SerpApi MCP Client** for web/video/documentation URLs.
* **Google Docs MCP Client** for document creation and updates.
* **Google Calendar MCP Client** for daily event scheduling.

### Required Credentials & Keys
* `Mistral Cloud API`
* `COMPOSIO_SERPAPI_MCP_ENDPOINT_URL`
* `COMPOSIO_GOOGLE_DOCS_MCP_ENDPOINT_URL`
* `COMPOSIO_GOOGLE_CALENDAR_MCP_ENDPOINT_URL`

---

## 5. LinkedIn Auto-Poster (Text)
* **File:** `linkedin_auto_post_sanitized.json`
* **Trigger:** Google Sheets Trigger (Polls every minute for new rows)
* **AI Model:** Google Gemini (2 LLM Chains)

### How It Works
1. **Trigger:** Monitors a Google Sheet (`workflow` / `Sheet1`) for newly added article URLs (`newslinks`).
2. **Article Summarization:** First Gemini chain extracts the 3 most important insights, actionable advice, and audience implications in under 200 words.
3. **Post Drafting:** Second Gemini chain acts as an industry expert to expand the summary into a structured, engaging LinkedIn post with a call to action.
4. **Publishing:** Automatically publishes the post to your personal LinkedIn profile.

### Required Credentials & Keys
* `Google Sheets Trigger OAuth2`
* `Google Gemini (PaLM) API`
* `LinkedIn OAuth2`

---

## 6. Automated Social Media Content & Image Generator
* **File:** `Automated_Social_Media_Content_Generation_with_Image_sanitized.json`
* **Trigger:** Google Sheets Trigger (Polls every minute for new rows)
* **AI Model:** Google Gemini + Freepik Mystic AI

### How It Works
1. **Content Pipeline:** Reads a new `newslink` from Google Sheets, summarizes the article, and drafts a ready-to-publish LinkedIn post (under 3,000 characters) using Google Gemini.
2. **Visual Prompting:** A third Gemini chain generates a concise (<50 words) image prompt tailored to modern business/tech themes.
3. **AI Image Generation:** Sends the prompt to **Freepik's Mystic API** (`api.freepik.com/v1/ai/mystic`), waits 30 seconds, polls the task status endpoint, and downloads the generated image file.
4. **Publishing:** Posts both the generated image and copy publicly to LinkedIn.

### Required Credentials & Keys
* `Google Sheets Trigger OAuth2`
* `Google Gemini (PaLM) API`
* `LinkedIn OAuth2`
* `FREEPIK_API_KEY` (`x-freepik-api-key` header in HTTP Request & Check Status nodes)

---

## 7. AI Podcast Script & Audio Generator
* **File:** `podcast_generator_sanitized.json`
* **Trigger:** Webhook (`POST` request accepting `{ "text": "your topic" }`)
* **AI Model:** Google Gemini + Murf AI TTS

### How It Works
1. **Script Generation:** Takes the topic from the incoming POST body and generates a ~2-minute conversational, plain-text podcast script using Google Gemini.
2. **Text-to-Speech:** Sends the script to **Murf AI** (`api.murf.ai/v1/speech/generate`) using the `en-US-natalie` voice profile.
3. **Audio Delivery:** Downloads the generated audio file from Murf's output URL and returns the binary audio file directly to the caller via `Respond to Webhook`.

### Required Credentials & Keys
* `Google Gemini (PaLM) API`
* `MURF_AI_API_KEY` (`api-key` header in HTTP Request node)

---

## 8. Mia — Multi-Tool Telegram Assistant with Memory
* **File:** `AI_Powered_Multi_Tool_Agent_WITH_MEMORY_sanitized.json`
* **Trigger:** Telegram Trigger (Incoming messages)
* **AI Model:** Google Gemini

### How It Works
1. **Personalized Context:** Greets and interacts with users via Telegram while maintaining short-term conversation history per chat ID via **Window Buffer Memory**.
2. **Dynamic Tool Routing:** Equips the AI Agent ("Mia") with five specialized tools:
   * **SerpAPI (`gl: in`):** Real-time web searches, news, prices, and live events.
   * **Calculator:** Arithmetic, percentages, and unit conversions.
   * **Wikipedia:** Biographical and company lookups.
   * **Google Calendar (Create & Get All):** Creating new events and retrieving upcoming schedule items.
3. **Formatting:** Replies to the user on Telegram with HTML parsing enabled.

### Required Credentials & Keys
* `Telegram API`
* `Google Gemini (PaLM) API`
* `SerpAPI`
* `Google Calendar OAuth2`

---

## 🔧 Setup & Security Notes

* **Importing Workflows:** In n8n, open any workflow canvas, click the top-right menu (`...`), and select **Import from File** using the sanitized `.json` files.
* **Placeholder Replacement:** Before activating workflows that use raw HTTP headers/query parameters, replace the following placeholders with your own keys (or store them in n8n environment variables / Header Auth credentials):
  * `SERPAPI_API_KEY`
  * `SCRAPERAPI_API_KEY`
  * `GROQ_API_KEY`
  * `FREEPIK_API_KEY`
  * `MURF_AI_API_KEY`
  * `COMPOSIO_*_MCP_ENDPOINT_URL`
* **Personal Identifiers:** Update hardcoded Google Sheet IDs, Google Drive Folder IDs, LinkedIn Person URNs, and recipient/calendar email addresses to match your own accounts.