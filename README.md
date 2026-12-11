# ⚡ n8n Automation & AI Workflows Portfolio

A collection of **5 end-to-end automation and AI engineering projects** built with **n8n**, **Google Gemini**, **Supabase**, **Notion**, **Slack**, **Google Workspace**, and custom **HTML/JS web frontends**.

Each project is organized in its own directory with complete n8n workflow JSON exports, frontend interfaces (where applicable), screenshots, and dedicated setup guides.

---

## 📂 Repository Projects Overview

| # | Project | Stack & Integrations | Key Highlights |
| :--- | :--- | :--- | :--- |
| **1** | **RAG Document AI Analyzer** | `n8n` • `Google Gemini` • `Supabase (pgvector)` • `HTML/JS` | Full-stack PDF ingestion and semantic Q&A pipeline with vector chunking, top-$K$ retrieval, and a live web UI. |
| **2** | **AI Email Classifier to Notion** | `n8n` • `Google Gemini` • `Gmail` • `Notion` | Polls incoming emails, uses Gemini to extract priority, category, summary, action items, and meeting dates, and logs to Notion. |
| **3** | **Live Weather Alert System** | `n8n` • `Web Crypto API (HMAC)` • `WeatherAPI` • `HTML/JS` | Secured webhook pipeline featuring HMAC-SHA256 signature verification, replay-attack protection, per-user rate limiting, and severity routing. |
| **4** | **Smart Email Router** | `n8n` • `Gmail` • `Slack` • `Google Sheets` | Automated inbox triage that labels emails by keyword, triggers instant Slack alerts for leads, and maintains a Google Sheets audit log. |
| **5** | **Automated Contact Us Form** | `n8n Form Trigger` • `Google Sheets` • `Gmail` | Hosted lead-capture form that deduplicates/updates records in Google Sheets and sends personalized confirmation emails. |

---

## 🔍 Project Details

### 1. 📚 RAG Document AI Analyzer (`n8n` + Gemini + Supabase)
A full-stack Retrieval-Augmented Generation (RAG) system with a browser-based interface (`Webpage_RAG_AI.html`).
* **Ingestion (`POST /rag-ingest`)**: Resets the Supabase vector table, extracts text from uploaded PDFs, splits content into overlapping chunks (`chunkOverlap: 150`), generates Gemini embeddings, and stores vectors in Supabase.
* **Querying (`POST /rag-query`)**: Retrieves the top 5 (`topK: 5`) matching chunks via semantic search and synthesizes grounded answers using Google Gemini.

---

### 2. 🤖 AI Email Classifier to Notion (`n8n` + Gemini + Notion)
An intelligent inbox assistant (`Gmail_AI_Notion.json`) that turns raw emails into structured Notion tasks.
* **AI Extraction**: Uses `gemini-3.5-flash-lite` with strict JSON output enforcement to classify emails (`meeting`, `support`, `invoice`, `other`), assign priority (`high`, `medium`, `low`), summarize content, and extract action items and meeting dates.
* **Notion Sync**: Automatically creates formatted database pages in Notion with mapped properties.

---

### 3. 🌤️ Live Weather Alert System (`n8n` + Secured Web Trigger)
A production-patterned webhook service (`workflow.json` + `weather-city-form.html`) built with multi-layered API security.
* **4-Gate Security Pipeline**: Validates `HMAC-SHA256` request signatures (`401`), enforces a $\pm 300\text{s}$ timestamp window against replay attacks, rate-limits users to $5\text{ requests/min}$, and validates payload fields (`400`).
* **Severity Classification**: Fetches live data from WeatherAPI and categorizes alerts into **Hot** ($\ge 35^\circ\text{C}$), **Cold** ($\le 10^\circ\text{C}$), **Stormy**, or **Normal**.

---

### 4. 📬 Smart Email Router (`n8n` + Gmail + Slack + Google Sheets)
An automated email triage and notification workflow (`Smart Email Router.json`).
* **Rule-Based Routing**: Evaluates unread email subjects every minute and routes them into **Invoice** (auto-labeled in Gmail), **Lead** (instant Slack DM via bot), **Urgent**, or **Fallback** branches.
* **Centralized Logging**: Standardizes metadata across all branches and appends every email to a Google Sheets audit log.

---

### 5. 📝 Automated Contact Us Form (`n8n` + Google Sheets + Gmail)
A zero-backend lead capture workflow (`contactus_workflow.json`) powered by n8n's native Form Trigger.
* **Smart Upsert**: Syncs form submissions (`First Name`, `Last Name`, `Email`, `City`, `Message`, `Submit at`) to Google Sheets using `appendOrUpdate` matched on `Email` to prevent duplicate entries.
* **Instant Follow-Up**: Automatically sends a personalized confirmation email via Gmail upon submission.

---

## 🛠️ Core Technologies & Skills Demonstrated

* **Workflow Orchestration**: n8n (Webhooks, Form Triggers, Switch/If routing, Merge nodes, Code nodes, Error handling, Global Static Data)
* **AI & Vector Search**: Google Gemini LLM & Embeddings, LangChain QA Chains, Retrieval-Augmented Generation (RAG), Supabase (`pgvector`)
* **API Security**: Client-side Web Crypto API (`HMAC-SHA256`), Timestamp Replay Protection, In-Memory Rate Limiting, CORS configuration
* **Integrations**: Gmail API, Google Sheets API, Notion API, Slack Bot API, WeatherAPI

---

## 🚀 Getting Started

1. **Clone this repository**:
   ```bash
   git clone <your-repository-url>
   cd <your-repository-name>
   ```
2. **Navigate into any project folder** and open its dedicated `README.md` for step-by-step instructions on importing the `.json` workflow into n8n and configuring your API credentials.

---

## 👤 Author

**Varrun Vashisht**