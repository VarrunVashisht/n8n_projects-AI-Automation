# 📚 RAG Document AI Analyzer (n8n + Google Gemini + Supabase)

A full-stack **Retrieval-Augmented Generation (RAG)** application built with **n8n**, **Google Gemini**, **Supabase Vector Store**, and a clean **HTML/JavaScript frontend**. Upload any PDF document to automatically chunk, embed, and store its contents in a vector database, then ask natural-language questions against your document knowledge base.

---

## 📸 Project Overview

### Web Frontend (`Webpage_RAG_AI.html`)
A responsive browser interface that lets you configure your n8n API Base URL, upload PDF files to the ingestion webhook, and query the vector knowledge base with live JSON response previews.

![RAG Pipeline Web Interface](Screenshot-webpage.png)

---

## 🏗️ System Architecture

The n8n workflow (`RAG_Document_Analyzer.json`) consists of two independent webhook-driven pipelines:

### 1. Document Ingestion Pipeline (`POST /rag-ingest`)
Processes uploaded PDFs and populates the Supabase vector store:
* **Webhook (`Webhook_rag-ingest`)**: Accepts `multipart/form-data` PDF uploads with CORS enabled (`allowedOrigins: *`).
* **Table Reset (`Empty Table`)**: Clears existing rows in the `rag_documents` Supabase table so queries focus cleanly on the newly uploaded document.
* **Loading & Chunking (`Document Loader` + `Text Chunking`)**: Extracts binary PDF content and splits text using a Character Text Splitter with a `chunkOverlap` of **150** characters.
* **Vectorization & Storage (`Embeddings-Gemini-Ingest` + `Supabase Insert Vector`)**: Generates embeddings via Google Gemini and inserts the vectorized chunks into Supabase (`rag_documents`).
* **Response (`Code - Ingest Summary` + `Respond - Ingest Done`)**: Counts stored chunks and returns a `200 OK` JSON summary.

### 2. Question & Answer Retrieval Pipeline (`POST /rag-query`)
Answers user questions grounded in the ingested PDF:
* **Webhook (`Webhook_rag-query`)**: Accepts JSON payloads containing `{ "question": "..." }`.
* **Top-K Vector Retrieval (`Vector Store Retriever - Top K` + `Supabase Retrieve Vector` + `Embeddings-Gemini-Retrieval`)**: Embeds the user's question with Google Gemini and retrieves the **top 5 (`topK: 5`)** most relevant document chunks from Supabase.
* **LLM Synthesis (`Question and Answer Chain` + `Chat Model`)**: Passes the retrieved context and question to **Google Gemini Chat Model** (`temperature: 0.1`, `maxOutputTokens: 1500`) for accurate, low-hallucination answers.
* **Response (`Respond - Answer`)**: Returns the generated answer as JSON (`200 OK`).

---

## 🔌 API Endpoints

| Endpoint | Method | Content-Type | Payload | Description |
| :--- | :--- | :--- | :--- | :--- |
| `/rag-ingest` | `POST` | `multipart/form-data` | `file` (`.pdf`) | Clears previous vectors, chunks the PDF, embeds via Gemini, and stores in Supabase. |
| `/rag-query` | `POST` | `application/json` | `{"question": "string"}` | Retrieves top 5 matching chunks and returns an AI-generated answer. |

---

## 🚀 Setup & Usage

1. **Prepare Supabase Vector Store**
   * Create a Supabase project with the `pgvector` extension enabled and a `rag_documents` table configured for n8n's Supabase Vector Store node.
2. **Import the n8n Workflow**
   * Open n8n and import `RAG_Document_Analyzer.json`.
   * Attach your **Google Gemini (PaLM) API** credentials to `Embeddings-Gemini-Ingest`, `Embeddings-Gemini-Retrieval`, and `Chat Model`.
   * Attach your **Supabase** credentials to `Empty Table`, `Supabase Insert Vector`, and `Supabase Retrieve Vector`.
   * Activate the workflow (or click **Execute workflow** when testing with `/webhook-test/`).
3. **Launch the Web Interface**
   * Open `Webpage_RAG_AI.html` in any web browser.
   * Enter your n8n webhook base URL in the **API Base URL** field (e.g., `http://localhost:5678/webhook` for production or `http://localhost:5678/webhook-test` for test mode).
   * Select a PDF under **1. Ingest PDF Document** and click **Upload & Ingest**.
   * Once ingested, type your prompt under **2. Query Knowledge Base** and click **Send Query**.