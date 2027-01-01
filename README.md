# Gemini URL Reader Chat Agent

An interactive conversational AI agent built with **LangChain** and **Google Gemini (`gemini-2.5-flash`)** that can read, extract, and answer questions about content from web pages. Designed to run seamlessly in **Google Colab**.

---

## Features

* **Web Scraping Tool (`read_url`)**: Automatically fetches and parses clean text (up to 8,000 characters) from any URL shared in the conversation using `requests` and `BeautifulSoup`.
* **Conversational Memory**: Maintains full chat history across turns so you can ask follow-up questions about previously shared links.
* **Powered by Gemini 2.5 Flash**: Uses Google's `gemini-2.5-flash` model with deterministic output (`temperature=0`) for accurate summarization and Q&A.
* **Google Colab Ready**: Integrates natively with Google Colab's `userdata` secrets manager for secure API key handling.

---

## Prerequisites

* A **Google Colab** environment (or a local Python 3.9+ environment with minor adjustments to API key loading).
* A **Google Gemini API Key** from [Google AI Studio](https://google.com).

---

## Setup & Installation

### 1. Install Dependencies
Run the following command in your Colab notebook cell to install the required libraries:

```bash
pip install -q langchain langchain-google-genai beautifulsoup4 requests


2. Configure Your API Key

1. Open your Google Colab notebook.
2. Click the Key icon (Secrets) in the left sidebar.
3. Add a new secret with the name GOOGLE_API_KEY and paste your Gemini API key as the value.
4. Toggle Notebook access ON for the secret.
(Note: If running locally outside of Google Colab, replace userdata.get("GOOGLE_API_KEY") with os.getenv("GOOGLE_API_KEY") or a .env loader.)

Usage

1. Run the script in your notebook cell.
2. Wait for the prompt:text
Agent ready! Type your message or paste a URL. Type 'quit' to stop.
Use code with caution.
3. Enter a message or paste a URL (e.g., Summarize this article: https://example.com).
4. Continue asking follow-up questions—the agent remembers the context of your session.
5. Type quit or exit to end the chat session.

